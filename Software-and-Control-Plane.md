# Software & Control Plane (`BAR0` 16-CSR MISRA C:2023 ABI, `compiler_spectralc`, Kubernetes)

- **16-CSR (128-Byte) BAR0 ABI (`0x00..0x78`):** `registers/bar0_abi_v1.json`, MISRA C:2023 `registers/cxl_sanitizer_bar0_regs.h`, IEEE Std 1685-2022 IP-XACT `registers/cxl_sanitizer_bar0_ipxact.xml`.
- **Zero-Crate Certifying Compiler (`compiler_spectralc/`):** Compiles 8 profiles, emits SP 800-208 `LM-OTS` signed CycloneDX 1.7 SBOM/CBOM + OSCAL 1.1.3, and prints 1-screen workload safety cases via `--explain-capsule`.
- **TRL-8 Kubernetes Webhook (`helm/spectral-operator`):** Rejects rogue `0->1` widening (`HTTP 403`) in **1.36 ms**.
