# ST 2110 / AES67 PCAP Stream Viewer

[GitHub repository](https://github.com/Gemini2350/ST2110-AES67-Stream-Viewer)

The ST 2110 / AES67 PCAP Stream Viewer is a graphical and command-line tool for finding and analyzing RTP streams in `.pcap` and `.pcapng` capture files.

## Known features

### Stream detection

- Lists RTP streams by multicast address, port, SSRC, and payload type.
- Detects audio and video flows.
- Supports unicast RTP streams.
- Supports IPv4/UDP, VLAN tags, Linux cooked captures, and loopback captures.

### Audio

- Detects AES67 and ST 2110-30/-31 audio.
- Detects L16/L24, channel count, and sample rate.
- Allows format values to be overridden when packet-size guessing is ambiguous.
- Exports streams as WAV.
- Supports playback, pause, and seeking.
- Fills packet-loss gaps with silence.
- Reorders packets by RTP sequence and timestamp.

### Video

- Detects ST 2110-20 uncompressed video.
- Detects resolution and frame rate.
- Provides frame preview and scrubbing.
- Exports frames as PNG.
- Supports YCbCr 4:2:2 at 10 or 8 bits and RGB 8-bit sampling.
- Detects JPEG XS ST 2110-22/IPMX codestreams and exports `.jxs`.
- Can preview JPEG XS frames when a compatible FFmpeg build is available.

### Stream analysis

- Calculates packet loss from RTP sequence numbers.
- Reports loss events and lost-packet counts.
- Calculates RFC 3550 jitter.
- Measures packet spacing.
- Provides timing graphs.
- Reconstructs PTP grandmaster time from PTP Sync/Follow_Up messages.
- Compares RTP timestamps with PTP and reports median offset, standard deviation, and drift in ppm.
- Flags PTP offsets above 20 ms for audio and 100 ms for video.

## Installation

### macOS and Windows releases

Ready-made macOS and Windows builds are produced through GitHub Actions.

- macOS releases are available for Apple Silicon and Intel.
- Windows releases are available as PyInstaller executables.
- An unsigned Windows executable may trigger SmartScreen.
- Ad-hoc-signed macOS builds may require the macOS `Open` action or `xattr -cr`.

### Running from source

Python 3.9 or newer and tkinter are required.

```sh
python3 aes67_pcap_to_wav.py
```

On macOS, `run.command` creates a local environment and can install `sounddevice` for playback. On Windows, `run.bat` provides the equivalent launcher.

## Command-line usage

```sh
python3 aes67_pcap_to_wav.py capture.pcap --list
python3 aes67_pcap_to_wav.py capture.pcap --export 1 out.wav --bits 24 --channels 2 --rate 48000
python3 aes67_pcap_to_wav.py capture.pcap --analyze 1
python3 aes67_pcap_to_wav.py capture.pcap --export-frames 3 frames/ --frames 0-24 --sampling 422-10
```

A synthetic test capture with audio, video, and PTP can be generated with:

```sh
python3 make_test_pcap.py test.pcap test.pcapng
```

## Compatibility notes

- Relevant to AES67, ST 2110-20, ST 2110-22, ST 2110-30, ST 2110-31, IPMX, RTP, PTP, and Dante/Audinate packet captures.
- AES67 channel count and bit depth are not carried directly in RTP; they may need to be selected manually or inferred from packet size and timing.
- ST 2110-20 sampling is not contained in the RTP stream itself and defaults to YCbCr 4:2:2 10-bit in ambiguous captures.
- PTP accuracy is limited by the capture host's software timestamping.

## Testing notes

_Reserved for hands-on testing notes._

## Known limitations

- JPEG XS preview requires FFmpeg with JPEG XS decoding support.
- HDCP-encrypted IPMX streams cannot be analyzed.
- Interlaced ST 2110-20 fields are not deinterlaced.
- PTP comparison can legitimately differ for plain AES67 streams with an SDP `mediaclk` offset.
- The macOS App Store build uses an App Sandbox and cannot invoke external FFmpeg.

## License

MIT, see [LICENSE](https://github.com/Gemini2350/ST2110-AES67-Stream-Viewer/blob/main/LICENSE).
