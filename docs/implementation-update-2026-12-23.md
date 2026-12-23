# Implementation update — 2026-12-23

## Changes committed on this branch

Branch: `fix/stockfish-live-eval-auto-analysis`

- Recovered `assets/index.html` from the supplied APK and added it to the repair branch.
- Changed the live evaluation bar to use the bundled Stockfish UCI worker instead of the in-house search.
- Live bar remains depth 10; full-game analysis now requests depth 16.
- Removed the manual three-level analysis-depth selector and its `ANT` setting.
- Hardened Stockfish startup, timeout, retry/reset, centipawn and mate-score parsing.
- Added MultiPV=2 analysis; exceptional-move labels are only considered when both candidate lines report at the same depth.
- Corrected move-loss calculation to compare the played move from the mover's point of view, and corrected the score graph to consistently use White's point of view.
- Added the Lichess chess-openings ECO catalog files `a.tsv`–`e.tsv` (about 395 KB of text) and its CC0 license under `assets/openings/`.
- Added offline opening-catalog loading, matching of catalog move sequences to legal moves, and opening-name/ECO tagging for recognized positions.
- Added a GitHub Actions source check for embedded JavaScript syntax and required offline opening-data files.

## Validation status

- Earlier audit confirmed the supplied APK includes `assets/index.html`, `stockfish-19-lite-single.js`, and `stockfish-19-lite-single.wasm`.
- An earlier version of the extracted inline JavaScript passed `node --check`; the latest edits still require a fresh CI run.
- The GitHub Actions workflow has been added, but no workflow run is visible yet.
- The latest Stockfish worker/MultiPV changes have not been executed in Android WebView or tested against actual engine output.
- Opening TSV data and CC0 license were retrieved from the upstream Lichess chess-openings repository and committed. The new browser loader's parsing, offline packaging path, and opening match accuracy still need automated tests. The opening catalog is a curated ECO/name database, not a frequency/statistics explorer and not a substitute for a full master-game opening book with popularity counts.

## Still incomplete — no finished APK yet

- The repository does not contain the original Android Gradle/Kotlin project or signing configuration.
- Stockfish JS/WASM binaries are present in the supplied APK but have not yet been committed as separate repository assets. The relative worker URL and WebView worker support must be verified in the final packaging.
- Move-label thresholds, forced-mate transitions, promotion/castling/en-passant edge cases, and the MultiPV classification logic need a curated regression suite and runtime validation. The new logic improves the evidence used for labels but does not certify accuracy.
- Cancellation, stale responses, concurrent UI updates, memory use, and long-game analysis need testing.
- No replacement APK has been built, installed, or tested on Android 9 / ARM64.

This is a substantial source-level improvement, not a claim that the app is complete or that any component is 100% accurate. Accuracy must be measured against reference positions and actual device tests; absolute 100% chess-analysis accuracy cannot be promised.
