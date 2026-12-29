# PTPv2 Health Analyzer

[GitHub repository](https://github.com/Gemini2350/ptpv2-health-analyzer)

**Lua plugin for Wireshark tools menu** and tshark that analyzes PTPv2 traffic captured in PCAP or PCAPNG files. It focuses on delay-response timing, master behavior, announced priorities, message rates, and clock-state changes.

## Known features

- Matches Delay_Req messages to Delay_Resp messages, including Pdelay variants.
- Lists unanswered requests with sequence number, frame number, and capture time.
- Reports delay-response timing.
- Detects multiple Sync senders in one PTP domain.
- Detects Sync traffic without matching Announce traffic.
- Detects multiple grandmaster identities claimed in a domain.
- Provides a per-domain Announce overview with grandmaster identity, priorities, clock class, and accuracy.
- Tracks grandmaster failover and clock-state changes over the capture.
- Compares observed Sync and Announce rates with announced intervals.
- Reports sequence gaps, duplicates, and two-step Sync messages missing Follow_Up.
- Supports PTP over UDP and PTP over Ethernet.

## Compatibility

- PTPv2 on UDP transport and Ethernet transport.
- AES67, Dante, ST 2110, IPMX, broadcast, and media-network captures using PTPv2.

## Known limitations

- Missing packets, mirrored traffic, filtering, or capture points may cause unanswered-request or sequence-gap findings.

## License

MIT.
