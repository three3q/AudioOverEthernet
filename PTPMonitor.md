# PTPMonitor

[GitHub repository](https://github.com/Mono-Gen/PTPMonitor)

PTPMonitor is a Windows PTP monitoring and diagnostic application for PTPv1/v2 networks. It provides a real-time browser dashboard and can replay packet captures through the same analysis engine.

## Known features

- Monitors PTPv1 and PTPv2 devices and clock roles.
- Displays grandmaster, priority, clock class, delay mechanism, topology, and timing information.
- Analyzes BMC/grandmaster behavior and multiple-grandmaster conflicts.
- Detects GM mismatch, mixed E2E/P2P mechanisms, Announce timeout, and interval mismatch events.
- Tracks event start/end times and grandmaster changes.
- Shows live devices, alerts, text logs, and PTP status in a browser dashboard.
- Provides Prometheus `/metrics` output.
- Exports dashboard events and data as JSON or CSV.
- Supports offline PCAP and PCAPNG replay with a capture-time virtual clock.
- Restricts live monitoring to selected network interfaces and supports unattended startup options.

## Installation

Run the packaged `PTPMonitor.exe` with a `config.ini` in the working directory or alongside the executable:

```text
PTPMonitor.exe
```

To analyze a packet capture:

```text
PTPMonitor.exe --pcap capture.pcapng
```

Additional command-line options include interface selection, web port selection, read-only binding, and capture summaries.

## Compatibility

- PTPv1/Dante, PTPv2, AES67, and SMPTE ST 2059-2.
- E2E and P2P delay mechanisms.
- Ethernet, VLAN-tagged Ethernet, raw IP, and raw IPv4 packet capture inputs.
- Windows live monitoring and offline capture analysis.

## Known limitations

- Live monitoring behavior is Windows-focused.
- Some PTPv1, profile, and real-network conditions have not been verified on all hardware.
- Read-only remote dashboard access is not authenticated; it should only be bound locally or to explicitly trusted network locations.
- PCAP support is bounded to the formats and packet structures documented by the project.

## License

No license is currently declared in the repository metadata or in a visible license file.
