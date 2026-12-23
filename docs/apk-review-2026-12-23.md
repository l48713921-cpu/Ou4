# APK review — 2026-12-23

## Verified contents
- APK size: approximately 2.4 MiB.
- Embedded HTML: approximately 62 KiB.
- Stockfish.js 19 Lite single-thread wrapper: approximately 21 KiB.
- WebAssembly engine: approximately 1.8 MiB.

## Analysis path
- `stockfish()` creates a Worker from `stockfish-19-lite-single.js`, sends UCI initialization, and waits for `uciok` / `readyok`.
- `sfEval()` sends `position fen ...` and `go depth ...`, then parses score and bestmove.
- `analyze()` uses `evalPos()` without its local-engine flag, so move-by-move analysis uses Stockfish.js.
- `evalBar()` passes the local-engine flag to `evalPos()`; this routes to `FE.go()`, the app's in-house JavaScript search, not Stockfish. This makes the live bar inconsistent with the analysis tab.
- The analysis screen has an `ANT` selector with three choices. Its value maps to a depth between 9 and 18.
- The move classification compares win-probability changes using custom thresholds. This should be reworked and tested with known positions, mate scores, and both colors before relying on the labels.
- The opening book is embedded as a limited set of SAN/UCI opening sequences in `BOOK`; it is not a comprehensive opening database.

## Safe next implementation steps
1. Route live evaluation through the same serialized Stockfish UCI worker and keep the score orientation consistent.
2. Use a single fixed/adaptive automatic analysis policy, with cancellation and progress feedback.
3. Calculate mover-relative evaluation loss from the before/after Stockfish scores; handle mate scores explicitly.
4. Validate labels against a test suite of curated positions and games.
5. Replace the small line list with a properly licensed, attributed offline opening database.
6. Rebuild and test on Android 9 / ARM64 and verify offline behavior, icon, signing, and APK installation.

This audit describes the supplied APK only. It does not claim that the requested fixes have been implemented.
