# Project-MT6995

This repository is dedicated to studying MediaTek's MT6995 SoC, with an initial
focus on BootROM (BROM) and preloader behavior observed on the OPPO Find X10 Pro
Max (CPH2913, `k6995v1_64`).

## Documents

- [MT6995 BROM research dossier](docs/MT6995_BROM_DOSSIER.md) — observed BROM
  protocol, status behavior, the E2 `0x70B5` auth wall, and host-tool findings.
- [MT6995 BROM hypotheses and unproven ideas](docs/MT6995_BROM_HYPOTHESES.md) —
  interpretations, speculative mechanisms, and suggested experiments kept
  separate from observed facts.

The dossier is an AI-assisted research record, not an official MediaTek or OPPO
specification. Observations come from a single retail handset and specific
firmware/tool versions; verify independently before using them for flashing,
repair, or security decisions. No storage or eFuse writes were made during the
recorded experiments. Device-specific MEID/SOCID values are intentionally
omitted from the public documents.

## License

MIT — see [LICENSE](LICENSE).
