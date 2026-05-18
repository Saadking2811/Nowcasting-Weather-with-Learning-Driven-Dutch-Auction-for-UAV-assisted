# Learning-Driven Dutch Auction for UAV-assisted Weather Nowcasting Task Offloading

> **AetherGrid** — Empirical implementation and extension of the incentive-compatible
> Dutch auction mechanism proposed by Demil, Abdmeziem & Challal (2024) for cooperative
> task offloading in UAV-assisted Volunteer Computing IoT systems.

---

## Abstract

Efficient task execution is critical in mission-driven Edge-Computing (EC)-based IoT
applications such as UAV-assisted weather nowcasting. Although UAV fleets improve the
resolution and responsiveness of short-term forecasts, their limited on-board computation
and battery life demand a cooperative task offloading strategy. Volunteer vehicular edge
networks, leveraging idle OBUs of nearby vehicles, offer scalable, low-cost resources.

To incentivize task offloading from UAVs to self-interested vehicles, this work
introduces a **distributed Dutch auction with second-price payments**. To overcome the
challenge of non-trivial task valuation, we embed **lightweight Q-learning agents** that
dynamically learn valuation policies.

Experiments demonstrate up to **−93% information revelation** vs sealed-bid auctions and
up to **−50% communication overhead** vs the best baseline, while preserving high social
welfare — further improved by RL.

**Keywords:** Task Offloading · Dutch Auction · Q-Learning · UAV · Volunteer Computing ·
Weather Nowcasting · H3 Spatial Partitioning · Edge Computing · Raft Leader Election

---

## Paper Reference

This repository implements and extends:

```bibtex
@article{demil2024dutch,
  title     = {Learning-Driven Dutch Auction for UAV-assisted
               Weather Nowcasting Task Offloading},
  author    = {Demil, Soumeya and Abdmeziem, Mohammed Riyadh
               and Challal, Yacine},
  year      = {2024},
  institution = {Ecole Nationale Superieure d'Informatique (ESI),
                 Algiers, Algeria}
}
```

| Author | Affiliation | Email |
|--------|-------------|-------|
| Soumeya Demil | ESI, Algiers, Algeria | hs_demil@esi.dz |
| Mohammed Riyadh Abdmeziem | ESI, Algiers, Algeria | m_abdmeziem@esi.dz |
| Yacine Challal *(Senior Member, IEEE)* | UDST, Doha, Qatar | yacine.challal@udst.edu.qa |

---

## Implementation Team — ESI 2SIL TEAM01

| Name | Role |
|------|------|
| **Namoune Saad Seif el islam** | Lead Implementation, Architecture Design |
| Bouguessa Wael | Simulation Engine, Backend |
| Boulacheb Hichem | Frontend Dashboard, Visualization |
| Nemamcha Oussama | Pipeline & Metrics Layer |
| Lebna Omar | Evaluation & Scenario Analysis |

**Supervisor:** Dr. Mohammed Riyadh Abdmeziem — *ESI, Algiers*

---

## Theoretical Foundations

### Theorem 1 — Truthfulness (Demil et al., 2024)

> The Dutch auction-based task offloading scheme is **truthful**: truthful reporting
> is a weakly dominant strategy for each vehicle under both single and multiple
> concurrent auctions.

*Proof sketch:* Single auction — truthful bidding wins with positive utility; earlier
signals give equal utility, later signals give negative utility. Multiple auctions —
ineligible auctions yield zero utility and are unaffected by current bids, so truthful
reporting is dominant in all eligible auctions simultaneously.

### Theorem 2 — Individual Rationality

> No vehicle incurs a negative utility by participating truthfully.
> If v_i >= π(Θ_m): winner with u_i = π(Θ_m) − v_i > 0. Otherwise u_i = 0.

### Theorem 3 — Computational Efficiency

> System complexity is linear in the number of tasks:
> O(max(max_b |Τ_i^active| · π^res, max_d |Τ_j|))

Each vehicle performs O(1) operations per price tick up to π^res.
Task owners collect only 2 signals per auction.

---

## System Architecture

```
+------------------------------------------------------------------+
|                    UAV Coordination Layer                        |
|  C1 [Leader, cols 0-3] <-- Raft Heartbeat --> C2 [Follower 4-7] |
|     Dutch Auction + Q-learning           Failover on timeout     |
+-----------------------------+------------------------------------+
                              | MQTT Pub/Sub (Event Sourcing log)
+-----------------------------v------------------------------------+
|              Processing Pipeline (Pipe-and-Filter)               |
| weather/raw -> [Validation] -> [Aggregation] -> [AlertService]   |
+-----------------------------+------------------------------------+
                              |
+-----------------------------v------------------------------------+
|             Vehicle Edge Layer  (OBU Nodes)                      |
|  +-----------+  +-----------+  +-----------+                    |
|  | Cell(2,2) |  | Cell(5,5) |  | Cell(6,3) |  ...              |
|  | V0,V1,V2  |  | V3,V4,V5  |  |   V8,V9   |                   |
|  +-----------+  +-----------+  +-----------+                    |
|                                                                  |
| Metamodel: CelluleH3 ---contient *---> VehiculeConnecte (OBU)   |
|            DroneCoordon. ---supervise *---> CelluleH3            |
+------------------------------------------------------------------+
```

**H3 Spatial Partitioning (ADR-7):** 8×8 grid, 130 m × 130 m cells.
Each cell is a logical computation unit for an **ensemble of OBU vehicles**,
consistent with Uber H3 spec. C1 supervises cols 0–3; C2 supervises cols 4–7.

---

## Dutch Auction Mechanism

Each task t_k triggers an auction A_k = (π_k^0, τ_k, Δ_k):

1. UAV coordinator broadcasts a **descending price** from π^res downward
2. Vehicle b_i accepts at first tick θ where **π_k(θ) ≥ v_i,k** (private valuation, learned by RL)
3. **Winner** receives second-price payment π_k(θ²), preserving truthfulness
4. Only **2 signals** revealed publicly → **PIRR ≈ 7%**

### Q-Learning Configuration

| Element | Specification |
|---------|---------------|
| State space | (D_k, R_k) → **9 states** (3 demand × 3 resource levels) |
| Action space | Bid ∈ {0, …, π^res=50} → **51 actions** |
| Reward (winner) | −|a − λ(D_k + R_k/C_i)| |
| Reward (loser) | −|a − π_k*| |
| Parameters | α=0.50, γ=0.90, ε-greedy, ε_min=0.05, ε_decay=0.997 |

---

## Experimental Results

Compared against VCG, Sealed-Bid, Bargain-Match, and Comb-Dutch baselines:

| Metric | Dutch+RL (Ours) | Sealed-Bid | Improvement |
|--------|-----------------|------------|-------------|
| PIRR | **≈7%** | 100% | **−93%** |
| Communication overhead | **Lowest** | High | **−50% vs BM** |
| Social welfare | Competitive | Competitive | Preserved + improved by RL |
| Allocation latency p50 | < 0.1 ms | — | SC-2 satisfied ✓ |
| Failover recovery (hb=200 ms) | < 2 s | — | SC-1 satisfied ✓ |
| RL reward convergence | Improving | Static | Truthfulness validated ✓ |

---

## 5 Evaluation Scenarios

| Scenario | Quality Attribute | Methodology |
|----------|------------------|-------------|
| **A — Availability (SC-1)** | Raft failover | Heartbeat sweep 100–800 ms; 800-trial Monte-Carlo |
| **B — Performance & Scalability (SC-2)** | Allocation latency | Fleet 10–200; p50/p95 latency + throughput |
| **C — RL Convergence** | Truthfulness (Thm. 1) | 2000 auctions; reward + welfare 60-step MA |
| **D — Security (SC-5) + Modifiability (SC-4)** | PIRR, overhead | 5 mechanisms; 1-param strategy swap |
| **E — QA Trade-offs (ATAM)** | All 5 attributes | Polar radar; 4 ATAM configurations |

---

## Figures

| File | Description |
|------|-------------|
| `figures/A_disponibilite.png` | Recovery time & availability % vs heartbeat interval |
| `figures/B_performance_scalabilite.png` | Latency distribution + allocation rate vs fleet size |
| `figures/C_convergence_rl.png` | Q-learning reward and social welfare convergence |
| `figures/D_securite_modifiabilite.png` | PIRR & overhead comparison across 5 mechanisms |
| `figures/E_conflits_qa.png` | ATAM polar radar of QA trade-offs (4 configurations) |

---

## Repository Structure

```
.
+-- README.md
+-- dutch_auction_rl_uav_nowcasting.ipynb    <- main research notebook
+-- figures/
    +-- A_disponibilite.png
    +-- B_performance_scalabilite.png
    +-- C_convergence_rl.png
    +-- D_securite_modifiabilite.png
    +-- E_conflits_qa.png
    +-- demo_architecture_final.png
    +-- demo_final.png
```

---

## Installation & Usage

```bash
# Core dependencies
pip install numpy matplotlib jupyter

# Optional: SUMO 1.26 for realistic urban mobility simulation
# https://sumo.dlr.de/docs/Downloads.php

# Run the research notebook
jupyter notebook dutch_auction_rl_uav_nowcasting.ipynb
```

The notebook auto-detects SUMO and falls back to bounded random-walk mobility.
All 5 scenarios execute sequentially, printing evaluation tables and saving figures.

---

## License

This implementation is provided for academic and research purposes.
All theoretical results and experimental methodology are attributed to:

> Demil, S., Abdmeziem, M. R., & Challal, Y. (2024).
> *Learning-Driven Dutch Auction for UAV-assisted Weather Nowcasting Task Offloading.*
> Ecole Nationale Superieure d'Informatique (ESI), Algiers, Algeria.

---

*AetherGrid — Module Architecture Logicielle, ESI 2SIL TEAM01, 2024–2025*
