# userland.run — status

> Generated 2026-12-06T06:42:35.729Z · live at https://status.userland.run

**201 / 206 tested features green** (98%) · 216 shipped (84%) · 3 failing now · 30 shipped-but-untested · 1 drift

## Red now
- `catalog.recipe.difftastic` — difftastic (structural diff) (Catalog) · https://github.com/userland-run/catalog/actions/runs/38137156233
- `catalog.pipeline.conformance` — conformance harness (Catalog) · https://github.com/userland-run/catalog/actions/runs/38137156233
- `catalog.pipeline.gate` — syscall gate (pinned manifest) (Catalog) · https://github.com/userland-run/catalog/actions/runs/38137156233

## Shipped but untested (30)
- `catalog.recipe.exifstrip` — exifstrip 0.1.0
- `catalog.recipe.git` — git 2.47.1
- `catalog.recipe.imagemagick` — ImageMagick 7.1.2-33
- `catalog.recipe.jj` — jj 1.9.2
- `catalog.recipe.jsonxf` — jsonxf 1.1.1
- `catalog.recipe.pdfcpu` — pdfcpu 0.16.1
- `catalog.recipe.shellharden` — shellharden 4.3.2
- `catalog.recipe.sqlite3` — sqlite3 3.54.0
- `catalog.recipe.typos` — typos 1.52.2
- `catalog.recipe.zet` — zet 2.1.0
- `catalog.net.cors-proxy` — Tier-1.5 CORS-proxy Worker
- `catalog.pipeline.bottling` — topic bundles
- `catalog.pipeline.publish` — package + sign + publish (CDN)
- `emulator.signal.delivery` — POSIX signals: rt_sigframe handlers, masks, SA_RESTART, sigaltstack, SIGCHLD/SIGPIPE/SIGALRM
- `emulator.mem.fault` — guest faults raise SIGSEGV / SIGILL / SIGTRAP (si_addr, MAPERR/ACCERR)
- …and 15 more

## Drift (1)
- in-progress > 60d: `terminal.phase.1` — Phase 1 — Vello/WebGPU renderer (since 2026-06)

## Areas
| Area | Features | Shipped | Green (of tested) |
| ---- | -------- | ------- | ----------------- |
| RISC-V emulator & Linux syscalls | 66 | 98% | 100% (56/56) |
| BusyBox applets | 19 | 100% | 100% (19/19) |
| Dev toolchain | 5 | 0% | 0% (0/0) |
| TypeScript SDK | 16 | 81% | 92% (11/12) |
| WebGPU console | 16 | 75% | 100% (10/10) |
| App conformance & distribution | 72 | 81% | 95% (52/55) |
| Kernel (shared OS layer) | 16 | 88% | 100% (13/13) |
| Node host-engine tier | 24 | 67% | 96% (22/23) |
| BusyBox applets for nodert | 7 | 86% | 100% (6/6) |
| WASM tier (WASI apps) | 16 | 81% | 100% (12/12) |

## Suites
| Suite | Layer | Health | Pass rate | Age (min) |
| ----- | ----- | ------ | --------- | --------- |
| nano/cargo-unit | Core | ok | 100% | 0 |
| nano/node-harness | Runtime | ok | 98% | 1161 |
| sdk/sdk-unit | SDK | ok | 91% | 1419 |
| terminal/playwright-e2e | Terminal | ok | 100% | 1415 |
| catalog/catalog-conformance | Catalog | silent | 98% | 80318 |
| nano/browser-chromium | ? | unknown | — | — |
| nano/browser-firefox | ? | unknown | — | — |
| nano/browser-webkit | ? | unknown | — | — |

_Regenerated on every result push. Edit features in `registry/`, never this file._
