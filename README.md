# pwaudio

A keyboard-driven audio mixer for PipeWire that runs in the terminal. Change device and per-application volume, pick the default output, move streams between devices, switch card profiles, and keep noisy apps permanently muted.

![pwaudio panel](docs/screenshot.png)

## Installation

Requires Linux with PipeWire and WirePlumber (`pw-dump`, `wpctl` and `pw-metadata` on `PATH`). Building needs Rust 1.88+.

```sh
cargo install pwaudio --locked
```

Then run `pwaudio`. Make sure `~/.cargo/bin` is on your `PATH`.

## What you can do

- **Switch to headphones.** Select the headset in *Output devices* and press `d` to make it the default.
- **Turn music down during a call.** Select Spotify in *Applications* and press `h` a few times.
- **Send a video to the TV.** Select the player, press `t` and choose the HDMI output. Only that app moves.
- **Fix a headset with no microphone.** Select the headset and press `p` to switch its card profile, for example to a duplex profile.
- **Silence an app for good.** Select it and press `M`. It stays muted after restarts and in new windows, see [Persistent mute](#persistent-mute).
- **Control one tab or call.** Press `Enter` on an application to see its individual streams and adjust or route them separately.

## Keys

| Key | Action |
| --- | --- |
| `j` `k` / arrows | Select a row |
| `h` `l` / arrows | Volume down / up by 5% |
| `m` | Mute or unmute |
| `M` | Toggle persistent mute for an application |
| `d` | Make the selected device the default |
| `t` | Route to another device |
| `T` | In details, route all of the application's streams |
| `p` | Choose a card profile, affects the whole card |
| `Tab` / `Shift+Tab` | Next / previous section |
| `Enter` | Open details or confirm |
| `Esc` | Back or cancel |
| `r` | Reload |
| `q` | Quit |

Applications are grouped by process binary, or by name when the binary is unknown. Recording streams are listed separately and marked `RECORDING`. `MIXED` means the streams in a group have different volume or mute state. Changing the volume of a group starts from its loudest stream and sets all streams to the same level.

## Persistent mute

`M` saves a rule to `~/.config/pwaudio/config.toml` (or `$XDG_CONFIG_HOME/pwaudio/config.toml`). You can also edit the file by hand:

```toml
[[applications]]
match = "application.process.binary"
value = "discord"
muted = true

[[applications]]
match = "application.name"
value = "Zoom"
muted = true
```

- **Scope.** Rules match exactly and are case-sensitive. They mute playback only, never the microphone.
- **Overriding.** `m` cannot unmute an app with an active rule. Press `M` to remove the rule first.
- **Inactive apps.** Saved rules stay visible as `inactive`, so they can be removed while the app is closed.
- **Edits.** Changes to the file are picked up within half a second. An invalid file keeps the last valid rules and shows an error.
- **Timing.** A stream is muted right after it appears, so the first fraction of a second may still be audible.

Rules are applied only while pwaudio is running. To apply them all the time, run the daemon as a systemd user service:

```sh
mkdir -p ~/.config/systemd/user
curl -o ~/.config/systemd/user/pwaudio.service \
    https://raw.githubusercontent.com/pr0sp3ro/pwaudio/main/contrib/pwaudio.service
systemctl --user daemon-reload
systemctl --user enable --now pwaudio.service
```

The service runs `~/.cargo/bin/pwaudio daemon`, so change `ExecStart` if the binary lives elsewhere. The panel title shows whether the daemon is active. Logs are available with `journalctl --user -u pwaudio`.

## Notes

- Routing depends on WirePlumber allowing streams to move, and some applications pin their own output. The panel always shows the actual connections.
- Changing the default device follows WirePlumber policy and does not move every existing stream.
- New streams keep the volume and routing WirePlumber gives them.

## License

[MIT](LICENSE)
