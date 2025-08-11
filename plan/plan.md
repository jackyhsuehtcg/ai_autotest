# 🚀 網站自動化探索跟測試工具專案規劃

## 📋 專案概述

建立一個基於 LLM + Playwright MCP 的網站自動化測試工具，能夠從 Lark 多維表格讀取自然語言測試案例，自動生成並執行 pytest 測試腳本。

## 🎯 專案目標

1. 使用 LLM 以及 Playwright MCP Server 進行網站自動化探索和測試
2. 必須使用 streaming 模式紀錄 LLM 模型指示 Playwright 進行的動作，以供後續轉成 pytest automated test script 使用
3. 建立 Lark 多維表格橋接器，讀取多維表格中儲存的自然語言自動化測試 test case
4. 建立 script 輸出器，將 LLM + Playwright MCP 操作流程轉換成 pytest script，根據 test case 提供的 expected result 加入 assert
5. 支援批次處理多個或大量的 test case
6. 支援多個主要 LLM 模型切換：OpenAI GPT-4/5、Anthropic Sonnet、Google Gemini

## 🏗️ 整體架構設計

### 核心模組結構

```
automated_testing_platform/
├── core/
│   ├── __init__.py
│   ├── llm_manager.py          # LLM 模型管理和切換
│   ├── playwright_engine.py    # Playwright MCP streaming 引擎
│   ├── test_executor.py        # 測試執行器
│   └── batch_processor.py      # 批次處理管理器
├── connectors/
│   ├── __init__.py
│   ├── lark_bridge.py          # Lark 多維表格橋接器
│   └── data_formatter.py       # 資料格式化器
├── generators/
│   ├── __init__.py
│   ├── pytest_generator.py     # pytest 腳本生成器
│   └── assertion_builder.py    # 斷言建構器
├── utils/
│   ├── __init__.py
│   ├── config_manager.py       # 設定管理
│   ├── logger.py              # 日誌系統
│   └── streaming_recorder.py   # Streaming 紀錄器
├── cli/
│   ├── __init__.py
│   └── main.py                # 命令行介面
├── config/
│   ├── config.yaml            # 主要設定檔
│   └── models.yaml            # LLM 模型設定
├── templates/
│   ├── pytest_template.py     # pytest 範本
│   └── test_class_template.py # 測試類別範本
└── tests/
    ├── unit/                  # 單元測試
    ├── integration/           # 整合測試
    └── fixtures/              # 測試資料
```

## 🔧 詳細規劃

### 1. **Lark 多維表格橋接器** (`connectors/lark_bridge.py`)

#### 功能需求：
- 連接 Lark 多維表格 API
- 讀取測試案例資料（Test Case Number, Precondition, Steps, Expected Result）
- 資料驗證和清理
- 格式化為標準 JSON 供 LLM 使用

#### 資料結構：
```json
{
  "test_case_number": "TC001",
  "title": "加入購物車功能測試",
  "precondition": "使用者已登入系統",
  "steps": [
    "開啟產品頁面",
    "點擊加入購物車按鈕",
    "確認商品已加入購物車"
  ],
  "expected_result": "購物車中顯示該商品，數量為 1",
  "priority": "高",
  "category": "購物車功能"
}
```

#### API 設計：
```python
class LarkBridge:
    def __init__(self, app_id: str, app_secret: str, base_url: str)
    async def connect(self, app_token: str, table_id: str) -> bool
    async def fetch_test_cases(self, filters: dict = None) -> List[TestCase]
    async def validate_test_case(self, test_case: dict) -> bool
    def format_for_llm(self, test_cases: List[TestCase]) -> dict
    async def update_execution_status(self, test_case_number: str, status: str) -> bool
```

#### Lark API 整合：
參考 /Users/hideman/code/jira_sync_v3/lark_client.py 的實作方式：
- 使用 LarkAuthManager 進行認證管理
- 使用 LarkTableManager 進行 wiki_token 到 obj_token 的轉換
- 使用 LarkRecordManager 進行記錄操作
- 支援快取機制和線程安全

### 2. **LLM + Playwright MCP Streaming 引擎** (`core/playwright_engine.py`)

#### 功能需求：
- 支援多種 LLM 模型 (gpt-5, claude-4-sonnet-20250514, gemini-2.5-flash)
- Streaming 模式執行並記錄每個操作步驟
- 與 Playwright MCP Server 整合（參照 browser_automation_cli.py）
- 詳細記錄執行過程供後續分析

#### MCP 整合方式（簡化）：
- 直接使用基本 MCP 組件，不額外包裝
- 簡單配置：`MCPClient(config={"mcpServers": {"playwright": {"command": "npx", "args": ["@playwright/mcp@latest"]}}}, allowed_servers=["playwright"])`
- 基本初始化：`MCPAgent(llm=llm, client=client)`
- **保留 Streaming**: `agent.stream(task)` 用於即時記錄操作步驟

#### 核心類別（簡化）：
```python
class TestEngine:
    def __init__(self, llm, config: dict)
    async def execute_test_case(self, test_case: TestCase) -> TestExecution
    async def _stream_and_record(self, task: str) -> List[ExecutionStep]

# 簡化的初始化
def create_mcp_agent(llm, config: dict) -> MCPAgent:
    mcp_client = MCPClient(config=config["mcp"], allowed_servers=["playwright"])
    return MCPAgent(llm=llm, client=mcp_client)
```

#### Streaming 記錄格式：
```json
{
  "step_id": 1,
  "timestamp": "2024-12-11T10:30:00Z",
  "llm_instruction": "點擊加入購物車按鈕",
  "mcp_tool": "browser_click",
  "mcp_params": {
    "element": "加入購物車按鈕",
    "ref": "button[data-testid='add-to-cart']"
  },
  "execution_result": "success",
  "screenshot": "base64_image_data",
  "page_state": {
    "url": "https://example.com/product/123",
    "title": "產品頁面"
  },
  "token_usage": {
    "input_tokens": 125,
    "output_tokens": 45,
    "total_tokens": 170
  }
}
```

### 3. **pytest 腳本生成器** (`generators/pytest_generator.py`)

#### 功能需求：
- 參考 browser_automation_cli.py 以及 trace_to_playwrght 的成果
- 將 streaming 記錄轉換為 pytest 程式碼
- 根據 Expected Result 自動生成斷言
- 生成可重複執行的測試腳本


#### 範例輸出：
```python
import pytest
from playwright.async_api import async_playwright, expect

class TestTC001:
    """
    Test Case: TC001 - 加入購物車功能測試
    Category: 購物車功能
    Priority: 高
    """
    
    @pytest.mark.asyncio
    async def test_add_to_cart(self):
        """
        測試案例：加入購物車功能
        
        Precondition: 使用者已登入系統
        
        Test Steps:
        1. 開啟產品頁面
        2. 點擊加入購物車按鈕  
        3. 確認商品已加入購物車
        
        Expected Result: 購物車中顯示該商品，數量為 1
        """
        async with async_playwright() as p:
            browser = await p.chromium.launch(headless=False)
            page = await browser.new_page()
            
            try:
                # Precondition: 使用者已登入系統
                await page.goto("https://example.com/login")
                await page.fill("input[name='username']", "testuser")
                await page.fill("input[name='password']", "password123")
                await page.click("button[type='submit']")
                
                # Step 1: 開啟產品頁面
                await page.goto("https://example.com/product/123")
                await expect(page).to_have_title("產品頁面")
                
                # Step 2: 點擊加入購物車按鈕
                await page.click("button[data-testid='add-to-cart']")
                
                # Step 3: 確認商品已加入購物車
                await page.click("a[data-testid='cart-link']")
                
                # Assertions based on Expected Result
                # 購物車中顯示該商品，數量為 1
                cart_item = page.locator(".cart-item")
                await expect(cart_item).to_be_visible()
                await expect(page.locator(".cart-quantity")).to_have_text("1")
                
            finally:
                await browser.close()
```

#### 斷言建構器 (`generators/assertion_builder.py`)：
```python
class AssertionBuilder:
    def parse_expected_result(self, expected_result: str) -> List[Assertion]
    def generate_playwright_assertions(self, assertions: List[Assertion]) -> str
    def extract_verification_points(self, text: str) -> List[str]
```

### 4. **多 LLM 模型管理** (`core/llm_manager.py`)

#### 支援的模型：
- **OpenAI**: gpt-5, gpt-5-mini
- **Anthropic**: claude-4-sonnet-20250514
- **Google**: gemini-2.5-flash

#### 功能設計：
```python
class LLMManager:
    def __init__(self, config: dict)
    async def switch_model(self, model_name: str) -> bool
    async def get_current_model(self) -> ModelInfo
    async def validate_model_availability(self, model_name: str) -> bool
    async def invoke_with_streaming(self, prompt: str, **kwargs) -> AsyncIterator[str]
    def get_supported_models(self) -> List[str]
    def get_token_usage(self, model_name: str) -> TokenUsage
    def reset_token_counters(self) -> None

class TokenUsage:
    input_tokens: int = 0
    output_tokens: int = 0
    total_tokens: int = 0
```

#### 模型配置：
```yaml
llm_models:
  default: "gemini-2.5-flash"
  
  openai:
    api_key: "${OPENAI_API_KEY}"
    base_url: "https://api.openai.com/v1"
    models:
      - name: "gpt-5-mini"
        max_tokens: 8192
        
  anthropic:
    api_key: "${ANTHROPIC_API_KEY}"
    models:
      - name: "claude-4-sonnet-20250514"
        max_tokens: 8192
        
  google:
    api_key: "${GOOGLE_API_KEY}"
    models:
      - name: "gemini-2.5-flash"
        max_tokens: 8192
```

### 5. **批次處理管理器** (`core/batch_processor.py`)

#### 功能需求：
- 順序處理多個測試案例
- 進度追蹤和狀態管理
- 失敗重試機制
- 結果彙總和報告生成

```python
class BatchProcessor:
    def __init__(self, retry_attempts: int = 2)
    async def process_test_cases(self, test_cases: List[TestCase]) -> BatchResult
    async def retry_failed_cases(self, failed_cases: List[TestCase]) -> BatchResult
    def generate_batch_report(self, results: List[TestExecution]) -> str
    async def monitor_progress(self) -> AsyncIterator[ProgressUpdate]
```

#### 批次處理流程：
1. **前置檢查階段**
   - 驗證所有測試案例格式
   - 檢查 LLM 和 MCP 連線狀態
   - 估算執行時間和成本

2. **順序執行階段**
   - 逐一處理測試案例
   - 即時監控執行狀態
   - 處理執行錯誤和重試

3. **結果彙總階段**
   - 生成執行報告
   - 統計成功率和錯誤類型
   - 輸出生成的測試腳本

## 🔄 完整工作流程

### 1. **資料讀取階段**
```mermaid
graph LR
    A[Lark多維表格] --> B[橋接器讀取]
    B --> C[資料驗證]
    C --> D[格式化JSON]
    D --> E[LLM分析準備]
```

### 2. **測試執行階段**
```mermaid
graph LR
    A[LLM分析測試案例] --> B[生成執行指令]
    B --> C[Playwright MCP執行]
    C --> D[Streaming記錄]
    D --> E[結果驗證]
```

### 3. **腳本生成階段**
```mermaid
graph LR
    A[分析執行記錄] --> B[提取關鍵步驟]
    B --> C[生成pytest程式碼]
    C --> D[建立斷言]
    D --> E[輸出測試檔案]
```

### 4. **批次處理流程**
```mermaid
graph TB
    A[讀取批次測試案例] --> B[建立執行佇列]
    B --> C[順序執行]
    C --> D[監控進度]
    D --> E[處理失敗重試]
    E --> F[生成彙總報告]
```

## ⚙️ 技術規格

### 主要設定檔 (`config/config.yaml`)
```yaml
# Lark 多維表格設定
lark:
  app_id: "your_app_id"
  app_secret: "your_app_secret"
  base_url: "https://open.larksuite.com"

# LLM 模型設定
llm_models:
  default: "gemini-2.5-flash"
  
  openai:
    api_key: "${OPENAI_API_KEY}"
    base_url: "https://api.openai.com/v1"
    models: ["gpt-5", "gpt-5-mini"]
    
  anthropic:
    api_key: "${ANTHROPIC_API_KEY}"
    models: ["claude-4-sonnet-20250514"]
    
  google:
    api_key: "${GOOGLE_API_KEY}"
    models: ["gemini-2.5-flash"]

# MCP 設定
mcp:
  mcpServers:
    playwright:
      command: "npx"
      args: ["@playwright/mcp@latest", "--isolated"]
      env:
        DISPLAY: ":1"
  timeout: 30
  max_retries: 3

# 批次處理設定
batch_processing:
  retry_attempts: 2
  timeout: 300
  progress_update_interval: 5

# 輸出設定
output:
  pytest_template: "templates/pytest_template.py"
  output_dir: "generated_tests"
  include_screenshots: true
  generate_html_report: true

# 日誌設定
logging:
  level: "INFO"
  file: "logs/automation.log"
  max_size: "10MB"
  backup_count: 5
```

### CLI 介面設計

#### 基本指令：
```bash
# 執行單一測試案例
python -m automated_testing_platform run --case TC001

# 從 Lark 表格批次執行
python -m automated_testing_platform batch --table-id "tbl123" --app-token "token"

# 指定 LLM 模型
python -m automated_testing_platform run --case TC001 --model "claude-4-sonnet-20250514"

# 只生成腳本不執行
python -m automated_testing_platform generate --case TC001 --output-dir "./tests"

# 批次處理並生成報告
python -m automated_testing_platform batch --table-id "tbl123" --report
```

#### 進階選項：
```bash
# 指定配置檔
--config CONFIG_PATH

# 啟用詳細日誌
--verbose

# 只處理特定優先級的案例
--priority high

# 過濾特定類別的案例
--category "購物車功能"

# 重試失敗的案例
--retry-failed

# 生成 HTML 報告
--html-report
```

## 📊 監控和日誌系統

### 結構化日誌格式：
```json
{
  "timestamp": "2024-12-11T10:30:00Z",
  "level": "INFO",
  "component": "playwright_engine",
  "test_case": "TC001",
  "message": "執行步驟完成",
  "execution_time": 2.5,
  "model_used": "gemini-2.5-flash",
  "token_usage": {
    "input_tokens": 850,
    "output_tokens": 400,
    "total_tokens": 1250
  }
}
```

### 監控指標：
- 測試案例執行成功率
- 平均執行時間
- LLM Token 消耗統計（分 input/output）
- 各模型的 Token 使用效率比較
- 錯誤類型統計

### 報告格式：
```json
{
  "batch_report": {
    "batch_id": "batch_20241211_001",
    "start_time": "2024-12-11T09:00:00Z",
    "end_time": "2024-12-11T09:45:32Z",
    "total_cases": 50,
    "successful": 45,
    "failed": 3,
    "skipped": 2,
    "success_rate": 90.0,
    "model_used": "gemini-2.5-flash",
    "token_statistics": {
      "total_input_tokens": 42500,
      "total_output_tokens": 18750,
      "total_tokens": 61250,
      "avg_tokens_per_case": 1225
    },
    "detailed_results": [
      {
        "test_case": "TC001",
        "status": "success",
        "execution_time": "00:02:15",
        "generated_script": "tests/test_tc001.py",
        "screenshots": ["step1.png", "step2.png"],
        "token_usage": {
          "input_tokens": 850,
          "output_tokens": 375,
          "total_tokens": 1225
        }
      }
    ],
    "error_summary": [
      {
        "error_type": "ElementNotFound",
        "count": 2,
        "affected_cases": ["TC015", "TC023"]
      }
    ]
  }
}
```

## 🧪 測試框架

### 單元測試覆蓋：
- Lark 橋接器功能測試
- LLM 管理器切換功能
- pytest 生成器輸出驗證
- 斷言建構器邏輯測試

### 整合測試：
- 端對端工作流程測試
- 多模型比較測試
- 批次處理壓力測試
- 錯誤處理和恢復測試

### 效能測試：
- 大量測試案例處理能力
- 並行執行效率
- 記憶體使用優化
- API 呼叫頻率限制

## 📈 專案里程碑

### Phase 1 - 核心功能 (Week 1-2)
- [ ] 基本架構搭建
- [ ] Lark 橋接器實作
- [ ] LLM 管理器基本功能

### Phase 2 - 執行引擎 (Week 3-4)
- [ ] Playwright MCP 整合
- [ ] Streaming 記錄功能
- [ ] pytest 生成器

### Phase 3 - 批次處理 (Week 5-6)
- [ ] 批次處理管理器
- [ ] 進度監控和報告
- [ ] 錯誤處理優化

### Phase 4 - 完善功能 (Week 7-8)
- [ ] CLI 介面完善
- [ ] 完整測試覆蓋
- [ ] 文檔和使用說明
- [ ] 效能優化

## 🔐 安全性考量

### API 金鑰管理：
- 環境變數儲存敏感資訊
- 支援 .env 檔案
- 金鑰輪換機制

### 資料安全：
- 測試資料加密傳輸
- 本地資料清理機制
- 避免敏感資訊記錄

## 🚀 部署和維運

### 部署選項：
- 本地開發環境
- Docker 容器化
- CI/CD 整合

### 監控和維運：
- 健康檢查端點
- 效能監控儀表板
- 自動錯誤報告

---

**本專案規劃將為網站自動化測試提供完整、高效且可擴展的解決方案。**