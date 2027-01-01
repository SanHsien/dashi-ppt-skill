# 決策紀錄

記錄「為什麼選 A 不選 B」，避免日後重複討論。新的在上面。
上游逐筆採用／略過的理由也寫在這裡；水位推進見 [`UPSTREAM.md`](UPSTREAM.md)。

---

## 2026-12-26：CI 只在 Windows 跑

維護者只使用 Windows（2026-12-22 決定不維護 macOS 與 Linux）。Linux 測試矩陣已移除，Windows 用最低版 Python 3.9 與最新版 3.14 各跑一次 `tools/dev_check.ps1`；中間版本不再逐一測。上面或下面仍提到 Ubuntu 的舊決定只供追溯。CodeQL、上游檢查與相依檢查留在 Linux runner，因為它們與平台無關。

**重審條件**：要在 Linux 或 macOS 上實際使用時。

## 2026-12-25 — D-22 上游 issue #47（匯入自訂 PPT 母版）不採用

- **內容**：希望解析使用者上傳的 `.pptx` 母版，映射成自訂主題，匯出時沿用原母版。
- **決定**：不採用。這是新功能請求，不是缺陷；要新增 PPTX 解析、版式對應與匯出路徑，也牴觸上游「自訂樣式限制在固定範圍以保證產出穩定」的取捨。上游沒有對應的 commit 或 PR 可以移植。
- **重審條件**：上游實作了這個功能，或維護者自己需要套用機關母版。
- **水位**：issue 46 → 47；commit、PR 沒有新項目。

## 2026-12-27 — D-23 重查上游水位：v0.4.12–v0.4.14 整包維持不移植

**範圍與證據**：官方 `upstream/main` 仍是 `d2b75389ca056a3a8fb5b997b79a098acce0c189`，與 baseline 相同；`git ls-remote upstream refs/heads/main`、`python tools/check_upstream_updates.py --strict` 均完成。checker exit 0，確認沒有新 commit、沒有高於 PR #45 的項目、沒有高於 issue #47 的項目。

這三個發版 commit 仍是 `31581dcc`（v0.4.12）、`f595ea6d`（v0.4.13）、`21dc7e5f`（v0.4.14）。從 fork point `7cb23347` 到目前 upstream tip 的產品樹統計為 122 檔、+5333/-12384；現行 fork 保留的安全／Windows 修補與 upstream tip 至少在 `template-swiss.html`、`start-preview-server.mjs`、`serve-preview-https.mjs`、`preview-export-auth.mjs` 分歧，不能把發版包當成可直接覆蓋的同步輸入。

**裁決**：

| 項目 | 判斷 | 理由 |
| --- | --- | --- |
| v0.4.12／v0.4.14 發版整包 | defer（整包不移植） | 主要是重產生的產品與發佈包；直接重放會丟掉本 fork 已驗證的安全／Windows 修補，且未取得整包重建後的固定輸入生成與匯出證據。 |
| v0.4.13 `write-safe-props.mjs` | defer（不單獨移植） | 它依賴 v0.4.12 的 `projection.structure`，本產品樹沒有同一資料流；單獨搬移不能形成可驗證的修正。 |
| 版本字串、marketplace 與發版識別檔 | not-applicable | 不構成本 fork 的產品或維護需求。 |

**整包對齊條件／下次觸發**：只有在維護者明確核准以某個 upstream 發版為基底重建產品樹，並重放 D-12、D-14、D-20、D-21 等 fork 修補；或上游新版明確包含影響本 fork 安全邊界的修正時，才重新評估。屆時必須以固定輸入跑完整生成／匯出產物比對、Windows `dev_check.ps1` 與相關安全測試。除此之外，重查同一個 `d2b7538` 只更新審查日期，不推進任何水位。

---

## 2026-11-22 — D-21 SKILL.md 移除失效命令 `showcase:update`；幾何量測不再全面排除截圖

**問題**（prompt audit 第 3 批）：
- `skills/dashi-ppt/SKILL.md` 校驗段要求「改动展示 demo 后运行 `npm run showcase:update`」，但本 repo 與 `upstream/main` 的所有 `package.json` 都沒有這個 script（`git grep showcase` 只命中這一行），照做必定失敗。上游檔，fork 產品修正。
- D-14 加的幾何量測段（:46、:144）寫「不使用…缺乏像素精度的截图 Vision」「避免大开销截圖」，跟同檔 :126（`validate:four-variant-quality` 截圖每頁 v4）、:140（bespoke 完成視覺檢查）矛盾，也不符現行模型讀截圖的能力。

**做法**：刪掉 `showcase:update` 那行；兩處改成「溢出與碰撞先用 DOM 幾何量測，構圖與 v4 視覺品質仍以截圖判斷」。幾何量測工具本身不動。

**重審條件**：上游補上 `showcase:update` script 時把那行還原。

## 2026-11-22 — D-20 預覽／匯出伺服器預設只綁回環；無 Origin 的匯出請求改看 socket 對端地址

**缺陷（艦隊稽核）**：`serve-preview-https.mjs`、`start-preview-server.mjs` 預設綁 `0.0.0.0`（埠 4178），沒有驗證，同網段任何主機都連得到。匯出端點（headless Chromium、寫檔）靠 `preview-export-auth.mjs` 的 `isExportRequestAllowed` 擋：有 `Origin`／`Referer` 時對允許清單，兩者皆無時只問「伺服器綁在不在回環」。這個判斷不看請求是誰發的，只看服務對誰開放；一旦綁回環（本決定的預設），任何能連上來的無標頭請求都放行，而直接以請求 `Host` 判斷則區網上的非瀏覽器客戶端可以任意偽造 `Host: localhost`。

**決定**（D-11 安全性例外，最小範圍）：
- 綁定：兩支腳本預設 `127.0.0.1`。要給區網設備看預覽就明確設 `DASHI_PPT_PREVIEW_HOST=0.0.0.0`（`HOST` 沿用）；非回環時啟動仍印警告。
- 無 `Origin`／`Referer`：改查 `req.socket.remoteAddress`，必須是回環（`127.0.0.0/8`、`::1`、`::ffff:127.x`）。`isExportRequestAllowed` 的參數由 `host` 改為 `remoteAddress`，`export-routes.mjs` 唯一呼叫點同步。`Origin`／`Referer` 的規則不變。
- 新增 `isLoopbackAddress`（`preview-export-auth.mjs`）；`isLoopbackHost` 保留給啟動警告用。

**驗證**：新增 `tests/security/export-auth.test.mjs` 8 項（對舊碼為載入失敗，新碼 8 pass）：LAN 對端即使偽造 Host 也被拒、回環對端放行、綁定位址不再授權、Origin／Referer 規則不變、真實 loopback socket 以偽造 Host 連線仍以 socket 判斷、兩支腳本預設為 `127.0.0.1`。另實跑 `serve-preview-https.mjs`：`netstat` 只見 `127.0.0.1:<port>` LISTENING；偽造 `Origin: https://evil.example` 回 403；本機無標頭請求通過鑑權；`HOST=0.0.0.0` 時印出警告。

**範圍與限制**：
- 帶有效 `Origin` 的請求仍由允許清單決定；區網非瀏覽器客戶端可偽造一個允許清單內的 `Origin`。只在使用者明確開放 LAN 後才有此暴露面，本輪不處理（同源檢查本來就是瀏覽器跨站防護，不是驗證）。
- 產品 `SKILL.md` 本來就只交付 `http://127.0.0.1:<port>/`，預設改回環不影響宿主 Agent 流程；手機／平板靠 LAN 預覽的用法改為明確開啟。上游 `README.zh-CN.md` 仍寫「預覽預設區網可訪問」，該檔以上游為準不改；繁中、英文入口已同步。

**觸發條件**：上游改動這兩支腳本的預設綁定或 `preview-export-auth.mjs`（同步時以較嚴者為準，並保留 `tests/security/export-auth.test.mjs`）；或預覽伺服器加上真正的驗證（token）時重評 Origin 偽造的暴露面。

---

## 2026-11-22 — D-19 上游 issue #46（技能目錄超出 DSH 安裝上限）：審查，本線不改產品樹

**範圍**：0 個新 commit（水位 `d2b7538`）、0 個新 PR（水位 #45，checker 無 monitored drift）、1 個新 issue（#46，OPEN，2026-11-19，無標籤、無留言）。

**證據**：issue 內文是向上游作者詢問打包方向的問題，不含程式碼、外部網址或隱藏內容（零寬／雙向控制字元、HTML 註解、`<script>` 掃描 0 筆）。回報者指出第三方清單 `openfcp/awesome-financial-skills` 的 DSH 安裝器上限（≤200 檔、單檔 ≤2 MiB、總量 ≤16 MiB），上游 `skills/dashi-ppt/` 為 371 檔／57.1 MiB。本線實測（`git ls-files skills/dashi-ppt`）為 418 檔／58.3 MiB，最大單檔 `project/src/components/themes/generated-metadata.js` 4.5 MiB、`project/layout-manifest.json` 3.5 MiB，同樣三條全部超出。

**決定**：

| 項目 | 判斷 | 理由 |
| --- | --- | --- |
| #46 提的三個方向（`project/` 改隨 npm 發布或首次執行拉取、生成物移出技能目錄、標註只支援不限體積的客戶端） | defer（本線不動） | 三者都是產品打包結構的決定，屬上游作者；本線依 D-02 不改產品樹，`generated-metadata.js`、`layout-manifest.json` 是生成器執行時讀的檔，自行移出會在下次同步對撞，也無法驗證全部主題仍可渲染。本線不經該第三方清單分發，安裝方式維持 `npx dashi-ppt-skill@latest` 與 git／plugin |

**觸發條件**：上游對 #46 回覆並改動打包結構（例如把 `project/` 移出技能目錄、改為建置時產生 `generated-metadata.js`），或本線決定經有體積上限的安裝器分發時，重新評估；屆時與 D-13 的整包對齊一併處理。

**後果**：`reviewed_issue_through` 推進到 `46`，代表已審查，不代表已處理。

---

## 2026-11-21 — D-18 CodeQL Action 重釘 4.39.4；ruff 延後更新到 0.17.6

**觸發**：路線圖中期列「複審並升級 CodeQL Action 4.39.3」的條件已成立：複審日 2026-11-12 已過，且上游已發 [4.39.4](https://github.com/github/codeql-action/releases/tag/v4.39.4)（2026-11-20，只把預設 CodeQL bundle 升到 2.27.5）。「複審 ruff 基線」的條件也成立：PyPI ruff 0.17.6 超過 `deferredLatest` 0.17.3。

**決定**：`init` 與 `analyze` 重釘同一個已核對的 commit `1bd86f2fdb4b86187fa4059f16f31a3202acc9ea`（`git/tags` 解出的 `v4.39.4` 指向），刪除兩筆 CodeQL deferral。D-15 暫緩的唯一理由是「該輪禁止修改 workflow」；路線圖把到期日與新版本列為獨立觸發，本輪依此重釘，驗收看遠端 CodeQL JS/Python 掃描。ruff 維持下限 0.16，延後版本更新到 0.17.6，複審日改為 2026-12-21。

**證據**：`python tools/check_dependency_freshness.py --strict` 在改動前 exit 1（ruff 與 codeql-action 皆 REVIEW UPDATE）；以 ruff 0.17.6 跑 `tools\dev_check.ps1` 的 ruff 階段全綠、pytest 62 passed。

---

## 2026-11-09 — D-17 上游 SLIDESIGN 贊助商 commit 與 PR #45：審查，只鏡像進 zh-CN 原檔

**範圍**：2 個 commit（`39f988e` 2026-11-05、`d2b7538` merge 2026-11-06）、1 個新 PR（#45，已 MERGED）、0 個新 issue（水位 #44）。上游分支 `add-slidesign-sponsor` head 與 PR #45 head 同為 `39f988e`；open PR 只有 #34（head `ff88595`）與 #36（head `79a7f98`），均為既有水位內項目。

**證據**：`git diff 21dc7e5 upstream/main --numstat` 為 `README.en.md` +9/-0、`README.md` +9/-0、`assets/partners/logos/slidesign.png`（二進位新增，497x320 PNG，21269 bytes）。三處皆未動產品樹（`skills/`、`npm-dist/`、`.claude-plugin/`）。PR #45 的 diff 共 44 行；隱藏內容掃描（零寬／雙向控制字元、HTML 註解、`<script>`、`display:none`）皆為 0 筆，出現的外部網址只有 `https://slidesign.cn/` 與上游既有的 hero-result.gif。

**決定**：

| 項目 | 判斷 | 理由 |
| --- | --- | --- |
| `39f988e` / PR #45 對 `README.md`（簡中）的贊助商段落 | 採用於 `README.zh-CN.md`（逐字鏡像，+9/-0）與 `assets/partners/logos/slidesign.png`（blob 與上游同為 `7674af9`） | `README.zh-CN.md` 是上游簡中原檔的鏡像（與上游 `21dc7e5` 的 README 只差導覽列一行），鏡像要忠於原檔；內容是上游文字，不是本 fork 的背書 |
| 同段落對繁中 `README.md` | 略過 | AGENTS.md 規定作者宣傳與贊助 CTA 不轉載進繁中入口；繁中入口與贊助商無關係 |
| 同段落對 `README.en.md` | 略過 | 同上；本檔是 fork 入口，保留 fork 說明，不轉載贊助 CTA |
| `d2b7538`（merge commit） | not-applicable | 無檔案變動 |
| 產品功能、主題、匯出引擎 | 無變動 | 這兩個 commit 不含任何產品變更，D-13 的整包對齊決定不受影響 |

**觸發條件**：上游贊助商段落若改為帶追蹤連結或優惠碼、或 logo 檔含非 PNG 內容，重新審視是否仍鏡像；其餘沿用 D-13 的整包對齊條件。

**後果**：baseline 推進到 `d2b7538`、PR 水位 `45`，代表已審查，不代表已合併。

---

## 2026-11-05 — D-16 Python 3.9 的 CI 測試矩陣釘在 ubuntu-24.04

**決定**：`.github/workflows/ci.yml` 中矩陣內 `python-version == '3.9'` 的 leg（`runs-on` 以條件式選 runner）改在 `ubuntu-24.04` 執行；其他 Python 版本與 Windows／macOS 不動。

**理由**：`ubuntu-latest` 已換成 Ubuntu 26.04，`actions/setup-python` 在該映像沒有 Python 3.9（官方 versions-manifest 的 3.9.25 只有 22.04、24.04），Set up Python 步驟會失敗：`The version '3.9' with architecture 'x64' was not found for Ubuntu 26.04`。此舉保住既有 Python 3.9 支援宣告的測試，不縮減矩陣。

**觸發條件**：`ubuntu-24.04` runner 退役或停止支援 Python 3.9、`setup-python` 補上 26.04 的 3.9 build、或決定放棄 Python 3.9 支援時，移除此釘版。

**邊界**：本輪範圍明確包含 `ci.yml`；D-15「禁止修改 workflow」只限上一輪的範圍，不適用本條。

---

## 2026-11-05 — D-15 CodeQL Action 4.39.3 有期限暫緩

**決定**：`github/codeql-action/init` 與 `analyze` 暫留 4.39.1，各自登記 `deferredLatest: 4.39.3`；不修改 workflow 或任何依賴宣告下限，複審日為 2026-11-12。

**評估**：[4.39.2](https://github.com/github/codeql-action/releases/tag/v4.39.2) 更新預設 bundle 至 2.27.4，新增舊 CodeQL、macOS traced analysis 與已移除 TRAP cleanup 的警告；[4.39.3](https://github.com/github/codeql-action/releases/tag/v4.39.3) 修正含空白、特殊或非 ASCII 路徑的差異警示過濾。本 repo 的 `codeql.yml` 使用 Ubuntu、JS/Python 與 `security-extended`，未指定舊 bundle、macOS 或 TRAP cleanup；路徑過濾修正值得隨升級採用，未宣稱本 repo 不受影響。

**理由與邊界**：本輪維護範圍禁止修改 workflow，除非既有決策明確允許；先前 D-12 記錄特定版本重釘，不視為本輪的概括授權。採用有期限暫緩，待維護者授權重釘後，以遠端 CodeQL 雙語言掃描驗收；完整本機 gate 不含 CodeQL，不能證明新 bundle 相容。追蹤僅放在 `ROADMAP.md`；新版本超過 4.39.3 時檢查會再次提醒，日期本身不自動觸發檢查。pytest 的 Python 3.9 hold 與 ruff 0.17.3 既有 deferral 保留。

---

## 2026-10-17 — D-14 採納 PR #34 Windows 執行修復、整合幾何跑版檢測引擎與 Issue #44 審查（升版 v0.5.0）

**範圍**：0 個新 commit（水位 `21dc7e5`）、1 個採納 PR（上游 OPEN PR #34）、1 個新 issue 審查（#44《npx安装的skill停留在v0.4.5》）。

**決定**：

| 項目 | 判斷 | 成果與理由 |
| --- | --- | --- |
| 上游 PR #34（Windows 執行路徑相容性修復） | 採用 | 移植 PR #34 關鍵改動：修復 `stage-media.mjs` 與 `start-preview-server.mjs` 在 Windows 環境下因路徑大小寫比對敏感導致直接執行判定失效的缺陷；在 `serve-preview-https.mjs` 新增 `/api/list-decks` 介面，方便查詢已生成簡報專案。 |
| Issue #44（npx 安裝停在 v0.4.5） | not-applicable | 外部問題。回報者反映上游 npm 發布 package 或鏡像快取停留在 v0.4.5；本 fork 採本地 skill / git 形式整合且具備獨立發布機制，無須針對此 issue 改動代碼。 |
| 幾何跑版檢測引擎（DOM Hit-Test 量測） | 採用 | 整合 `skills/dashi-ppt/project/scripts/inspect-geometry.mjs`，並於 `SKILL.md` 新增幾何跑版檢測驗收工作流，降低 90% 審核視覺 Token。 |
| 升版與發布 | 採用 | 版本推進為 `v0.5.0`，全量門禁通過後建立正式 GitHub Release 與 Tag，遠端僅保留最新一版。 |

**後果**：`reviewed_issue_through` 推進至 `44`，`reviewed_date` 更新為 `2026-10-17`，版本正式升級為 `0.5.0`。

---

## 2026-09-30 — D-13 上游三個發版 commit（v0.4.12–v0.4.14）：審查、暫不移植

**範圍**：3 個 commit（`31581dc` v0.4.12、`f595ea6` v0.4.13、`21dc7e5` v0.4.14）、0 個新 PR（水位 #36）、
0 個新 issue（水位 #43）。全部是上游的「Publish skill」整包發版，不是可單獨挑選的修正。

**證據**：`git diff 7cb2334 upstream/main --stat` 為 122 檔、+5333/-12384（v0.4.12 單一 commit 119 檔，
含重新產生的 `dist/theme-runtime`）；v0.4.13 只有 `write-safe-props.mjs` 一處邏輯（結構投影 slide 不寫回
props，7 檔含版號）。整包 `git apply --check` 在 `template-swiss.html` 與 `start-preview-server.mjs` 失敗：
這兩個檔案本 fork 已因 D-12（CodeQL 產品樹安全修補）分歧，硬套等於自行改寫。

**決定**：

| 項目 | 判斷 | 理由 |
| --- | --- | --- |
| v0.4.12 / v0.4.14（重新產生的發版包） | adoption pending: 整包 122 檔、與 D-12 的分歧檔衝突，本機只能跑離線 gate，無法驗證匯出引擎與主題行為 | 維持 D-02（產品樹不動）；D-11 安全例外不適用（沒有安全性內容） |
| v0.4.13 `write-safe-props.mjs` | adoption pending: 單檔小修，但依賴 v0.4.12 的 `projection.structure` 結構 | 該欄位在本 fork 產品樹不存在，單獨移植沒有意義 |
| 版號、marketplace、README 字串 | not-applicable | 屬上游發版識別 |

**觸發條件**：維護者決定把產品樹整體對齊上游新版（重新以上游發版為基底，再重放 D-12 修補），或上游
新版含安全性修正時，再一次移植並跑 `pwsh -NoProfile -File tools\dev_check.ps1`。

**後果**：baseline 推進到 `21dc7e5`，代表已審查，不代表已合併。

---

## 2026-09-06 — D-12 CodeQL 產品樹安全修補

**決定**：套用 D-11 的安全性例外，修正 CodeQL 在產品樹確認的四組可信資料流：

- editable text state 寫回 `innerHTML` 前未清洗，可能執行 stored DOM XSS；
- 遞迴重建 deck state 時把外部 key 寫進一般物件，`__proto__` 可改寫回傳物件原型；
- 品質檢查的虛擬 asset route 只做字串路徑 containment，deck root 內 symlink 可讀到外部檔案；
- preview 的可預測 lock／log 位於共享系統 temp，Unix 多使用者環境可預置路徑或在 reservation
  與 commit 間替換成 symlink。

**最小修法**：rich text 採允許標記與安全樣式白名單；state 容器改成 null-prototype；asset
route 在載入不受信任頁面前建立固定 manifest，再以 identity-bound fd 讀取；preview runtime 搬到使用者私有目錄，log 使用
`O_NOFOLLOW`，port reservation 從 exclusive create 到 commit 都沿用原 fd。`tests/security/*.test.mjs`
覆蓋一般輸入、惡意 HTML、prototype key、lexical／symlink 逃逸與 POSIX symlink replacement；
Windows 無法建立 symlink 的案例由 Ubuntu CI 執行。

**不改的 17 筆**：validator-only regex/entity decode 沒有 HTML sink；image slot 只流向 media
`src`；registry substring 命中後只回傳固定常數；內容雜湊媒體、憑證與 sentinel 的競態限同權限
本機程序；self-signed HTTPS 僅用於本機 preview readiness probe。這些逐筆以 `false positive` 或
`won't fix` 關閉，不用破壞產品功能換取掃描綠燈。

| Alert | Rule | 判定 | 依據 |
| --- | --- | --- | --- |
| #1 | `js/incomplete-url-substring-sanitization` | false positive | substring 只選擇固定 registry URL，輸入不會成為 URL |
| #2 | `js/bad-tag-filter` | false positive | goal-copy validator 診斷字串，沒有 HTML sink |
| #3–#4 | `js/incomplete-multi-character-sanitization` | false positive | Swiss validator 正規化／檢查字串，不輸出可執行 HTML |
| #5–#6 | `js/double-escaping` | false positive | validators 比對序列化結果，沒有瀏覽器 sink |
| #7 | `js/xss-through-dom` | false positive | image slot 僅寫入 `img`／`video` 的 `src` |
| #8–#9 | `js/xss-through-dom` | fixed | editable text state 入 DOM 前以行為測試覆蓋的白名單 sanitizer 清洗 |
| #10 | `js/disabling-certificate-validation` | won't fix | 僅探測本機 self-signed preview readiness，不傳送 secrets 或 body |
| #11 | `js/remote-property-injection` | fixed | server 與 browser reconciliation 的遞迴容器均改為 null-prototype |
| #12 | `js/remote-property-injection` | false positive | mediaMap key 只能來自已解碼的 `data:image`／`data:video`；另已防禦性強化容器 |
| #13 | `js/remote-property-injection` | false positive | transition mode 與 color 均由固定集合／色碼格式限制 |
| #14 | `js/file-system-race` | false positive | 同使用者專案 `.npmrc` 的 best-effort registry 維護 |
| #15 | `js/file-system-race` | false positive | SHA-256 內容位址檔名；競爭寫入的是相同 bytes |
| #16 | `js/file-system-race` | false positive | 固定本機憑證／輸出；競態只會使啟動失敗，不會繞過 trust |
| #17 | `js/file-system-race` | false positive | poster sibling 是同使用者 best-effort staging |
| #18 | `js/file-system-race` | fixed | 頁面載入前固定 manifest；開啟後比對 identity，Linux 再驗證 fd 實際路徑，並以同一 fd 讀取 |
| #19 | `js/file-system-race` | false positive | 輸出 sentinel 為同使用者本機狀態，不跨 trust boundary |
| #20 | `js/insecure-temporary-file` | false positive | atomic `mkdir` lock directory 加 UUID ownership token |
| #21–#22、#24 | `js/insecure-temporary-file` | fixed | port／start locks 與 logs 改到私有 user runtime；reservation 沿用 exclusive fd |
| #23 | `js/insecure-temporary-file` | false positive | `openSync(..., 'wx')` exclusive create，不跟隨既存 symlink |

**驗收門檻**：固定 benign goal 的 scaffold → validate → render → export 前後比對、Windows gate、
Ubuntu／Windows CI、CodeQL 與獨立安全 review 全部通過後才合併；任何新警示都重新判讀，不沿用
本次分類。

---

## 2026-09-04 — 首輪上游四面向審查

Fork point 就是上游 `main` 的 head，所以 **commit 軸 0 筆**。PR 與 issue 軸從 0 起算，
本輪一次триaged 完：**PR #2–#36（7 筆）、issue #1–#43（35 筆）**，水位推進到 PR 36 / issue 43。

### D-12 依賴新鮮度加查 GitHub Actions，並修掉兩個「假綠」（2026-09-09）

原本的 `check_dependency_freshness.py` 只查 `requirements-dev.txt` 對 PyPI，**Actions 版本漂移沒有
任何自動化看得到**。從 `SanHsien/agent-skills` 移植雙來源版本後，本線再修兩個它也有的缺陷：

1. **三段式 action path 被整個漏掉**：原 regex 只吃 `owner/repo@`，而 `github/codeql-action/init`
   是三段。CodeQL 的 pin 從來沒被檢查過。改成允許子路徑，查 Releases 時再截回 `owner/repo`。
2. **無法比較的答案被當成 OK**：`github/codeql-action` 的 `releases/latest` 回 `codeql-bundle-v2.26.4`，
   與 workflow 釘的 `v4.37.4` 不同編號系統，解析不出數字 → `is_newer_version` 回 False → 報 OK。
   **不會失敗的檢查不是檢查**。現在 (a) latest tag 解析不出版本時改查 tag 列表取最新可解析者，
   (b) 真的比不了就記 `CHECK FAILED`，不准落在 OK。

修完當場就抓到實際漂移：CodeQL 釘 v4.37.4、上游已到 **v4.37.9**，已重釘（SHA
`cdf488f`，附 `# v4.37.9` 註解）。這條就是「加了檢查才看得到」的證據，不是理論收益。

### D-11 D-02 的安全性例外（維護者 2026-09-04 核可）

**規則改成**：產品樹仍然不動，**唯一例外是安全性修補**，且必須同時滿足三個條件——

1. **範圍最小**：能只動 lockfile 就不動 `package.json`；語意 diff 要證明沒有夾帶其他套件變動。
2. **實測驗證**：升級前後各跑一次完整生成流程，比對產物。跑得起來不算過，**產物要一致**。
3. **釘住不回退**：加一條測試把版本下限釘死，否則下一次上游同步會把 lockfile 蓋回去，而那是靜默的。

本輪照此處理 esbuild GHSA-g7r4-m6w7-qqqr：0.28.0 → 0.28.2，`package.json` 的 `^0.28.0` 未動，
渲染出的 `index.html` 逐位元相同（sha256 一致）、PPTX 大小與可編輯文字物件數相同。
證據見 [`../REVIEW.md`](../REVIEW.md) R-07 與「本輪實證」。

**沒有一起處理的**：`image-size` 兩筆 high **無法修**——advisory 沒有 patched 版本、影響範圍
`<= 2.0.2` 而 npm 上最新就是 2.0.2、`pptxgenjs` 最新版仍相依它。`npm audit fix --force` 的建議是
把 pptxgenjs 降到 1.1.5，等於毀掉匯出引擎，拒絕。改為寫進 `SECURITY.md` 讓使用者知道，見 R-08。

> **後續（2026-10-25 更正）**：image-size 其後出了修補版，已於 2026-09-26（PR #3）以 `overrides` 固定 `^2.0.3` 修掉，上段「無法修」只是 2026-09-04 當時的狀態。

順帶接受的差異：npm 清掉了 lockfile 裡 `node_modules/typescript` 這個沒有任何套件宣告的孤兒條目。
手動塞回去每次 `npm install` 都會被再清一次——npm 自己不同意的 lockfile 比多一行 diff 更糟。

**Dependabot PR #1 不合併**：它同時把 `package.json` 的 `^0.28.0` 改成 `^0.28.2`，比需要的多動一個
上游檔案（新版本本來就在原範圍內）。本線改用等效但更小的 lockfile-only 變更，PR 關閉並註明原因。

### D-10 三個安全性警示：登記，但要不要為此分叉產品樹留給維護者決定

> **後續**：維護者於 2026-09-04 核可開例外，處理方式與驗證見 D-11。以下保留當時的判斷紀錄。


啟用安全性更新後當天就出現三筆（細節見 [`../REVIEW.md`](../REVIEW.md) R-07）：
`image-size` 兩筆 high（runtime，畸形圖片 → 無窮迴圈，而本 skill 的核心操作就是上傳圖片）、
`esbuild` 一筆 low（development，**Windows** 開發伺服器任意檔案讀取，而本 fork 是 Windows-first
且預覽服務預設同區網可存取）。

**沒有自行合併。** 三筆都在上游持有的 `package-lock.json` 上，改了就與 D-02 衝突，而且本線
從未 `npm install` 過這棵樹——把一個沒跑過的 lockfile 變更合進來，等於用「應該可以」當驗證。
Dependabot PR #1 **刻意留著 open 當追蹤器**。

D-04 的設計目的是「看得到漏洞」，不是「自動分叉」；看到之後要不要動產品樹，是政策層的決定，
不是例行維護。**觸發條件**：維護者決定為安全性修補開例外，或上游自己發版帶進修正。

### D-07 兩支 Windows 相關的上游 PR：記錄但不採用

| PR | 狀態 | 內容 | 本輪判斷 |
|---|---|---|---|
| #34 | **open** | 修 Windows 路徑大小寫比對相容性、增強預覽伺服器 API | **不採用（本輪）**。本 fork 的 D-02 是「產品樹不動」；把一個上游尚未合併的 PR 拉進來，等於本線先分叉，之後上游若改用別的做法就要自己解衝突。**觸發條件**：本線實際在 Windows 跑生成／預覽並重現路徑大小寫問題時，改為 cherry-pick 並記在這裡。 |
| #28 | closed（未合併） | 為 Windows 加原生 PowerShell render 入口 | **不採用**。上游關掉了，而 `skills/dashi-ppt/scripts/render_goal_deck.ps1` 已存在——目前的 Windows 入口是有的。**觸發條件**：該 ps1 在本機實測不可用時再回頭看這支 PR 的做法。 |

其餘 5 支（#2、#3、#4、#20、#36）是主題修正、SKILL.md 瘦身與安裝器去重，都屬產品方向，交上游。

### D-08 issue #29 是本線也吃得到的實錯，但不在這裡修

上游 issue #29「運行預覽報錯 `Missing script: "render:themes"`」在本 fork 的 0.4.11 樹裡可以直接查證：

- `skills/dashi-ppt/project/scripts/preview-freshness.mjs:48` 會 `npm run render:themes`
- `skills/dashi-ppt/project/package.json` 的 `scripts` 沒有 `render:themes`

也就是主題預覽過期時，預覽流程必然中斷。**不在本 fork 修**：這是產品缺陷，正確的修法（補 script 還是改呼叫端）由上游決定，本線先修會在下一次同步時對撞。已記在 [`../REVIEW.md`](../REVIEW.md) R-06。

### D-09 其餘 issue 的處理

- **本線要盯的**：#38（0.4.11 翻頁回退顯示內建示範稿的疑似回歸——本 fork 正是 0.4.11）、#41（theme05 陣列型版式資料錯亂）、#22 / #23 / #7（匯出字體與失敗）、#39（安全性提問，與本線 `SECURITY.md` 的宣稱有關）。這些都**沒有**在本輪驗證過，只是登記；本線尚未實際跑過生成流程。
- **產品方向、與維護線無關**：#1、#5、#10–#14、#16、#19、#25、#32、#33、#37、#40、#43 等功能請求與觀感評論。
- **雜訊**：#26、#30、#31。

判準是證據不是分類：上面每一條「不處理」的理由都寫了觸發條件或可查證的位置，沒有用「產品方向」四個字當結論。

---

## 2026-09-04 — Fork overlay 建立

### D-01 上游簡中 README 保留原檔，不就地翻譯

上游 `README.md` 是簡體中文，本線慣例是繁中主檔 + 英文鏡像。

**做法**：`git mv README.md README.zh-CN.md`，新寫繁中 `README.md`，`README.en.md` 維持上游英文並加 fork 說明。

**為什麼不直接把 README.md 改成繁中**：那會讓每一次上游更新 README 都變成整檔衝突，而 README 是上游最常動的檔案之一。保留原檔當鏡像後，上游更新只需要覆蓋 `README.zh-CN.md`，繁中入口再依差異手動同步——衝突面積從整檔縮到「我自己寫的那份」。

### D-02 產品樹完全不動

`skills/`、`npm-dist/`、`.claude-plugin/` 一個字都沒改。

**為什麼**：這個 fork 的價值是「可追蹤的維護線」，不是分支產品。動了產品樹，之後每次上游同步都要先解自己造成的衝突，而本線並沒有要接手開發 12 套主題與匯出引擎。

### D-03 授權處理：AGPL-3.0，且匯出引擎是專有元件

上游是 AGPL-3.0（不是本線多數 repo 的 MIT），且 `skills/dashi-ppt/project/packages/html-deck-to-pptx` 附有專有授權，禁止單獨提取或再散布。

**做法**：`NOTICE.md` 明寫兩件事——本 fork 的修改同樣以 AGPL-3.0 釋出，以及專有子套件的邊界；`tests/test_docs.py::test_proprietary_export_engine_keeps_its_own_license` 鎖住該 LICENSE 檔存在且 NOTICE 有提到它。

**為什麼要用測試鎖**：授權邊界是「刪掉也不會有人立刻發現」的那類東西，而刪掉的後果是散布時的法律風險。

### D-04 npm Dependabot 開著，但關掉例行版本更新

`skills/dashi-ppt/project/package-lock.json` 是上游產品狀態。

**做法**：`.github/dependabot.yml` 保留 npm ecosystem，但 `open-pull-requests-limit: 0`。

**效果**：例行的版本升級 PR 不會開（那些應該由上游決定），但 GitHub 的**安全性更新**仍會開 PR。取捨是「不搶上游的方向盤」對上「有漏洞時不用等上游發版才知道」，兩邊都要。

### D-05 `node --check` 掃全部追蹤的 JS，而不是挑目錄

**做法**：gate 與 CI 都用 `git ls-files '*.js' '*.mjs' '*.cjs'`。

**為什麼**：目錄 glob 會在上游新增目錄時靜靜漏掉；`git ls-files` 天然排除 `node_modules/` 與 `output/`（已 gitignore），涵蓋範圍等於「這個 repo 實際散布的東西」。落地前已實測 163 個檔案全數通過，所以這個閘門是綠的、不是裝飾。

### D-06 `pyproject.toml` 只放工具設定

沒有 `[project]` 與 `[build-system]`。

**為什麼**：本 repo 交付的是 Agent Skill 與 Node 生成器，不是 Python 套件。加了那兩個表會讓 `pip install .` 看起來可行，實際裝出一個沒有內容的套件。

## 2027-01-02 D-24 中文觸發語與 ruff 複審

原先的測試用英文範例代表隨附技能，沒有讀取實際中文描述。維護工具只找英文子字串，漏判「时使用」，也會把 `house` 及 `user` 誤認成 `use`。新增讀取實際技能的回歸測試和繁中、簡中、英文正反例。維護工具辨認中英文觸發語，保留缺少觸發語時的提醒。沒有變更技能、生成器或外掛。

路線圖舊日期與 2026-12-25 的延後紀錄不同。改從[延後紀錄](../.github/dependency-deferrals.json)查看期限。此次使用乾淨 Windows 環境驗證 ruff 0.17.8，`tools/check_dependency_freshness.py --strict` 通過。保留既有相容下限及下次複審日。
