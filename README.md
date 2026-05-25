# public-summary-o1-lookup-engine

# Frozen-Corpus O(1) Lookup Prototype

This repository is publication-safe. It contains no source code, no compiled binaries, no corpus values, no exact hashing implementation, and no implementation-sensitive perfect-hash material.

## Public Claim

The technology claim under review is a deterministic frozen-corpus lookup engine with:

- fixed 32-byte fingerprint inputs
- precomputed outputs
- no runtime variable-length key hashing in the public interface
- stable lookup behavior across a fixed corpus boundary

In plain terms, the system demonstrates near-constant (O(1)) lookup time for a fixed, frozen corpus of fingerprints, with latency that is approximately flat across corpus sizes in the published regression summary.

## What This Repository Does Not Disclose

- source code
- compiled library binaries
- exact hash functions
- corpus contents
- perfect-hash construction details
- any other trade-secret implementation detail

## Hardware and Test Environment

- Windows 11
- Intel Core i7-8565U
- 16 GB RAM
- 2 TB SSD
- no GPU used

## Verification Summary

- Determinism benchmark: `100,000,000` lookups, `0` mismatches
- Sentinel lookup check: `1/1` correct
- Full-corpus latency regression: measured across corpus sizes `1,000`, `10,000`, `100,000`, `1,000,000`, `5,000,000`
- Current internal latency regression median ratio: `1.0665092215253138`

## Latency Results

The table below is derived from the internal full-corpus regression run and converted from nanoseconds to milliseconds.

| Corpus Size | Mean (ms) | Median (ms) | P99 (ms) | Std Dev (ms) |
|---|---:|---:|---:|---:|
| 1,000 | 0.002440553 | 0.002394480 | 0.002647830 | 0.000162017 |
| 10,000 | 0.002309692 | 0.002331345 | 0.002445340 | 0.000134652 |
| 100,000 | 0.002253731 | 0.002275925 | 0.002366300 | 0.000101725 |
| 1,000,000 | 0.002382228 | 0.002385355 | 0.002409950 | 0.000022721 |
| 5,000,000 | 0.002796366 | 0.002427295 | 0.003556690 | 0.000678568 |

## Recall / Retrieval

- Published public result: sentinel retrieval sanity check passed (`Hello world` -> expected response)
- Needle-in-a-haystack recall dataset and raw recall logs: available under NDA only

## Certification Position

- This repository is a public summary, not a full certification packet.
- Formal proof and internal certification artifacts are retained separately.
- Additional validation material is available under NDA.

## NDA Boundary

The full report, proof packet, and any unpublished benchmark material are available only under NDA. This public repository is intended for initial review before confidential disclosure.
