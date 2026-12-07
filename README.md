# stream-screen

I stream my laptop's desktop to another machine with Sunshine and Moonlight, and I don't want the
laptop's own screen lit the whole time. This keeps the built-in panel off and puts the desktop on a
headless output that Sunshine captures. The panel only lights for a second at login.

Built for Omarchy (Hyprland with the Lua config). It uses Omarchy's own internal-monitor toggle, so
Omarchy's clamshell and recovery logic stay in charge.

## Needs

- Omarchy (`omarchy-hyprland-monitor-laptop`, `omarchy-hyprland-monitor-internal`)
- `hyprctl`, `jq`, `flock`
- Sunshine, if you want to stream

## Install

```
cp stream-screen stream-screen-prep ~/.local/bin/
```

Add the headless output to `~/.config/hypr/monitors.lua`. Match your panel's mode and scale so the
stream looks the same:

```lua
hl.monitor({ output = "STREAM", mode = "1920x1200@60", position = "auto", scale = 1.6 })
```

Turn the panel off at login, in `~/.config/hypr/autostart.lua`:

```lua
o.exec_on_start("sleep 2 && " .. os.getenv("HOME") .. "/.local/bin/stream-screen login")
```

Take over the stock "Toggle laptop display" key, in `~/.config/hypr/bindings.lua`:

```lua
hl.unbind("SUPER + CTRL + Delete")
o.bind("SUPER + CTRL + Delete", "Toggle laptop display", os.getenv("HOME") .. "/.local/bin/stream-screen toggle")
```

Point Sunshine at the headless output, in `~/.config/sunshine/sunshine.conf`:

```
output_name = STREAM
global_prep_cmd = [{"do":"/home/YOU/.local/bin/stream-screen-prep","undo":"","elevated":"false"}]
```

If you use hypridle to blank the screen, call `stream-screen idle-off` and `stream-screen idle-on`
instead of a plain DPMS call. A DPMS call that names a disabled monitor blanks every output, the
stream included.

Want a different name than STREAM? Set `STREAM_SCREEN_OUTPUT` and use the same name everywhere above.

## Use

```
stream-screen off      panel off, desktop on the headless output
stream-screen on       panel back on
stream-screen toggle   flip it (SUPER+CTRL+Delete)
stream-screen status   one line of what's on and off
stream-screen check    exits 0 only when the panel is off and the stream output is awake
```

If you're ever stuck with no picture, plug in a screen or SSH in and run `stream-screen on`.
