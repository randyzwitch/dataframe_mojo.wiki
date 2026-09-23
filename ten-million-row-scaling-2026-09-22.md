# Ten-million-row scaling, 2026-09-22

A single `pixi run -e oracle bench-polars --sizes 10000000 --reps 3` run using an optimized runner combining merged `main` at `eb23bee` and unmerged performance PRs #175–#178 and #180–#185. Polars 1.44.2 and Mojo used 32 configured threads on Linux x86-64. The runner and Polars agreed on every reported row count and checksum. Times are the best of three warmed repetitions, in milliseconds. Rows are sorted by the 10M ratio.

| workload | Mojo ms | Polars ms | Mojo / Polars |
|---|---:|---:|---:|
| arithmetic_chain | 37.17 | 9.21 | 4.04x |
| filter | 68.94 | 28.20 | 2.44x |
| join_inner | 401.17 | 167.23 | 2.40x |
| grouped_skew | 216.66 | 118.29 | 1.83x |
| grouped_str | 260.63 | 143.20 | 1.82x |
| grouped_low | 199.68 | 110.48 | 1.81x |
| sort_multi | 1070.98 | 606.20 | 1.77x |
| nullable_compare | 11.29 | 6.83 | 1.65x |
| csv_read | 148.40 | 92.69 | 1.60x |
| grouped_high | 207.65 | 169.08 | 1.23x |
| global_sum | 2.07 | 1.67 | 1.24x |

`arithmetic_chain` has shown substantial run-to-run variance at 10M. Separate alternating-process comparisons found that [PR #184](https://github.com/randyzwitch/dataframe_mojo/pull/184) improved its median from 79.88 to 55.02 ms and [PR #185](https://github.com/randyzwitch/dataframe_mojo/pull/185), tested against merged main alone, improved it from 69.06 to 39.72 ms. The combined run above remains over 2x Polars, so more work is needed.

## Expression batch-size exploration

With the combined PR runner plus histogram reuse, changing only the `with_columns` default batch from 1,024 to 8,192 rows reduced the 10M nullable comparison from 10.40–10.87 ms to 6.22–6.50 ms in two paired runs. Arithmetic changed from 33.96–35.28 ms to 32.50–33.16 ms. This was an experiment in a temporary worktree and is not a PR: the larger batch changes an API default, and the arithmetic gap remains above 2x Polars. The experimental source change was reverted.

## Candidate integration through PR #187

One matched `bench-polars --sizes 10000000 --reps 3 --threads 32` checkpoint with merged `main` at `eb23bee` plus unmerged performance PRs #175–#178 and #180–#187. The oracle checked row counts and checksums. This is a scaling check, not a stable median. Rows are sorted by the 10M ratio.

| Workload | Mojo ms | Polars ms | Mojo / Polars |
|---|---:|---:|---:|
| arithmetic_chain | 34.46 | 10.61 | 3.2x |
| filter | 69.85 | 29.77 | 2.3x |
| join_inner | 401.22 | 172.55 | 2.3x |
| grouped_str | 262.70 | 131.89 | 2.0x |
| grouped_skew | 197.93 | 110.36 | 1.8x |
| grouped_low | 200.40 | 111.67 | 1.8x |
| sort_multi | 1086.83 | 603.25 | 1.8x |
| global_sum | 2.23 | 1.29 | 1.7x |
| csv_read | 144.16 | 101.22 | 1.4x |
| nullable_compare | 11.14 | 8.08 | 1.4x |
| grouped_high | 191.95 | 161.89 | 1.2x |

## Candidate integration through PR #189

One complete matched `bench-polars --sizes 10000000 --reps 3 --threads 32` checkpoint with merged `main` at `eb23bee` plus unmerged performance PRs #175–#178 and #180–#189. The oracle checked row counts and checksums. This is one scaling checkpoint, not a stable median. Rows are sorted by the 10M ratio.

| Workload | Mojo ms | Polars ms | Mojo / Polars |
|---|---:|---:|---:|
| filter | 69.02 | 28.83 | 2.39x |
| join_inner | 398.29 | 166.79 | 2.39x |
| grouped_low | 197.89 | 106.90 | 1.85x |
| sort_multi | 1096.09 | 600.59 | 1.82x |
| csv_read | 140.22 | 88.92 | 1.58x |
| grouped_skew | 201.78 | 129.82 | 1.55x |
| arithmetic_chain | 14.27 | 9.82 | 1.45x |
| nullable_compare | 10.02 | 7.11 | 1.41x |
| grouped_high | 194.69 | 168.96 | 1.15x |
| global_sum | 1.80 | 1.56 | 1.15x |
| grouped_str | 100.82 | 151.54 | 0.67x |

The two remaining >2x rows at this size are filter and join. Their absolute times are approximately 69 ms and 398 ms, respectively.

## Candidate integration through PR #191

Merged `main` at `eb23bee` plus unmerged performance PRs #175–#178 and #180–#191. Three complete matched `bench-polars --sizes 10000000 --reps 3 --threads 32` runs checked row counts and checksums. Each cell is the median time across runs; ratios use unrounded medians and rows are sorted by the 10M ratio. This remains an integration checkpoint while the PRs are open.

| Workload | Mojo ms | Polars ms | Mojo / Polars |
|---|---:|---:|---:|
| filter | 54.61 | 29.29 | 1.86x |
| grouped_low | 201.44 | 110.09 | 1.83x |
| sort_multi | 1088.17 | 596.35 | 1.82x |
| grouped_skew | 201.85 | 122.94 | 1.64x |
| arithmetic_chain | 15.62 | 9.67 | 1.62x |
| nullable_compare | 10.42 | 6.96 | 1.50x |
| csv_read | 138.62 | 95.92 | 1.45x |
| grouped_high | 192.11 | 170.47 | 1.13x |
| global_sum | 1.73 | 1.61 | 1.07x |
| grouped_str | 99.32 | 139.28 | 0.71x |
| join_inner | 83.00 | 170.50 | 0.49x |

All 11 measured 10M workloads have median ratios below 2x. The largest is filter at 1.86x.
