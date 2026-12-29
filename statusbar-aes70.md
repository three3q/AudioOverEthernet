# statusbar-aes70

[GitHub repository](https://github.com/PADL/statusbar-aes70)

[statusbar-aes70](https://github.com/PADL/statusbar-aes70) provides AES70
OCP.1 wire encoding and AES70 data types for the
[statusbar](statusbar.md) stack. It depends on `statusbar-core`.

This is not a full AES70 implementation. It does not provide an object model,
device or controller implementation, subscription manager, keep-alive handling,
or OCP.1 transport.

## Known features

- AES70-3 OCP.1 values, including integers, floats, booleans, counted strings,
  blobs, lists, maps, intervals, records, tuples, and pairs.
- Encoders and decoders over statusbar buffer builders.
- PDU framing and parsing or serialization of Command, Response, and
  Notification2 messages.
- AES70-2 connection-management data types and AES70-21 AES67 endpoint
  adaptation data.
- UUID support using RFC 9562 text and octet forms, name-based version 5 UUIDs,
  and SHA-1.

## Modules

- `ocp1`
- `oca`
- `uuid`

## Building

This package depends on `statusbar-core` and uses the statusbar C++23 build
toolchain.

## Compatibility

- Programs that implement their own OCP.1 channel or private control socket.
- AES70-2 and AES70-21 data structures, including connection management and
  AES67 endpoint adaptation values.
- UUID generation and stable ID derivation.

## Known limitations

- No object model or complete AES70 protocol stack is included.
- No device or controller implementation, subscriptions, keep-alives, or
  transport are provided.
- The project is marked as early development.

## License

MIT
