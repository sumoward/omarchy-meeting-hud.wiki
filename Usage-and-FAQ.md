# Usage and FAQ

## Bar Pill & Panel Controls

- **Bar Pill:** Left-click to toggle the HUD panel; right-click to toggle global mic mute; middle-click to focus the active meeting window.
- **Inside HUD Panel:** `Esc` close · `m` toggle mic mute · `d` toggle Do Not Disturb · `t` start/stop local transcription · `f` focus meeting window · `r` refresh probe.

### Optional Hyprland Bindings (`~/.config/hypr/bindings.conf`)

```ini
bind = SUPER SHIFT, M, exec, omarchy-shell io.github.sumoward.meeting-hud toggleMute
bind = SUPER SHIFT, H, exec, omarchy-shell io.github.sumoward.meeting-hud togglePanel
bind = SUPER SHIFT, T, exec, omarchy-shell io.github.sumoward.meeting-hud toggleTranscription
```

## `shell.json` Configuration Defaults

Configure under `bar.layout` in `~/.config/omarchy/shell.json` (`autoDnd: true`, `showWhenIdle: false`, `micGuardEnabled: true`, `camGuardEnabled: true`, `warnHotMicOutsideMeeting: true`, `callEndGraceMs: 4000`, `pollIntervalMs: 5000`, `transcriptBackend: "auto"`, `whisperModel: "base.en"`).

## Privacy & Graceful Fallback

- **Local-only:** Call detection, audio recording, and Whisper transcription run locally on your machine—no cloud transcription or telemetry.
- **No Whisper installed?** If no local Whisper engine is available, the HUD still runs normally and offers a **Quick Note** button for timestamped Markdown notes in `~/Documents/Meeting Notes/`.