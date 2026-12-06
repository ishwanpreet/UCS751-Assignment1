# UCS751 Modeling and Simulation – Assignment 1

**Name:** Ishwanpreet Kaur

**Roll No.:** 102313053

---

## Question 1: Single-Server Queue (Discrete-Event Simulation)

### (a) Hand simulation

How I filled the table:
- Arrival of customer i = arrival of customer (i−1) + IAT(i)
- Service starts at whichever is later: the customer's arrival or the end of the previous service
- Wait = Start − Arrival, Time in system = End − Arrival
- Server idle = Arrival − previous End (only when this is positive)

| Cust | IAT | Arrival | Service | Start | End | Wait in Queue | Time in System | Server Idle |
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| 1 | – | 0 | 4 | 0 | 4 | 0 | 4 | 0 |
| 2 | 3 | 3 | 5 | 4 | 9 | 1 | 6 | 0 |
| 3 | 2 | 5 | 3 | 9 | 12 | 4 | 7 | 0 |
| 4 | 5 | 10 | 2 | 12 | 14 | 2 | 4 | 0 |
| 5 | 1 | 11 | 6 | 14 | 20 | 3 | 9 | 0 |
| 6 | 4 | 15 | 3 | 20 | 23 | 5 | 8 | 0 |
| 7 | 6 | 21 | 4 | 23 | 27 | 2 | 6 | 0 |
| 8 | 2 | 23 | 3 | 27 | 30 | 4 | 7 | 0 |
| **Total** | | | **30** | | | **21** | **51** | **0** |

### (b) Performance measures

| Measure | Formula | Calculation | Result |
|---|---|---|---|
| Average waiting time in queue | ΣWq / N | 21 / 8 | **2.625 min** |
| Probability a customer waits | (no. who wait) / N | 7 / 8 (only customer 1 didn't wait) | **0.875** |
| Average time in system | ΣW / N | 51 / 8 | **6.375 min** |
| Server utilisation ρ | busy time / total time | 30 / 30 (simulation ends at t = 30) | **1.00 (100%)** |

Quick check: average time in system should equal average wait + average service, and 2.625 + 3.75 = 6.375 min, so the table is consistent.

The server is never idle between t = 0 and t = 30. Every customer shows up before the previous one is done, so the queue just keeps building. The average service time (3.75 min) is more than the average inter-arrival time (23/7 ≈ 3.29 min), so if we ran this for a long time the system wouldn't be stable.

### (c) Why the mean queue length has to be time-weighted

Q(t) is a step function. It only changes at events, and the gaps between events are not equal. If I just averaged the queue length at each event, a queue of 5 that lasts 0.1 min would count the same as a queue of 1 that lasts 20 min, which clearly gives a biased answer.

The right way is area under Q(t) divided by total time:

  Lq = (1/T) ∫ Q(t) dt = (1/T) Σ Qᵢ × (tᵢ₊₁ − tᵢ)

Here the area under Q(t) is the same as the total waiting time, so **Lq = 21 / 30 = 0.70 customers**. This also matches Little's law (Lq = λ·Wq). In a simulator we do this by keeping an "area" accumulator and updating it at every event using the time since the last event.

---

## Question 2: Linear Congruential Generator and Testing

Generator: X(n+1) = (9·X(n) + 5) mod 16, X(0) = 3, so a = 9, c = 5, m = 16.

### (a) Hull–Dobell theorem (full period)

| Condition | Check | OK? |
|---|---|:---:|
| 1. c and m are relatively prime | gcd(5, 16) = 1 | Yes |
| 2. (a − 1) divisible by every prime factor of m | m = 16 = 2⁴, only prime factor is 2; a − 1 = 8 is divisible by 2 | Yes |
| 3. If 4 divides m, then 4 divides (a − 1) | 16/4 = 4 and 8/4 = 2 | Yes |

All three hold, so the generator has **full period 16**. Every value 0–15 shows up once before it repeats.

### (b) First 8 random numbers, R(n) = X(n)/16

| n | X(n−1) | 9·X(n−1) + 5 | X(n) | R(n) |
|:---:|:---:|:---:|:---:|:---:|
| 1 | 3 | 32 | 0 | 0.0000 |
| 2 | 0 | 5 | 5 | 0.3125 |
| 3 | 5 | 50 | 2 | 0.1250 |
| 4 | 2 | 23 | 7 | 0.4375 |
| 5 | 7 | 68 | 4 | 0.2500 |
| 6 | 4 | 41 | 9 | 0.5625 |
| 7 | 9 | 86 | 6 | 0.3750 |
| 8 | 6 | 59 | 11 | 0.6875 |

### (c) Kolmogorov–Smirnov test on R(1)…R(5)

H₀: numbers are uniform on [0, 1]. H₁: they are not. α = 0.05, N = 5.

Sorted: 0.0000, 0.1250, 0.2500, 0.3125, 0.4375

| i | R(i) | i/N | i/N − R(i) | R(i) − (i−1)/N |
|:---:|:---:|:---:|:---:|:---:|
| 1 | 0.0000 | 0.2 | 0.2000 | 0.0000 |
| 2 | 0.1250 | 0.4 | 0.2750 | −0.0750 |
| 3 | 0.2500 | 0.6 | 0.3500 | −0.1500 |
| 4 | 0.3125 | 0.8 | 0.4875 | −0.2875 |
| 5 | 0.4375 | 1.0 | 0.5625 | −0.3625 |

D⁺ = 0.5625, D⁻ = 0.0000, so D = max(D⁺, D⁻) = 0.5625

**D = 0.5625 < D(0.05, 5) = 0.565, so we fail to reject H₀.** The numbers pass as uniform at α = 0.05.

One thing I noticed: this is really close to the critical value. All five numbers are below 0.44, which looks a bit suspicious, but with only 5 numbers the KS test doesn't have much power to catch it.

### (d) Passing 1-D tests but failing in higher dimensions (RANDU)

Chi-square and KS only look at the numbers one at a time, so they only check the marginal distribution. A generator can spread its numbers perfectly on [0, 1] and still have strong correlation between consecutive values. Marsaglia showed that for LCGs, overlapping k-tuples (R(i), R(i+1), …) lie on a small number of parallel hyperplanes.

IBM's RANDU, X(n+1) = 65539·X(n) mod 2³¹, is the famous example. Since 65539 = 2¹⁶ + 3, you can show that X(n+2) = 6·X(n+1) − 9·X(n) (mod 2³¹). This means every triple of consecutive numbers falls on just **15 planes** inside the unit cube. RANDU passes the 1-D tests easily but gives wrong answers in 3-D Monte Carlo work (integration, particle simulations etc.). That's why we also need serial or spectral tests in higher dimensions.

---

## Question 3: Non-Uniform Random Variate Generation

U = {0.20, 0.75, 0.40, 0.85, 0.15}

### (a) Inverse transform: Exponential with mean 5 (λ = 0.2)

1. F(x) = 1 − e^(−λx), x ≥ 0
2. Set F(X) = U → 1 − e^(−λX) = U → e^(−λX) = 1 − U
3. X = −(1/λ)·ln(1 − U) = **−5·ln(1 − U)**

| i | U(i) | 1 − U(i) | ln(1 − U) | X = −5 ln(1 − U) |
|:---:|:---:|:---:|:---:|:---:|
| 1 | 0.20 | 0.80 | −0.2231 | 1.1157 min |
| 2 | 0.75 | 0.25 | −1.3863 | 6.9315 min |
| 3 | 0.40 | 0.60 | −0.5108 | 2.5541 min |

(Since 1 − U is also Uniform(0,1), the shortcut X = −5 ln U works too. That gives 8.0472, 1.4384 and 4.5815 min.)

### (b) Composition method using (U4, U5) = (0.85, 0.15)

f(x) = 0.65·f₁(x) + 0.35·f₂(x), where f₁ = Uniform[2, 6] and f₂ = Exponential(mean 10).

- **Step 1 – choose the component using U4:** if U4 ≤ 0.65 it's a standard ticket, otherwise complex. U4 = 0.85 > 0.65, so this one is **complex**.
- **Step 2 – generate from that component using U5:** X = −10·ln(1 − 0.15) = −10·ln(0.85) = −10 × (−0.16252) = 1.6252

**Service time = 1.6252 min (complex ticket).** If X = −10 ln U is used instead, it comes out to 18.97 min.

### (c) Acceptance–rejection for f(x) = 3x² on [0, 1], g(x) = 1

**Bounding constant:** we need f(x) ≤ c·g(x) everywhere, so c = max 3x² = 3 (at x = 1). The tightest c is **3**.

**Acceptance condition:** accept Y if U ≤ f(Y)/(c·g(Y)) = 3Y²/3 = **Y²**.

Algorithm:
1. Generate Y ~ U(0, 1) (candidate from g)
2. Generate U ~ U(0, 1), independent of Y
3. If U ≤ Y², accept and return X = Y. Otherwise go back to step 1.

The chance of accepting on any trial is 1/c = 1/3, so the number of trials is geometric with mean c = 3.

**Expected trials per accepted value = 3.** Each trial uses 2 uniforms (Y and U), so on average we need **2c = 6 uniform random numbers** for one variate. (I also checked this with a quick simulation in `assignment1.py` and got about 3.00 trials.)

---

## Question 4: Petri Nets and Cellular Automata

### (a) Petri net for mutual exclusion

- **Places** P = {p1: A idle, p2: A in critical section, p3: mutex (resource free), p4: B idle, p5: B in critical section}
- **Transitions** T = {t1: A enters CS, t2: A exits CS, t3: B enters CS, t4: B exits CS}
- **Arcs** F = {(p1,t1), (p3,t1), (t1,p2), (p2,t2), (t2,p1), (t2,p3), (p4,t3), (p3,t3), (t3,p5), (p5,t4), (t4,p4), (t4,p3)}
- **Weights:** W(f) = 1 for every arc
- **Initial marking:** M0 = (p1, p2, p3, p4, p5) = (1, 0, 1, 1, 0), i.e. both processes idle and the resource is free

**Incidence matrix A = Post − Pre** (rows = places, columns = transitions):

| | t1 | t2 | t3 | t4 |
|---|:---:|:---:|:---:|:---:|
| p1 (A idle) | −1 | +1 | 0 | 0 |
| p2 (A in CS) | +1 | −1 | 0 | 0 |
| p3 (mutex) | −1 | +1 | −1 | +1 |
| p4 (B idle) | 0 | 0 | −1 | +1 |
| p5 (B in CS) | 0 | 0 | +1 | −1 |

**Place invariant:** we need y with yᵀA = 0. Taking y = (0, 1, 1, 0, 1):
- t1: 1(+1) + 1(−1) = 0
- t2: 1(−1) + 1(+1) = 0
- t3: 1(−1) + 1(+1) = 0
- t4: 1(+1) + 1(−1) = 0

For any firing sequence σ, M = M0 + A·σ, so yᵀM = yᵀM0 + yᵀA·σ = yᵀM0. That means for every reachable marking:

  M(p2) + M(p3) + M(p5) = 0 + 1 + 0 = 1

Token counts can't be negative, so **M(p2) + M(p5) ≤ 1**. A and B can never be in the critical section together, so mutual exclusion holds.

(Two more invariants, (1,1,0,0,0) and (0,0,0,1,1), show that each process is always in exactly one of its two states.)

### (b) State-space explosion: Petri nets vs DFAs

A DFA has a single global state. To model n concurrent processes with k local states each, we need the product automaton, which can have up to kⁿ states. This blows up exponentially, e.g. 10 processes with 3 states each gives 3¹⁰ = 59,049 states.

In a Petri net, each process is its own small subnet, and the global state is just the marking spread across all places. The size of the net grows roughly linearly (about n·k places). Concurrency is built in, since independent transitions can fire without us writing out every interleaving, and shared resources are just extra places. The reachability graph can still get big, but the model itself stays compact.

### (c) Rule 90 CA, 9 cells, periodic boundary

Rule: s(i, t+1) = s(i−1, t) XOR s(i+1, t). Cells are numbered 0–8.

| t | c0 | c1 | c2 | c3 | c4 | c5 | c6 | c7 | c8 |
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| 0 | 0 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 |
| 1 | 0 | 0 | 0 | 1 | 0 | 1 | 0 | 0 | 0 |
| 2 | 0 | 0 | 1 | 0 | 0 | 0 | 1 | 0 | 0 |
| 3 | 0 | 1 | 0 | 1 | 0 | 1 | 0 | 1 | 0 |

Working:
- t = 1: only c3 (c2⊕c4 = 0⊕1) and c5 (c4⊕c6 = 1⊕0) become 1
- t = 2: c4 = c3⊕c5 = 1⊕1 = 0, while c2 and c6 become 1
- t = 3: c1, c3, c5, c7 become 1

This is the start of the Sierpinski triangle. The pattern hasn't hit the edges yet, so the periodic boundary doesn't change anything up to t = 3.

**Why double-buffering is needed:** every cell has to update at the same time using the old values from time t. If I update in place with a single array, cell i+1 would read the *new* value of cell i (from t+1) instead of its value at t. That gives wrong answers and the result would depend on the scan order. For example, going from t = 0 to t = 1, if c3 is updated to 1 first and then c4 = c3⊕c5 is computed, we'd get 1 instead of 0. So we read from a "current" array, write into a "next" array, and swap them after each step.

---

## Question 5: Experiment Design, PERT and Variance Reduction

### (a) Number of runs needed

Pilot: n₀ = 40, x̄ = ₹3,450, s = ₹620. Required half-width E = ₹80, z = 1.96.

  n = (z·s / E)² = (1.96 × 620 / 80)² = (15.19)² = 230.74

**Rounding up, n = 231 runs in total, so about 191 more runs after the pilot.**

**Square-root law:** the half-width is E = z·s/√n, so precision only improves with √n. Halving the error needs 4× the runs, and one extra decimal place (10× smaller error) needs 100× the runs. Here, going from 40 runs (E ≈ 1.96×620/√40 ≈ ₹192) down to ₹80 needs about 5.8 times more runs.

### (b) Terminating vs steady-state simulation

| | Terminating | Steady-state (non-terminating) |
|---|---|---|
| Meaning | Has a natural end event; starting conditions matter | Runs indefinitely; we care about long-run behaviour |
| Example | Bank open 9 am–5 pm, a single project | 24/7 call centre, factory running non-stop |
| Analysis | Independent replications, each from the same start | Need to remove initialisation (warm-up) bias |

**Replication–Deletion:** do several independent runs, find a warm-up period (e.g. using Welch's method), throw away the data before it in each run, and average the rest. Each run gives one independent observation for a t-confidence interval.

**Batch Means:** do one long run, remove the warm-up once, then split the rest into k equal batches. The batch averages are treated as roughly independent observations.

**Trade-off:** replication–deletion gives truly independent observations but wastes the warm-up period in every run. Batch means pays the warm-up cost only once, but the batches are autocorrelated, so the batch size has to be big enough, otherwise the confidence interval comes out too narrow.

### (c) PERT merge-event bias, Monte Carlo and CRN

**Merge-event bias:** classical PERT finds the critical path using expected activity times and assumes the project time is just the sum along that one path. But wherever paths merge, the event time is the *max* of the path times, and E[max(X, Y)] ≥ max(E[X], E[Y]). A near-critical path can run late and become the critical one. So PERT keeps underestimating the expected project time and is too optimistic about deadlines.

**Monte Carlo fix:** in each replication, sample every activity time from its distribution and compute the actual longest path, taking the max at every merge node. After many runs we get the real distribution of project time, its true mean, the probability of meeting a deadline, and a criticality index for each activity.

**CRN with dedicated streams:** when comparing two (s, S) policies, we want the cost difference to come from the policy and not from different luck. CRN uses the same random numbers for both, which creates positive correlation, so

  Var(X₁ − X₂) = Var(X₁) + Var(X₂) − 2Cov(X₁, X₂)

goes down. The catch is that the two policies use the random numbers differently. They order at different times, so a different number of lead-time draws happen. With one shared stream the numbers would drift out of sync, and day 10's demand under policy 1 would use a different U than under policy 2. So each source of randomness (demand, lead time) gets its own dedicated stream, which makes sure the same random number always drives the same event in both systems.
