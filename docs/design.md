# firstsun-bot 新設計規格

- 日期：2026-12-22
- 狀態：待使用者確認（確認後更新 firstsun-bot issue #1 規格，再開始 scaffold）
- 前置文件：`github-issue-audit-2026-12-22.md`（issue 盤點）、`firstsun-bot-audit-2026-12-22.md`（舊版盤點）
- 性質：本文件只定義設計，不含實作；未經使用者點頭不寫入 repo

---

## 1. 目標與非目標

### 目標

1. 使用者用 chat 討論需求，**不管理 issue**。issue 只是 agent 之間的交接格式，狀態全部自動維護。
2. 使用者只做兩個決策：**核准 spec**、**merge PR**。例外情況（blocked）彙總後才找使用者裁決。
3. 開發與 review 之間的來回全自動，使用者不當傳令兵、不盯進度、不按一排核准卡。
4. 多家 agent 訂閱額度當一個池子用：誰額度夠派誰，不一家燒完閒置、另一家滿額沒人用。
5. 成本與失控有硬上限：來回輪次、token 預算、平行衝突都有規則擋，超限停下回報，不默默燒。

### 非目標

- **不用 Dot**（使用者實測太笨，不適合需要判斷力的角色）。
- **不用 ChatGPT 排程巡邏**（排程太多、不好管理；ChatGPT 本人沒有被通知的入口）。
- **不買 API**。開發/review 都用訂閱制 CLI session（Claude Code、Antigravity、Codex）。因此不用 Vercel AI SDK——它適用於 API structured output；本設計用 zod 驗證 JSON 達到同等格式保證。未來若買 API，schema 可直接沿用。
- **不做對外服務**。訂閱帳號僅供個人 dev 用途，bot 不對外提供 agent 能力。
- **不碰 prod**。bot 與 agent session 沒有 prod 憑證，部署走既有 CI/CD，不經過 agent 的手。
- **不復活舊 harness**。`archive/legacy-harness/` 維持封存；GitHub Projects 降級為純顯示或退役，狀態真相是 stage label。

---

## 2. 角色

| 角色 | 是誰 | 職責 | 不做什麼 |
|---|---|---|---|
| 使用者 | 本人 | chat 講需求；核准 spec；merge PR；裁決 blocked 清單 | 不管 issue、不拖看板、不轉述 review 意見、不盯 session |
| ChatGPT | 訂閱對話 | 發想、寫 OpenSpec 規格 | 不做 review 通知（做不到）、不巡邏 |
| GitHub issue | 任務本體與進度 | stage label 狀態、OpenSpec change 路徑指標、blocked 原因；一個需求從生到死一個 issue | 不複製 spec 內容、不是給使用者看的待辦清單 |
| GitHub PR | 交付與決策 | spec PR（核准）與實作 PR（交付、review、CI）；使用者兩個決策點都在這裡 | 不管理進度（進度看 issue stage） |
| VM bot | heavendev01（主要開發機）上的服務 | 收 webhook event、派工、維護狀態/額度表/依賴圖、執行控制層規則 | 不產 plan、不自己找事做、沒事件完全安靜 |
| 開發 worker | Claude Code / Antigravity (agy)，同級 | 照 spec tasks 實作、開 PR、讀 review comment 修正 | 不改 spec、不默默偏離、不碰 prod |
| Reviewer | Codex（與開發者不同模型） | 對照 spec 逐項核對、結構化意見寫回 PR | 不自己改 code（只給意見） |
| 大可愛 (Muse) | 盯哨與彙總 | 盯流程狀態、彙總進晨間簡報、達門檻才通知（可 merge / 卡住 / blocked） | 不逐則吵使用者、不新增排程 |

**Issue 為主、PR 為交付（一對多）**：進度由 issue 的 stage label 管理，PR 是決策和證據。一個 issue 可以經過多個 PR（spec PR、實作 PR、重做 PR），PR 關了不代表任務結束，issue 關了才是。Stage 由 bot 依 GitHub 事件自動更新，agent 不碰 label；使用者想看進度永遠看 issue stage，不會出現兩個 PR 狀態矛盾。

派工原則：Claude Code 與 agy 是同級開發 worker，**依 token 額度誰夠派誰**；額度都夠時看任務類型（前端/視覺偏 agy、長任務偏 Claude Code）。Codex 保留 review 角色以確保與開發者不同模型；Codex 額度見底時，由未參與該任務開發的那家代打 review。

### 2.1 部署落點與既有架構（2026-12-22 經 firstsun-mcp 驗證）

- **部署落點：heavendev01 是主要開發機**，bot 與 agent session 直接跑在 heavendev01，不另外開 VM；agent CLI 的登入與工具鏈都在該機。
- **firstsun-mcp 聚合**（infra/工作，與個人生活用的 yao-mcp 分開）：anas-mcp（analytics：GA4/GSC/Bing/Clarity）、gitea-mcp（自架 Gitea，唯讀）、grafana-mcp、windmill-mcp（workspaces：admins / general / infra）。
- **監控平台**：VictoriaMetrics 中央儲存（arm-us-01）+ 3 個 vmagent 分散收集（amd-01 / arm-us-01 / nas-01）+ Loki 日誌；Grafana 有 8 個 dashboard folder（Availability & Alerts、Hosts & Hardware、Docker & Containers、Network & Proxies、Databases & Cache、Websites & Applications、Monitoring Platform、Shared Panels）。設計哲學：缺資料顯示 NO DATA / UNKNOWN，絕不顯示成健康的假 0——與 §7.0「證據才是真相」同一原則。
- **Tracker 雙軌**：GitHub + 自架 Gitea 並存。Provider 抽象層把兩邊的 webhook 事件正規化成同一種內部格式，bot 核心不分 tracker；Gitea 也有 webhook，格式類似。
- **監控融入**：bot 指標（額度用量、session 成功率、來回輪次）進 VictoriaMetrics，dashboard 加進 Grafana 的 Availability & Alerts folder，不另做監控頁；缺資料同樣顯示 NO DATA，不顯示假 0。
- **Windmill 評估項**：bot 骨幹有兩個候選——Windmill flow（webhook trigger、派工、狀態記錄現成，infra workspace 已在跑）vs 自寫 Node daemon。Vertical slice 動工前決定；無論選哪個，agent session 執行都在 heavendev01。

### 2.2 為什麼不用雲端 agent（2026-12-22 評估後決定）

評估過三條現成雲端路：GitHub Copilot Agent HQ（Copilot / Claude / Codex 在 GitHub 內 assign issue 開 PR）、Claude Code GitHub Action（`@claude` 或事件觸發，跑 GitHub Actions runner，可用訂閱 OAuth token）、Codex Cloud + `@codex review`（可用 ChatGPT 訂閱）。三者都能做到事件自動觸發（label / assign / PR 開出），不用使用者自己 `@`，模型、輪次上限、工具 allowlist、prompt 也都能在 workflow 設定。**結論：不用雲端，維持 heavendev01 本地 bot + 大可愛當大腦。** 使用者原話：「我反而覺得雲端設定麻煩，還會被綁定。」

不用雲端的理由：

- **設定量乘以 repo 數**：每個 repo 都要裝 GitHub App、放 workflow 檔、管 token secret；firstsun-dev 有 33 個 repo，就是 33 份要維護的設定。本地 bot 只設定一次，涵蓋所有 repo。
- **綁定**：workflow 格式、觸發方式、額度算法都由 GitHub 決定，平台改版就得跟著改；本地 bot 的流程規則（3 輪上限、預算、格式驗證、blocked 裁決）寫在自己的 code 裡，想改就改。
- **Credential 進雲端**：雲端 session 跑在 GitHub runner 上，code 與注入的 secret 在執行期間存在於第三方環境。就算只給測試憑證、prod 憑證永遠不進雲端，仍要做憑證分級與輪替，敏感 repo（如 infra-config）還得排除在外，形成兩套流程。本地跑憑證不出門，Infisical / Vaultwarden 與本機登入狀態現成可用。
- **Gitea 用不了**：自架 Gitea 沒有這些雲端整合，雲端方案等於 GitHub、Gitea 兩套流程；本地 bot 用 provider 抽象，兩邊同一套。
- **agy 進不去**：Antigravity 沒有 GitHub App 整合，雲端方案用不到 agy；本地 Claude Code / agy / Codex 三家都能跑，額度池統一調度。
- **不用多買訂閱**：Copilot 方案要另外付費；本地直接用現有 Claude / ChatGPT 訂閱登入，不買 API、不用 Copilot。

代價與取捨：本地要自己寫 bot 並維護，但範圍已縮小——**大腦是大可愛**（跟使用者討論需求、開票、寫 spec、推進 stage、彙總 blocked 與進度），bot 只做執行器（票狀態變化 → 開 session → 收結構化結果 → 寫回 PR / issue），加上控制層。票（issue）是三方唯一的溝通介面：大可愛開票並推進狀態，bot 看票做事，使用者只核准 spec 與 merge。之後若雲端方案的設定成本或綁定問題消失，再重新評估；在此之前不重複討論。

---

## 3. 流程（文字版流程圖）

```
使用者 ──chat 討論需求──▶ ChatGPT 發想、寫 OpenSpec
                              │
                              ▼
                    開 spec PR（只有 openspec/changes/<name>/ 的 md）
                    bot 自動建 issue 連結 change 路徑，標 stage:spec
                              │
                              ▼
                    使用者 merge spec PR ＝ 核准          ★ 決策點 1
                    bot 標 stage:approved
                              │
                              ▼ webhook (pull_request.closed, merged)
                    VM bot 派工（查額度表選 worker）
                              │
                              ▼ 開開發 session（worktree 隔離）
                    Claude Code / agy 照 spec tasks 實作
                    · 步驟逐項對應 tasks，寫進 PR 描述
                    · 偏離 spec 寫「偏離說明」，不默默改方向
                    · 危險動作：allowlist 放行 / 真危險擋下標 blocked
                              │
                              ▼ 開 PR（Closes #N），標 stage:review
                    webhook (pull_request.opened)
                              │
                              ▼ 開 review session
                    Codex 對照 spec 逐項核對
                    · 結構化意見寫回 PR comment
                              │
                    ┌─────────┴─────────┐
                    │ 有意見 / CI 紅     │ review 通過 + CI 綠
                    ▼                   ▼
            開發 session 讀 comment 修正   大可愛通知使用者
            push → 自動 re-review          │
            （來回上限 3 輪，見 §7）        ▼
                                    使用者 merge    ★ 決策點 2
                                          │
                                          ▼
                                    change 歸檔 openspec/specs/，標 stage:done 關 issue
```

例外路徑（任一步發生都走這裡，不跳審核等使用者按）：

```
危險動作被擋 / spec 衝突 / 來回卡住 / 預算超支
        → 標 stage:blocked，寫明原因
        → 大可愛彙總，達門檻通知使用者裁決
        → 使用者裁決後標回對應 stage，流程續跑
```

---

### OpenSpec 住在 repo，issue 只放指標

OpenSpec 是 repo 裡固定結構的 md 檔案，不是貼在 issue 裡的文字：

```
openspec/
  changes/<name>/proposal.md   ← 為什麼做、做什麼
  changes/<name>/tasks.md      ← 拆解步驟
  changes/<name>/specs/        ← 規格細節
  specs/                       ← 已生效規格（實作 merge 後歸檔進來）
```

- Issue 不複製 spec 內容，只放 change 路徑指標和狀態資訊，避免兩邊不一致。
- Agent 讀規格是讀 repo 檔案；派工訊息給 change 路徑（見 §8.1 `spec_path`）。
- Spec PR 與實作 PR 分開（做法 A）：spec 先 merge 進 main，平行任務才看得到彼此規格；核准狀態以 spec PR 是否 merge 為證據，不靠 label 猜。使用者兩個決策點都是 merge PR，動作一致。
- 使用者核准 spec 時看的是大可愛整理的摘要（目標、tasks、不做什麼、風險取捨，見 §7.6），不用自己翻 repo。

---

## 4. Stage 狀態機

狀態真相是 issue/PR 上的 stage label，由 bot 自動維護；同一時間只允許一個 `stage:*` label。

| Stage | 意義 | 進入條件 | 離開條件（誰觸發） |
|---|---|---|---|
| `stage:spec` | spec PR 已開，等使用者 merge 核准 | spec PR 開出，bot 自動建 issue | 使用者 merge spec PR → `stage:approved`；關閉 spec PR/issue（不做） |
| `stage:approved` | spec PR 已 merge，等派工 | spec PR merged webhook | bot 派工成功 → `stage:dev`；派工被擋（額度/衝突）→ 留在 approved 排隊 |
| `stage:dev` | 開發 session 進行中（含修正來回） | bot 開 session | PR 開出 → `stage:review`；卡住/超支 → `stage:blocked` |
| `stage:review` | 等 review 或 re-review | PR 開出 / push 更新 | review 通過且 CI 綠 → 等使用者 merge（維持 review，加 `ready-to-merge`）；有意見 → 回 `stage:dev` |
| `stage:blocked` | 需要使用者裁決 | 危險動作被擋、spec 衝突、來回超限、預算超支、同一意見重複 | 使用者裁決後標回 `stage:approved`/`stage:dev`/`stage:review`，或關閉 |
| `stage:done` | PR merge，change 歸檔 | PR merged webhook | 終態 |

規則：

- 派工觸發是 spec PR merged 事件；stage label 由 bot 依 GitHub 事件自動維護，agent 不碰 label，使用者也不用動。
- 對應關係：`stage:spec`（spec PR 等 merge）→ `stage:approved`（spec PR 已 merge）→ `stage:dev`（實作 PR 開發中）→ `stage:review`（review 來回）→ `stage:blocked` → `stage:done`（實作 PR merge，關 issue）。
- 使用者手動改 stage label 視為直接指令，bot 照新狀態走（例如手動標回 approved 等於重派）。
- 舊版狀態機（Ready → Plan Written → Approved → Implementing → Review → Done）與此幾乎一對一，骨架沿用，載體從 Projects 欄位換成 label。

---

## 5. 事件清單

### 5.1 進來的事件（觸發 bot 動作）

| 事件 | 來源 | bot 動作 |
|---|---|---|
| spec PR merged | GitHub webhook `pull_request.closed` (merged, spec PR) | 標 `stage:approved` → 查額度/衝突 → 開開發 session |
| spec PR 開出 | webhook `pull_request.opened`（僅 openspec/ 變更） | 自動建 issue 連結 change 路徑，標 `stage:spec` |
| 實作 PR 開出 | webhook `pull_request.opened` | 驗證 Development 關聯（§7.7）→ 開 review session（Codex） |
| PR push 更新 | webhook `pull_request.synchronize` | 若上一輪 review 有未解意見 → 開 re-review session |
| review comment 新增 | webhook `issue_comment.created` / `pull_request_review` | 若 comment 是結構化 review 意見 → 開開發 session 修正（同一 session） |
| CI 結果 | webhook `check_suite.completed` / `workflow_run.completed` | 紅 → 開開發 session 看失敗原因修；綠 + review 通過 → 通知大可愛彙總 |
| PR merged | webhook `pull_request.closed` (merged) | 標 `stage:done`、歸檔 change、清 worktree/branch、更新額度表 |
| 使用者/大可愛直接指令 | chat 轉派工訊息 | 「把 X 派出去」「重跑 Y」等，唯一人工入口 |

### 5.2 出去的回報（bot 寫回 GitHub / 通知）

| 回報 | 去向 | 是否吵使用者 |
|---|---|---|
| stage label 更新 | GitHub issue/PR | 否 |
| session 結案回報（結構化 JSON 摘要） | PR 描述 / issue comment | 否 |
| review 意見（結構化） | PR comment | 否 |
| blocked 回報（原因 + 需要什麼裁決） | issue comment + 標 `stage:blocked` → 大可愛彙總 | 達門檻才通知 |
| 可 merge 通知 | 大可愛 → 使用者 | 是（決策點） |
| 額度/預算警告 | 大可愛彙總進晨間簡報 | 否（除非全部額度見底導致停工） |

### 5.3 安全邊界與 webhook 入口設計

- **入口走 Cloudflare Tunnel**：heavendev01 上的 cloudflared 主動 outbound 連到 Cloudflare，GitHub 打公開網址（如 `bot.firstsun.org/webhook`），Cloudflare 經既有通道轉入。機器不開任何 inbound port、不曝光 IP、防火牆不用開洞——服務不用「開放對外」，但 webhook 網址本質上公開可打，安全性靠驗證不靠藏匿。
- **防線三層**：
  1. **HMAC 簽章驗證（最重要）**：GitHub 用預設 secret 對 payload 簽章，bot 驗不過直接丟棄，偽造事件擋在這層。Gitea webhook 同理驗簽章。
  2. **Cloudflare WAF**：限制路徑、rate limit、只允許 POST（多帳號 IaC 管理，加規則即可）。
  3. **Bot 層**：只認自家 org/repo 的事件，其他一律忽略；事件只觸發派工檢查，不直接執行任何指令。
- **webhook 入口不用 Cloudflare Access**：GitHub 伺服器無法過 Access 的登入驗證。Access 是給人/agent 用的（MCP 入口走 Access），webhook 是機器對機器靠簽章，兩條路分開。
- 派工只認使用者與大可愛。
- heavendev01 上 bot 只有需要的 repo 權限；secret 走 env var / 既有 Infisical、Vaultwarden 管理，agent 碰不到 prod 憑證。
- repo 為 public，任何寫入內容不得含 secret；secret-scanning 把關沿用舊版設計。
- 沒事件完全安靜：不巡邏、不排程掃描、不自己找事做。

---

## 6. 派工與額度規則

### 6.1 額度表

bot 維護一張額度表，每家 agent 一列：

| 欄位 | 說明 |
|---|---|
| provider | `claude-code` / `antigravity` / `codex` |
| quota_remaining_est | 剩餘額度估計（不求精確，誤差容忍度高） |
| quota_reset_at | 額度重置時間 |
| session_usage_log | 每個 session 的用量估計紀錄（時間、任務、估計用量） |
| status | `available` / `low` / `exhausted` / `unavailable`（CLI 故障等） |

用量估計來源：session 結案回報的自報用量 + bot 以執行時間/context 大小粗估，取較大者。每次派工前查表，session 結束後更新。

### 6.2 選 worker 規則（開發任務）

1. 過濾掉 `exhausted` / `unavailable`；`low` 的只接小任務。
2. 剩餘額度夠的優先；兩家都夠 → 看任務類型（前端/視覺偏 agy，長任務/重構偏 Claude Code）。
3. 一家額度見底自動切另一家，使用者不用管。
4. 兩家都見底 → 任務留在 `stage:approved` 排隊，bot 通知大可愛彙總（停工才吵使用者）。
5. 同一任務失敗兩次 → 換一家試，不在同一家死磕燒 token。

### 6.3 Review 派工規則

1. 預設 Codex（與開發者不同模型，抓盲點）。
2. Codex 額度見底 → 由未參與該任務開發的那家代打（Claude 開發就 agy review，反之亦然）。
3. 禁止自己 review 自己：開發與 review 必須是不同 provider 的 session。

### 6.4 平行與序列

| 情況 | 規則 |
|---|---|
| 不同 repo 的任務 | 可平行 |
| 同 repo、互不相干的 issue | 可平行（worktree 隔離） |
| 同 repo 改到相同檔案 | 序列：bot 維護檔案鎖，後到排隊 |
| 依賴關係（A 沒 merge，B 不能開始） | 序列：bot 維護依賴圖，依賴未解不派工 |
| infra 類改動 | 一次一個，避免互相踩 |
| review 與開發不同 PR | 可平行 |

檔案鎖以 spec tasks 宣告的預計改動範圍為準；實際改動超出宣告範圍要在偏離說明交代，bot 據此更新鎖。

---

## 7. 控制層規則

### 7.0 第一原則：回報不可靠，證據才是真相

Agent 的自願回報不可信——可能格式亂掉、做完沉默、或回報做完其實沒做。設計預設回報不可靠，三層兜底：

1. **Wrapper 抓進程結束**：session 由 bot 開，外面包一層 wrapper，進程結束時自動收集 exit code、最後輸出、執行時間。Agent 不主動回報，進程結束本身就是回報。超時未結束 → watchdog 判定卡住，殺掉標 `stage:blocked`，不無限等。
2. **格式錯先修、修不好降級**：結案 JSON 解析/驗證失敗，bot 把錯誤丟回要求只重輸出格式（便宜，幾乎不燒 token），上限 2 次。仍失敗就降級：bot 從 GitHub 證據推斷狀態（PR 開了沒、branch 有無新 commit、CI 綠沒綠）。
3. **真相在 GitHub**：agent 說「做完了」不算數，PR 開出、CI 綠、review 過才算。回報只加速判斷（自認偏離哪裡、卡在哪），狀態機推進一律以 GitHub 事件（PR/CI/review 客觀狀態）為準。

三種壞情況對應：不回饋 → wrapper + 查證據；格式錯 → 重輸出 2 次後降級推斷；回饋是假的 → 不採信，以客觀狀態為準。最壞結果只是 bot 多查一次 GitHub，不會假死或誤判完成。

### 7.1 Loop 上限與進展判斷

- 開發 ↔ review 來回**上限 3 輪**（預設值，待使用者確認，見 §12）。第 3 輪還沒過就停，標 `stage:blocked` 給使用者裁決，不准第 4 輪自動開始。
- 每輪要有**進展**才准下一輪：review 意見數量減少，或 CI 從紅轉綠。無進展 → 停，標 blocked。
- **同一條意見出現兩次**（以結構化意見的 fingerprint 比對：檔案 + 違反的 spec 項 + 類型）→ 表示 agent 修不好或意見有爭議，直接停，標 blocked。
- 同一 issue 一天最多觸發 N 次 session（待使用者定，見 §12），超過排隊等明天或使用者放行。

### 7.2 Token 預算

- 每任務依大小分級預算（小修 / 中型功能 / 大型重構，金額/額度占比待使用者定，見 §12）。
- 超支就停下回報（標 blocked，寫明已用量與剩餘工作），不默默燒完訂閱額度。
- Context 節制：session 只讀需要的 spec 段落與相關檔案，不整包塞 repo 或整串討論——這是 token 浪費最大來源。
- Review 只看 diff + spec，不重讀整個專案；diff 越小 review 越便宜，反過來逼 PR 切小。

### 7.3 Session 重用

| 情況 | 規則 |
|---|---|
| 同任務修正來回（review 意見修正、CI 修復） | 同一 session，只餵新意見 + 相關 diff，不重播全部歷史 |
| 新任務 | new session |
| 換角色（開發 → review） | new session（且不同 provider） |
| context 太長開始變笨 | new session，以 spec + PR 現況重建 context |

### 7.4 偏離 spec 的處理

落差分三種，處理方式不同：

1. **Spec 沒寫到的實作細節**：agent 自行決定，正常發揮，看 PR 即可。
2. **Spec 寫了但做不到/做錯**：必須寫進 PR 的「偏離說明」，不准默默改方向；review 對照 spec 逐項打勾時一併審偏離是否合理。
3. **Spec 本身寫錯或與現實衝突**：agent 停下來標 blocked 回報，允許質疑規格，不只准照做；使用者裁決後改 spec 再續跑。

派工 prompt 固定要求：實作步驟逐項對應 spec tasks 寫進 PR 描述；對不上的步驟就是落差，必須在偏離說明交代。

### 7.5 危險動作（allowlist / blocked）

- allowlist 內的指令類別自動放行（範本見 §9），使用者不被逐次審核打擾。
- 真正危險的動作（刪檔、改 prod、碰 secret 等）直接擋下，標 `stage:blocked` 彙總給使用者裁決——**不是跳出來等使用者按核准**，是先擋住、有空再看清單。
- 使用者從「隨時待命按核准」變成「有空時看 blocked 清單」；剩下的裁決次數少，使用者反而會認真看。

---

### 7.6 Plan 認可方式

使用者核准的是 spec 邊界，不是逐字審 plan（plan 是 agent 的實作步驟）：

- 核准 spec 時看固定四項格式：**目標**（做完世界有什麼不同）、**tasks 清單**（每步可驗收）、**不做什麼**（明確排除範圍，防 agent 自作主張擴大）、**風險和取捨**（爭議選擇先標出裁決）。回 OK 代表四項認可。
- PR 描述附 **plan 對照 tasks 表**和偏離說明；對不上的步驟、spec 外改動就是落差，Codex review 先抓，使用者 merge 前掃一眼。
- 超出邊界（改 spec 沒提的檔案、動 infra、刪東西）bot 直接擋下標 blocked，不等 merge 才發現。
- 例外：**plan 先行模式**——對不放心的任務，agent 先產 plan 寫回 issue，使用者點頭才動手。預設不開，開了使用者又變回傳令兵。

### 7.7 Development 關聯強制建立

文字提及（comment 寫「跟 #123 有關」）不算關聯。GitHub Development 關聯（issue 右側 linked PR/branch）必須結構化建立：

- 派工時 bot 定 branch 名 `feat/<issue>-<slug>`，優先用 linked branch（API 指定 issue 編號建 branch），branch 與 issue 天生綁定。
- PR 描述必須含 `Closes #N` closing keyword，merge 自動關 issue。
- 實作 PR 開出後 bot 用 API 驗證 Development 關聯存在；缺失自動修復（補 PR 描述 `Closes #N`），不信任 agent 有寫。
- 關聯缺失會讓 issue 看不到交付、merge 不自動關、bot 查不到交付位置——所以驗證是 bot 的責任，不是 agent 的自覺。

### 7.8 執行層：官方 CLI 內建閘門（bot 不實作 agent loop）

限制機制不用自己發明，官方 CLI 的 headless 模式內建。Bot **不實作 agent loop**——理由來自 OpenHands 經驗：自寫 harness（OpenHands / SWE-agent 類）每步重送全部歷史、輸出不修剪、無預算閘門，token 燒得兇；且 harness 要接 API 按 token 付費，使用者不買 API，額度在訂閱裡，只有官方 CLI 吃得到訂閱額度，loop 也是原廠優化過的。

Bot 只做三件事：**組 prompt 和 flag、spawn session 收 JSON、累計額度判斷下一手**。最燒錢最難寫的 loop 層不自己寫。

Claude Code headless（`claude -p`）內建閘門與本規格控制層的對應：

| 官方 flag | 用途 | 對應本規格 |
|---|---|---|
| `--max-budget-usd` | 單次 session 花費上限，到了就停；訂閱制下美元數字是估算值，仍可當煞車控制單次任務吃掉的額度池 | §7.2 Token 預算（任務分級預算直接落成這個 flag） |
| `--max-turns` | 單次 session 輪次上限 | §7.1 Loop 上限（單 session 層；開發↔review 3 輪由 bot 計數） |
| `--model` | 模型分級，簡單任務用便宜模型 | §6.2 選 worker / 額度調度 |
| `--allowedTools` / `--tools` | 工具 allowlist，限制 session 能用的工具與指令 | §7.5 危險動作、§9 Allowlist 範本 |
| `--output-format json` | 結案結構化 JSON，含 `session_id`、用量、`total_cost_usd` | §8.2 結案回報的格式基礎，再加偏離說明欄位；用量欄位餵 §6.1 額度表累計 |
| `--resume <session_id>` | 同一 session 續用 | §7.3 Session 重用（修正來回只餵新意見 + diff） |
| `--strict-mcp-config` | 只載入指定 MCP，不把整台機器的工具定義塞進 context | §7.2 Context 節制 |

Codex 與 agy 也有類似 headless 模式與限制 flag，實作時逐家對齊同一組控制（預算、輪次、模型、工具範圍、結構化輸出、session 續用）；哪家缺哪個閘門，bot 在 wrapper 層補（例如超時 watchdog、用量事後累計），補不了的寫進派工規則避開。

---

## 8. 結構化 I/O：三種 JSON 格式

三種格式第一天就定好（zod schema 驗證），事後改格式最痛。格式不對 → bot 要求重輸出，不接受自由發揮的結案報告。未來買 API 時 schema 可直接沿用於 structured output。

### 8.1 派工訊息（bot → session）

```json
{
  "task_id": "blog#510",
  "type": "implement",
  "repo": "firstsun-dev/blog",
  "issue_number": 510,
  "spec_path": "openspec/changes/feed-direct-fetch/",
  "branch": "feat/510-feed-direct-fetch",
  "closes": "Closes #510",
  "budget_tier": "medium",
  "round": 1,
  "round_limit": 3,
  "allowed_paths": ["src/home/**", "public/_headers"],
  "session_mode": "new",
  "instructions": [
    "實作步驟逐項對應 spec tasks，寫進 PR 描述",
    "偏離 spec 寫偏離說明，不默默改方向",
    "結案輸出符合 session_report schema 的 JSON"
  ]
}
```

欄位說明：`type` ∈ `implement | fix | review`；`session_mode` ∈ `new | resume`（resume 時附 `session_ref` 與本輪新意見）；`allowed_paths` 為檔案鎖範圍。

### 8.2 Session 結案回報（session → bot）

```json
{
  "task_id": "blog#510",
  "status": "pr_opened",
  "pr_number": 511,
  "tasks_done": ["1.1", "1.2", "2.1"],
  "tasks_remaining": [],
  "deviations": [
    {
      "spec_item": "2.2",
      "description": "D1 刪表 migration 拆到後續 PR",
      "reason": "避免與 feed 直讀同 PR 風險疊加"
    }
  ],
  "files_changed": ["src/home/ExternalFeedsList.tsx"],
  "tests": { "ran": true, "passed": true, "command": "pnpm run check" },
  "usage_est": { "tokens_est": 85000, "duration_min": 22 },
  "next": "review"
}
```

`status` ∈ `pr_opened | fixed | blocked | failed | needs_decision`；`blocked`/`needs_decision` 必須附 `block_reason` 與 `decision_needed`。`next` ∈ `review | user_merge | user_decision | retry_other_provider`。

### 8.3 Review 意見（reviewer → bot → PR comment）

```json
{
  "task_id": "blog#510",
  "pr_number": 511,
  "verdict": "changes_requested",
  "spec_checklist": [
    { "spec_item": "1.1", "status": "pass" },
    { "spec_item": "2.2", "status": "deviation_accepted", "note": "拆 PR 合理" }
  ],
  "findings": [
    {
      "fingerprint": "src/home/ExternalFeedsList.tsx|spec-1.3|missing-error-handling",
      "file": "src/home/ExternalFeedsList.tsx",
      "line": 42,
      "spec_item": "1.3",
      "severity": "major",
      "type": "missing-error-handling",
      "description": "feed 抓不到時應不顯示區塊，目前會 throw",
      "suggestion": "fetch 失敗回傳 null 並隱藏區塊"
    }
  ],
  "round": 1
}
```

`verdict` ∈ `approved | changes_requested | blocked`；`severity` ∈ `blocker | major | minor`。`fingerprint`（檔案 + spec 項 + 類型）供 bot 比對「同一意見出現兩次」與進展判斷（findings 數量變化）。

---

## 9. Allowlist 範本

寫在 VM 的 agent 設定裡（Claude Code permissions / agy 對應設定），三家 worker 共用同一份原則：

**自動放行（信任類別）**

- 讀檔、搜尋、列目錄
- 跑測試、lint、build（repo 既有 scripts）
- git：status / diff / add / commit / push 到自己的 agent branch、開 PR
- 套件安裝（lockfile 內、既有依賴）
- 在 worktree 內建立/修改檔案（限 `allowed_paths` 範圍）

**擋下標 blocked（真正危險）**

- 刪除檔案/目錄（worktree 外一律擋；worktree 內大量刪除也擋）
- 改 prod 設定、部署指令、infra apply（terraform apply、kubectl 等）
- 碰 secret：讀取/輸出憑證、改 env、改 CI secrets
- git：force push、改 main、merge PR（merge 是使用者決策點）
- 改 CI workflow 檔（`.github/workflows/**`）——歷史上權限與風險都高，逐案裁決
- 網路外送：上傳檔案到第三方、呼叫非白名單外部服務
- 超出 `allowed_paths` 的改動（先擋，偏離說明交代後由使用者或規則放行）

原則：allowlist 調好後使用者被打擾次數少一大半，安全性反而更好——因為剩下的裁決會被認真看。

---

## 10. Vertical Slice 實作順序

沿用舊版可沿用部分：provider 抽象（tracker / agent / orchestrator，orchestrator 只呼叫介面）、狀態機骨架、worktree 隔離、一任務一 branch、`Closes #N`、self-hosted Node service（Node 24 + pnpm 12.14.0，修正 init.sh 的 npm 不一致，順便解 issue #4）。

部署落點 heavendev01（§2.1）。動工前先決定 bot 骨幹：Windmill flow vs 自寫 Node daemon（§2.1 評估項）；若選 Windmill，scaffold 範圍縮小為 session 執行 wrapper 與格式驗證。監控指標從第一條 slice 就進 VictoriaMetrics（§2.1）。

### 第 0 步：規格落地（文件，成本最低）

- 本文件經使用者確認後，更新 firstsun-bot issue #1 規格，12 項 checklist 依新設計重排。
- Scaffold 落地 main：Node 24 + pnpm + TS + zod，`init.sh` 改 pnpm。做完 issue #4 可關。

### 第 1 條 vertical slice：happy path 三件事

1. webhook 收 spec PR merged 事件（簽章驗證）→ 開開發 session（先固定 Claude Code）照 spec 實作開 PR。
2. PR 開出 webhook → 開 Codex review session，結構化意見留言。
3. 三種 JSON 格式（§8）從第一天就定好並用 zod 驗證。
4. 同期便宜地一起做：3 輪上限計數、blocked 標記、stage label 自動維護。

先不做：平行、額度感知派工（先固定分工）、session 重用最佳化（修正先開 new session 也可）、檔案鎖。

驗收：拿一個真實小任務走完整條——merge spec PR → 實作 PR 開出 → review 意見留言 → 修正 → re-review 通過 → 通知 merge，全程使用者只出現兩次。

### 第 2 步：控制層補齊

- 額度表 + 額度感知派工（agy 接入為第二開發 worker）。
- 進展判斷與 fingerprint 比對（同一意見兩次停）。
- Token 預算分級與超支停工。
- Session 重用（修正來回同一 session）。

### 第 3 步：平行與彙總

- 依賴圖 + 檔案鎖，平行派工。
- blocked / 可 merge / 額度狀態彙總接大可愛晨間簡報與達門檻通知。
- 現有 open issue 依 stage label 分類併入流程慢慢消化（盤點報告 A 類 66 個）。

---

## 11. 人的操作流程

### 日常三件事

1. **講需求**：在 chat 裡跟大可愛或 ChatGPT 討論，講到清楚為止。不用開 issue、不用寫格式、不用想 label。
2. **核准 spec**：spec 摘要（目標、tasks、不做什麼、風險取捨）整理好給使用者看，merge spec PR ＝ 核准，或指出要改的地方。
3. **Merge**：收到「可以 merge 了」通知，去 GitHub 按 merge 實作 PR，或回一句由大可愛用瀏覽器代按。

### 例外兩件事

4. **裁決 blocked**：大可愛彙總清單（哪個任務卡住、為什麼、選項是什麼），使用者逐個回一句決定，bot 續跑。
5. **看彙總**：晨間簡報幾行字——進行中幾個、等決策幾個、卡住幾個。不用打開 Projects、不用巡 issue。

### 永遠不用做的事

- 不開/關/拖 issue 和看板卡片
- 不去 Claude Code 按危險動作核准
- 不通知 ChatGPT 或任何 agent 去 review
- 不檢查誰做完了沒、不轉述 review 意見
- 不管哪家 agent 額度還夠

時間分配：講需求佔大頭（使用者喜歡的部分），核准和 merge 各幾秒，blocked 裁決偶爾幾分鐘。半夜 bot 繼續跑，早上簡報看結果。

---

## 12. 待使用者決定的數字

以下數字先給預設建議，使用者確認或調整後寫死進 bot 設定：

| 項目 | 預設建議 | 說明 |
|---|---|---|
| 開發↔review 來回上限 | **3 輪** | 第 3 輪未過標 blocked，不自動第 4 輪 |
| 每日 session 上限 | 待定（建議先保守：每日 6 個） | 依訂閱額度，跑一週看用量再調 |
| 同一 issue 每日觸發上限 | 待定（建議 4 次） | 超過排隊等明天或使用者放行 |
| 預算分級（每任務額度占比） | 待定：小修 / 中型 / 大型三級 | 以單日額度百分比或估計 token 計，超支停下回報 |
| 平行 session 上限 | 待定（建議先 2） | VM 資源與額度消耗速度平衡 |
| blocked 通知門檻 | 彙總進晨間簡報；停工級（全額度見底、prod 相關）即時通知 | 符合使用者「只通知最緊急」門檻 |

---

## 附錄：與舊版設計的差異對照

| 面向 | 舊版（2026-07 設計，未實作） | 新版（本文件） |
|---|---|---|
| 觸發 | Projects 看板欄位 watch/poll | label + GitHub webhook |
| 狀態真相 | Projects #6 欄位（手動維護） | stage label（bot 自動維護） |
| 規格來源 | bot 自己寫 plan 回 issue | OpenSpec 為唯一規格，ChatGPT 寫、使用者核准 |
| Review | 人 review，bot 只 re-invoke 修正 | Codex session 自動 review，人只 merge/裁決 |
| 開發 worker | Claude Code（Codex 未來） | Claude Code + agy 同級，額度感知派工 |
| 控制層 | 無 | 3 輪上限、進展判斷、預算、平行鎖、session 重用、allowlist/blocked |
| I/O 格式 | `{ success, summary }` | 三種 JSON + zod 驗證 |
| 沿用 | provider 抽象、狀態機骨架、worktree、一任務一 branch、Closes #N、自架 Node、pnpm | 同左 |

## 附錄：README 用 Mermaid 流程圖

規格落地 repo 時，以下圖表放進 README.md（GitHub 原生渲染 Mermaid）：

```mermaid
flowchart TD
    U1["你：在 chat 講需求"] --> CG["ChatGPT：發想、寫 OpenSpec"]
    CG --> SP["Spec PR（只有 md 檔案）"]
    SP --> ISS["Bot 自動建 Issue<br/>stage:spec，只放 change 路徑指標"]
    ISS --> U2{"你 merge Spec PR<br/>＝核准（決策點 1）"}
    U2 --> WH1["Webhook → VM Bot 派工<br/>依 token 額度選 Claude Code / agy"]
    WH1 --> DEV["開發 Session<br/>照 spec tasks 實作，偏離寫說明"]
    DEV --> PR["實作 PR<br/>Closes #N，Development 關聯"]
    PR --> REV["Codex Review<br/>對照 spec 逐項核對"]
    REV -->|有意見，來回上限 3 輪| DEV
    REV -->|通過 + CI 綠| NT["大可愛通知：可以 merge 了"]
    NT --> U3{"你 merge 實作 PR<br/>（決策點 2）"}
    U3 --> DONE["Issue stage:done 關閉<br/>OpenSpec 歸檔到 openspec/specs/"]
    DEV -.->|危險動作 / spec 衝突 / 卡住| BLK["stage:blocked<br/>彙總給你裁決"]
    REV -.->|三輪沒過| BLK
    BLK -.->|你裁決後| WH1
```
