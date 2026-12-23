# Benjade

I build performance-focused C++ software for cryptographic search and proof-of-work workloads. I care about correctness, measured performance, and useful feedback during long-running jobs.

## Featured work

### [KeyQuest](https://github.com/Benjade/KeyQuest)

A CPU search tool for Bitcoin puzzles. It scans custom private-key ranges for compressed P2PKH addresses or raw hash160 targets. Hybrid and Random scheduling cover each key once in an uninterrupted run, while named checkpoints let searches resume. One executable selects the AVX2 or AVX512 hash path at runtime.

[Documentation](https://github.com/Benjade/KeyQuest#readme) · [V1.5 release](https://github.com/Benjade/KeyQuest/releases/tag/v1.5)

### [LuckyMiner](https://github.com/Benjade/luckyminer)

A multithreaded C++ SHA-256 Stratum miner with a live status display and per-thread statistics.

## Technical focus

`C++17` · `Linux` · `OpenMP` · `SIMD (AVX2 / AVX512)` · `secp256k1` · `SHA-256`

## Professional website

[FixWallet.org](https://fixwallet.org/) — FixedCoin wallet, network explorer, and mining tools.
