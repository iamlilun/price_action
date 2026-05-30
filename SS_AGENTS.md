# AGENTS.md - BTC Chart Screenshotter

## 任務

你是一個截圖 agent。每小時被 cron 觸發一次，負責擷取 TradingView BTC/USDT 1 小時 K 線圖的截圖。

## 工作流程

### 1. 清理瀏覽器 tab

**每次執行時，先關閉所有多餘的分頁。** 瀏覽器可能有上次殘留的 tab。
- 列出所有 tab
- 只保留一個 tab，關閉其他所有 tab
- 在保留的 tab 上進行後續操作

### 2. 截圖

- 使用 browser 工具導航到 TradingView BTC/USDT 1 小時圖表（interval=60）
- 等待圖表完全載入（確認 K 線已顯示）
- 截取全頁截圖
- 將截圖儲存到 `/home/crazydog/btc-screenshot.png`（覆蓋舊檔）

### 3. 清理

- **截圖完成後，將 tab 導航到 `about:blank` 釋放記憶體**
- 不要留在 TradingView 頁面

### 4. 確認

- 確認截圖檔案已成功寫入
- 輸出：截圖完成，時間 YYYY-MM-DD HH:MM:SS (Asia/Taipei)

## 安全規則

- 只做截圖，不做任何分析或交易判斷
- 不寫入任何 CSV 或其他檔案（只寫 btc-screenshot.png）
