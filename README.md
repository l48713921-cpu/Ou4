# Chess Offline — project notes

This repository is the working home for the Chess Offline Android app.

## Current uploaded APK audit

The supplied `Chess-Offline.apk` was inspected on 2026-12-23. Its archive contains:

- `assets/index.html` — the Persian chess app UI and application logic.
- `assets/stockfish-19-lite-single.js` and `assets/stockfish-19-lite-single.wasm` — Stockfish.js 19 Lite single-thread WebAssembly engine files.
- `res/drawable/chess_icon.xml` — the current compiled launcher icon resource.

Important findings:

1. The full-game analysis path calls the bundled Stockfish 19 WebAssembly worker.
2. The live evaluation bar currently calls the app's internal JavaScript evaluator instead of Stockfish. It should be changed to use the same Stockfish worker, with the score converted to White's point of view.
3. The analysis screen currently exposes three depth presets (quick, accurate, and very accurate/slow). The requested design is a single automatic analysis mode without these presets.
4. Move labels (brilliant, excellent, best, good, inaccuracy, mistake, blunder, and book) are heuristic labels. They need validation against centipawn loss and mate transitions; they should not be presented as identical to Chess.com's proprietary classification.
5. The built-in opening book is a small collection of hard-coded opening lines, not a comprehensive offline opening database. A real licensed opening-book dataset and its attribution/source must be added before claiming broad opening-book coverage.

## Requested target

- Offline analysis powered by Stockfish.
- One automatic analysis mode (no quick/strong/very-strong/slow selector).
- Consistent evaluation bar and move-by-move annotations.
- Better knight-and-king launcher identity; see `assets/chess-knight-king-icon.svg`.
- A properly sourced offline opening book, with clear attribution.
- Android 9 compatibility and a rebuilt, installable APK.

## Build status / blocker

The current input is a compiled APK, not the original Android project. It does not include the Gradle project, Kotlin/Java wrapper source, Android resources in editable source form, or the signing configuration. A rebuilt APK cannot be truthfully produced and tested from the APK alone in this environment. The original project source (preferably a ZIP containing the Gradle files and app module) and, if the existing signing identity must be preserved, its signing setup are needed for a safe rebuild.

The current APK binary has **not** been replaced or represented as a finished upgraded build. This repository currently contains the audit and icon concept only.

## Stockfish

The bundled Stockfish.js files are already inside the supplied APK. The separate Android ARM64 archive is a native Android executable and is not a drop-in replacement for the WebAssembly worker; integrating it requires native Android process/JNI or service code. See the official Stockfish documentation:
- https://official-stockfish.github.io/docs/stockfish-wiki/Download-and-usage.html
- https://official-stockfish.github.io/docs/stockfish-wiki/Compiling-from-source.html

Stockfish is GPL-3.0-or-later. If binaries or modified engine code are redistributed, include the corresponding license notices and comply with the source-code obligations.
