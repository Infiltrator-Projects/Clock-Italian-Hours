# Historical Italian Hours Clock

Italian hours count equal elapsed hours from the most recently computed sunset.

If sunset was at 18:30, 21:00 is 02:30 IT. At 06:30 the following morning the reading is 12:00 IT, provided no later sunset has occurred.

## Version 1.0.14

The timer checks expiry of the oldest eligible sunset at UTC midnight. It wakes in one millisecond when the last usable sunset is about to expire.

This freestanding C++20 module implements the existing version 1 clock interface. It has no dynamic imports, startup constructors or runtime library dependencies. The pinned Common checkout supplies the public interface, test loader and packaging helpers. Neither build requires ICU.

## Build and test

Use a Linux checkout with Git, GNU Make, GCC and G++ with C++20 support, binutils, Bash and dpkg.

```sh
git submodule update --init --recursive
make -j4 check
make -j4 audit-authorities
make -j4 sanitise
```

Use `make deb` for portable amd64 and `make native-deb` for a trained native package. The release workflow tests rewrite branches. Publication runs only on main.

[Illustrated guide](docs/GUIDE.pdf) · [Clock model](docs/MODEL.md) · [Benchmarks](docs/COMPARISON.md) · [Verification](docs/VALIDATION.md) · [Packaging](docs/PACKAGING.md) · [Source history](SOURCE.md)
