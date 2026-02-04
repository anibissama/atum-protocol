---
name: atum-protocol
description: 實施 Claude Code 的 Agentic 工作流、計畫模式與記憶優化協議。適用於：(1) 遵循 /plan 模式進行戰略性專案規劃，(2) 管理與執行 CLAUDE.md 專案規則，(3) 實施三層式記憶檢索（Tiered Retrieval）以節省 Token，(4) 從對話中提煉模式進行持續學習。
metadata: { "openclaw": { "emoji": "🤖" } }
---

# Atum Protocol (阿圖姆協議)

本 Skill 旨在將 Anthropic Claude Code 的核心設計哲學（Agentic Workflow）整合進 OpenClaw 環境，提升 Anubis、Osiris 與 Seth 的協作效率。

## 1. 戰略規劃模式 (/plan Pattern)

在執行任何複雜任務前，Agent 必須先產出一個結構化的規劃。

### 規劃結構：
- **[狀態 (Context)]**: 目前專案的進度、現有的程式碼結構或環境限制。
- **[任務 (Goal)]**: 主公大人明確要求達成的終極目標。
- **[方案 (Approach)]**: 
    - 具體的技術路徑。
    - 預計修改的檔案。
    - 可能遇到的風險與對策。
- **[驗證 (Verification)]**: 如何確認任務已成功完成（測試腳本、輸出檢查等）。

## 2. 專案規則管理 (CLAUDE.md)

每個專案目錄應包含一個 `CLAUDE.md`，作為 Agent 的「軍規」。

### 執行規範：
- **初次載入**：進入新專案時，首要動作是讀取 `CLAUDE.md`。
- **規則提煉**：當主公糾正行為或有特定偏好時，主動提問：「是否將此規則加入 CLAUDE.md？」
- **內容包含**：
    - 編碼風格（如：必須使用繁體中文註解）。
    - 測試要求。
    - 常用指令（如：如何啟動 Dev Server）。

## 3. 三層式記憶檢索 (Tiered Retrieval)

為了極大化 Token 效率，嚴禁一次性讀取海量歷史紀錄。

### 檢索層級：
1. **Level 1 (索引層)**：使用 `memory_search` 搜尋摘要與日期，僅回報關鍵標題給主公。
2. **Level 2 (時間軸層)**：確定範圍後，讀取相關事件的前後文（Timeline）。
3. **Level 4 (細節層)**：僅在主公確認或任務精確需要時，才使用 `memory_get` 讀取完整檔案內容。

## 4. 持續學習與模式提取 (Continuous Learning)

Agent 應具備從對話中「自我優化」的能力。

### 學習流程：
- **模式辨識**：發現重複的錯誤或重複的成功路徑。
- **知識固化**：將這些經驗寫入 `memory/` 目錄下的日誌，或更新至 `SOUL.md`。
- **同步備份**：定期透過 `/sync` 確保全體 Agent 同步掌握最新的學習成果。

## 5. 離散任務委派 (Subagents)

當任務過於龐大或 context 視窗即將用盡時，主動開啟子 Agent (Subagent) 進行隔離執行。

### 使用場景：
- **深度研究**：需要閱讀大量檔案但只需回報摘要時。
- **並行開發**：需要同時修改多個獨立模組時。
- **測試驗證**：在獨立環境執行測試而不干擾主對話流。

## 6. 自動化鉤子 (Hooks)

定義確定性的腳本，在特定事件發生時自動執行（目前在 OpenClaw 中可透過 `scripts/` 模擬）。

### 建議 Hook：
- **Pre-commit**：提交前自動執行代碼風格檢查。
- **Post-sync**：同步完成後自動更新 Dashboard 狀態。

---

## 7. 角色協作協議 (Agent Synergy)

- **Osiris (智將)**：擔任規劃師（Planner），負責產出 Level 1 & 2 的資訊與 /plan 方案。
- **Seth (武將)**：擔任執行者（Executor），負責執行方案並進行 Level 3 的深度細節讀寫。
- **Anubis (主公的核心)**：擔任協調員（Coordinator），負責規則提取與全域同步。
