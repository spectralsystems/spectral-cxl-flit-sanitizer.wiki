# Hardware Architecture & Silicon Sign-Off (16nm `xcvu47p`, 300 K 7nm `ASAP7` & AWS F2 HBM2)

| Metric | 16nm AMD `xcvu47p` | 300 K 7nm `ASAP7` | Verification Receipt |
| :--- | :--- | :--- | :--- |
| **Logic Footprint** | **1,585 Core CLB LUTs** (`0.12%`) + 341 Scrub Shim | **9,678 Core** / 27,877 Enclave Cells (`0.003335 mm^2`) | `vivado_xcvu47p_core_utilization.rpt` / `TRL6_ASIC_7NM_ASAP7_SIGNOFF.json` |
| **Block RAM / DSP** | **0 / 0 / 0** (Reclaims 250 GB/rack) | **0 SRAM macros** | `vivado_xcvu47p_core_utilization.rpt` |
| **Timing & Power** | **+1.048 ns WNS** (338.8 MHz, `0.124 ns` Stage-1, 35.0 mW) | **693.19 MHz**, **3.728 mW** | `vivado_xcvu47p_core_timing_summary.rpt` |
| **AWS F2 Dual-AFI** | `agfi-08becf3b40b169674` (**99.20% goodput**) & `agfi-03b742e2a9cd2c0f2` (800k BIST, **TVLA max|t|=0.0**) | 100% `0xAAAAAAAAAAAAAAAA` sentinel survival | `STAGE3_LIVE_AFI_HARDWARE_TRL6_RECEIPT.json` |
