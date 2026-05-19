# 套用 NVIDIA cuopt scheduling 新 commits（2026-05-19）

## 包含內容

- `scheduling-2026-05-19.bundle` — 11 個來自 NVIDIA/cuopt scheduling 分支的新 commits（2026-05-05 以後）

### Commits 清單

| Commit | 內容 |
|---|---|
| d4aaf37c | Split the VRP operators into two tiers |
| a38ae654 | Use 256 neighbors in VRP search |
| 19b5cbf8 | Remove profiling output |
| 924c76d8 | Use same setting in benchmark mode and regular mode |
| 1d639c40 | Implement a greedy initial sol generation |
| 8869a57b | Increase the max route size in soft tw |
| 15ffdb89 | Add guards in two opt kernel |
| 2a765170 | Use launch bounds to avoid resource error |
| c22747ac | Use the shmem and then global if everything can't be fit in shared |
| 6df9bd26 | Missing commit |
| 64f6f447 | Use global memory when shared memory is not sufficient |

---

## 前置條件

離線 repo 必須有 commit `889d1cbe`（在 main 分支歷史裡）。可以先確認：

```bash
cd /path/to/cuopt
git log --oneline 889d1cbe -1
# 應該看到：889d1cbe missed commit
```

如果找不到，表示離線 repo 太舊，需要先同步 main 分支再試。

---

## 套用步驟

### 1. 把 bundle 檔放到離線 repo 旁邊

```bash
cd /path/to/cuopt
# 假設 bundle 在當前目錄
ls scheduling-2026-05-19.bundle
```

### 2. 驗證 bundle 可套用

```bash
git bundle verify scheduling-2026-05-19.bundle
# 必須看到：The bundle is okay
```

### 3. 從 bundle 把 commits 拉進來

```bash
git fetch scheduling-2026-05-19.bundle \
    refs/remotes/upstream/scheduling:upstream-scheduling-new
```

這會建立本地分支 `upstream-scheduling-new` 指向 `d4aaf37c`（最新 commit）。

### 4. 確認 commits 進來了

```bash
git log --oneline upstream-scheduling-new -12
# 應該看到 11 個新 commits + 你之前的 base commit
```

### 5. 合進你的工作分支

**選項 A：merge（保留分支結構）**
```bash
git checkout scheduling   # 或你目前在用的 scheduling 開發分支
git merge upstream-scheduling-new
```

**選項 B：rebase（線性歷史）**
```bash
git checkout scheduling
git rebase upstream-scheduling-new
```

### 6. 清理暫存分支

```bash
git branch -d upstream-scheduling-new
```

---

## 失敗排查

### `fatal: Repository lacks these prerequisite commits: 889d1cbe...`

離線 repo 沒有 base。先確認本地有沒有 `889d1cbe`：
```bash
git cat-file -e 889d1cbe && echo "OK" || echo "MISSING"
```

如果 missing，這個 bundle 在這個 repo 套不了。需要從另一個有完整歷史的 repo 重新產 bundle。

### Merge 衝突

通常是你之前在 cuopt 本地改過的檔案 upstream 也改了。例如：
- `cpp/CMakeLists.txt`（GCC 12 修補）
- `cpp/src/utilities/version_info.cpp`（GCC 12 修補）

手動解，跟一般 merge 衝突一樣。建議：
```bash
git status              # 看哪些檔案衝突
# 編輯衝突檔案
git add <已解決的檔案>
git merge --continue    # 或 git rebase --continue
```

### Rebuild 提醒

套完 commits 後，C++ source 改過，要重新 build：
```bash
docker run --gpus all --rm \
    -v $(pwd):/cuopt \
    -v cuopt-ccache:/root/.cache/ccache \
    workcc/cuopt-allinone:26.6 \
    cuopt-build
```
