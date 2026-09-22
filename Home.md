# Dataframe Mojo research archive

Implementation history, benchmark results, and one-off experiments live here so they do not ship with the [source checkout](https://github.com/randyzwitch/dataframe_mojo).

## Research notes

- [Benchmark history](benchmarks)
- [Current overall benchmark, sorted by 1M ratio](overall-benchmark-2026-09-22)
- [CPU performance evaluation](cpu-performance-evaluation)
- [CSV pipeline, issue 152](csv-pipeline-152)
- [Polars CSV source mapping](csv-polars-port)
- [Numeric parsing, issue 149](numeric-parsing-149)
- [Post-CSV-port benchmarks](post-csv-port-benchmarks)

## Experiment files

- [CPU 110 experiments](cpu110-experiments)
- [CSV integer experiments](csv-integer-experiments)
- [CSV port experiments](csv-port-experiments)

The complete scripts, patches, raw measurements, and result notes are under `experiments/` in the [wiki Git checkout](https://github.com/randyzwitch/dataframe_mojo.wiki.git). Clone the wiki only if you need to reproduce an experiment. Most harnesses expect to run from a separate `dataframe_mojo` source checkout and use `-I` to point at that checkout.
