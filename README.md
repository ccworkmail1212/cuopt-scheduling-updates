# cuOpt Scheduling 分支離線更新包

存放 NVIDIA/cuopt scheduling 分支的更新檔（bundle / patch / diff 三種格式），供無法直接連到 GitHub 的離線伺服器使用。

---

## 2026-05-19 更新（11 個新 commits）

| 檔案 | 大小 | 用途 |
|---|---|---|
| [`cuopt-scheduling-update-2026-05-19.tar.gz`](cuopt-scheduling-update-2026-05-19.tar.gz) | 31KB | Bundle 包（含說明） |
| [`scheduling-update.patch`](scheduling-update.patch) | 198KB | `git am` 格式，含 commit metadata |
| [`scheduling-update.diff`](scheduling-update.diff) | 209KB | 純 unified diff，用 `patch -p1` 套（不需 git） |
| [`HOW_TO_APPLY.md`](HOW_TO_APPLY.md) | — | 三種方式的詳細步驟 + 衝突排除 |
| [`COMMIT_ANALYSIS_2026-05-19.md`](COMMIT_ANALYSIS_2026-05-19.md) | — | 每個 commit 的原因、方法、原理、新舊比較 |

⚠️ **已知衝突**：`cpp/src/utilities/version_info.cpp` 跟你的 GCC 12 修補衝突，套完要手動加回 `#if __GNUC__ >= 13` 守衛。詳見 `HOW_TO_APPLY.md`。

---

## 如何選格式

| 離線端狀態 | 建議格式 |
|---|---|
| 完整 git repo，有 base commit `889d1cbe` | `.tar.gz`（bundle）— 保留完整 SHA |
| 完整 git repo，但 base 不確定 | `.patch`（git am）— 跨 base 也能套 |
| 純 source code 沒 `.git/` | `.diff`（patch -p1）— 不依賴 git |

---

## 下載

從線上機器：
```bash
# 看你選哪種
wget https://github.com/ccworkmail1212/cuopt-scheduling-updates/raw/main/cuopt-scheduling-update-2026-05-19.tar.gz
wget https://github.com/ccworkmail1212/cuopt-scheduling-updates/raw/main/scheduling-update.patch
wget https://github.com/ccworkmail1212/cuopt-scheduling-updates/raw/main/scheduling-update.diff
```

---

## 回退保險

無論用哪種格式，**套用前一定要備份**：

```bash
# git repo：
git tag backup-$(date +%F)

# 非 git：
tar czf cuopt-backup-$(date +%F).tar.gz cpp/

# 或先 git init 一次當 snapshot：
git init && git add -A && git commit -m "v0"
```

`patch -p1` 還支援 `-b` 自動產生 `.orig` 備份檔，以及 `-R` 反向套用回退。詳見 `HOW_TO_APPLY.md` 3.2 / 3.3。
