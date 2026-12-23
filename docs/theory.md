# 手機 PWA 即時定位與記憶體最佳化 — Algorithm Theory

> v1.0｜2026-12-23｜候選研究演算法與量化方法  
> 搭配 [design.md](design.md) · [spec.md](spec.md)

## 1. 問題定義

手機提供非等間隔的定位資料串流：

```math
z_k = (\phi_k,\lambda_k,t_k,a_k)
```

其中 $`\phi_k,\lambda_k`$ 為緯度、經度， $`t_k`$ 為定位時間， $`a_k`$ 為來源回報的定位精度。目標是在每個顯示時刻 $`t`$ 估測手機真實水平位置 $`\hat p(t)`$ ，同時限制行程增加時的演算法工作記憶體。

兩個研究主軸：

- **QAKT：Quality-Aware Adaptive Kalman Tracking**（候選定位演算法）
- **BATB：Bounded Adaptive Trajectory Buffer**（候選記憶體演算法）

QAKT 與 BATB 為此提案的組合設計名稱。Kalman Filter、Ring Buffer、Douglas–Peucker 均為既有方法；需與文獻和基準實驗比較才能判定研究貢獻。

## 2. 定位精準度演算法（QAKT）

### 2.1 地理座標轉換

GPS 輸出經緯度（角度），Kalman Filter 的位置狀態應使用同一局部公尺坐標系。建議採用 WGS84 → ECEF → ENU：

```math
e^2=f(2-f),\quad f=1/298.257223563,\quad a=6378137\ {\rm m}
```

```math
N(\phi)=\frac{a}{\sqrt{1-e^2\sin^2\phi}}
```

```math
r(\phi,\lambda,h)=
\begin{bmatrix}
(N+h)\cos\phi\cos\lambda\\
(N+h)\cos\phi\sin\lambda\\
(N(1-e^2)+h)\sin\phi
\end{bmatrix}
```

以會話起始的可信位置 $`r_0`$ 為原點，套用旋轉矩陣：

```math
\begin{bmatrix}
E\\
N\\
U
\end{bmatrix}=
\begin{bmatrix}
-\sin\lambda_0&\cos\lambda_0&0\\
-\sin\phi_0\cos\lambda_0&-\sin\phi_0\sin\lambda_0&\cos\phi_0\\
\cos\phi_0\cos\lambda_0&\cos\phi_0\sin\lambda_0&\sin\phi_0
\end{bmatrix}(r-r_0)
```

角度須先轉弧度；若只處理水平運動而高度不可用，可一致採用參考橢球高度（例如 0），明確記錄假設；有可信橢球高時使用真實高度。短距離實驗可使用相同 ENU 原點；長距離或跨區域時重新線性化與轉換協方差，保存每段原點。地圖顯示的反轉換使用對應 ENU/ECEF→WGS84 方法，不能直接將公尺加到經緯度。

### 2.2 狀態空間模型

使用 4 維常速度模型描述水平位置及速度：

```math
x_k=[E_k,N_k,v_{E,k},v_{N,k}]^\top
```

```math
x_k=F_kx_{k-1}+w_k,\qquad
z_k^{ENU}=Hx_k+v_k
```

```math
F_k=
\begin{bmatrix}
1&0&\Delta t_k&0\\
0&1&0&\Delta t_k\\
0&0&1&0\\
0&0&0&1
\end{bmatrix},\quad
H=\begin{bmatrix}
1&0&0&0\\
0&1&0&0
\end{bmatrix}
```

$`\Delta t_k=(t_k-t_{k-1})/1000`$ （秒；時間戳使用 ms）。不固定設定 $`\Delta t=1`$ ，以免瀏覽器定位回呼不規則造成速度估計錯誤。使用實際狀態時間，非「最後收到的任何訊息」時間。偵測時間逆序、重複及過長中斷，不以負時間更新狀態。

### 2.3 Prediction（預測）

```math
\hat x_k^-=F_k\hat x_{k-1}^{+}
```

```math
P_k^-=F_k P_{k-1}^{+} F_k^\top+Q_k
```

以分段常值、零均值加速度噪聲模型：

```math
G_k=\begin{bmatrix}
\Delta t_k^2/2&0\\
0&\Delta t_k^2/2\\
\Delta t_k&0\\
0&\Delta t_k
\end{bmatrix},
\quad Q_k=G_k(\sigma_{a,k}^2I_2)G_k^\top
```

$`\sigma_{a,k}`$ 單位 m/s²。這是每個離散時間步視加速度擾動為常值的模型，不是連續白噪聲譜密度模型。

初始位置用第一個可信觀測，速度若無可靠資訊則為 0 並給較大的初始速度方差；從後續測量估計速度。長時間缺測後重新初始化，不沿用過時速度。

### 2.4 Adaptive R：依測量品質估計測量噪聲

```math
R_k=\sigma_{z,k}^2 I_2,\quad
\sigma_{z,k}=\mathrm{clip}(c_s a_k,\sigma_{\min},\sigma_{\max})
```

$`c_s`$ 為來源／裝置／環境校準係數，初版可從 1 開始保守測試，再以真值校準；對低精度或缺少來源 accuracy 的資料設定高噪聲和 degraded，而非填入 0。

注意 accuracy 是**來源估計的水平精度半徑**，不是真值誤差。現行 W3C 規格與 MDN 說明其 68% 信心水準；實作版本、原生來源語意與校準仍可能不同 [3][4]，所以不要直接把它當成系統 P95。

若來源明確提供對應機率 $`p`$ 的二維各向同性高斯半徑 $`a_p`$ ，才可使用理論轉換：

```math
p=1-e^{-a_p^2/(2\sigma^2)},\quad
\sigma=\frac{a_p}{\sqrt{-2\ln(1-p)}}
```

例如 $`p=0.68`$ 對應約 $`1.51\sigma`$ ； $`p=0.95`$ 對應約 $`2.45\sigma`$ 。真實定位可能有相關誤差、偏差、遮蔽、多路徑、厚尾分布，未校準時此模型僅作初始化或近似。若 RTK 閘道有可靠的完整 ENU 測量協方差，可直接使用，而不強制各向同性。

### 2.5 Adaptive Q：依運動狀態調整過程噪聲

慢跑有停止、加速、轉彎，固定 Q 可能導致過度平滑或抖動。採用受限自適應模型：

```math
m_k=\mathrm{clip}(u_k,0,1)
```

```math
\sigma_{a,k}=\sigma_{a,\min}
+(\sigma_{a,\max}-\sigma_{a,\min})m_k
```

其中 $`u_k`$ 可由前一時間窗的速度變化、方向變化或加速度變異等標準化特徵加權構成。初期先使用已接受觀測估得的速度變化，以及可靠的動靜特徵；參數例 $`\sigma_{a,\min}=0.15`$ 、 $`\sigma_{a,\max}=2.0`$ m/s²，需要透過校準集評估。動態越明顯，提高 Q 允許估測更快跟隨新位置。

避免直接使用同一異常 GPS 跳點同時放大 Q 與通過門檻。以先前已接受的資料或獨立可信的動態特徵決定 Q，並限制增幅。手機 IMU 選配，需處理姿態、重力、偏置與時間同步；直接兩次積分加速度會累積漂移，不可作為可持續 1.5 m 的絕對定位方案。

### 2.6 Innovation Gate：異常值判定和重新取得

```math
y_k=z_k^{ENU}-H\hat x_k^- ,\qquad
S_k=HP_k^-H^\top+R_k
```

```math
d_k^2=y_k^\top S_k^{-1}y_k
```

在模型與誤差分布成立時， $`d_k^2`$ 近似自由度 2 的卡方分布，可選擇初始 99% gate：

```math
\chi^2_{2,0.99}=9.21
```

- $`d_k^2\le9.21`$ ：接受觀測，進行更新。
- $`d_k^2>9.21`$ ：記錄異常並只保留 prediction，不當成新的可信定位點。
- 例如連續拒收 3 筆或超過 freshness 閾值：進入 reacquiring，等待品質穩定、連續一致的位置，再重新初始化；保存原始拒收原因與 gap，不長期凍結錯誤狀態。

GPS 的誤差非必然高斯；卡方閾值是可驗證的工程初值，不能視為永遠精確的統計保證。實驗中須報告拒絕率及有效覆蓋率，避免藉大量拒收降低 RMSE。

### 2.7 Kalman Update（更新）

```math
K_k=P_k^-H^\top S_k^{-1}
```

```math
\hat x_k^+=\hat x_k^-+K_ky_k
```

使用數值穩定的 Joseph form：

```math
P_k^+=(I-K_kH)P_k^-(I-K_kH)^\top+K_kR_kK_k^\top
```

實作採固定型別陣列，使用矩陣求解（2×2 正定系統）避免顯式求逆的數值問題，檢查對稱、有限值及非負協方差；不為每點建立大量新陣列。瀏覽器若同時回報 speed/heading，它們可能與位置觀測相關，第一版不要將其當作獨立額外測量重複降低協方差。

**一維數值例（說明權重，不是實測）**：

假設預測位置 = 10.0 m、測量位置 = 13.0 m，預測方差 = 1.0 m²，測量方差 = 9.0 m²。

```math
K=1/(1+9)=0.1,\qquad \hat x=10+0.1(13-10)=10.3\ {\rm m}
```

若測量方差降低為 0.25 m²：

```math
K=1/(1+0.25)=0.8,\qquad \hat x=10+0.8(13-10)=12.4\ {\rm m}
```

同樣觀測在訊號可信時應獲得較高權重。這只能減少模型中可辨識的誤差，無法從持續偏移、沒有外部基準的訊號推知絕對真值。

### 2.8 螢幕即時估測與延遲誤差

畫面時刻 $`t`$ 使用最近的已更新狀態時間 $`t_k`$ ； $`\tau=(t-t_k)/1000`$ 秒。

```math
\hat p(t)=H F(\tau)\hat x_k^+
```

```math
P_{display}(t)=H[F(\tau)P_k^+F(\tau)^\top+Q(\tau)]H^\top
```

此預測是暫時的畫面輸出，不推進下一個 Kalman measurement update 的主狀態，不保存為新的 GPS 測量。若最後有效觀測資料年齡超出預測期，固定顯示最後可用估測並提示過期；避免持續外推。網路遠端需要可靠時間差估計。

當位置已延遲 $`\tau`$ 秒而完全沒有補償，速度 $`v`$ 大致造成：

```math
e_{\rm lag}\approx v\tau
```

以慢跑 3 m/s 為例：

| 位置時間落後 | 延遲造成的未補償位移 |
|---:|---:|
| 100 ms | 0.30 m |
| 200 ms | 0.60 m |
| 500 ms | 1.50 m |
| 1 s | 3.00 m |

如果速度估計正確且加速度大小上界為 $`A`$ ，短期常速度預測的加速度模型誤差上界為 $`\tfrac12 A\tau^2`$ ；實際還要考慮初始位置與速度誤差、時鐘偏差、急轉彎和突然停止。

模型下保守的 95% 圓形不確定性半徑：

```math
r_{95}(t)=c_{\rm cal}\sqrt{5.991\,\lambda_{\max}(P_{display}(t))}
```

5.991 為 2 自由度卡方 95% 分位數；最大特徵值將信賴橢圓包在外接圓中。 $`c_{\rm cal}`$ 由校準資料決定；須檢查實際覆蓋率。半徑是估計值，不代表已驗證的當前實際誤差。

### 2.9 1.5 公尺的可行性界線

在獨立、零均值、各向同性高斯誤差的理想假設下，若位置誤差標準差由多個分量組成：

```math
\sigma_{\rm total}^2=\sum_i\sigma_i^2,\qquad
r_{95}\approx2.448\,\sigma_{\rm total}
```

因此 1.5 m P95 對應每一水平軸的理想總標準差約：

```math
\sigma_{\rm total}\le\frac{1.5}{2.448}=0.613\ {\rm m}
```

這是目標量級，不是演算法理論保證。存在系統偏差、相關誤差或非高斯分布時，不能直接以均方根相加保證 P95。完整驗收必須對獨立真值計算實際分位數。

純 PWA 來源若長期偏移數公尺，Kalman 濾波可以顯得更平滑，卻無法確定真正的偏移量。因此需在相同演算法下比較較佳定位來源（如相容 RTK 閘道）。不以調小 uncertainty 或地圖動畫的方式冒充 1.5 m 精度。

### 2.10 QAKT 串流偽程式碼

    onObservation(obs):
        if invalid timestamp / coordinates / source:
            count invalid and return
        if no filter state or long gap or source changed:
            initialize from trusted fix; mark gap if needed
        else:
            dt = (obs.tFix - state.t) / 1000
            R = calibratedNoise(obs.accuracy, obs.fix)
            Q = motionAwareProcessNoise(previousTrustedFeatures, dt)
            xPred, PPred = predict(x, P, dt, Q)
            y, S, d2 = innovation(obs, xPred, PPred, R)
            if d2 > threshold:
                count rejected; advance predicted state and timestamp
                if consecutive rejects >= limit:
                    enter reacquiring; require consistent new fixes
                publish degraded/predicted status without new trusted point
                return
            x, P = josephUpdate(xPred, PPred, y, S, R)
        update lastAcceptedFixTime
        publish latest state (with timestamp, covariance)
        BATB.accept(estimated measurement-time point)

Kalman 運算的狀態維數固定為 4；每筆更新時間及額外工作空間相對資料流總長度皆為 $`O(1)`$ 。

## 3. 記憶體最佳化演算法（BATB）

### 3.1 問題與數學模型

固定資料記錄大小 $`b`$ bytes，每秒取樣 $`f`$ 次，持續 $`T`$ 秒：

```math
n\approx fT,\quad M_{\rm append}=nb
```

以 64-byte record、8 小時為例：

| 模擬取樣頻率 | 筆數 | 純記錄大小（MiB） |
|---:|---:|---:|
| 1 Hz | 28,800 | 1.758 |
| 5 Hz | 144,000 | 8.789 |
| 10 Hz | 288,000 | 17.578 |
| 50 Hz | 1,440,000 | 87.891 |

這些是二進位資料理論大小，不含 JS object 額外開銷，不代表手機 GPS 支援所有頻率。MiB = 1,048,576 bytes。

### 3.2 Ring Buffer

容量 $`N`$ 固定，下一個寫入索引：

```math
i_{\rm next}=(i+1)\bmod N
```

```math
M_{\rm ring}=Nb
```

若 $`N=512`$ 、 $`b=64`$ ：

```math
M_{\rm ring}=32768\ {\rm bytes}=32\ {\rm KiB}
```

保持 head、count、seq；每次固定長度寫入；讀最近窗口時依 chronological order 還原。寫入 $`O(1)`$ 、固定記憶體 $`O(N)`$ ；相對整個 session 累積的 $`n`$ ，若 $`N`$ 是常數則為 $`O(1)`$ 。

8 小時 × 1 Hz，ring 本身對比全部原始二進位資料的 RAM 佔用降低：

```math
1-\frac{512}{28800}=98.22\%.
```

此數字只比較單一環形區而非完整演算法的總記憶體，也不代表資料壓縮率。完整預算包含額外 buffers；ring 覆寫不等於已保存歷史。

    push(record):
        writeFixedLayout(buffer, head * 64, record)
        head = (head + 1) mod 512
        count = min(count + 1, 512)
        total += 1

### 3.3 Adaptive Retention（自適應保留）

每個 QAKT 接受的觀測先正常參與狀態更新，再決定是否保留為**歷史軌跡**，避免因記憶體策略使即時濾波更新率下降。

令最近保留位置為 $`p_j`$ 、已更新估測位置為 $`p_k`$ ，速度 $`v_k`$ 、方向差 $`\Delta\psi`$ 、目前可信度半徑 $`r_k`$ ，閾值初版：

- 位移 $`D`$ ：0.5 m（高精度）或依來源精度校準。
- 方向差 $`\Theta`$ ：15°，僅在速度／方向可靠時啟用。
- 最短時間間隔 $`\Delta t_{\min}=0.2`$ s，最長 $`\Delta t_{\max}=5`$ s。
- 錨點：起迄、品質轉換、gap、停止／重新啟動、重要轉角。

定義依速度的保留間隔：

```math
\Delta t^*=\mathrm{clip}\left(
\frac{d_{\rm target}}{\max(v_k,v_{\min})},
\Delta t_{\min},\Delta t_{\max}
\right)
```

例如 $`d_{\rm target}=1`$ m、 $`v_{\min}=0.1`$ m/s，範例： $`v=3`$ m/s 得 0.333 s；靜止則截於 5 s。這是保留政策，不是 GPS 硬體開啟／關閉控制。

決策初版：重要錨點強制保留；其他點在達最短間隔且符合位移、可信轉角或目標時間任一條件時保留；最長時間到期亦保留。品質變差時不因抖動盲目當成位移；可依來源校準值提高 $`D`$ ，同時保留品質變化錨點，避免隱藏劣化。來源極低品質時標記該段，而非過度相信其形狀。

**限制**：此決策本身沒有對全部已接受點的全域幾何誤差保證；必須另測丟棄點位置／同步誤差。若以 0.5 m 作總軌跡誤差硬門檻，改採下一節的誤差驗證模式：本段不預先丟棄一般點，先將全部已更新點寫入有界段，僅在誤差檢查通過後才移除。此模式作為 M3 的額外消融組。

### 3.4 Bounded Segment Douglas–Peucker（有界分段簡化）

普通 Ramer–Douglas–Peucker（RDP）可能需要整條軌跡；本方案以固定上限 $`S=256`$ 筆分段，或每 30 秒封段，段首末點保持銜接。對起點 $`A`$ 、終點 $`B`$ 、待檢查點 $`P`$ ，點至線段距離為：

```math
u=\mathrm{clip}\left(\frac{(P-A)\cdot(B-A)}{\lVert B-A\rVert^2},0,1\right)
```

```math
d_\perp(P,AB)=\lVert P-[A+u(B-A)]\rVert
```

若 $`A=B`$ ，改為 $`\lVert P-A\rVert`$ 。在同一 ENU 坐標系中計算，並將 gap 和 anchor 當作不可跨越的邊界。

對原段取最大偏差 $`d_{\max}`$ 。若大於 $`\epsilon`$ ，保留最大偏差點並遞迴分割；否則只留端點。實作用固定大小的索引堆疊迭代，避免深度遞迴；每段最差 $`O(S^2)`$ ，額外空間 $`O(S)`$ ，全資料最差 $`O(nS)`$ ， $`S`$ 固定則相對串流總長度為線性。

**示例：** A=(0,0)、P=(5,0.3)、B=(10,0)，點到線段距離 = 0.3 m。若 $`\epsilon=0.5`$ m，可移除中間點；若 P=(5,0.8)，需保留。這是相對輸入折線的幾何誤差，不是絕對定位誤差或畫面誤差。

### 3.5 時間同步誤差（可選加強版）

對運動紀錄，僅用垂直距離會錯失「同一地點但時間不同」或停留資訊。因此在分割時同時檢查：

```math
u_t=\frac{t_i-t_A}{t_B-t_A},\quad
\hat p(t_i)=(1-u_t)A+u_tB
```

```math
d_{\rm sync}(i)=\lVert p_i-\hat p(t_i)\rVert
```

```math
e_i=\max\left(\frac{d_\perp(i)}{\epsilon_g},
\frac{d_{\rm sync}(i)}{\epsilon_t}\right)
```

若 $`e_{\max}>1`$ 則在該點分割；否則可保留端點。 $`\epsilon_g=0.5`$ m、 $`\epsilon_t=0.5`$ m 只是高精度初值；不得將二者加上或取其一就宣稱 1.5 m absolute accuracy。使用預先保留過的資料時，這些 bound 只適用於該段輸入點。

若改採全樣本誤差驗證模式，每段保留全部已更新估測點直到檢查完成，可對各段中離散估測點的幾何／時間近似誤差給出明確上限（浮點及座標轉換誤差另計）。**即時地圖最新標記不讀壓縮資料**，因此壓縮不直接影響即時定位精準度。

### 3.6 背壓與固定總工作區

```math
M_{\rm numeric}\le
bN+2bS+KbS+M_{\rm map}+M_{\rm scratch}
```

$`K`$ 為最大待寫段數。帶入 N=512、S=256、K=4、b=64，地圖 32 KiB、scratch 預留 96 KiB：

```math
32+32+64+32+96=256\ {\rm KiB}.
```

這是規格上的最大數值工作區預算。工作記憶體不存放無界行程；IndexedDB 持久化量仍會成長，另以儲存政策限制。外部地圖、JS runtime 及資料傳輸複製可能超出預算，需另外量測。

若資料產生速率 $`\lambda`$ 高於平均寫入服務速率 $`\mu`$ ，則等待數量趨勢：

```math
\Delta q \approx (\lambda-\mu)\Delta t.
```

當持續 $`\lambda>\mu`$ ，任何有限記憶體都無法保證無遺失。應採雙緩衝與批次交易、限制待寫段數、報告 backlog。若達滿載，允許依已定義策略停止／標記錄製或切換受控的資料保留方案；絕不默默漏失。實驗模式視未揭露遺失為失敗。

### 3.7 BATB 串流偽程式碼

    accept(estimatedPoint):
        recentRing.push(estimatedPoint)

        if diagnostics-only raw archival enabled:
            enqueueRawToBoundedPersistence()

        if anchor OR adaptiveKeep(estimatedPoint):
            activeSegment.append(estimatedPoint)

        if activeSegment is full OR segmentAge >= 30s:
            result = simplifyWithAnchors(activeSegment, epsilonG, epsilonT)
            if persistenceQueue.hasCapacity():
                enqueueChunk(result)
                nextSegment.startFromSharedEndpoint()
                release/reuse active slots
            else:
                record gap/overflow
                pause or degrade archival according to explicit policy

    onDbCommit(chunkId):
        mark persisted; free pending slot; update counters

    onDbFailure(chunkId):
        retry with same key within bounded policy
        if persistent failure:
            display recording failure; keep counts; stop archival if required

壓縮工作以固定段長上限或時間 budget 執行；若 Worker 壓縮影響即時定位處理，優先排程定位估測並將壓縮分步執行，或加入有界的專用壓縮 Worker。任何跨 Worker 傳輸與佇列也需納入工作區預算。

## 4. 量化評估方法

### 4.1 水平定位精準度

在測試時刻 $`t_i`$ ，將畫面代表的位置和獨立參考軌跡轉至同一 ENU：

```math
e_i=\sqrt{(\hat E_i-E_i^{\ast})^2+(\hat N_i-N_i^{\ast})^2}
```

```math
RMSE=\sqrt{\frac{1}{n_v}\sum_{i:\ valid}e_i^2}
```

```math
P95=Q_{0.95}(\{e_i:valid\})
```

另計算同時包含缺測懲罰的指標，其中 $`n`$ 為具有效獨立真值的計畫測試時刻總數， $`n_v`$ 為有有效即時估測的時刻：

```math
Coverage=\frac{n_v}{n},\qquad
Success_{1.5}=\frac{\sum_{i=1}^n \mathbb{1}(valid_i\land e_i\le1.5)}{n}
```

假如 1000 個真值時刻，960 有有效定位，950 筆同時有效且誤差 ≤1.5 m，則 Coverage=96%、Success=95%。P95 僅在有效定位中另計；上述數值為示意。

正式驗收同時需要 P95 ≤1.5 m、Coverage ≥95%、Success ≥95%。另報告真值不可用的比例、各情境誤差及模型不確定性覆蓋率，防止只選有利時段。

定位改善比例：

```math
IR=1-\frac{RMSE_{\rm proposed}}{RMSE_{\rm baseline}}
```

例如基準 RMSE=4.0 m，候選方法 RMSE=2.4 m，改善 40%，但仍可能未達 1.5 m P95，不能混為一談。

### 4.2 記憶體與軌跡品質

```math
MR=1-\frac{M_{\rm peak,proposed}}{M_{\rm peak,baseline}}
```

$`M`$ 需使用同類型實際記憶體指標（heap 對 heap 或 process 對 process）與相同裝置、時長；理論 byte budget 不與實機 RSS 混算。

```math
CR_{\rm points}=1-\frac{n_{\rm retained}}{n_{\rm accepted}},\quad
CR_{\rm bytes}=1-\frac{B_{\rm stored}}{B_{\rm baseline}}
```

報告原始觀測拒絕率與存儲遺失率，避免把拒收／異常遺失充作壓縮率。byte 壓縮比較包括固定格式 header/chunk overhead。

```math
E_{\rm geo}=\max_i d_\perp(p_i,\mathrm{polyline}_{compressed})
```

```math
RMSE_{\rm sync}=\sqrt{\frac{1}{n}\sum_i
\lVert p_i-\tilde p(t_i)\rVert^2}
```

針對所有受比較的已更新估測點計算，不只針對簡化演算法已保留的輸入子集。另列 gap、時間錨點保留率。

```math
E_{\rm distance}=
\frac{|D_{\rm estimated}-D_{\rm ref}|}{D_{\rm ref}}\times100\%
```

$`D_{\rm ref}>0`$ 才計算相對誤差；靜止試驗則報告誤增距離。移動距離使用同一一致的地理坐標和計算方式；不可混用 GPS 抖動導致的原始路徑長與獨立真值。

其他指標：
- Buffer/queue peak、每小時記憶體增長斜率、8 小時峰值、資料遺失率。
- callback → estimate latency、callback → display latency、實際位置資料年齡。
- 耗電（若能測得能量 Wh）與每小時耗電百分比各自報告；降低資料寫入不代表 GPS 射頻耗電必定下降。

### 4.3 多目標最佳化

候選參數 $`\theta_1=(c_s,\sigma_{a,\min},\sigma_{a,\max},gate,\tau_{\max})`$ 與 $`\theta_2=(N,S,K,D,\Theta,\epsilon_g,\epsilon_t)`$ 。

先以定位和資料完整性作硬性可行條件，再優化資源：

```math
\begin{aligned}
\min_{\theta}\quad
J(\theta)&=w_M\frac{M_{\rm peak}}{M_0}
+w_B\frac{B_{\rm stored}}{B_0}
+w_L\frac{L_{95}}{L_0}
+w_E\frac{E_{\rm sync}}{E_0}\\
\mathrm{s.t.}\quad &P95_{\rm display}\le1.5\text{ m}\\
&Success_{1.5}\ge0.95,\quad Coverage\ge0.95\\
&M_{\rm numeric}\le256\text{ KiB}\\
&\text{unreported loss}=0.
\end{aligned}
```

權重非負且總和為 1；基準量必須大於 0（若為零，用預先指定的非零目標尺度替代）。以網格搜尋及 Pareto frontier 先找可行參數，再評估不同資源取捨。不可藉調整權重放棄精度硬條件。如果純手機來源沒有任何可行點，應報告不可行結果，切換高品質來源或重新協商目標。

### 4.4 最重要的消融對照

| 實驗 | 變動項目 | 固定項目 | 主要衡量 |
|---|---|---|---|
| A | Raw → Fixed KF → Adaptive R → Complete QAKT | 相同原始觀測、真值、時間軸 | P95/RMSE/Success、延遲 |
| B | Object Array → Ring → Ring+Retention → BATB | 相同估測與畫面 | peak RAM、壓縮率、失真 |
| C | Browser source vs RTK gateway | 相同框架與測試路線；各自合理校準 | 來源精度上限與即時達成率 |
| D | 預測開／關 | 相同已接受測量流 | 顯示 P95、過期精度、轉彎誤差 |
| E | 幾何簡化 vs 同步誤差限制 | 同一原始段與壓縮策略 | $`E_{\rm geo}`$ 、 $`RMSE_{\rm sync}`$ 、bytes |

以獨立校準集選參數、測試集固定後再比較結果。正式結果記錄各次行程及失敗情況，而非只報單一最佳行程。

## 5. 參考資料

1. R. E. Kalman, “A New Approach to Linear Filtering and Prediction Problems,” Journal of Basic Engineering, 82(1), 35–45, 1960. [DOI](https://doi.org/10.1115/1.3662552)
2. D. H. Douglas and T. K. Peucker, “Algorithms for the Reduction of the Number of Points Required to Represent a Digitized Line or its Caricature,” The Canadian Cartographer, 10(2), 112–122, 1973. [Wiley reprint](https://doi.org/10.1002/9780470669488.ch2)
3. [W3C Geolocation Specification](https://www.w3.org/TR/geolocation/) — 源定位資訊及 accuracy 語意。
4. [MDN GeolocationCoordinates.accuracy](https://developer.mozilla.org/en-US/docs/Web/API/GeolocationCoordinates/accuracy) — 水平精度欄位。
5. [GPS.gov GPS Accuracy](https://www.gps.gov/gps-accuracy) — 一般手機精度與環境限制。
6. [Android Developers Raw GNSS Measurements](https://developer.android.com/develop/sensors-and-location/sensors/gnss) — 原生裝置測量能力之選配延伸。

理論方程、示意數字及記憶體計算不構成真機結果。本設計首先是可重現的研究方法，最終精度、穩定性與學術新穎性須由實驗證明。

