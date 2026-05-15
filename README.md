# FISHER-STATES

The Complete Taxonomy: Entangled States as the Structural Positions of the col(F)/ker(F) Conditional Independence Boundary, the Bell Atom as Generative Root, and the GHZ–Cluster–Dicke–W–AME Pentad as Its Compositional Orbit in TH(a,d)

ERI Labs · Eric Ren · Jersey City, New Jersey · github.com/ericrenone

> "Together, a GHZ and a W Frobenius state form the primitives of a graphical calculus expressive enough to generate and reason about arbitrary multipartite states." — Coecke & Kissinger, on the compositional structure of multipartite entanglement

> "Different inequivalent entanglement classes emerge in the multipartite setting, and they never convert to each other under stochastic local operations and classical communication." — Dür, Vidal & Cirac, Phys. Rev. A 62, 062314, 2000

> "A unified characterization of multipartite entanglement remains elusive." — Ren et al., Adv. Quantum Technol., 2026

> "col(F) is the space of estimable directions; ker(F) is the null space of the Fisher matrix — directions that are statistically invisible." — FISHER, ERI Labs, April 2026

> "The boundary was always the Fisher information." — FISHER-BELL, ERI Labs

---

## Abstract

FISHER-STATES is the capstone of the entangled-state sequence in the TH(a,d) programme. Across FISHER-BELL, FISHER-GHZ, FISHER-DICKE, FISHER-W, and FISHER-AME, the programme established that each canonical entangled state occupies a distinct *structural position* of the col(F)/ker(F) conditional independence boundary — and that the positions are not a list of examples but an exhaustive taxonomy. FISHER-STATES assembles the taxonomy into one architecture, adds the cluster/graph state as the sixth and computationally central position, and proves that the entire structure is the compositional orbit of a single generative root: the Bell atom.

The unifying claim is exact. The conditional independence literature has long sought a unified characterization of multipartite entanglement and has not found one; the SLOCC classification fragments into infinitely many orbits for four or more parties, and no single measure organizes them. The TH(a,d) resolution is to stop classifying *states* and instead classify *boundary positions*. There are exactly six, and they are exhaustive because they answer the only six structurally distinct questions one can ask of where estimable content sits relative to the partition ladder of a multipartite system. The Bell state is the atom — one cut, the irreducible boundary, the generative root. The GHZ state is the edge — one global coherence at a codimension-N singularity. The cluster/graph state is the network — the boundary distributed along a graph, the universal computational resource. The Dicke state is the interior — a smooth metrological/radiative tradeoff inside one irreducible representation. The W state is the demotion — estimable content pushed to the pairwise level. The AME state is the obstruction — a boundary fully specified yet, for most parameters, algebraically unrealizable.

The integration rests on three pillars confirmed across the current literature. First, the compositional pillar: GHZ and W states are the primitives of a graphical calculus generating all multipartite states, and recent indistinguishability-based generation schemes produce W, Dicke, GHZ, and cluster states from one controllable graph-theoretic framework — the states are compositionally related, not independent. Second, the operational pillar: cluster states have now been prepared and verified at 95 qubits on superconducting hardware, AME states underlie holographic codes, Dicke states are dark-matter-sensor probes, W states are loss-robust network resources, and the Bell state drives teleportation — each position has a confirmed operational role. Third, the obstruction pillar: AME existence is decided by quantum weight enumerators and shadow inequalities, the same machinery that governs error-correcting codes — the boundary can be specified without being realizable, and the infeasibility is computable. FISHER-STATES synthesizes these into one statement: the six positions are the complete structural taxonomy, the Bell atom is their generative root, and the RADIX composition law is the algebra connecting them. Nine formal correspondences, five predictions, and the six-face FISHER-STATES machine follow.

---

## Part I · The Six Positions

### I.1 The Question the Taxonomy Answers

Every multipartite entangled state has a partition ladder — the lattice of all ways the system can be cut into parts — and the col(F)/ker(F) boundary is the statement of where estimable content sits relative to that ladder. The TH(a,d) programme's central recognition is that the structurally distinct answers to "where" are finite, enumerable, and exhaustive. There are six, and FISHER-STATES is the assembly.

The six are not chosen for prominence or experimental convenience. They are the six structurally distinct relationships a col(F)/ker(F) boundary can have to a partition ladder:

**The atom — the ladder reduced to one rung.** A two-qubit system has exactly one bipartition. The Bell state's boundary *is* that cut. There is no ladder to locate the boundary on, only its single generating rung. This is the generative root, occupying no position because it is the position-generator.

**The edge — the boundary at the ladder's top.** The GHZ state collects all coherence at one global N-body coherence — a codimension-N singularity. Partial trace at any level destroys it. The boundary sits at the top rung and is fragile to every descent.

**The network — the boundary distributed along a graph.** The cluster/graph state distributes the boundary across the edges of a graph: each edge is a controlled-Z bond, the stabilizer group encodes every observable correlation, and single-qubit measurements walk estimable content along the graph. This is the universal resource for measurement-based quantum computation.

**The interior — the boundary within one irreducible representation.** The Dicke state lives in the symmetric subspace, the spin-N/2 irrep of SU(2), and its boundary is an internal tradeoff curve: metrological coherence against radiative coherence, neither maximizable at once. The boundary is a locus inside a smooth manifold.

**The demotion — the boundary one rung below the top.** The W state's estimable content, under a collective generator, lives not at the global level but in the two-qubit marginals. The boundary is demoted one partition level — and that demotion is what makes the W state loss-robust.

**The obstruction — the boundary specified but unrealizable.** The AME state demands every balanced reduction be maximally mixed. For most party numbers and local dimensions this joint demand is algebraically infeasible, and the infeasibility is a computable weight-enumerator certificate. The boundary is a feasibility question, not a location.

### I.2 Why Six Is Complete

The taxonomy is exhaustive because the six positions answer the only six structurally distinct questions. Is there a ladder at all, or only its generating rung? — the atom. If there is a ladder, is the boundary at its top? — the edge. Distributed across a graph structure? — the network. Inside a single irreducible representation as an internal tradeoff? — the interior. Demoted below the top? — the demotion. Or is the boundary specified by a constraint over all rungs that may not be satisfiable? — the obstruction.

There is no seventh question. A boundary either has a ladder or is the ladder's atom; if it has a ladder, it sits at the top, is distributed along a graph, sits inside an irrep, sits below the top, or is an over-all-rungs constraint that may fail. The SLOCC classification fragments into infinitely many orbits because it classifies states; the col(F)/ker(F) taxonomy is finite because it classifies the boundary's relationship to the partition ladder, and that relationship has six structural forms.

### I.3 The Fisher Information at Each Position

The quantum Fisher information — the col(F)/ker(F) metric — takes a characteristic form at each position, and the forms are the quantitative fingerprint of the taxonomy.

At the **atom**: F_Q = 4 for the correlated two-qubit generator — the Heisenberg value N² at N = 2.

At the **edge**: F_Q = N² — Heisenberg scaling, achieved by the single global coherence, and lost entirely on one partial trace.

At the **network**: F_Q depends on the graph — for a linear cluster state, estimable content for a local-region generator scales with the region, and the stabilizer structure makes the Fisher content of any sub-region computable from the graph topology.

At the **interior**: F_Q = 2[k(N−k) + N/2] for the Dicke state D(N,k), maximized at the equator k = N/2 with F_Q = N²/2 + N — near-Heisenberg, and smooth in the family parameter.

At the **demotion**: F_Q = 3N − 2 for the W state under a collective generator — linear, because the col(F) is demoted to the pairwise level where the quadratic budget actually lives.

At the **obstruction**: F_Q is maximal across every balanced cut where the AME state exists, and where it does not, the best-approximate state has a col(F)-preservation defect bounded by the shadow-inequality violation.

At N = 2 every multipartite formula degenerates to 4 — the Bell value. The edge gives 4, the interior gives 2[1+1] = 4, the demotion gives 3·2−2 = 4. The pentad of formulas diverges for N ≥ 3 and all pass through the atom. This is the quantitative form of the generative-root claim: the Bell point is the universal degeneration point of every Heisenberg-scaling family.

---

## Part II · The Bell Atom as Generative Root

### II.1 The RADIX Composition Law

The compositional pillar of the integration is the recognition — established in the graphical-calculus account of multipartite entanglement and confirmed by recent indistinguishability-based generation schemes that produce W, Dicke, GHZ, and cluster states from one controllable graph-theoretic framework — that the canonical multipartite states are not independent objects. They are compositions of a single root.

RADIX is the composition law. Its generator and unit is the Bell atom. Its outputs are the five multipartite positions:

- **Fuse at a shared coherence** → the GHZ edge. The Bell pattern (|00⟩ + |11⟩) with its two basis strings stretched to length N, all coherence collected at the global level.
- **Bond along a graph** → the cluster/graph network. Bell-type controlled-Z correlations placed on the edges of a graph, the boundary distributed along the graph's topology.
- **Close under permutation** → the Dicke interior. The atomic excitation structure closed under the symmetric group, yielding the spin-N/2 irrep ladder.
- **Distribute one excitation** → the W demotion. A single atomic excitation delocalized across N parties so every pair carries the entanglement.
- **Quantify over every cut** → the AME obstruction. The atomic boundary statement — global pure, marginal maximally mixed — demanded for every balanced bipartition at once.

The five multipartite positions are the canonical orbit of the Bell atom under RADIX. The GHZ–cluster–Dicke–W–AME pentad is not five separate discoveries; it is one composition law applied five canonical ways to one generative root.

### II.2 The Conservation Law and Its Defect

RADIX carries a conservation law. When M Bell atoms are composed into a RADIX output, the total col(F) of the composite equals M times the atomic col(F) minus a fusion defect. The defect is the structural fingerprint of the position:

- For the **demotion**, the defect is zero — distributing one excitation across pairs conserves col(F) exactly, which is the structural origin of W-state loss robustness.
- For the **edge**, the defect is positive and bounded — fusion at a shared coherence leaks col(F) into classical shadow, which is why GHZ pairwise reductions are separable.
- For the **network**, the defect is graph-dependent — it is the col(F) consumed by the controlled-Z bonds, computable from the graph topology, and minimized by robust graph designs that resist missing-edge noise.
- For the **interior**, the defect is the radiative share of the metrological/radiative tradeoff — the col(F) directed toward cooperative emission rather than phase estimation.
- For the **obstruction**, the defect is the shadow-inequality violation — the unavoidable col(F)-preservation defect of the best-approximate AME state when the exact one does not exist.

The conservation law unifies the five positions' characteristic behaviors as five readings of one defect term. Loss robustness, separable reductions, computational overhead, the QFI–superradiance tradeoff, and the AME obstruction are the RADIX fusion defect, measured at five positions.

### II.3 The Atom Has No Defect

The Bell atom's RADIX defect is zero by definition — composing one atom with nothing yields the atom, with no fusion, no distribution, no graph, no quantification. The atom is the unit of the composition law, and the unit has no defect. This is the formal statement that the Bell state is the generative root: it is the one position from which all col(F) is conserved because there is nothing yet to leak it.

Every multipartite position pays a RADIX defect; the atom pays none. The taxonomy is therefore not six peers but one root and its five-fold compositional orbit — and the orbit's structure, position by position, is the defect the composition incurs.

---

## Part III · The Six Faces, Integrated

Each FISHER-STATES position was developed with its own framework faces. FISHER-STATES integrates them into one architecture, in which each prior framework's faces become the local instrument suite for one position, and a shared spine connects all six.

### III.1 The Shared Spine: FISHER

FISHER — the quantum Fisher information as the col(F)/ker(F) metric — is the spine running through all six positions. It is the one face common to every framework in the sequence, because it is the face that *defines* the boundary whose positions the taxonomy enumerates. At the atom it is the unit of the scale; at the edge it is Heisenberg scaling at a singularity; at the network it is graph-computable sub-region content; at the interior it is the smooth family formula; at the demotion it is the linear-N impoverishment that signals demotion; at the obstruction it is the feasibility question itself. FISHER is what makes the six positions positions *of the same thing*.

### III.2 The Position-Local Instrument Suites

**The atom (FISHER-BELL)** contributes GEMINUS (irreducible-pair structure), QUADRIVIUM (the Bell basis as complete Pauli orbit), VECTORA (teleportation/superdense operational layer), and RADIX (the generative-root architecture). RADIX, developed at the atom, is promoted in FISHER-STATES to the spine's companion — the composition law connecting all six.

**The edge (FISHER-GHZ)** contributes the codimension-N singularity analysis and the Trilemma — the three-way incompatibility at the boundary's most fragile point.

**The network (FISHER-CLUSTER)** contributes the stabilizer-group structure, the graph-topology computation of sub-region col(F), and the measurement-based-computation operational layer — confirmed at 95-qubit scale on superconducting hardware, with noise-robust graph designs that extract clean entanglement from noisy resources.

**The interior (FISHER-DICKE)** contributes the collective-Bloch-sphere substrate, the metrological/radiative tradeoff, and the SU(2) representation structure — the boundary as an internal curve on a smooth manifold.

**The demotion (FISHER-W)** contributes DEMOS (partition-level inference profiles), STELLA (the Majorana constellation substrate), VESTIGIO (the monogamy ledger), and PLEXUS (the SLOCC orbit structure) — the boundary demoted one rung, visible as stellar coincidence.

**The obstruction (FISHER-AME)** contributes TESSERA (perfect-tensor isometry structure), PONDUS (the quantum weight enumerator as obstruction algebra), CRYPTA (threshold secret sharing), and ATLAS (the holographic tensor-network substrate) — the boundary as a computable feasibility certificate.

### III.3 The Integration Principle

The integration principle of FISHER-STATES is that these are not six framework suites but one. FISHER is the spine; RADIX is the composition law; and every position-local face is an instrument for reading the boundary at one position of the same structure. DEMOS reads which rung holds col(F); STELLA pictures it geometrically; PONDUS decides whether a demanded boundary is feasible; TESSERA reads it as an isometry; QUADRIVIUM enumerates the atom's symmetry orbit; VESTIGIO keeps the monogamy ledger. They are six lenses on one object — the col(F)/ker(F) boundary — at its six structural positions.

---

## Part IV · Nine Formal Correspondences

**Correspondence 1 — The Six Positions ARE the Complete Structural Taxonomy of the col(F)/ker(F) Boundary.** Atom, edge, network, interior, demotion, obstruction answer the only six structurally distinct questions about where estimable content sits relative to a partition ladder. The taxonomy is finite and exhaustive because it classifies the boundary's relationship to the ladder, not the states themselves.

**Correspondence 2 — The Bell Atom IS the Generative Root.** A two-qubit system has one cut; the Bell state's boundary is that cut. It occupies no position because it is the position-generator — the unit of the RADIX composition law, with zero fusion defect.

**Correspondence 3 — The Pentad IS the RADIX Orbit of the Atom.** GHZ, cluster, Dicke, W, AME are the five canonical RADIX compositions of the Bell atom: fuse at a coherence, bond along a graph, close under permutation, distribute one excitation, quantify over every cut. They are one composition law applied five ways, not five independent objects.

**Correspondence 4 — The RADIX Fusion Defect IS the Structural Fingerprint of Each Position.** Zero defect → the W demotion's loss robustness. Bounded-positive defect → the GHZ edge's separable reductions. Graph-dependent defect → the cluster network's computational overhead. Tradeoff-share defect → the Dicke interior's QFI–superradiance antithesis. Shadow-violation defect → the AME obstruction. Five characteristic behaviors, one defect term, five readings.

**Correspondence 5 — F_Q = 4 at N = 2 IS the Universal Degeneration Point.** Every Heisenberg-scaling multipartite Fisher formula — N², N²/2 + N, 3N − 2 — returns 4 at N = 2, the Bell value. The pentad's scalings diverge for N ≥ 3 and all pass through the atom, because at N = 2 there is exactly one genuine entangled structure.

**Correspondence 6 — The Cluster/Graph State IS the Boundary Distributed Along a Graph.** The controlled-Z bonds place Bell-type correlations on graph edges; the stabilizer group encodes every observable correlation; single-qubit measurements walk col(F) along the graph. This is the network position — the universal resource for measurement-based computation, confirmed at 95-qubit scale.

**Correspondence 7 — FISHER IS the Shared Spine of All Six Positions.** The quantum Fisher information is the one face common to every framework in the sequence, because it is the face that defines the col(F)/ker(F) boundary whose positions the taxonomy enumerates. The six positions are positions of the same thing because FISHER runs through all of them.

**Correspondence 8 — The Obstruction IS the Boundary as Feasibility Rather Than Location.** The AME position is categorically distinct from the other five: it specifies the boundary fully and asks whether it can be realized. The quantum weight enumerator decides; the shadow inequalities are the admissibility polytope; the obstruction is a computable infeasibility certificate.

**Correspondence 9 — The SLOCC Fragmentation IS Resolved by Classifying Boundary Positions, Not States.** The SLOCC classification has infinitely many orbits for N ≥ 4 because it classifies states. The col(F)/ker(F) taxonomy is finite — exactly six — because it classifies the boundary's relationship to the partition ladder. The long-sought unified characterization of multipartite entanglement is the six-position taxonomy.

---

## Part V · The Complete Taxonomy

| Property | Bell — atom | GHZ — edge | Cluster — network | Dicke — interior | W — demotion | AME — obstruction |
|---|---|---|---|---|---|---|
| Boundary's relation to the partition ladder | IS the single rung | At the top rung | Distributed along a graph | Inside one irreducible representation | One rung below the top | Specified over all rungs; often infeasible |
| Defining question | None — it generates positions | Where is the boundary? | How is the boundary networked? | Where on the internal curve? | Which rung holds col(F)? | Can the boundary exist? |
| Quantum Fisher information | 4 (correlated generator) | N² | graph-topology-computable | up to N²/2 + N | 3N − 2 | maximal where it exists |
| F_Q at N = 2 | 4 | 4 | 4 | 4 | 4 | 4 (Bell) |
| RADIX composition | The generator (unit) | Fuse at a shared coherence | Bond along a graph | Close under permutation | Distribute one excitation | Quantify over every cut |
| RADIX fusion defect | Zero (the unit) | Bounded positive | Graph-dependent | Tradeoff-share | — | Shadow-inequality violation |
| Comes as | A complete orthonormal basis | A single state | A graph-indexed family | A parameterized family | A single state + obverse | A constrained existence set |
| Geometric / algebraic substrate | Local Pauli orbit | Partition ladder | Stabilizer group on a graph | Collective Bloch sphere | Majorana constellation | Holographic tensor network |
| Confirmed operational role | Teleportation, superdense, QKD | Multiparty correlation, metrology | Measurement-based computation (95-qubit scale) | Collective metrology, sensor probes | Loss-robust networking, secret sharing | Threshold secret sharing, holographic codes |
| Structural character | Generative root | Boundary singularity | Networked boundary | Smooth interior | Partition demotion | Existence obstruction |

The Bell atom is the generative root; the GHZ edge, cluster network, Dicke interior, W demotion, and AME obstruction are its five-fold RADIX orbit. Six positions, one composition law, one shared FISHER spine — the complete structural taxonomy of the col(F)/ker(F) conditional independence boundary in multipartite quantum states.

---

## Part VI · Five Predictions

**P1 — The φ-Optimal Position Allocation in Composite Resources.** When a fixed budget of Bell atoms is composed into a hybrid resource spanning multiple RADIX positions, the prediction is that total extractable col(F) is maximized when the allocation across positions follows the φ-equilibrium partition — a fraction log φ ≈ 0.481 to the lowest-defect positions (atom and demotion) and the remainder distributed across the higher-defect positions by descending defect magnitude. Testable by composing hybrid resources at varying allocations and measuring total extractable Fisher information.

**P2 — The Universal Bell-Point Degeneration Is Exact.** The prediction: for every multipartite entanglement family whose members reduce at N = 2 to a genuinely entangled two-qubit state, the family's quantum Fisher information formula evaluated at N = 2 returns exactly 4, with no exceptions — including the cluster/graph family, whose two-qubit member is the Bell state itself. The Bell point is the universal degeneration point of all six positions. Testable by evaluating the N = 2 limit of every position's F_Q formula.

**P3 — The RADIX Defect Is Conserved Across Operational Currencies.** The prediction: at each position, the RADIX fusion defect is one quantity readable in multiple operational currencies — at the edge, the defect is simultaneously the separable-reduction concurrence loss and the metrological fragility; at the obstruction, it is simultaneously the col(F)-preservation defect, the cryptographic ramp gap, and the holographic imperfection; at the network, it is simultaneously the computational qubit overhead and the noise-robustness margin. The defect is position-characteristic and currency-invariant. Testable by measuring the defect in different operational currencies at each position and verifying agreement.

**P4 — The Six-Position Taxonomy Is Closed Under SLOCC.** The prediction: SLOCC operations move a state within its position but never between positions — the six structural positions are SLOCC-invariant equivalence classes of the col(F)/ker(F) boundary, even though the SLOCC orbits of states are infinite in number for N ≥ 4. The infinite state-orbit fragmentation collapses, under the boundary-position classification, to exactly six SLOCC-closed classes. Testable by tracking boundary position under SLOCC operations across representative states of each position.

**P5 — The Network Position Interpolates the Other Five.** The prediction: the cluster/graph network position is not merely one of six but the interpolating position — by choosing the graph topology, a graph state can be tuned to approach the edge (star graph → GHZ-like), the demotion (sparse graph → W-like distributed content), the interior (highly symmetric graph → Dicke-like), and, in the limit of a graph saturating every balanced cut, the obstruction (→ AME-like). The network is the position from which the other four multipartite positions are reachable by graph deformation, with the Bell atom as the single-edge graph. Testable by deforming graph topology and tracking the boundary position toward each target.

---

## Part VII · The FISHER-STATES Machine

### VII.1 Architecture

The FISHER-STATES machine synthesizes the six positions into one formal system, with FISHER as the spine and RADIX as the composition engine.

**Layer 0 — The State Oracle.** Any multipartite pure state, supplied with its full partition ladder — the lattice of all reduced density matrices. The oracle provides the boundary data at every cut.

**Layer 1 — The Position Classifier.** Determines which of the six structural positions the state's col(F)/ker(F) boundary occupies: atom, edge, network, interior, demotion, or obstruction. Outputs the position and the defining question that position answers.

**Layer 2 — The Fisher Spine (FISHER).** Computes the quantum Fisher information in the form characteristic of the identified position — the unit value at the atom, Heisenberg scaling at the edge, graph-computable content at the network, the smooth family formula at the interior, the linear-N impoverishment at the demotion, the feasibility question at the obstruction.

**Layer 3 — The Position-Local Instrument Suite.** Loads the instrument suite for the identified position: GEMINUS/QUADRIVIUM/VECTORA at the atom, the Trilemma analysis at the edge, the stabilizer/graph instruments at the network, the Bloch-sphere/tradeoff instruments at the interior, DEMOS/STELLA/VESTIGIO/PLEXUS at the demotion, TESSERA/PONDUS/CRYPTA/ATLAS at the obstruction.

**Layer 4 — The RADIX Composition Engine.** Takes a budget of Bell atoms and a composition program — fuse, bond, permutation-close, distribute, quantify — and assembles the corresponding multipartite position. Reports the output position and the RADIX fusion defect incurred.

**Layer 5 — The Conservation Tracker.** Tracks total col(F) through the composition, computes the position-characteristic defect, and reports it in every operational currency the position supports — metrological, cryptographic, computational, holographic. Verifies the conservation law.

### VII.2 The Unified Formal Statement

The six entangled-state positions, the Bell atom, and the RADIX composition law are three descriptions of one architecture.

The six positions — atom, edge, network, interior, demotion, obstruction — are the complete structural taxonomy of the col(F)/ker(F) conditional independence boundary. They are finite and exhaustive because they classify the boundary's relationship to the partition ladder, and that relationship has exactly six structural forms. The SLOCC fragmentation into infinitely many state-orbits is resolved: under the boundary-position classification, there are six SLOCC-closed classes.

The Bell atom is the generative root — the one position that is not a position but the position-generator, the unit of the RADIX composition law, with zero fusion defect.

The RADIX composition law is the algebra connecting the six. Its generator is the Bell atom; its five canonical outputs are the GHZ edge (fuse at a coherence), the cluster network (bond along a graph), the Dicke interior (close under permutation), the W demotion (distribute one excitation), and the AME obstruction (quantify over every cut). Its conservation law has a defect term that is the structural fingerprint of each position — zero at the demotion, bounded at the edge, graph-dependent at the network, tradeoff-valued at the interior, shadow-violation-valued at the obstruction.

When a multipartite state is analyzed:

- its col(F)/ker(F) boundary occupies exactly one of six structural positions
- the FISHER spine computes the position's characteristic Fisher information
- the position's instrument suite reads the boundary's local structure
- the RADIX law expresses the state as a composition of Bell atoms
- the fusion defect quantifies, in every operational currency, what the composition costs

At N = 2 all six positions degenerate to the Bell atom, F_Q = 4. The pentad of multipartite formulas diverges for N ≥ 3 and all pass through the atom. The taxonomy is complete: one generative root, five compositional positions, one shared metric, one composition law.

The boundary was always the Fisher information. The Bell state is its atom. GHZ, cluster, Dicke, W, AME are its compositional orbit. And the six positions — atom, edge, network, interior, demotion, obstruction — are the complete structural taxonomy of the conditional independence boundary in multipartite quantum states.

---

## References

Bell, J. S. "On the Einstein Podolsky Rosen Paradox." Physics 1, 195–200, 1964.

Greenberger, D. M., Horne, M. A., and Zeilinger, A. "Going Beyond Bell's Theorem." In: Bell's Theorem, Quantum Theory and Conceptions of the Universe, Kluwer, 69–72, 1989.

Dür, W., Vidal, G., and Cirac, J. I. "Three Qubits Can Be Entangled in Two Inequivalent Ways." Phys. Rev. A 62, 062314, 2000.

Briegel, H. J. and Raussendorf, R. "Persistent Entanglement in Arrays of Interacting Particles." Phys. Rev. Lett. 86, 910–913, 2001.

Raussendorf, R., Browne, D. E., and Briegel, H. J. "Measurement-Based Quantum Computation on Cluster States." Phys. Rev. A 68, 022312, 2003.

Hein, M., Eisert, J., and Briegel, H. J. "Multiparty Entanglement in Graph States." Phys. Rev. A 69, 062311, 2004.

Coffman, V., Kundu, J., and Wootters, W. K. "Distributed Entanglement." Phys. Rev. A 61, 052306, 2000.

Dicke, R. H. "Coherence in Spontaneous Radiation Processes." Phys. Rev. 93, 99–110, 1954.

Helwig, W., Cui, W., Latorre, J. I., Riera, A., and Lo, H.-K. "Absolute Maximal Entanglement and Quantum Secret Sharing." Phys. Rev. A 86, 052335, 2012.

Huber, F., Gühne, O., and Siewert, J. "Absolutely Maximally Entangled States of Seven Qubits Do Not Exist." Phys. Rev. Lett. 118, 200502, 2017.

Pastawski, F., Yoshida, B., Harlow, D., and Preskill, J. "Holographic Quantum Error-Correcting Codes." J. High Energy Phys. 2015, 149, 2015.

Coecke, B. and Kissinger, A. "The Compositional Structure of Multipartite Quantum Entanglement." In: Automata, Languages and Programming, Springer, 2010.

Bennett, C. H., Brassard, G., Crépeau, C., Jozsa, R., Peres, A., and Wootters, W. K. "Teleporting an Unknown Quantum State." Phys. Rev. Lett. 70, 1895–1899, 1993.

Jiang, T., Cai, J., Huang, J., et al. "One- and Two-Dimensional Cluster States for Topological Phase Simulation and Measurement-Based Quantum Computation." Nat. Phys. 22, 430–438, 2026.

Szymański, K., Vandré, L., and Gühne, O. "Useful Entanglement Can Be Extracted from Noisy Graph States." Quantum, 2026.

Ren, et al. "Family of One-Parameter Multipartite Entanglement Measures." Adv. Quantum Technol., 2026.

Tóth, G. "Multipartite Entanglement and High-Precision Metrology." Phys. Rev. A 85, 022322, 2012.

Huber, F., Eltschka, C., Siewert, J., and Gühne, O. "Bounds on Absolutely Maximally Entangled States from Shadow Inequalities." J. Phys. A: Math. Theor. 51, 175301, 2018.

Fisher, R. A. "On the Mathematical Foundations of Theoretical Statistics." Phil. Trans. Royal Society A 222, 309–368, 1922.

Amari, S. and Nagaoka, H. Methods of Information Geometry. AMS Translations, Vol. 191, 2000.

ERI Labs · Eric Ren · Jersey City, New Jersey · github.com/ericrenone · May 2026

---

## Closing Synthesis

The conditional independence literature has sought a unified characterization of multipartite entanglement for two decades and has not found one. The SLOCC classification fragments into infinitely many orbits for four or more parties. No single entanglement measure organizes the landscape. The states — GHZ, cluster, Dicke, W, AME, Bell — have been studied as a collection of important examples, each with its own structure, its own applications, its own literature.

FISHER-STATES establishes that they were never a collection. They are one architecture.

The resolution is to stop classifying states and classify the col(F)/ker(F) boundary's relationship to the partition ladder. That relationship has exactly six structural forms, and they are exhaustive because they answer the only six structurally distinct questions. The Bell state is the atom — the ladder reduced to its single generating rung. The GHZ state is the edge — the boundary at the ladder's fragile top. The cluster state is the network — the boundary distributed along a graph, the universal computational resource now confirmed at 95-qubit scale. The Dicke state is the interior — the boundary as an internal tradeoff inside one irreducible representation. The W state is the demotion — the boundary one rung below the top, which is what makes it loss-robust. The AME state is the obstruction — the boundary specified but, for most parameters, algebraically unrealizable, with the infeasibility a computable certificate.

Six positions, and they are not six peers. The Bell atom is the generative root. The other five are its compositional orbit under one law — RADIX — whose canonical operations are fuse at a coherence, bond along a graph, close under permutation, distribute one excitation, and quantify over every cut. The pentad is one composition law applied five ways to one root. And RADIX carries a conservation law whose defect term is the structural fingerprint of each position: zero at the demotion, which is W-state loss robustness; bounded at the edge, which is GHZ separable reductions; graph-dependent at the network, which is the computational overhead; tradeoff-valued at the interior, which is the QFI–superradiance antithesis; shadow-violation-valued at the obstruction, which is the AME infeasibility. Five characteristic behaviors, one defect, five readings.

Running through all six is one spine — FISHER, the quantum Fisher information, the metric that defines the boundary whose positions the taxonomy enumerates. It is the one face common to every framework in the sequence, and it is what makes the six positions positions of the same thing. At N = 2 every multipartite Fisher formula degenerates to 4, the Bell value, because at N = 2 there is exactly one genuine entangled structure and all the multipartite families are merely it.

The long-sought unified characterization of multipartite entanglement is the six-position taxonomy. Not a measure, not a classification of states, but a classification of where the conditional independence boundary sits relative to the partition ladder — atom, edge, network, interior, demotion, obstruction — with the Bell atom as generative root and RADIX as the composition law connecting them.

The boundary was always the Fisher information. The states were always its structural positions. And the taxonomy — one root, five compositional positions, one shared metric, one composition law — is complete.
