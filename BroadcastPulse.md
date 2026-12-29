# BroadcastPulse

[GitHub repository](https://github.com/Mono-Gen/BroadcastPulse)

BroadcastPulse is a Windows network investigation and probe utility that sends UDP, TCP, ICMP, and DHCP packets from a selected interface and inspects responses. It is intended for network debugging, device stress testing, protocol troubleshooting, and controlled packet experiments.

## Known features

- Sends limited-broadcast, directed-broadcast, and unicast UDP packets.
- Sends persistent TCP connections and unicast TCP traffic.
- Includes DHCP Discover/Request presets with automatic local-MAC insertion.
- Includes an ICMP Echo Request/Ping template.
- Parses received packet data, including structured DHCP lease, server-ID, and MAC fields.
- Keeps synchronized ASCII and hexadecimal payload editors.
- Saves, recalls, and deletes protocol, address, port, and payload presets.
- Tracks sent, received, and error counters during live probing.
- Provides a smart-scroll inspector and a dark-themed interface.

## Installation

From source, install Python 3.12 or later dependencies:

```powershell
pip install -r requirements.txt
python main.py
```

A standalone Windows executable can be built with PyInstaller:

```powershell
python -m PyInstaller --noconsole --onefile --icon=icon.ico --name=BroadcastPulse main.py
```

The repository also includes a packaged Windows release archive.

## Compatibility

- Windows with Python 3.12 or later.
- UDP, TCP, ICMP Echo, DHCP Discover/Request, broadcast, and unicast network traffic.
- Selected Windows network interfaces with the appropriate socket and driver privileges.
- Raw ICMP and low-level network operations may require Administrator privileges.

## Known limitations

- BroadcastPulse sends active packets and should not be used against live production devices or networks without authorization.
- Raw ICMP sending requires elevated privileges.
- Packet behavior depends on Windows network-interface, firewall, routing, and DHCP configuration.
- The repository provides source, documentation, and a release archive rather than a formal package or installer.

## License

MIT
