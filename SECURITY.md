# Security Policy

## Security Boundaries

- **Loopback-only listener:** `LocalHttpServer` binds strictly to `127.0.0.1` with nonblocking sockets, joinable worker threads, at most 8 concurrent requests, a 64 KiB request limit, and a 5-second absolute deadline per request/response.
- **CSPRNG pairing PIN and bridge token:** Each `startServer()` call generates a 128-bit `bridgeToken` and a single-use, 10-minute 6-digit pairing PIN using `/dev/urandom`. PINs are compared in constant time and locked after 10 failures.
- **Strict request and JSON parsing:** Rejects duplicate `Content-Length`, any `Transfer-Encoding`, path traversal or symlink escapes, invalid raw RFC 3629 UTF-8, nesting depth above 16, and duplicate JSON keys at every object depth.
- **Private on-device storage:** Writes to a `0700` directory with `0600` exclusive temp files, `fsync`, atomic rename, and directory `fsync` on write and delete. Values are not encrypted at rest.

## Reporting a Vulnerability

Please report security issues privately through GitHub Security Advisories:

https://github.com/ArcSmiths/vega-local-server/security/advisories/new

Include reproduction steps, affected version or commit, and impact. Do not include personal tokens or credentials in reports or public issues.
