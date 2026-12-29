# statusbar-avb

[GitHub repository](https://github.com/PADL/statusbar-avb)

[statusbar-avb](https://github.com/PADL/statusbar-avb) is PADL's fork of the
upstream [statusbar-avb project](https://codeberg.org/statusbar/avb). It is a
C++23 implementation of AVB/TSN protocols for professional audio and
time-sensitive networking.

## Known features

- IEEE 1722 AVTP audio transport, including AAF, AM824, CRF, ACF, AEF, and
  encapsulated stream support.
- IEEE 1722.1 ATDECC discovery, control, connection management, descriptors,
  and an interactive controller.
- IEEE 802.1AS gPTP messages, slave and session state machines, Linux clock
  integration, and an NTP-SHM bridge.
- IEEE 802.1Q MSRP and MVRP stream reservation and VLAN registration.
- An integrated nanoAVB entity stack and turnkey stereo or AM824 AVB entities.
- Experimental AVTP control-plane authentication and key exchange.
- gPTP-timestamped UDP, one-way latency measurement, STUN, and AVB/AVTP-aware
  packet capture and frame dumping.
- AVTP capture, replay, decode, retransmission, WAV conversion, and real-time
  latency test tools.

## Tools

The project includes ATDECC controllers and monitors, Linux gPTP tools,
AVTP capture and replay utilities, AVB audio endpoints, gPTP-timestamped UDP
tools, one-way latency measurement tools, STUN client/server tools, and
Wireshark Lua dissectors for IEEE 1722 and IEEE 1722.1.

## Building

This package depends on `statusbar-core`, `statusbar-crypto`, and
`statusbar-audio`. The statusbar packages should be checked out beside each
other and built in dependency order:

```text
statusbar-core -> statusbar-crypto -> statusbar-audio -> statusbar-avb
```

The documented build uses the bundled Clang and libc++ C++23 toolchain:

```sh
./local-build.sh
ctest --test-dir build
```

Building with CMake also requires CMake 3.31 or newer and Ninja.

## Compatibility

- IEEE 1722 AVTP audio and control transport.
- IEEE 1722.1 ATDECC discovery, connection management, and AECP/AEM.
- IEEE 802.1AS gPTP time synchronization.
- IEEE 802.1Q MSRP/MVRP reservation and VLAN registration.
- Linux AVB endpoint and gPTP slave workflows.
- PCAP and PCAPNG capture, replay, decode, and packet dumping.

## Known limitations

- The documented build requires the sibling `statusbar-core`,
  `statusbar-crypto`, and `statusbar-audio` projects.
- GCC is not currently tested; the bundled Clang with libc++ toolchain is
  mandatory.
- The AVTP crypto extension is experimental.
- The project is primarily targeted at C++ developers and Linux AVB/gPTP
  implementations.

## License

MIT
