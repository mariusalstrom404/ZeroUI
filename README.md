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
- **Build Toolchain**: Gradle Wrapper `9.6.0`, Android Gradle Plugin `9.4.1`, JDK 11+ (JDK 21 recommended)
- **LLM & Local Tooling**: OpenAI Responses API (Structured Outputs), Node.js 18+ (for `tools/test-portal/server.mjs`)

---

## Quick Start｜快速開始

### 1. Prerequisites｜環境需求

- Android Studio (Ladybug or newer) with Android SDK 35
- JDK 11 or newer (JDK 21 recommended)
- Node.js 18+ (optional, only needed for the local prompt Test Portal)
- An OpenAI API key and a model ID supporting the Responses API with Structured Outputs

### 2. Configure `LlmSecrets.kt`｜設定金鑰檔

`LlmSecrets.kt` is listed in `.gitignore` so API keys are never committed to this public repository. A fresh clone will not compile until you create it from the provided template:

```bash
git clone https://github.com/mariusalstrom404/ZeroUI.git
cd ZeroUI
cp app/src/main/java/com/example/myapplication/nlp/LlmSecrets.kt.example \
   app/src/main/java/com/example/myapplication/nlp/LlmSecrets.kt
```

On Windows PowerShell:

```powershell
Copy-Item app/src/main/java/com/example/myapplication/nlp/LlmSecrets.kt.example `
          app/src/main/java/com/example/myapplication/nlp/LlmSecrets.kt
```

Edit `app/src/main/java/com/example/myapplication/nlp/LlmSecrets.kt` and replace the `PASTE_...` placeholders with your own `OPENAI_API_KEY` and `OPENAI_MODEL`. See [docs/llm-setup-and-testing.md](docs/llm-setup-and-testing.md) for OpenAI project/spend-limit recommendations.

> **Security Note｜安全提醒**: Never commit `LlmSecrets.kt` or publicly distribute APKs compiled with a live API key.

### 3. Run Unit Tests & Build APK｜執行單元測試與建置 APK

```bash
./gradlew testDebugUnitTest
./gradlew assembleDebug
adb install -r app/build/outputs/apk/debug/app-debug.apk
```

### 4. Device Permissions｜手機端權限開啟

After installing on an Android device or emulator:

1. **Accessibility Service (Required)**: Enable **ZeroUI** (`MyAccessibilityService`) in **Settings → Accessibility → Installed apps**. Because `FloatingMicButton` and `StatusIndicator` use `TYPE_ACCESSIBILITY_OVERLAY`, no separate "Display over other apps" permission is needed.
2. **Voice & Hardware**: Grant microphone (`RECORD_AUDIO`) for speech input and camera (`CAMERA`) for flashlight/camera actions.
3. **System Controls (Optional)**: Grant `WRITE_SETTINGS` (volume/brightness) and Do Not Disturb access (`ACCESS_NOTIFICATION_POLICY`) when prompted.
4. **Battery Optimization**: Set ZeroUI battery usage to **Unrestricted** to prevent background interruption when switching apps.

### 5. Local Prompt Test Portal (Optional)｜本地 Prompt 測試工具

Test prompt and schema edits directly from your computer without rebuilding the Android app:

```bash
node tools/test-portal/server.mjs
```

Then open `http://localhost:8787` in your browser. See [docs/llm-setup-and-testing.md](docs/llm-setup-and-testing.md) for sample test cases and error codes.

---

## Testing & Known Limitations｜測試與已知限制

- **Unit Tests & Device Testing｜單元測試與實機驗證**: The repository includes **18 JUnit unit test suites** under `app/src/test/` covering `FastPathParser`, conversation slot filling, `ScreenAgent` pruning/retries, and `ActionGuard` safety rules, alongside real-device testing across system controls and third-party apps.
- **Known Limitations｜已知限制**:
  - **Protected / Banking Screens**: Apps enforcing `FLAG_SECURE` or custom-drawn canvases restrict accessibility tree visibility, and `ActionGuard` intentionally blocks payment/credential interactions.
  - **UI & Cache Drift**: Third-party app updates, pop-ups, or cached recent searches can alter screen layouts or expected navigation steps.
  - **Network & API Dependency**: Commands outside `FastPathParser` require internet access and an active OpenAI API key/quota.
