# userland.run — status

> Generated 2026-11-30T11:14:10.031Z · live at https://status.userland.run

**187 / 192 tested features green** (97%) · 206 shipped (83%) · 3 failing now · 34 shipped-but-untested · 1 drift

## Red now
- `catalog.recipe.difftastic` — difftastic (structural diff) (Catalog) · https://github.com/userland-run/catalog/actions/runs/38137156233
- `catalog.pipeline.conformance` — conformance harness (Catalog) · https://github.com/userland-run/catalog/actions/runs/38137156233
- `catalog.pipeline.gate` — syscall gate (pinned manifest) (Catalog) · https://github.com/userland-run/catalog/actions/runs/38137156233

## Shipped but untested (34)
- `busybox.ls` — ls
- `catalog.net.bridge` — host-fetch bridge (/dev/__net__)
- `catalog.net.cors-proxy` — Tier-1.5 CORS-proxy Worker
- `catalog.pipeline.bottling` — topic bundles
- `catalog.pipeline.publish` — package + sign + publish (CDN)
- `emulator.thread.futex` — futex (WAIT/WAKE)
- `emulator.syscall.getdents64` — getdents64(2)
- `emulator.syscall.readlinkat` — readlinkat(2)
- `emulator.syscall.renameat2` — renameat2(2)
- `emulator.syscall.utimensat` — utimensat(2)
- `emulator.syscall.chdir` — chdir(2)
- `emulator.syscall.mprotect` — mprotect(2)
- `emulator.syscall.madvise` — madvise(2)
- `emulator.syscall.epoll` — epoll (create1/ctl/pwait)
- `emulator.syscall.ppoll` — ppoll(2)
- …and 19 more

## Drift (1)
- in-progress > 60d: `terminal.phase.1` — Phase 1 — Vello/WebGPU renderer (since 2026-06)

## Areas
| Area | Features | Shipped | Green (of tested) |
| ---- | -------- | ------- | ----------------- |
| RISC-V emulator & Linux syscalls | 66 | 98% | 100% (45/45) |
| BusyBox applets | 19 | 100% | 100% (18/18) |
| Dev toolchain | 5 | 0% | 0% (0/0) |
| TypeScript SDK | 16 | 81% | 92% (11/12) |
| WebGPU console | 16 | 75% | 100% (10/10) |
| App conformance & distribution | 62 | 77% | 94% (51/54) |
| Kernel (shared OS layer) | 16 | 88% | 100% (13/13) |
| Node host-engine tier | 24 | 67% | 96% (22/23) |
| BusyBox applets for nodert | 7 | 86% | 100% (6/6) |
| WASM tier (WASI apps) | 16 | 81% | 100% (11/11) |

## Suites
| Suite | Layer | Health | Pass rate | Age (min) |
| ----- | ----- | ------ | --------- | --------- |
| nano/cargo-unit | Core | ok | 100% | 0 |
| nano/node-harness | Runtime | ok | 98% | 5 |
| sdk/sdk-unit | SDK | silent | 91% | 59479 |
| terminal/playwright-e2e | Terminal | silent | 100% | 3253 |
| catalog/catalog-conformance | Catalog | silent | 98% | 71950 |
| nano/browser-chromium | ? | unknown | — | — |
| nano/browser-firefox | ? | unknown | — | — |
| nano/browser-webkit | ? | unknown | — | — |

_Regenerated on every result push. Edit features in `registry/`, never this file._
