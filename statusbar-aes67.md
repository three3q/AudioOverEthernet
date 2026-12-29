# statusbar-aes67

[GitHub repository](https://github.com/PADL/statusbar-aes67)

[statusbar-aes67](https://github.com/PADL/statusbar-aes67) is a C++23 package
in the [statusbar](statusbar.md) stack. It provides the media clock, RTP, SDP,
SAP, RTCP, and stream I/O foundations used by AES67 and AVB bridges.

## Known features

- PTP-to-media-clock conversion, RTP timestamp handling, and media clock
  estimation.
- RFC 3550 RTP headers, sequence validation, RTP frames, RTCP sender/receiver
  reports, SDES, BYE, and IPMX information blocks.
- RFC 8866 SDP parsing and serialization for AES67 audio, PTP clock references,
  source filters, RTCP, ST 2110-30 channel order, and IPMX format fields.
- RFC 2974 SAP announcements and discovery on the AES67 SAP multicast group.
- AES67 sender and receiver state with SSRC and sequence validation, PTP sample
  indexes, staggerable packet timing, and generated SDP.
- UDP transport using `recvmmsg`/`sendmmsg` and experimental AF_XDP transport.
- RTCP sessions with sender reports, receiver reports, BYE, statistics, and
  round-trip calculations.

## Modules

- `mediaclock`
- `rtp`
- `sdp`
- `sap`
- `aes67`

## Building

This package depends on `statusbar-core`. It is early development and uses a
C++23 toolchain.

## Compatibility

- AES67 and AVB audio network workflows.
- RTP/RTCP, SDP, SAP, PTP media clocks, RFC 7273 clock references, and ST
  2110-30 or IPMX-related SDP fields.
- UDP transport and AF_XDP stream I/O.

## Known limitations

- The project is marked as early development.
- API and implementation coverage may change.
- AF_XDP support and real-network interoperability require additional
  validation.

## License

MIT
