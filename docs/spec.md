# PWA 即時定位與記憶體最佳化 — Technical Specification

> v1.0｜2026-12-23｜研究用初版規格  
> 相關文件：[design.md](design.md) · [theory.md](theory.md)

## 1. 介面與範圍

支援行動 Chrome/Android 與 Safari/iOS 的前景 HTTPS PWA，實際相容性須在指定裝置、OS、瀏覽器版本驗證。預設手機內建定位；選配高精度外部定位閘道。PWA 不承諾鎖屏或背景持續定位。

### 1.1 功能需求

| ID | 需求 | 驗收方式 |
|---|---|---|
| F01 | 使用者明確操作開始、暫停與停止定位 | 權限與 watch 生命週期測試 |
| F02 | 採集時間戳、經緯度、accuracy，速度、方向可為 null | 模擬各種資料品質 |
| F03 | 以 Kalman Filter 處理新有效定位觀測 | 重播固定測試軌跡 |
| F04 | 測量品質動態調整 R/Q，偵測並處理異常觀測 | 人工注入噪聲、跳點與缺測 |
| F05 | 以固定大小 TypedArray Ring Buffer 處理串流 | 寫入 100 萬筆後容量不變 |
| F06 | 自適應保留、分段壓縮及分批持久化 | 重播長軌跡，檢查各點與錨點 |
| F07 | 地圖即時更新標記、精度圈及來源／新鮮度 | Frame 記錄與位置錄影／輸出比對 |
| F08 | 暫停、訊號中斷或背景返回時明確分段 | 切換頁面、斷網、低精度測試 |
| F09 | 可匯出與刪除行程，研究模式保存原始觀測 | 檢查 IndexedDB、CSV、GeoJSON |
| F10 | 選配授權遠端畫面同步 | 連線延遲、亂序、重連與授權測試 |
| F11 | 可切換已驗證之 GNSS 閘道來源，不混淆品質 | 注入 RTK fixed/float/no-fix 事件 |

## 2. 非功能需求（提案目標，尚未實測）

| ID | 指標 | 初版目標 | 範圍及備註 |
|---|---|---|---|
| N01 | 畫面水平誤差 P95 | ≤ 1.5 m | 獨立真值、戶外指定路線；硬目標，未達標須換來源或修正方法 |
| N02 | 有效定位覆蓋率 | ≥ 95% | 所有計畫中的前景測試時刻；排除上報空值不可提升覆蓋率 |
| N03 | 合併有效且誤差 ≤ 1.5 m 的比例 | ≥ 95% | 將無效／過期／缺測時刻算作不達標；與 N01/N02 同時報告 |
| N04 | 主頁收到觀測到新估測可用 P95 | ≤ 50 ms | 解析、Worker 通訊、估測與回傳；不含衛星／OS 延遲 |
| N05 | 收到觀測到更新畫面 P95 | ≤ 100 ms | 同手機前景；需以實際 paint 近似測量或外部觀測驗證 |
| N06 | GNSS 高精度來源更新率 | 目標 5–10 Hz | 接收器與閘道需支援並實測；手機 API 不能保證此頻率 |
| N07 | 純 PWA 更新率 | 觀測實測間隔 | 不宣稱固定 Hz；1 Hz 僅是初始回放參數 |
| N08 | 畫面渲染 | 目標 ≥ 30 FPS | 地圖標記更新，與定位觀測頻率分開；超出負載需降級 |
| N09 | 演算法數值工作區 | ≤ 256 KiB | typed arrays、明確配置的濾波與壓縮緩衝；不含 JS/地圖/DB 開銷 |
| N10 | 8 小時工作記憶體 | 穩態、不隨累計樣本線性成長 | 相同機型、瀏覽器、地圖路線；實測記憶體曲線與峰值 |
| N11 | 壓縮幾何誤差 | ε ≤ 0.5 m（高精度初值） | 相對已保留的估測折線，不是相對真值；另測總失真 |
| N12 | 遠端同步（選配） | 單向顯示延遲 P95 ≤ 200 ms | 需校正兩端時鐘；網路條件分層報告，不代替 N01 |
| N13 | 正常儲存 | 無未揭露遺失 | 可重播檢查順序、筆數、保存與遺失計數 |

若測試的真值系統不具備足夠精度（建議參考位置誤差 ≤ 0.2 m，並計入時間同步誤差），不得宣稱 N01 已通過。門檻為研究方案暫定值，須凍結版本後再做正式測試。

## 3. 模組規格

| 模組 | 責任 | 輸入／輸出 |
|---|---|---|
| LocationAdapter | 主頁定位授權、watch 管理 | LocationObservation |
| GNSSGatewayAdapter（選配） | 接收帶品質的高精度位置 | 同一 LocationObservation |
| MotionAdapter（選配） | 動靜、轉向特徵，不直接假裝 IMU 精確座標 | timestamp + motion feature |
| QualityGate | 資料驗證、時間與來源維護 | 有效／標記／拒絕 |
| LocalizationWorker | ENU、Kalman、quality-adaptive Q/R、重定位 | PositionEstimate |
| TrajectoryBuffer | 固定 Ring Buffer、點保留決策 | Record |
| TrajectoryCompressor | 受限分段、錨點、壓縮誤差 | TrajectoryChunk |
| PersistenceQueue | IndexedDB 有界待寫佇列、commit、重試 | chunk ID / persisted status |
| MapRenderer | 既有標記位移、短期預測、精度圈 | latest estimate |
| LifecycleController | 頁面可見性、權限、斷線、停止清理 | state |
| MetricsCollector | 延遲、資料量、丟失、品質、實驗輸出 | batch metrics |
| RemoteViewer（選配） | 配對與最新狀態同步 | WSS estimate update |

## 4. 資料契約

### 4.1 JavaScript 型別

```ts
type Source = "browser" | "rtk-gateway";

interface LocationObservation {
  version: 1;
  sessionId: string;
  seq: number;             // session 內單調遞增
  source: Source;
  tFixMs: number;          // 位置來源 Unix epoch milliseconds
  tReceiveMs: number;      // 主頁收到時的 epoch ms
  receiveMonoMs: number;   // performance.now()，同一 context 延遲統計
  lat: number;             // WGS84 degrees [-90, 90]
  lon: number;             // WGS84 degrees [-180, 180]
  accuracyM: number | null;
  speedMps: number | null;
  headingDeg: number | null; // 北方 0 度，順時針
  fix: "unknown" | "single" | "float" | "fixed" | "invalid";
  correctionAgeMs?: number;  // 來源提供時才填
}

interface PositionEstimate {
  sessionId: string;
  seq: number;
  tStateMs: number;        // 對應估測時刻，而非發送時刻
  lastAcceptedFixMs: number;
  lat: number;
  lon: number;
  eastM: number;
  northM: number;
  vEastMps: number;
  vNorthMps: number;
  positionCov: [number, number, number]; // P_ee, P_en, P_nn, m²
  radius95M: number;       // 校準後保守估測，不是真值
  quality: "acquiring" | "normal" | "degraded" | "stale";
  source: Source;
  fix: LocationObservation["fix"];
}
```

估測資料為計算輸出；原始資料與估測資料不覆蓋彼此。時鐘跳變、重複 timestamp、倒序、NaN、非法座標觸發事件；嚴格遞增 seq，依來源時間順序處理，超出容許亂序時間的資料僅供離線研究，不回退已顯示狀態。跨來源切換時重建／重校準狀態，避免不明相關性。

### 4.2 Web Geolocation 接入範例

```js
let watchId = null;
let seq = 0;
function beginTracking(sessionId, worker) {
  if (watchId !== null) return;
  if (!navigator.geolocation) throw new Error("Geolocation unavailable");

  watchId = navigator.geolocation.watchPosition(
    p => {
      const c = p.coords;
      const obs = {
        version: 1, sessionId, seq: ++seq, source: "browser",
        tFixMs: p.timestamp,
        tReceiveMs: Date.now(),
        receiveMonoMs: performance.now(),
        lat: c.latitude, lon: c.longitude, accuracyM: c.accuracy,
        speedMps: c.speed ?? null, headingDeg: c.heading ?? null,
        fix: "unknown"
      };
      // sendBounded 必須實作：限制 in-flight、溢位時記錄 dropped，
      // 不可在主頁無限制 postMessage 排隊。
      sendBounded(worker, obs);
    },
    err => handleLocationError(err),
    { enableHighAccuracy: true, maximumAge: 0, timeout: 10000 }
  );
}
function stopTracking() {
  if (watchId !== null) navigator.geolocation.clearWatch(watchId);
  watchId = null;
}
```

這是介面示意而非完整可執行應用，sendBounded/handleLocationError 由模組實作。maximumAge 控制可接受快取年齡；enableHighAccuracy 是請求選項；兩者都不是硬體更新保證。

### 4.3 固定容量 Binary Record（估測軌跡）

Byte order：Little Endian；使用 DataView 或具有明確序列化的 TypedArray。

| Offset | 欄位 | Type | Bytes |
|---:|---|---|---:|
| 0 | tFixMs | Float64 | 8 |
| 8 | latitude | Float64 | 8 |
| 16 | longitude | Float64 | 8 |
| 24 | velocity east | Float32 | 4 |
| 28 | velocity north | Float32 | 4 |
| 32 | estimated radius95M | Float32 | 4 |
| 36 | source accuracyM | Float32 | 4 |
| 40 | P_ee | Float32 | 4 |
| 44 | P_en | Float32 | 4 |
| 48 | P_nn | Float32 | 4 |
| 52 | seq | Uint32 | 4 |
| 56 | source/fix/quality flags | Uint32 | 4 |
| 60 | reserved | Uint32 | 4 |
| | Total | | **64** |

時間欄位對應該已更新估測點的來源時刻；不使用畫面預測點填充歷史。缺少可選精度資料使用 NaN 並以 flags 表達。研究原始觀測採獨立 chunk 格式並記錄版本、sessionId、source、拒收原因，不與 64 B 估測格式混用。

## 5. 初始運行參數

| 參數 | 初值 | 備註 |
|---|---:|---|
| Ring Buffer N | 512 筆 | 固定大小，不依運動時間擴展 |
| segment S | 256 筆 | 壓縮工作段上限，另以 30 s 到期封段 |
| batch slots | 2 × 256 筆 | 雙緩衝交換 |
| pending chunks | 最多 4 × 256 筆 | DB 未確認寫入上限 |
| Worker in-flight | 最多 8 筆 | ACK + 有界佇列；過載列入 loss |
| 地圖可見折線 | ≤ 2048 頂點 | 以空間／時間分頁，不把整段歷史放入 GPU |
| 保存間隔 | 30 s 或 batch 滿 | 背景前盡力 flush，不保證完成 |
| 純 PWA 最大預測期 | 1 s | 從最後有效觀測判定；超過停止外推 |
| 高精度最大預測期 | 0.3 s | 初值，依延遲與速度調校 |
| 純 PWA 過期門檻 | 3 s | 超過顯示 stale；預測上限與過期門檻不同 |
| 高精度過期門檻 | 1 s | 同上 |
| 簡化門檻 ε | 0.5 m | 高精度目標，依誤差預算與實驗調整 |
| 最長保留間隔 | 5 s | 即使直線／停止也保留時間錨點 |
| 起始設定的最小間隔 | 0.2 s | 只限歷史保留策略，不控制 API 更新 |

每筆 64 B，512 筆 ring = 32 KiB；2×256 批次 = 32 KiB；4×256 待寫 = 64 KiB；2048 個 lon/lat Float64 點 = 32 KiB；壓縮索引、堆疊、keep mask、濾波矩陣、有限訊息緩衝合計預留 96 KiB。總數值預算 256 KiB。工作區內各 buffer 不得因滿載自動無上限重配置。瀏覽器隱含複製、網路、磁碟、DOM、GPU 等須另行量測。

## 6. 記憶體與落盤狀態

```mermaid
stateDiagram-v2
    [*] --> Idle
    Idle --> Acquiring: start / permission
    Acquiring --> Tracking: valid fix
    Tracking --> Degraded: poor quality / rejection
    Degraded --> Tracking: recovered
    Tracking --> Stale: age exceeds threshold
    Degraded --> Stale: no valid updates
    Stale --> Acquiring: source resumes
    Tracking --> Paused: visibility hidden / user pause
    Degraded --> Paused: visibility hidden / user pause
    Stale --> Paused: visibility hidden / user pause
    Acquiring --> Paused: visibility hidden / user pause
    Paused --> Acquiring: explicit resume / visible
    Acquiring --> Idle: stop
    Tracking --> Idle: stop
    Degraded --> Idle: stop
    Stale --> Idle: stop
    Paused --> Idle: stop
```

- Ring 覆寫只表示最近診斷視窗前進，不等於資料已落盤。保留點進入另一個 bounded batch。
- IndexedDB object stores：sessions（metadata, status）、chunks（sessionId, chunkNo 為聯合主鍵，時間界線、payload、checksum/version）、metrics（分段統計）。
- 交易 commit 後增加 persistedCount、釋放 pending slot；重試採同一 chunk key 避免重複。重啟時根據已提交主鍵與 session 狀態恢復，不假設未提交資料可復原。
- DB 配額不足、寫入超時或佇列滿：優先停止保存低價值歷史預覽（不得丟掉錨點而仍宣稱無失真）；若仍無法保存，記錄 gap/count、提示使用者，研究模式應停止或標記試驗無效。定位畫面可繼續服務，但必須顯示未錄製。
- IndexedDB 可能由瀏覽器清除；研究資料定期匯出。配置產品儲存上限例 100 MiB 或可用配額的一部分，取較小者；不默默刪除未匯出的試驗資料。

## 7. 畫面同步協議與質量提示

本機地圖只讀最新 PositionEstimate，requestAnimationFrame 依時間差更新標記。畫面取樣不是新的位置觀測。以 ENU 狀態預測回 WGS84；地圖常用 GeoJSON 坐標順序 [longitude, latitude]，不可與 lat/lon 對調。

遠端選配以 WSS 傳送最新估測（JSON version 1），包括 sessionId、seq、tStateMs、lastAcceptedFixMs、lat、lon、速度、協方差、quality、source、fix。由短效、僅限該 session 的權杖授權。超出傳輸緩衝上限時停止送舊狀態並以新狀態替代；已進入底層 TCP 緩衝的資料不可任意取消，長時間壅塞應斷線重連，遠端依 seq 丟舊訊息。不得將 WSS 握手延遲或 callback latency 當作實際畫面誤差。

| 畫面狀態 | 顯示規則 |
|---|---|
| Acquiring | 正在取得定位；無已驗證位置不顯示精度達標 |
| Normal | 標記＋估測不確定性圈＋最近更新時間 |
| Degraded | 顯示低品質／低精度，不使用綠色達標標章 |
| Predicted | 以虛線或提示標明預測；僅在預測上限內 |
| Stale | 凍結最後位置、變灰、提示資料過期 |
| Paused | 明示追蹤暫停，記錄 gap |
| Storage failed | 明示未保存並提供匯出或停止操作 |

只有完成獨立真值實驗才可對外宣稱達到特定測試環境的 P95 目標；個別當前畫面可顯示「估計精度」，不可稱為已證實誤差。

## 8. 實驗與測試計畫

### 8.1 定位精準度

同一份已錄製的原始觀測串流，重放至下列各組（不從歷史未來資料回填即時位置）：

| 組 | 方法 |
|---|---|
| L0 | Raw browser location（last fix） |
| L1 | 固定 Q/R Kalman |
| L2 | 自適應 R + innovation gating |
| L3 | L2 + 自適應 Q + 短期外推（完整 QAKT） |
| L4 | 選配 L3 + 經校準的 IMU 動態特徵 |
| H0/H1 | 同一高精度來源 Raw／QAKT，另行比較來源效果 |

位置均以共同時間軸評量；分開報告 callback 時刻誤差及即時畫面時刻誤差。觀測精度評估以獨立、時間同步的 RTK/測量級設備作真值，不能拿輸入用的外接接收器本身當真值。同一路線的不同方向；手機口袋與手持分層，不混成單一平均。記錄天空、遮蔽、裝置姿態及速度。

### 8.2 記憶體最佳化

固定定位演算法及輸入串流，改變記憶體策略：

| 組 | 方法 |
|---|---|
| M0 | 累積 JavaScript object array |
| M1 | 固定 Ring Buffer + 批次保存全部 |
| M2 | M1 + 自適應保留 |
| M3 | M2 + 有界分段軌跡壓縮（完整 BATB） |

M0 若因 OOM/頁面重載提前結束，記錄失敗時間，不假定完成 8 小時。所有組別用同等顯示負載，另報告地圖隱藏時的核心成本。保留策略關閉的研究模式仍以有界 RAM chunk 存完整原始資料。

### 8.3 測試場景與評量規則

- 建議至少 3 類環境：開闊、樹蔭、都市建物旁；靜止、步行、慢跑各 5 次路線重複，個別報告；不同裝置需獨立分層。
- 8 小時固定時序重放 + 真機前景長時間測試；另做可控高速串流壓力，不將 10 Hz/50 Hz 合成資料宣稱為手機真實 GNSS 頻率。
- 真值對齊建議 ≥10 Hz 且時鐘誤差 ≤20 ms；若參考插值跨越過長缺測，標為真值不可用並事先記錄比例。
- 地圖標記位置評估：從固定測試排程（例如 10 Hz）讀取當下實際提交的 marker 座標與時刻；另外驗證 render/paint 延遲，不用日後平滑軌跡回寫測試結果。
- 指標：P50/P95/RMSE、覆蓋率、≤1.5 m 聯合達成率、距離誤差、時間戳年齡、reject/drop、壓縮率、幾何與同步誤差、記憶體峰值／增長斜率、CPU／延遲、耗電。
- 記憶體 API 依瀏覽器而不同：以可用 devtools profiler／實機 OS 程序記憶體及固定 typed-array 估算分項報告；無可比資料時不要把 bytes 算式當成真實 heap。量測工具、GC 方式、測試起始狀態須記錄。
- 校準與測試資料分離；報告每次試驗和分層結果、跨行程 bootstrap 信賴區間，避免將高度相關的 10 Hz 樣本當作獨立樣本。

## 9. 參考規格

- [W3C Geolocation](https://www.w3.org/TR/geolocation/)
- [MDN watchPosition](https://developer.mozilla.org/en-US/docs/Web/API/Geolocation/watchPosition)
- [MDN requestAnimationFrame](https://developer.mozilla.org/en-US/docs/Web/API/Window/requestAnimationFrame)
- [GPS.gov 定位精度限制](https://www.gps.gov/gps-accuracy)
