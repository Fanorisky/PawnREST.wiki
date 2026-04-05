# PawnREST Wiki

Official documentation for PawnREST: an open.mp/SA-MP component that provides inbound HTTP routes, outbound HTTP/WebSocket clients, and a node-based JSON API for Pawn scripts.

## Documentation Index

| Page | Scope |
| --- | --- |
| [Getting Started](./Getting-Started.md) | Install, bootstrap, and first working routes |
| [API Reference](./API-Reference.md) | Complete native/constant reference from `PawnREST.inc` |
| [JSON Node Guide](./JSON-Node-Guide.md) | JSON lifecycle, ownership, and composition patterns |
| [Outbound HTTP Guide](./Outbound-HTTP-Guide.md) | Request client setup, callbacks, and failure handling |
| [WebSocket Guide](./WebSocket-Guide.md) | Text/JSON websocket client usage and lifecycle |
| [Callbacks](./Callbacks.md) | Callback signatures and runtime behavior |
| [Use Cases](./Use-Cases.md) | Practical deployment patterns and integration ideas |

## Capability Matrix

| Capability | Supported |
| --- | --- |
| Inbound HTTP file upload routes | ✅ |
| Inbound custom REST endpoints | ✅ |
| Outbound HTTP text/JSON requests | ✅ |
| Outbound file uploads | ✅ |
| Outbound websocket client (text/json) | ✅ |
| Node-based JSON API | ✅ |
| TLS/HTTPS and WSS (build-dependent) | ✅ |
| WebSocket server mode | ❌ |

## API Conventions

1. Public native prefix is `REST_*`.
2. JSON node API uses concise `Json*` and `Respond*` helpers.
3. Outbound HTTP/websocket flows are asynchronous and callback-driven.
4. Route authentication uses `Authorization: Bearer <token>`.
5. Structured error codes use `PAWNREST_ERR_*`.

## Architecture Summary

1. **Inbound layer**: `REST_Start` + `REST_RegisterRoute` / `REST_Route`.
2. **Data layer**: request helpers (`REST_GetRequest*`) + node JSON API (`Json*`).
3. **Outbound layer**: `REST_RequestsClient`, `REST_Request*`, `REST_WebSocket*`.
4. **Integration layer**: callbacks for upload, request, and websocket events.

## Recommended Reading Order

1. [Getting Started](./Getting-Started.md)
2. [API Reference](./API-Reference.md)
3. [JSON Node Guide](./JSON-Node-Guide.md)
4. [Outbound HTTP Guide](./Outbound-HTTP-Guide.md)
5. [WebSocket Guide](./WebSocket-Guide.md)
6. [Callbacks](./Callbacks.md)
7. [Use Cases](./Use-Cases.md)
