# ZeroUI

**Voice-Driven Cross-App Automation Agent for Android｜語音優先的 Android 跨 App 自動化助理**

[Overview Video 專題說明影片](https://youtu.be/RXxr7SdWt4E?si=XQ7r2_EmAPLR0L9n) • [Live Demo 實機展示影片](https://youtu.be/3TZOsboZYKA?si=3goj9JsYUt0XofDO) • [LLM Setup & Testing Guide](docs/llm-setup-and-testing.md)

---

## Overview｜專案簡介

**ZeroUI** is an Android voice-first automation agent that translates natural spoken or typed commands into multi-step actions across device settings and third-party apps—without requiring app-specific APIs or uploading screenshots.

Instead of relying on rigid command syntax or sending screen images to a Vision LLM on every step, ZeroUI combines a `<1 ms` local rule parser (`FastPathParser`), structured cloud intent understanding (OpenAI Responses API with Structured Outputs), Android's text-based **Accessibility Tree**, and deterministic Kotlin safety guardrails (`ActionGuard`).

**ZeroUI** 是一款運作於 Android 裝置的語音優先跨 App 自動化助理，能將自然語言指令（語音或文字）轉換為系統控制與第三方 App 的多步驟操作，無須 App 官方開放 API，也不會上傳螢幕截圖。系統結合本地 `<1 ms` 快軌規則（`FastPathParser`）、雲端結構化意圖解析（OpenAI Structured Outputs）、純文字 **Android Accessibility Tree** 與本地程式碼層級安全護欄（`ActionGuard`），實現流暢且受保護的免觸控操作體驗。

---

## Key Features｜核心特色

- **Dual-Track Intent Parsing｜快慢雙軌意圖解析**
  - `FastPathParser` handles high-frequency system controls (flashlight, battery, volume, brightness, screenshots, toggles, weather, alarms/timers, and short local command chains) locally in `<1 ms` without network calls.
  - Complex natural language and multi-step chains are parsed via `OpenAiLlmClient` using OpenAI Structured Outputs (`command_schema.json`).
- **Multi-Turn Slot Filling｜多輪對話補槽**
  - `CommandConversation`, `BookingConversation`, and `FollowUp` proactively ask follow-up questions when required parameters are missing, checking local rules before falling back to the LLM.
- **Accessibility-Tree Automation & General `ScreenAgent`｜無障礙樹自動化與通用畫面代理**
  - `AutomationEngine` and dedicated flows handle system actions and common tasks, while `ScreenAgent` dynamically navigates arbitrary apps using numbered text nodes (`ScreenNode`), batched turns (`ScreenTurn.then`), and privacy-scrubbed `AppMemory` hints.
- **Deterministic Code-Level Safety (`ActionGuard`)｜程式碼層級安全護欄**
  - Safety policies are enforced in local Kotlin code rather than prompts alone, categorizing taps and inputs into `BLOCK` (payments, checkout, card/CVV, passwords, OTPs), `CONFIRM` (sending, posting, transferring, deleting, reserving), and `ALLOW` (safe navigation and reversible UI pickers).
- **Privacy by Design｜隱私優先設計**
  - Never captures or uploads screenshots, filters out password field contents, and sends OpenAI Responses API calls with `store: false`.
- **Floating Overlay & Operation History｜系統懸浮互動與操作紀錄**
  - `FloatingMicButton`, `StatusIndicator` (with an immediate stop button), and `TapHighlightOverlay` render via `TYPE_ACCESSIBILITY_OVERLAY` (no separate overlay permission required), paired with `OperationHistoryManager` for recent task history and replay.

---

## Architecture & Project Structure｜系統架構與目錄結構

```text
Voice / Text Input (MainActivity / FloatingMicButton / SpeechManager)
        │
        ├─► FastPathParser (<1 ms local rules) ──────────────────┐
        │                                                        ▼
        └─► OpenAiLlmClient (Structured Outputs) ──► CommandConversation (Slot Filling)
                                                         │
                                                         ▼
        AutomationEngine (SystemController / Dedicated Flows / General ScreenAgent)
                                                         │
                                                         ▼
        ActionGuard (BLOCK / CONFIRM / ALLOW) ──► MyAccessibilityService (UI Actions)
```

| Path | Description｜說明 |
| :--- | :--- |
| `app/src/main/java/com/example/myapplication/` | Entry points (`MainActivity.kt`, `MyAccessibilityService.kt`, `Message.kt`) |
| `.../nlp/` | `FastPathParser.kt`, `AppIntent.kt`, `LlmClient.kt`, `LlmJson.kt`, `CommandConversation.kt`, `BookingConversation.kt`, `FollowUp.kt`, `HotelQuery.kt`, `SystemTargets.kt`, `ConversationClosing.kt` |
| `.../automation/` | `AutomationEngine.kt`, `ScreenAgent.kt`, `ActionGuard.kt`, `NodeFinder.kt`, `TextMatch.kt`, `SettleRule.kt`, `SearchCue.kt`, `AppMatcher.kt`, `AppMemory.kt`, `BookingAutomation.kt`, `FoodDeliveryAutomation.kt`, `QuickSettingsTile.kt`, `AccessibilityScreenDevice.kt` |
| `.../overlay/` | `FloatingMicButton.kt`, `StatusIndicator.kt`, `TapHighlightOverlay.kt` |
| `.../speech/`, `.../system/`, `.../assistant/` | `SpeechManager.kt`, `Speaker.kt`, `SystemController.kt`, `WeatherService.kt` |
| `.../ui/`, `.../history/`, `.../debug/`, `.../ipc/` | Jetpack Compose UI (`VoiceViewModel.kt`, `ChatHistory.kt`, `UserPreferences.kt`), `OperationHistoryManager.kt`, `AccessibilityTreeDumper.kt`, `Timing.kt`, `CommandBridge.kt` |
| `app/src/main/assets/llm/` | Prompts and strict JSON Schemas (`command_*`, `answer_*`, `agent_*`) shared by the app and Test Portal |
| `app/src/test/java/com/example/myapplication/` | 18 local JUnit unit test suites covering NLP, conversations, automation rules, and `ActionGuard` |
| `tools/test-portal/` | Local Node.js web UI (`server.mjs`, `page.html`) for testing prompts and schemas without rebuilding the APK |
| `docs/` | Detailed OpenAI key setup and Test Portal instructions (`docs/llm-setup-and-testing.md`) |

---

## Tech Stack｜技術棧

- **Language & UI**: Kotlin `2.2.10`, Jetpack Compose (Material 3, Compose BOM `2024.09.00`)
- **Android Platform**: `compileSdk 35`, `targetSdk 35`, `minSdk 24`, Android `AccessibilityService` (`TYPE_ACCESSIBILITY_OVERLAY`)
- **Build Toolchain**: Gradle Wrapper `9.6.0`, Android Gradle Plugin `9.4.1`, JDK 11
