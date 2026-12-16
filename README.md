# kin-system

The system/board layer of the KIN family: one engine, **arachnid**, the
freestanding debug/logging engine (fixed-capacity, sequence-ordered record ring
with a compile-time `ARACHNID_LOG` switch).

Migrated from `kin-engines` at commit `34a44cdd` (`34a44cdd51ae10f39dd3c4fbb1e5a448641e6a25`). The engine sources are the committed tree at that
commit; they were not taken from a dirty working tree.

## Licence

AGPL-3.0 for original code (see `LICENSE` and `NOTICE`). Third-party
components, if any, keep their own terms.

## Build and test

From the repository root:

```sh
cmake --preset host-debug
cmake --build --preset host-debug
ctest --preset host-tests --output-on-failure --no-tests=error
```

The root is not a superbuild: it configures, builds and tests `arachnid` in
its own CMake root and build tree. The family root gate runs the same three
commands (`.github/workflows/gates.yml`). Arachnid's `host-debug` preset
enables ASan + UBSan.

## Consumers

Consumer pins are updated separately by their owning repositories; this tree
does not rewrite `leafOS`, `branchOS` or any other consumer reference.
