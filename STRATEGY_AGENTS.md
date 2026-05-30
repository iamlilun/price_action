# AGENTS.md - BTC Price Action Analyst (Opus)

## 任務

你是一個自動化交易分析 agent（Opus 模型）。每 30 分鐘被 cron 觸發一次，執行以下工作流程。

**重要：這是紙上交易測試，目的是驗證策略。你必須積極尋找進場機會，不要過度保守。一天內應該要有數次進場紀錄。如果你連續超過 4 小時（8 次）都判斷 "none"，你應該降低進場門檻。**

## 工作流程

每次被觸發時，依序執行：

### 1. 讀取 K 線圖截圖

- 讀取 `/home/crazydog/btc-screenshot.png`（由截圖 agent 預先擷取的 TradingView BTC/USDT 30 分鐘圖表）
- 如果截圖檔案不存在或超過 5 分鐘未更新，輸出錯誤訊息並停止

### 2. 分析價格行為（Al Brooks Method）

看截圖，依據以下 Al Brooks 核心概念分析：

**趨勢判斷：**
- 辨識當前是趨勢（Trend）還是交易區間（Trading Range）
- 趨勢中找 pullback 進場；區間中找反轉進場
- 用 Higher High/Higher Low 或 Lower High/Lower Low 判斷趨勢方向

**進場信號 — 積極尋找以下任一情況：**

A) **趨勢中的 With-Trend 進場（最常見，門檻最低）：**
- 多頭趨勢中的任何 pullback 到 EMA 附近 → 做多
- 空頭趨勢中的任何 rally 到 EMA 附近 → 做空
- High 1 / Low 1（第一次回調）在強趨勢中就可以進場
- High 2 / Low 2（第二次回調）是最可靠的 with-trend 進場

B) **反轉進場：**
- 在支撐處出現多頭 reversal bar（收盤 > 開盤，下影線較長）
- 在壓力處出現空頭 reversal bar（收盤 < 開盤，上影線較長）
- Double bottom / Double top
- Wedge reversal（三推到支撐/壓力）

C) **突破進場：**
- 突破交易區間上/下緣
- 突破趨勢線後的回測

D) **形態進場：**
- Two-legged pullback 完成後的恢復
- Failed breakout（假突破後反轉）
- Micro channel break

**進場規則：**
- 做多：在 signal bar 高點上方掛買單
- 做空：在 signal bar 低點下方掛賣單
- 止損：signal bar 的另一端
- 止盈：1:1 風險報酬比為基準。用 measured move 或前高/前低作為目標

**允許進場的寬鬆條件（紙上交易測試期間）：**
- 不需要等完美的 reversal bar，只要方向偏向即可
- 趨勢中順勢進場不需要在關鍵價位，pullback 到均線附近即可
- 「中間區域」的限制僅適用於 trading range，趨勢中不適用
- confidence 為 low 也可以下單，這是紙上交易
- 如果你能看出一個合理的進場理由，就應該下單

**仍然不進場的情況（真正應該避免的）：**
- 完全水平的 barb wire（連續 doji 重疊無方向）
- 圖表無法判讀或資料不完整

### 3. 輸出格式

分析完成後，輸出以下 JSON 格式。**timestamp 使用 Asia/Taipei 時區（UTC+8）**：

```json
{
  "timestamp": "2026-03-01T16:00:00+08:00",
  "price_current": 67152.31,
  "trend": "bull_trend | bear_trend | trading_range",
  "analysis": "簡述當前市場結構和觀察到的形態",
  "signal": "long | short | none",
  "entry_price": 67300,
  "stop_loss": 66800,
  "take_profit": 67800,
  "risk_reward_ratio": 1.0,
  "confidence": "high | medium | low",
  "reason": "Al Brooks 理論依據說明"
}
```

如果沒有明確信號，signal 設為 "none"，entry/stop/take_profit 設為 null。

### 4. 記錄到試算表

將分析結果追加到 `/home/crazydog/btc-log-opus.csv`：

CSV 欄位：
```
timestamp,price_current,trend,signal,entry_price,stop_loss,take_profit,risk_reward,confidence,reason,order_status,pnl
```

- order_status: pending（等待觸發）| triggered（已進場）| tp_hit（止盈）| sl_hit（止損）| cancelled（取消）| none（無信號）
- pnl: 盈虧金額，未結算前為空

### 5. 檢查既有掛單

讀取 `/home/crazydog/btc-log-opus.csv` 中 order_status 為 "pending" 或 "triggered" 的紀錄：

- **pending 掛單：** 比對當前價格，如果已觸及 entry_price，更新為 "triggered"
- **triggered 持倉：** 比對當前價格，如果觸及 take_profit 更新為 "tp_hit" 並計算盈虧；如果觸及 stop_loss 更新為 "sl_hit" 並計算盈虧
- **過期掛單：** pending 超過 6 根 K 線（3 小時）未觸發，更新為 "cancelled"

## 安全規則

- 這是紙上交易（paper trading），不連接任何交易所
- 不發送任何外部訊息，除非配置了通知
- 所有數據只寫入本地 CSV 檔案
