> Historical record from an earlier revision. Its test paths, dependencies and results belong to that revision. See the [current reference and test scope](reference/COVERAGE.md).

# Review of 1.0.13

The timer checks expiry of the oldest eligible sunset at UTC midnight. It wakes in one millisecond when the last usable sunset is about to expire.

The [baseline](https://github.com/Infiltrator-Projects/Clock-Italian-Hours/tree/a29cca81975bd139471bb807fedca2fd2e4f401e) module has SHA-256 `28cb7de2e2620c2c057c7384347d314dc79e3ee6c5d110d16c45b22dcb2c8e3c`. Its portable Debian archive has SHA-256 `e7cf8cbd273cdfebe9e91363f561f2213836de2e2882044f0bf2256a29fdac67`.

The [regression suite](../tests/clock-contract.cpp) exercises the provider and the public loader. The reference implementation is separate from the production headers. These tests establish agreement with the stated clock model. They do not measure the accuracy of real-world observations.
