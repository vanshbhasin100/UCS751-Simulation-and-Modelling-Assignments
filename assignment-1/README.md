# UCS751: Simulation And Modelling — Assignment 1

**Thapar Institute of Engineering & Technology (Deemed to be University)**

- **Submitted by:** Vansh Bhasin (`102303270`)
- **Program:** B.E Computer Engineering (4th Year)
- **Submitted to:** Dr. Prashant Singh Rana

---

## Question 1: Discrete-Event Simulation of a Single-Server Queuing System

### a) Hand-Simulation Table

The first customer arrives at $t = 0$. Since it is a single-server FIFO queue:
- Arrival Time<sub><i>i</i></sub> = Arrival Time<sub><i>i</i>&minus;1</sub> + IAT<sub><i>i</i></sub>
- Service Start<sub><i>i</i></sub> = max(Arrival Time<sub><i>i</i></sub>, Service End<sub><i>i</i>&minus;1</sub>)
- Service End<sub><i>i</i></sub> = Service Start<sub><i>i</i></sub> + Service Time<sub><i>i</i></sub>
- Waiting Time<sub><i>i</i></sub> = Service Start<sub><i>i</i></sub> &minus; Arrival Time<sub><i>i</i></sub>
- Time in System<sub><i>i</i></sub> = Service End<sub><i>i</i></sub> &minus; Arrival Time<sub><i>i</i></sub>
- Server Idle Time<sub><i>i</i></sub> = max(0, Arrival Time<sub><i>i</i></sub> &minus; Service End<sub><i>i</i>&minus;1</sub>) (0 for Customer 1)

| Customer | Inter-arrival Time (min) | Arrival Time | Service Time (min) | Service Start Time | Service End Time | Waiting Time in Queue | Time in System | Server Idle Time |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| 1 | — | 0 | 4 | 0 | 4 | 0 | 4 | 0 |
| 2 | 3 | 3 | 5 | 4 | 9 | 1 | 6 | 0 |
| 3 | 2 | 5 | 3 | 9 | 12 | 4 | 7 | 0 |
| 4 | 5 | 10 | 2 | 12 | 14 | 2 | 4 | 0 |
| 5 | 1 | 11 | 6 | 14 | 20 | 3 | 9 | 0 |
| 6 | 4 | 15 | 3 | 20 | 23 | 5 | 8 | 0 |
| 7 | 6 | 21 | 4 | 23 | 27 | 2 | 6 | 0 |
| 8 | 2 | 23 | 3 | 27 | 30 | 4 | 7 | 0 |
| **Total** | **23** | — | **30** | — | — | **21** | **51** | **0** |

---

### b) Performance Metrics

1. **Average Waiting Time in Queue ($W_q$):**
   $$W_q = \frac{\text{Total Waiting Time}}{\text{Number of Customers}} = \frac{21}{8} = 2.625 \text{ minutes}$$

2. **Probability that an Arriving Customer Has to Wait (<i>P</i>(Wait)):**
   Customers 2 through 8 all waited in the queue (7 out of 8 customers):
   $$P(\text{Wait}) = \frac{7}{8} = 0.875 \quad (87.5\%)$$

3. **Average Time Spent in the System ($W$):**
   $$W = \frac{\text{Total Time in System}}{\text{Number of Customers}} = \frac{51}{8} = 6.375 \text{ minutes}$$

4. **Server Utilisation ($\rho$):**
   Total simulation duration is $30$ minutes, and the server had $0$ idle time (busy for all $30$ minutes):
   $$\rho = \frac{\text{Total Service Time}}{\text{Total Simulation Time}} = \frac{30}{30} = 1.0 \quad (100\%)$$

---

### c) Why Mean Queue Length Must Be Time-Weighted

In a discrete-event simulation, the queue length $L_q(t)$ is a continuous-time step function that changes only when an arrival or departure happens, and stays constant in between. 

If we just took a simple average of the queue length recorded at each event, every event would carry the same weight regardless of how long the system actually stayed in that state. For example, a queue of 5 customers that lasts for 0.1 minutes would count just as much as an empty queue that lasts for 10 minutes, which skews the result. Computing the time-weighted average integrates the area under the queue-length curve and divides by the total simulation time $T$:

$$
\bar{L}_q = \frac{1}{T} \int_0^T L_q(t)\,dt = \frac{\sum_{k} L_q(t_k)\,\Delta t_k}{T}
$$

This gives the true expected number of customers waiting in the queue at any random point in time.

---

## Question 2: Linear Congruential Generators (LCG) and Statistical Testing

Given $X_{n+1} = (9X_n + 5) \bmod 16$ with $X_0 = 3$.  
Here, $a = 9$, $c = 5$, and $m = 16$.

### a) Hull–Dobell Theorem Check

An LCG achieves a full period of $m = 16$ if and only if all three conditions hold:

1. **$\gcd(c, m) = 1$:**  
   $\gcd(5, 16) = 1$, since $5$ is prime and does not divide $16$. *(Condition satisfied)*

2. **$(a - 1)$ is divisible by every prime factor $p$ of $m$:**  
   Since $m = 16 = 2^4$, the only prime factor is $p = 2$.  
   $a - 1 = 9 - 1 = 8$, which is divisible by $2$. *(Condition satisfied)*

3. **If $4 \mid m$, then $4 \mid (a - 1)$:**  
   $4$ divides $m = 16$, and $4$ also divides $a - 1 = 8$. *(Condition satisfied)*

Because all three conditions are met, the generator achieves a **full period of $m = 16$**.

---

### b) First 8 Uniform Random Numbers

Using $X_{n+1} = (9X_n + 5) \bmod 16$ and $R(n) = \frac{X_n}{16}$:

| $n$ | Calculation | $X_n$ | $R(n) = X_n / 16$ |
| :---: | :--- | :---: | :---: |
| 1 | $(9 \times 3 + 5) \bmod 16 = 32 \bmod 16$ | 0 | **0.0000** |
| 2 | $(9 \times 0 + 5) \bmod 16 = 5 \bmod 16$ | 5 | **0.3125** |
| 3 | $(9 \times 5 + 5) \bmod 16 = 50 \bmod 16$ | 2 | **0.1250** |
| 4 | $(9 \times 2 + 5) \bmod 16 = 23 \bmod 16$ | 7 | **0.4375** |
| 5 | $(9 \times 7 + 5) \bmod 16 = 68 \bmod 16$ | 4 | **0.2500** |
| 6 | $(9 \times 4 + 5) \bmod 16 = 41 \bmod 16$ | 9 | **0.5625** |
| 7 | $(9 \times 9 + 5) \bmod 16 = 86 \bmod 16$ | 6 | **0.3750** |
| 8 | $(9 \times 6 + 5) \bmod 16 = 59 \bmod 16$ | 11 | **0.6875** |

---

### c) Kolmogorov–Smirnov (KS) Uniformity Test ($N = 5$, $\alpha = 0.05$)

- **Null Hypothesis ($H_0$):** The numbers $R(1), \dots, R(5)$ are uniformly distributed on $[0, 1]$.
- **Alternative Hypothesis ($H_1$):** The numbers are not uniformly distributed on $[0, 1]$.

Sorting the first five numbers in ascending order gives:  
$R_{(1)} = 0.0000,\; R_{(2)} = 0.1250,\; R_{(3)} = 0.2500,\; R_{(4)} = 0.3125,\; R_{(5)} = 0.4375$.

| $i$ | $R_{(i)}$ | $\frac{i}{N}$ | $\frac{i-1}{N}$ | $D^+ = \frac{i}{N} - R_{(i)}$ | $D^- = R_{(i)} - \frac{i-1}{N}$ |
| :---: | :---: | :---: | :---: | :---: | :---: |
| 1 | 0.0000 | 0.2000 | 0.0000 | 0.2000 | 0.0000 |
| 2 | 0.1250 | 0.4000 | 0.2000 | 0.2750 | -0.0750 |
| 3 | 0.2500 | 0.6000 | 0.4000 | 0.3500 | -0.1500 |
| 4 | 0.3125 | 0.8000 | 0.6000 | 0.4875 | -0.2875 |
| 5 | 0.4375 | 1.0000 | 0.8000 | **0.5625** | -0.3625 |

- $D^+ = \max(0.2000, 0.2750, 0.3500, 0.4875, 0.5625) = 0.5625$
- $D^- = \max(0, 0.0000) = 0.0000$
- $D = \max(D^+, D^-) = 0.5625$

**Conclusion:**  
Since $D = 0.5625 < D_{0.05, 5} = 0.565$, we **fail to reject $H_0$** at the $\alpha = 0.05$ significance level. (It passes by a very narrow margin, even though all five values fell below 0.5.)

---

### d) Failure of 1D-Passing Generators in Higher Dimensions (RANDU)

One-dimensional tests like KS or Chi-Square only check whether the individual numbers cover $[0, 1]$ evenly—they do not check for serial correlation between consecutive values $(R_i, R_{i+1}, R_{i+2})$. An LCG can look completely uniform in 1D while having strong linear dependencies across successive draws.

A well-known example is IBM's **RANDU** generator: $X_{n+1} = 65539 X_n \bmod 2^{31}$. Because $65539 = 2^{16} + 3$, any three consecutive outputs satisfy the linear relation:

$$
X_{n+2} - 6X_{n+1} + 9X_n \equiv 0 \pmod{2^{31}}
$$

When triplets $(R_n, R_{n+1}, R_{n+2})$ are plotted in 3D space, every single point lands on one of just **15 parallel 2D hyperplanes**, leaving huge empty voids in the unit cube. Any 3D Monte Carlo simulation using RANDU produces badly biased results despite passing basic 1D uniformity tests.

---

## Question 3: Non-Uniform Random Variate Generation

Given $U = \{0.20, 0.75, 0.40, 0.85, 0.15\}$.

### a) Inverse Transform Method (Exponential, $\lambda = 0.2\text{ min}^{-1}$)

The CDF of $\text{Exp}(\lambda)$ is:

$$
F(x) = 1 - e^{-\lambda x}, \quad x \ge 0
$$

Setting $U = F(x)$ and solving for $x$:

$$
U = 1 - e^{-\lambda x} \implies e^{-\lambda x} = 1 - U \implies x = -\frac{1}{\lambda}\ln(1 - U) = -5\ln(1 - U)
$$

Using $U(1), U(2), U(3)$:
- $U(1) = 0.20 \implies x_1 = -5\ln(1 - 0.20) = -5\ln(0.80) \approx \mathbf{1.1157\text{ min}}$
- $U(2) = 0.75 \implies x_2 = -5\ln(1 - 0.75) = -5\ln(0.25) \approx \mathbf{6.9315\text{ min}}$
- $U(3) = 0.40 \implies x_3 = -5\ln(1 - 0.40) = -5\ln(0.60) \approx \mathbf{2.5541\text{ min}}$

---

### b) Composition Method

The resolution time follows the mixture distribution:

$$
f(x) = 0.65\,f_1(x) + 0.35\,f_2(x)
$$

where $f_1 \sim \text{Uniform}(2, 6)$ and $f_2 \sim \text{Exp}(\text{mean} = 10)$.

1. **Select component using $U(4) = 0.85$:**  
   Since $0.85 > 0.65$, the ticket is a **complex issue** (Exp(mean = 10)).

2. **Generate variate using $U(5) = 0.15$:**  
   $$x = -10\ln(1 - 0.15) = -10\ln(0.85) \approx \mathbf{1.6252\text{ min}}$$

---

### c) Acceptance–Rejection Method

Target PDF: $f(x) = 3x^2$ on $[0, 1]$; Proposal PDF: $g(x) = 1$ on $[0, 1]$.

1. **Tightest bounding constant $c$:**
   $$c = \max_{x \in [0, 1]} \frac{f(x)}{g(x)} = \max_{x \in [0, 1]} \frac{3x^2}{1} = 3 \quad (\text{attained at } x = 1)$$

2. **Algorithm:**
   - **Step 1:** Generate $U_1 \sim U(0, 1)$ and set candidate $Y = U_1$ (since $g(x) = 1$).
   - **Step 2:** Generate $U_2 \sim U(0, 1)$ independently.
   - **Step 3:** Compute the acceptance ratio $\frac{f(Y)}{c\,g(Y)} = \frac{3Y^2}{3 \cdot 1} = Y^2$.
   - **Step 4:** If $U_2 \le Y^2$, accept and return $X = Y$; otherwise reject and go back to Step 1.

3. **Expected number of uniform random numbers per accepted variate:**  
   Each iteration has an acceptance probability of $\frac{1}{c} = \frac{1}{3}$, so it takes an average of $c = 3$ iterations to accept one variate. Since each iteration consumes $2$ uniform random numbers ($U_1$ and $U_2$), the expected total is:
   $$2 \times c = 2 \times 3 = \mathbf{6\text{ uniform random numbers}}$$

---

## Question 4: Parallel Process Modeling: Petri Nets and Cellular Automata

### a) Petri Nets & Mutual Exclusion

Let the two processes be $A$ and $B$ sharing a single mutex resource.

**Formal 5-tuple $\text{PN} = (P, T, F, W, M_0)$:**
- **Places ($P$):** $P_1$ (`A_idle`), $P_2$ (`A_CS`), $P_3$ (`B_idle`), $P_4$ (`B_CS`), $P_5$ (`mutex`)
- **Transitions ($T$):** $t_1$ (`A_enter`), $t_2$ (`A_exit`), $t_3$ (`B_enter`), $t_4$ (`B_exit`)
- **Arcs ($F$):**
  - $t_1$: $(P_1, t_1), (P_5, t_1), (t_1, P_2)$
  - $t_2$: $(P_2, t_2), (t_2, P_1), (t_2, P_5)$
  - $t_3$: $(P_3, t_3), (P_5, t_3), (t_3, P_4)$
  - $t_4$: $(P_4, t_4), (t_4, P_3), (t_4, P_5)$
- **Arc Weights ($W$):** $W(f) = 1$ for all $f \in F$
- **Initial Marking ($M_0$):** $M_0 = [1, 0, 1, 0, 1]^T$ (both processes idle, mutex available)

**Incidence Matrix $A$** (<i>A<sub>ij</sub></i> = <i>W</i>(<i>t<sub>j</sub></i>, <i>P<sub>i</sub></i>) &minus; <i>W</i>(<i>P<sub>i</sub></i>, <i>t<sub>j</sub></i>)):

$$
A = \begin{pmatrix}
-1 & 1 & 0 & 0 \\
1 & -1 & 0 & 0 \\
0 & 0 & -1 & 1 \\
0 & 0 & 1 & -1 \\
-1 & 1 & -1 & 1
\end{pmatrix}
$$

Rows: $P_1, P_2, P_3, P_4, P_5$; Columns: $t_1, t_2, t_3, t_4$.

**Mutual Exclusion Proof via Place Invariant:**  
Consider the vector $y = [0, 1, 0, 1, 1]^T$. Checking $y^T A$:

$$
y^T A = \begin{bmatrix} 0 & 1 & 0 & 1 & 1 \end{bmatrix} \begin{pmatrix}
-1 & 1 & 0 & 0 \\
1 & -1 & 0 & 0 \\
0 & 0 & -1 & 1 \\
0 & 0 & 1 & -1 \\
-1 & 1 & -1 & 1
\end{pmatrix} = \begin{bmatrix} 0 & 0 & 0 & 0 \end{bmatrix}
$$

Since $y^T A = \mathbf{0}^T$, $y$ is a place invariant, meaning $y^T M = y^T M_0$ for every reachable marking $M$:

$$
M(P_2) + M(P_4) + M(P_5) = 0 + 0 + 1 = 1
$$

Because token counts are non-negative integers ($M(P_i) \ge 0$), we always have:

$$
M(P_2) + M(P_4) \le 1
$$

Therefore, $M(P_2) = 1$ and $M(P_4) = 1$ can never hold at the same time—both processes cannot occupy their critical sections simultaneously.

---

### b) State-Space Explosion: Petri Nets vs. DFAs

A Deterministic Finite Automaton (DFA) has to represent the *entire global state* of a system explicitly. If you model $n$ concurrent processes, each with $k$ local states, the combined DFA needs to take their Cartesian product, resulting in up to $k^n$ states to capture every possible interleaving. As $n$ grows, the DFA blows up exponentially.

A Petri net avoids this structural blow-up by keeping state distributed across tokens in local places. Adding another concurrent process only adds its own local places and transitions, so the size of the Petri net model grows linearly (<i>O</i>(<i>n</i> &middot; <i>k</i>)) rather than exponentially.

---

### c) 1D Cellular Automaton (Wolfram's Rule 90)

Update rule: $s(i, t+1) = s(i-1, t) \oplus s(i+1, t)$ with periodic boundaries on a 9-cell grid (indices $0$ to $8$).

- **$t = 0$:** `[0, 0, 0, 0, 1, 0, 0, 0, 0]`
- **$t = 1$:** `[0, 0, 0, 1, 0, 1, 0, 0, 0]`
- **$t = 2$:** `[0, 0, 1, 0, 0, 0, 1, 0, 0]`
- **$t = 3$:** `[0, 1, 0, 1, 0, 1, 0, 1, 0]`

Note: At $t = 2$, cell 4 has $1 \oplus 1 = 0$; at $t = 3$, cells 1, 3, 5, 7 each see one `1` and one `0` neighbor.

**Why Synchronous Updates Require Double-Buffering:**  
In a synchronous CA, every cell at step $t+1$ must be computed strictly from the state of its neighbors at step $t$. If you update a single array in-place (say, left to right), cell $i$ gets overwritten with its new $t+1$ value before cell $i+1$ has a chance to read it. Cell $i+1$ would then mix $t+1$ (left) and $t$ (right) values, breaking synchronous semantics and distorting the pattern. Using two separate arrays (`current` for reading, `next` for writing) keeps the $t$ snapshot intact until every cell is updated.

---

## Question 5: Simulation Experiment Design, PERT Analysis, and Variance Reduction

### a) Run-Length & Precision

Given pilot run $n_0 = 40$, $\bar{X} = ₹3,450$, $s = ₹620$, $z_{0.975} = 1.96$, and desired half-width $h = ₹80$:

$$
n \ge \left(\frac{z_{\alpha/2} \cdot s}{h}\right)^2 = \left(\frac{1.96 \times 620}{80}\right)^2 = (15.19)^2 = 230.7361
$$

Rounding up, we need **$n = 231$ total simulation runs**.

**The Square-Root Law:**  
The confidence interval half-width scales as $h \propto \frac{1}{\sqrt{n}}$. Because of this square-root relationship, cutting the margin of error in half requires $4\times$ as many runs, and making the estimate $10\times$ more precise requires $100\times$ as many runs.

---

### b) Steady-State Simulation

- **Terminating vs. Steady-State Simulations:**  
  A *terminating* simulation has a natural, well-defined stopping event (e.g., a bank closing at 5:00 PM), and the starting state (like an empty lobby at 9:00 AM) is part of the real system's behavior. A *steady-state* simulation has no natural end; we want to estimate long-run average performance ($t \to \infty$), so starting empty introduces artificial *initialisation bias*.

- **Replication–Deletion Method:**  
  Run $R$ independent replications, discard the first $l$ observations (the warm-up period) from each run, and take the average of the remaining steady-state observations per replication to build a confidence interval.

- **Batch Means Method:**  
  Run a single very long simulation, discard one initial warm-up period, and split the remaining data into $k$ contiguous, equal-sized batches. The mean of each batch serves as a sample point for variance estimation.

- **Key Trade-off:**  
  Replication–Deletion throws away the warm-up period $R$ times (wasting $R \cdot l$ observations), whereas Batch Means only pays the warm-up penalty once. However, Replication–Deletion guarantees independent samples across runs, while Batch Means requires choosing a large enough batch size so that adjacent batch means aren't autocorrelated.

---

### c) PERT vs. Monte Carlo & Variance Reduction

- **Merge-Event Bias in PERT:**  
  Classical PERT calculates expected project completion time by adding up the *mean* durations along the single deterministic critical path. When multiple parallel paths merge into an activity, the actual time to reach that milestone is the *maximum* of the incoming path durations. Because $E[\max(X_1, X_2)] \ge \max(E[X_1], E[X_2])$, non-critical paths that occasionally run long and become critical are ignored, causing PERT to systematically **underestimate** the true expected project duration. Monte Carlo simulation samples random durations for *every* activity in each run and finds the actual longest path per run, naturally capturing path-switching and eliminating merge-event bias.

- **CRN with Dedicated, Synchronised Streams:**  
  When comparing two $(s, S)$ inventory policies, Common Random Numbers (CRN) introduces positive correlation (Cov(<i>X</i><sub>1</sub>, <i>X</i><sub>2</sub>) &gt; 0) so that $\text{Var}(X_1 - X_2) = \text{Var}(X_1) + \text{Var}(X_2) - 2\text{Cov}(X_1, X_2)$ decreases. If both policies share a single RNG stream, one policy might trigger an extra order and consume an extra random number for lead time—shifting all future random draws out of alignment and destroying the correlation. Using dedicated, synchronised streams (e.g., Stream 1 strictly for daily demand, Stream 2 strictly for lead times) ensures both policies experience the exact same external events in lockstep.
