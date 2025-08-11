# 🤖 AI AutoTest - 網站自動化探索跟測試工具

基於 LLM + Playwright MCP 的智慧網站自動化測試工具，能夠從 Lark 多維表格讀取自然語言測試案例，自動生成並執行 pytest 測試腳本。

## ✨ 主要特色

- 🎯 **自然語言測試案例**: 從 Lark 多維表格讀取 Given/When/Then 格式的測試案例
- 🤖 **多 LLM 支援**: 支援 GPT-5、Claude-4 Sonnet、Gemini 2.5 Flash
- 📝 **Streaming 記錄**: 即時記錄 LLM 指示 Playwright 執行的每個操作步驟
- 🧪 **自動生成 pytest**: 將執行記錄轉換為可重複執行的 pytest 測試腳本
- 📊 **Token 統計**: 詳細的 input/output token 使用量統計
- 🔄 **批次處理**: 順序處理大量測試案例

## 🏗️ 架構設計

```
automated_testing_platform/
├── core/                    # 核心功能
│   ├── llm_manager.py      # LLM 模型管理和切換
│   ├── test_engine.py      # 簡化的測試執行引擎
│   └── batch_processor.py  # 批次處理管理器
├── connectors/             # 資料連接器
│   ├── lark_bridge.py      # Lark 多維表格橋接器
│   └── data_formatter.py   # 資料格式化器
├── generators/             # 程式碼生成器
│   ├── pytest_generator.py # pytest 腳本生成器
│   └── assertion_builder.py # 斷言建構器
├── utils/                  # 工具類別
│   ├── config_manager.py   # 設定管理
│   ├── logger.py          # 日誌系統
│   └── streaming_recorder.py # Streaming 記錄器
└── cli/                    # 命令行介面
    └── main.py            # 主程式入口
```

## 🚀 快速開始

### 前置需求

1. Python 3.8+
2. Node.js (用於 Playwright MCP)
3. 相應的 LLM API keys

### 安裝

```bash
git clone https://github.com/jackyhsuehtcg/ai_autotest.git
cd ai_autotest
pip install -r requirements.txt
```

### 設定

1. 複製設定範本：
```bash
cp config/config.yaml.example config/config.yaml
```

2. 設定環境變數：
```bash
export GOOGLE_API_KEY="your_gemini_api_key"
export OPENAI_API_KEY="your_openai_api_key"  
export ANTHROPIC_API_KEY="your_anthropic_api_key"
export LARK_APP_ID="your_lark_app_id"
export LARK_APP_SECRET="your_lark_app_secret"
```

### 使用方式

```bash
# 執行單一測試案例
python -m automated_testing_platform run --case TC001

# 從 Lark 表格批次執行
python -m automated_testing_platform batch --table-id "tbl123" --app-token "token"

# 指定 LLM 模型
python -m automated_testing_platform run --case TC001 --model "gemini-2.5-flash"

# 只生成腳本不執行
python -m automated_testing_platform generate --case TC001 --output-dir "./tests"
```

## 📋 Lark 表格格式

測試案例表格需包含以下欄位：

| 欄位 | 說明 | 範例 |
|------|------|------|
| Test Case Number | 測試案例編號 | TC001 |
| Precondition | 前置條件 | 使用者已登入系統 |
| Steps | 測試步驟 | 1. 開啟產品頁面<br>2. 點擊加入購物車<br>3. 確認商品已加入 |
| Expected Result | 預期結果 | 購物車中顯示該商品，數量為 1 |

## 🔧 支援的 LLM 模型

- **OpenAI**: gpt-5, gpt-5-mini
- **Anthropic**: claude-4-sonnet-20250514  
- **Google**: gemini-2.5-flash

## 📊 Token 統計

工具會詳細記錄每個測試案例的 token 使用量：

- Input Tokens: 發送給 LLM 的 token 數量
- Output Tokens: LLM 回應的 token 數量
- Total Tokens: 總計 token 數量

## 🧪 生成的 pytest 範例

```python
import pytest
from playwright.async_api import async_playwright, expect

class TestTC001:
    """Test Case: TC001 - 加入購物車功能測試"""
    
    @pytest.mark.asyncio
    async def test_add_to_cart(self):
        async with async_playwright() as p:
            browser = await p.chromium.launch(headless=False)
            page = await browser.new_page()
            
            # 步驟 1: 開啟產品頁面
            await page.goto("https://example.com/product/123")
            
            # 步驟 2: 點擊加入購物車按鈕
            await page.click("button[data-testid='add-to-cart']")
            
            # 驗證：購物車中顯示該商品，數量為 1
            await expect(page.locator(".cart-quantity")).to_have_text("1")
            
            await browser.close()
```

## 📈 開發狀態

專案目前處於開發階段，按照以下里程碑進行：

- ✅ Phase 1: 架構設計和規劃完成
- 🔄 Phase 2: 核心功能模組開發中
- ⏳ Phase 3: 測試執行引擎
- ⏳ Phase 4: 批次處理和整合
- ⏳ Phase 5: 測試和優化

詳細開發計畫請參考 [task.md](plan/task.md)。

## 🤝 貢獻

歡迎提交 Issue 和 Pull Request 來改善這個專案。

## 📄 授權

本專案採用 MIT 授權條款。

---

**建立於 2024年12月 | 使用 LLM 和 Playwright MCP 技術**