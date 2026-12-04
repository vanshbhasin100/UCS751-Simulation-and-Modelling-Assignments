# UCS751: Simulation And Modelling — Assignment 2

**Thapar Institute of Engineering & Technology (Deemed to be University)**

- **Submitted by:** Vansh Bhasin (`102303270`)
- **Program:** B.E Computer Engineering (4th Year)
- **Submitted to:** Dr. Prashant Singh Rana

---

## Contents
- [Assignment 2 PDF](./assignment_2.pdf)

## Summary of Solutions
1. **Question 1 — $(M, N)$ Periodic Review Inventory System ($M=12, N=4$):**
   - Complete 12-day simulation table (3 review cycles).
   - Average Ending Inventory = `3.8333 units/day`, Service Level = `81.25%` (`26/32`), Total 12-Day Cost = `₹648` (`₹360` ordering + `₹138` holding + `₹150` shortage).
   - Disadvantages vs. inherent limitations of simulation.
2. **Question 2 — Statistical Testing of PRNGs ($N=20$):**
   - Chi-Square Uniformity Test ($n=4, \alpha=0.05$): $\chi^2_0 = 1.60 < 7.815$ (fail to reject $H_0$).
   - Runs Up and Down Independence Test ($\alpha=0.05$): $a = 10$ runs, $Z_0 = -1.6684$ ($|Z_0| < 1.96$, fail to reject $H_0$).
   - Limitations of finite hypothesis tests and MT19937 advantages ($2^{19937}-1$ period, 623-D equidistribution).
3. **Question 3 — Special & Transformation Methods:**
   - Box–Muller Normal Generation: $Z_1 = -1.3471, Z_2 = -0.9787 \implies X_1 = 39.2232, X_2 = 42.1702$ for $N(50, 64)$.
   - Poisson Variate ($\alpha = 1.5$): $N = 3$ arrivals.
   - Weibull inverse transform $x = \alpha[-\ln(1-U)]^{1/\beta}$ and single-logarithm Erlang-$k$ convolution.
4. **Question 4 — Moore Machine, Petri Net Properties, and NaSch Traffic CA:**
   - 6-state Moore DFA $M = (Q, \Sigma, \delta, q_0, F)$ with transition and output table (including `₹5` change at $q_{25}$).
   - $k$-Boundedness, Safeness, Liveness, Deadlock, and Concurrency vs. Conflict.
   - Nagel–Schreckenberg 12-cell trace: final positions `cell 4 (v=3)`, `cell 7 (v=2)`, `cell 0 (v=3)` and phantom traffic jams.
5. **Question 5 — Batch Means, Antithetic Variates, and V&V:**
   - 95% CI for steady-state mean waiting time: `[2.8472, 3.3528]` minutes ($\bar{Y} = 3.1000, s = 0.3024$).
   - Proof of $\text{Var}[(X^{(1)} + X^{(2)})/2] = (\sigma^2/2)(1 + \rho)$ and monotonicity condition.
   - Verification vs. Validation and two concrete techniques for each.
