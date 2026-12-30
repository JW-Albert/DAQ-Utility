# 設定說明

所有設定檔都在 `API/`。每次輸入新標籤前，程式會重新讀取一次。回到 [README](../README.md)。

## Master.ini

```ini
[SaveUnit]
second = 60
```

`second` 是每個 CSV 包含的資料塊數，每塊約 1 秒。沒有設定時使用 60。

也可以用工具產生，須在該目錄內執行：

```bash
cd Master_ini_Maker
make
./main
```

## AudioDAQ_1.ini 與 AudioDAQ_2.ini

```ini
[AudioDAQ]
device=1
sampleRate=44100
```

| 欄位 | 說明 |
|---|---|
| `device` | 裝置在偵測清單中的編號，從 0 開始 |
| `sampleRate` | 要求的取樣率，單位 Hz。實際值由 ALSA 決定，啟動時會印出 |

`AudioDAQ_ini_Maker` 會列出裝置並寫入這兩個檔案，同樣要在自己的目錄內執行：

```bash
cd AudioDAQ_ini_Maker
make
./main
```

主程式固定使用兩個音效裝置，所以要選兩次，再輸入 `q`。編號只接受一位數，兩個裝置會套用相同的取樣率。

使用者需要音效裝置的存取權限，通常要加入 `audio` 群組。

## NiDAQ.ini

這是 NI MAX 的匯出檔。程式只使用下列欄位：

| 區段 | 使用的欄位 |
|---|---|
| `DAQmxChannel`（共用） | `ChanType`、`PhysicalChanName`、`AI.MeasType`、`AI.Min`、`AI.Max` |
| `DAQmxChannel`（電流） | `AI.CurrentShunt.Resistance` |
| `DAQmxChannel`（加速度） | `AI.Accel.Sensitivity`、`AI.Excit.Val` |
| `DAQmxTask`（只用第一個） | `SampClk.Rate`、`SampQuant.SampPerChan` |

- 支援的 `AI.MeasType` 為 `Voltage`、`Current` 與 `Accelerometer`。
- `SampClk.Rate` 與 `SampQuant.SampPerChan` 必須相同。程式用前者決定讀取量，用後者決定緩衝區大小，兩者不同時會讀取失敗或存取超出範圍的記憶體。
- 修改 `PhysicalChanName` 時，裝置名稱要與 NI MAX 中的名稱一致。

repo 內的設定為 NI 9234 的三個加速度通道，取樣率 12,800 Hz，裝置為模擬。
