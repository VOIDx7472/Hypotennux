# Hypotennux

Cross-platform Minecraft Bedrock modding platform for **Windows** and **Android**.

- **Website & Downloads:** https://hypotennux.pages.dev/downloads
- **Discord:** https://discord.gg/nwhq2UNeDn

## What's Inside
- `src/launcher/` — Windows Launcher (C# / WPF / WebView2, Basalt `.kpack` session runtime, auto-updater, Discord Rich Presence)
- `src/android/` — Android Launcher (Kotlin, `.kpack` session runtime, in-app APK updater)
- `src/studio-windows/` & `src/studio-android/` — Hypotennux Mod Studio (AI-assisted Kotava editor with SSE streaming)
- `packages/chisel/` — Chisel CLI compiler & `.rune` / `.kpack` validator
- `sdk/basalt/` — Native C++17 Basalt runtime library & Android JNI bridge
- `backend/cloudflare/` — Cloudflare Worker + D1/KV API registry
- `frontend/public/` — Hypotennux website & downloads portal
