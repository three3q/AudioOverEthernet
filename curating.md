# Curation Guidelines

This repository collects free and open-source implementations and tools related to AES67, Dante, ST 2110, NMOS, PTP, and other technologies used to work with professional audio and media-over-IP devices.

## What to include

- Free and openly usable implementations
- Tools for configuration, monitoring, analysis, diagnostics, and development
- Hardware, firmware, protocol, and software documentation
- Community resources that provide practical and reproducible help
- Projects that support AES67 or Dante devices and workflows

## Entry format

Each entry should include:

- A link to the project or resource
- A short description
- Its license or availability information
- Any notable compatibility requirements

## Quality standards

Prefer maintained, well-documented, and legally redistributable resources. Include a brief note when a project is experimental, outdated, device-specific, or has restricted availability.

# NMOS Crosspoint

- **Project:** [3dmedium/nmos_crosspoint](https://github.com/3dmedium/nmos_crosspoint)
- **Description:** An orchestration and crosspoint tool for NMOS and ST 2110 media networks. It discovers NMOS devices and flows, connects senders to receivers, reconnects flows when settings change, manages multicast addresses, and includes device abstraction and Companion integration.
    - Crosspoint matrix via IS-05, with autotake or stage and TAKE
    - Details live from the IS-04 registry: formats, bitrates, ST 2022-7 legs and SDP
    - BCP-008 health per sender and receiver: link, transmission, sync and essence status with counters
    - Rename devices, senders and receivers: as an alias in the controller, or on the device via IS-13
    - Multicast address management
    - Receiver capabilities (BCP-004-01) show compatible senders
    - MXL flows (BCP-007-03) are shown and connected alongside ST 2110 and AES67.
    - PTP indication shows locked to the right GM
    - Audio monitor: listen to any audio sender in the browser
    - Virtual senders bring devices without NMOS into the matrix with their SDP
    - Registry discovery via unicast DNS-SD, mDNS or a static address
    - Supported NMOS specifications: IS-04, IS-05, IS-12, IS-13, BCP-004-01, BCP-007-03 and BCP-008.
- **License:** MIT
- **Runtime:** Docker Compose
- **Registry requirement:** A working NMOS registry is required. The project has been tested with `nmos-cpp`.
- **Status:** Actively maintained
- **Technology:** TypeScript, Svelte, Node.js, Docker, NMOS, and ST 2110.
- **Notable limitations:** Authentication configuration is currently required for unauthenticated setups, and the project does not yet intelligently map NMOS network legs or subnets.

# nmos-cpp-registry

- **Project:** [Gemini2350/nmos-cpp-registry](https://github.com/Gemini2350/nmos-cpp-registry)
- **Description:** A Dockerized AMWA NMOS registry built from the latest Sony `nmos-cpp`, with the `nmos-js` browser UI included. It provides IS-04 registration/query services, IS-05 connection management support, IS-07 MQTT event transport, IS-12 model browsing, BCP-008 status monitoring, persistent System API state, and DNS-SD discovery.
- **License:** Apache License 2.0
- **Runtime:** Docker with host networking is required for mDNS/DNS-SD discovery. A prebuilt image can be started with `docker run`, or the project can be run with Docker Compose.
- **Ports:** 8010 for the IS-04 APIs and browser UI, 8011 for the Query API WebSocket, 1883 for MQTT, and UDP 5353 for mDNS/DNS-SD.
- **Compatibility:** Designed for NMOS, ST 2110, AES67, and AMWA workflows. It can serve as a registry for NMOS Crosspoint and NMOS-capable network devices.
- **Status:** Actively maintained; the repository's Docker image and UI components are updated through automated builds.
- **Technology:** Docker, Ubuntu 24.04, Sony `nmos-cpp`, Sony `nmos-js`, Conan 2, CMake, Mosquitto, NMOS IS-04/IS-05/IS-07/IS-12, DNS-SD, and MQTT.
- **Notable limitations:** Host networking is needed for LAN discovery; custom configuration requires mounting or overriding `registry.json`; and the first source build may be slow because dependencies are compiled locally.

# IGMP Test Tool

- **Project:** [Gemini2350/igmp-test-tool](https://github.com/Gemini2350/igmp-test-tool)
- **Description:** Joins multicast groups on the interface you choose: ASM, or SSM (IGMPv3)
A cross-platform Python tool that joins, detects received UDP traffic and bitrate, analyzes IGMP queriers(IP, version, interval), maintains a local multicast library, and can rejoin automatically if an interface recovers.
- **License:** MIT
- **Runtime:** Uses the Python standard library only. Run with `python3 igmp_join_gui.py` or `python3 igmp_join_tool.py`; a browser-based variant is available at `http://127.0.0.1:8688`. Prebuilt Windows and macOS releases are also provided.
- **Compatibility:** Useful for multicast and Dante/AES67/ST 2110 network diagnostics. The tool recognizes Dante multicast traffic on UDP port 4321 and ST 2110/AES67 traffic on common RTP port 5004.
- **Status:** Actively maintained. Releases are built automatically by GitHub Actions.
- **Technology:** Python, Tkinter, an optional browser GUI, IGMPv2/v3, and UDP multicast packet statistics.
- **Notable limitations:** Querier IP/MAC and exact UDP port detection require elevated privileges on some platforms. The Windows executable is unsigned and may trigger SmartScreen or antivirus warnings; macOS builds may require signing/notarization until maintainer signing secrets are configured.

# Legacy2NMOS

- **Project:** [Gemini2350/Legacy2NMOS](https://github.com/Gemini2350/Legacy2NMOS)
- **Dedicated page:** [Legacy2NMOS.md](Legacy2NMOS.md)
- **Description:** Bridges Dante/AES67 devices and AMWA NMOS. It registers Dante transmit flows as NMOS senders and Dante receive channels as NMOS receivers, translates IS-05 patches into Dante control commands, discovers SAP-announced AES67 streams, and exposes an NMOS browser UI.
- **License:** No license is currently declared in the repository metadata or as a visible license file.
- **Compatibility:** Intended for Dante/AES67/ST 2110-30 workflows and NMOS. It includes explicit Dante device discovery and control features.
- **Status:** Actively maintained; Docker and desktop builds are available.

# AES67eleven

- **Project:** [Gemini2350/aes67eleven](https://github.com/Gemini2350/aes67eleven)
- **Dedicated page:** [aes67eleven.md](aes67eleven.md)
- **Description:** An AES67 virtual audio device for macOS and a headless Linux/Docker gateway. It provides a PTP-disciplined 64-channel Core Audio device, NMOS control, ST 2022-7 redundancy, SAP discovery/announcements, and a web interface for streams and monitoring.
- **License:** MIT
- **Compatibility:** Relevant to AES67, Dante in AES67 mode, ST 2110-30, NMOS, PTP, and ST 2022-7 networks.
- **Status:** Actively maintained; macOS installers and amd64/arm64 Docker images are provided.

# AES67 Stream Monitor

- **Project:** [Gemini2350/aes67-monitor](https://github.com/Gemini2350/aes67-monitor)
- **Dedicated page:** [aes67-monitor.md](aes67-monitor.md)
- **Description:** A cross-platform Electron/Vue desktop monitor for discovering and listening to AES67, RAVENNA, and ST 2110-30 streams. It discovers SAP announcements, accepts raw SDP, filters and sorts streams, and supports selective mono or stereo channel listening.
- **License:** MIT
- **Runtime:** macOS, Windows, and Linux binaries are available from the upstream project. Binaries are unsigned. Building from source requires Node.js and npm.
- **Compatibility:** Supports L16/L24 PCM streams with channel counts and packet times constrained by format and soundcard capabilities. It has been tested with AES67 Dante hardware and ST 2110-30/RAVENNA-compatible software and devices.
- **Status:** The repository is an active fork of the upstream project.
- **Technology:** Electron, Vue, Audify, SAP, SDP, RTP, and Audio-over-IP.
- **Notable limitations:** Binaries are unsigned, and SAP discovery, playback, channel count, sample rate, and packet time depend on network discovery and soundcard support.

# DVS PTPv2 Unlock

- **Project:** [Gemini2350/dvs-ptpv2-unlock](https://github.com/Gemini2350/dvs-ptpv2-unlock)
- **Description:** shortcut to enable PTPv2 in Dante Virtual Soundcard.
 Runs on macOS and Windows, It replaces the DVS `ptp` executable with a wrapper that forwards existing arguments and adds the undocumented `-y2=-2` and mirrored `-m2=` options, then restarts the PTP service.
- **Runtime:** Prebuilt macOS and Windows packages are provided. macOS requires first-launch approval for an unsigned app and may require a terminal quarantine override; Windows requires an administrator/UAC prompt. Source builds use C and platform-specific launchers.
- **Status:** Actively maintained, some test included.
- **Technology:** C wrapper, macOS AppleScript/Make/build scripts, Windows PowerShell/CMD, and Dante Virtual Soundcard PTP tooling.
- **Notable limitations:** rather hackish since DVS does not allow control or API. modifies config file.

# ST 2110 / AES67 PCAP Stream Viewer

- **Project:** [Gemini2350/ST2110-AES67-Stream-Viewer](https://github.com/Gemini2350/ST2110-AES67-Stream-Viewer)
- **Dedicated page:** [ST2110-AES67-Stream-Viewer.md](ST2110-AES67-Stream-Viewer.md)
- **Description:** A macOS, Windows, and Linux GUI for extracting and analyzing AES67/ST 2110 audio and video streams from PCAP and PCAPNG captures. It provides playback, frame previews, WAV/PNG/.jxs exports, packet-loss and jitter analysis, and PTP offset comparison.
- **License:** MIT
- **Compatibility:** Relevant to AES67, ST 2110-20/-22/-30/-31, IPMX, PTP, RTP, PCAP, and Dante/Audinate captures.
- **Status:** Actively maintained; automated builds and releases are produced for macOS and Windows.

# AoIP-Scope

- **Project:** [Mono-Gen/AoIP-Scope](https://github.com/Mono-Gen/AoIP-Scope)
- **Dedicated page:** [AoIP-Scope.md](AoIP-Scope.md)
- **Description:** A command-line network analyzer for offline and live capture analysis of AES67, Dante, ST 2110-30/-31, and Milan-AVB streams. It checks PTP and gPTP clock health, packet loss, duplicates, DSCP, packet rates, bandwidth, and audio anomalies, and can extract streams to WAV.
- **License:** MIT
- **Runtime:** Python from source with a precompiled Windows executable available in releases. Offline analysis does not require a capture driver; live capture on Windows requires Npcap and administrator privileges.
- **Compatibility:** Supports PCAP/PCAPNG analysis for RTP audio and Milan IEEE 1722 AAF streams, PTP over UDP, Milan gPTP/IEEE 802.1AS, AES67, Dante, ST 2110-30/-31, SAP/SDP discovery, and Dante device discovery through mDNS.
- **Status:** Actively maintained
- **Technology:** Python, Scapy, Rich, Npcap/libpcap capture, RTP/AVTP, PTP/gPTP, JSON reporting, and WAV extraction.
- **Notable limitations:** Live capture is platform and privilege dependent, and Windows live capture requires Npcap and elevated rights.

# Open1722

- **Project:** [COVESA/Open1722: Open-source IEEE 1722 implementation](https://github.com/COVESA/Open1722)
- **Dedicated page:** [Open1722.md](Open1722.md)
- **Description:** A C implementation of IEEE 1722 AVTP/ACF for streaming audio and video, transporting CAN and LIN bus messages, and enabling remote access to peripheral bus systems.
- **License:** BSD 3-Clause
- **Runtime:** CMake 3.20 or newer, CMocka for unit tests, and a Linux build environment. Zephyr examples and an AArch64 cross-compilation toolchain are also provided.
- **Compatibility:** IEEE 1722-2025 AVTP formats, AAF, CRF, CVF, RVF, and AVTP Control Formats for CAN, CAN XL, FlexRay, LIN, MOST, GPC, sensors, byte buses, I2C, and custom COVESA VSS transport.
- **Status:** Actively maintained; the repository is a fork of AVNU/libavtp.
- **Technology:** C, CMake, AVTP, IEEE 1722 ACF, CAN, CAN XL, LIN, FlexRay, automotive Ethernet, Zephyr, Linux, and raw or UDP packet construction.
- **Notable limitations:** The core implementation and most examples are currently tested and targeted primarily for Linux. Zephyr support is provided mainly through selected CAN examples.

# Multicast-Bridge

- **Project:** [Mono-Gen/Multicast-Bridge](https://github.com/Mono-Gen/Multicast-Bridge)
- **Dedicated page:** [Multicast-Bridge.md](Multicast-Bridge.md)
- **Description:** A Go UDP multicast tunneling and forwarding tool that sends multicast streams across networks over encrypted, reliable unicast connections and recreates them as multicast at the destination.
- **License:** No license is currently declared in the repository metadata or as a visible license file.
- **Runtime:** Go source builds or precompiled binaries for Windows, Linux, and macOS. Configuration is provided through YAML or command-line arguments.
- **Compatibility:** Suitable for UDP multicast audio/video workflows, including AES67 and other RTP-based networks. It supports AES-GCM encryption, challenge-response authentication, Reed-Solomon FEC, and IGMP multicast joins.
- **Status:** Actively maintained.
- **Technology:** Go, UDP, AES-GCM, PBKDF2, Reed-Solomon FEC, YAML, IGMP, Windows, Linux, and macOS.
- **Notable limitations:** Sender and receiver clocks must be synchronized with reliable NTP for key derivation and challenge-response authentication. Configuration files may contain plaintext passphrases and must not be committed publicly.

# IGMP-FLOW

- **Project:** [Mono-Gen/IGMP-FLOW](https://github.com/Mono-Gen/IGMP-FLOW)
- **Dedicated page:** [IGMP-FLOW.md](IGMP-FLOW.md)
- **Description:** A real-time IGMP and multicast visualizer and PCAP recorder for Dante, AES67, and ST 2110 networks. It maps queriers, hosts, multicast groups, IGMP joins and leaves, PTP clock health, and multicast stream senders in a local browser.
- **License:** MIT
- **Runtime:** Windows 11 with Npcap and administrator rights, or Python 3.12 from source. 
- **Compatibility:** Passive monitoring of IGMPv1/v2/v3, IPv4 multicast, PTPv1/v2, Dante, AES67, ST 2110, SAP, mDNS, SSDP, sACN, and related multicast traffic on a mirror/SPAN port or normal NIC.
- **Status:** Actively maintained.
- **Technology:** Python, Scapy, vis-network, IGMP, PTP, VLAN tags
- **Notable limitations:** It is passive and does not join multicast groups or send IGMP queries. It captures only IPv4 multicast, IGMP, and ARP

# OSC-MCP

- **Project:** [Mono-Gen/OSC-MCP](https://github.com/Mono-Gen/OSC-MCP)
- **Dedicated page:** [OSC-MCP.md](OSC-MCP.md)
- **Description:** A Go-based Model Context Protocol server for sending typed OSC 1.0 messages, starting UDP listeners, and querying recently received OSC messages.
- **License:** No license is currently declared in the repository metadata or as a visible license file.
- **Runtime:** Compile from source with Go; configure a compatible MCP client to launch the server over stdin/stdout.
- **Compatibility:** OSC applications and devices over UDP, including VRChat, TouchOSC, Max/MSP, audio and lighting controllers. Sending is restricted to the local PC and LAN/private addresses by default.
- **Status:** Actively maintained.
- **Technology:** MCP stdio JSON-RPC
- **Notable limitations:** External and multicast destinations require the `OSC_ALLOW_EXTERNAL=true` environment setting.

# Netgear-Remote

- **Project:** [Mono-Gen/avline-sight](https://github.com/Mono-Gen/avline-sight)
- **Dedicated page:** [Netgear-Remote.md](Netgear-Remote.md)
- **Description:** A Windows AV-over-IP monitor for NETGEAR AV Line M4250 switches. It provides SNMP polling and trap monitoring, port and topology views, device discovery, switch health, IGMP/multicast checks, VLAN and configuration-change alerts, show-phase tracking, and CSV/JSON exports.
- **License:** MIT
- **Runtime:** Portable Windows executable with a built-in browser UI; source builds require Go 1.26.11 or later and Node.js 20 or later.
- **Compatibility:** Designed for NETGEAR AV Line M4250 switches and Dante, AES67, NDI, SDVoE, ST 2110, Q-SYS, sACN, and AVB networks.
- **Status:** Actively maintained.
- **Technology:** Go, gosnmp, SQLite, WebSockets, SNMPv2c, LLDP, DHCP snooping, ARP/FDB, a browser UI, and Windows system-tray integration.
- **Notable limitations:** The project is unofficial, real M4250 hardware verification is pending, and SNMPv3, external notifications, sFlow, and SNMP SET actions are not yet implemented.

# LatencyMeasurement

- **Project:** [Mono-Gen/g2g-sync-tester](https://github.com/Mono-Gen/g2g-sync-tester)
- **Dedicated page:** [LatencyMeasurement.md](LatencyMeasurement.md)
- **Description:** A Windows glass-to-glass latency test-pattern generator for digital signage and distributed video systems. It shows a millisecond clock, refresh-aware frame counter, periodic full-screen flash, and audio marker for visual and audible comparison across decoder/display paths.
- **License:** No license is currently declared in the repository metadata or as a visible license file.
- **Runtime:** Portable Windows executable; source builds require Go 1.25 or later and the included PowerShell build script.
- **Compatibility:** Windows distributed-video and digital-signage workflows with optional audio output through the Windows default device.
- **Status:** Early version 0.1.0.
- **Technology:** Go, Ebiten, wall-clock timing, refresh-rate-derived frame counting, fullscreen patterns, and audio markers.
- **Notable limitations:** It does not perform automatic camera-based measurement or logging. It is Windows-only and cannot remove or independently measure desktop-compositor, GPU, audio-pipeline, or variable-refresh-delay effects.

# BroadcastPulse

- **Project:** [Mono-Gen/BroadcastPulse](https://github.com/Mono-Gen/BroadcastPulse)
- **Dedicated page:** [BroadcastPulse.md](BroadcastPulse.md)
- **Description:** A Windows network probe and packet inspector that sends UDP/TCP/ICMP/DHCP traffic from selected interfaces and displays structured incoming data. It supports broadcast and unicast UDP, persistent TCP, DHCP presets, ICMP Echo, synchronized HEX/ASCII payload editing, and saved presets.
- **License:** MIT License is declared in the repository README.
- **Runtime:** Python 3.12 or later for source execution; dependencies include CustomTkinter, psutil, and netaddr. A standalone executable can be built with PyInstaller.
- **Compatibility:** Windows network debugging and stress testing with UDP broadcast/unicast, TCP, ICMP, DHCP, and live packet counters.
- **Status:** Actively maintained; release v1.1.0 is included.
- **Technology:** Python, CustomTkinter, psutil, netaddr, UDP/TCP sockets, ICMP, DHCP, and PyInstaller.
- **Notable limitations:** Raw ICMP or other low-level operations may require Administrator privileges, and active probes should be used only on authorized networks.

# mtool

- **Project:** [Mono-Gen/mtool](https://github.com/Mono-Gen/mtool)
- **Dedicated page:** [mtool.md](mtool.md)
- **Description:** A Windows multicast diagnostic and testing tool that sends, receives, observes, and logs IPv4 multicast traffic. It provides throughput, loss, relative-latency, jitter, DSCP, IGMP, capture-drop, and passive observation views through a browser dashboard.
- **License:** Copyright 2026 Mono-Gen. All rights reserved.
- **Runtime:** Windows C# source build with the .NET Framework 4.0 compiler; Npcap in WinPcap-compatible mode and Administrator privileges are required.
- **Compatibility:** IGMPv2 ASM, IGMPv3 SSM, IPv4 multicast, UDP payload testing, DSCP, CSV logging, and passive NIC observation.
- **Status:** Actively maintained.
- **Technology:** C#, Npcap/WinPcap, UDP multicast, IGMP, DSCP, browser dashboard, and CSV reporting.
- **Notable limitations:** Relative latency is not absolute one-way delay, observe mode excludes VLAN-tagged and IPv6 traffic, and multicast/source spoofing should remain in controlled test environments.

# PTPMonitor

- **Project:** [Mono-Gen/PTPMonitor](https://github.com/Mono-Gen/PTPMonitor)
- **Dedicated page:** [PTPMonitor.md](PTPMonitor.md)
- **Description:** A PTPv1/v2 monitoring and diagnostic tool with a real-time browser dashboard, BMC/grandmaster analysis, topology and alert monitoring, and offline PCAP/PCAPNG analysis.
- **License:** No license is currently declared in the repository metadata or as a visible license file.
- **Runtime:** Windows executable with configuration through `config.ini`. It can monitor live multicast traffic or replay a PCAP/PCAPNG capture.
- **Compatibility:** Relevant to AES67, Dante PTPv1, SMPTE ST 2059-2, and PTPv2 networks using E2E or P2P delay mechanisms.
- **Status:** Actively maintained.
- **Technology:** C#/.NET executable, UDP multicast capture, PTPv1/PTPv2 parsing, a local browser dashboard, Prometheus metrics, JSON/CSV export, and PCAP/PCAPNG replay.
- **Notable limitations:** Live monitoring is focused on Windows; real-network validation is not complete for every documented PTPv1 or PTPv2 condition.

# NMOS Federation

- **Project:** [Gemini2350/nmos-federation](https://github.com/Gemini2350/nmos-federation)
- **Description:** A Docker gateway that exchanges individual signals between separate ST 2110/NMOS domains. It creates virtual NMOS receivers and senders, copies resources between registries, rewrites SDP addresses, and can configure multicast NAT on Arista EOS switches through eAPI.
- **License:** MIT
- **Runtime:** Docker with host networking and a web interface on port 8080. NMOS node/connection listeners use port 8081, with one listener per configured domain IP. Configuration and state persist in `./config`.
- **Compatibility:** Designed for ST 2110, AES67, AMWA NMOS, IS-04/IS-05/IS-08/IS-12/IS-13, BCP-008, and multicast NAT workflows.
- **Status:** Actively maintained. Mock-switch federation and offline tests are reported as working; real Arista EOS eAPI multicast-NAT operation is explicitly not yet proven.
- **Technology:** Docker, TypeScript, Vue, NMOS, DNS-SD, ST 2110 SDP, and Arista EOS eAPI.
- **Notable limitations:** Multicast NAT still needs hardware verification, discovery is limited in scope to DNS-SD, and only immediate IS-05 activation is currently implemented.

# Dante Control Dissector

- **Project:** [Gemini2350/dante-control-dissector](https://github.com/Gemini2350/dante-control-dissector)
- **Dedicated page:** [dante-control-dissector.md](dante-control-dissector.md)
- **Description:** A Lua dissector for Wireshark and tshark that makes Dante device-control traffic readable. It decodes ARC traffic on UDP 4440 and ConMon traffic on UDP 8700, 8702, and 8708 into named commands and fields.
- **License:** MIT
- **Compatibility:** Intended for analyzing Dante/AES67 control traffic and AV-over-IP captures.
- **Status:** Actively maintained. The protocol implementation is based on packet captures and is explicitly incomplete and unofficial.
- **Technology:** Lua, Wireshark/tshark dissector APIs, Dante ARC, and ConMon.
- **Notable limitations:** The project is not officially documented or supported by Audinate; firmware changes may alter the protocol, and fields that are not proven are marked with a question mark or left undecoded.

# PTPv2 Health Analyzer

- **Project:** [Gemini2350/ptpv2-health-analyzer](https://github.com/Gemini2350/ptpv2-health-analyzer)
- **Dedicated page:** [ptpv2-health-analyzer.md](ptpv2-health-analyzer.md)
- **Web page:** [MoIP Tools - PTPv2 Health Analyzer](https://gemini2350.github.io/moip-tools/tool.html?t=ptpv2-health-analyzer)
- **Description:** A Wireshark Lua plugin and tshark tool for analyzing PTPv2 health from packet captures. It matches delay requests and responses, detects rogue or duplicate masters, tracks Announce and grandmaster state, and reports message-rate, sequence, and two-step Sync anomalies.
- **License:** MIT
- **Runtime:** Runs in Wireshark or tshark on captures containing PTPv2 over UDP or Ethernet.
- **Compatibility:** Relevant to AES67, Dante, ST 2110, IPMX, broadcast, and media-over-IP networks that use PTPv2.
- **Status:** Actively maintained.
- **Technology:** Lua, Wireshark/tshark dissector APIs, PTPv2, and PCAP/PCAPNG analysis.
- **Notable limitations:** Findings depend on capture completeness and placement. Missing packets or filtered traffic can create false indicators of unanswered requests or sequence gaps.

# Impairment Control GUI

- **Project:** [Gemini2350/impairment-gui](https://github.com/Gemini2350/impairment-gui)
- **Dedicated page:** [impairment-gui.md](impairment-gui.md)
- **Description:** A Dockerized web GUI for impairing two ST 2110 network legs during failover testing. It controls multicast packet loss on Arista switch ports, routes each leg through a p-cap impairment device for jitter, shuts down a PTP grandmaster port, and can switch a Philips Hue smart plug.
- **License:** No license is currently declared in the repository metadata or as a visible license file.
- **Runtime:** Docker Compose serves the web GUI on port 9080. It can also run directly with Flask for testing.
- **Compatibility:** Designed for ST 2110 failover testing with Arista EOS eAPI switch controls, p-cap impairment hardware, PTP grandmaster ports, and a local Philips Hue bridge.
- **Status:** Actively maintained.
- **Technology:** Python, Flask, Docker, Arista EOS eAPI, p-cap impairment API, VLAN switching, PTP port control, and the Philips Hue local API.
- **Notable limitations:** It changes live switch ports and PTP availability, and requires compatible Arista and p-cap hardware for the corresponding tests. Hue pairing and local bridge access are also required for power-plug control.

# st2110-vcard

- **Project:** [Gemini2350/st2110-vcard](https://github.com/Gemini2350/st2110-vcard)
- **Dedicated page:** [st2110-vcard.md](st2110-vcard.md)
- **Description:** A virtual SMPTE ST 2110 video and audio card for Linux on Intel Media Transport Library hardware. It supports PTP-paced file playout, live stream preview, recording, NMOS IS-04/IS-05 control, REST, and a web interface.
- **License:** GPL-2.0-or-later
- **Runtime:** Linux on Intel Meteor Lake, using Intel Media Transport Library and DPDK. It can run in a software-loopback test mode or with a full MTL/PF hardware configuration.
- **Compatibility:** Designed for ST 2110-20 video and ST 2110-30 audio with PTP and NMOS.
- **Status:** Actively maintained; the repository includes Docker-based media/NMOS test procedures and standalone Linux setup documentation.
- **Technology:** Linux, Intel Media Transport Library, DPDK, ST 2110-20/-30, PTP, NMOS IS-04/IS-05, REST, and a web UI.
- **Notable limitations:** Requires Intel MTL support and suitable networking hardware for full operation. Simple mode does not provide ST 2110-21 narrow pacing.

# AES67/SRT Bridge

- **Project:** [Gemini2350/aes67-srt-bridge](https://github.com/Gemini2350/aes67-srt-bridge)
- **Dedicated page:** [aes67-srt-bridge.md](aes67-srt-bridge.md)
- **Description:** A Docker bridge that carries AES67/ST 2110-30 streams over SRT and exposes both ends as NMOS resources. Virtual receivers accept IS-05 patches and virtual senders publish rewritten SDP to remote NMOS registries.
- **License:** MIT
- **Runtime:** Linux Docker with host networking and a web interface on port 8095. Configuration persists in `./data/config.json`.
- **Compatibility:** Designed for AES67/ST 2110-30, SRT, AMWA NMOS IS-04/IS-05, IS-12/BCP-008, IS-13, and PTP workflows.
- **Status:** Actively maintained; the repository reports conformance testing with AMWA NMOS suites and provides lab test results.
- **Technology:** Docker, SRT, `srt-live-transmit`, AES67 RTP, NMOS, DNS-SD, mDNS, IS-12/BCP-008, and IS-13.
- **Notable limitations:** Docker host networking is required. RTP restamping needs a PTP-disciplined receive host, and pass-through timestamps require both sites to share PTP time. Only the first SDP media section is handled.

# CCC 2026 Presentation
https://ftp.fau.de/cdn.media.ccc.de/congress/2026/webm-hd/40c3-2824-eng-deu-pol-Model_Citizens_on_the_Wire_Teaching_Audinates_Dante_to_Speak_Open_webm-hd.webm

Author: Oliver.Ettlin@simplexity.ch

