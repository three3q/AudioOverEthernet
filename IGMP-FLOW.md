# IGMP-FLOW

[GitHub repository](https://github.com/Mono-Gen/IGMP-FLOW)

IGMP-FLOW is a real-time multicast visualizer and PCAP recorder for Dante, AES67, and SMPTE ST 2110 networks. It passively analyzes IGMP and multicast traffic on a mirror/SPAN port or NIC and presents topology, PTP, stream, and event information in a local browser UI.

## Known features

- Maps queriers, hosts, multicast groups, and IGMP Join/Leave relationships.
- Expands IGMPv3 include/exclude Group Records and source lists.
- Monitors querier election, missing queriers, multiple queriers, and VLAN-specific behavior.
- Detects PTPv1/v2 grandmasters, clock intervals, missing Announce traffic, and multiple grandmasters.
- Identifies Dante, AES67, SAP, mDNS, SSDP, sACN, and other multicast protocols.
- Shows multicast senders and warns about multiple senders or stream data without receivers.
- Records lossless PCAP captures with compact headers for audio data-plane packets.
- Exports filtered PCAP captures to CSV.
- Provides live protocol, PTP message, text, and stream filtering.

## Installation

From source on Windows:

```sh
python -m pip install -r requirements.txt
python app.py
```

Packaged Windows builds can be run directly, but Npcap must be installed separately.

The browser UI is served at `http://localhost:8000`. The browser-facing server and WebSocket server listen only on loopback addresses.

## Quick start

Connect the capture NIC to a switch mirror/SPAN port that receives the relevant multicast and IGMP traffic, install Npcap, and run IGMP-FLOW from an elevated terminal or as administrator when required.

The application can be tried without network hardware:

```sh
python scripts/demo_simulator.py
```

## Compatibility

- Dante, AES67, ST 2110, IGMPv1/v2/v3, PTPv1/v2, SAP, mDNS, SSDP, sACN, and IPv4 multicast.
- VLAN-tagged traffic when tags reach the capture interface.
- Windows 10/11 with Npcap and Python 3.12 for source execution.

## Known limitations

- Passive monitoring only: it never sends IGMP Queries or Reports and never joins multicast groups.
- It captures only IPv4 multicast, IGMP, and ARP; unicast traffic is ignored.
- A mirror/SPAN port is required to observe other devices' traffic.
- PTPv1 interval decoding uses a Wireshark-derived offset and has not been verified on real Dante hardware.
- Capture files contain real network identities and addresses and should be reviewed before sharing.

## License

MIT
