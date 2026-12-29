# mtool

[GitHub repository](https://github.com/Mono-Gen/mtool)

Windows multicast diagnostic and testing tool for sending, receiving, observing, and logging IP multicast traffic. 

It uses Npcap and a browser-based dashboard to measure throughput, packet quality, relative latency, jitter, DSCP tagging, IGMP behavior, and capture drops.

## Known features

- Transmits multicast UDP traffic with configurable group, port, source, bandwidth, DSCP, TTL, and packet size.
- Receives multicast traffic and tracks throughput, loss, duplicates, reordering, relative latency, jitter, and capture drops.
- Supports IGMPv2 ASM and IGMPv3 SSM modes.
- Dynamically sends IGMP joins and leaves when active parameters change.
- Can forge IGMP membership reports and spoof a source IP for SSM testing.
- Provides passive observe mode that lists multicast traffic reaching the selected NIC without transmitting.
- Detects IGMP queries and actual DSCP tagging, TTL, IP fragmentation, VLAN and service conditions.
- Exposes live charts and controls through a local browser dashboard.
- Logs timestamped events and 1-second statistics to CSV.
- Allows interactive settings changes through console hotkeys.

## Installation

Compile from source with the .NET Framework 4.0 C# compiler:

```powershell
%SystemRoot%\Microsoft.NET\Framework\v4.0.30319\csc.exe /nologo /target:exe /out:bin\mtool.exe src\mtool.cs src\MToolCore.cs src\AppState.cs src\NetworkEngine.cs src\WebDashboard.cs
```

Requirements:

- Windows 10 or 11.
- Npcap installed in WinPcap API-compatible mode.
- Administrator privileges for raw socket operations.

Run `mtool.exe` as Administrator, select a NIC, and open the dashboard URL reported by the application.

## Usage

`mtool` supports send, receive, and observe modes. Common command-line options include:

```text
-m send|recv|observe
-i <interface IP>
-g <multicast group>
-p <UDP port>
-s <source IP>
-v <2|3>
-q <DSCP 0-63>
-b <bandwidth Mbps>
-t <TTL>
-sz <packet size>
-w <web UI port>
```

The interactive console hotkeys can change the group, source, port, IGMP version, DSCP, bandwidth, packet size, and TTL while the process is running.

## Compatibility

- IPv4 multicast groups in `224.0.0.0` through `239.255.255.255`.
- IGMPv2 ASM and IGMPv3 SSM operation.
- UDP multicast payloads with sizes from 21 to 1472 bytes.
- Standard Ethernet MTU environments and Npcap-backed Windows NIC capture.
- CSV export and a browser dashboard.

## Known limitations

- Relative latency is a delay above a recent minimum, not an absolute one-way delay between PCs.
- The sender and receiver use independent PC clocks, and clock drift can affect relative-latency estimates.
- Borderless or other Windows networking behavior can introduce capture and scheduling effects.
- Observe mode only shows traffic forwarded to the selected NIC; VLAN-tagged frames and IPv6 multicast are not listed.
- IGMP report-suppression and source-list filtering from IGMPv3 queries are not implemented.
- Capture drops are tool-side misses and must be distinguished from actual network loss.
- Source-IP spoofing and multicast sending require use in controlled test networks.
- Closing the process abruptly does not guarantee an IGMP Leave will be sent.

## License

Copyright 2026 Mono-Gen. All rights reserved.
