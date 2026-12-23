# Implementation update — 2026-12-23

## Changes committed on this branch

Branch: `fix/stockfish-live-eval-auto-analysis`

- Added `assets/index.html`, extracted from the user-supplied `Chess-Offline.apk`.
- Changed the live evaluation bar to call the bundled Stockfish UCI worker (`sfEval`) rather than the in-house `FE.go` search.
- The live bar uses depth 10 to reduce wait time; automatic full-game analysis now requests depth 16.
- Removed the three-option analysis-depth selector and the `ANT` setting. The analysis screen now presents one automatic mode.
- Kept the live bar's displayed score in White's point of view.
- Hardened Stockfish worker startup: startup timeout and worker errors terminate/reset the failed worker so a later attempt can retry.
- Improved UCI score handling: retain the deepest reported score, parse centipawn and mate scores, bound requested depth, and stop/reset a worker that does not finish after the analysis timeout.
- Added MultiPV=2 analysis so the move-labeling logic can compare the engine's first and second candidate lines.
- Exceptional-move labels are only considered when both candidate lines have scores reported at the same depth; this avoids treating a missing/shallower second line as a reliable comparison.
- Corrected the checkmated side-to-move score mapping.
- Changed the live bar to leave the evaluation unavailable when Stockfish fails, rather than displaying a misleading zero.

## Validation performed

- The earlier extraction audit confirmed that the supplied APK contains `assets/index.html`, `stockfish-19-lite-single.js`, and `stockfish-19-lite-single.wasm`.
- The earlier source extraction passed `node --check` before the latest worker lifecycle, MultiPV, and score-parsing edits.
- The earlier audit verified that the analysis selector's `ANT` references were removed.
- The latest edits have been committed to this branch, but have **not** yet been run in an Android WebView or validated against a live Stockfish worker. A fresh syntax check and functional regression tests are still required.

## Not yet completed — do not treat this as a finished APK

- This repository still does not contain the original Android Gradle/Kotlin project or signing configuration.
- The Stockfish JS/WASM binaries are present in the supplied APK, but have not yet been committed as separate repository files. The relative worker URL therefore still needs to be verified in the final packaging layout.
- The built-in opening book remains a small hard-coded set of lines; a comprehensive offline book with a verified compatible license and attribution still needs to be added.
- Move-quality labels still need a validated mover-relative centipawn-loss implementation, explicit handling of forced mates and mate transitions, and a curated regression test suite. MultiPV comparison improves the evidence available to labels but does not certify their accuracy.
- Request cancellation, stale analysis handling, and concurrent UI updates need further testing.
- The Android APK has not been rebuilt, installed, or tested on Android 9 / ARM64.

This is an incremental source-level repair, not a claim that every requested feature is complete or that a replacement APK is ready. Absolute 100% chess-analysis accuracy cannot be guaranteed; the goal is measurable correctness through engine-backed tests and regression coverage.
