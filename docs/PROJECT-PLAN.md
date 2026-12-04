# Cold Room Door Cycle Simulator

Phase 1 of [the program](https://github.com/jortega0033/cold-room-door-cycle-simulator/issues/8). This is a specification for the implementation tickets. The local scaffold is available now.

## Product requirements

| User need | First-release behavior | Evidence |
| --- | --- | --- |
| Compare door schedules | Simulate temperature history for entered model values | Changing the opening changes the worked run |
| Account for heat | Expose internal exchanges and door heat separately | Closed heat stays exactly ten in the example |
| Share a scenario comparison | Reopen the recorded run and its exact values | The saved revision reproduces its download |

## Technical design

### Runtime and boundaries

Python 3.12 standard library serves local HTML and JavaScript to Chrome on 127.0.0.1. The engine is a pure Python library used by the local HTTP adapter and the verification entry point. SQLite stores immutable input revisions and computed runs. A reopened result keeps the input revision and exact output.

Phase 1 uses entered synthetic model values, at most 12 compartments and 120 steps. It uses fixed capacities and conductances within each step. The workbench compares model runs.

### Core method

1. Represent each compartment by a positive heat capacity and a temperature. Symmetric links have nonnegative conductance. Door events select a known conductance to an ambient temperature. Split the timeline at door changes so each step has fixed parameters.
2. Take an implicit Euler step. For each compartment put heat capacity plus step times outgoing conductance on the diagonal, negative step times link conductance off the diagonal, and prior stored energy plus ambient forcing on the right. Solve the rational system using deterministic elimination and verify every equation residual.
3. Record each step's internal and door heat. Internal exchanges cancel pairwise. The closed-room total is the sum of heat capacity times temperature and remains exactly constant. For an open step its change equals the sum of step times door conductance times ambient minus new temperature. Use an independently set next state to derive prior states for exact step fixtures. Compare a one-room constant-door run with the analytic exponential.

### Data contracts

- Scenario has exact heat capacities, initial temperatures, symmetric links, door intervals, ambient temperature and a time-step policy.
- Run has per-step rational temperatures, door heat and balance, with source revision and time boundaries.

### Local workflow and failure boundaries

Open the closed two-compartment case and the door case, compare their heat balances and export both saved runs. Report validation as a field or operation error with a stable code. Validate an entire proposed write before publishing it. Use one transaction for related rows. Check a revision identifier on edits that replace a saved plan, configuration or run. Bound request size and require same-origin writes. Serve static assets from a fixed list. Export a reproduction input and the result using stable ordering.

## Verification fixtures

These are expected results for the future engine. The tests will keep the expected outputs independent of its implementation.

1. Two closed compartments with capacities one, link conductance one and step one start at 0 and 10. The next values are 10/3 and 20/3, and total heat remains ten.
2. One compartment with capacity two, ambient 20, opening conductance one and step one starts at four. It moves to 28/3.
3. For the same one-room case at time one, 64 equal steps give absolute error below 0.1 against 20 minus 16 times exp(-1/2). Halving the earlier step sizes decreases the error.

Match every exact next temperature and balance on 200 independent step cases. The closed two-compartment fixture returns 10/3 and 20/3.

## Phase 1 epic

[Issue #1](https://github.com/jortega0033/cold-room-door-cycle-simulator/issues/1) lists the finish line. Estimated effort is 88 engineer hours.

1. Match every exact next temperature and balance on 200 independent step cases. The closed two-compartment fixture returns 10/3 and 20/3.
2. Conserve signed heat exactly in closed runs and reconcile door heat in open runs. The analytic one-room error decreases under refinement and stays below 0.1 at 64 steps.
3. In offline Chrome, compare two door histories, inspect the heat balance, restart and export the same run values.
4. Run `python -m unittest discover -s tests` successfully on Linux and Windows with Python 3.12. Record the fixture totals and offline Chrome observations for the same revision.

| Order | Ticket | Depends on | Estimated hours |
| ---: | --- | --- | ---: |
| 1 | #2 CT-01 Define compartment and door inputs | The current scaffold | 13 |
| 2 | #3 CT-02 Build the conservative step equations | #2 CT-01 | 16 |
| 3 | #4 CT-03 Solve exact temperatures and heat traces | #3 CT-02 | 17 |
| 4 | #5 CT-04 Compare exact steps and analytic curves | #2 CT-01 | 16 |
| 5 | #6 CT-05 Build the door timeline and heat view | #4 CT-03 | 13 |
| 6 | #7 CT-06 Connect offline trace replay and export | #5 CT-04, #6 CT-05 | 13 |

Freeze the input format in CT-01. The engine follows CT-02 and CT-03. The reference work in CT-04 can start after the input format is fixed. The browser and verification tickets bring the results together.
