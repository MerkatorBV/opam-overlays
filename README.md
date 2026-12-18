# Merkator opam overlays

Packaging-only [opam](https://opam.ocaml.org/) overlays for Rocq 9.3 users who need the official releases of Flocq, Gappa, Interval, and Coquelicot without installing `coq-core`.

Each package keeps the `url { src, checksum }` of the official upstream release tarball from the Rocq opam archive. Nothing is repackaged. A minimal `pure-rocq.patch` is applied at build time through opam's `patches` and `extra-files` fields. The patches adapt the build to `rocq c` and `rocq-runtime`. They do not weaken or admit any proof.

## Usage

```
opam repo add merkator-overlays https://github.com/MerkatorBV/opam-overlays.git
opam update
opam install coq-flocq.4.2.2 coq-coquelicot.3.4.5 coq-gappa.1.11.0 coq-interval.4.11.5
```

`opam repo add` ranks the new repository first (rank 1), so these definitions take precedence over the same versions in `rocq-released` / `coq-released`. Confirm with `opam repo list` before installing: `merkator-overlays` must appear above the released archive. Otherwise `opam install` selects the official package and pulls in `coq-core`.

## Status

Verified with `opam install` in `rocq/rocq-prover:9.3.1` (`rocq` is present, `coqc` and `coq-core` are not).

| Package | Version | Upstream tarball | On Rocq 9.3.1 |
| --- | --- | --- | --- |
| `coq-flocq` | 4.2.2 | `https://flocq.gitlabpages.inria.fr/releases/flocq-4.2.2.tar.gz` | builds and checks without `coq-core` |
| `coq-coquelicot` | 3.4.5 | `https://coquelicot.gitlabpages.inria.fr/releases/coquelicot-3.4.5.tar.gz` | builds and checks without `coq-core` |
| `coq-gappa` | 1.11.0 | `https://gappa.gitlabpages.inria.fr/releases/gappalib-coq-1.11.0.tar.gz` | builds and checks without `coq-core` |
| `coq-interval` | 4.11.5 | `https://coqinterval.gitlabpages.inria.fr/releases/interval-4.11.5.tar.gz` | builds and checks without `coq-core` |

Dependencies use `rocq-core`, `rocq-stdlib`, `rocq-bignums`, and `rocq-mathcomp-ssreflect`. Gappa and Interval depend on the overlaid `coq-flocq`; Interval also depends on the overlaid `coq-coquelicot`.

## What `pure-rocq.patch` changes

Release builds run the `configure` script shipped in the tarball. They do not run `autoconf` (`conf-autoconf` stays a `{build & dev}` dependency, as in the official packages). Each patch therefore edits that generated `configure` script, and the matching `configure.in`, so the two describe the same compiler lookup.

### coq-flocq 4.2.2

`configure` and `configure.in`. If `coqc` is absent, configuration uses `rocq c` (the `rocq` binary plus the `c` subcommand). `Remakefile.in` is unchanged: `@COQC@` expands to that command, and `remake` runs it through the shell. No vernacular file is changed. The upstream `Pdiv_correct` adjustment for `Pos.compare_cont` (rocq-prover/rocq#22969) is not in this patch: that change is not in Rocq 9.3.1, and `Pff.v` from the 4.2.2 tarball checks on 9.3.1.

### coq-coquelicot 3.4.5

`configure` and `configure.in`, with the same `coqc` → `rocq c` fallback as Flocq. No proof script is changed. The later upstream annotation on `Rn` (`Fixpoint Rn n (T:Type)`, for rocq-prover/rocq#22583) is not required on Rocq 9.3.1.

### coq-interval 4.11.5

`configure` and `configure.in`, with the same `coqc` → `rocq c` fallback. The 4.11.5 tarball already selects the findlib package `rocq-runtime` when the detected version is at least 8.21, generates `src/Plot/META.coq-interval` from that choice, and contains the Rocq 9.3 `GenConstr.Raw` branch in `src/Plot/plot.c`. Those parts are left as released.

### coq-gappa 1.11.0

`configure`, `configure.in`, `Remakefile.in`, and `src/META.coq-gappa`.

- Compiler lookup falls back from `coqc` to `rocq c`, as above.
- The plugin is linked against `rocq-runtime` instead of `coq-core`: the configure probes (`-package rocq-runtime.engine`), `Remakefile.in` (`-package rocq-runtime.*`), and `META` (`requires = "rocq-runtime.plugins.ltac"`). Rocq 9.3.1 has no `coq-core` findlib package. `src/gappatac.c` is unchanged; it compiles against `rocq-runtime` as released.
