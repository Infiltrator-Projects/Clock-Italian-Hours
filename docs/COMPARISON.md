> These timings describe a prior release. For the current workload see the [benchmark procedure](reference/REBUILD.md).

# Historical Italian Hours Clock on Linux x86-64

The released C 1.0.13 module occupied 14,472 bytes. The stripped C++20 1.0.14 portable module occupies 13,504 bytes, a reduction of 6.7%. The trained native module occupies 13,504 bytes on this host. Both builds have zero dynamic imports and zero required libraries.

## Portable benchmark

| Operation | Original ns | C++20 ns | Old / new |
| --- | ---: | ---: | ---: |
| Format, default | 6956.24 | 2522.94 | 2.76× |
| Format, fine request | 7908.46 | 1863.95 | 4.24× |
| Next tick, default | 12717.57 | 1988.56 | 6.40× |
| Next tick, fine request | 11853.81 | 1695.55 | 6.99× |

Each value is the median thread CPU time per call over 15 alternating batches of 1,600 calls. Both modules used the same Common loader, instants and coordinates. Formatting used Australian English and alternated horizontal and vertical layouts. The fine request sets the host precision flag. A clock with fixed units can return the same result for both requests. Ratios greater than one favour the rewrite. Batch times varied on this shared build host. Small differences can be noise. [The raw data](../VALIDATION-RESULTS.json) includes the measured ranges.

## Reproduction

Extract the original module from the [1.0.13 release](https://github.com/Infiltrator-Projects/Clock-Italian-Hours/releases/tag/v1.0.13) and check its digest against the [review](FORENSIC-AUDIT.md). Run `make -s benchmark BASELINE="/absolute/path/to/Historical Italian Hours Clock.so"` in this checkout. The [correctness tests](VALIDATION.md) run separately from the benchmark.
