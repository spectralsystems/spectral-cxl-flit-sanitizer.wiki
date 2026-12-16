# Post-Quantum, Split-Sovereign & Everlasting Cryptographic Standards

1. **Everlasting Sub-BBP Trapping (`CSR 0x38`):** Unshifted `Q_max = 10,000 < Q*_BBP = 21,845` + `+0`-gate BF16 mantissa shearing.
2. **548.0 ns Pinch-Off & 50.00% BTI Scrub:** Zero remanence across destructive threshold-voltage inspection.
3. **CNSA 2.0 (`cnsa2-strict`) & EO 14412 (`eo14412-dual-and`):** 48-byte `SHA-384` detached PQC envelope (`.sbundle[0xB0..0xDF]`) binding `ML-DSA-87` AND `SP 800-208 LMS` / `SLH-DSA-SHAKE-256f`.
4. **CISA 2026 Signed CycloneDX 1.7 SBOM + CBOM + OSCAL 1.1.3:** Pure-Rust SP 800-208 `LM-OTS_SHA256_N32_W8` signatures + FIPS 140-3 inline wire RNG fault immunity (`0` online wire RNG).
