# AI Study Buddy

## AI 智慧讀書陪伴機器人

<img width="1536" height="1024" alt="image" src="https://github.com/user-attachments/assets/897d8099-a76e-494a-9ae3-3a49f842cc9f" />

結合 Google AI Edge Gallery（Gemma4-E2B）與 **AMB82-Mini** 的桌上型學習陪伴機器人，提供 AI 課業問答、番茄鐘、離席偵測、學習計畫與互動提醒。

## Product Concept

預計採用圓角白色桌上型外殼，搭配黑色表情面板、攝影機及喇叭，不配置移動輪組。產品概念圖片將於完成獨立成品圖後加入 `assets/`。

## Key Features

- AI 課業問答與學習計畫
- 自訂番茄鐘與休息提醒
- 攝影機座位人物偵測與離席暫停
- LED / OLED 表情與預錄語音鼓勵

## System HW & SW Specifications

### System Block Diagram

<img width="1774" height="887" alt="image" src="https://github.com/user-attachments/assets/b35b7b51-a030-4cad-aecb-63cea9d0788d" />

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
## System Architecture Diagram

<img width="1536" height="1024" alt="image" src="https://github.com/user-attachments/assets/cf8754e3-333f-4a15-833a-92e728c484a6" />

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
