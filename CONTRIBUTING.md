# Contributing

Thanks for contributing to `@arcsmiths/vega-local-server`.

## Local Checks

Run the full verification suite before opening a pull request:

```bash
npm ci
npm run build:js
npm test
npm run test:native
```

`npm run test:native` compiles and runs the standalone C++17 server harness with AddressSanitizer and strict UndefinedBehaviorSanitizer (`-fno-sanitize-recover=undefined`). LeakSanitizer is enabled on Linux.

If you have the Amazon Vega SDK installed (`source ~/vega/env`), you can also verify native target compilation with `npm run build`.

## Guidelines

- Keep pull requests focused and add regression tests to `test/native/local_http_server_test.cpp` for C++ behavioral changes.
- Preserve loopback binding, constant-time PIN comparison, strict UTF-8 and duplicate-key JSON checks, and atomic storage durability.
- Keep the autolink key, CMake target, and TurboModule name aligned (`LocalHttpServer`).
