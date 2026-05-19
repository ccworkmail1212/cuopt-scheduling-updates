# 套用 NVIDIA cuopt scheduling 新 commits（2026-05-19）

## ⚠️ 必讀：已知衝突

**`cpp/src/utilities/version_info.cpp`** 會衝突。

- 你之前為 GCC 12 加了 `#if __GNUC__ >= 13` 守衛（在 `graniterapids` / `sierraforest` 等 builtin 周圍）
- Upstream 這次**直接移除**了那些守衛，假設用 GCC 13+
- 套用後若你還在用 GCC 12，會出現 `__builtin_cpu_is("graniterapids")` 不存在的編譯錯誤

**解決**：套完之後，重新加回守衛。或在 merge 階段手動解衝突，保留你的 `#if __GNUC__ >= 13` / `#endif` 區塊。

詳見本檔最後一節「GCC 12 衝突手動修復」。

---

## 三種交付格式

| 檔案 | 適用 | 套用工具 | 保留歷史 |
|---|---|---|---|
| `cuopt-scheduling-update-2026-05-19.tar.gz`（內含 `.bundle`） | 完整 git repo，有 base commit `889d1cbe` | `git fetch` + `git merge` | ✅ 完整 SHA |
| `scheduling-update.patch` | git repo，base 不確定，但能 cherry-pick | `git am` | ❌ 新 SHA |
| `scheduling-update.diff` | 純 source code，沒 git | `patch -p1` | ❌ 無 commit |

---

## 方式 1：Bundle（推薦，離線端是完整 git repo）

### 1.1 確認前置條件

```bash
cd /path/to/cuopt
git cat-file -e 889d1cbe && echo "OK" || echo "MISSING base"
```

如果 MISSING，bundle 用不了，跳到方式 2 或 3。

### 1.2 套用

```bash
git bundle verify scheduling-2026-05-19.bundle    # 必須看到 "is okay"
git fetch scheduling-2026-05-19.bundle \
    refs/remotes/upstream/scheduling:upstream-scheduling-new
git log --oneline upstream-scheduling-new -12     # 確認 commits
```

### 1.3 合進工作分支（**先備份**，見下方）

```bash
git checkout scheduling                # 你的開發分支
git tag backup-before-update           # 記住目前位置，方便回退
git merge upstream-scheduling-new
```

### 1.4 回退（如果出問題）

```bash
git reset --hard backup-before-update
```

---

## 方式 2：git format-patch（git repo 但不確定 base）

```bash
cd /path/to/cuopt
git tag backup-before-update                  # 先記住目前位置
git am < scheduling-update.patch
```

**如果中途失敗**：
```bash
git am --show-current-patch          # 看是哪個 commit 卡住
# 解衝突後：
git add <conflicted-files>
git am --continue
# 或放棄全部：
git am --abort
git reset --hard backup-before-update
```

---

## 方式 3：`patch -p1`（離線端是純 source code，沒 `.git/`）

### 3.1 先 git init 當保險（強烈建議）

即使原本沒有 git，也建議先 init 一次當 snapshot，方便回退：

```bash
cd /path/to/cuopt
git init
git add -A
git -c user.email=local@offline -c user.name=local commit -m "v0: source before scheduling update"
```

之後任何時候要回退：
```bash
git reset --hard HEAD          # 回到 v0
git clean -fd                  # 清掉新增的檔案
```

### 3.2 用 patch 的內建備份

`patch` 本身可以自動產生 `.orig` 備份：

```bash
# 先預演，不真的改檔案
patch -p1 --dry-run < scheduling-update.diff

# 正式套，每個被改的檔案會留一份 .orig
patch -p1 -b < scheduling-update.diff
```

套用後檔案結構：
```
cpp/src/routing/foo.cu         ← 新版本（套了 patch）
cpp/src/routing/foo.cu.orig    ← 舊版本（patch 之前）
```

### 3.3 用 patch -R 反向套用（回退）

```bash
patch -p1 -R < scheduling-update.diff
```

`-R` 表示把 patch 反過來套，等於還原。前提是檔案沒被你進一步改過。

### 3.4 三層保險（最穩）

1. **tar 完整備份**：`tar czf cuopt-source-backup-$(date +%F).tar.gz cpp/`
2. **`git init` snapshot**：上面 3.1
3. **`patch -b`**：上面 3.2

回退順序：先試 `patch -R`，不行就 `git reset`，最後解 tar。

---

## GCC 12 衝突手動修復

套用任何方式後，編輯 `cpp/src/utilities/version_info.cpp`，把以下兩段：

```cpp
         : __builtin_cpu_is("graniterapids")   ? "Intel Core i7 graniterapids CPU"
         : __builtin_cpu_is("graniterapids-d") ? "Intel Core i7 graniterapids D CPU"
```

改回：

```cpp
#if __GNUC__ >= 13
         : __builtin_cpu_is("graniterapids")   ? "Intel Core i7 graniterapids CPU"
         : __builtin_cpu_is("graniterapids-d") ? "Intel Core i7 graniterapids D CPU"
#endif
```

以及：

```cpp
         : __builtin_cpu_is("sierraforest")    ? "Intel Atom Sierra Forest CPU"
         : __builtin_cpu_is("grandridge")      ? "Intel Atom Grand Ridge CPU"
```

改回：

```cpp
#if __GNUC__ >= 13
         : __builtin_cpu_is("sierraforest")    ? "Intel Atom Sierra Forest CPU"
         : __builtin_cpu_is("grandridge")      ? "Intel Atom Grand Ridge CPU"
#endif
```

不改的話，GCC 12 編譯會出現：
```
error: parameter 1 of '__builtin_cpu_is' must be a string constant matching the supported CPU models
```

---

## 套完之後

C++ source 改了，要重新 build：
```bash
docker run --gpus all --rm \
    -v $(pwd):/cuopt \
    -v cuopt-ccache:/root/.cache/ccache \
    workcc/cuopt-allinone:26.6 \
    cuopt-build
```

ccache 會讓沒改到的檔案直接命中快取，只重編真正受影響的部分。
