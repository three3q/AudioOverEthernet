# AoIP-Scope

[GitHub repository](https://github.com/Mono-Gen/AoIP-Scope)

A .PCAPNG command-line analysis and live-capture tool for professional audio-over-IP networks. It supports AES67, Dante, ST 2110-30/-31, and Milan-AVB (IEEE 1722 AAF) streams.

## Known features

### Capture and stream analysis

- Supports passive live mirroring and active multicast capture through IGMPv2 joins.
- Detects AES67, Dante, ST 2110-30/-31, SAP/SDP, and Milan-AVB streams.
- Reports packet loss, duplicate packets, DSCP behavior, packet rates, and bandwidth usage.
- Generates JSON diagnostic reports and plain-text capture inventories.
- Discovers Dante and other network devices through mDNS.

### Clock analysis

- Checks PTP grandmaster stability for RTP-based AoIP captures.
- Decodes Milan gPTP/IEEE 802.1AS grandmaster identity and quality.
- Tracks grandmaster changes and reports Sync intervals.
- Optionally cross-checks Milan measurements against a Hive `.ans` network-state dump.

### Audio analysis and export

- Decodes 16-bit L16 and 24-bit L24 PCM audio.
- Removes RTP padding bytes and exports bit-perfect WAV files.
- Supports one mono channel or selected channel combinations.
- Detects clipping and silence drops.
- Supports Milan-AVB INT32, INT24, and INT16 PCM streams.
- Selects Milan streams by 64-bit AVTP Stream ID.

## Installation

Install dependencies from the source repository:

```sh
pip install -r requirements.txt
python aoip_scope.py analyze capture.pcapng
```

A standalone Windows executable is also available in the [GitHub releases](https://github.com/Mono-Gen/AoIP-Scope/releases).

## Command-line usage

```sh
python aoip_scope.py analyze capture.pcapng
python aoip_scope.py analyze capture.pcapng --ssrc 0x4B3D2A1C --out output.wav
python aoip_scope.py analyze capture.pcapng --mono 1 --out channel-1.wav
python aoip_scope.py analyze capture.pcapng --ch 3,4 --out stereo-34.wav
python aoip_scope.py analyze capture.pcapng --report
python aoip_scope.py analyze capture.pcapng --inventory
```

For live capture on Windows:

```sh
python aoip_scope.py record -i 1 -o capture.pcapng -m mirror -t 10
python aoip_scope.py record -i 1 -o capture.pcapng -m join --ip 239.69.100.1 -t 10
```

Launching without arguments enters an interactive REPL.

## Compatibility

- AES67, Dante, and ST 2110-30/-31 RTP audio.
- Milan-AVB IEEE 1722 AAF audio and gPTP/IEEE 802.1AS.
- PTPv2, SAP/SDP, RTP, and PCAP/PCAPNG captures.
- Offline analysis requires Python and the repository dependencies.
- Live capture on Windows requires Npcap and administrator privileges.

## Known limitations

- Live packet capture requires a compatible capture driver and interface privileges.
- Windows live capture is explicitly dependent on Npcap and elevated privileges.
- Findings depend on capture completeness and placement.

## License

MIT
