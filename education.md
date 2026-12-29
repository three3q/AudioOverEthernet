# IGMP-FLOW

- **Project:** [Mono-Gen/IGMP-FLOW: Real-time IGMP/multicast visualizer and PCAP recorder for Dante, AES67 and ST 2110 networks](https://github.com/Mono-Gen/IGMP-FLOW)
- **Dedicated page:** [IGMP-FLOW.md](IGMP-FLOW.md)
- **Description:** A real-time IGMP and multicast visualizer and PCAP recorder for Dante, AES67, and ST 2110 networks. It maps queriers, hosts, multicast groups, IGMP joins and leaves, PTP clock health, and multicast stream senders in a local browser UI.
- **License:** MIT for IGMP-FLOW source. Distributed executables bundle GPL-2.0-covered Scapy and therefore must follow the applicable GPL distribution terms.
- **Runtime:** Windows 10/11 with Npcap and administrator rights, or Python 3.12 from source. A browser at localhost is required; the application listens only on loopback.
- **Compatibility:** Passive monitoring of IGMPv1/v2/v3, IPv4 multicast, PTPv1/v2, Dante, AES67, ST 2110, SAP, mDNS, SSDP, sACN, and related multicast traffic on a mirror/SPAN port or normal NIC.
- **Status:** Actively maintained.
- **Technology:** Python, Scapy, WebSockets, HTML/JavaScript, vis-network, PCAP capture, IGMP, PTP, VLAN tags, and CSV export.

# OSC-MCP

- **Project:** [Mono-Gen/OSC-MCP: OSC Model Context Protocol server](https://github.com/Mono-Gen/OSC-MCP)
- **Dedicated page:** [OSC-MCP.md](OSC-MCP.md)
- **Description:** A Go-based MCP server for sending typed OSC messages to applications and devices, dynamically listening on UDP ports, and exposing recent incoming OSC message history to MCP clients.
- **License:** No license is currently declared in the repository metadata or as a visible license file.
- **Runtime:** Go source builds; the server communicates through MCP stdio and is launched through a compatible MCP client configuration.
- **Compatibility:** OSC software and devices over UDP, including VRChat, TouchOSC, Max/MSP, and audio or lighting gear.
- **Status:** Actively maintained.
- **Technology:** Go, MCP stdio JSON-RPC
- **Notable limitations:** 

# SwiftOSC

- **Project:** [orchetect/swift-osc: Open Sound Control toolkit written in Swift](https://github.com/orchetect/swift-osc)
- **Description:** A Swift toolkit for OSC address-pattern matching and dispatch, strongly typed and validated message values, custom OSC types, encoding and decoding, and Swift 6 strict-concurrency support.
- **License:** MIT
- **Runtime:** Available as Swift Package Manager packages for Apple platforms, Linux, and Android. The default network I/O backend uses SwiftNIO; an Apple CocoaAsyncSocket backend is also available.
- **Compatibility:** OSC 1.0 workflows on macOS, iOS, tvOS, visionOS, watchOS, Linux, and Android, with TCP/UDP implementations supplied through modular network I/O extensions.
- **Status:** Actively maintained; the repository is the renamed successor to OSCKit and was renamed in April 2026.
- **Technology:** Swift 6, SwiftNIO, CocoaAsyncSocket, OSC address patterns, OSC value types, custom OSC types, encoding/decoding, and DocC.
- **Notable limitations:** CocoaAsyncSocket network I/O is limited to Apple platforms. WASM support is planned or in progress, and Windows support is currently untested.

# Netgear-Remote

- **Project:** [Mono-Gen/avline-sight: AVLine-Sight](https://github.com/Mono-Gen/avline-sight)
- **Dedicated page:** [Netgear-Remote.md](Netgear-Remote.md)
- **Description:** An unofficial Windows monitoring application for NETGEAR AV Line M4250 switches with SNMP polling and traps, switch health, port and topology views, device discovery, IGMP/multicast diagnostics, configuration baselines, show tracking, and session exports.
- **License:** MIT
- **Runtime:** Portable Windows executable with an embedded browser UI; source builds require Go 1.26.11 or later and Node.js 20 or later.
- **Compatibility:** NETGEAR AV Line M4250 switches and Dante, AES67, NDI, SDVoE, ST 2110, Q-SYS, sACN, and AVB networks.
- **Status:** Actively maintained.
- **Technology:** Go, SNMPv2c, LLDP, DHCP snooping, ARP/FDB, SQLite, WebSockets, a browser UI, and Windows system-tray integration.
- **Notable limitations:** Real M4250 hardware verification is pending, SSH host keys are not pinned, and SNMPv3, external notifications, sFlow, and SNMP SET actions are planned rather than implemented.

# Command-Workbench

- **Project:** [Mono-Gen/Command-Workbench: Windows desktop tool for sending control commands to AV and other network devices over TCP/UDP, with a built-in virtual device](https://github.com/Mono-Gen/Command-Workbench)
- **Description:** A Windows Electron desktop tool that sends TCP/UDP control commands, displays exact text and hex bytes, records and diagnoses replies, and includes a JSON-defined virtual device for protocol practice and testing.
- **License:** MIT
- **Runtime:** Portable Windows executable for Windows; source development requires Node.js, Electron, and npm.
- **Compatibility:** TCP and UDP control workflows for AV and network devices. Includes CR/LF and raw hex notation, saved commands, repeat sending, a transparent recording relay, UDP guides, and sample virtual-device definitions.
- **Status:** Early version 0.3.0.
- **Technology:** Electron, Chromium, JavaScript/Node.js, TCP, UDP, hex/text command notation, JSON device definitions, and traffic recording.
- **Notable limitations:** IPv6 and UDP broadcast/multicast are unsupported. UDP broadcast/multicast and UDP draft-definition generation are not planned or are absent in this early release. Real-device commands can change settings and should not be used on live service equipment.

# DanteToExcel

- **Project:** [Mono-Gen/DanteToExcel: Dante Preset XML to Excel converter](https://github.com/Mono-Gen/DanteToExcel)
- **Description:** A cross-platform Go utility that converts Audinate Dante Controller XML preset exports into Excel `.xlsx` workbooks, including network, clock, patch-matrix, and AES67 flow information.
- **License:** MIT is declared in the README, but no license file is currently visible in the repository.
- **Runtime:** Prebuilt Windows and macOS executables are provided; source is Go.
- **Compatibility:** Audinate Dante Controller preset XML on Windows 11 and macOS
- **Status:** Actively maintained.
- **Technology:** Go, PTP v2, DSCP, Dante network settings, patch matrices, TX flows, and AES67 multicast analysis.
- **Notable limitations:** The project converts Dante preset exports rather than live Dante Controller state, and output detail depends on fields present in the source XML.

# LatencyMeasurement

- **Project:** [Mono-Gen/g2g-sync-tester: G2G Sync Tester](https://github.com/Mono-Gen/g2g-sync-tester)
- **Dedicated page:** [LatencyMeasurement.md](LatencyMeasurement.md)
- **Description:** A Windows glass-to-glass latency test-pattern generator for digital signage and distributed video systems. It displays synchronized millisecond clock and frame-counter patterns plus periodic screen flashes and an audio marker for comparing delay across decoder/display paths.
- **License:** No license is currently declared in the repository metadata or as a visible license file.
- **Runtime:** Portable Windows GUI executable; source builds require Go 1.25 or later and a PowerShell build script.
- **Compatibility:** Windows digital-signage and distributed-video workflows. Supports detected display refresh rates and the Windows default audio output.
- **Status:** Early version 0.1.0.
- **Technology:** Go, Ebiten, a wall-clock millisecond display, refresh-rate-derived frame counting, fullscreen flash patterns, and an audio click marker.
- **Notable limitations:** Not an automatic measurement or logging tool. Windows-only borderless fullscreen may include desktop-compositor delay, and variable-refresh displays, separate GPU/audio pipelines, and dropped frames can affect interpretation.

# Preplay

- **Project:** [Mono-Gen/Preplay: High-Precision Network Packet Replayer](https://github.com/Mono-Gen/Preplay)
- **Description:** A CGO-free command-line PCAP/PCAPNG replayer that injects original L2 Ethernet frames back onto a physical network while preserving MAC and IP addresses. It provides streaming memory use, microsecond timing, dry-run and step modes, pause/resume controls, MAC rewriting, VLAN warnings, and host-traffic filtering.
- **License:** No license is currently declared in the repository metadata or as a visible license file.
- **Runtime:** Windows and Linux source builds using Go with CGO disabled. Windows replay requires administrator privileges and Npcap or WinPcap.
- **Compatibility:** PCAP/PCAPNG packet replay for network testing, AV protocols, TCP/UDP traffic, VLAN-tagged frames, and multicast captures. Linux uses raw `AF_PACKET` sockets; Windows uses dynamically loaded Wpcap interfaces.
- **Status:** Actively maintained; the repository's latest initialization commit identifies Preplay v1.1.0.
- **Technology:** Pure Go, streaming PCAP/PCAPNG readers, raw L2 sockets or Wpcap, microsecond timing, process priority boosting, and interactive replay controls.
- **Notable limitations:** Raw replay can create TCP reset, VLAN stripping, checksum, switch snooping, or multicast-path side effects. It does not automatically join IGMP groups, and captures or replay settings should be used only in controlled test networks.

# BroadcastPulse

- **Project:** [Mono-Gen/BroadcastPulse: Windows UDP/TCP/ICMP network probe and packet inspector](https://github.com/Mono-Gen/BroadcastPulse)
- **Dedicated page:** [BroadcastPulse.md](BroadcastPulse.md)
- **Description:** A Windows network investigation and stress-testing tool that sends broadcast, unicast, TCP, UDP, ICMP, and DHCP probe packets from selected interfaces and provides synchronized ASCII/HEX editing and structured response inspection.
- **License:** MIT License is declared in the repository README.
- **Runtime:** Windows source runs with Python 3.12 or later and the listed Python dependencies; a standalone executable can be built with PyInstaller.
- **Compatibility:** UDP broadcast/unicast, persistent TCP, ICMP Echo, DHCP Discover/Request, ASCII/HEX payload editing, saved presets, and live sent/received/error counters.
- **Status:** Actively maintained; the repository includes release v1.1.0.
- **Technology:** Python, CustomTkinter, psutil, netaddr, UDP/TCP sockets, ICMP, DHCP templates, and PyInstaller packaging.
- **Notable limitations:** Raw ICMP and other low-level operations may require Administrator privileges. Broadcasting or stress testing should be limited to authorized and controlled networks.

# mtool

- **Project:** [Mono-Gen/mtool: High-Performance Multicast Testing and Analysis Tool](https://github.com/Mono-Gen/mtool)
- **Dedicated page:** [mtool.md](mtool.md)
- **Description:** A Windows multicast diagnostic tool for sending, receiving, observing, and logging IPv4 multicast traffic. It measures throughput, loss, relative latency, jitter, DSCP, IGMP joins/leaves, and capture drops through a browser dashboard.
- **License:** Copyright 2026 Mono-Gen. All rights reserved.
- **Runtime:** Windows C# source build using the .NET Framework 4.0 compiler; requires Npcap in WinPcap-compatible mode and Administrator privileges.
- **Compatibility:** IGMPv2 ASM and IGMPv3 SSM, IPv4 multicast, UDP payload testing, DSCP control, CSV export, and passive observe mode.
- **Status:** Actively maintained.
- **Technology:** C#, Npcap/WinPcap, raw UDP multicast, IGMPv2/v3, DSCP, HTML/JavaScript browser dashboard, and CSV reporting.
- **Notable limitations:** Relative latency is not absolute one-way delay, observe mode excludes VLAN-tagged and IPv6 traffic, and active multicast or source-IP spoofing should be restricted to controlled test networks.

# Signal-Sketch

- **Project:** [Mono-Gen/Signal-Sketch](https://github.com/Mono-Gen/Signal-Sketch)
- **Dedicated page:** [Signal-Sketch.md](Signal-Sketch.md)
- **Description:** A browser-based diagram editor for audio, video, control, and network system diagrams. It creates device/port layouts, routed signal connections, cable lists, legends, multiple pages, and proposal-ready SVG/PNG exports.
- **License:** MIT for Signal-Sketch. The bundled maxGraph component is Apache License 2.0.
- **Runtime:** Runs from a single generated HTML file in Edge or Chrome; no server or installation is needed for end users. Node.js is required only for building or development.
- **Compatibility:** Suitable for documenting AES67, Dante, ST 2110, control LAN, SDI, USB, HDMI, and mixed audio/video/network system designs. Supports JSON, SVG, PNG, and CSV import/export workflows.
- **Status:** Working prototype, being evaluated with first users.
- **Technology:** HTML, JavaScript, TypeScript, maxGraph, Node.js, SVG/PNG export, CSV import/export, and browser-only storage.
- **Notable limitations:** Direct PowerPoint PPTX export is not available. PNG is recommended for embedded device images because SVG image rendering in PowerPoint has not been verified.

# statusbar-core

- **Project:** [PADL/statusbar-core: PADL fork of statusbar core](https://github.com/PADL/statusbar-core)
- **Description:** A foundational C++23 utility library for low-latency audio and networking systems, including error handling, zero-copy buffers, IEEE and networking primitives, state machines, inter-thread communication, real-time scheduling, and terminal UI modules.
- **License:** MIT
- **Runtime:** Linux or macOS with a Clang and libc++ C++23 toolchain, CMake 3.31 or newer, and Ninja.
- **Compatibility:** Standalone C++23 builds and low-latency IEEE 802, IP, TSN, packet capture, networking, scheduling, and inter-thread utility workflows.
- **Status:** Release 1.3.0.
- **Technology:** C++23, Clang, libc++, CMake, Ninja, CTest, zero-copy buffers, PCAP, polling socket I/O, lock-free structures, state machines, and real-time scheduling.
- **Upstream:** [codeberg.org/statusbar/core](https://codeberg.org/statusbar/core)
- **Notable limitations:** GCC is not currently tested; the documented build requires the bundled Clang plus libc++ toolchain.

# ferroca

- **Project:** [PADL/ferroca: Device-side AES70 (OCA) library in Rust](https://github.com/PADL/ferroca)
- **Description:** The device-side AES70 (OCA) library for embedded Linux and microcontrollers, with async property handlers, standard generated classes and datatypes, controller discovery, subscriptions, searches, blocks, and transport support.
- **License:** MIT
- **Runtime:** Rust source builds; Tokio is used for TCP, UDP, and Unix socket examples and transports. The `no_std` plus `alloc` core targets embedded and microcontroller environments.
- **Compatibility:** AES70-2 2024 device implementations over TCP, UDP, and Unix sockets, with mDNS discovery as `_oca._tcp` and embedded-I/O transport hooks. Includes Milan and AES67 modules and examples for Zephyr.
- **Status:** Early work; the API is expected to change.
- **Technology:** Rust, AES70/OCA, Tokio, `no_std` with `alloc`, mDNS, TCP, UDP, Unix sockets, Milan, AES67, and Zephyr.
- **Notable limitations:** Every unsupported method currently returns `NotImplemented` unless handled by the device. No TLS or WebSocket transport is implemented, and controller identity is limited to network or Unix socket context.

# SwiftOCA

- **Project:** [PADL/SwiftOCA: Swift AES70/OCA client/server](https://github.com/PADL/SwiftOCA)
- **Description:** A pure Swift implementation of AES70/OCA for controlling and hosting professional audio devices, with controller, device-server, SwiftUI, XMI model import/export, and discovery components.
- **License:** Apache License 2.0
- **Runtime:** Swift package libraries run on macOS, iOS, Linux, and Windows. Apple platforms and Windows use FlyingFox or FlyingSocks; Linux uses IORingSwift.
- **Compatibility:** AES70 TCP, UDP, WebSocket, Unix-domain, and Mach-port transports, subject to platform support. Supports DNS-SD/Bonjour discovery, OCP.1, OCP.2 JSON control, TLS PSK and X.509, and SwiftUI device views.
- **Status:** Actively maintained.
- **Technology:** Swift, AES70/OCA, OCP.1, OCP.2, SwiftUI, async sequences, DNS-SD/Bonjour, TCP, UDP, WebSockets, Unix sockets, Mach ports, TLS, and XMI.
- **Notable limitations:** WebSocket client transport is Apple-platform-only, UDP is unavailable on Windows, Unix-domain sockets are unavailable on Windows, and Mach ports are macOS-only and unavailable to sandboxed or App Store-targeted Apple builds.
