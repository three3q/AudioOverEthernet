# Netgear-Remote

[GitHub repository](https://github.com/Mono-Gen/avline-sight)

Netgear-Remote is the documentation name used by this repository for AVLine-Sight, a Windows monitoring application for AV-over-IP networks built with NETGEAR AV Line M4250 switches. It combines SNMP polling, trap monitoring, switch health, port and topology views, and AV-specific checks in a portable executable with a built-in browser UI.

> **Unofficial:** AVLine-Sight is an independent project and is not affiliated with, endorsed by, or supported by NETGEAR.

## Known features

- Displays switch racks and individual port status in diagram or list views.
- Monitors CPU, memory, temperature, fans, PSUs, reboot state, and clock skew.
- Receives SNMPv2c traps for link, LLDP, PoE, hardware, STP, IP conflict, and CPU events.
- Tracks IGMP querier state, multicast groups by port, IGMP/EEE/PAUSE behavior, DSCP trust, MTU mismatches, UDLD, SFP DOM, PoE faults, STP/MSTP, and DHCP anomalies.
- Shows devices discovered through LLDP, DHCP snooping, ARP, FDB and OUI vendor data.
- Compares detected port configuration changes and saved baselines.
- Supports setup, rehearsal, and show operating phases with a pre-show checklist and post-show CSV report.
- Exposes details, topology, and Telnet/SSH terminal views in an optional expert display.
- Saves monitoring data locally, exports CSV/JSON, records incident markers, and replays exported sessions offline.

## Installation

The project is distributed as a Windows executable:

```powershell
.\avline-sight.exe --open
```

Double-clicking the executable starts the built-in web UI and a system-tray monitor. The default UI address is `http://127.0.0.1:8080`.

To build from source, the project requires Go 1.26.11 or later and Node.js 20 or later:

```powershell
pwsh scripts/build.ps1 -Version 0.5.0
```

The build produces `bin/avline-sight.exe`.

## Configuration

- Monitoring data is stored under `./data/` next to the executable by default.
- Switch profiles and SNMP communities are managed in the Settings UI or through a JSON configuration file.
- SNMP polling intervals default to 3 seconds for Fast, 12 seconds for Medium, and 45 seconds for Slow.
- SNMP traps listen on UDP 162 by default and can be moved with `--trap`.
- The Web UI can be exposed to other PCs with `--listen 0.0.0.0:8080`.
- SNMP dumps can be loaded with `--snmp-dump` to inspect virtual switches without live hardware.

## Compatibility

- NETGEAR AV Line M4250 switches.
- Dante, AES67, NDI, SDVoE, ST 2110, Q-SYS, sACN, and AVB workflows.
- SNMPv2c polling and trap reception on Windows.
- Offline replay and monitoring exports for recorded switch sessions.

## Known limitations

- Hardware verification on a real M4250 is pending in the upstream project.
- Vendor-specific SFP DOM scaling and other hardware values may need validation against real switches.
- SSH host keys are not pinned.
- SNMPv3, external notifications, sFlow, and SNMP SET actions are planned for a later release.
- The project does not currently cover every OUI vendor dictionary entry.

## License

MIT License.
