# 網站自動化探索跟測試工具 - 實作任務清單

## 📋 專案任務分解

### Phase 1 - 核心基礎設施 (Week 1-2)

#### 1.1 設定檔和組態管理
- [ ] 建立 `utils/config_manager.py`
  - [ ] 載入 YAML 配置檔功能
  - [ ] 支援環境變數覆蓋
  - [ ] 配置驗證和預設值處理
  - [ ] 敏感資訊安全管理（API keys）

#### 1.2 日誌系統
- [ ] 建立 `utils/logger.py`
  - [ ] 結構化日誌格式
  - [ ] 支援不同日誌級別
  - [ ] Token 使用量記錄
  - [ ] 檔案和 console 輸出

#### 1.3 基本資料結構
- [ ] 建立 `core/models.py`
  - [ ] `TestCase` 資料類別
  - [ ] `ExecutionStep` 資料類別
  - [ ] `TokenUsage` 資料類別
  - [ ] `TestExecution` 資料類別
  - [ ] `BatchResult` 資料類別

#### 1.4 專案目錄結構
- [ ] 建立完整的專案目錄結構
- [ ] 建立 `__init__.py` 檔案
- [ ] 建立 `config/config.yaml` 範本
- [ ] 建立 `.env` 範本檔案

### Phase 2 - 核心功能模組 (Week 3-4)

#### 2.1 LLM 管理器
- [ ] 建立 `core/llm_manager.py`
  - [ ] 支援 4 種指定 LLM 模型（gpt-5, gpt-5-mini, claude-4-sonnet-20250514, gemini-2.5-flash）
  - [ ] 模型切換功能
  - [ ] Token 統計功能（input/output 分離）
  - [ ] 模型可用性驗證
  - [ ] 統一的 LLM 呼叫介面

#### 2.2 Lark 多維表格橋接器
- [ ] 建立 `connectors/lark_bridge.py`
  - [ ] 參考 lark_client.py 的架構設計
  - [ ] 實作 LarkAuthManager（認證管理）
  - [ ] 實作 LarkTableManager（wiki_token 轉 obj_token）
  - [ ] 實作 LarkRecordManager（資料讀取）
  - [ ] 測試案例資料驗證
  - [ ] 格式化為 LLM 可用的 JSON

#### 2.3 資料格式化器
- [ ] 建立 `connectors/data_formatter.py`
  - [ ] Lark 資料到標準 TestCase 的轉換
  - [ ] LLM 指令格式化
  - [ ] 測試案例資料清理和驗證

### Phase 3 - 測試執行引擎 (Week 5-6)

#### 3.1 簡化的測試執行引擎
- [ ] 建立 `core/test_engine.py`
  - [ ] 簡化的 MCP 整合（直接使用 MCPClient 和 MCPAgent）
  - [ ] Streaming 執行和記錄功能
  - [ ] Token 使用量追蹤
  - [ ] 執行步驟記錄

#### 3.2 Streaming 記錄器
- [ ] 建立 `utils/streaming_recorder.py`
  - [ ] 即時記錄 LLM 和 MCP 互動
  - [ ] Token 使用量統計
  - [ ] JSON Lines 格式輸出
  - [ ] 錯誤和異常記錄

#### 3.3 pytest 腳本生成器
- [ ] 建立 `generators/pytest_generator.py`
  - [ ] 參考 browser_automation_cli.py 和 trace_to_playwright 的成果
  - [ ] Streaming 記錄到 Playwright 程式碼轉換
  - [ ] 根據 Expected Result 生成斷言
  - [ ] 測試案例範本系統

#### 3.4 斷言建構器
- [ ] 建立 `generators/assertion_builder.py`
  - [ ] 自然語言 Expected Result 解析
  - [ ] Playwright 斷言程式碼生成
  - [ ] 支援常見驗證類型（文字、可見性、值等）

### Phase 4 - 批次處理和整合 (Week 7-8)

#### 4.1 批次處理管理器
- [ ] 建立 `core/batch_processor.py`
  - [ ] 順序執行多個測試案例
  - [ ] 失敗重試機制
  - [ ] 進度追蹤
  - [ ] Token 使用量統計彙總

#### 4.2 命令行介面
- [ ] 建立 `cli/main.py`
  - [ ] 單一測試案例執行
  - [ ] 批次處理模式
  - [ ] 模型切換選項
  - [ ] 輸出控制選項

#### 4.3 報告生成器
- [ ] 建立 `utils/report_generator.py`
  - [ ] 批次執行結果彙總
  - [ ] Token 使用量統計報告
  - [ ] 成功率和錯誤統計
  - [ ] HTML 報告生成（可選）

### Phase 5 - 測試和優化 (Week 9-10)

#### 5.1 單元測試
- [ ] 建立 `tests/unit/` 目錄結構
- [ ] 測試 Lark 橋接器功能
- [ ] 測試 LLM 管理器功能
- [ ] 測試 pytest 生成器功能
- [ ] 測試資料格式化功能

#### 5.2 整合測試
- [ ] 建立 `tests/integration/` 目錄結構
- [ ] 端對端工作流程測試
- [ ] 多模型比較測試
- [ ] 批次處理測試

#### 5.3 範例和文檔
- [ ] 建立使用範例
- [ ] API 文檔
- [ ] 故障排除指南
- [ ] 最佳實踐指南

## 🔧 技術實作細節

### 關鍵實作參考：

#### Lark 整合：
- 參考 `/Users/hideman/code/jira_sync_v3/lark_client.py`
- 重點：`wiki_token` 轉 `obj_token` 的機制
- 使用 `/wiki/v2/spaces/get_node` API

#### MCP 整合（簡化版本）：
- 直接使用 `MCPClient` 和 `MCPAgent`
- 配置：`{"mcpServers": {"playwright": {"command": "npx", "args": ["@playwright/mcp@latest"]}}}`
- Streaming：`await agent.stream(task)`

#### pytest 生成：
- 參考 `browser_automation_cli.py` 和 `trace_to_playwright.py`
- 轉換 MCP 操作為 Playwright 程式碼
- 根據 Expected Result 生成斷言

### 資料流：
1. **Lark** → 讀取測試案例 → **格式化**
2. **LLM** + **MCP Streaming** → 執行測試 → **記錄**
3. **記錄** → 分析轉換 → **pytest 程式碼**

### Token 統計：
- 每個 LLM 呼叫記錄 input/output tokens
- 批次處理彙總統計
- 不計算費用，只記錄數量

## ✅ 完成標準

每個任務完成後需要：
- [ ] 通過單元測試
- [ ] 程式碼審查
- [ ] 文檔更新
- [ ] 整合測試驗證

## 📝 注意事項

1. **遵循開發原則**：
   - 所有對話使用中文
   - 測試優先開發
   - 階段性開發控制
   - 不擅自實作規格外功能

2. **安全性**：
   - API keys 使用環境變數
   - 敏感資料不進入 git
   - 臨時檔案統一管理

3. **效能考量**：
   - Lark API 快取機制
   - Token 使用量優化
   - 記錄檔案大小控制

---

**總預估時間：10 週**
**核心功能交付：前 8 週**
**測試和優化：後 2 週**