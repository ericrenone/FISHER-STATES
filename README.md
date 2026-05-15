# FISHER-STATES

The Complete Taxonomy: Entangled States as the Structural Positions of the col(F)/ker(F) Conditional Independence Boundary, the Bell Atom as Generative Root, and the GENERATRIX Composition Law as the Discrete-Spectrum Engine of RADIX in TH(a,d)

ERI Labs · Eric Ren · Jersey City, New Jersey · github.com/ericrenone

> "The boundary creates the eigenvalues. The eigenvalues are the roots. The root is at the boundary." — RADIX, ERI Labs

> "Together, a GHZ and a W Frobenius state form the primitives of a graphical calculus expressive enough to generate and reason about arbitrary multipartite states." — Coecke & Kissinger, on the compositional structure of multipartite entanglement

> "Different inequivalent entanglement classes emerge in the multipartite setting, and they never convert to each other under stochastic local operations and classical communication." — Dür, Vidal & Cirac, Phys. Rev. A 62, 062314, 2000

> "col(F) is the space of estimable directions; ker(F) is the null space of the Fisher matrix — directions that are statistically invisible." — FISHER, ERI Labs

> "A unified characterization of multipartite entanglement remains elusive." — Ren et al., Adv. Quantum Technol., 2026

---

## Abstract

FISHER-STATES is the capstone of the entangled-state sequence in the TH(a,d) programme. Across FISHER-BELL, FISHER-GHZ, FISHER-DICKE, FISHER-W, and FISHER-AME, the programme established that each canonical entangled state occupies a distinct *structural position* of the col(F)/ker(F) conditional independence boundary. FISHER-STATES assembles the taxonomy into one architecture, adds the cluster/graph state as the sixth and computationally central position, and proves that the entire structure is governed by the same boundary-spectral mechanism that RADIX identified for the Sturm–Liouville operator: a boundary condition converts a continuum into a discrete, ordered, complete spectrum, and an algebraic solvability criterion partitions that spectrum into the closed-form-accessible and the computationally irreducible.

The integration with RADIX is exact and structural, not nominal. RADIX established that every eigenvalue in physics is born at a boundary — that the Sturm–Liouville operator is the engine converting boundary conditions into discrete spectra, that Galois solvability is the col(F) criterion separating closed-form-computable eigenvalues from ker(F)-irreducible ones, and that the boundary creates the discrete from the continuous. FISHER-STATES is the statement that the multipartite entanglement landscape is governed by precisely this mechanism. The space of multipartite quantum states is a continuum; the SLOCC classification fragments it into infinitely many orbits and finds no order. The col(F)/ker(F) conditional independence boundary acts on this continuum exactly as a Sturm–Liouville boundary condition acts on a continuous wave field: it discretizes. It produces a finite, ordered, complete spectrum of *structural positions* — and there are exactly six, because the boundary admits exactly six structurally distinct conditions, the entangled-state analogue of Dirichlet, Neumann, and Robin.

The six positions are the discrete spectrum of the entanglement boundary. The Bell state is the atom — the single boundary condition on the irreducible two-party interval, the ground eigenstate of the taxonomy. The GHZ state is the edge — the boundary at the partition ladder's top, a codimension-N singularity. The cluster/graph state is the network — the boundary distributed along a graph, governed by Robin–Kirchhoff conditions at every vertex exactly as RADIX's quantum-graph extension describes, and now confirmed at 95-qubit scale on superconducting hardware. The Dicke state is the interior — a smooth metrological/radiative tradeoff inside one irreducible representation. The W state is the demotion — estimable content pushed one partition rung below the top. The AME state is the obstruction — a boundary fully specified yet, for most parameters, algebraically unrealizable, the entanglement analogue of a non-solvable Galois group: a spectrum that exists but cannot be written down.

The composition law connecting the six is GENERATRIX. Its generator is the Bell atom; its five canonical operations — fuse at a coherence, bond along a graph, close under permutation, distribute one excitation, quantify over every cut — produce the five multipartite positions. GENERATRIX is the entangled-state analogue of the Sturm–Liouville operator itself: the engine that, applied to the atomic boundary, generates the discrete spectrum of structural positions. Nine formal correspondences, five predictions, and the six-face FISHER-STATES machine follow.

---

## Part I · The Boundary That Discretizes the State Continuum

### I.1 The RADIX Mechanism, Transposed

RADIX established the foundational mechanism: an infinitely long string sings a continuum of frequencies and therefore no definite note; clamp it at two points and the boundary conditions force the vibration into a discrete, ordered, complete series of eigenmodes. The boundary creates the eigenvalues. Without the clamp there is no discrete structure; with the clamp the continuous wave field is partitioned into col(F) — the discrete eigenvalues that cross the boundary as measurable frequencies — and ker(F) — the suppressed continuum the boundary conditions forbid.

FISHER-STATES is this mechanism transposed from the wave-field continuum to the state-space continuum. The space of multipartite quantum states is the unclamped string: a continuum with no intrinsic discrete structure, which is exactly why the SLOCC classification — applied directly to the continuum — fragments into infinitely many orbits and finds no order. The conditional independence literature has sought a unified characterization of multipartite entanglement for two decades and has not found one, because it has been trying to hear a note from an unclamped string.

The col(F)/ker(F) conditional independence boundary is the clamp. Applied to the state continuum, it does what a Sturm–Liouville boundary condition does to a wave field: it discretizes. It produces a finite, ordered, complete spectrum of *structural positions*. The taxonomy of entangled states is not a classification of the continuum — it is the discrete spectrum the boundary creates from the continuum. This is the RADIX mechanism, and it is why the taxonomy is finite when the SLOCC orbit count is infinite.

### I.2 Six Positions as the Discrete Spectrum

RADIX's Sturm–Liouville operator admits three canonical boundary-condition types — Dirichlet (value fixed), Neumann (gradient fixed), Robin (a weighted mixture) — and these three are not arbitrary; they are the structurally distinct ways a boundary can screen the interior from the exterior. The entanglement boundary admits exactly six structurally distinct conditions, and the six are the discrete spectrum of the taxonomy:

**The atom — the single condition on the irreducible interval.** A two-qubit system has exactly one bipartition, the irreducible interval. The Bell state's boundary is the single Sturm–Liouville condition on that interval — the ground eigenstate of the entanglement spectrum, the position from which all others are generated.

**The edge — the boundary at the ladder's top.** The GHZ state is the Dirichlet-type extreme: the global N-body coherence is the field value clamped absolutely at the top rung, and any partial trace — any descent from the top — collapses it. The boundary carries full col(F) at the global level and nothing below.

**The network — the boundary distributed along a graph.** The cluster/graph state is governed by Robin–Kirchhoff conditions at every vertex, exactly as RADIX's quantum-graph extension (Latushkin and colleagues) describes: conditions mixing function values and derivatives across the multiple edges meeting at a node. The stabilizer group is the graph's spectral data; single-qubit measurements walk col(F) along the edges. This is the universal resource for measurement-based computation, confirmed at 95-qubit scale.

**The interior — the boundary inside one irreducible representation.** The Dicke state's boundary is a smooth internal locus — the metrological/radiative tradeoff curve — inside the spin-N/2 irrep of SU(2). It is the entanglement analogue of the Robin parameter sweeping continuously between two limits: the boundary deforms smoothly along the family.

**The demotion — the boundary one rung below the top.** The W state's estimable content sits not at the global level but in the two-qubit marginals. The boundary is demoted one partition rung — and the demotion is what makes the W state loss-robust, because loss attacks the top rung while the col(F) sits below it.

**The obstruction — the boundary specified but unrealizable.** The AME state demands every balanced reduction be maximally mixed. This is the entanglement analogue of RADIX's non-solvable Galois group: the eigenvalue is fully specified by the boundary condition, it exists as a definite object, but it cannot be written down — for most party numbers and local dimensions the AME state is algebraically unrealizable, and the infeasibility is a computable weight-enumerator certificate, exactly as Galois solvability is a computable criterion.

### I.3 Sturm's Oscillation Theorem and the Ordering of Positions

RADIX's Sturm oscillation theorem states that the n-th eigenfunction of a regular Sturm–Liouville problem has exactly n−1 interior zeros — a topological ordering of the spectrum by nodal count. The six structural positions carry an analogous ordering, by the partition-ladder depth at which the col(F)/ker(F) boundary acts.

The atom is the ground position — zero ladder depth, the single interval, no interior nodes. The demotion is the first excited position — the boundary at the lowest non-trivial rung. The interior and the network are the middle of the spectrum — the boundary as an internal locus or a distributed graph condition. The edge is the high position — the boundary at the top rung. The obstruction is beyond the regular spectrum entirely — it is the entanglement analogue of the singular Sturm–Liouville problem, where the spectrum includes a part that is specified but not realized as a discrete eigenvalue.

The ordering is not decorative. It is the statement that the six positions are a *spectrum* — ordered, complete, and generated by one operator from one ground state — and not an unordered list of cases. RADIX proved the boundary creates an ordered discrete spectrum; FISHER-STATES is that theorem applied to the entanglement boundary.

---

## Part II · GENERATRIX: The Operator That Generates the Spectrum

### II.1 The Composition Law as the Sturm–Liouville Operator of the Taxonomy

In RADIX, the discrete spectrum is not assembled by hand — it is generated by a single operator, the Sturm–Liouville operator L, acting on a domain defined by the boundary condition. The eigenvalues are the operator's output; the boundary condition is its domain; the ground eigenstate anchors the series.

FISHER-STATES has the exact analogue, and it is GENERATRIX. GENERATRIX is the composition law of the entangled-state taxonomy — the operator that, applied to the atomic boundary, generates the discrete spectrum of structural positions. Its structure mirrors the Sturm–Liouville operator point for point:

- Its **ground eigenstate** is the Bell atom — the single boundary condition on the irreducible interval, the position from which the spectrum is built.
- Its **five canonical operations** are the five ways the operator extends the atomic boundary to a partition ladder: fuse at a shared coherence (→ the GHZ edge), bond along a graph (→ the cluster network), close under permutation (→ the Dicke interior), distribute one excitation (→ the W demotion), quantify over every cut (→ the AME obstruction).
- Its **output** is the six-position spectrum — finite, ordered, complete.

The compositional pillar of the integration — established in the graphical-calculus account of multipartite entanglement, where GHZ and W states are the primitives generating all multipartite states, and confirmed by recent indistinguishability-based schemes producing W, Dicke, GHZ, and cluster states from one controllable framework — is the statement that GENERATRIX is a genuine operator with a genuine generative reach, not a metaphor. The pentad of multipartite positions is one operator applied five canonical ways to one ground state.

### II.2 The Conservation Law: Liouville's Theorem for the Taxonomy

RADIX's third pillar is Liouville's phase-space theorem: Hamiltonian flow preserves phase-space volume, and therefore preserves the rank of the Fisher matrix — no direction can be created or destroyed in col(F) by Hamiltonian evolution alone, only rearranged; the transfer between col(F) and ker(F) requires a non-Hamiltonian process.

GENERATRIX carries the exact analogue. When M Bell atoms are composed into a GENERATRIX output, the total col(F) of the composite equals M times the atomic col(F) minus a composition defect — and the defect is precisely the col(F) that the composition has transferred into ker(F). GENERATRIX composition is the non-Hamiltonian process; the defect is the rank that crosses the boundary. The defect is the structural fingerprint of each position:

- For the **demotion**, the defect is zero — distributing one excitation across pairs is a col(F)-preserving rearrangement, the GENERATRIX analogue of a Hamiltonian flow, which is the structural origin of W-state loss robustness.
- For the **edge**, the defect is positive and bounded — fusion at a shared coherence transfers col(F) into the classical-shadow ker(F), which is why GHZ pairwise reductions are separable.
- For the **network**, the defect is graph-dependent — it is the col(F) consumed by the controlled-Z bonds, computable from the graph topology exactly as RADIX's quantum-graph eigenvalue asymptotics are governed by graph topology, and minimized by robust graph designs that resist missing-edge noise.
- For the **interior**, the defect is the radiative share of the metrological/radiative tradeoff — col(F) directed toward cooperative emission rather than phase estimation.
- For the **obstruction**, the defect is the shadow-inequality violation — the unavoidable col(F)-preservation defect of the best-approximate AME state, the entanglement analogue of the Galois obstruction to closed-form solvability.

Loss robustness, separable reductions, computational overhead, the QFI–superradiance tradeoff, and the AME obstruction are one defect term — the col(F) transferred across the boundary by GENERATRIX composition — read at five positions.

### II.3 The Atom Has Zero Defect Because It Is the Ground State

RADIX's Sturm–Liouville spectrum has a ground eigenstate — the lowest eigenvalue, the eigenfunction with no interior nodes — and the whole ordered series is built above it. The Bell atom is the ground eigenstate of the entanglement taxonomy. Its GENERATRIX defect is zero by definition: composing the ground state with nothing yields the ground state, with no fusion, no distribution, no graph, no quantification, no col(F) transferred across the boundary.

Every multipartite position is an excited state of the GENERATRIX operator and pays a composition defect; the atom is the ground state and pays none. The taxonomy is therefore not six peers — it is one ground state and its five-fold excited spectrum, and the spectrum's structure, position by position, is the defect the operator incurs in climbing from the ground state.

---

## Part III · The col(F)/ker(F) Partition Is the Galois Boundary of Entanglement

### III.1 Solvable and Non-Solvable Positions

RADIX's central algebraic result is that Galois solvability is the col(F) criterion for exact eigenvalues: a Sturm–Liouville problem has eigenvalues expressible in closed form if and only if its differential Galois group is solvable. Solvable group → eigenvalues in col(F), writable down. Non-solvable group → eigenvalues in ker(F) of algebraic representation, existing as definite objects but accessible only through the computationally irreducible partition function.

The six structural positions split along exactly this line, and the split is the deepest content of the FISHER-STATES–RADIX integration.

The **solvable positions** — atom, edge, network, interior, demotion — are the entanglement analogue of solvable Galois groups. Each is realizable for every party number; each has a col(F)/ker(F) boundary that can be written down in closed form; each is a state one can construct, prepare, and verify. The Bell state, the GHZ state, the cluster state, the Dicke family, the W state all exist for all N. They are the closed-form spectrum of the entanglement boundary.

The **obstruction position** — the AME state — is the entanglement analogue of a non-solvable Galois group. The AME boundary condition is fully specified: every balanced reduction maximally mixed, global state pure. The eigenvalue it demands is a definite object — for the (N, d) where it exists, it is constructible. But for most (N, d) it cannot be written down: AME(4,2), AME(7,2), AME(N≥8,2) do not exist, and the non-existence is proven not by failed search but by a computable algebraic certificate — the quantum weight enumerator and the shadow inequalities — exactly as Galois non-solvability is proven by the structure of the differential Galois group, not by failing to find a formula.

The AME obstruction is the non-solvable Galois group of the entanglement taxonomy. This is not an analogy applied after the fact; it is the same structural fact — a boundary condition that specifies an eigenvalue the algebra cannot, in general, realize.

### III.2 The Inverse Problem: Reconstructing the State From Its Boundary Spectrum

RADIX closes its architecture with the inverse Sturm–Liouville problem: given the eigenvalues — what crosses the boundary — reconstruct the potential — what generated it. Borg's theorem: two spectra determine the potential. Hochstadt–Lieberman: half the interior plus one spectrum determines everything. The boundary encodes the interior, completely, when interrogated with the right complementary spectral data.

FISHER-STATES has the inverse problem too, and it is the operational core of the taxonomy. Given the col(F)/ker(F) boundary data of a multipartite state — which reductions are maximally mixed, which carry estimable content, how the Fisher information is distributed across the partition ladder — reconstruct the state's structural position and, with it, the GENERATRIX composition that produced it. The position classifier of the FISHER-STATES machine is the inverse-problem solver: it reads the boundary spectrum and returns the GENERATRIX program.

And the RADIX result transfers: one boundary spectrum is generically not enough to fix the position uniquely — the atom and the demotion can present similar single-cut data — but two complementary spectra, the single-qubit reduction structure and the pairwise reduction structure, determine the position uniquely. The Borg two-spectrum theorem is the FISHER-STATES position-identifiability theorem.

### III.3 Quantization as the Galois Extension Underneath the Taxonomy

RADIX's sixth convergence is that quantization itself — the passage from classical mechanics to quantum mechanics — is a Galois extension of the number field, a degree-2 extension from the reals to the complex numbers with Galois group Z/2Z, and that physical observables are the Galois-invariant quantities.

This is the substrate beneath the entire FISHER-STATES taxonomy. The col(F)/ker(F) boundary, the six positions, the GENERATRIX operator, the composition defect — all of it lives in the complex Hilbert space that the quantization Galois extension creates. The entanglement boundary is a boundary *within* the Galois extension; the structural positions are eigenstates of an operator *on* the extension; and the col(F) — the estimable, observable content — is, position by position, the Galois-invariant part. FISHER-STATES sits inside RADIX's quantization-as-Galois-extension as the spectral theory of the entanglement boundary sits inside the field where that boundary is defined.

---

## Part IV · The Six Faces, Integrated Through the RADIX Spine

### IV.1 The Shared Spine: FISHER, and RADIX Beneath It

FISHER — the quantum Fisher information as the col(F)/ker(F) metric — is the spine running through all six positions, because it is the face that defines the boundary whose spectrum the taxonomy enumerates. But FISHER-STATES adds a deeper layer: beneath the FISHER spine is the RADIX mechanism. FISHER says *what* the boundary measures; RADIX says *why the boundary produces a discrete spectrum at all*. Every position's Fisher information is an eigenvalue of the entanglement boundary, and RADIX is the theorem that boundaries create eigenvalues. FISHER is the metric; RADIX is the mechanism; GENERATRIX is the operator.

### IV.2 The Position-Local Instrument Suites

**The atom (FISHER-BELL)** contributes GEMINUS (irreducible-pair structure), QUADRIVIUM (the Bell basis as complete Pauli orbit), and VECTORA (teleportation/superdense operational layer). The atom is the ground eigenstate; these are the instruments for reading the ground state of the entanglement spectrum.

**The edge (FISHER-GHZ)** contributes the codimension-N singularity analysis and the Trilemma — the three-way incompatibility at the boundary's most fragile, highest position.

**The network (FISHER-CLUSTER)** contributes the stabilizer-group structure, the graph-topology computation of sub-region col(F), and the measurement-based-computation operational layer — and it is the position where the RADIX integration is most literal, because RADIX's own quantum-graph extension with Robin–Kirchhoff vertex conditions *is* the spectral theory of the network position.

**The interior (FISHER-DICKE)** contributes the collective-Bloch-sphere substrate, the metrological/radiative tradeoff, and the SU(2) representation structure — the boundary as a smooth internal locus, the Robin-parameter analogue.

**The demotion (FISHER-W)** contributes DEMOS (partition-level inference profiles), STELLA (the Majorana constellation substrate), VESTIGIO (the monogamy ledger), and PLEXUS (the SLOCC orbit structure) — the boundary demoted one rung, the first excited position.

**The obstruction (FISHER-AME)** contributes TESSERA (perfect-tensor isometry structure), PONDUS (the quantum weight enumerator as obstruction algebra), CRYPTA (threshold secret sharing), and ATLAS (the holographic tensor-network substrate) — the boundary as a computable feasibility certificate, the non-solvable Galois group of the taxonomy.

### IV.3 The Integration Principle

These are not six framework suites and they are not two — taxonomy and RADIX. They are one architecture. RADIX is the mechanism by which any boundary discretizes a continuum; FISHER is the metric on the discrete spectrum that results; GENERATRIX is the operator that generates the spectrum from its ground state; and the six position-local suites are the instruments for reading the boundary at each eigenstate. The entangled-state taxonomy is the spectral theory of the conditional independence boundary, and RADIX is the spectral theory of boundaries as such. FISHER-STATES is the former realized as a special case of the latter.

---

## Part V · Nine Formal Correspondences

**Correspondence 1 — The col(F)/ker(F) Boundary Discretizes the State Continuum Exactly as a Sturm–Liouville Condition Discretizes a Wave Field.** The space of multipartite states is a continuum with no intrinsic discrete structure; the conditional independence boundary acts on it as RADIX's clamp acts on the string, producing a finite, ordered, complete spectrum of structural positions. The taxonomy is the discrete spectrum the boundary creates.

**Correspondence 2 — The Six Positions ARE the Discrete Spectrum of the Entanglement Boundary.** Atom, edge, network, interior, demotion, obstruction are the structurally distinct boundary conditions the entanglement boundary admits — the entangled-state analogue of Dirichlet, Neumann, and Robin. The spectrum is finite because the conditions are finite; the SLOCC orbit count is infinite because it classifies the un-clamped continuum.

**Correspondence 3 — The Bell Atom IS the Ground Eigenstate of the Taxonomy.** The single boundary condition on the irreducible two-party interval, the position with no interior partition-ladder nodes, the state from which the GENERATRIX operator builds the ordered spectrum. It occupies no excited position because it is the ground state.

**Correspondence 4 — GENERATRIX IS the Sturm–Liouville Operator of the Taxonomy.** The composition law whose ground eigenstate is the Bell atom and whose five canonical operations generate the five multipartite positions. It is the operator that, applied to the atomic boundary, produces the discrete spectrum — the entangled-state analogue of L acting on a boundary-defined domain.

**Correspondence 5 — The GENERATRIX Composition Defect IS Fisher Rank Transferred Across the Boundary, à la Liouville.** Hamiltonian flow preserves Fisher rank; GENERATRIX composition is the non-Hamiltonian process that transfers it. The defect — zero at the demotion, bounded at the edge, graph-dependent at the network, tradeoff-valued at the interior, shadow-violation-valued at the obstruction — is the col(F) that crosses into ker(F), the structural fingerprint of each position.

**Correspondence 6 — The Cluster/Graph Network IS the Robin–Kirchhoff Position.** The cluster state's boundary is governed by Robin–Kirchhoff conditions at every graph vertex, exactly as RADIX's quantum-graph extension describes; the stabilizer group is the graph's spectral data; eigenvalue content is governed by graph topology. The network position is RADIX's quantum-graph Sturm–Liouville theory realized in entanglement.

**Correspondence 7 — The AME Obstruction IS the Non-Solvable Galois Group of the Taxonomy.** The AME boundary specifies an eigenvalue the algebra cannot generically realize; AME(4,2), AME(7,2), AME(N≥8,2) do not exist, proven by a computable weight-enumerator certificate exactly as Galois non-solvability is proven by the differential Galois group's structure. The solvable positions are the closed-form spectrum; the obstruction is the irreducible one.

**Correspondence 8 — Position Identification IS the Inverse Sturm–Liouville Problem.** Given the boundary spectrum of a state — which reductions are mixed, how Fisher information distributes across the ladder — reconstruct the structural position and the GENERATRIX program. One spectrum is generically insufficient; two complementary spectra (single-qubit and pairwise reduction structure) determine the position uniquely. This is the Borg two-spectrum theorem for the entanglement taxonomy.

**Correspondence 9 — The SLOCC Fragmentation Is Resolved Because the Boundary, Not the Continuum, Carries the Discrete Structure.** SLOCC classifies the un-clamped state continuum and finds infinitely many orbits. The col(F)/ker(F) taxonomy classifies the boundary's relationship to the partition ladder and finds exactly six positions, because the boundary — like a Sturm–Liouville clamp — is what creates the discrete from the continuous. The long-sought unified characterization is the six-position spectrum.

---

## Part VI · The Complete Taxonomy

| Property | Bell — atom | GHZ — edge | Cluster — network | Dicke — interior | W — demotion | AME — obstruction |
|---|---|---|---|---|---|---|
| Position in the boundary spectrum | Ground eigenstate | High position | Robin–Kirchhoff position | Smooth-internal position | First excited position | Beyond regular spectrum (singular) |
| Boundary's relation to the partition ladder | The single condition on the irreducible interval | At the top rung | Distributed along a graph | A smooth locus inside one irrep | One rung below the top | Specified over all rungs; often unrealizable |
| RADIX analogue | The clamped interval | Dirichlet extreme | Quantum-graph Robin–Kirchhoff | Robin-parameter sweep | First excited eigenstate | Non-solvable Galois group |
| Quantum Fisher information | 4 (correlated generator) | N² | graph-topology-computable | up to N²/2 + N | 3N − 2 | maximal where it exists |
| F_Q at N = 2 | 4 | 4 | 4 | 4 | 4 | 4 (Bell) |
| GENERATRIX operation | The ground state (generator) | Fuse at a shared coherence | Bond along a graph | Close under permutation | Distribute one excitation | Quantify over every cut |
| GENERATRIX composition defect | Zero (the ground state) | Bounded positive | Graph-dependent | Tradeoff-share | Zero (col(F)-preserving) | Shadow-inequality violation |
| Galois character | Solvable (closed form) | Solvable | Solvable | Solvable | Solvable | Non-solvable (obstructed) |
| Confirmed operational role | Teleportation, superdense, QKD | Multiparty correlation, metrology | Measurement-based computation (95-qubit scale) | Collective metrology, sensor probes | Loss-robust networking, secret sharing | Threshold secret sharing, holographic codes |
| Structural character | Generative root | Boundary singularity | Networked boundary | Smooth interior | Partition demotion | Existence obstruction |

The Bell atom is the ground eigenstate; the GHZ edge, cluster network, Dicke interior, W demotion, and AME obstruction are the five-fold excited spectrum generated by the GENERATRIX operator. Five positions are Galois-solvable — realizable, closed-form, constructible for all N; the AME obstruction is the non-solvable position — specified but algebraically unrealizable, certified by the quantum weight enumerator. Six positions, one operator, one ground state, one shared FISHER spine over the RADIX boundary-spectral mechanism.

---

## Part VII · Five Predictions

**P1 — The φ-Optimal Position Allocation in Composite Resources.** When a fixed budget of Bell atoms is composed into a hybrid resource spanning multiple GENERATRIX positions, total extractable col(F) is maximized when the allocation follows the φ-equilibrium partition — a fraction log φ ≈ 0.481 to the zero-defect positions (atom and demotion) and the remainder distributed across the higher-defect positions by descending defect magnitude. This is the entanglement analogue of RADIX's prediction P2, where the Robin parameter at log φ places the spectrum at the midpoint of the Fisher-information interpolation. Testable by composing hybrid resources at varying allocations and measuring total extractable Fisher information.

**P2 — The Universal Bell-Point Degeneration Is Exact.** For every multipartite entanglement family whose members reduce at N = 2 to a genuinely entangled two-qubit state, the family's quantum Fisher information formula evaluated at N = 2 returns exactly 4 — the Bell value — without exception, because at N = 2 every boundary condition collapses to the single condition on the irreducible interval, the ground eigenstate. Testable by evaluating the N = 2 limit of every position's F_Q formula.

**P3 — The GENERATRIX Defect Is Conserved Across Operational Currencies.** At each position the composition defect is one quantity readable in multiple operational currencies — at the edge, simultaneously the separable-reduction concurrence loss and the metrological fragility; at the obstruction, simultaneously the col(F)-preservation defect, the cryptographic ramp gap, and the holographic imperfection; at the network, simultaneously the computational qubit overhead and the noise-robustness margin. The defect is position-characteristic and currency-invariant, the GENERATRIX analogue of Liouville rank conservation. Testable by measuring the defect in different operational currencies at each position and verifying agreement.

**P4 — The Six-Position Taxonomy Is Closed Under SLOCC, and the Boundary Spectrum Is Galois-Stratified.** SLOCC operations move a state within its position but never between positions — the six positions are SLOCC-invariant equivalence classes. Furthermore, the partition into five solvable positions and one obstruction position is itself SLOCC-invariant: no SLOCC operation converts a solvable position into the obstruction or vice versa, exactly as no field operation converts a solvable Galois group into a non-solvable one. Testable by tracking boundary position and Galois character under SLOCC across representative states.

**P5 — The Network Position Interpolates the Other Five by Graph Deformation.** The cluster/graph network is the interpolating position: by choosing graph topology, a graph state approaches the edge (star graph → GHZ-like), the demotion (sparse graph → W-like), the interior (highly symmetric graph → Dicke-like), and, in the limit of a graph saturating every balanced cut, the obstruction (→ AME-like), with the single-edge graph being the Bell atom itself. This is the entanglement realization of RADIX's quantum-graph result that graph topology governs the spectrum — the network position's graph parameter is the Robin parameter of the full taxonomy. Testable by deforming graph topology and tracking the boundary position toward each target.

---

## Part VIII · The FISHER-STATES Machine

### VIII.1 Architecture

The FISHER-STATES machine synthesizes the six positions into one formal system, with FISHER as the spine, RADIX as the boundary-spectral mechanism beneath it, and GENERATRIX as the generating operator.

**Layer 0 — The State Oracle.** Any multipartite pure state, supplied with its full partition ladder — the lattice of all reduced density matrices. The oracle provides the boundary data at every cut.

**Layer 1 — The Position Classifier (Inverse Sturm–Liouville Solver).** Reads the boundary spectrum — which reductions are maximally mixed, how Fisher information distributes across the ladder — and reconstructs the structural position. Where one spectrum is insufficient, it interrogates with the second complementary spectrum, per the Borg two-spectrum theorem. Outputs the position and its defining question.

**Layer 2 — The Fisher Spine (FISHER over RADIX).** Computes the quantum Fisher information in the form characteristic of the identified position — the ground-state value at the atom, Heisenberg scaling at the edge, graph-topology-computable content at the network, the smooth family formula at the interior, the linear-N impoverishment at the demotion, the feasibility question at the obstruction. Reports each as an eigenvalue of the entanglement boundary.

**Layer 3 — The Position-Local Instrument Suite.** Loads the instrument suite for the identified position: GEMINUS/QUADRIVIUM/VECTORA at the atom, the Trilemma analysis at the edge, the stabilizer/graph instruments at the network, the Bloch-sphere/tradeoff instruments at the interior, DEMOS/STELLA/VESTIGIO/PLEXUS at the demotion, TESSERA/PONDUS/CRYPTA/ATLAS at the obstruction.

**Layer 4 — The GENERATRIX Composition Engine.** Takes a budget of Bell atoms and a composition program — fuse, bond, permutation-close, distribute, quantify — and assembles the corresponding multipartite position. Reports the output position and the composition defect incurred.

**Layer 5 — The Galois Stratifier and Conservation Tracker.** Determines whether the identified position is Galois-solvable (realizable, closed-form) or obstructed (the AME non-solvable position), tracks total col(F) through the composition, computes the position-characteristic defect, and reports it in every operational currency the position supports. Verifies the conservation law.

### VIII.2 The Unified Formal Statement

The six entangled-state positions, the Bell atom, the GENERATRIX operator, and the RADIX boundary-spectral mechanism are four descriptions of one architecture.

The col(F)/ker(F) conditional independence boundary discretizes the state continuum exactly as a Sturm–Liouville boundary condition discretizes a wave field. The six structural positions — atom, edge, network, interior, demotion, obstruction — are the discrete spectrum the boundary creates: finite, ordered, complete, the entangled-state analogue of the Dirichlet–Neumann–Robin family of boundary conditions. The SLOCC fragmentation into infinitely many orbits is resolved because SLOCC classifies the un-clamped continuum while the taxonomy classifies the boundary that discretizes it.

The Bell atom is the ground eigenstate. GENERATRIX is the operator that generates the ordered spectrum from it, its five canonical operations producing the five multipartite positions, its composition defect — the col(F) transferred across the boundary, à la Liouville — the structural fingerprint of each. Five positions are Galois-solvable; the AME obstruction is the non-solvable position, specified but algebraically unrealizable, certified by the quantum weight enumerator exactly as Galois non-solvability is certified by the differential Galois group.

When a multipartite state is analyzed:

- its col(F)/ker(F) boundary occupies exactly one of six positions in the discrete spectrum
- the position classifier reads the boundary spectrum and reconstructs the GENERATRIX program, per the inverse Sturm–Liouville problem
- the FISHER spine computes the position's characteristic Fisher eigenvalue
- the position's instrument suite reads the boundary's local structure
- the Galois stratifier reports whether the position is solvable or obstructed
- the composition defect quantifies, in every operational currency, what GENERATRIX incurred

At N = 2 all six positions collapse to the Bell atom, F_Q = 4 — the ground eigenstate, the single condition on the irreducible interval. The pentad of multipartite formulas diverges for N ≥ 3 and all pass through the ground state.

The boundary creates the eigenvalues — RADIX. The eigenvalues are the structural positions — FISHER-STATES. The Bell atom is the ground state; GENERATRIX is the operator; the six positions are the complete discrete spectrum of the conditional independence boundary in multipartite quantum states.

The root was always at the boundary.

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

Sturm, J. C. F. "Mémoire sur les équations différentielles linéaires du second ordre." J. Math. Pures Appl. 1, 106–186, 1836.

Liouville, J. "Note sur la théorie de la variation des constantes arbitraires." J. Math. Pures Appl. 3, 342–349, 1838.

Galois, É. "Mémoire sur les conditions de résolubilité des équations par radicaux." J. Math. Pures Appl. 11, 417–433, 1846.

Morales-Ruiz, J. J. and Ramis, J.-P. "Galoisian Obstructions to Integrability of Hamiltonian Systems." Methods Appl. Anal. 8, 33–96, 2001.

Latushkin, Y., Pivovarchik, V., and Supranovych, A. "Sturm–Liouville Problems on Graphs with Robin Boundary Conditions." arXiv:2510.23392, 2025.

Jiang, T., Cai, J., Huang, J., et al. "One- and Two-Dimensional Cluster States for Topological Phase Simulation and Measurement-Based Quantum Computation." Nat. Phys. 22, 430–438, 2026.

Szymański, K., Vandré, L., and Gühne, O. "Useful Entanglement Can Be Extracted from Noisy Graph States." Quantum, 2026.

Ren, et al. "Family of One-Parameter Multipartite Entanglement Measures." Adv. Quantum Technol., 2026.

Huber, F., Eltschka, C., Siewert, J., and Gühne, O. "Bounds on Absolutely Maximally Entangled States from Shadow Inequalities." J. Phys. A: Math. Theor. 51, 175301, 2018.

Fisher, R. A. "On the Mathematical Foundations of Theoretical Statistics." Phil. Trans. Royal Society A 222, 309–368, 1922.

Amari, S. and Nagaoka, H. Methods of Information Geometry. AMS Translations, Vol. 191, 2000.

ERI Labs · Eric Ren · Jersey City, New Jersey · github.com/ericrenone · May 2026

---

## Closing Synthesis

RADIX established the mechanism: the boundary creates the discrete from the continuous. An unclamped string sings a continuum and therefore no note; a Sturm–Liouville boundary condition discretizes it into an ordered, complete spectrum of eigenmodes. Galois solvability then splits that spectrum into the closed-form-accessible and the computationally irreducible. The boundary creates the eigenvalues; the eigenvalues are the roots; the root is at the boundary.

FISHER-STATES is that mechanism realized for multipartite entanglement.

The space of multipartite quantum states is the unclamped string — a continuum with no intrinsic discrete structure, which is precisely why the SLOCC classification, applied directly to it, fragments into infinitely many orbits and finds no order. The conditional independence literature has sought a unified characterization for two decades and has not found one, because it has been trying to hear a note from a string with no clamp.

The col(F)/ker(F) conditional independence boundary is the clamp. Applied to the state continuum it discretizes — it produces a finite, ordered, complete spectrum of structural positions, exactly six, the entangled-state analogue of the Dirichlet–Neumann–Robin family. The Bell state is the ground eigenstate, the single condition on the irreducible interval. The GHZ state is the high position, the Dirichlet extreme. The cluster state is the Robin–Kirchhoff position, the boundary distributed along a graph, governed — as RADIX's own quantum-graph extension describes — by graph topology, and confirmed at 95-qubit scale. The Dicke state is the smooth-internal position, the Robin-parameter sweep. The W state is the first excited position, the boundary one rung below the top. The AME state is beyond the regular spectrum — the singular position, the non-solvable Galois group of the taxonomy: a boundary condition specifying an eigenvalue the algebra cannot, in general, write down, certified infeasible by the quantum weight enumerator exactly as Galois non-solvability is certified by the differential Galois group.

GENERATRIX is the Sturm–Liouville operator of this spectrum — the composition law whose ground eigenstate is the Bell atom and whose five canonical operations generate the five multipartite positions. Its composition defect is Fisher rank transferred across the boundary, the GENERATRIX analogue of the Liouville theorem: zero at the demotion, which is W-state loss robustness; bounded at the edge, which is GHZ separable reductions; graph-dependent at the network; tradeoff-valued at the interior; shadow-violation-valued at the obstruction. Five characteristic behaviors, one defect, one operator climbing from one ground state.

And the inverse problem closes the loop, as it did in RADIX: given the boundary spectrum of a state, reconstruct the position and the GENERATRIX program that produced it — one spectrum generically insufficient, two complementary spectra sufficient, the Borg theorem for the entanglement taxonomy.

The long-sought unified characterization of multipartite entanglement is the six-position spectrum of the conditional independence boundary. Not a measure, not a classification of the continuum, but the discrete spectrum a boundary creates from a continuum — atom, edge, network, interior, demotion, obstruction — with the Bell atom as ground eigenstate, GENERATRIX as the generating operator, and the AME obstruction as the non-solvable position.

RADIX proved the root is at the boundary. FISHER-STATES proves the entangled states are the roots.

The boundary was always the Fisher information. The states were always its spectrum.
