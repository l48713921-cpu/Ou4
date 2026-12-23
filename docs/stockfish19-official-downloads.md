# Stockfish 19 downloads for the Chess Offline project

**Important: Lite is not the 70 MB build.** The upstream Stockfish.js v19.0.2 release publishes these browser/WebAssembly variants:

| Variant | Approximate size (JS + WASM) | Suitable for |
|---|---:|---|
| Lite, single-threaded | 1.7 MB | Smaller WebView/offline package |
| Full, single-threaded | 94 MB | Stronger browser engine; no cross-origin isolation required |
| Full, multi-threaded | 94 MB | Browser deployment with cross-origin isolation configured |

The official release assets are:

## Lite single-threaded (the requested Lite version)
- [stockfish-19-lite-single.js](https://github.com/nmrugg/stockfish.js/releases/download/v19.0.2/stockfish-19-lite-single.js)
- [stockfish-19-lite-single.wasm](https://github.com/nmrugg/stockfish.js/releases/download/v19.0.2/stockfish-19-lite-single.wasm)

## Full single-threaded (not Lite; approximately 94 MB)
- [stockfish-19-single.js](https://github.com/nmrugg/stockfish.js/releases/download/v19.0.2/stockfish-19-single.js)
- [stockfish-19-single.wasm](https://github.com/nmrugg/stockfish.js/releases/download/v19.0.2/stockfish-19-single.wasm)

The full multi-threaded browser build requires cross-origin isolation headers. For a WebView/offline Android app, the single-threaded build is the simpler candidate, but it must be tested for memory use and speed on the target device.

**Do not rename a Full engine as Lite or replace only one of the JS/WASM pair.** The JavaScript loader and WASM binary must come from the same upstream release and variant.

The supplied APK currently contains the Lite single-threaded pair (about 1.8 MB WASM plus its JS loader), not a 70 MB engine. The full official Stockfish.js v19 single-threaded WASM artifact is about 99 MB (about 94 MiB), not 70 MB.

Source: [upstream Stockfish.js README](https://github.com/nmrugg/stockfish.js) and [v19.0.2 release assets](https://github.com/nmrugg/stockfish.js/releases/tag/v19.0.2).
