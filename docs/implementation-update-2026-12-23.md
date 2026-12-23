# Implementation update — 2026-12-23

## Changes committed on this branch

Branch: `fix/stockfish-live-eval-auto-analysis`

- Added `assets/index.html`, extracted from the user-supplied `Chess-Offline.apk`.
- Changed the live evaluation bar to call the bundled Stockfish UCI worker (`sfEval`) rather than the in-house `FE.go` search.
- The live bar uses a lower depth (10) to reduce wait time; full-game analysis uses depth 14.
- Removed the three-option analysis-depth selector and the `ANT` setting. The analysis screen now presents one automatic mode.
- Kept the score conversion to White's point of view in the live evaluation bar.

## Validation performed

- Extracted the APK from the supplied ZIP and verified that it contains `assets/index.html`, `stockfish-19-lite-single.js`, and `stockfish-19-lite-single.wasm`.
- Extracted the inline JavaScript and ran `node --check`; syntax check passed.
- Verified that the patched HTML has no remaining `ANT` references.

## Not yet completed — do not treat this as a finished APK

- This repository still does not contain the original Android Gradle/Kotlin project or signing configuration.
- The Stockfish JS/WASM binaries are present in the supplied APK, but have not yet been committed as separate repository files.
- The built-in opening book remains a small hard-coded set of lines; a comprehensive offline book with a verified compatible license and attribution still needs to be added.
- Move-quality labels still need a validated mover-relative centipawn-loss implementation, explicit mate-score handling, and a curated regression test suite.
- The Android APK has not been rebuilt, installed, or tested on Android 9 / ARM64.

This is a source-level first fix, not a claim that every requested feature is complete or that a replacement APK is ready.