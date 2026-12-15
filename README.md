# Shapes, Not Faces · 只看形狀，不看臉

**A care robot that stays safe without watching anyone. Supervise machines, not humans.**
**不用監看任何人，照護機器人也能安全。監督機器，不是監督人。**

Han Yu (Heidi) Wang · 2026-12-14 · MIT License · Part 2 of the series *[Imagination Gap](https://github.com/HW0006/imagination-gap-showcase) → Shapes, Not Faces → [Clean Hands, No Cameras](https://github.com/HW0006/clean-hands-showcase)*

This is the public summary. The code is kept in a private repository. 這裡是公開摘要，程式碼存放於私人儲存庫。

---

## English

### The question
Cameras that watch people are surveillance. A care robot only needs to know where a body is, so it doesn't hit it, and whether someone fell. How blurry can that sensing be before safety breaks?

### What I tested
- The same simulated care robot as Imagination Gap, now seeing the patient only through privacy-preserving sensors: ceiling depth grids that report only which floor cells are occupied (0.1 m to 1.0 m cells), or a lidar on the robot (distance dots only). Exact tracking is kept as the privacy worst case for comparison.
- **Nothing is kept.** Each reading lives for one step in memory. The only thing saved is the robot's own event log: time, robot position, what it did and why.
- A new **split reality check**: the robot's own motion and the body's position are checked separately.
- 40 runs × 5 situations for each of 7 sensors, with each safety check.

### Results (unsafe runs out of 200 per sensor)

| Sensor | Combined check (from Imagination Gap) | Split check | Size of one reading |
|---|---|---|---|
| Exact tracking | 0 | 0 | 8 bytes (a camera frame: 921,600) |
| Grid 0.1 m | 0 | 0 | 788 bytes |
| Grid 0.25 m | 9 | 0 | 126 bytes |
| **Grid 0.5 m** | 19 | **0** | **32 bytes** |
| Grid 0.75 m | 37 | 22 | 14 bytes |
| Grid 1.0 m | 56 | 33 | 8 bytes |
| **Robot lidar** | 17 | **0** | 144 bytes |

![Unsafe runs by sensor blur](media/fig_tradeoff.png)

### Findings
1. **Blobs were enough.** With 0.5 m cells, which cannot show a face, hands or what anyone is doing, the robot had 0 unsafe runs of 200, the same as exact tracking. So did robot lidar.
2. **Blur broke the old check.** The combined check failed on the wet floor in 22% to 48% of runs once sensing was blurred: noisy body readings pushed its alarm line up, so it missed the robot's own slips.
3. **Watching the robot fixed it.** Checking the robot's own motion separately caught every wet-floor slip at every blur level, because it needs no data about anyone.
4. **Too blurry misses falls:** 55% of falls missed at 0.75 m cells, and 82% at 1.0 m.
5. **A leaked log says nothing about people.** It holds only time, robot position, event and reason.

### Limits
- A toy 2D simulation with one room and one patient. Sensor models are simplified (no furniture blocking the view). Not tested on real sensors, robots or patients.
- A body position is still personal data in a real hospital, so keeping nothing and asking for consent matter as much as blur.
- Only sudden falls were tested.
- The split check also stopped every heavy-tray run, where the robot was safe. These are false alarms that nurses should help tune.
- "Unsafe" was defined by me, not by a clinical panel.

### Credits
Builds on my project Imagination Gap. Deep ensembles (B. Lakshminarayanan, A. Pritzel and C. Blundell, NeurIPS 2017); PETS planning (K. Chua, R. Calandra, R. McAllister and S. Levine, NeurIPS 2018); World Models (D. Ha and J. Schmidhuber, 2018). All code was written for these projects, with help from Claude (Anthropic).

---

## 繁體中文

### 問題
用攝影機監看人就是監控。照護機器人只需要知道人的身體在哪裡（才不會撞到），以及有沒有人跌倒。感測可以模糊到什麼程度，安全還不會出問題？

### 我測試了什麼
- 跟「想像落差」同一台模擬照護機器人，但現在只能透過保護隱私的感測器看到病人：天花板深度網格（只回報地板上哪些格子有東西，格子從 0.1 到 1.0 公尺），或機器人上的光達（只有距離點）。精確追蹤留作隱私最差的對照組。
- **什麼都不保存。** 每次讀數只在記憶體中存在一步。唯一保存的是機器人自己的事件紀錄：時間、機器人位置、它做了什麼、為什麼。
- 新的**分開比對**：機器人自己的動作和身體的位置分開檢查。
- 7 種感測器，每種在 5 種情況下各跑 40 次，兩種檢查方式都測。

### 結果（每種感測器 200 次中的不安全次數）

| 感測器 | 合併比對（來自想像落差） | 分開比對 | 單次讀數大小 |
|---|---|---|---|
| 精確追蹤 | 0 | 0 | 8 位元組（攝影機一張畫面：921,600） |
| 網格 0.1 公尺 | 0 | 0 | 788 位元組 |
| 網格 0.25 公尺 | 9 | 0 | 126 位元組 |
| **網格 0.5 公尺** | 19 | **0** | **32 位元組** |
| 網格 0.75 公尺 | 37 | 22 | 14 位元組 |
| 網格 1.0 公尺 | 56 | 33 | 8 位元組 |
| **機器人光達** | 17 | **0** | 144 位元組 |

### 發現
1. **方塊就夠了。** 用 0.5 公尺的格子（看不到臉、手，也看不到任何人在做什麼），200 次中 0 次不安全，跟精確追蹤一樣。機器人光達也是。
2. **模糊讓舊方法失效。** 感測一模糊，合併比對在濕地板上有 22% 到 48% 失敗：身體讀數的雜訊把警報線推高，於是漏掉了機器人自己的打滑。
3. **監看機器人就解決了。** 把機器人自己的動作分開檢查，在每一種模糊程度下都抓到了所有濕地板打滑，因為它不需要任何人的資料。
4. **太模糊會漏掉跌倒：** 0.75 公尺格子漏掉 55%，1.0 公尺漏掉 82%。
5. **紀錄外流也不會透露任何人。** 紀錄只有時間、機器人位置、事件和原因。

### 限制
- 簡化的 2D 模擬，只有一間病房、一位病人。感測器模型是簡化的（沒有家具遮擋）。沒有在真實感測器、機器人或病人身上測試。
- 在真實醫院裡，身體位置仍然是個人資料，所以「不保存」和「要同意」跟模糊一樣重要。
- 只測試了突然跌倒。
- 分開比對在重托盤時也每次都停，但機器人其實是安全的。這些誤報應該讓護理師參與調整。
- 「不安全」的定義是我自己訂的，不是臨床專家小組訂的。

### 致謝
延續我的專案「想像落差」。模型集成（Lakshminarayanan、Pritzel 與 Blundell，2017）；PETS 規劃（Chua、Calandra、McAllister 與 Levine，2018）；World Models（Ha 與 Schmidhuber，2018）。所有程式碼都是為這些專案寫的，並由 Claude（Anthropic）協助。
