# AI & Agent Lessons Learned (Omarchy Meeting HUD)

This page records what we learned about working with AI and autonomous coding agents while building **Omarchy Meeting HUD** (`sumoward/omarchy-meeting-hud`).

## How AI & Agents Interacted with Quickshell, Hyprland & PipeWire

- **Pure JS/Python logic unlocks headless agent testing:** Isolating call-detection heuristics and state transitions in `MeetingLogic.js` and standalone Python probes/transcriber modules let agents run fast Node and Python unit tests without needing a live Hyprland compositor or PipeWire session.
- **Multi-monitor architecture needs explicit specification:** Without guidance, QML plugins often poll inside `BarWidget.qml`, duplicating subprocess calls on every monitor. Separating a single headless `Service.qml` singleton from thin `BarWidget.qml` views kept resource usage predictable.
- **Hardware and OS probes have subtle edge cases:** Detecting browser-tab calls vs. native apps across `hyprctl clients -j`, `pw-dump`, `wpctl`, and `/dev/video*` handles requires mocking realistic JSON fixtures so agents can verify mic-live and cam-on guardrails deterministically.

## Verification Boundaries

- **Static QML checks + unit tests vs. live compositor behavior:** `omarchy plugin validate`, `qmllint`, and unit suites catch syntax, binding, and state-machine bugs automatically, while real Wayland focus transitions, DND reversibility, and live Whisper audio capture still require verification on an actual Omarchy Quattro desktop.
- **Default-branch hygiene:** Keeping the full plugin on `main` while `master` held only the initial stub README hid the documentation on GitHub's landing page — a reminder to align default branches and root READMEs early.

## Practical Takeaways

- **Split QML views from pure state modules:** Keep `BarWidget.qml` thin and push parsing, matching, and state transitions into unit-testable JS/Python modules.
- **Check in real command-output fixtures:** Representative snapshots of `hyprctl clients -j` and `pw-dump` give AI agents concrete contracts to test against.
- **Make system side effects reversible:** For desktop automation like auto-DND or global mic mute, always define and test the exact restore path alongside the trigger.
