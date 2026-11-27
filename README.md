# fx-data

Dukascopy FX candle data used by the **StockSystem** app
([dalakrue/StockSystem](https://github.com/dalakrue/StockSystem)).

This data was **moved out of the StockSystem repo on 2026-11-28** to keep that
repo slim \u2014 it is stored here, not deleted.

## Contents

- **`cache_parts/`** \u2014 the app-format candle-store snapshot the StockSystem app
  restores at boot: `manifest.json` plus ~166 part files. Concatenating the
  parts in manifest order yields a gzipped SQLite candle store
  (859,808 rows: H1 157,711 / M15 630,348 / M5 71,749; 28 symbols;
  H1/M15 2026-01-01 \u2192 2026-11-26, M5 from 2026-10-12).
  The app's `core/data/cache_boot.py` fetches this snapshot from this repo.

- **Release `fxdata-10y-backup`** \u2014 `FXDATA_10Y_3TF.zip` (472,125,417 bytes,
  sha256 `fc1366b11a0f8be2adcbb045b408622b30114afeec5f7498bd339fe123316bdd`):
  the full 10-year Dukascopy backup, 3 timeframes (H1/M15/M30) \u00d7 28 symbols
  OHLC+Volume, Jan 2015 \u2013 Nov 2026.

The data is historical market data (Dukascopy). This repo is public so the app
can fetch the snapshot without a token.
