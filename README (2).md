# UCS751 Modeling and Simulation – Assignment 1

| | |
|---|---|
| **Name** | Ishwanpreet Kaur |
| **Roll Number** | 102313053 |
| **Course** | UCS751 – Modeling and Simulation |
| **Assignment** | 1 |

## About

This repository has my solutions for Assignment 1 of UCS751. The topics covered are:

1. Discrete-event simulation of a single-server queue
2. Linear congruential generator, Hull–Dobell theorem and the KS test (plus why RANDU fails)
3. Non-uniform random variates: inverse transform, composition and acceptance–rejection
4. Petri net for mutual exclusion and a Rule 90 cellular automaton
5. Number of runs, terminating vs steady-state simulation, PERT bias and CRN

## Files

| File | What it is |
|---|---|
| `Assignment1_Solution.md` | Full written solution (opens directly on GitHub) |
| `Assignment1_Solution.pdf` | Same solution as a PDF |
| `assignment1.py` | Python script I used to check my hand calculations |

## Running the code

Only needs Python 3, no extra libraries:

```bash
python assignment1.py
```

It prints the queue simulation table, the LCG sequence and KS result, the generated variates, the Rule 90 grid and the run-count calculation, so each answer in the solution can be checked.
