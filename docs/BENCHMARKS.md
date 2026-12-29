# Benchmark summary — F1DB Historical Catalogue (faithful)

Linode g8-dedicated-16-4 (4 vCPU, 16 GiB, us-sea), Nift v4.24.0. Authentic F1DB release v2026.23.0 (85,397,843-byte JSON) and v2026.22.0 baseline, CC BY 4.0.

- 3,090 routes: 77 seasons, 77 standings, 921 drivers, 187 constructors, 78 circuits, 54 Grands Prix, 1,172 races, 424 engines, 78 engine manufacturers, 9 tyre manufacturers, indexes, records, search. Dataset families: 27,797 race results, 27,214 qualifying, 612 sprint, 22,867 pit stops, 26,034 grid positions, 17,343 fastest laps.
- Complete cold publication 6.63 s (prepare 2.69 s + Nift 3.87 s + search 0.038 s + sitemaps 0.038 s), ~392 MiB tree RSS. Nift-only full render median 3.797 s (min 3.781 / max 3.821), 25.3 MiB tree RSS.
- Warm complete 6.32 s; no-op 82.1 ms; targeted driver page 26.4 ms; content edit 96.7 ms; shared template edit 3.93 s; add page 119.8 ms; remove 40.2 ms; 24-context batch 113 ms. Output 3,176 files, 59,887,765 bytes.
- Threads 1/2/4/8: 10.13/5.24/3.80/3.83 s (4 optimal). VM fallback 3.39 s agent vs legacy 3.31 s; VM strict refused by template condition.
- Race weekend: v2026.22.0 -> v2026.23.0 changed 203 contexts; incremental Nift 0.342 s; complete incremental 2.67 s; clean-build byte equality true; exact restoration 3,175 files. Search 3,000 entries, sitemap 3,090 URLs; 0 broken links; negative controls 5/5 detected. Axe 0 violations; Lighthouse 100 home, 98 accessibility driver page.
- Neither complete cold (6.63 s) nor Nift full render (3.80 s) beats 1.80 s; driven by dataset preparation + 3,090 page parsing/writing, not template complexity.
- Infrastructure: shared campaign instance, $0.79 total compute.
