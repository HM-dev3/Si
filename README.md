<p align="center">
  <img src="./logo.png" alt="Si Logo" width="160" />
</p>

<h1 align="center">Si — On-Device AI Agent for Android</h1>

<p align="center">
  <strong>A voice-first, action-capable AI assistant that doesn't just chat — it operates your phone.</strong>
</p>

---

<p align="center">
  <a href="https://buymeacoffee.com/Lite.Wallpaper">
    <img src="https://img.shields.io/badge/Buy%20Me%20a%20Coffee-Support%20this%20project-FFDD00?style=for-the-badge&logo=buymeacoffee&logoColor=black&labelColor=0b0b0b" alt="Buy Me a Coffee" height="48" />
  </a>
  <br />
  <sub>Free and open source. If this project helps you, a coffee keeps it growing. Thank you!</sub>
</p>

---

## What is Si?

**Si** is a native Android AI agent built for speed, real-time voice interaction, and safe device automation. Instead of trapping AI inside a text box, Si combines a volumetric OLED Liquid-Glass orb UI, a Rust-powered realtime audio & wireless ADB core, and a 33-tool execution engine that bridges **Native Android APIs**, **Accessibility UI automation**, **Wireless ADB**, and **Termux**.

---

## Key Capabilities

- **Instant Local Reflexes + LLM Tool Calling**
  - Handles everyday commands (launching apps, flashlight, volume, brightness, timers, file search, YouTube) locally with zero LLM latency via `LocalReflexRouter`.
  - Connects to **Gemini**, **OpenAI**, or custom OpenAI-compatible endpoints (including local **Ollama**) for multi-step reasoning and tool execution.
- **Voice-First Realtime Audio Engine (Rust DSP)**
  - Heap-free 16 kHz mic capture with adaptive noise-floor VAD and 24 kHz echo-compensated **barge-in** detection.
  - Streaming TTS playback supporting **Gemini Live (WebSocket)**, **Gemini TTS**, **OpenAI TTS**, **ElevenLabs**, **Edge Neural TTS**, and offline Android TTS.
- **Layered Device Automation & Reflection**
  - Executes actions across **Native Android APIs → Wireless ADB Shell → Termux → Accessibility UI Automation**, with screen-fingerprinting (`ActionReflectionEngine`) to verify every UI step.
  - Built-in **GREEN / YELLOW / RED** safety tiers that require confirmation for sensitive actions and hard-block banking, payment, wallet, and password targets.
- **OLED Liquid-Glass Orb & System Overlays**
  - Interactive AGSL `RuntimeShader` 3D fluid orb that reacts to your voice and agent state (`Pearl`, `Cyan`, `Gold`, `Violet`, `Crimson` themes).
  - Works as your Android Assist app, Quick Settings tile, or an always-on floating bubble.
- **On-Device Memory, OCR & Presentations**
  - Rust-owned SQLite (`si-core.db`) with FTS5 full-text session search, local memory facts, ML Kit OCR document indexing, and `.pptx` presentation generation via Termux.

---

## Architecture

- **Android App:** Kotlin, Jetpack Compose (Material 3), AGSL Shaders, Room, Google ML Kit OCR, OkHttp
- **Native Core (`si-core`):** Rust + UniFFI (`rusqlite` FTS5, `libadb` TLS/SPAKE2 wireless debugging, realtime audio DSP)

---

## Support the Project

This project is free and open source, built and maintained independently. If it saves you time or you simply enjoy it, you can support its development with a coffee. Every contribution, big or small, directly funds new features, testing and maintenance.

<p align="center">
  <a href="https://buymeacoffee.com/Lite.Wallpaper">
    <img src="https://img.shields.io/badge/Buy%20Me%20a%20Coffee-Support%20this%20project-FFDD00?style=for-the-badge&logo=buymeacoffee&logoColor=black&labelColor=0b0b0b" alt="Buy Me a Coffee" height="52" />
  </a>
</p>

**Thank you very much to everyone who supports this work, shares it, reports issues or leaves a star. You make it possible.**
