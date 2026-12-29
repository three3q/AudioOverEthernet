# OSC-MCP

[GitHub repository](https://github.com/Mono-Gen/OSC-MCP)

OSC-MCP is a Go-based Model Context Protocol server that lets AI agents monitor and control Open Sound Control (OSC) applications and devices over UDP. It exposes typed OSC message sending, dynamic UDP listeners, and recent-message resources over MCP stdio.

## Known features

- Sends OSC 1.0 messages with `int`, `float`, `string`, and `bool` values.
- Starts and stops UDP listeners on dynamically selected local ports.
- Keeps up to 100 recent incoming OSC messages per listener port.
- Exposes received messages through `osc://messages/{port}/recent` resources.
- Uses only the Go standard library and writes logs and errors to stderr.
- Protects JSON-RPC stdio communication and limits requests and nested OSC bundles.

## Installation

Compile the server from source with Go:

```sh
go build -o osc-mcp main.go
```

For a Windows binary:

```powershell
$env:GOOS="windows"
$env:GOARCH="amd64"
go build -o osc-mcp.exe main.go
```

Then configure an MCP client to launch the compiled executable. The server communicates over stdin/stdout, while operational logs are written to stderr.

## Network restrictions

By default, `send_osc` can target this PC, private/LAN addresses, link-local addresses, and `255.255.255.255`. Internet, multicast, and other destinations are blocked unless `OSC_ALLOW_EXTERNAL=true` is set in the MCP server environment.

OSC listeners are bound to local UDP ports. Tools and resources should be used only with trusted OSC peers and devices.

## Compatibility

- OSC 1.0-compatible applications and devices.
- VRChat, TouchOSC, Max/MSP, audio and lighting controllers, and other UDP OSC targets.
- MCP clients that support stdio servers, including Claude Desktop-compatible MCP configuration.
- Go 1.21 or newer when compiling from source.

## Known limitations

- Network-reachable devices and applications are required for useful sending or receiving.
- External and multicast destinations are disabled by default.
- Prebuilt binaries are not documented in the repository; source compilation is the primary installation method.

## License

No license is currently declared in the repository metadata or as a visible license file.
