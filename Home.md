# Omarchy Meeting HUD — Wiki

Welcome to the documentation Wiki for **Omarchy Meeting HUD** (`io.github.sumoward.meeting-hud`), a cross-app shell plugin for **Omarchy Quattro (4.5 / 4.6+)** that provides a unified live call bar, microphone/camera guard, automatic Do Not Disturb, and optional local meeting transcription across **Google Meet**, **Zoom**, **Slack Huddles**, **Microsoft Teams**, Webex, Jitsi Meet, and Discord voice.

Part of Brian Ward's open learning lab at **[sumoward.github.io](https://sumoward.github.io)** — local-first desktop instrumentation on Hyprland + PipeWire.

> **Branch note:** The full plugin codebase lives on the `main` branch of this repository (while `master` currently holds only the initial `README.md`).

## Quick Navigation

- **[Setup and Build](Setup-and-Build)** — Prerequisites, Omarchy plugin install, validation (`omarchy plugin validate`, `qmllint`), and Node/Python tests
- **[Architecture](Architecture)** — Headless `Service.qml` singleton, `BarWidget.qml`, `MeetingLogic.js`, Python probes/transcriber, and Mermaid flow diagram
- **[Usage and FAQ](Usage-and-FAQ)** — Mouse/keyboard controls, Hyprland bindings, `shell.json` configuration, local Whisper backends, and privacy

- **[AI & Agent Lessons Learned](AI-Lessons-Learned)** — Testing Hyprland/PipeWire plugins without a live desktop, separating pure logic from QML, and singleton services

## What Was Explored Here

- Detecting active calls across browser tabs/PWAs and native apps without cloud APIs using `hyprctl clients -j`, PipeWire (`pw-dump`, `wpctl`), and user-owned V4L2 `/dev/video*` handles
- Running a single headless Quickshell `service` singleton (`Service.qml`) alongside a multi-bar `bar-widget` (`BarWidget.qml`) so multi-monitor setups never duplicate polling
- Guarding against hot-mic / active-camera surprises outside calls, automating reversible DND, and wiring optional local audio capture + Whisper transcription