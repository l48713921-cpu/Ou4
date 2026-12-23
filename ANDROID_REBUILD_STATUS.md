# Chess Offline — Android rebuild work

This branch contains the five ECO source tables from `lichess-org/chess-openings`:
`data/openings/a.tsv` through `e.tsv`.

- Upstream: https://github.com/lichess-org/chess-openings
- License: CC0-1.0 (see upstream COPYING.txt)
- The tables are opening reference data, not a complete archive of every chess game ever played.
- They are source data only; the app still needs a validated importer that maps SAN to legal UCI moves and produces a compact offline opening book.

## Rebuild status

This is **not yet a complete Android Studio project or installable APK**. The supplied ZIP contained only the compiled APK (byte-identical to the separately supplied APK), not the original Android Studio project. The APK embeds a WebView HTML app and Stockfish 19 Lite single-thread WASM assets.

Before a release:
1. Restore the exact HTML source and worker/WASM assets from the supplied APK into the Android app assets.
2. Integrate and validate the opening data importer, including SAN parsing, transpositions, promotion/castling, duplicate weighting, and legal-move tests.
3. Fix and test Stockfish UCI serialization, timeout/error recovery, FEN halfmove/fullmove fields, score perspective, and stale-result handling.
4. Build debug and release APKs with Android SDK/Gradle.
5. Run chess-position regression tests and benchmark 65 full moves on representative low-end Android devices. The one-minute target is a benchmark goal, not a guaranteed result.
6. Verify offline operation, install/launch, app icon, and APK signing on Android 9 and newer.

No claim is made that the requested 65-move/60-second benchmark or 99% move-label accuracy has passed.
