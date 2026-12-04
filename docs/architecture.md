# Architecture

Chrome calls the local HTTP adapter. The adapter serves a fixed set of browser files and translates requests into typed engine calls. The engine accepts plain values. Database transactions belong to the persistence layer. Tests and the future CLI call the same engine directly.

| Path | Ticket | Responsibility |
| --- | --- | --- |
| `cold_room_door_cycle_simulator/server.py` | CT-01 | Loopback entry point and static resource allowlist. |
| `cold_room_door_cycle_simulator/scenario.py` | CT-01 | Define compartment and door inputs. |
| `cold_room_door_cycle_simulator/matrix.py` | CT-02 | Build the conservative step equations. |
| `cold_room_door_cycle_simulator/solver.py` | CT-03 | Solve exact temperatures and heat traces. |
| `cold_room_door_cycle_simulator/oracle.py` | CT-04 | Compare exact steps and analytic curves. |
| `cold_room_door_cycle_simulator/browser.py` | CT-05 | Build the door timeline and heat view. |
| `cold_room_door_cycle_simulator/verification.py` | CT-06 | Connect offline trace replay and export. |

The input module freezes data shapes used by the engine. The reference code in tests reads those shapes and computes expected results independently. The server calls the engine and uses the same saved revision for inspection and export.

The current entry point starts the server and serves the scaffold page. Each planned module names its implementation ticket. See the [phase 1 plan](PROJECT-PLAN.md) for payload fields and hand-worked cases.
