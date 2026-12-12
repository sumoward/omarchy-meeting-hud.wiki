# Architecture

Omarchy Meeting HUD (`manifest.json`, `v1.0.0`) registers both a persistent `service` (`keepLoaded: true`) and a `bar-widget` so call detection, DND automation, and transcription state live in one singleton while rendering cleanly across any horizontal, vertical, or transparent bar.

## Detection, Guard & Transcription Flow

```mermaid
flowchart TD
    HYPR["Hyprland & PipeWire (hyprctl, pw-dump, wpctl, /dev/video*)"] --> PROBE["scripts/meeting-probe.py"]
    PROBE --> LOGIC["MeetingLogic.js (Call & Mic/Cam Guard Rules)"]
    LOGIC --> SVC["Service.qml (Headless Singleton)"]
    SVC -->|Auto-DND| DND["omarchy-shell notifications setDnd"]
    SVC -->|Global Mute Toggle| WP["wpctl"]
    SVC -->|Live State| BAR["BarWidget.qml (Bar Pill & KeyboardPanel HUD)"]
    BAR -->|Start / Stop Capture| TRANS["scripts/meeting-transcribe.py (pw-record/parec/ffmpeg + Whisper)"]
    TRANS -->|Markdown + YAML Frontmatter| NOTES["~/Documents/Meeting Notes/"]
```

## File Breakdown (`main` branch)

| Path | Responsibility |
| --- | --- |
| `manifest.json` | Omarchy Quattro plugin manifest (`io.github.sumoward.meeting-hud`, `kinds: ["service", "bar-widget"]`, config schema) |
| `Service.qml` | Headless singleton (`keepLoaded: true`) coordinating Hyprland/PipeWire polling, grace periods, auto-DND restoration, and IPC actions |
| `BarWidget.qml` | Compact bar pill (status dot, app badge, elapsed timer, mic/cam indicators) and expandable `KeyboardPanel` HUD |
| `MeetingLogic.js` | Pure JS detection, hot-mic/cam warning logic, and state helpers |
| `scripts/meeting-probe.py` | Standard-library Python probe inspecting `hyprctl clients -j`, `pw-dump`, `wpctl`, and user-owned V4L2 devices |
| `scripts/meeting-transcribe.py` | Local audio recording (`pw-record` / `parec` / `ffmpeg`) and `whisper.cpp` / `faster-whisper` / `whisper` Markdown note generator |
| `tests/test_meeting_logic.mjs`, `test_scripts_and_manifest.py` | Node.js and Python `unittest` suites covering detection rules, scripts, and manifest schema |