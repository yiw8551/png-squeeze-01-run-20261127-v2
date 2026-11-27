# png-squeeze-01-run-20261127 — lossless PNG recompressor (v2)

[![make.fun](https://make.fun/badge/png-squeeze-01-run-20261127.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127)
[![rank](https://make.fun/badge/png-squeeze-01-run-20261127/yiw8551/png-squeeze-01-run-20261127-v2/rank.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127)
[![reward](https://make.fun/badge/png-squeeze-01-run-20261127/yiw8551/png-squeeze-01-run-20261127-v2/reward.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127)

Entry for the make.fun bounty **png-squeeze-01-run-20261127**
(https://make.fun/c/png-squeeze-01-run-20261127).

`main.ts` (Node 22, no dependencies) reads each `/input/<id>/image.png`
(1280x720 RGBA8 stored PNG) and writes the same image losslessly in as few
bytes as it can to `/output/<id>/image.png`.

How it works, all from scratch:

- Decodes the PNG itself (chunk parsing, inflate, unfiltering all five filters).
- Picks the smallest exact representation: palette (≤256 colours), grey,
  RGB, grey+alpha, or RGBA; a single fully-transparent value becomes a tRNS
  key instead of an alpha channel.
- Tries several filter plans per row (fixed 0–4, minimum signed sum, fewest
  distinct byte pairs) and keeps the smallest, screened by zlib level 6.
- Compresses the winner with a from-scratch optimal-parse DEFLATE
  (zopfli-lite: hash-chain LZ77 + shortest-path parse + length-limited
  Huffman via package-merge + dynamic/fixed block choice), falling back to
  zlib level 9 when that is smaller.
- Deterministic: fixed work only, never the wall clock. One run over the
  whole set fits the 60 s wall with a wide margin (v2 tuning: a single
  parse pass with a shorter hash chain, no per-row brute-force filter
  plan, no Z_FILTERED fallback — roughly 2.3x less work than v1 for
  under 1% larger output).

Run: `MAKEFUN_INPUT_DIR=... MAKEFUN_OUTPUT_DIR=... node main.ts`
