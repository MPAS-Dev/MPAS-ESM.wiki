A restart run is ***reproducible*** when continuing from a restart file produces
bit-identical results to a run that passed through the same point without
stopping. This page describes how to set up such a restart, how to verify it,
and what is currently known not to be covered.

## Building

Restart reproducibility does **not** require any special build flag: both legs
run the same executable, so floating-point reassociation and FMA contraction
apply identically and cancel.

```bash
./build.sh --compiler=intel --component-list=mom6,cmeps --remove
```

Use `--reprod` only when you need results to be reproducible across *different*
builds — a different PE layout, optimization level, compiler version or
platform:

```bash
./build.sh --compiler=intel --component-list=mom6,cmeps --remove --reprod
```

`--reprod` adds `-fp-model=precise` (Intel) or `-ffp-contract=off` (GNU) to the
MPAS build. It is off by default because it costs performance. MOM6 and CMEPS
set strict floating-point in their own `CMakeLists.txt` regardless of this flag,
so it governs MPAS only.

