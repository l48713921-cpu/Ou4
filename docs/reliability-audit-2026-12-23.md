# Chess Offline — reliability audit (2026-12-23)

## Scope and evidence

This audit is based on the uploaded APK and the repository contents available on this date. The repository currently contains a README, an icon asset, and this audit; it does not contain the editable Android/Gradle project or the app's actual `assets/index.html` and Stockfish binaries.

## Findings from the APK review

- The APK contains a Stockfish 19 Lite WebAssembly worker.
- Full-game analysis invokes the Stockfish worker.
- The live evaluation bar was found to call the internal JavaScript evaluator instead of the Stockfish worker.
- The opening book is a small hard-coded set of lines, not a broad, sourced opening database.
- Move labels are heuristic thresholds and have not been calibrated against a validated reference corpus.
- The original Gradle/Android source project and signing setup are not present in the supplied APK.

## Tests actually completed

- JavaScript syntax check on an extracted HTML copy: passed.
- Initial-position move-generation perft: depth 1 = 20, depth 2 = 400, depth 3 = 8,902, depth 4 = 197,281, depth 5 = 4,865,609. All matched expected values.
- Existing opening-line legality scan: 41 lines, 559 plies, 393 unique positions, zero illegal moves found in those lines.

These tests do not establish complete chess-rules correctness, Stockfish runtime correctness, Android compatibility, or move-label accuracy.

## Not yet tested

- Stockfish Web Worker + WASM execution in an actual browser/WebView.
- Android 9 / Galaxy A50 installation and runtime.
- Evaluation-bar parity against Stockfish across a position suite.
- Mate-score handling and side-to-move/White-perspective conversion across test positions.
- Annotation precision/recall against a labelled PGN reference set.
- Opening-book coverage and historical/statistical claims against a licensed, attributed dataset.
- Signed APK build, install, and offline operation.

## Required next steps

1. Obtain the original project source ZIP (Gradle files, app module, WebView wrapper, HTML/JS, engine assets, and build configuration).
2. Route every evaluation display through a single Stockfish result pipeline; preserve score perspective explicitly and reject incomplete/timeout results rather than substituting zero.
3. Add a serialized UCI request queue with request IDs or a strict one-search-at-a-time contract; test timeout, worker crash, restart, and stale messages.
4. Convert mate scores using UCI mate-in-moves semantics, not an arbitrary centipawn approximation.
5. Add perft suites for Kiwipete, castling, en-passant, promotions, and edge cases.
6. Build a labelled PGN regression set and report per-label precision/recall; do not claim a numerical error rate before this is run.
7. Add a licensed, attributed opening dataset and measure coverage on a held-out opening suite.
8. Build and sign with the original Android project, then test on Android 9 and verify offline behavior.

## Accuracy reporting policy

No defensible overall error percentage can be calculated from the current evidence. Report only measured test outcomes above. All untested areas remain **not measured**, not zero-error and not assumed good.
