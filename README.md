# LOCUTRA

A geography quiz game for learning Chinese administrative divisions.

## Quick Start

Requirements:
- Node.js >= 18
- Modern browser

```bash
npm run build
npm run dev
```
> The current WASM implementation unnecessarily bundles Brotli-compressed data with decompression logic. This adds complexity without tangible benefits, as compression should be handled at the server level. This flawed approach will be removed in future versions.

## License

[GNU AGPL v3.0](LICENSE)
