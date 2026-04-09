# Vibe-Trading 使用手冊（繁體中文）

這份手冊只講「怎麼用」。如果你現在已經看到這個畫面：

```text
Vibe-Trading v0.1.0
Type a natural-language request to start, or use /commands:
```

代表你已經成功進入互動模式，接下來只要輸入自然語言需求，或使用 `/commands` 即可。

---

## 1. 最短上手流程

### 步驟 1：確認 `.env`

至少要有這幾個欄位：

```env
LANGCHAIN_PROVIDER=openrouter
OPENAI_API_KEY=你的金鑰
OPENAI_BASE_URL=https://openrouter.ai/api/v1
LANGCHAIN_MODEL_NAME=deepseek/deepseek-v3.2
LANGCHAIN_TEMPERATURE=0.0
TIMEOUT_SECONDS=2400
```

如果只是先用港股、美股、加密貨幣，多數情況下 **不用額外資料 API key** 也能跑。

### 步驟 2：啟動

```bash
vibe-trading
```

### 步驟 3：直接輸入一句需求

例如：

```text
Backtest BTC-USDT MACD strategy for the last 90 days
```

或中文也可以：

```text
請回測 BTC-USDT 最近 90 天的 MACD 策略，列出總報酬、Sharpe、最大回撤，並簡短解讀結果
```

---

## 2. 你現在這個畫面要怎麼用

在 `>` 提示符號後面，你有兩種輸入方式。

### 方式 A：直接打自然語言

這是最常用的方式。你只要像跟分析師講話一樣輸入需求。

範例：

```text
分析 AAPL 最近半年的動能狀況，給我可能的進出場規則
```

```text
比較 TSLA 與 NVDA 最近一年的報酬、波動與回撤
```

```text
請幫我設計一個適合 000001.SZ 的 RSI 均值回歸策略，並回測
```

### 方式 B：打 slash 指令

這些是系統內建指令：

| 指令 | 作用 |
|------|------|
| `/help` | 顯示完整指令說明 |
| `/skills` | 列出可用技能 |
| `/list` | 查看最近執行過的 run |
| `/show <run_id>` | 查看某次 run 的結果 |
| `/code <run_id>` | 查看產生的策略程式碼 |
| `/pine <run_id>` | 查看對應的 Pine Script |
| `/trace <run_id>` | 查看執行過程 |
| `/continue <run_id> <prompt>` | 針對既有 run 接著問 |
| `/swarm` | 查看 swarm 團隊預設 |
| `/swarm run <preset> {vars}` | 執行一組多代理團隊 |
| `/swarm list` | 查看 swarm 執行紀錄 |
| `/swarm show <run_id>` | 查看某次 swarm 結果 |
| `/settings` | 看目前模型與設定 |
| `/clear` | 清畫面 |
| `/quit` | 離開 |

---

## 3. 建議你先做的三個動作

如果你是第一次用，建議照這個順序：

### 先看設定

```text
/settings
```

你要確認至少這幾項不是空的：

- `Provider`
- `Model`
- `Timeout`

### 再看有哪些能力

```text
/skills
```

這會列出系統內建的金融技能。你不用全部記，只要知道它會根據需求自動挑技能。

### 最後跑一個簡單案例

```text
回測 AAPL 最近 180 天的 20 日均線突破策略，資金 100000，列出主要績效
```

---

## 4. 最常見的使用場景

## 4.1 回測策略

這是最直接的用途。你可以指定：

- 標的
- 時間範圍
- 策略邏輯
- 初始資金
- 想看的績效指標

### 範例 1：最基本回測

```text
回測 BTC-USDT 最近 90 天的 MACD 策略
```

### 範例 2：指定輸出內容

```text
回測 AAPL 最近一年的 RSI 策略，列出總報酬、年化報酬、Sharpe、最大回撤與交易次數
```

### 範例 3：指定規則更完整

```text
請建立一個 ETH-USDT 策略：
1. RSI 小於 30 進場
2. RSI 大於 55 出場
3. 每次投入 20% 資金
4. 回測最近 180 天
最後請解釋這個策略適合什麼市場狀態
```

### 範例 4：A 股

```text
回測 000001.SZ 最近一年布林通道均值回歸策略，列出績效並判斷是否穩定
```

### 範例 5：港股

```text
分析 0700.HK 最近 6 個月走勢，設計一個順勢策略並回測
```

---

## 4.2 生成策略

如果你不確定怎麼寫規則，可以先讓它幫你設計。

### 範例 1：請它先想策略

```text
請為 NVDA 設計一個短中期趨勢策略，要求規則清楚、可回測、不要太複雜
```

### 範例 2：指定風格

```text
幫我設計一個保守型的 SPY 波段策略，降低最大回撤優先，其次才是報酬
```

### 範例 3：指定市場與方法

```text
為 BTC-USDT 設計一個結合均線與動能的策略，並直接回測最近 120 天
```

---

## 4.3 研究個股或市場

你不一定要回測，也可以只做研究分析。

### 範例 1：動能分析

```text
分析 AAPL 最近半年的動能、趨勢與風險，給出簡潔結論
```

### 範例 2：比較兩個標的

```text
比較 MSFT 與 GOOGL 最近一年的報酬、波動、回撤與趨勢強度
```

### 範例 3：巨觀角度

```text
請用巨觀與風險資產角度，分析現在黃金、美元與美股可能的關係
```

### 範例 4：產業研究

```text
分析目前 AI 伺服器供應鏈中，NVIDIA、台積電與廣達的投資邏輯差異
```

---

## 4.4 因子與量化分析

如果你想做比較量化的研究，可以直接講。

### 範例 1：因子研究

```text
對 AAPL 做簡單因子分析，看看動能與均值回歸訊號哪個比較有效
```

### 範例 2：投組比較

```text
請比較等權重與風險平價配置在這組資產上的差異：SPY, TLT, GLD, BTC-USD
```

### 範例 3：技術型態辨識

```text
檢查 TSLA 最近 6 個月是否有頭肩頂、雙底或突破整理型態
```

---

## 4.5 用 Swarm 多代理團隊分析

`/swarm` 適合比較複雜的任務，例如多空辯論、風險審查、研究團隊協作。

### 先看有哪些預設

```text
/swarm
```

### 直接執行一組團隊

```text
/swarm run investment_committee {"topic":"BTC next 3 months outlook"}
```

### 更多例子

```text
/swarm run global_equities_desk {"topic":"Compare US tech vs China internet in the next quarter"}
```

```text
/swarm run quant_strategy_desk {"topic":"Find a robust trend-following idea for gold"}
```

### 看 Swarm 歷史

```text
/swarm list
```

### 看某次 Swarm 詳情

```text
/swarm show <run_id>
```

---

## 5. 怎麼看結果

每跑完一次，系統都會產生一個 `run_id`。你之後可以用這些指令查看。

### 查看最近執行紀錄

```text
/list
```

### 查看某次結果

```text
/show <run_id>
```

### 看它產生的策略程式碼

```text
/code <run_id>
```

### 匯出成 Pine Script

```text
/pine <run_id>
```

這個功能適合把策略搬去 TradingView。

### 看完整執行過程

```text
/trace <run_id>
```

如果你想知道它用了哪些工具、怎麼推理，這個很有用。

### 針對舊結果繼續問

```text
/continue <run_id> 請把這個策略改成保守一點，優先降低最大回撤
```

或：

```text
/continue <run_id> 請加上停損與停利，再重新評估
```

---

## 6. 最實用的提示詞寫法

如果你發現它回答太模糊，通常不是系統壞掉，而是提示詞不夠具體。建議你每次至少講清楚 4 件事：

- 標的
- 時間區間
- 想做的事
- 想看到的輸出

### 不夠好的寫法

```text
幫我分析股票
```

### 較好的寫法

```text
分析 AAPL 最近一年的趨勢、波動與回撤，最後用 5 點條列給我投資觀察
```

### 很好的寫法

```text
請分析 AAPL 最近 252 個交易日的價格表現：
1. 趨勢方向
2. 波動度變化
3. 最大回撤
4. 是否適合做趨勢追蹤
最後請給我一個保守版與積極版的交易想法
```

---

## 7. 可以直接複製的高實用範例

## 7.1 新手最容易成功的範例

```text
回測 BTC-USDT 最近 90 天的 MACD 策略，列出總報酬、Sharpe、最大回撤
```

```text
分析 AAPL 最近半年趨勢，告訴我現在比較像多頭、盤整還是轉弱
```

```text
請為 TSLA 設計一個簡單可回測的均線策略，並直接回測最近 180 天
```

## 7.2 偏交易決策的範例

```text
比較 BTC、ETH、SOL 最近 3 個月的相對強弱，並給出資金配置建議
```

```text
幫我做一個短線策略，適用於波動大的加密市場，並說明風險
```

```text
分析 QQQ 最近是否適合做突破追價，請給進場條件、出場條件與風險提醒
```

## 7.3 偏投資研究的範例

```text
分析台積電的投資邏輯，從產業地位、成長性、風險三個角度整理
```

```text
比較 NVIDIA、AMD、Intel 在 AI 趨勢下的投資差異
```

```text
請用基本面與市場情緒角度，分析特斯拉目前的多空論點
```

## 7.4 偏量化研究的範例

```text
找出一個適合黃金的趨勢追蹤策略，並回測最近兩年
```

```text
請針對 SPY 設計一個低回撤策略，報酬不是第一優先
```

```text
檢查 ETH-USDT 最近半年是否存在均值回歸特性，若有請設計可回測規則
```

---

## 8. 非互動模式也能用

如果你不想進入互動介面，可以直接單次執行。

### 直接帶 prompt

```bash
vibe-trading run -p "Backtest BTC-USDT MACD strategy for the last 90 days"
```

### 從檔案讀 prompt

```bash
vibe-trading run -f strategy.txt
```

### 用 pipe 傳入

```bash
echo "Analyze AAPL momentum and risk" | vibe-trading run
```

這種方式適合腳本化、批次化或自動化。

---

## 9. Web 介面怎麼用

如果你比較不想用終端機，可以啟動 Web UI：

```bash
vibe-trading serve --port 8899
```

然後打開：

```text
http://localhost:8899
```

如果你是前後端分開開發模式，可能會是前端 dev server 提供的網址，例如 `http://localhost:5899`。

---

## 10. 什麼情況下該用哪一種方式

### 用互動 CLI

適合：

- 邊問邊改
- 要看 `/list`、`/show`、`/trace`
- 想快速試策略

### 用單次命令

適合：

- 只跑一個任務
- 寫 batch script
- 自動化處理

### 用 Swarm

適合：

- 複雜研究題目
- 要多角度辯論
- 想做投資委員會式分析

### 用 Web UI

適合：

- 不想一直打終端機
- 想用瀏覽器看結果

---

## 11. 常見問題

### Q1：我進入畫面後不知道要打什麼

先直接輸入這句：

```text
回測 BTC-USDT 最近 90 天的 MACD 策略，列出總報酬、Sharpe、最大回撤
```

這通常是最容易成功的第一個例子。

### Q2：我要先選 skill 嗎？

不用。大多數情況你直接講需求就好，系統會自己選適合的技能。

### Q3：我要先知道 run_id 嗎？

第一次不用。等你跑完後，再用：

```text
/list
```

去看剛剛那次的 `run_id`，之後才用 `/show`、`/code`、`/pine`、`/trace`。

### Q4：中文可以嗎？

可以。英文通常對 ticker、技術指標名稱更穩定，但中文需求也能使用。

### Q5：沒有 Tushare token 可以用嗎？

可以。很多場景會自動回退到其他免費資料來源。

### Q6：它適合拿來下單嗎？

不適合。這個專案目前重點是研究、分析、策略生成與回測，不是實盤自動交易。

---

## 12. 建議你的第一天用法

照這個順序最實際：

1. 輸入 `/settings`，確認模型設定正常。
2. 輸入 `/skills`，知道系統大概能做什麼。
3. 跑一個最簡單回測：

```text
回測 BTC-USDT 最近 90 天的 MACD 策略，列出總報酬、Sharpe、最大回撤
```

4. 跑完後輸入：

```text
/list
```

5. 找到 `run_id` 後輸入：

```text
/show <run_id>
```

6. 如果結果不滿意，再接著輸入：

```text
/continue <run_id> 請降低最大回撤，重新設計策略
```

這樣你就已經掌握 Vibe-Trading 最核心的使用流程。

