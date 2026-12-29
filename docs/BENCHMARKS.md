# Benchmark summary — F1DB Historical Catalogue (faithful)

## Verification tooling (current scripts)

- `scripts/verify.py` derives expected values directly from the authentic F1DB v2026.23.0 JSON and checks all 3,090 pages: route/context parity, contexts and rendered HTML for every driver, constructor, circuit, Grand Prix, season, race, engine and manufacturer page, all 27,797 race results, 27,214 qualifying rows, 612 sprint rows, 22,867 pit stops, 26,034 grid positions, 17,343 fastest laps, driver and constructor standings, historical winners/poles/standings links, search entries, sitemap membership and exhaustive internal link/fragment targets. Numeric, null, tie and shared-car edge cases are handled conservatively; there is no row sampling.
- Local verification: faithful 18.016 s including cross-variant comparison (single-repo about 10.3 s), agent 18.181 s including comparison (single-repo about 9.3 s). Both directions report 3,090/3,090 contexts semantically equal, 3,090/3,090 HTML pages semantically equivalent, 0 issues and 0 broken links/fragments.
- `scripts/negative_controls.py` now covers 12 scenarios: missing page, broken link, broken fragment, race result/time, driver standings, constructor standings, qualifying lap time, historical winner relationship, search entry, sitemap entry, missing context and context data corruption. Local results: faithful 12/12 in 126.7 s, agent 12/12 in 109.0 s, exact restoration each time. Current receipts: `verification-report.json` and `verification/negative-controls.json`. The round-two benchmark receipt below records the earlier 5-scenario suite and is superseded for current script coverage.


## Round two (primary) — Operation 1.80 optimisation

Host: Linode g8-dedicated-16-4 (4 dedicated vCPU, 16 GiB, us-sea), Nift v4.24.0.
Dataset: authentic F1DB v2026.23.0 (85,397,843-byte JSON) and v2026.22.0 baseline, CC BY 4.0.

- Complete cold publication **1.747 s median** (range 1.742-1.780 s; prepare 0.967 s + Nift 0.782 s), ~427 MiB peak RSS. Both faithful and agent complete cold publication beat the 1.80 s pit-stop target on the 4-vCPU G8 Linode.
- Nift-only full render (VM-strict, 4 threads) **0.779 s median**, 22 MiB peak RSS. Template engines: legacy 3.68 s, vm 0.784 s, vm-strict 0.776 s, all byte-identical. VM-strict admitted all 3,090 pages (NIFT_TEMPLATE_STATS stat lines 3,090, no fallback).
- Threads 1/2/4/8: 1.845/1.056/0.779/0.862 s (4 optimal). Complete no-change publication **77 ms** (cached prepare 10 ms + Nift no-op 67 ms).
- Race weekend v2026.22.0 -> v2026.23.0: 203 changed contexts; staged prepare 0.912 s, incremental Nift 0.138 s, complete incremental 1.104 s, exact restoration 1.097 s; clean-build byte equality true; 3,175 files restored exactly.
- Targeted forced single page 25.5 ms; content edit 89 ms; shared template edit 0.876 s; 25-context batch 94 ms. Output 3,176 files / 59.64 MB. Verify 3,090 routes, 0 broken links, negative controls 5/5 detected.
- Go preparation: decode ~281 ms, context build ~286 ms, write/serialise remainder; page contexts/JSON metadata semantically equivalent to Python preparation and rendered HTML byte-identical for both faithful and agent templates.
- Eight-vCPU G8 scaling (`g8-dedicated-32-8`, 8 dedicated vCPU, 32 GiB): faithful complete cold **1.358 s median** (range 1.337–1.376 s; prepare 0.841 s + Nift 0.508 s), no-change 89 ms, Nift full render threads 1/2/4/8 = 1.906/1.021/0.620/0.494 s; verify 3,090 routes, 0 issues. Evidence: `benchmarks/r2-f1db-8vcpu.json`.
- Stretch targets not met: preparation 0.97 s vs <0.5 s; complete incremental ~1.10 s vs <1 s. Cold and no-change targets met (1.75 s < 1.80 s; 77 ms < 200 ms).

Raw evidence: `benchmarks/r2-f1db.json`, `r2-incremental-*.json`, `r2-noop-complete.json`, `r2-verify-*.json`, `r2-negative-controls.json`.

## Round one (historical archive)


Linode g8-dedicated-16-4 (4 vCPU, 16 GiB, us-sea), Nift v4.24.0. Authentic F1DB release v2026.23.0 (85,397,843-byte JSON) and v2026.22.0 baseline, CC BY 4.0.

- 3,090 routes: 77 seasons, 77 standings, 921 drivers, 187 constructors, 78 circuits, 54 Grands Prix, 1,172 races, 424 engines, 78 engine manufacturers, 9 tyre manufacturers, indexes, records, search. Dataset families: 27,797 race results, 27,214 qualifying, 612 sprint, 22,867 pit stops, 26,034 grid positions, 17,343 fastest laps.
- Complete cold publication 6.63 s (prepare 2.69 s + Nift 3.87 s + search 0.038 s + sitemaps 0.038 s), ~392 MiB tree RSS. Nift-only full render median 3.797 s (min 3.781 / max 3.821), 25.3 MiB tree RSS.
- Warm complete 6.32 s; no-op 82.1 ms; targeted driver page 26.4 ms; content edit 96.7 ms; shared template edit 3.93 s; add page 119.8 ms; remove 40.2 ms; 24-context batch 113 ms. Output 3,176 files, 59,887,765 bytes.
- Threads 1/2/4/8: 10.13/5.24/3.80/3.83 s (4 optimal). VM fallback 3.39 s agent vs legacy 3.31 s; VM strict refused by template condition.
- Race weekend: v2026.22.0 -> v2026.23.0 changed 203 contexts; incremental Nift 0.342 s; complete incremental 2.67 s; clean-build byte equality true; exact restoration 3,175 files. Search 3,000 entries, sitemap 3,090 URLs; 0 broken links; negative controls 5/5 detected. Axe 0 violations; Lighthouse 100 home, 98 accessibility driver page.
- Neither complete cold (6.63 s) nor Nift full render (3.80 s) beats 1.80 s; driven by dataset preparation + 3,090 page parsing/writing, not template complexity.
- Infrastructure: shared campaign instance, $0.79 total compute.

## Round three

- Complete cold (preparation + Nift VM-strict, search/sitemap emitted by preparation): median **0.988 s**, min 0.968 s, max 1.000 s; **5/5 runs under 1.00 s** on 8 dedicated vCPUs.
- Preparation median 0.543 s; Nift median 0.449 s; no-change complete 71 ms.
- Authentic race-weekend update v2026.22.0 → v2026.23.0: 203 contexts, complete 0.766 s, clean-build equivalence and exact restoration.
- Exhaustive verification: 3,090 routes/contexts/HTML, 27,797 race results, 22,867 pit stops, 3,000 search entries, 0 broken links/fragments; 12/12 negative controls detected.
- Evidence: benchmarks/r3-f1db.json, benchmarks/r3-incremental.json, verification/r3-verify.json, verification/negative-controls.json.
