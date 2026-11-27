# VIper

Experimental NVIDIA-focused compatibility renderer for Windows x64.

**Development status:** Private development · V7.0 · 27 November 2026

This repository tracks progress only. The renderer source is maintained separately. VIper is derived from [codec-d/cool_fox](https://github.com/codec-d/cool_fox) and the VIctory project; it is not an official upstream release. Base revision: `f4b48ad766ddbec1a1867022cd42f7645b0dd55e`.

## Current progress

| Area | Status |
|---|---|
| BC7 decoding | Rotation-mode correction compiled and tested (credit: RVZO6, upstream PR #3111) |
| Wave64 translation | Restricted cross-half exchange and forward convergence validated on hardware |
| Mesh dispatch | Synthetic multidimensional dispatch and projected coverage tests passed |
| Memory management | Adaptive GPU Upload Heap allocation and RAM fallback validated |
| Depth and texture residency | Experimental corrections retained from V6 |
| Descriptor virtualization | Test-only mapping and fence-aware lease prototypes; not connected to live shader bindings |

## Validation

V7.0 release build succeeded on 27 November 2026. The targeted suite reported 27 passing test executions (including a repeated BC7 test), zero failures. Hardware probes confirmed GPU Upload Heap support and a successful 8 MiB mapped allocation. The previous V6.2 executable was preserved.

Test system: RTX 5060 Ti 16 GB, Ryzen 7 5700X, 16 GB system RAM, Windows x64.

These are synthetic test results, not evidence of complete application compatibility or sustained 30 FPS. V7 runtime performance and rendering accuracy have not yet been verified.

## Roadmap

- Expand exact wave64 translation, including divergent control flow, with hardware reference tests.
- Investigate geometry and texture correctness using reproducible synthetic workloads.
- Evaluate zero-copy memory, masked updates and parallel readbacks under controlled benchmarks.
- Implement supported texture layouts and pixel-quad semantics.
- Connect descriptor virtualization to real shader resource bindings with fence-safe lifetime management.
- Audit upstream contributions, preserve attribution and applicable licence terms.

No proprietary assets, shaders, keys, commercial executables or renderer downloads are hosted here. Upstream code and separately licensed data remain subject to their respective licences.

## Development record

The initial V7.0 BC7 correction and descriptor-lease test patch have now been committed to VIper's private development repository, together with a validation record. The full cumulative patch series is still being imported. No renderer binaries or source are published here.

## Tracking

This is a private development project, not a ranked open-source entry. Inclusion in any third-party tracker is pending maintainer review.
