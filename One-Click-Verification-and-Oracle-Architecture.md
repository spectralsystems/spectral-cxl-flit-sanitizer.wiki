# One-Click Verification & 7-Oracle Master Architecture

Run `python VERIFY_ALL_ONE_CLICK.py` to execute all **7 independent deterministic oracles**:
1. **Oracle 1:** DFARS/DEAR air-gap (`0` `.sv/.svh/.edf`), 3/3 trilogy PDF parity, SP 800-208 `LM-OTS_SHA256_N32_W8` signed CycloneDX 1.7 SBOM + CBOM + NIST OSCAL 1.1.3.
2. **Oracle 2:** 123 zero-axiom `Init.Prelude` Lean 4 theorems (`99 Core + 12 Law V + 12 Law VI`, `0 sorry`, `0 axioms`).
3. **Oracle 3:** 320/320 placed `LUT6_2` Tseitin CNF/LRAT RUP UNSAT + 132 ZK-IC3 transitions.
4. **Oracle 4:** 320/320 `LUT6_2` mutation kill-matrix + 12 BAR0/FLR/BBP Trojan classes.
5. **Oracle 5:** Exact-rational Leiden prover (`A(64,14,8)=72`, `W_8(63)=0`, `g(64)=2,042,040`, `Q*_BBP={21845,43691}`).
6. **Oracle 6:** All 4 C11 targets under MISRA/CERT `-Werror -Wconversion -Wsign-conversion -Wcast-qual` + IEEE Std 1685-2022 IP-XACT.
7. **Oracle 7:** 300,000-slot Sandia SST co-sim + 16nm/300K-7nm/AWS-F2 Dual-AFI & Safety Case receipts.
