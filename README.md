# mpv config

Personal [mpv](https://mpv.io) configuration.

## Files

- `mpv.conf` – main settings: Vulkan/Wayland `gpu-next` output, HDR, Netflix Sans subtitle styling, display-resample sync with optional frame interpolation (240 Hz monitor).
- `input.conf` – key bindings: `Ctrl+i` toggles interpolation, `Ctrl+Shift+i` cycles temporal filters (`mitchell`, `oversample`, `linear`).
- `scripts/autosub.lua` – script for automatic subtitle handling.
- `mpv.conf.before-interpolation-*` – backup of the config before interpolation was added.
