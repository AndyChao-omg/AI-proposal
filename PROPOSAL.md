# AMB82-Mini + Google AI Edge Gallery — AI Study Buddy

## Project Proposal｜計畫構想

本計畫擬設計一款桌上型 AI 智慧讀書陪伴機器人，結合 AMB82-Mini 與 Phone 上的 Google AI Edge Gallery（Gemma4-E2B），提供課業問答、番茄鐘、離席偵測、學習規劃及互動提醒。希望協助學生管理讀書時間，建立自主學習習慣。

**本計畫預計使用 AMB82-Mini 晶片，適合 2～3 人共同開發。**

## 1. System Architecture｜系統架構

採用雙層架構：Phone 負責語言理解、推理與學習規劃；AMB82-Mini 負責即時計時、影像偵測及周邊裝置控制。兩者透過 Wi-Fi 與 HTTP/JSON API 溝通，不在微控制器上執行大型語言模型。

```mermaid
flowchart TD
 U[User] <-->|文字或語音| P
 subgraph P[Phone]
 G[Google AI Edge Gallery / Gemma4-E2B] --> S[Study Buddy Agent Skill]
 S --> B[指令驗證與 HTTP Bridge]
 end
 B <-->|Wi-Fi / HTTP JSON| A[AMB82-Mini]
 C[Camera] --> A
 M[Microphone 選配] --> A
 A --> T[Timer / Presence Detection]
 A --> L[LED 或 OLED]
 A --> D[Audio Playback / Speaker]
 A <--> SD[MicroSD]
```

## 2. Main Features｜主要功能

| 功能 | 設計內容 | 優先順序 |
|---|---|---|
| AI 課業問答 | 解釋課程觀念、公式及例題，由 Phone 顯示答案 | 基本 |
| 番茄鐘 | 預設讀書 25 分鐘、休息 5 分鐘，可自訂 | 基本 |
| 離席偵測 | 攝影機偵測座位區域是否有人，持續離席 30 秒後暫停計時 | 基本 |
| 智慧提醒 | 讀書結束、休息結束及返回座位時播放提示音 | 基本 |
| 表情互動 | LED 或 OLED 顯示待機、讀書、休息、完成等狀態 | 基本 |
| 學習計畫 | 根據考試範圍、日期及可用時間安排進度 | 基本 |
| 學習紀錄 | 記錄有效讀書時間、離席次數及完成回合 | 進階 |
| 直接語音互動 | 機器人收音後傳至 Phone 進行語音辨識與 AI 推理 | 進階 |
| 動作互動 | 選配伺服馬達執行點頭等預設動作 | 進階 |

攝影機只判斷座位是否有人，不將人在座位上等同於專心，也不進行身分辨識。

## 3. Interaction Methods｜互動方式比較

| 項目 | Phone App 互動 | 直接與機器人對話 |
|---|---|---|
| 輸入 | Phone 文字或支援的語音輸入 | 機器人麥克風 |
| AI 推理 | Phone 上的 Gemma4-E2B | 同左 |
| 輸出 | Phone 文字、機器人提示音與表情 | 語音及表情 |
| 優點 | 易於除錯、整合較簡單 | 自然、免手持操作 |
| 限制 | 需使用 Phone | 需額外整合 STT、TTS、音訊傳輸 |
| 規劃 | 第一階段 | 第二階段，視相容性與時間決定 |

## 4. Agent Tools｜代理工具設計

| Tool | 用途 |
|---|---|
| `set_timer(study_min, break_min)` | 設定並啟動讀書回合 |
| `pause_timer()` | 暫停計時 |
| `resume_timer()` | 恢復計時 |
| `stop_timer()` | 結束計時 |
| `status()` | 查詢狀態及剩餘時間 |
| `look()` | 查詢座位是否有人 |
| `emotion(state)` | 顯示預設表情 |
| `play(sound)` | 播放預錄提示音 |
| `study_log()` | 查詢學習紀錄（進階） |

Agent 僅能呼叫白名單工具，不直接操作 GPIO 或 PWM。計時參數須驗證，例如讀書 1～120 分鐘、休息 1～30 分鐘。

## 5. Firmware / API Design

| Method | Endpoint | 說明 |
|---|---|---|
| GET | `/status` | 查詢狀態 |
| GET | `/look` | 查詢離席偵測結果 |
| POST | `/timer/start` | 設定讀書與休息分鐘數 |
| POST | `/timer/pause` | 暫停 |
| POST | `/timer/resume` | 恢復 |
| POST | `/timer/stop` | 停止 |
| POST | `/emotion` | 設定白名單表情 |
| POST | `/play` | 播放白名單音訊 |
| GET | `/study-log` | 學習紀錄（進階） |

範例請求：
```json
{"study_min":25,"break_min":5}
```
範例狀態回應：
```json
{"state":"studying","remaining_sec":1499,"person_present":true}
```

計時由 AMB82-Mini 維護，Phone 斷線時仍可運作。離席暫停與手動暫停分開處理，避免使用者手動暫停後被自動恢復。

## 6. Study Workflow｜讀書流程

```mermaid
stateDiagram-v2
 [*] --> Idle
 Idle --> Studying: Start
 Studying --> AwayPaused: 離席達30秒
 AwayPaused --> Studying: 返回座位
 Studying --> ManualPaused: 手動暫停
 ManualPaused --> Studying: 手動恢復
 Studying --> Break: 讀書時間結束
 Break --> Completed: 休息結束
 Completed --> Idle
 Studying --> Idle: Stop
 AwayPaused --> Idle: Stop
 ManualPaused --> Idle: Stop
 Break --> Idle: Stop
```

## 7. Example Interaction｜互動範例

使用者：「幫我設定讀書 25 分鐘，休息 5 分鐘。」

Agent 呼叫 `set_timer(25, 5)`，AMB82-Mini 回傳成功後，Phone 顯示確認訊息，機器人播放開始提示音並切換至讀書表情。使用者離席達設定時間時暫停，返回後恢復；讀書結束則進入休息模式。

使用者亦可詢問：「三天後要考工程數學，幫我安排讀書計畫。」AI 依使用者提供的考試範圍與可用時間產生學習建議。

## 8. Hardware / Software

| 類別 | 項目 | 用途 |
|---|---|---|
| HW | AMB82-Mini | 主控制器、影像及網路 |
| HW | Camera | 座位區域人物偵測 |
| HW | LED 或 OLED | 狀態及表情 |
| HW | PAM8403 + Speaker | 提示音播放，需確認音訊介面匹配 |
| HW | MicroSD | 預錄音訊與選配紀錄 |
| HW | Microphone、Servo | 進階功能選配 |
| SW | Google AI Edge Gallery / Gemma4-E2B | 本地 AI 推理 |
| SW | Arduino IDE / AMB82 SDK | 韌體開發 |
| SW | Agent Skill / HTTP Bridge | 指令轉換及驗證 |

## 9. Implementation Plan｜實作流程

1. 建立 Wi-Fi 連線與 `/status` API。
2. 實作非阻塞計時器、LED 狀態及手動控制。
3. 加入人物偵測、離席判斷與自動暫停。
4. 加入 MicroSD 音訊播放及提醒。
5. 整合 Phone AI 模型與 Agent Skill，驗證 HTTP Bridge；若整合受限，先以網頁介面驗證硬體控制。
6. 進行整合測試與展示，視時間加入學習紀錄及直接語音互動。

建議分工：成員 A 負責韌體與 API，成員 B 負責 AI 整合與測試，若有第三位成員則負責外觀、周邊及展示文件。

## 10. Evaluation / Safety / Privacy

- 測試計時誤差、暫停恢復、斷線後計時及無效指令拒絕。
- 在不同光線與座位情境測試離席偵測，記錄誤判及漏判。
- 驗證 Phone 模型載入、工具呼叫及區域網路連線。
- 不預設儲存影像或錄音；提供攝影機啟用指示與關閉方式。
- API 限制於可信區域網路，規劃存取權杖與指令白名單。
- 確認周邊供電、電壓與音訊介面；選配馬達須限制角度與速度。

## 11. Expected Results｜預期成果

完成可展示的桌上型學習陪伴原型，讓使用者透過自然語言設定讀書時間，並由機器人執行計時、離席暫停、表情及音訊提醒。所有功能目前均為計畫規格，尚未完成硬體及軟體相容性驗證。
