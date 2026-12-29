# Dante Control Dissector

[GitHub repository](https://github.com/Gemini2350/dante-control-dissector)

Dante Control Dissector is a Lua plugin for Wireshark and tshark that makes Dante device-control traffic easier to read. It turns otherwise generic UDP packets into named Dante ARC and ConMon commands and fields.

## Known features

### ARC control traffic

- Decodes ARC traffic on UDP port 4440.
- Identifies flow creation and deletion.
- Identifies transmit and receive channel operations.
- Decodes subscriptions and AES67 receiver settings.
- Lists TX/RX channel counts and device settings.
- Displays multicast addresses, RTP ports, channels, latency, sample rate, and flow identifiers.
- Marks device-refused commands with a dedicated display filter.

### ConMon traffic

- Decodes ConMon traffic on UDP ports 8700, 8702, and 8708.
- Displays device settings and status messages.
- Shows heartbeat and clock information.
- Decodes AES67 mode and manufacturer/model information where known.

### Packet presentation

- Adds plain-language descriptions to the Wireshark packet list.
- Adds named fields to the protocol detail tree.
- Marks uncertain interpretations with `?`.
- Displays unknown bytes as “not decoded” instead of inventing a meaning.

## Installation

Copy `dante_control.lua` into Wireshark's personal Lua plugins directory:

- macOS/Linux: `~/.local/lib/wireshark/plugins/`
- Windows: `%APPDATA%\Wireshark\plugins\`

Restart Wireshark or reload plugins with `Ctrl+Shift+L` on Windows/Linux or `Cmd+Shift+L` on macOS.

The exact plugin directory can be found in Wireshark under:

`Help -> About Wireshark -> Folders -> Personal Lua Plugins`

## Display filters

```text
dante_arc
dante_cm
dante_arc.opcode == 0x2601
dante_arc.refused
```

## Compatibility notes

- Relevant to Dante/Audinate networks, AES67, ST 2110, and NMOS environments.
- Useful for packet captures of Dante/AES67 hardware and other AV-over-IP devices.
- The protocol is not officially documented or endorsed by Audinate.

## Known limitations

- The dissector is incomplete.
- Some field names and opcode interpretations come from third-party packet analysis or the open-source [netaudio](https://github.com/chris-ritsen/network-audio-controller) project.
- New firmware may change command structures or setting identifiers.
- Findings should be verified against a live test device and packet captures.
- Unknown fields are intentionally left undecoded rather than guessed.

## License

MIT, see [LICENSE](https://github.com/Gemini2350/dante-control-dissector/blob/master/LICENSE).
