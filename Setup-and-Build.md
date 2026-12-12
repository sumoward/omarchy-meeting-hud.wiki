# Setup and Build

> **Branch note:** The full plugin implementation lives on the `main` branch (`master` currently holds only the initial `README.md`).

## Dependencies

### Required (pre-installed on Omarchy / Arch + Hyprland)
- `omarchy-shell` (Omarchy Quattro **4.5 / 4.6+** Quickshell host)
- `hyprctl` (Hyprland)
- `pw-dump` and `wpctl` (PipeWire + WirePlumber)
- `python3` (standard library only; no pip packages required)

### Optional (Local Transcription)
- Audio capture: `pw-record` (PipeWire), `parec`, or `ffmpeg`
- One local transcription engine: `whisper.cpp` (e.g. `pacman -S whisper.cpp` + GGML model in `~/.local/share/whisper.cpp/models/ggml-base.en.bin`), `faster-whisper`, or `openai-whisper` (`whisper` CLI)

## Install in Omarchy

```bash
omarchy plugin add https://github.com/sumoward/omarchy-meeting-hud.git --enable
```

Or clone the `main` branch manually into `~/.config/omarchy/plugins/`:

```bash
git clone -b main https://github.com/sumoward/omarchy-meeting-hud.git ~/.config/omarchy/plugins/io.github.sumoward.meeting-hud
omarchy-shell shell rescanPlugins
omarchy plugin enable io.github.sumoward.meeting-hud
```

## Validate & Run Automated Tests

Validate the plugin manifest and QML syntax locally:

```bash
omarchy plugin validate ~/.config/omarchy/plugins/io.github.sumoward.meeting-hud
qmllint -I "$OMARCHY_PATH/shell" ~/.config/omarchy/plugins/io.github.sumoward.meeting-hud/*.qml
```

Run the repository's zero-dependency test suite (from the `main` branch checkout):

```bash
node --test tests/test_meeting_logic.mjs
python3 -m unittest discover -s tests -v
```