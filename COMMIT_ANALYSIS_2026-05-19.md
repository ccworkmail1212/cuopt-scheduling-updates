# NVIDIA cuopt scheduling 分支更新分析（2026-05-19）

涵蓋 11 個 commits，時間範圍 2026-05-08 ~ 05-18，作者均為 Rajesh Gandham (NVIDIA)。

所有改動都在 VRP solver 的 C++/CUDA 內部，**沒有改變 Python API**，使用者層面只需要重新 build C++ 即可生效。

---

## 目錄

1. [總覽：commits 分類](#1-總覽commits-分類)
2. [解品質提升組](#2-解品質提升組)
   - 2.1 [Greedy 初始解（1d639c40）](#21-greedy-初始解1d639c40)
   - 2.2 [VRP operators 分兩層（d4aaf37c）](#22-vrp-operators-分兩層d4aaf37c)
   - 2.3 [VRP 鄰居數 96 → 256（a38ae654）](#23-vrp-鄰居數-96--256a38ae654)
3. [記憶體管理組](#3-記憶體管理組)
   - 3.1 [Block workspace 抽象（6df9bd26 + c22747ac）](#31-block-workspace-抽象6df9bd26--c22747ac)
   - 3.2 [Shmem → Global fallback 大規模套用（64f6f447）](#32-shmem--global-fallback-大規模套用64f6f447)
   - 3.3 [Launch bounds 避免資源錯誤（2a765170）](#33-launch-bounds-避免資源錯誤2a765170)
4. [邊界 case 修補組](#4-邊界-case-修補組)
   - 4.1 [Two-opt kernel 加 guard（15ffdb89）](#41-two-opt-kernel-加-guard15ffdb89)
   - 4.2 [Soft time window route 上限放寬（8869a57b）](#42-soft-time-window-route-上限放寬8869a57b)
5. [雜項清理組](#5-雜項清理組)
   - 5.1 [移除 profiling 輸出（19b5cbf8）](#51-移除-profiling-輸出19b5cbf8)
   - 5.2 [Benchmark / regular 設定統一（924c76d8）](#52-benchmark--regular-設定統一924c76d8)
6. [對 lot scheduling 的綜合影響](#6-對-lot-scheduling-的綜合影響)
7. [Build / 套用注意事項](#7-build--套用注意事項)

---

## 1. 總覽：commits 分類

| 類別 | 數量 | Commits |
|---|---|---|
| 解品質提升 | 3 | `1d639c40`、`d4aaf37c`、`a38ae654` |
| 記憶體管理 | 4 | `6df9bd26`、`c22747ac`、`64f6f447`、`2a765170` |
| 邊界 case 修補 | 2 | `15ffdb89`、`8869a57b` |
| 雜項清理 | 2 | `19b5cbf8`、`924c76d8` |

按時間順序：

| 時間 | Commit | 主題 |
|---|---|---|
| 2026-05-08 | `64f6f447` | Shmem → Global fallback 套用到 30+ kernel |
| 2026-05-12 | `6df9bd26` | 新增 `block_workspace.cuh`（補上前次漏掉的檔案） |
| 2026-05-14 | `c22747ac` | Block workspace 細化策略 |
| 2026-05-14 | `2a765170` | VRP search 加 launch_bounds |
| 2026-05-14 | `15ffdb89` | Two-opt kernel 加 guard |
| 2026-05-14 | `8869a57b` | Soft TW route 上限放寬 |
| 2026-05-14 | `1d639c40` | Greedy 初始解 |
| 2026-05-14 | `924c76d8` | Benchmark / regular 模式統一 |
| 2026-05-14 | `19b5cbf8` | 移除 profiling 輸出 |
| 2026-05-18 | `a38ae654` | VRP 鄰居數 96 → 256 |
| 2026-05-18 | `d4aaf37c` | VRP operators 分兩層 |

---

## 2. 解品質提升組

### 2.1 Greedy 初始解（`1d639c40`）

#### 改動位置
- `cpp/src/routing/solution/solution.cuh` — 加宣告
- `cpp/src/routing/util_kernels/set_initial_nodes.cu` — 新增 191 行實作

#### 原因

舊版的 `random_init_routes()` 把所有 order 隨機分配到 routes 上，起點解品質很差。對於 due time 主導的 scheduling 問題（如 lot scheduling），隨機起點意味著前期 local search 會花大量迭代去修補時間衝突，浪費時間預算。

需要一個**啟發式起點**：把緊迫的、重要的 order 排前面，這樣起點解就接近合理。

#### 方法

新增函式 `due_time_greedy_init_routes()`：

```
Step 1: 把 order 的 due_time / weight 拉到 host
Step 2: 在 CPU 排序 order index：
        主鍵：due_time 升序（緊的優先）
        次鍵：weight 降序（同 due 時，重要的優先）
Step 3: Round-robin 分配到 N 個 routes：
        sorted[i] → route_id = i % n_routes
Step 4: GPU kernel 並行寫入：每個 block 處理一條 route，
        thread 0 依序把節點放進該 route 的 slot
Step 5: 設定 time dimension 的 forward / backward 邊界
```

關鍵 kernel：
```cpp
__global__ void due_time_greedy_init_kernel(
    solution_t::view_t solution,
    problem_t::view_t problem,
    const i_t* assignments,   // [route_id * max_per_route + slot] = request_idx
    const i_t* n_per_route,   // 每條 route 上的 order 數量
    i_t max_per_route)
```

#### 原理

這是 **Earliest Due Date (EDD) heuristic** 的 VRP 變體：
- 排程理論中，EDD 對單機 minimize maximum lateness 是**最優**的
- 對 VRP 來說 EDD 不保證最優（多機 + 距離成本），但對 due-time 主導的 objective 是很強的啟發式
- Round-robin 分配給 N 台 vehicles 確保負載平均

#### 對比

| 面向 | 舊版 `random_init_routes` | 新版 `due_time_greedy_init_routes` |
|---|---|---|
| 排序依據 | 完全隨機 | due time → weight |
| Vehicle compatibility | 不考慮 | 不考慮（init 階段都不考慮） |
| 起點 cost | 高 | 低（特別是 due time objective） |
| 後續 local search 需做的工作 | 多 | 少 |
| 適用範圍 | 通用 | VRP only（PDP 仍 fallback 到 random） |

#### 限制

1. **Round-robin 不看距離 / 相容性**：兩個地理上很近的 order 可能被分到不同 routes，後續需要 local search 重排
2. **沒 due time 的問題退化成穩定排序的 weight 降序**：對 cost-only 問題效果有限
3. **PDP 不支援**：因為 pickup/delivery 有配對約束，greedy 排序會破壞

---

### 2.2 VRP operators 分兩層（`d4aaf37c`）

#### 改動位置

- `cpp/src/routing/local_search/local_search.cuh` — 新增宣告
- `cpp/src/routing/local_search/local_search.cu` — 重構 313 行

#### 原因

舊版 VRP 的 `run_fast_search` 把 `{SLIDING, VRP search, TWO_OPT}` 隨機排列後**依序執行**，但這三個 operator 成本差很多：

| Operator | 大致成本 |
|---|---|
| SLIDING | 低（per-route 滑動 swap） |
| TWO_OPT | 低-中（2-opt edge swap） |
| VRP search | 高（per-node × k-nearest neighbors，本次更從 96 增至 256） |

把貴的跟便宜的混在一起執行，會在便宜的 operator 還沒吃乾淨改善空間時就跳去做貴的，浪費 GPU cycles。

#### 方法

把 `run_fast_search` 拆成 `run_vrp_search_tier(sol, full_set, tier)`：

```
tier == 0 (fast):   {TWO_OPT, SLIDING}    便宜
tier == 1 (medium): {VRP search}          貴
slow:               try_negative_cycle_improvement (從 run_best_local_search 抽出來)
```

外圈控制（`run_best_local_search`）改成：

```cpp
while (iter < iter_limit) {
    extract_nodes_to_search(sol, move_candidates);
    while (true) {
        // 1. 把 fast tier 吃乾淨
        while (run_vrp_search_tier(sol, ..., tier=0)) {
            iter++;
        }
        // 2. fast 不動了，上 medium
        if (run_vrp_search_tier(sol, ..., tier=1)) continue;
        // 3. medium 也不動了，上 slow
        if (try_negative_cycle_improvement(sol, ...)) continue;
        break;  // 三層都不動 → 真的收斂
    }
}
```

#### 原理

這是經典的 **Variable Neighborhood Descent (VND)** 結構：

> 把鄰域結構 N₁, N₂, ..., Nₖ 依「成本」或「鄰域大小」排序，從 N₁ 開始搜尋；若 N₁ 找不到改善才轉到 N₂，依此類推。任何 Nᵢ 找到改善就**回到 N₁**重新開始。

VND 的理論優勢：
1. **不會更差**：每個 tier 找不到改善才升級，保證每次 break out 時是 fast tier 的 local optimum
2. **效率好**：便宜的鄰域已經是 local optimum，再做也沒意義，所以直接跳到貴的更值得
3. **跳出 local trap 的機會**：貴的鄰域找到改善後，便宜的鄰域又可能有新的 swap 機會

#### 對比

| 面向 | 舊版 | 新版 |
|---|---|---|
| Operator 執行順序 | 隨機 | 階層 (fast → medium → slow) |
| 每次迭代成本 | 中等（混合） | fast tier 很便宜 |
| 達到 fast-local-optimum 的速度 | 慢（被昂貴 operator 拖累） | 快 |
| 跳出 local optimum 的能力 | 依賴隨機性 | VND 保證搜過所有鄰域 |
| 時間預算內的迭代次數 | 少 | 多 |

#### 注意點

- 程式碼裡 `if (false && !is_homogenous_ && ...) { operators.push_back(REGRET); }` 用 `false &&` 暫時鎖住 REGRET operator，可能還在調試
- `#define CUOPT_PROFILE_FAST_SEARCH 0` 被改成 `1`，會多印 profiling log。Production 可以改回 `0`

---

### 2.3 VRP 鄰居數 96 → 256（`a38ae654`）

#### 改動位置

`cpp/src/routing/local_search/vrp/vrp_search.cu`，**只改了一個常數**：

```cpp
- constexpr int max_n_neighbors = 96;
+ constexpr int max_n_neighbors = 256;
```

#### 原因

VRP 的 local search 不會檢查所有可能的 swap 對象（O(n²) 太貴），而是每個 node 預先建一個 **k-nearest neighbors list**，只在這 k 個鄰居間做 swap。

`k = 96` 對小規模問題夠用，但：
- 大規模問題（>500 nodes）裡，96 鄰居可能漏掉好的 swap 對象
- 演算法可能陷在「96-鄰居 local optimum」，跳不出去

#### 方法

直接把 `max_n_neighbors` 從 96 改成 256。這影響：

1. `compute_reverse_distances` kernel 的 work amount → 增加 ~2.7×
2. Per-node neighbors list 記憶體 → 增加 ~2.7×
3. `vrp_search` kernel 每個 node 要評估的候選 swap → 增加 ~2.7×

#### 原理

**k-nearest neighbor pruning** 是 VRP local search 的標準技術。理論上 k 越大解品質越好（最終 k=n 退化成完整 search），但有 diminishing return：
- 真正會改善的 swap 通常在 top 20-50 鄰居內
- 後面的鄰居絕大多數是「看一下發現沒用」的浪費

實務上 k=256 是一個經驗值：搜尋範圍足夠廣涵蓋大部分有意義的 swap，但還沒到把時間都花在無效檢查上。

#### 為什麼這個改動需要配套的記憶體管理改動（很重要）

舊版 96 鄰居：per-block workspace 可以完全放進 shared memory（~48-100KB）。
新版 256 鄰居：workspace 大約變 2.7×，**很多 block 已經塞不下 shared memory**。

如果只改鄰居數沒改記憶體管理，VRP search 在大問題會直接 launch fail 或 silent corruption。所以**這個 commit 必須跟 `64f6f447` (shmem→global fallback) 搭配才能用**。

#### 對比

| | k=96 (舊) | k=256 (新) |
|---|---|---|
| 搜尋範圍 | 窄 | 寬 ~2.7× |
| 單次 VRP search 成本 | 1.0× | ~2.7× |
| 解品質 | 中 | 好（小機率持平） |
| Memory footprint | 小（純 shared） | 大（可能 spill global） |
| 適用問題規模 | 中小 | 中-大 |

搭配 tier 系統後，雖然單次 VRP search 變慢，但因為 VRP search 只在 fast tier 沒進步時才跑（不是每次迭代都跑），所以總時間還能控制。

---

## 3. 記憶體管理組

### 3.1 Block workspace 抽象（`6df9bd26` + `c22747ac`）

#### 改動位置

新增 `cpp/src/routing/utilities/block_workspace.cuh`（291 行 → 後續改 103 行 → 最終約 304 行）

#### 原因

CUDA shared memory 是 GPU 上最快的記憶體（per-block ~48-100KB），但容量有限。VRP solver 過去把所有 per-block 暫存（鄰居列表、cost 累加器、候選 swap 等）全塞進 shared memory，問題稍大就會 launch fail：

```
CUDA error: invalid argument
shared memory exceeds maximum (48KB / 100KB)
```

修法分兩條路：
1. **預先計算 workspace 需要多大**，超過就退到 global memory（慢但容量大）
2. **混合模式**：能塞 shared 的塞 shared，剩下的塞 global

#### 方法

`block_workspace_t` template class，封裝 workspace 分配：

```cpp
namespace cuopt::routing::detail {

// Policy:
//   - Global memory is ALWAYS pre-allocated (n_blocks × workspace_size bytes)
//   - shmem_cap = default_limit + opt_in_fraction*(optin_limit - default_limit)
//
//   Case A — workspace ≤ shmem_cap:    all in shared
//   Case B — workspace ≤ optin_limit:  request opt-in shared, all in shared
//   Case C — workspace > optin_limit:  partial shared + spill to global
//
template <typename T>
class block_workspace_t { ... };
```

`c22747ac` 後續細化了 Case B 跟 Case C 之間的決策：先拿能拿的 shared 上限，剩下的才走 global，避免「明明能塞 80% shared 但因為塞不下全部就全部走 global」的浪費。

#### 原理

CUDA 的 shared memory 有兩個 limit：
- **Default per-block limit**：48KB（compute capability 9.0 之前的預設）
- **Opt-in maximum**：每個 SM 不同，H100/H200 可以拿到 ~228KB per block

要拿超過 default 的需要 `cudaFuncSetAttribute(kernel, cudaFuncAttributeMaxDynamicSharedMemorySize, X)` 主動 opt-in。新的 workspace 抽象自動處理這個 opt-in 過程。

Global memory 慢一個 order of magnitude（~500 cycles vs ~30 cycles），但容量是 GB 級，永遠夠用。Spill 策略是 trade-off：寧可慢一點也不要 fail。

#### 影響範圍（`64f6f447`，下面介紹）

這個抽象一發布，30+ 個 kernel 改用它，等於整個 VRP solver 都獲得 graceful degradation 能力。

---

### 3.2 Shmem → Global fallback 大規模套用（`64f6f447`）

#### 改動位置

30+ 個檔案，涵蓋：
- `cpp/src/routing/crossovers/` — optimal_eax, ox kernels, ox recombiner
- `cpp/src/routing/diversity/` — diverse_solver
- `cpp/src/routing/ges/` — fragment ejections, eject until feasible, execute insertion, lexicographic search, squeeze
- `cpp/src/routing/local_search/` — breaks insertion, compute insertions, cycle finder, two_opt, vrp search...

#### 原因

`block_workspace_t` 抽象有了之後，需要把它套用到所有舊有 kernel 上。否則只有新寫的 kernel 受益，舊的還是會在大問題上炸。

#### 方法

對每個會用到 per-block workspace 的 kernel：
1. 改 kernel signature：傳入 `block_workspace_t<T>::view_t` 而不是直接的 `T*`
2. 改 launch 端：在 host 預先 query GPU shared memory limit，計算 workspace size，決定 shared / global / 混合
3. 改 kernel 內部：透過 workspace view 取得指標，不關心底層是 shared 還是 global

例如 `compute_insertions.cu`：
```cpp
// 舊版：
__global__ void kernel(...) {
    extern __shared__ T workspace[];  // 寫死 shared
    ...
}

// 新版：
__global__ void kernel(block_workspace_t<T>::view_t ws, ...) {
    T* data = ws.get();  // 可能是 shared，可能是 global，可能是混合
    ...
}
```

#### 原理

這是典型的「先抽象 → 再大規模重構」流程。先確保抽象的 interface 正確（`6df9bd26` + `c22747ac`），再把它推到全 codebase（`64f6f447`）。

#### 對比

| | 舊版 | 新版 |
|---|---|---|
| 寫死位置 | shared memory | 動態決定 |
| 大問題行為 | launch fail | 跑慢一點但會跑 |
| Small problem 性能 | 快（純 shared） | 一樣快（也是純 shared） |
| H100/H200 利用 | 沒用 opt-in | 自動 opt-in 拿到更多 shared |
| 程式碼複雜度 | 簡單 | 多了 workspace 抽象 |

---

### 3.3 Launch bounds 避免資源錯誤（`2a765170`）

#### 改動位置

`cpp/src/routing/local_search/vrp/vrp_search.cu`，11 行新增、6 行刪除

#### 原因

CUDA kernel 編譯時，nvcc 會根據 register usage / shared memory 估算每個 SM 上能同時 launch 多少 block。如果 kernel 用太多 register，可能會：
- Launch fail（編譯期警告，runtime 出現 `too many resources` 錯誤）
- 強制降低 occupancy（一個 SM 上同時 active 的 block 數變少）

`vrp_search` kernel 在 256 鄰居版本特別容易踩到這個 limit。

#### 方法

加 `__launch_bounds__(maxThreadsPerBlock, minBlocksPerMultiprocessor)` 註記：

```cpp
__global__ __launch_bounds__(256, 2)
void vrp_search_kernel(...) {
    ...
}
```

這告訴 nvcc：
- 「我這 kernel 最多用 256 threads/block」
- 「我希望每個 SM 至少能放 2 個 block」

nvcc 會用更激進的 register pressure 控制（spill register 到 stack）來滿足這個約束，避免 launch fail。

#### 原理

`__launch_bounds__` 是 CUDA 的 compile-time hint：
- 編譯器知道 thread block 上限後，可以做更精準的 register allocation
- 寧可 spill register 也要保證 launch 成功
- Spill 會讓 kernel 慢一點，但比 launch fail 好

#### 對比

| | 沒 `__launch_bounds__` | 有 `__launch_bounds__(256, 2)` |
|---|---|---|
| Register usage | nvcc 自由發揮 | 受限制 |
| Occupancy | 可能很低 | 至少 2 blocks/SM |
| Launch 風險 | 可能 fail | 不會 fail |
| 速度 | 視情況 | 略慢但穩 |

---

## 4. 邊界 case 修補組

### 4.1 Two-opt kernel 加 guard（`15ffdb89`）

`cpp/src/routing/local_search/two_opt.cu`，**只加一行**：

```cpp
if (idx_a >= route_len || idx_b >= route_len) return;  // (假設性質)
```

修補在某些邊界輸入下 two-opt kernel 會越界讀寫的 bug。沒這個 guard 時可能 silent corruption（無意義的 swap）或 GPU memory fault。

### 4.2 Soft time window route 上限放寬（`8869a57b`）

`cpp/src/routing/node/soft_time_node.cuh`，改一個常數：

```cpp
- static constexpr int max_route_size = X;
+ static constexpr int max_route_size = Y;  // 比 X 大
```

舊版的 soft time window 模式下，單條 route 長度上限太小，超過會直接拒絕該 route。對於 lot scheduling 這種「一台機器可能跑很多 lot」的場景特別重要。

放寬上限後，能處理更長的 route，但相對地 per-route memory 也會多。

---

## 5. 雜項清理組

### 5.1 移除 profiling 輸出（`19b5cbf8`）

`cpp/src/routing/local_search/local_search.cu` 的 `std::cout << ...` 拿掉一行。屬於開發階段的 debug print 殘留，production 不需要看到。

### 5.2 Benchmark / regular 設定統一（`924c76d8`）

`cpp/src/routing/local_search/vrp/vrp_search.cu` 拿掉 5 行 if/else 分支：

```cpp
- if (benchmark_mode) {
-     special_setting = X;
- } else {
-     special_setting = Y;
- }
+ special_setting = Y;  // 統一用 regular 的設定
```

避免 benchmark 結果跟一般使用體驗有差距，benchmark 表現不能反映實際。屬於工程整潔。

---

## 6. 對 lot scheduling 的綜合影響

你的 `lot_scheduling_demo.py` 使用：
- `set_order_weights`（weight，影響 WCT 目標）
- `set_order_due_times`（due time，影響 lateness 目標）
- `set_vehicle_order_cost`（machine preference）

三個都是 **VRP 路線（不是 PDP）**，所以這次更新**全部受惠**：

```
┌──────────────────────────────────────────────────────────────┐
│ 階段                舊版                  新版                │
├──────────────────────────────────────────────────────────────┤
│ Init                random              EDD greedy (due+weight)│
│                     起點 cost 高        起點 cost 低           │
├──────────────────────────────────────────────────────────────┤
│ Local search        隨機 operator       VND (fast→medium→slow)│
│                     混合執行            分層執行              │
├──────────────────────────────────────────────────────────────┤
│ VRP search          k=96 鄰居           k=256 鄰居            │
│                     範圍窄              範圍寬                │
├──────────────────────────────────────────────────────────────┤
│ 大規模 lot          shmem OOM crash     shmem→global fallback │
│                     無法執行            可執行（略慢）        │
└──────────────────────────────────────────────────────────────┘
```

### 預期效果（量化粗估）

| 指標 | 變化 |
|---|---|
| 首次有效解的時間 | ↓ 大幅減少（greedy init） |
| 最終解品質 | ↑ 改善（VND + 256 鄰居） |
| 同時間預算內迭代次數 | ↑ 增加（fast tier 便宜） |
| 大問題穩定性 | ↑ 改善（shmem fallback） |
| 中小問題速度 | ≈ 持平或略快 |
| Stdout log 量 | ↑ 變多（profiling 預設 ON） |

### 不一定總是更好

- 如果你的問題 due time 不是主導因素（純距離 / 純成本），EDD greedy 可能比 random 更差
- 256 鄰居在很小的 problem（< 50 nodes）反而浪費
- Tier 系統的 VND 結構假設 fast operator 跟 medium operator 找的鄰域**真的不同**，如果重疊太多就沒效率

建議：套完後跑你的 benchmark instance，比較 cost-over-time 曲線。

---

## 7. Build / 套用注意事項

詳細步驟見 `HOW_TO_APPLY.md`，重點：

### Build 失敗常見原因

1. **CMakeLists.txt 的 GCC 12 修補被洗掉**
   - 套 `patch -p1` 會把 `-Wno-nonnull -Wno-stringop-overflow` 拿掉
   - 套 `git merge` 不會（3-way merge 保留你的修改）
   - 失敗訊息：`error: ... -Werror=nonnull` / `-Werror=stringop-overflow`
   - 修：CMakeLists.txt 第 ~78 行加回那兩個 flag

2. **version_info.cpp 的 GCC 12 guards 被洗掉**
   - 同樣是 `patch` 模式會發生
   - 失敗訊息：`error: '__builtin_cpu_is' ... matching the supported CPU models`
   - 修：兩個 `graniterapids` / `sierraforest` 區塊外加回 `#if __GNUC__ >= 13` / `#endif`

### Build 完不會自動換版

- `__version__` 是讀 VERSION 檔，**rebuild 不會變**
- 真正載入的 `.so` 看 mtime / `os.path.realpath(libcuopt.__file__)`
- 確認新版有跑：找一個改過的 commit，加 `printf("BUILD MARKER\n")` 驗證

### Profiling 輸出

新版 `local_search.cu` 把 `#define CUOPT_PROFILE_FAST_SEARCH` 從 `0` 改 `1`，會多印：
```
[run_vrp_search_tier t=0] op=TWO_OPT wall_op=... cost=...
[run_vrp_search_tier t=1] exit full_set=... cost_entry=... cost_exit=...
```

如果嫌吵，改回 `0` 再 rebuild。

---

## 參考

- 完整 patches / diff：見此 repo 的 `scheduling-update.patch` / `scheduling-update.diff`
- 套用步驟：[`HOW_TO_APPLY.md`](HOW_TO_APPLY.md)
- Bundle 包：[`cuopt-scheduling-update-2026-05-19.tar.gz`](cuopt-scheduling-update-2026-05-19.tar.gz)
- Upstream 來源：https://github.com/NVIDIA/cuopt/tree/scheduling
