# SS-TMK — Demonstration Transport-Security Monitoring Gateway

[English](README.en.md) | [Русский](README.md)

**Published documentation:** https://ekatmoz88-alt.github.io/ss-tmk-specification/

## Project scope

This repository contains a demonstration gateway model for registering events from sample transport-security devices and returning a list of known sensor identifiers. The current server implementation is `mcp_server.py`.

This documentation describes the code in this repository. It does not establish a production deployment, connected physical sensors, a real database, or integration with an operational transport facility.

## Components

- `mcp_server.py` — MCP server processing JSON-RPC 2.0 messages over standard input/output.
- `sc_tmk_gateway.md` — tool contract and observed server behavior.
- `index.html` — demonstration web panel. Its test button creates a local browser log entry; it does not call `mcp_server.py`.

## MCP interface

The server handles these JSON-RPC methods:

| Method | Purpose |
|---|---|
| `initialize` | Returns protocol version, capabilities, and server information. |
| `tools/list` | Returns the available tool definitions. |
| `tools/call` | Calls a tool specified by `params.name`. |

### Available tools

| Tool | Input | Implemented behavior |
|---|---|---|
| `GetKnownCoords` | No required arguments | Returns five entries from the `KNOWN_COORDS` constant. |
| `AddEvent` | `sensor_id: string` | Validates the identifier and returns text containing the current local time. |
| `ParseDesignXML` | `xml_content: string` | Parses XML and extracts root attributes `name`, `id`, and the text of child element `createdBy`. |

**Important:** `AddEvent` does not persist an event to a database or forward it to another system. `ParseDesignXML` extracts only the listed metadata; linking sensors to database tables is not implemented.

## Protocol and transport

The server uses JSON-RPC 2.0 messages over `stdin/stdout`. The code does not implement an HTTP server, TCP listener, SOAP endpoint, WSDL contract, or port `9988`. These technologies and settings therefore do not describe the current `mcp_server.py` implementation.

## Evidence boundaries

- **Confirmed by code:** three MCP tools, five sample identifiers, `sensor_id` validation, text response generation, and extraction of three XML metadata values.
- **Not implemented:** persistent event storage, physical sensor polling, forwarding data to an upper-level system, threat-strategy processing, and Oracle integration.
- **Not established:** production operation or connection to a real facility.

## Source scope

The supplied `важно.pdf` describes railway signalling and automation systems (СЦБ), including technical diagnostics and monitoring. This is a different subject area from the transport-security monitoring of facilities described by this repository. Its contents are therefore not treated as the SS-TMK API contract or evidence of SS-TMK features and integrations.

## Documentation

- [SS-TMK MCP gateway and tool contract](./sc_tmk_gateway.md)

## Tags

`ss-tmk` · `transport-security` · `mcp` · `json-rpc` · `xml`
