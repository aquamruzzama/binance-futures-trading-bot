# Binance Futures Trading Bot

Binance Futures Trading Bot is an open-source release for binance futures trading bot workflows, with CLI tooling, API integration, and offline-safe execution. It also covers binance futures grid bot planning through explicit strategy parameters.

## Download

| Platform | Archive | Link |
| --- | --- | --- |
| Windows | zip | [Download](../../releases/latest/download/binance-futures-win-x64.zip) |
| macOS | zip | [Download](../../releases/latest/download/binance-futures-macos-universal.zip) |
| Linux | tar.gz | [Download](../../releases/latest/download/binance-futures-linux-x86_64.tar.gz) |

Reports preserve consistent field names across runs for straightforward comparison.

## What's New

This release improves order planning, grid configuration checks, and deterministic report output for local strategy review.

<img src="screenshots/binance-futures-windows-102a96.jpg" width="760" alt="binance-futures Windows">

<details><summary>More screenshots</summary>

<img src="screenshots/binance-futures-linux-ed0405.jpg" width="720" alt="binance-futures Linux">

<img src="screenshots/binance-futures-macos-c50da6.webp" width="530" alt="binance-futures macOS">

</details>

Review every planned action against current conditions before connecting a live adapter.

## Output

Configure futures or grid parameters, validate the strategy file, and run a local plan or offline-safe evaluation before any API-backed step.

Reports include planned orders, grid levels, position limits, and validation diagnostics in table or JSON form.

![binance-futures result view](screenshots/binance-futures-view1-281f03.jpg)

Per-step logs capture decisions and timing details for later inspection. Keep input files and output reports together so scenarios are easy to reproduce.

## Changelog

Release notes and checksum details live in [CHANGELOG.md](CHANGELOG.md) and [CHECKSUMS.md](CHECKSUMS.md).

- Added explicit grid parameter validation and level preview.
- Improved order plan summaries and risk limit checks.
- Refreshed platform archives and checksum records.
- Extract the archive and review sample strategy inputs before the first run.

## License

Released under the MIT license. See [LICENSE](LICENSE).
