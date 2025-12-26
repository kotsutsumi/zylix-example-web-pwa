# Web PWA

Progressive Web App with offline support

## Overview

This is an official Zylix example demonstrating Progressive Web App with offline support.

## Requirements

- [Zig](https://ziglang.org/download/) 0.15.0 or later
- [Zylix](https://github.com/kotsutsumi/zylix) core library

## Quick Start

```bash
# Build the project
cd core
zig build

# Run tests
zig build test

# Build for WASM
zig build -Dtarget=wasm32-freestanding
```

## Project Structure

```
web-pwa/
├── README.md           # This file
├── LICENSE             # MIT License
├── core/
│   ├── build.zig       # Build configuration
│   └── src/
│       ├── main.zig    # Entry point
│       └── app.zig     # Application logic
└── platforms/          # Platform-specific shells
```

## Related Examples

See the [Zylix Examples](https://github.com/kotsutsumi?tab=repositories&q=zylix-example) for more.

## License

MIT License - See [LICENSE](LICENSE) for details.
