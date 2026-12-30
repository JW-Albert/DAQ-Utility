# 架構說明

回到 [README](../README.md)。

## 元件

| 元件 | 位置 | 職責 |
|---|---|---|
| 主程式 | `main.cpp` | 讀取設定、詢問標籤、輪詢三個來源、處理按鍵 |
| `NiDAQHandler` | `include/NiDAQ.cpp` | 依 INI 建立 NI-DAQmx 工作，在獨立執行緒讀取 |
| `AudioDAQ` | `include/AudioDAQ.cpp` | 偵測並設定 ALSA 裝置，在獨立執行緒擷取 |
| `CSVWriter` | `include/CSVWriter.cpp` | 把資料塊附加到目前的 CSV，並換檔 |
| INI 解析 | `include/iniReader/` | 第三方函式庫 inih |

`AudioDAQ` 類別與 [AudioDAQ-C-Package-Unit](https://github.com/JW-Albert/AudioDAQ-C-Package-Unit) 相同。

## 一次測試的流程

1. 讀取 `API/` 的設定，初始化 NI 工作與兩個音效裝置。任一失敗就結束程式。
2. 詢問標籤，在 `output/` 的三個子目錄各建立一個資料夾。
3. 依序啟動 NI 工作與兩個音效裝置。三者的起始時間不同，沒有硬體觸發。
4. 主迴圈比較各來源的讀取次數。次數增加時，取出最新一塊並附加到 CSV。
5. 每累積 `second` 塊就換一個新檔名。
6. 按 `Q` 後停止三個來源，回到第 1 步。

## 執行緒與緩衝區

程式共有四個執行緒：主執行緒、NI 讀取，以及兩個音訊擷取。

- **NI**：讀取執行緒寫入暫存緩衝區，完成後在鎖內與資料緩衝區交換。主執行緒取得指標後就離開鎖，之後的複製沒有保護。
- **音訊**：擷取執行緒直接更新共用的 `vector`，沒有鎖。
- 兩者都只保留最新一塊，沒有佇列。主迴圈錯過的資料塊無法補回。

## 音訊格式

16 位元有號整數（`S16_LE`）、單聲道，每次讀取的樣本數等於取樣率。發生 overrun 時會印出訊息並重新準備裝置，CSV 內沒有標記。
