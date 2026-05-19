# cuOpt Scheduling 分支離線更新包

存放 NVIDIA/cuopt scheduling 分支的 git bundle 更新檔，供無法直接連到 GitHub 的離線伺服器使用。

---

## 可用更新

| 檔案 | 日期 | 內容 | Base commit |
|---|---|---|---|
| [`cuopt-scheduling-update-2026-05-19.tar.gz`](cuopt-scheduling-update-2026-05-19.tar.gz) | 2026-05-19 | 11 個新 commits（2026-05-05 之後）| 需要本地有 `889d1cbe` |

---

## 使用流程

1. 從線上機器下載：
   ```bash
   wget https://github.com/ccworkmail1212/cuopt-scheduling-updates/raw/main/cuopt-scheduling-update-2026-05-19.tar.gz
   ```
2. 帶到離線伺服器
3. 解壓 → 依照包內 `HOW_TO_APPLY.md` 套用

詳細指令見 [`HOW_TO_APPLY.md`](HOW_TO_APPLY.md)。

---

## 為什麼用 git bundle 而不是 patch

| | bundle | patch |
|---|---|---|
| Commit SHA 保留 | ✅ 完全一致 | ❌ 每次重新產生 |
| Parent/merge 結構 | ✅ 完整 | ❌ 線性化 |
| 之後再同步 | ✅ 可以接續產 bundle | ❌ 容易分歧 |
| 可讀性 | 二進位需用 `git bundle list-heads` | 文字可直接看 |

長期維護用 bundle，single-shot patch 看內容可選 patch。
