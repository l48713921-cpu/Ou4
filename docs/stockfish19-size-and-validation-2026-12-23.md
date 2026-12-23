# Stockfish 19 engine and APK verification — 2026-12-23

## Correct engine sizes and selection

The supplied APK contains Stockfish.js 19 Lite, single-threaded:
- `stockfish-19-lite-single.js`: 21,415 bytes in the supplied APK.
- `stockfish-19-lite-single.wasm`: 1,787,571 bytes in the supplied APK.

The upstream Stockfish.js v19 release distinguishes:
- Lite, single-threaded: about 1.7 MB (JS + WASM).
- Full, single-threaded: about 99 MB (JS + WASM).
- Full multi-threaded: about 99 MB and requires cross-origin isolation.

Therefore, a 70 MB file is not the Stockfish.js Lite engine. An Android ARM64 native build is a different executable format and cannot be substituted for a browser WebAssembly worker without native Android integration. The current APK is a WebView app.

## Checks performed on the supplied APK and modified APK

- Original APK contains `assets/index.html`, Stockfish.js 19 Lite JS, and its matching WASM.
- The modified APK contains a changed `assets/index.html`; its Stockfish JS and WASM are unchanged.
- JavaScript syntax check passed for the extracted inline app script and Stockfish worker JS.
- APK archive integrity and JAR signature verification passed for the modified APK. The signing certificate is self-signed.
- Earlier chess move-generation regression test passed for the initial position through perft depth 5 (5,072,212 nodes total), and the small opening book contained no illegal moves in its 41 lines / 393 unique positions.
- WASM structural compilation was previously confirmed with Node WebAssembly.Module.

## Remaining blockers — do not claim these are fixed

- The Stockfish worker was not successfully runtime-tested in Android WebView or a real browser in this environment.
- Android 9 installation and offline launch have not been tested on the user's Galaxy A50.
- The repository does not contain the original Android Gradle/Kotlin/Java project or signing setup. A proper native Android engine integration or reproducible APK build cannot be completed from the compiled APK alone.
- The existing opening book is only 41 hard-coded lines / 393 positions; it is not a comprehensive opening database.
- Move labels are heuristic and have not been calibrated against a large labeled reference PGN set. No defensible global error percentage (including a <=3% claim) is available.
- Mate scores are currently collapsed to +/-10000 centipawn-like values in the app pipeline; exact mate distance display and end-to-end mate tests remain required.
- The live evaluation-bar code was changed to request Stockfish analysis and to show an unavailable marker on failure, but end-to-end UCI score perspective, queue/timeout behavior, and WebView worker behavior still require runtime tests.

## Required next work

1. Obtain the original Android project (Gradle files, app module, WebView bridge, resources, and build/signing configuration).
2. Decide engine target explicitly: Lite WebAssembly (~1.7 MB), Full single-thread WebAssembly (~99 MB), or Android-native ARM64 executable (~68 MB). Do not mix these formats.
3. For this WebView architecture, use a matching Stockfish.js full single-thread WebAssembly distribution if choosing full browser strength; test memory/performance on Android 9 before shipping.
4. Centralize all analysis and evaluation-bar requests through one serialized UCI worker pipeline. Preserve centipawn and mate scores as distinct types, convert perspective consistently, discard stale results, and recover cleanly from timeout/crash.
5. Replace the tiny opening list with a properly licensed, attributed, offline opening database.
6. Build a labeled regression corpus for move annotations, run precision/recall and false-positive tests, and report measured error rates by label.
7. Build, sign, install, and test the APK on Android 9 and verify fully offline operation.

## References

- Stockfish.js v19 release and exact engine artifact sizes: https://github.com/nmrugg/stockfish.js/releases
- Stockfish.js engine variants and threading requirements: https://github.com/nmrugg/stockfish.js
- Stockfish 19 release notes: https://stockfishchess.org/blog/2026/stockfish-19/
