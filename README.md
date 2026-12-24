# Mini Factory Cell

[![CI](https://github.com/sergiudanstan/mini-factory-cell/actions/workflows/ci.yml/badge.svg)](https://github.com/sergiudanstan/mini-factory-cell/actions/workflows/ci.yml)
[![CodeQL](https://github.com/sergiudanstan/mini-factory-cell/actions/workflows/codeql.yml/badge.svg)](https://github.com/sergiudanstan/mini-factory-cell/actions/workflows/codeql.yml)
[![OpenSSF Scorecard](https://api.scorecard.dev/projects/github.com/sergiudanstan/mini-factory-cell/badge)](https://scorecard.dev/viewer/?uri=github.com/sergiudanstan/mini-factory-cell)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

A browser digital twin of one assembly cell in a small factory hall. Three vibratory bowl feeders supply the housing, spring and cap of a push-button. A delta robot loads the parts onto an 8-station indexing dial. A servo press snaps each cap and tests the spring force, a camera checks the cap, a pneumatic unit removes failed parts, and an Epson T3-B401S SCARA palletises good parts into 4 × 6 trays.

**[Launch the mini-factory twin](https://sergiudanstan.github.io/mini-factory-cell/)** · [Releases](https://github.com/sergiudanstan/mini-factory-cell/releases) · [Model specification](docs/SPEC.md)

> Educational virtual assembly cell. The modeled process checks, interlocks, timing and force–travel test do not validate physical machinery or constitute a safety certification.

## Assembly process

```mermaid
flowchart LR
  A[Three bowl feeders] --> B[Delta loading]
  B --> C[Indexed assembly dial]
  C --> D[Servo press and force test]
  D --> E[Vision check]
  E -->|Pass| F[SCARA palletising]
  E -->|Reject| G[Reject station]
```

Explore the simulated queue behavior, assembly sequence, inspection, end-of-line sorting and what-if timing. The model shows process dependencies rather than an equipment control specification.

## Quick start

```sh
python3 -m http.server 8000
```

Open `http://localhost:8000/` in a WebGL-capable browser.

The public page is one `index.html`. Three.js r186 loads from a CDN; network access is required.

## What is in this build

- **Deterministic program.** Every pose is a pure function of time. The schedule has interlocks, so the dial indexes only when every tool has left its nest.
- **Equipment.** Weiss-class cam indexer with a modified-sine law, a 1130-class delta and the Epson T3-B401S, all sized from published data.
- **Process.**
  - Bowl feeders with linear-track queues and escapements.
  - Force–travel test at S4 and vision at S5.
  - Two planned rejects: a weak spring and an unlatched cap.
  - Tray palletising and tray exchange.
- **What-if.** Change the dial index time, the delta speed or the feeder rates, and the cycle, interlocks and clearances are recomputed.

## Checks

```sh
node tools/build.mjs           # concatenate src/ into index.html
node tests/run.mjs             # schedule, hand-overs, mutexes, IK, joint limits, clearance, process
node tests/run.mjs --perturb   # weakens the dial interlock: the mutex checks must fail
```

## Layout

`src/page.html` is the shell. `tools/build.mjs` concatenates `src/js/*.js` in lexical order into one module. `index.html` is generated, so do not edit it by hand. The specification and the module contracts are in [docs/SPEC.md](docs/SPEC.md).

## Development

`npm ci --ignore-scripts && npm test` builds `index.html` and runs the logic tests, `npm run perturb` checks that they can fail, and `npm run smoke` runs the headless page smoke test. See [CONTRIBUTING.md](CONTRIBUTING.md) for branches and releases, [SECURITY.md](SECURITY.md) for reporting vulnerabilities, and [CHANGELOG.md](CHANGELOG.md) for history.

Epson and T3 are trademarks of Seiko Epson Corporation. RNA and Weiss are trademarks of their owners. The equipment here is modelled from public catalogue data; it is not their CAD.

CI checks the generated page against the source, runs the model and browser tests, and requires the deliberate negative probe to fail as expected. Actual machine acceptance and hardware validation are outside this software project.
