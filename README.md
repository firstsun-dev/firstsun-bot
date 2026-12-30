# firstsun-bot

Provider-agnostic bot that drives issue -> OpenSpec -> AI-agent implementation -> PR -> merge across trackers (GitHub, GitLab) and AI coding agents (Claude Code, Antigravity, Codex).

設計規格見 [docs/design.md](docs/design.md)。

## 流程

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

## 原則

- 進度由 issue stage label 管理，PR 是決策與交付，一對多
- OpenSpec 住在 repo，issue 只放指標，不複製規格內容
- 回報不可靠，證據才是真相：狀態推進以 GitHub 事件為準
- 使用者只做兩個決策：merge spec PR、merge 實作 PR
