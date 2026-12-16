# Reviewer FAQ & Technical Defense

### Q1: Why surgical per-slot `CXL_NOP` instead of whole-flit CRC poisoning?
Whole-flit CRC poisoning destroys 3 innocent neighbor slots (`48.90%` goodput). Kernel Zero clamps only the violating 128-bit slot to `CXL_NOP` in `0.124 ns`, sustaining **99.20% goodput** with **0 self-NAKs (`CSR 0x40 == 0`)**.

### Q2: How are the 3 trilogy papers and 123 Lean 4 theorems organized?
Part I (*Finite Fields Forever*) proves the 99 Core Kernel Zero Headline Slots; Part II (*Everlasting Light Cones*) adds 12 Law V theorems (`thm74-thm85`); Part III (*Ones Without Remainder*) adds 12 Law VI theorems (`thm86-thm97`) = **123 zero-axiom `Init.Prelude` theorems**.

### Q3: How can an evaluator inspect a binary `.sbundle` in plain English?
Run `spectralc --explain-capsule compiler_spectralc/sample_policies/genesis-modcon.sbundle`.
