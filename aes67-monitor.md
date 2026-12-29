# AES67 Stream Monitor

[GitHub repository](https://github.com/Gemini2350/aes67-monitor) · [Project website](https://aes67.app) · [Upstream repository](https://github.com/philhartung/aes67-monitor)

AES67 Stream Monitor is a cross-platform desktop(electron) application for discovering, inspecting, and listening to AES67 and other Audio-over-IP streams.

## Known features

- Discovers AES67 streams automatically with SAP.
- Accepts manually entered SDP data.
- Supports L16 and L24 PCM audio.
- Supports sampling rates such as 44.1 kHz, 48 kHz, and 96 kHz.
- Supports stream channel counts from mono through 64-channel streams, subject to the soundcard and format.
- Supports packet times including 0.125 ms, 0.25 ms, 0.5 ms, 1 ms, 2 ms, and 4 ms.
- Filters and sorts streams.
- Allows selective listening to individual mono channels or stereo pairs.
- Configures network interfaces, audio devices, and RTP buffering.
- Includes stream-detail views and per-stream monitoring controls.

## Installation

Ready-to-use binaries for macOS, Windows, and Linux are linked from the upstream project's latest-release page. The repository README notes that the binaries are not signed.

```sh
git clone https://github.com/Gemini2350/aes67-monitor.git
cd aes67-monitor
npm install
npm run build
```

For development, run `npm run serve` for the Vue frontend and `npm start` in a second terminal for Electron.

## Compatibility

- AES67, RAVENNA, and ST 2110-30 uncompressed PCM streams.
- Tested with AES67-configured Dante hardware.
- RAVENNA and ST 2110 SDP should be compatible when the format and soundcard capabilities are supported.
- macOS, Windows, and Linux.

## Testing

The upstream project reports testing with AES67 Dante equipment, ST 2110-30 hardware, and software-generated L16/L24 streams. Testing has primarily covered macOS, with additional Windows testing.

The testing table covers sample rates from 44.1 kHz to 96 kHz, stream channel counts through 64 channels, and packet times from 0.125 ms to 4 ms.

## Known limitations

- Desktop binaries are currently unsigned.
- Packet-time, channel-count, sample-rate, and playback support depend on the operating system and soundcard.
- Availability of current signed or unsigned Gemini2350 release binaries should be checked on the upstream release page.
- SAP discovery is central to automatic discovery; manually provided SDP is required for streams not announced through SAP.

## License

MIT, see [LICENSE](https://github.com/Gemini2350/aes67-monitor/blob/main/LICENSE).
