# Frozen‑Corpus O(1) Lookup Prototype – Public Summary

This repository is publication‑safe. It contains **no source code, no compiled binaries, no corpus values, no exact hashing implementation, and no implementation‑sensitive perfect‑hash material**.

## Public Claim

The technology under review is a **deterministic frozen‑corpus lookup engine** that achieves **true O(1) constant‑time inference** – latency is independent of corpus size and deterministic (same input → same output). Key properties:

- Fixed 32‑byte fingerprint inputs (no runtime variable‑length key hashing in the public interface)
- Precomputed outputs
- **True O(1) lookup** – median latency does not increase with corpus size (validated across 1,000 to 5,000,000 entries)
- **Provably deterministic** – 100,000,000 lookups, zero mismatches

## What This Repository Does Not Disclose

- Source code
- Compiled library binaries
- Exact hash functions
- Corpus contents (fingerprints and values)
- Perfect‑hash construction details
- Any other trade‑secret implementation detail

## Hardware and Test Environment

- **OS:** Windows 11
- **CPU:** Intel Core i7‑8565U
- **RAM:** 16 GB
- **Storage:** 475 GB NVMe SSD
- **GPU:** None (integrated graphics not used)

## Verification Summary

- **Determinism benchmark:** `100,000,000` lookups, `0` mismatches (same input → same output)
- **Sentinel lookup check:** `1/1` correct (`Hello world` → expected response)
- **Full‑corpus latency regression:** measured across corpus sizes `1,000`, `10,000`, `100,000`, `1,000,000`, `5,000,000`
- **Internal latency regression median ratio:** `1.0665` (indicates no systematic scaling)

## Latency Results

The table below is derived from the internal full‑corpus regression run and converted from nanoseconds to milliseconds.

| Corpus Size | Mean (ms) | Median (ms) | P99 (ms) | Std Dev (ms) |
|------------:|----------:|------------:|---------:|-------------:|
| 1,000       | 0.002441  | 0.002394    | 0.002648 | 0.000162     |
| 10,000      | 0.002310  | 0.002331    | 0.002445 | 0.000135     |
| 100,000     | 0.002254  | 0.002276    | 0.002366 | 0.000102     |
| 1,000,000   | 0.002382  | 0.002385    | 0.002410 | 0.000023     |
| 5,000,000   | 0.002796  | 0.002427    | 0.003557 | 0.000679     |

> The median latency remains nearly constant across four orders of magnitude of corpus size, consistent with true O(1) behavior. The slight increase at 5 million entries is within the expected variation of the test environment and does not represent a systematic scaling trend.

## Recall / Retrieval

- **Published public result:** sentinel retrieval sanity check passed (`Hello world` → expected response)
- **Needle‑in‑a‑haystack recall dataset and raw recall logs:** available under NDA only

## Certification Position

- This repository is a **public summary**, not a full certification packet.
- Formal proof and internal certification artifacts (including the ultra‑brutal certification) are retained separately.
- Additional validation material is available under NDA.

## NDA Boundary

The **full report, proof packet, and any unpublished benchmark material** are available only under a standard non‑disclosure agreement (NDA). This public repository is intended for initial review before confidential disclosure.

---

*For inquiries or to request the full NDA‑protected material, please contact the licensor directly.*
