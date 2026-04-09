<p align="center">
  <img src="assets/icon.png" width="120" alt="Vibe-Trading Logo"/>
</p>

<h1 align="center">Vibe-Trading：你的個人交易代理</h1>

<p align="center">
  <b>一條指令，讓你的 Agent 具備完整交易分析能力</b>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.11%2B-3776AB?style=flat&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/Backend-FastAPI-009688?style=flat" alt="FastAPI">
  <img src="https://img.shields.io/badge/Frontend-React%2019-61DAFB?style=flat&logo=react&logoColor=white" alt="React">
  <a href="https://pypi.org/project/vibe-trading-ai/"><img src="https://img.shields.io/pypi/v/vibe-trading-ai?style=flat&logo=pypi&logoColor=white" alt="PyPI"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-yellow?style=flat" alt="License"></a>
  <br>
  <img src="https://img.shields.io/badge/Skills-68-orange" alt="Skills">
  <img src="https://img.shields.io/badge/Swarm_Presets-29-7C3AED" alt="Swarm">
  <img src="https://img.shields.io/badge/Tools-21-0F766E" alt="Tools">
  <img src="https://img.shields.io/badge/Data_Sources-5-2563EB" alt="Data Sources">
  <br>
  <a href="https://github.com/HKUDS/.github/blob/main/profile/README.md"><img src="https://img.shields.io/badge/Feishu-Group-E9DBFC?style=flat-square&logo=feishu&logoColor=white" alt="Feishu"></a>
  <a href="https://github.com/HKUDS/.github/blob/main/profile/README.md"><img src="https://img.shields.io/badge/WeChat-Group-C5EAB4?style=flat-square&logo=wechat&logoColor=white" alt="WeChat"></a>
  <a href="https://discord.gg/2vDYc2w5"><img src="https://img.shields.io/badge/Discord-Join-7289DA?style=flat-square&logo=discord&logoColor=white" alt="Discord"></a>
</p>

<p align="center">
  <a href="#最新消息">特色</a> &nbsp;&middot;&nbsp;
  <a href="#demo">示範</a> &nbsp;&middot;&nbsp;
  <a href="#什麼是-vibe-trading">這是什麼</a> &nbsp;&middot;&nbsp;
  <a href="#快速開始">快速開始</a> &nbsp;&middot;&nbsp;
  <a href="#cli-參考">CLI</a> &nbsp;&middot;&nbsp;
  <a href="#api-伺服器">API</a> &nbsp;&middot;&nbsp;
  <a href="#mcp-外掛">MCP</a> &nbsp;&middot;&nbsp;
  <a href="#專案結構">結構</a>
</p>

<p align="center">
  <a href="#快速開始"><img src="assets/pip-install.svg" height="45" alt="pip install vibe-trading-ai"></a>
</p>

---

## 最新消息

- **2026-04-09**：**資料來源擴充**。現在支援 5 個資料來源並具備自動回退機制（`tushare`、`yfinance`、`OKX`、`AKShare`、`CCXT`），可在零額外設定下回測 A 股、美股、港股、加密貨幣、期貨與外匯。新增 `web_search` 工具（DuckDuckGo）、技能分類（7 類），以及用於智慧選源的 `data-routing` meta-skill。
- **2026-04-08**：新增多市場回測引擎與各市場獨立規則；支援 **Pine Script v6 匯出**，可透過單一指令將策略轉成 TradingView 腳本（`/pine`、API 與前端檢視器皆可用）。
- **2026-04-01**：釋出 **v0.1.0**。初版包含 ReAct agent、64 個技能、29 個 swarm 預設、跨市場回測，以及 CLI、Web UI、MCP server。

---

## 什麼是 Vibe-Trading？

Vibe-Trading 是一個由 AI 驅動的多代理金融工作區，能把自然語言需求轉成可執行的交易策略、研究洞察與投資組合分析，並支援全球多個市場。

### 核心能力

- **策略生成**：根據你的想法自動撰寫交易程式碼
- **智慧資料存取**：5 種資料來源自動回退，跨市場零額外設定
- **績效測試**：使用歷史市場資料驗證策略表現
- **TradingView 匯出**：一鍵轉換為 TradingView 使用的 Pine Script v6
- **專家團隊協作**：可部署專門化 AI agents 進行複雜研究
- **即時更新**：完整分析流程可即時串流觀看

---

## 主要特色

<table width="100%">
  <tr>
    <td align="center" width="25%" valign="top">
      <img src="assets/scene-research.png" height="150" alt="Research"/><br>
      <h3>交易 DeepResearch</h3>
      <img src="https://img.shields.io/badge/68_Skills-FF6B6B?style=for-the-badge&logo=bookstack&logoColor=white" alt="Skills" /><br><br>
      <div align="left">
        支援跨市場、多領域研究分析<br>
        自動生成策略與交易訊號<br>
        巨觀經濟研究與洞察<br>
        透過聊天進行自然語言任務分派
      </div>
    </td>
    <td align="center" width="25%" valign="top">
      <img src="assets/scene-swarm.png" height="150" alt="Swarm"/><br>
      <h3>Swarm 智慧協作</h3>
      <img src="https://img.shields.io/badge/29_Trading_Teams-4ECDC4?style=for-the-badge&logo=hive&logoColor=white" alt="Swarm" /><br><br>
      <div align="left">
        內建 29 組交易團隊預設<br>
        基於 DAG 的多代理編排<br>
        即時決策串流儀表板<br>
        可透過 YAML 自訂團隊
      </div>
    </td>
    <td align="center" width="25%" valign="top">
      <img src="assets/scene-backtest.png" height="150" alt="Backtest"/><br>
      <h3>跨市場回測</h3>
      <img src="https://img.shields.io/badge/5_Data_Sources-FFD93D?style=for-the-badge&logo=bitcoin&logoColor=black" alt="Backtest" /><br><br>
      <div align="left">
        支援 A 股、港美股、加密貨幣、期貨與外匯<br>
        自動回退機制，盡量總能找到可用資料源<br>
        提供日頻與期權投組引擎<br>
        15+ 績效指標與 4 種最佳化器
      </div>
    </td>
    <td align="center" width="25%" valign="top">
      <img src="assets/scene-quant.png" height="150" alt="Quant"/><br>
      <h3>量化分析工具箱</h3>
      <img src="https://img.shields.io/badge/Quant_Tools-C77DFF?style=for-the-badge&logo=wolfram&logoColor=white" alt="Quant" /><br><br>
      <div align="left">
        因子 IC/IR 分析與分位回測<br>
        Black-Scholes 定價與完整 Greeks 計算<br>
        技術型態辨識與偵測<br>
        以 MVO / Risk Parity / BL 進行投組最佳化
      </div>
    </td>
  </tr>
</table>

## 7 大分類，共 68 項技能

- 68 個專業金融技能，分為 7 大類
- 從傳統市場到加密貨幣與 DeFi 均有涵蓋
- 能力範圍從資料來源選擇一路覆蓋到量化研究

| 分類 | 技能數 | 範例 |
|------|--------|------|
| Data Source | 6 | `data-routing`, `tushare`, `yfinance`, `okx-market`, `akshare`, `ccxt` |
| Strategy | 16 | `strategy-generate`, `technical-basic`, `candlestick`, `ichimoku`, `elliott-wave`, `smc`, `multi-factor`, `ml-strategy` |
| Analysis | 15 | `factor-research`, `macro-analysis`, `global-macro`, `valuation-model`, `earnings-forecast`, `credit-analysis` |
| Asset Class | 9 | `options-strategy`, `options-advanced`, `convertible-bond`, `etf-analysis`, `asset-allocation`, `sector-rotation` |
| Crypto | 7 | `perp-funding-basis`, `liquidation-heatmap`, `stablecoin-flow`, `defi-yield`, `onchain-analysis` |
| Flow | 7 | `hk-connect-flow`, `us-etf-flow`, `edgar-sec-filings`, `financial-statement`, `adr-hshare` |
| Tool | 8 | `backtest-diagnose`, `report-generate`, `pine-script`, `doc-reader`, `web-reader` |

## 29 組 Agent Swarm 團隊預設

- 29 組可直接使用的代理團隊
- 預先配置好的金融工作流程
- 涵蓋投資、交易與風險管理場景

| 預設 | 工作流程 |
|------|----------|
| `investment_committee` | 多空辯論 -> 風險審查 -> PM 最終決策 |
| `global_equities_desk` | A 股 + 港美股 + 加密研究員 -> 全球策略師 |
| `crypto_trading_desk` | Funding / basis + liquidation + flow -> 風險經理 |
| `earnings_research_desk` | 基本面 + 修正預期 + 期權 -> 財報策略師 |
| `macro_rates_fx_desk` | 利率 + 外匯 + 商品 -> 巨觀 PM |
| `quant_strategy_desk` | 篩選 + 因子研究 -> 回測 -> 風險稽核 |
| `technical_analysis_panel` | 傳統技術分析 + 一目均衡表 + 諧波 + 艾略特波浪 + SMC -> 共識 |
| `risk_committee` | 回撤 + 尾部風險 + regime review -> 核准 |
| `global_allocation_committee` | A 股 + 加密 + 港美股 -> 跨市場資產配置 |

<sub>另外還有 20+ 專門化預設，可透過 `vibe-trading --swarm-presets` 查看。</sub>

### Demo

<div align="center">
<table>
<tr>
<td width="50%">

https://github.com/user-attachments/assets/4e4dcb80-7358-4b9a-92f0-1e29612e6e86

</td>
<td width="50%">

https://github.com/user-attachments/assets/3754a414-c3ee-464f-b1e8-78e1a74fbd30

</td>
</tr>
<tr>
<td colspan="2" align="center"><sub>自然語言回測與多代理辯論，支援 Web UI 與 CLI</sub></td>
</tr>
</table>
</div>

---

## 快速開始

### 一行安裝（PyPI）

```bash
pip install vibe-trading-ai
```

> **套件名稱與指令名稱不同：** PyPI 套件名稱是 `vibe-trading-ai`。安裝完成後會提供三個指令：
>
> | 指令 | 用途 |
> |------|------|
> | `vibe-trading` | 互動式 CLI / TUI |
> | `vibe-trading serve` | 啟動 FastAPI Web 伺服器 |
> | `vibe-trading-mcp` | 啟動 MCP 伺服器（可供 Claude Desktop、OpenClaw、Cursor 等使用） |

```bash
vibe-trading init              # 互動式設定 .env
vibe-trading                   # 啟動 CLI
vibe-trading serve --port 8899 # 啟動 Web UI
vibe-trading-mcp               # 啟動 MCP server（stdio）
```

### 或選擇一種安裝路徑

| 路徑 | 適合情境 | 時間 |
|------|----------|------|
| **A. Docker** | 想立刻試用，幾乎不做本機設定 | 2 分鐘 |
| **B. 本機安裝** | 開發用途，需要完整 CLI 存取 | 5 分鐘 |
| **C. MCP 外掛** | 想接到既有 agent 工具鏈 | 3 分鐘 |
| **D. ClawHub** | 不 clone，單指令安裝 | 1 分鐘 |

### 先決條件

- 一組 **相容 OpenAI API 的金鑰**（例如 OpenRouter、DeepSeek 等），這是唯一硬性需求
- 路徑 B 需要 **Python 3.11+**
- 路徑 A 需要 **Docker**

> **提示：** 因為有自動回退機制，多數市場不需要額外 API key。`yfinance`（港美股）、`OKX`（加密）與 `AKShare`（A 股、美股、港股、期貨、外匯）都可免費使用。`Tushare` token 為選用項，若未提供會回退到 `AKShare` 取得 A 股資料。

### 路徑 A：Docker（幾乎零設定）

```bash
git clone https://github.com/HKUDS/Vibe-Trading.git
cd Vibe-Trading
cp agent/.env.example agent/.env
# 編輯 agent/.env，設定 OPENAI_API_KEY（必填）
docker compose up --build
```

開啟 `http://localhost:8899`。後端與前端會一起跑在同一個容器內。

### 路徑 B：本機安裝

```bash
git clone https://github.com/HKUDS/Vibe-Trading.git
cd Vibe-Trading
python -m venv .venv

# 啟用虛擬環境
source .venv/bin/activate          # Linux / macOS
# .venv\Scripts\Activate.ps1       # Windows PowerShell

pip install -e .
cp agent/.env.example agent/.env   # 編輯後設定 OPENAI_API_KEY
vibe-trading                       # 啟動互動式 TUI
```

<details>
<summary><b>啟動 Web UI（可選）</b></summary>

```bash
# Terminal 1: API server
vibe-trading serve --port 8899

# Terminal 2: Frontend dev server
cd frontend && npm install && npm run dev
```

開啟 `http://localhost:5899`。前端會將 API 請求代理到 `localhost:8899`。

**正式模式（單一伺服器）：**

```bash
cd frontend && npm run build && cd ..
vibe-trading serve --port 8899     # FastAPI 直接提供 dist/ 靜態檔
```

</details>

### 路徑 C：MCP 外掛

請參考下方的 [MCP 外掛](#mcp-外掛) 章節。

### 路徑 D：ClawHub（單指令）

```bash
npx clawhub@latest install vibe-trading --force
```

這會把 skill 與 MCP 設定下載到你的 agent skills 目錄。詳細說明見下方 [MCP 外掛](#mcp-外掛)。

---

## 環境變數

請編輯 `agent/.env`：

| 變數 | 必填 | 說明 |
|------|:----:|------|
| `OPENAI_API_KEY` | 是 | 相容 OpenAI API 的金鑰（OpenRouter、DeepSeek 等） |
| `OPENAI_BASE_URL` | 通常需要 | API gateway URL（預設：`https://openrouter.ai/api/v1`） |
| `LANGCHAIN_PROVIDER` | 是 | LLM provider 選擇器，例如 `openrouter` |
| `LANGCHAIN_MODEL_NAME` | 是 | 模型名稱，例如 `deepseek/deepseek-v3.2` |
| `TUSHARE_TOKEN` | 否 | A 股資料用的 Tushare Pro token，未提供時會回退到 AKShare |
| `CCXT_EXCHANGE` | 否 | CCXT 交易所名稱，預設為 `binance` |
| `TIMEOUT_SECONDS` | 否 | Agent timeout，預設 2400 秒 |

**免費資料來源（不需金鑰）：** A 股可用 AKShare，港美股可用 yfinance，加密貨幣可用 OKX，100+ 加密交易所可透過 CCXT。系統會依市場自動選擇最佳可用來源。

---

## CLI 參考

```bash
vibe-trading               # 互動式 TUI
vibe-trading run -p "..."  # 單次執行
vibe-trading serve         # API server
```

<details>
<summary><b>TUI 內建 slash commands</b></summary>

| 指令 | 說明 |
|------|------|
| `/help` | 顯示所有指令 |
| `/skills` | 列出全部 68 項金融技能 |
| `/swarm` | 列出 29 組 swarm 團隊預設 |
| `/swarm run <preset> [vars_json]` | 執行 swarm 團隊並即時串流結果 |
| `/swarm list` | 顯示 swarm 執行歷史 |
| `/swarm show <run_id>` | 顯示 swarm 執行詳情 |
| `/swarm cancel <run_id>` | 取消執行中的 swarm |
| `/list` | 最近執行紀錄 |
| `/show <run_id>` | 執行詳情與績效指標 |
| `/code <run_id>` | 查看生成的策略程式碼 |
| `/pine <run_id>` | 匯出給 TradingView 的 Pine Script |
| `/trace <run_id>` | 完整執行回放 |
| `/continue <run_id> <prompt>` | 在既有 run 上補充新指令繼續執行 |
| `/sessions` | 列出聊天 session |
| `/settings` | 顯示執行環境設定 |
| `/clear` | 清除畫面 |
| `/quit` | 離開 |

</details>

<details>
<summary><b>單次執行與參數範例</b></summary>

```bash
vibe-trading run -p "Backtest BTC-USDT MACD strategy, last 30 days"
vibe-trading run -p "Analyze AAPL momentum" --json
vibe-trading run -f strategy.txt
echo "Backtest 000001.SZ RSI" | vibe-trading run
```

```bash
vibe-trading -p "your prompt"
vibe-trading --skills
vibe-trading --swarm-presets
vibe-trading --swarm-run investment_committee '{"topic":"BTC outlook"}'
vibe-trading --list
vibe-trading --show <run_id>
vibe-trading --code <run_id>
vibe-trading --pine <run_id>
vibe-trading --trace <run_id>
vibe-trading --continue <run_id> "refine the strategy"
vibe-trading --upload report.pdf
```

</details>

---

## API 伺服器

```bash
vibe-trading serve --port 8899
```

| Method | Endpoint | 說明 |
|--------|----------|------|
| `GET` | `/runs` | 列出執行紀錄 |
| `GET` | `/runs/{run_id}` | 取得 run 詳情 |
| `GET` | `/runs/{run_id}/pine` | 匯出 Pine Script |
| `POST` | `/sessions` | 建立 session |
| `POST` | `/sessions/{id}/messages` | 傳送訊息 |
| `GET` | `/sessions/{id}/events` | SSE 事件串流 |
| `POST` | `/upload` | 上傳 PDF / 檔案 |
| `GET` | `/swarm/presets` | 列出 swarm 預設 |
| `POST` | `/swarm/runs` | 啟動 swarm run |
| `GET` | `/swarm/runs/{id}/events` | swarm SSE 串流 |

互動式文件：`http://localhost:8899/docs`

---

## MCP 外掛

Vibe-Trading 對任何 MCP 相容客戶端提供 16 個 MCP 工具。它以 stdio 子程序執行，不需要另外架伺服器。**16 個工具中有 15 個在沒有額外 API key 的情況下也可使用**（港美股與加密場景皆可）。只有 `run_swarm` 需要 LLM 金鑰。

<details>
<summary><b>Claude Desktop</b></summary>

將以下內容加入 `claude_desktop_config.json`：

```json
{
  "mcpServers": {
    "vibe-trading": {
      "command": "vibe-trading-mcp"
    }
  }
}
```

</details>

<details>
<summary><b>OpenClaw</b></summary>

將以下內容加入 `~/.openclaw/config.yaml`：

```yaml
skills:
  - name: vibe-trading
    command: vibe-trading-mcp
```

</details>

<details>
<summary><b>Cursor / Windsurf / 其他 MCP 客戶端</b></summary>

```bash
vibe-trading-mcp                  # stdio（預設）
vibe-trading-mcp --transport sse  # 提供給 web client 的 SSE 模式
```

</details>

**已暴露的 MCP 工具（16 個）：** `list_skills`, `load_skill`, `backtest`, `factor_analysis`, `analyze_options`, `pattern_recognition`, `get_market_data`, `read_url`, `read_document`, `read_file`, `write_file`, `list_swarm_presets`, `run_swarm`, `get_swarm_status`, `get_run_result`, `list_runs`。

<details>
<summary><b>從 ClawHub 安裝（單指令）</b></summary>

```bash
npx clawhub@latest install vibe-trading --force
```

> 因為該 skill 會引用外部 API，所以需要 `--force`，否則會觸發 VirusTotal 的自動掃描。原始碼完全開源，可自行檢查。

這會把 skill 與 MCP 設定下載到你的 agent skills 目錄，不需要 clone 專案。

ClawHub 頁面：[clawhub.ai/skills/vibe-trading](https://clawhub.ai/skills/vibe-trading)

</details>

<details>
<summary><b>OpenSpace：可自我演化的技能</b></summary>

所有 68 項金融技能都已發布在 [open-space.cloud](https://open-space.cloud)，並可透過 OpenSpace 的自我演化引擎持續迭代。

若要與 OpenSpace 搭配使用，請在 agent 設定中同時加入兩個 MCP servers：

```json
{
  "mcpServers": {
    "openspace": {
      "command": "openspace-mcp",
      "toolTimeout": 600,
      "env": {
        "OPENSPACE_HOST_SKILL_DIRS": "/path/to/vibe-trading/agent/src/skills",
        "OPENSPACE_WORKSPACE": "/path/to/OpenSpace"
      }
    },
    "vibe-trading": {
      "command": "vibe-trading-mcp"
    }
  }
}
```

OpenSpace 會自動發現全部 68 項技能，支援自動修復、自動改進與社群分享。任何連到 OpenSpace 的 agent 都可以透過 `search_skills("finance backtest")` 搜尋 Vibe-Trading 技能。

</details>

---

## 專案結構

<details>
<summary><b>點此展開</b></summary>

```text
Vibe-Trading/
├─ agent/                          # 後端（Python）
│  ├─ cli.py                       # CLI 入口，提供互動式 TUI 與子指令
│  ├─ api_server.py                # FastAPI server：runs、sessions、upload、swarm、SSE
│  ├─ mcp_server.py                # MCP server：供 OpenClaw / Claude Desktop 使用的 16 個工具
│  ├─ src/
│  │  ├─ agent/                    # ReAct agent 核心
│  │  │  ├─ loop.py                # 主推理迴圈
│  │  │  ├─ skills.py              # skill 載入器（68 份 SKILL.md、7 類）
│  │  │  ├─ tools.py               # 工具編排
│  │  │  ├─ context.py             # system prompt 建構
│  │  │  ├─ memory.py              # run 記憶體 / artifact 儲存
│  │  │  └─ trace.py               # 執行 trace 寫入
│  │  ├─ tools/                    # 21 個 agent 工具
│  │  │  ├─ backtest_tool.py       # 執行回測
│  │  │  ├─ factor_analysis_tool.py
│  │  │  ├─ options_pricing_tool.py
│  │  │  ├─ pattern_tool.py        # 圖表型態辨識
│  │  │  ├─ doc_reader_tool.py     # PDF 閱讀器（含 OCR 回退）
│  │  │  ├─ web_reader_tool.py     # 網頁閱讀器（Jina）
│  │  │  ├─ web_search_tool.py     # DuckDuckGo 網頁搜尋
│  │  │  ├─ swarm_tool.py          # 啟動 swarm 團隊
│  │  │  └─ ...                    # 檔案 I/O、bash、task 等工具
│  │  ├─ skills/                   # 7 大分類，共 68 項金融技能（每項一份 SKILL.md）
│  │  ├─ swarm/                    # Swarm DAG 執行引擎
│  │  ├─ session/                  # 多輪聊天 session 管理
│  │  └─ providers/                # LLM provider 抽象層
│  ├─ backtest/                    # 回測引擎
│  │  ├─ engines/                  # daily_portfolio + options_portfolio
│  │  ├─ loaders/                  # 5 個來源：tushare、okx、yfinance、akshare、ccxt
│  │  │  ├─ base.py                # DataLoader Protocol
│  │  │  └─ registry.py            # Registry 與自動回退鏈
│  │  └─ optimizers/               # MVO、equal vol、max div、risk parity
│  └─ config/swarm/                # 29 組 swarm 預設 YAML
├─ frontend/                       # Web UI（React 19 + Vite + TypeScript）
│  └─ src/
│     ├─ pages/                    # Home、Agent、RunDetail、Compare
│     ├─ components/               # chat、charts、layout
│     └─ stores/                   # Zustand 狀態管理
├─ Dockerfile                      # 多階段建置
├─ docker-compose.yml              # 單指令部署
├─ pyproject.toml                  # 套件設定與 CLI 入口
└─ LICENSE                         # MIT
```

</details>

---

## 生態系

Vibe-Trading 是 **[HKUDS](https://github.com/HKUDS)** agent 生態系的一部分：

<table>
  <tr>
    <td align="center" width="25%">
      <a href="https://github.com/HKUDS/ClawTeam"><b>ClawTeam</b></a><br>
      <sub>Agent Swarm Intelligence</sub>
    </td>
    <td align="center" width="25%">
      <a href="https://github.com/HKUDS/nanobot"><b>NanoBot</b></a><br>
      <sub>Ultra-Lightweight Personal AI Assistant</sub>
    </td>
    <td align="center" width="25%">
      <a href="https://github.com/HKUDS/CLI-Anything"><b>CLI-Anything</b></a><br>
      <sub>Making All Software Agent-Native</sub>
    </td>
    <td align="center" width="25%">
      <a href="https://github.com/HKUDS/OpenSpace"><b>OpenSpace</b></a><br>
      <sub>Self-Evolving AI Agent Skills</sub>
    </td>
  </tr>
</table>

---

## 免責聲明

Vibe-Trading 僅供研究、模擬與回測使用。它不是投資建議，也不會直接執行實盤交易。過去績效不保證未來結果。

## 授權

MIT License，請參考 [LICENSE](LICENSE)

---

<p align="center">
  感謝造訪 <b>Vibe-Trading</b>
</p>
<p align="center">
  <img src="https://visitor-badge.laobi.icu/badge?page_id=HKUDS.Vibe-Trading&style=flat" alt="visitors"/>
</p>
