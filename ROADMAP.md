# 路線圖

> 本 repo 後續工作的單一真相源。做完一項，就在同一個 commit 刪掉那一列；新工作只加在這裡。
> 現況段的數字是 2026-12-27 依 fork `main` `bce63162b8ce` 與官方 upstream 重查的快照；開工前仍先重查 GitHub。

## 現況

上游 `chuspeeism/dashi-ppt-skill`（AI Agent 的 PPT 技能）的維護 fork（public，非 GitHub fork 關係，但有上游遠端）。2026-10-29 健康快照：`CI`、`CodeQL`、`Dependency freshness`、`Upstream check` 預設分支最近一次皆 success；Dependabot 與 Code scanning 告警 0 筆；open PR 0 筆；issues 已停用（未查到 issue 數，不是 0）；最近 release 為 v0.5.0（2026-10-17）。2026-12-27 重查：官方 upstream `main` 仍為 `d2b7538`，上游檢查 exit 0，水位維持 `d2b7538`／PR 45／issue 47（`tools/upstream_baseline.json`）；v0.4.12–v0.4.14 整包不移植，無新增待審項。

2026-11-02 複查：`Dependency freshness` 的 [2026-11-01 執行](https://github.com/SanHsien/dashi-ppt-skill/actions/runs/41295066250) 因 ruff 0.17.3 超過已審版本 0.17.2 而 failure。已於暫存 venv 實測最新版 lint／測試，保留相容下限並更新 deferral（下次複審 2026-12-02）；詳細證據見 `REVIEW.md`。

## 近期：可以直接動手
| 項目 | 為什麼 | 驗收方式 | 建議執行者 | 證據 |
| --- | --- | --- | --- | --- |
| 目前沒有待立即執行的上游審查項目 | 依中期列出的明確觸發條件恢復 | 重新跑上游四面向 checker 並逐筆記錄 | Codex | `docs/DECISIONS.md` D-23 |

## 中期：等條件成立再做
| 項目 | 觸發條件 | 驗收方式 | 建議執行者 | 證據 |
| --- | --- | --- | --- | --- |
| 上游整包對齊 v0.4.12–v0.4.14 | 維護者明確核准以 upstream 發版為基底重建產品樹，或上游新版含影響本 fork 安全邊界的修正 | 重放 D-12、D-14、D-20、D-21 等 fork 修補；固定輸入生成／匯出產物比對、`pwsh -NoProfile -File tools\dev_check.ps1` 與相關安全測試全綠後才更新判決 | Codex | `docs/DECISIONS.md` D-13、D-23；`docs/UPSTREAM.md` |
| 複審 ruff 基線 | `.github/dependency-deferrals.json` 的 `revisit` 日（2026-12-21）到期，或 Dependency freshness 因 PyPI 超過 `deferredLatest` 而提醒；`revisit` 不會自動觸發任何檢查，只靠這一列追 | 決定升基線或延後：升則 ruff floor 與 `pyproject.toml` 同步、`ruff check` 與 `tools\dev_check.ps1` 綠並刪除該 deferral；延後則更新 `revisit` 與 `reason` | Codex | `.github/dependency-deferrals.json`；`REVIEW.md` ruff 基線複審（2026-11-02） |
| 補上 `render:themes` script 或改呼叫端 | 上游修好 issue #29（或維護者決定本線先分叉） | `skills/dashi-ppt/project/package.json` 有該 script 或 `preview-freshness.mjs` 不再呼叫它；主題預覽過期時流程不中斷；`REVIEW.md` R-06 回註 commit | Claude Sonnet | `docs/DECISIONS.md` D-08；`REVIEW.md` R-06；`skills/dashi-ppt/project/scripts/preview-freshness.mjs:48` |
| 升級測試基準（pytest 9 等需要新 Python 的依賴） | CI 矩陣不再測 py3.9（`.github/workflows/ci.yml:25`）時，才取消 `requirements-dev.txt:2` 的 `freshness-hold` 標記 | pytest 下限升到 9、移除標記、`CI` 全矩陣綠、`Dependency freshness` 綠 | Codex | `.github/workflows/ci.yml:25`；`requirements-dev.txt:1-2` |

## 刻意不做
| 不做什麼 | 理由 | 什麼情況下重新考慮 |
| --- | --- | --- |
| 單獨挑移植上游 v0.4.13 `write-safe-props.mjs` | 依賴 v0.4.12 的 `projection.structure`，本產品樹不存在，單移植無意義 | 僅在 D-23 的整包對齊條件成立時一併處理 |
| 在本線修產品缺陷（如 `render:themes`） | D-02 產品樹不動；正確修法由上游決定，先修會在下次同步對撞 | 見 D-08、D-10 的觸發條件 |
| 改寫歷史、強推或重接上游共同祖先 | 歷史已重建是已知事實，不是缺陷 | 不重新考慮 |

## 維護方式

上游節奏：每週一 `Upstream check`，failure 才動手；判決與水位見 [`docs/DECISIONS.md`](docs/DECISIONS.md)、[`docs/UPSTREAM.md`](docs/UPSTREAM.md)。依賴：每月 `Dependency freshness` 加 Dependabot；deferral 一律帶 `revisit` 日期。發版：有使用者可見變更才升版並建立 release。
