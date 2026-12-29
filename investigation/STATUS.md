# Migration status

- Status: **complete** (implementation, verification, Linode benchmarks, report publication; 2026-12-29/30).
- Upstream pinned; Nift v4.24.0 SHA-256 43f8c7767b05923360f1ea9abf7c6754eb75179188ad608fa379af79aa637b92.
- Experiment C faithful: 3,090 routes from F1DB v2026.23.0; complete cold 6.63 s; Nift full render 3.80 s; real race-weekend incremental Nift 0.34 s; exact restoration; negative controls 5/5 in the original receipt (current expanded suite 12/12); report https://lab.nift.dev/sites/f1db/.
- Reproduce: see README.md, docs/BENCHMARKS.md and scripts/; verification reports are in verification/ and benchmarks/.
- Infrastructure: shared Linode deleted; total estimated campaign compute $0.79.
- Round two (Operation 1.80): `tools/f1dbprep` Go preparation, vm-strict templates, optional-content true; complete cold 1.747 s median; Nift full render 0.779 s; no-change 77 ms; race-weekend incremental 1.104 s; clean equality and exact restoration verified; negative controls 5/5 in the round-two receipt (current expanded suite 12/12). Evidence: `benchmarks/r2-*`; current verification reports `verification-report.json` and `verification/negative-controls.json`.
- 8-vCPU scaling: faithful complete cold 1.358 s median (prepare 0.841 s + Nift 0.508 s), Nift 8-thread full render 0.494 s, verify clean; evidence benchmarks/r2-f1db-8vcpu.json.
- Current verification tooling: `scripts/verify.py` independently checks all 3,090 contexts/HTML pages, full race/qualifying/sprint/pit/grid/fastest-lap/standings rows, historical relationships, search/sitemap membership and link fragments; cross-variant compare reports 3,090/3,090 contexts and HTML pages semantically equivalent. `scripts/negative_controls.py` covers 12 injected-defect scenarios with exact restoration (12/12; receipts in `verification/`).
