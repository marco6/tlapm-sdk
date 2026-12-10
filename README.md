# TLAPM SDK for Workshop

A proof-checking environment for TLA+ specifications. It provides the TLA+
Proof Manager (`tlapm`), with the Zenon and Isabelle/TLA+ proof backends and
TLAPM's bundled Z3 SMT solver, so the default proof workflow (SMT, then
Zenon, then Isabelle) works with no manual setup.

---

## Reference workshop

A minimal workshop:

```yaml
# workshop.yaml
name: proof-demo
base: ubuntu@26.04
sdks:
  - name: tlapm
    channel: latest/stable

actions:
  prove: tlapm --cleanfp --strict Proof.tla
```

`latest/stable` is the pinned, default channel; `latest/edge` follows
upstream `main`. This demonstrates checking a TLA+ proof with the SDK's
default backend workflow.

---

## Using the SDK

### Prerequisites, project layout

1. No prerequisite SDKs are required.
2. Put your TLA+ modules (`.tla` files) in your project directory. To try the
   SDK without an existing spec, create `Proof.tla`:

   ```tla
   ---- MODULE Proof ----
   EXTENDS TLAPS, Naturals
   THEOREM t == \A x \in Nat : x + 0 = x
     OBVIOUS
   ====
   ```

3. On launch and on every workshop refresh, the SDK installs the runtime
   libraries needed by its bundled backends (`libstdc++6` for Z3 and LS4,
   `libgmp10` for Poly/ML) and puts its own `bin/` directory on `PATH`
   system-wide.

### Check proofs

Once the workshop is ready:

```bash
workshop shell
tlapm --cleanfp --strict Proof.tla
```

A successful run ends with `All N obligations proved`. Proof fingerprints
(`.tlacache`) are written next to your sources under `/project` and survive
as part of your project files.

### Selecting a proof backend

TLAPS tries backends in the order SMT (Z3), Zenon, and Isabelle by default.
You can also name a backend explicitly in a `BY` clause:

```tla
THEOREM t == 2 + 2 = 4 BY Z3      \* SMT solver (bundled Z3)
THEOREM t == TRUE /\ TRUE BY Zenon \* first-order tableau prover
THEOREM t == TRUE /\ TRUE BY Isa  \* Isabelle/TLA+ (tactic `auto`)
```

Timeouts can be tuned with `BY Z3T(60)`, `BY ZenonT(30)`, `BY IsaT(60)`,
and Isabelle tactics with `BY IsaM("blast")`. `tlapm --config` lists the
backends found in the workshop; `tlapm --help` documents all options.

The SDK also ships `tlapm_lsp`, TLAPM's language server, built from the same
sources with OCaml 5.

The LS4 backend for propositional temporal logic (`BY PTL`) is also packaged.
Optional solvers that TLAPM knows about but this SDK does not ship (CVC4,
Yices, VeriT, SPASS, Zipperposition) report as missing, which is expected.

---

## Plugs (resources this SDK consumes)

This SDK doesn't define any plugs.

## Slots (resources this SDK provides)

This SDK doesn't define any slots.

---

## Dependency provenance

The SDK builds TLAPM from upstream `main` by default. There is no committed
pin: PR and nightly builds track `main`, the `latest` upload builds `main`,
and the `stable` upload builds the commit passed to the workflow. Upstream
has no usable versioning scheme (its `1.6.0-pre` tag is a moving prerelease
marker), so the upload workflow sets the version prefix and appends the exact
commit: `latest.<12-hex commit>` for rolling builds on `latest/edge` and
`stable.<12-hex commit>` for pinned builds on `latest/stable`.

| Component | Source | Notes |
| --- | --- | --- |
| `tlapm` | `tlaplus/tlapm` source at `main` or the selected commit | Built during the SDK build with OCaml 5.4.0; also builds the optional `tlapm_lsp` language server |
| OCaml toolchain | Ubuntu 26.04 archive (`ocaml` 5.4.0, `opam` 2.5.0) | TLAPM main needs OCaml >= 5.1; `ocaml-system` uses the archive compiler. `opam` resolves TLAPM's OCaml library dependencies at build time from the opam repository; these are not version-locked |
| Dune | opam repository | TLAPM requires >= 3.15, so Dune is installed into the build switch from opam (the archive also ships `ocaml-dune` 3.20.2) |
| Z3 | Bundled with TLAPM (`deps/z3`), downloaded from the Z3 5.4.1 GitHub release at build time | Installed into `lib/tlapm/backends/bin`, where TLAPM looks for it. The `setup-base` hook installs its runtime dependency, `libstdc++6` |
| Zenon | Vendored in the TLAPM source tree | Built during the SDK build |
| Isabelle/TLA+ | Official [Isabelle2025](https://isabelle.in.tum.de/website-Isabelle2025/) archive (SHA-256 pinned by upstream), plus the TLA+ object logic from the TLAPM source | Builds the `Pure`, `TLA+`, and `Options` heaps and installs only the minimal `Isabelle-install` runtime (Poly/ML and heaps); the JVM and the rest of the Isabelle distribution are neither shipped nor needed. The SDK patch skips the duplicate `Isabelle-test` copy. |
| SANY parser (`--parser SANY`) | `tla2tools.jar` from the [TLA+ v1.8.0 release](https://github.com/tlaplus/tlaplus/releases/tag/v1.8.0) | Downloaded by upstream's build and installed with the backends. The SANY parser needs a Java runtime, which this SDK does not install; the default TLAPM parser needs none. |
| CommunityModules | `CommunityModules.jar` from the [latest CommunityModules release](https://github.com/tlaplus/CommunityModules/releases/latest) | Downloaded by upstream's build and installed into the TLAPM standard library. Upstream does not pin the release. |
| LS4 (`BY PTL`) | `quickbeam123/ls4` v1.0 source, patched by upstream | Built from source during the SDK build |

Exceptions to the "Ubuntu archive first" rule are the Isabelle2025
distribution, the opam-resolved OCaml libraries, the LS4 source archive,
upstream's bundled Z3 binary, and upstream's `tla2tools.jar` and
`CommunityModules.jar` downloads; each is listed above with its origin.

---

## Documentation and guidance

- [TLA+ Proof System documentation](https://proofs.tlapl.us/)
- [TLAPS tutorial](https://proofs.tlapl.us/doc/web/content/Documentation/Tutorial.html)
- [Backend tactics reference](https://proofs.tlapl.us/doc/web/content/Documentation/Tutorial/Tactics.html)
- [TLAPM sources](https://github.com/tlaplus/tlapm)

---

## Community and support

- TLA+ community: [TLA+ Google Group](https://groups.google.com/g/tlaplus)
- Workshop forum: [Discourse](https://discourse.ubuntu.com/)
- Please review our [Code of Conduct](https://ubuntu.com/community/ethos/code-of-conduct)
  before participating.

---

## Contributions

All contributions, including code, documentation updates, and issue reports,
are welcome!

- See [CONTRIBUTING](https://github.com/tlaplus/tlapm/blob/main/CONTRIBUTING.md)
  for guidelines on changes to the packaged software.
- Open issues or pull requests on the
  [official repository](https://github.com/marco6/tlapm-sdk).

---

## License and copyright

Copyright 2026 the TLAPM SDK authors.

The SDK packages the following components, each under its own license:

- TLAPM (main codebase): BSD-2-Clause — © 2008 INRIA & Microsoft Corporation,
  © 2023 Linux Foundation
- Zenon: BSD-style license — © 1997-2006 INRIA
- Isabelle2025: BSD-3-Clause — Technische Universität München
- Poly/ML 5.9.1 and the TLAPM `translate` directory (installed as
  `ptl_to_trp`): LGPL-2.1
- TLA+ tools (`tla2tools.jar`, SANY XML exporter): MIT — © Microsoft
  Corporation, © 2023 Linux Foundation
- TLA+ CommunityModules (`CommunityModules.jar` and its `.tla` modules):
  MIT — © 2023 Linux Foundation
- Z3 5.4.1: MIT — © Microsoft Corporation; bundled with TLAPM and shipped
  in the SDK
