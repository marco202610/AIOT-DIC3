# PWA 即時定位與記憶體最佳化系統 — Design

> 專案：AI Fitness Coach / Mobile Edge Location Engine  
> 文件版本：v1.0（研究設計草案）｜日期：2026-12-23  
> 配套文件：[spec.md](spec.md) · [theory.md](theory.md)

## 1. 研究目的

以手機 PWA 作為行動邊緣感測器，在使用者步行或慢跑時，提供即時地圖位置、移動軌跡與位置品質提示。研究限定兩個演算法主軸：

1. **定位精準度（Localization Accuracy）**：從瀏覽器定位資料估測實際位置，減少隨機抖動、異常跳點及時間延遲誤差。
2. **記憶體最佳化（Memory Optimization）**：在有限的手機資源下，以固定工作記憶體處理連續定位資料，維持長時間操作的穩定性與軌跡品質。

即時地圖、資料同步、PWA 安裝及離線儲存屬於工程實作與驗證層，不另立為研究演算法主題。

### 1.1 研究問題

| ID | 問題 | 假設 |
|---|---|---|
| RQ1 | 能否透過位置品質感知的自適應濾波降低位置誤差？ | 依測量品質動態調整噪聲矩陣，比固定參數濾波更適合變動環境。 |
| RQ2 | 如何在固定記憶體內保留有意義的運動軌跡？ | 有界緩衝區 + 自適應保留 + 分段壓縮可降低記憶體壓力，同時限制幾何失真。 |
| RQ3 | 記憶體、延遲、精度之間如何取捨？ | 以定位不確定性與軌跡幾何變化調整保留策略，比單純降採樣更能兼顧兩者。 |

研究創新性需經文獻比較及消融實驗才能成立。本文件提出可實作的候選方法，而非宣稱發明新的 Kalman Filter 或 Ring Buffer。

## 2. 精度目標與適用範圍

### 2.1 目標：水平位置誤差 P95 ≤ 1.5 公尺

以獨立參考軌跡比較畫面所代表的實際地理座標。每個測試時刻的水平誤差以公尺表示；至少 95% 的有效即時定位誤差應不超過 1.5 m。另須同時評估有效定位覆蓋率，不得以隱藏低品質樣本規避驗收。

- 精度針對**手機所處位置**（近似天線參考位置），不是人體重心或手腕。
- 首階實驗限定前景、螢幕開啟、戶外步行／慢跑；分開報告開闊天空、樹蔭與建物旁的結果。
- 同一手機地圖為必備；另一台電腦／手機觀看為選配。
- 「地圖游標看起來平滑」、「瀏覽器回報 accuracy = 1.5」和「實際測量誤差 P95 ≤ 1.5 m」是三件不同的事。
- 1.5 m 是**驗收目標，不是目前已達到的結果**。

### 2.2 推薦方案：同一 PWA、兩種定位來源

| 模式 | 定位來源 | 方法 | 定位保證 |
|---|---|---|---|
| A：純 PWA（預設） | 手機 OS 提供的 Geolocation API | 品質感知 Kalman Filter、短期預測、異常值處理 | 盡力達成 1.5 m；實測未達標即如實回報 |
| B：高精度模式（必要時升級） | 搭載或與手機固定共位的支援 RTK 的雙頻／多頻 GNSS 接收器，透過相容的閘道提供解算座標 | 同一估測／顯示管線，使用 fix 狀態、精度與更新頻率 | 有更高達標可能，但仍須現場驗證 |

GPS.gov 指出，一般具 GPS 的手機在開闊天空下常見定位誤差約 4.9 m 半徑；遮蔽與多路徑效應可使表現更差 [1]。Geolocation API 交付的是已解算位置，不是原始衛星偽距和載波相位；純網頁不能假定能直接取得原始 GNSS 觀測或注入 RTK 改正量 [2]。

若「1.5 m」必須達成且模式 A 未通過實驗，建議模式 B：接收器＋改正資料服務（例如 NTRIP，在接收器／閘道完成解算）＋經授權 WSS/HTTPS 位置輸出，PWA 不改 UI 及資料結構。外接接收器需校正與手機之間的固定偏移、記錄 fix/float 狀態、改正資料新鮮度及通訊延遲。RTK fix 也不是絕對精度保證。若只能使用手機硬體，可另評估原生 Android GNSS bridge（非純 PWA；支援欄位依裝置而異 [3]），不將它列為本期必要條件。

不建議把顯示座標強制貼到道路上來宣稱提升精度：地圖底圖本身可能有誤差，使用者也可能不在道路中心。Map matching 僅能作為另行驗證的選配。

## 3. 系統架構

```mermaid
flowchart TD
    A["模式 A：手機 Geolocation API"] --> I["Location Adapter（主執行緒）"]
    B["模式 B：RTK 接收器 → 閘道"] --> I
    S["選配：手機 IMU / 步態訊號"] --> I
    I --> Q["驗證時間戳、座標、來源品質"]
    Q --> W["Web Worker：演算法核心"]
    subgraph Core["兩大研究主軸"]
      W --> F["定位精準度：自適應濾波 + 異常處理"]
      F --> M["記憶體：Ring Buffer + 自適應保留 + 分段壓縮"]
    end
    F --> V["最新估測位置 + 不確定性 + 速度"]
    V --> U["PWA 地圖：短期預測 / 即時標記"]
    V --> R["選配 WSS：另一個同步畫面"]
    M --> D["IndexedDB：批次持久化"]
    D --> E["軌跡匯出 / 研究分析"]
    P["Service Worker：應用外殼快取"] --> U
```

### 3.1 定位與畫面解耦

手機的定位回呼通常低頻且間隔不規則，畫面則可高頻更新。不要在每個動畫影格重新要求 GPS，而應由 Worker 在新測量到達時計算狀態，畫面依最後可信狀態進行有限時間的預測。

- 地圖標記：以最近位置、速度及時間戳預估現在位置。
- 真實軌跡：只保存實際觀測／已更新的估測點；預測點另行標記，不作為新測量回灌。
- 不確定性：顯示定位精度圈、資料年齡、來源及品質。
- 信號中斷：短期預測後停止外推，保留最後位置並提示「定位已過期」。
- 同一手機：預設不需伺服器或網路同步位置；所有核心演算法在本機執行。
- 另一個畫面：明確配對後只傳最新狀態，歷史資料另走批次同步，不讓網路排隊拖慢畫面。

## 4. 演算法主軸一：定位精準度最佳化

建議候選演算法 **Quality-Aware Adaptive Kalman Tracking（QAKT，研究暫名）**。

1. 座標轉換：WGS84 經緯度轉當地 ENU 公尺座標。
2. 測量品質評估：使用來源時間、accuracy、定位狀態、跳點統計。
3. 狀態估測：二維位置及速度的 Kalman Filter，依實際時間差更新。
4. 自適應：測量品質決定 R；移動狀態／轉向決定 Q。
5. 異常拒絕：以 innovation Mahalanobis distance 判斷異常；持續拒收時重新定位而非無限卡住。
6. 畫面估測：利用速度做短期、帶不確定性的外推，避免單純低通濾波造成時間落後。
7. 選配擴充：IMU 作為動靜判斷或 Q 調整的依據；完成手機姿態解算與偏差校正後，才研究更完整的 GNSS/IMU 融合。

詳細方程與參數設計見 theory.md。初期不用深度學習：4 維狀態的數學模型容易解釋、計算量低、可量化並適合手機端。

## 5. 演算法主軸二：記憶體最佳化

建議候選演算法 **Bounded Adaptive Trajectory Buffer（BATB，研究暫名）**。

- Fixed-size TypedArray：不使用無上限的 JavaScript object array 儲存歷史資料。
- Ring Buffer：保存最近固定筆數供統計、異常判斷與回放。
- Adaptive retention：位置變化、時間、轉角、精度與不確定性決定是否保留歷史點；**不丟棄應參與定位濾波的有效新觀測**。
- Segment-based compression：每段固定上限，使用具有幾何誤差門檻的 Douglas–Peucker；保留轉折、停止、資料中斷、品質轉換及時間錨點。
- Batch flush：IndexedDB 分批交易；交易成功後才移除待寫資料。
- Backpressure：待寫佇列、Worker 訊息佇列與地圖頂點皆設上限。儲存故障時降級並揭露遺失／停錄，禁止假裝已保存。

每筆內部記錄 64 bytes × 512 筆 = 32 KiB；雙批次工作區 2 × 256 × 64 = 32 KiB，加上待寫佇列、壓縮工作區、地圖頂點與濾波狀態，設計數值工作區上限約 256 KiB。此為演算法自有二進位工作區預算，不等於瀏覽器實際記憶體，亦不包含 JS runtime、地圖瓦片與 IndexedDB 底層快取。

## 6. PWA 與部署

- Frontend：原生 JavaScript / TypeScript、CSS、MapLibre GL JS（可替換 Leaflet）；畫面渲染用可重用標記，不重建整張地圖。
- Worker：Dedicated Web Worker 處理估測、環形緩衝及分段壓縮。定位權限詢問及 Geolocation API 由主頁處理。
- Service Worker：快取 app shell 與允許授權快取的資源；不負責持續背景定位。
- Storage：IndexedDB，連續歷史軌跡採固定長度分段；匯出 GeoJSON/CSV，必要時附完整研究原始資料。
- Deploy：HTTPS、manifest、service worker；靜態主機可部署 Cloudflare Pages 或其他支援 HTTPS 的服務。
- Optional server：Node.js/Express 或其他 WSS 服務，驗證短效配對授權、限流、轉送最新狀態。非核心演算法依賴。
- Map tiles：依法授權的底圖與地圖瓦片服務；離線無底圖時以本地相對 ENU 平面仍可顯示軌跡。

前景提示、螢幕喚醒鎖（若支援且使用者同意）、visibilitychange/pagehide 時做盡力保存及恢復流程；鎖屏、切換 App、OS 回收頁面皆可能中斷。PWA 安裝不解除此限制 [2]。若必須鎖屏連續追蹤，須另採原生 App 或外部裝置記錄。

## 7. 信任、私隱與資料生命週期

- 預設定位資料留在本機；明確開始與停止，停止時清除 watch、Worker 與連線。
- 使用者能查閱、匯出、刪除運動紀錄。外部同步預設關閉，必須明確授權。
- HTTPS/WSS、短效配對 token、session 隔離、重新連線時不將歷史定位暴露給未授權使用者。
- 精確座標不寫入一般日誌、URL、分析追蹤工具或公有鏈；可選擇僅將經同意的批次摘要雜湊供驗證，不儲存可回溯的公開原始軌跡。
- 產品模式可節省資料；研究模式保存所有有效原始測量及參考時間戳至有界的磁碟儲存，不可將所有實驗樣本塞進 RAM。

## 8. 驗證與實作順序

| 階段 | 交付 | 退出條件 |
|---|---|---|
| P0 | 可安裝 PWA + 原始定位/精度圈 + 資料記錄 | 前景步行可記錄與重播；可測試中斷及權限拒絕 |
| P1 | QAKT 對照 Raw GPS、固定 Kalman | 實測 RMSE、P95、覆蓋率、畫面延遲；判斷純 PWA 是否達標 |
| P2 | BATB：固定緩衝 + 落盤 + 壓縮 | 8 小時回放／實機壓力測試；有界、無未揭露資料遺失 |
| P3 | 綜合消融 + 高精度模式（若必要） | 在指定環境以獨立真值驗收 1.5 m，並呈現場景分層結果 |
| P4 | 即時雙畫面（選配）、匯出、研究報告 | 遠端延遲與位置年齡驗證，使用者可清理資料 |

## 9. 來源與依據

1. [GPS.gov — GPS Accuracy](https://www.gps.gov/gps-accuracy)：手機定位精度與環境限制。
2. [W3C — Geolocation Specification](https://www.w3.org/TR/geolocation/)；[MDN — watchPosition](https://developer.mozilla.org/en-US/docs/Web/API/Geolocation/watchPosition)：位置、授權、更新機制及前景限制。
3. [Android Developers — Raw GNSS Measurements](https://developer.android.com/develop/sensors-and-location/sensors/gnss)：原生 GNSS 測量能力及裝置差異。
4. [MDN — requestAnimationFrame](https://developer.mozilla.org/en-US/docs/Web/API/Window/requestAnimationFrame)：畫面刷新機制及背景限制。
5. [MDN — Web Bluetooth](https://developer.mozilla.org/en-US/docs/Web/API/Web_Bluetooth_API)：外部裝置瀏覽器相容性限制；跨平台不得假設可直接 BLE 串接。

所有閾值及效能預算皆為提案的初始工程參數，須在目標裝置與實驗環境校準，非實測結論。
