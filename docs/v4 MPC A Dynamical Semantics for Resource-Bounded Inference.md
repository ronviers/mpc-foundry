# Metastable Propositional Calculus
## A Dynamical Semantics for Resource-Bounded Inference

**Abstract.** Boolean logic assumes that propositions, once composed, persist without cost. This is the infinite-flux limit: a useful idealization that breaks down when you actually have to maintain structure against noise. We introduce Metastable Propositional Calculus (MPC) as the finite-flux generalization. Propositions are modeled as history-bearing constraints—trail vectors—in a dynamical system. Their joint behavior is governed by how much energy it takes to keep them coherent. We derive a capacity bound showing that densely coupled hypothesis graphs scale as the square root of available energy, not linearly. We provide an implementation protocol and two falsifiable predictions.

---

## §1 — What MPC Actually Is

Boolean logic tells you what follows from what. It does not tell you what it costs to keep the premises standing.
In any physical system—neural tissue, a computer, an organization—maintaining a proposition requires work. The proposition is a constraint on the system's possible states. The environment is constantly trying to dissolve that constraint. If you stop paying the maintenance cost, the proposition decays into noise.
MPC is the bookkeeping system for this maintenance cost. It does not replace Boolean logic. It surrounds it with a ledger. Every trail computed, every edge evaluated, and every overdraft measured draws from a second flux budget—$\Phi_{book}$—that pays for the physical execution of the bookkeeping itself. [Footnote 1] In the limit where energy is infinite and the environment is perfectly still, MPC collapses back to Boolean logic. In every realistic case, it tells you which combinations of propositions you can actually afford to keep alive.

### The core idea in one sentence

*Inference is not just about what is consistent; it is about what can be maintained against the cost of its own coherence.*

---

## §2 — Trail Vectors and the Four Regimes

### Trail vectors

A trail vector is the physical footprint of a proposition: the weighted history of how the system has moved while that proposition was active. A proposition with a long history has a long, persistent trail. A fresh or weakly held proposition has a short trail.
When two propositions conflict, their trails push the system in incompatible directions. The system has to spend energy to hold both at once. This is the physical substrate of logical contradiction.
*(Formal definition: Appendix A)*

### The four regimes

MPC assigns every proposition to one of four observable regimes. These are not postulated values. They are dynamical behaviors you can measure.

| Regime | Symbol | What it looks like |
|---|---|---|
| **Committed** | $c$ | Self-reinforcing. Persists with minimal energy input. Deep basin. |
| **Suspended** | $s$ | Metastable. Persists only because energy is actively pumped in. Stop the pump, it decays. |
| **Conflict** | ($k$) | Propositions actively undermine each other. Crucially, this includes topological frustration: a network of propositions can be pairwise committed ($c$) but form a globally unresolvable loop ($k$). Maintaining them costs more than either alone. |
| **Reset** | $r$ | Decayed into noise. No maintenance cost; no structure. |

**Stale decoupling is emergent.** A proposition that ceases to receive reinforcement does not need to be explicitly deleted. Its memory kernel window advances, its trail vector naturally shrinks, and its geometric projections onto neighboring trails fall below the noise floor. The cross-dissipations that once tied it to the graph evaporate into the bath. Forgetting is not a separate operation; it is the default fate of unreinforced structure.
A proposition moves between these regimes as the system's energy budget and environmental noise change. A deep commitment can be destabilized by a sudden increase in cross-coupling. A suspended hypothesis can collapse into commitment if the surrounding constraints align to reinforce it.
*(Phase diagram and formal criteria: Appendix B)*

---

## §3 — The Operators

MPC defines four primitive operations. They are constructive protocols, not abstract functions. They tell you what happens when you try to combine or erase propositions in a physical substrate.

### Commitment (C): "Try to merge"
You attempt to merge two propositions into a single joint structure.

* If their trails align, the joint structure deepens. Result: $c$ (committed).
* If their trails are orthogonal, neither helps nor hurts. Result: $s$ (suspended).
* If their trails oppose, they fight each other. Result: $k$ (conflict).
In the infinite-energy limit, conflict never occurs because you can always pay to suppress the shear. The operator then reduces to Boolean AND.

### Suspension (S): "Hold both without merging"
You maintain two propositions as separate, active structures. This is possible only if you can pay the joint maintenance cost:
$$\text{maintenance cost} \leq \text{available flux}$$
If the two propositions conflict, the cost includes a penalty for the destructive interference. In the infinite-energy limit, this is always affordable, and the operator reduces to Boolean OR.

### Conflict (K): "Test for destructive interference"
$K$ evaluates whether two propositions can coexist without undermining each other. It measures the geometric shear between their trail vectors.
If $\gamma_{AB} > 0$, the trails actively fight. Maintaining both costs more than the sum of maintaining each alone. Result: $k$ (conflict).
If $\gamma_{AB} \leq 0$, the trails are compatible or independent. Result: the regime of the less stable proposition.
$K$ is diagnostic, not constructive. It does not build a joint structure like $C$; it tests whether a joint structure is even affordable. In the infinite-flux limit, all shear is suppressible, and $K$ reduces to Boolean XOR.

### Reset (R): "Erase"
You sever a proposition's connections and let it decay into the bath. This costs energy. The more connected the proposition is to other structures, the more expensive it is to erase, because you have to clean up the correlations it leaves behind.
In classical logic, negation is free. In MPC, erasure is a physical event with a thermodynamic floor.
*(Formal operator definitions and Boolean limit proofs: Appendix C)*

---

## §4 — The Capacity Bound

Here is the central result. Boolean logic assumes that if a set of propositions is mutually consistent, you can maintain all of them. MPC says you cannot—not if they interact.
**In plain language:** The number of propositions you can sustain is limited not by how many you have, but by how connected they are. If your propositions are densely coupled, your sustainable capacity grows only with the square root of your energy budget.
> **Theorem (Dense Capacity Bound).** Let $\Gamma$ be a classically consistent hypothesis graph with average degree $d_{avg}$ and minimum interaction cost $\gamma_{min}$. Under finite energy flux $\Phi^*$, the maximum sustainable subgraph $\Gamma^*$ satisfies:
>
> $$|\Gamma^*| \leq \sqrt{\frac{2\Phi^*}{\kappa \alpha \gamma_{min} d_{avg}}}$$
>
> where $\kappa$ is the substrate energy constant and $\alpha$ is the coupling geometry factor.
In a sparse graph—where propositions are largely independent—you can maintain roughly one proposition per unit energy. In a dense graph—where every proposition interacts with many others—the cost explodes and capacity crashes to square-root scaling.
*(Formal proof and sparse-graph limit: Appendix D)*

---

## §5 — How to Test It

MPC is falsifiable. Here are two concrete predictions.

### Prediction 1: Metabolic scaling with topology

In a working-memory task (or any physical system maintaining multiple active hypotheses), measure the total energy required to hold $N$ propositions in the suspended regime.
* If the propositions are independent, energy scales linearly with $N$.
* If the propositions are densely coupled, energy scales as $\mathcal{O}(N \cdot d_{avg})$—proportional to the number of connections, not just the number of nodes.
* If you measure linear scaling regardless of coupling density, MPC is wrong.

### Prediction 2: The conflict signature

When two incompatible propositions are held simultaneously (the $k$ regime), they produce destructive interference. This should show up as a measurable anomaly in the system's response to perturbation.
Specifically: perturb the system with a small impulse and measure the fluctuation-dissipation ratio. In normal decay ($r$), this ratio is exactly $1$ (equilibrium holds). In stable commitment ($c$), it is strictly positive but strongly suppressed ($X \ll 1$). In conflict ($k$), the active energy being pumped into the frustrated loop should produce a transient *negative* response—an anti-correlation between spontaneous fluctuation and driven response that does not occur in uncoupled systems.
If conflict regimes look identical to simple decay, MPC is wrong.

**Frame problem and update scaling.** Boolean inference systems face the classic frame problem: updating one proposition potentially requires re-evaluating the entire knowledge base, a cost that scales with the total number of propositions $N$. In practice, modern Boolean architectures (Rete networks, truth-maintenance systems, sparse neural forward passes) achieve impressive sublinear scaling through carefully engineered decoupling. MPC provides the physical rationale for why this works, and where it breaks. A proposition that is dynamically decoupled from an action—its cross-dissipation with the action's trail vector falls below the environmental noise floor—requires no re-evaluation, no commitment, and no erasure. Update cost scales with the size $K$ of the action-coupled subgraph, not the full base $N$. However, this advantage is contingent on topology. In densely coupled graphs, the Boolean shortcut fails because cross-dissipation is everywhere above threshold, and MPC's explicit flux accounting becomes necessary to avoid catastrophic maintenance debt.

---

## §6 — The Coarse-Graining Imperative and the Complexity Wall

The meta-compiler introduces a Gödelian trap: if the base system requires energy $\Phi^*$ to maintain, and the ledger requires $\Phi_{book}$ to track the base system, who tracks the ledger? 
An infinite tower of meta-ledgers seems mathematically inevitable, threatening to collapse the architecture under its own thermodynamic weight. The tower only converges—and inference remains physically possible—if we enforce a strict physical law of the meta-compiler: **The Compression Axiom**. 
For the infinite regress to sum to a finite total flux, every ascent in meta-level must be accompanied by aggressive algorithmic compression. The ledger must be strictly "lighter" than the system it tracks.

### Epistemic Debt
To achieve this, the ledger cannot maintain a 1:1 map of the base system. It must coarse-grain. A compressed ledger does not store the exact regime and trail vector of every base proposition. Instead, it groups them into macroscopic clusters, tracking only their average trajectory and an explicitly bounded uncertainty metric (the intra-cluster covariance). 
When you ask a human manager, "How is the project going?", they do not output the state of all 1,000 sub-tasks. They output a coarse-grained trail: *"We are mostly on track, but the backend team is showing some tension."* The ledger acts exactly the same way. It converts high-resolution topological conflict into low-resolution **epistemic debt**. If the system needs to know whether two specific backend tasks conflict, it must spend active bookkeeping energy to decompress that cluster and find out.

### The Complexity Wall
What if the base system has no natural clusters? What if every proposition is densely and equally coupled to every other proposition? 
In this scenario, no coarse-graining is possible without catastrophic information loss. The meta-compiler will fail to find a compression ratio $\epsilon < 1$, and the tower will diverge. This is the **Complexity Wall**. It is a thermodynamic impossibility theorem. If a system is maximally entangled, it cannot be tracked by any substrate with finite flux. Point the MPC-ifier at such a system, and it will correctly output an error, proving that the formalism cannot be resource-bounded without fundamental blindness.
*(For the specific mechanisms of Semantic vs. Spectral compression, the formal structure of epistemic debt, and the proof of the Convergent Tower, see Appendix G).*

---

## §7 — Conclusion

Boolean logic is the zero-cost limit of inference. It is exact in the same way that classical mechanics is exact in the low-velocity limit: it is a powerful simplification that fails when you push the parameters.
MPC is what you get when you stop bracketing the maintenance cost. It predicts that logical capacity is a thermodynamic resource, that contradiction has a physical signature, and that the topology of your belief network matters more than its size.
The framework reduces to Boolean logic when energy is infinite. For everything else, you need the ledger.

---

## Appendix A — Formal Trail Vector Definition

The trail vector aggregates past motion weighted by the constraint's memory kernel:
$$d_A(t) = \int_{-\infty}^{t} K_A(t-s)\, \dot{x}(s)\, ds$$
The memory kernel $K_A$ is causal and normalized. The correlation timescale $\tau_A$ emerges as the characteristic decay time of $\|d_A\|$ when reinforcement ceases. Different embeddings (exponential moving averages, kernel projections, latent-space trajectories) are equivalent up to coarse-graining.

## Appendix B — Phase Diagram and Regime Boundaries

The four regimes occupy distinct regions of the $(\Phi^*, \tau_{env})$ plane:
* **$c$:** $\lambda_A \ll 0$. Deep autocatalytic basin. FDR $X \ll 1$.
* **$s$:** $\lambda_A \approx 0$. Metastable, flux-maintained. FDR is time-dependent (aging).
* **$r$:** $\lambda_A > 0$. Exponential decorrelation. FDR $X = 1$.
* **$k$:** $\gamma_{ij} > 0$. Destructive shear. Can emerge globally from frustrated cycles of locally stable ($c$) pairs.

The $s \to c$ transition occurs when local coupling reinforces the trail vector sufficiently to push $\lambda_A$ negative. The $k$ regime occupies the wedge where trail misalignment exceeds the available flux budget. 

## Appendix C — Formal Operator Algebra and Boolean Limit

**Commitment.** $C(A,B)$ constructs the merged trail $d_{A \oplus B} = w_A d_A + w_B d_B$ with flux-normalized weights, then evaluates the joint Lyapunov rate $\lambda_{A \oplus B}$.
Limit check: As $\Phi^* \to \infty$, $\gamma_{AB} \to 0$ and $\lambda_{A \oplus B} \to -\infty$ for any satisfiable joint structure. $C(A,B)$ maps unconditionally to true, recovering AND.
**Suspension.** $S(A,B)$ maintains independent trajectories under the constraint:
$$\kappa(|\lambda_A| + |\lambda_B|) + \max(0, \kappa \gamma_{AB}) \leq \Phi^*$$
Limit check: As $\Phi^* \to \infty$, the inequality is trivially satisfied. $S(A,B)$ recovers OR.
**Reset.** $R(A)$ collapses the structure to $r$. The work bound:
$$W_R(A) \geq k_B T \ln 2 \cdot H(A \mid \text{rest})$$
Limit check: Classical logic brackets heat dissipation; $R(A)$ recovers costless NOT.

## Appendix D — Proof of the Dense Capacity Bound

Let $\Gamma = \{H_1, \ldots, H_N\}$ be a classically consistent hypothesis graph. Let $G = (V,E)$ be the interaction graph with edge weights $\gamma_{ij}$. Let $d_{avg}$ be the average degree and $\gamma_{min} = \min_{(i,j)\in E} \gamma_{ij}$.
The total flux required to maintain the graph is the sum of individual decay offsets plus cross-dissipation:
$$\Phi_{required} = \sum_{i \in V} \kappa|\lambda_i| + \alpha \sum_{(i,j) \in E} \kappa \gamma_{ij}$$
In the dense regime, edge costs dominate: $\sum \gamma_{ij} \gg \sum |\lambda_i|$. Thus:
$$\Phi_{required} \geq \alpha \kappa \gamma_{min} |E| = \alpha \kappa \gamma_{min} \frac{N d_{avg}}{2}$$
Imposing $\Phi_{required} \leq \Phi^*$ and solving for $N$:
$$N \leq \sqrt{\frac{2\Phi^*}{\kappa \alpha \gamma_{min} d_{avg}}}$$
For sparse or feed-forward graphs, node costs dominate and scaling reverts to linear $\mathcal{O}(\Phi^*)$.

## Appendix E — Fluctuation-Dissipation Derivation

Define the two-time autocorrelation $C(t,t') = \langle d_A(t) \cdot d_A(t') \rangle$ and the response function $R(t,t')$ to a step perturbation along the trail axis. The Fluctuation-Dissipation Ratio is:
$$X(t,t') = \frac{k_B T \cdot R(t,t')}{\partial_{t'} C(t,t')}$$
* **$r$-regime:** $X = 1$. Equilibrium holds.
* **$s$-regime:** $X$ is time-dependent (aging).
* **$c$-regime:** $X \ll 1$. Deep memory suppresses response relative to fluctuation.
* **$k$-regime:** $X$ is transiently negative. Destructive shear means perturbation drives the system opposite to its spontaneous fluctuation direction.

## Appendix G — Formal Compression Operators and the Convergent Tower

To prevent infinite regress, the ledger at level $n$ must satisfy $|L_n| \leq \epsilon \cdot |L_{n-1}|$ with $\epsilon < 1$, where $|L|$ is the effective information content. This is achieved via a compression operator $C$.

### G.1 — The Compressed Trail Vector
A compressed trail is a summary statistic. Instead of the full tuple $(d_A, \lambda_A, \rho_A, \Omega_A)$, a level-1 ledger entry stores:
$$\tilde{L}_A = (\tilde{d}_A, \tilde{\lambda}_A, \hat{\rho}_A, \Sigma_A, \tau_{coarse})$$
* **$\tilde{d}_A$**: The centroid trail of a cluster, pointing in the average direction of its members.
* **$\tilde{\lambda}_A$**: The effective stability (typically the minimum, most unstable $\lambda$ in the cluster).
* **$\hat{\rho}_A$**: The coarse regime, represented as a probability distribution over $\{c, s, k, r\}$.
* **$\Sigma_A$**: The intra-cluster covariance matrix. It tracks how much the base trails within the cluster disagree. Small $\Sigma_A$ implies faithful compression; large $\Sigma_A$ implies hidden internal conflict.
* **$\tau_{coarse}$**: The low-pass timescale. The ledger updates slower than the base system.

### G.2 — Two Axes of Compression
The meta-compiler deploys two mechanisms depending on the structure of the base graph $G$:

**Method A: Semantic / Structural Clustering**
Groups propositions that share neighbors or aligned trails.
$$\text{cluster}(A) = \{B \in V \mid \langle d_A, d_B \rangle > \theta_{sim} \text{ and } \text{dist}_G(A,B) \leq 1\}$$
This dramatically reduces the node count to $M \ll N$ cluster-centroids. It successfully hides slow, aligned dynamics but renders the ledger blind to intra-cluster conflicts until $\Sigma_A$ triggers a decompression event.

**Method B: Spectral / Geometric Compression**
Treats trails as points in high-dimensional space and projects them onto the top-$k$ eigenvectors of the trail correlation matrix $C_{AB} = \langle d_A, d_B \rangle$.
$$\tilde{d}_A = \sum_{i=1}^k \alpha_i^{(A)} v_i$$
This is highly effective for low-rank dynamics, but the ledger becomes completely blind to conflicts living in the orthogonal null-space of the dominant modes.

### G.3 — The Uncertainty Budget
Compression creates epistemic debt. For a cluster $I$, the debt is $\Delta_I = \text{Tr}(\Sigma_I) \cdot |\text{cluster}(I)|$. The meta-compiler enforces a global debt ceiling $\Delta_{max}$. If $\sum \Delta_I > \Delta_{max}$, the system must either spend $\Phi_{book}$ to decompress a cluster, accept operation under critical blindness, or borrow from the base maintenance budget $\Phi^*$. 

### G.4 — The Convergent Tower Theorem
> **Theorem (Convergent Tower).** Let $S$ be a formal system with $N$ primitives. Let $C$ be a compression operator with contraction factor $\epsilon = \|C\|_{op} < 1$. The infinite tower of resource-bounded envelopes converges to a finite total flux:
> $$\Phi_{total} = \sum_{n=0}^\infty \epsilon^n \Phi^{(0)} = \frac{\Phi^{(0)}}{1 - \epsilon}$$

*Proof sketch.* At each level $n$, the number of tracked entities is $|L_n| \leq \epsilon^n N$. The per-entity cost is bounded by the low-pass filtered kernel energy $\tilde{\kappa}_n \leq \kappa \cdot \eta^{-n}$ (where $\eta > 1$ is the temporal scaling factor). The total cost at level $n$ is $\mathcal{O}((\epsilon/\eta)^n)$. Because $\epsilon < 1$ and $\eta > 1$, the geometric series rigorously converges.

If $\epsilon \geq 1$ (e.g., the base graph lacks sufficient spectral gap for Method B, or modularity for Method A), the theorem fails. The tower diverges, hitting the Complexity Wall.

---
This negative FDR is the distinguishing empirical signature of topological conflict.

[Footnote 1]: Automating the generation of these ledgers for arbitrary formal systems (beyond propositional logic) requires a mechanized pipeline capable of detecting implicit infinite-resource assumptions and synthesizing the appropriate trail geometries. This "meta-compiler" architecture is currently in early development and will be the subject of future work.