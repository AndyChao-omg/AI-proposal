# AI Study Buddy

## AI 智慧讀書陪伴機器人

結合 Google AI Edge Gallery（Gemma4-E2B）與 **AMB82-Mini** 的桌上型學習陪伴機器人，提供 AI 課業問答、番茄鐘、離席偵測、學習計畫與互動提醒。

> Project status: Proposal / Planning（計畫階段，尚未完成實作）

## Product Concept

預計採用圓角白色桌上型外殼，搭配黑色表情面板、攝影機及喇叭，不配置移動輪組。產品概念圖片將於完成獨立成品圖後加入 `assets/`。

## Key Features

- AI 課業問答與學習計畫
- 自訂番茄鐘與休息提醒
- 攝影機座位人物偵測與離席暫停
- LED / OLED 表情與預錄語音鼓勵
- 學習紀錄與直接語音互動（進階）

## System HW & SW Specifications

### System Block Diagram

```mermaid
flowchart LR
 P[Phone / Google AI Edge Gallery] <-->|Wi-Fi / HTTP JSON| A[AMB82-Mini]
 C[Camera] --> A
 M[Microphone 選配] --> A
 A --> L[LED / OLED]
 A --> S[Audio Interface / PAM8403 / Speaker]
 A <--> D[MicroSD]
 A -.-> V[Servo 選配]
```

### LLM + Agent

- Model: `Gemma4-E2B`
- Platform: [Google AI Edge Gallery](https://github.com/google-ai-edge/gallery)
- AI execution device: Phone
- Agent interface: Study Buddy Agent Skill + HTTP/JSON Bridge（預計整合）

### Hardware

| Component | Function |
|---|---|
| AMB82-Mini | Robot controller / Wi-Fi |
| Camera | Presence detection |
| LED / OLED | Expression and status |
| PAM8403 + Speaker | Audio playback |
| MicroSD | Audio storage |
| Microphone / Servo | Optional advanced interaction |

### Software

Arduino IDE、AMB82 SDK、Google AI Edge Gallery、Gemma4-E2B、HTTP/JSON API。

## System Architecture Diagram

```mermaid
flowchart TD
 U[User] <-->|文字或語音| G
 subgraph P[Phone]
 G[Gemma4-E2B] --> Q[課業問答 / 學習規劃]
 G --> K[Study Buddy Agent Skill]
 K --> B[HTTP Bridge / 指令驗證]
 end
 B <-->|Wi-Fi / HTTP JSON| H
 subgraph A[AMB82-Mini]
 H[Robot Agent API] --> T[Timer State Machine]
 H --> C[Presence Detection]
 H --> E[Device Control]
 C --> T
 T --> E
 E --> L[LED / OLED]
 E --> S[Audio Playback]
 end
```

## Example Interaction

**User:** 幫我設定讀書 25 分鐘，休息 5 分鐘。

**AI Study Buddy:** 好的，讀書計時已開始，加油！

預計由 Agent 呼叫 `set_timer(25, 5)`，收到控制器成功回應後顯示確認訊息，並播放開始提示音。若使用者離席達 30 秒，計時暫停，返回後恢復。

## Prompts / Prototyping

以下為本計畫整理的設計 Prompt：

```text
I would like to design an agentic desktop study companion robot called
AI Study Buddy using Google AI Edge Gallery with the Gemma4-E2B model
on a Phone and AMB82-Mini as the robot controller.
The robot should support academic Q&A, study planning, a customizable
Pomodoro timer, camera-based seat presence detection, LED/OLED expressions,
and prerecorded audio reminders. Compare Phone App interaction with direct
voice interaction. Prioritize a feasible prototype for a team of 2–3 students.
Design a semantic HTTP/JSON API, system block diagram, system architecture,
implementation plan, and privacy safeguards. Treat direct voice interaction
and servo motion as optional extensions. Generate a PROPOSAL.md and README.md.
```

## Project Proposal

詳細計畫請參閱 [PROPOSAL.md](./PROPOSAL.md)。

## Planned Repository Structure

```text
AI-Study-Buddy/
├── README.md
├── PROPOSAL.md
├── assets/                 # 預計加入產品圖片
├── firmware/               # 預計加入 AMB82 韌體
└── agent/                  # 預計加入 Skill 與 HTTP Bridge
```

## Development Notes

目前為計畫階段。Phone 模型執行、Agent Skill 網路存取、AMB82 SDK 影像偵測與音訊介面均需實機驗證。若 Agent Skill 無法直接控制裝置，先使用網頁控制介面驗證 API。架構圖為設計規劃，不代表已完成實作。

## Reference

- [Teacher's AI-plush-giraffe example](https://github.com/rkuo2000/AI-plush-giraffe)
- [Google AI Edge Gallery](https://github.com/google-ai-edge/gallery)
