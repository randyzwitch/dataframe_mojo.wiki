# Overall benchmark, 2026-09-22

Merged `main` at `4e5ded3`, Polars 1.44.2, Linux x86-64, 32 threads. `pixi run -e oracle bench-polars --reps 7` checks row counts and checksums before reporting best warmed read/operation times. Ratios are Mojo / Polars; rows are sorted by the 1M-row ratio as requested. Times are milliseconds.

| Workload | 100k Mojo / Polars | 100k ratio | 1M Mojo / Polars | 1M ratio |
|---|---:|---:|---:|---:|
| grouped_str | 8.03 / 2.11 | 3.81x | 122.31 / 14.18 | 8.63x |
| filter | 7.06 / 3.84 | 1.84x | 44.91 / 7.04 | 6.38x |
| join_inner | 11.32 / 4.19 | 2.70x | 108.38 / 25.05 | 4.33x |
| sort_multi | 20.72 / 7.21 | 2.87x | 138.50 / 51.05 | 2.71x |
| grouped_high | 4.94 / 3.09 | 1.60x | 33.37 / 12.42 | 2.69x |
| global_sum | 0.24 / 0.14 | 1.71x | 0.58 / 0.24 | 2.42x |
| grouped_skew | 4.32 / 2.20 | 1.96x | 24.86 / 10.90 | 2.28x |
| grouped_low | 4.23 / 1.67 | 2.53x | 24.28 / 11.16 | 2.18x |
| arithmetic_chain | 2.36 / 3.59 | 0.66x | 7.99 / 3.86 | 2.07x |
| nullable_compare | 2.20 / 3.12 | 0.71x | 5.66 / 3.99 | 1.42x |
| csv_read | 5.66 / 2.39 | 2.37x | 18.32 / 16.45 | 1.11x |

The large-filter improvement is proposed separately in [PR #167](https://github.com/randyzwitch/dataframe_mojo/pull/167); this table remains the merged-main baseline for judging each PR independently.
