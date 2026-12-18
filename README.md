# ROX Android Assistant v2.0

## Added in this version
- OpenAI Responses API chat connection through a separate Node.js backend
- Local conversation history in SharedPreferences (recent 24 lines; sent as context only when using AI)
- "clear memory" / "forget conversation" command
- Voice input by tapping MIC and Android text-to-speech responses
- Launch shortcuts for YouTube, Chrome, WhatsApp, Maps, Phone, Messages and Settings
- Call flow opens the dialler for user review; it does not auto-place calls
- SMS flow opens the messaging app with recipient/body; user reviews and taps Send
- WorkManager remote inbox polling and notification handoff
- Authenticated backend remote command queue (demo in-memory queue)

## Configure before use
1. Deploy `backend/` on a trusted Node.js 20+ host with HTTPS.
2. Set `OPENAI_API_KEY`, `OPENAI_MODEL`, and a long random `ROX_DEVICE_TOKEN` on the server.
3. In `MainActivity.kt`, replace `roxBackendUrl` and `roxDeviceToken`.
4. In `RoxRemoteInboxWorker`, replace `baseUrl` and `token` with the same backend URL/device token.
5. Open this project in Android Studio, use JDK 17, sync Gradle and install SDK 35 if prompted.
6. Build and run on your Android phone. Grant microphone and notification permissions when requested.

## Important limitations
- This is a source project, not a prebuilt APK. It must be built in Android Studio.
- OpenAI API usage is billed separately from ChatGPT. Never put the OpenAI API key in the app.
- Voice input is tap-to-talk. An always-listening wake word is not implemented: Android background microphone restrictions, battery impact and privacy requirements need a separately designed, user-visible foreground service.
- Remote inbox checks use WorkManager's minimum 15-minute periodic interval. Notifications require user interaction to open ROX. It is not real-time remote control.
- The demo remote queue is in-memory and resets if the server restarts. Do not use it as production remote-control infrastructure.
- Android may restrict background work, app launches, call/SMS access and notification delivery. No app can control a powered-off phone.
- Calls open the dialler for confirmation. Messages open the SMS app for confirmation. No silent calling or message sending is implemented.
- Local memory is stored on-device in app preferences. Use "clear memory" to erase it.
- Do not use Accessibility Services to bypass Android security prompts or to automate sensitive actions without explicit user interaction.
