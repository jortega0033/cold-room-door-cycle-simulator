# Cold Room Door Cycle Simulator

Cold-room loading and door-cycle comparison. This repository contains a runnable scaffold, plans and tickets. The app still needs to be built.

## Run locally

Use Python 3.12. Start the server from the repository root and open http://127.0.0.1:8840/ in Chrome.

    python -m cold_room_door_cycle_simulator serve

In a second terminal run the smoke test.

    python -m unittest discover -s tests

The home page shows the current scaffold status and /health reports that the local server is up. Setup uses the Python standard library. The local browser page works offline.

## Program goal

Build an offline thermal comparison lab from a conservative compartment solver through multiple air paths, timed loads, parameter fitting and reproducible scenario comparisons. Write the solver and exact balance checks.

**Score.** Count wrong one-step values, energy balance errors and analytical refinement failures against independent fixtures. The target is zero.

| Phase | Content and finish line | Hours (rough) | Issue |
| --- | --- | ---: | --- |
| 1 | Simulate door histories with exact heat balance and checked steps. Match every exact next temperature and balance on 200 independent step cases. The closed two-compartment fixture returns 10/3 and 20/3. | 88 | [#1](https://github.com/jortega0033/cold-room-door-cycle-simulator/issues/1) |
| 2 | Time-dependent room loads. Sixty supplied load cases reconcile every added heat term. | 85 | [#9](https://github.com/jortega0033/cold-room-door-cycle-simulator/issues/9) |
| 3 | Adaptive stepping. Forty step-control cases meet their independent error bounds. | 87 | [#10](https://github.com/jortega0033/cold-room-door-cycle-simulator/issues/10) |
| 4 | Larger compartment networks. Fifty expanded layouts conserve heat and match reference traces. | 88 | [#11](https://github.com/jortega0033/cold-room-door-cycle-simulator/issues/11) |
| 5 | Parameter fitting. Fifty synthetic histories recover the expected coefficients within their stated error. | 89 | [#12](https://github.com/jortega0033/cold-room-door-cycle-simulator/issues/12) |
| 6 | Scenario comparison bundles. Thirty local experiments reproduce the saved traces after restart. | 90 | [#13](https://github.com/jortega0033/cold-room-door-cycle-simulator/issues/13) |

Phase 1 is estimated at 88 engineer hours. The full program is estimated at 527 hours.

Read the [phase 1 plan](docs/PROJECT-PLAN.md), [architecture](docs/architecture.md) and [program issue](https://github.com/jortega0033/cold-room-door-cycle-simulator/issues/8). In an offline copy, use tickets/README.md to find the exported issues.

## Licence

MIT. See [LICENSE](LICENSE).
