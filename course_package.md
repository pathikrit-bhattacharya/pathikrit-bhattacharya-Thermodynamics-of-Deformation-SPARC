# Thermodynamics of Deformable Solids
### From Classical Foundations to Damage Mechanics and Earthquake Rupture

**Based on lecture notes by Harsha S. Bhat (École Normale Supérieure, Paris) and Pathikrit Bhattacharya (National Institute of Science Education and Research, Bhubaneswar)**

📄 **Primary reading material:** [Thermodynamics_of_deformable_solids_SPARC.pdf](./Thermodynamics_of_deformable_solids_SPARC.pdf)

🗂️ **Extra files & organizational slides:** [`/extras`](./extras)

---

## 1. Course Description

This graduate-level course develops the thermodynamic foundations needed to understand how deformable solids store, dissipate, and lose energy — from the classical laws of thermodynamics to the continuum mechanics of cracking, plasticity, and damage. Students will trace a single conceptual thread from Carnot's ideal heat engine through the Clausius-Duhem inequality to the micromechanical damage models used to explain how rocks fail during earthquakes.

The course is organized around five themes: (1) classical thermodynamic potentials and entropy production, (2) the extension of these laws to continuous deforming media, (3) the emergence of constitutive laws (elasticity, plasticity) directly from thermodynamic admissibility, (4) the historical and conceptual development of continuum damage mechanics, and (5) a detailed case study — the micromechanical damage model of Bhat et al. (2012) — applied to rock fracture under dynamic loading and, ultimately, to earthquake rupture propagation.

Throughout, the course emphasizes physical intuition (worked examples such as the hurricane as an atmospheric heat engine) alongside rigorous derivation (Legendre transformations, the Coleman-Noll procedure, dynamic stress-intensity-factor equations of motion), so that students leave able to both *use* thermodynamic potentials and *derive* constitutive restrictions on new material models from first principles.

**Acknowledgement:** This course and its source material were developed with support from the Ministry of Education, Government of India, under the SPARC scheme (SPARC/2019-2020/P1928/SL), and from the European Research Council (ERC) through the PERSISMO grant (No. 865411). Instructors adopting this material should retain this acknowledgement in derivative teaching materials.

**Prerequisites:** Undergraduate continuum mechanics or solid mechanics; vector calculus and tensor algebra; an introductory course in thermodynamics or statistical mechanics is helpful but not required (Section 2 is self-contained).

**Audience:** Graduate students (MSc/PhD) in mechanical engineering, geophysics, materials science, or applied mathematics with an interest in fracture, plasticity, or earthquake physics.

---

## 2. Syllabus

| Module | Topic | Source Sections |
|---|---|---|
| 0 | Motivation — hurricanes as heat engines | Prologue box |
| 1 | Brief introduction & history of thermodynamics | §1 |
| 2 | Classical thermodynamics: potentials, laws, entropy production | §2.1–2.7 |
| 3 | The cracked solid as a thermodynamic system (Rice's framework) | §2.8 |
| 4 | Continuum thermodynamics I: First Law in continua | §3.1 |
| 5 | Continuum thermodynamics II: Second Law & Clausius-Duhem inequality | §3.2 |
| 6 | Kinematics & thermodynamics of elastic-plastic deformation | §3.3–3.6 |
| 7 | Thermodynamic forces, plastic flow, and the Taylor-Quinney paradox | §3.7–3.8 |
| 8 | Foundations and history of damage mechanics | §4.1–4.2 |
| 9 | The five stages of damage-model construction | §4.3–4.5 |
| 10 | Micromechanical damage model I: geometry, stresses, regimes | §5, 5.1 |
| 11 | Micromechanical damage model II: damage evolution & dynamic fracture toughness | §5.2 |
| 12 | Crack-tip equation of motion & numerical implementation | §5.2 (cont.), §5.5 |
| 13 | Validation against Dionysus-Pentelicon marble experiments | §5.3–5.6 |
| 14 | Capstone application: dynamic earthquake rupture and off-fault damage | §5.7 |

**Assessment (suggested):**
- Problem sets on Legendre transformations and the Clausius-Duhem derivation (25%)
- Short paper: critical review of one damage-mechanics "stage" choice in a published model (25%)
- Term project: implement or reproduce one figure from the micromechanical damage model (e.g., Fig. 8, 11, or 12) (35%)
- Participation / in-class derivations (15%)

---

## 3. Reference Reading List

### Primary Text
- Bhat, H. S. & Bhattacharya, P. *Thermodynamics of Deformable Solids* (SPARC lecture notes, ENS Paris / NISER Bhubaneswar, 2025). Supported by SPARC grant SPARC/2019-2020/P1928/SL and ERC PERSISMO grant No. 865411. [**Read the PDF →**](./Thermodynamics_of_deformable_solids_SPARC.pdf)

### Classical & Continuum Thermodynamics
- Truesdell, C. & Noll, W. *The Non-Linear Field Theories of Mechanics* (encyclopedia article, 1965).
- Coleman, B. D. & Noll, W. "The thermodynamics of elastic materials with heat conduction and viscosity." *Arch. Ration. Mech. Anal.* (1963).
- Coleman, B. D. "Thermodynamics of materials with memory." (1964).
- Rice, J. R. "Continuum mechanics and thermodynamics of plasticity in relation to microscale deformation mechanisms." In *Constitutive Equations in Plasticity*, ed. A. S. Argon, MIT Press (1975).
- Gurtin, M. E., Fried, E. & Anand, L. *The Mechanics and Thermodynamics of Continua*. Cambridge University Press (2009).
- Simo, J. C. & Hughes, T. J. R. *Computational Inelasticity*. Springer (1998).

### Fracture Thermodynamics
- Rice, J. R. "Thermodynamics of the quasi-static growth of Griffith cracks." *J. Mech. Phys. Solids* 26(2), 61–78 (1978).
- Freund, L. B. *Dynamic Fracture Mechanics*. Cambridge University Press (1990).
- Broberg, K. B. *Cracks and Fracture*. Academic Press (1999).

### Damage Mechanics — Foundations
- Kachanov, M. L. "A microcrack model of rock inelasticity, Parts I & II." *Mech. Mater.* 1(1) (1982).
- Budiansky, B. & O'Connell, R. J. "Elastic moduli of a cracked solid." *Int. J. Solids Struct.* 12(2), 81–97 (1976).
- Krajcinovic, D. *Damage Mechanics*. Elsevier (1996).
- Ashby, M. F. & Sammis, C. G. "The damage mechanics of brittle solids in compression." *Pure Appl. Geophys.* 133(3), 489–521 (1990).

### The Micromechanical Model & Its Applications
- Bhat, H. S., Sammis, C. G. & Rosakis, A. J. "The micromechanics of Westerley granite at large compressive loads." *Pure Appl. Geophys.* 168(12), 1–18 (2011).
- Deshpande, V. S. & Evans, A. G. "Inelastic deformation and energy dissipation in ceramics: A mechanism-based constitutive model." *J. Mech. Phys. Solids* 56(10), 3077–3100 (2008).
- Paliwal, B. & Ramesh, K. T. "An interacting micro-crack damage model for failure of brittle materials under compression." *J. Mech. Phys. Solids* 56(3), 896–923 (2008).
- Rosakis, A. J. *Explosion at the Parthenon: Can we pick up the pieces?* GALCIT SM Report 99-3 (1999). [Source of the Dionysus-Pentelicon marble data.]

### Dynamic Fracture & Crack-Tip Motion
- Freund, L. B. "Crack propagation in an elastic solid subjected to general loading, Parts I–IV." *J. Mech. Phys. Solids* (1972–1974).
- Kostrov, B. V. "Crack propagation at variable velocity." *Prikl. Mat. Mekh.* 38, 511–519 (1974).
- Rosakis, A. J., Duffy, J. & Freund, L. B. "The determination of dynamic fracture toughness of AISI 4340 steel by the shadow spot method." *J. Mech. Phys. Solids* 32(6), 443–460 (1984).
- Zehnder, A. T. & Rosakis, A. J. "Dynamic fracture initiation and propagation in 4340 steel under impact loading." *Int. J. Fract.* 43(4), 271–285 (1990).

### Background / Supplementary
- Feynman, R. *The Feynman Lectures on Physics*, Vol. I (entropy and disorder, quoted in §2.1).
- Press, W. H. et al. *Numerical Recipes in Fortran 77*. Cambridge University Press (1993). [Runge-Kutta integration used in the numerical implementation.]

### Extras Folder

Supplementary slide decks and animation clips for running the course live in [`/extras`](./extras):

**Slide decks** (the full NISER damage-mechanics lecture, split into four coherent parts — corresponds most closely to Lessons 10–14):

| File | Description |
|---|---|
| [`extras/01_Motivation_and_Damage_Evidence.pptx`](./extras/01_Motivation_and_Damage_Evidence.pptx) | Introduces brittle-material damage with field, seismic-tomography, and laboratory evidence for hydro-mechanical coupling between earthquake rupture and off-fault damage. |
| [`extras/02_Laboratory_Earthquake_Rupture_Experiments.pptx`](./extras/02_Laboratory_Earthquake_Rupture_Experiments.pptx) | Presents laboratory earthquake-rupture experiments and the resulting rupture-velocity measurements used to benchmark the damage model. |
| [`extras/03_Micromechanical_Damage_Mechanics_Model.pptx`](./extras/03_Micromechanical_Damage_Mechanics_Model.pptx) | Develops the micromechanical (wing-crack) damage model, its damage-evolution law, and the dynamic crack-growth/fracture-toughness relations. |
| [`extras/04_Validation_Applications_and_Conclusions.pptx`](./extras/04_Validation_Applications_and_Conclusions.pptx) | Validates the model against Dionysus-Pentelicon marble data and applies it to dynamic earthquake rupture and underground nuclear explosion discrimination, closing with conclusions. |

**Animation clips** (useful for Lesson 14's dynamic-rupture capstone discussion):

| File | Description |
|---|---|
| [`extras/damagedamage.mp4`](./extras/damagedamage.mp4) | Animates the evolving damage field on one side of a dynamically propagating earthquake rupture, contrasting the damaged side against the undamaged side alongside a slip-velocity trace. |
| [`extras/damageeq.mp4`](./extras/damageeq.mp4) | Animates the particle-velocity field evolution for the same dynamic-damage-vs-no-damage rupture comparison, paired with its slip-velocity time series. |
| [`extras/damagewaves.mp4`](./extras/damagewaves.mp4) | Shows the radiated wave field used to illustrate how damage-related processes generate S-waves from an isotropic (explosion-like) source, for earthquake–explosion discrimination. |
| [`extras/vrdamage.mp4`](./extras/vrdamage.mp4) | Animates rupture-velocity evolution across a damaged fault plane in map view, supplementing the dynamic earthquake rupture application. |

Also present or planned: `extras/lesson_slide_decks/` (one deck per lesson), `extras/problem_sets/`, and `extras/figures/` — see [`extras/README.md`](./extras/README.md) for the full index.

---

## 4. Lesson Plan

Each session is designed for a 75–90 minute graduate seminar/lecture slot.

### Lesson 0 — Why Thermodynamics? The Hurricane as a Heat Engine
- **Objective:** Motivate the entire course with a physically vivid, order-of-magnitude example.
- **Content:** Hurricanes as atmospheric Carnot engines; energy-scale table; Carnot efficiency vs. observed 3–4% efficiency; role of irreversibility.
- **Activity:** Students redo the order-of-magnitude power estimate (evaporation rate × latent heat × area) themselves.
- **Takeaway:** Real systems fall short of ideal efficiency because of entropy production — the theme that recurs through cracks, plasticity, and damage.

### Lesson 1 — History and Scope of Thermodynamics
- **Objective:** Situate classical and continuum thermodynamics historically.
- **Content:** Newcomen → Watt → Carnot → Mayer/Joule/Helmholtz (First Law) → Clausius/Kelvin (Second Law) → Boltzmann (statistical entropy) → Duhem, Truesdell/Noll, Coleman/Noll, Rice, Gurtin, Maugin, Ortiz, Miehe.
- **Activity:** Timeline exercise — students place each contributor and one-sentence contribution.

### Lesson 2 — Thermodynamic Potentials and Legendre Transformations
- **Objective:** Derive U, F, H, G and understand them as a Legendre-transform family.
- **Content:** Definitions of U, S, F, H, G; the Legendre transform (algebraic and geometric interpretation); the tree diagram of potentials (Fig. 1).
- **Activity:** Derive dF, dH, dG from dU = TdS − PdV by hand.

### Lesson 3 — First and Second Laws; Entropy Production Rate
- **Objective:** Formalize dU = δQ − δW and dS ≥ δQ/T; define entropy generation Λ.
- **Content:** §2.4–2.7; combining the two laws to get Λ = −Ḟ − PV̇ ≥ 0 for isothermal processes.
- **Activity:** Problem set — compute Λ for a simple isothermal gas expansion against friction.

### Lesson 4 — The Cracked Solid as a Thermodynamic System (Rice 1978)
- **Objective:** Apply classical thermodynamics to a body with a crack as an internal state variable.
- **Content:** §2.8; quasi-static assumption; Helmholtz free energy F(Δ, l, T) = 2γl + W(Δ, l); derivation of (G − 2γ)l̇ ≥ 0 — the Griffith criterion as a thermodynamic necessity.
- **Activity:** Reproduce the derivation of Eq. (46) step by step on the board.

### Lesson 5 — The First Law in Continuum Mechanics
- **Objective:** Extend energy balance to spatially varying, deforming media.
- **Content:** §3.1; local energy balance ρu̇ = σ:ε̇ − ∇·q + ρr; adiabatic limit; elastic/plastic work decomposition.
- **Activity:** Discuss why kinetic energy is absent from the continuum First Law (it's handled by momentum balance).

### Lesson 6 — The Second Law and the Clausius-Duhem Inequality
- **Objective:** Understand why the inequality carries both Clausius's and Duhem's names, and derive its adiabatic form.
- **Content:** §3.2 including the "Why Clausius-Duhem?" historical box; local entropy inequality; reduction to ρη̇ ≥ 0 under adiabatic conditions.
- **Activity:** Compare Kelvin-Planck, Clausius, and entropy statements of the Second Law as equivalent formulations.

### Lesson 7 — Kinematics and Thermodynamic State of Elastic-Plastic Materials
- **Objective:** Justify the additive strain decomposition ε = εᵉ + εᵖ from thermodynamics, not just kinematics.
- **Content:** §3.3–3.4; free energy ψ(εᵉ, T, α); internal variables (accumulated plastic strain, back stress, damage).

### Lesson 8 — Coleman-Noll Procedure and Emergence of Constitutive Laws
- **Objective:** Derive Hooke's law and the dissipation inequality from the Clausius-Duhem inequality.
- **Content:** §3.5–3.7; σ = ρ∂ψ/∂εᵉ; thermodynamic forces A = ρ∂ψ/∂α; dissipation D = σ:ε̇ᵖ − A·α̇ ≥ 0; flow rules from a yield surface.
- **Activity:** Derive Hooke's law from a quadratic free energy by hand.

### Lesson 9 — The Thermodynamic Paradox and the Taylor-Quinney Coefficient
- **Objective:** Resolve the apparent zero-dissipation result of associative plasticity.
- **Content:** §3.8; Euler's theorem for homogeneous yield functions; D = 0 under the consistency condition; resolution via adiabatic heating, ρcₚṪ = βσ:ε̇ᵖ; Taylor-Quinney coefficient for metals vs. rocks.
- **Discussion:** Why is β so much lower (0.1–0.6) for rocks than for metals (0.8–0.95)?

### Lesson 10 — History and Philosophy of Damage Mechanics
- **Objective:** Understand why damage mechanics is methodologically pluralistic rather than unified.
- **Content:** §4.1–4.2; Kachanov's effective area concept; Lemaitre's thermodynamic rigor; Griffith's energetic foundation.
- **Discussion:** The "five stages" framework (§4.3) as a lens for comparing any two damage models in the literature.

### Lesson 11 — Micromechanical Model Geometry and Deformation Regimes
- **Objective:** Set up the Ashby-Sammis-type penny-crack/wing-crack geometry.
- **Content:** §5, initial damage D₀; stress invariants τ, σ; Regimes I–III; Mode-I stress intensity factor at the wing-crack tip (Eq. 76).
- **Activity:** Sketch the wing-crack geometry and identify each term in Eq. (76) physically.

### Lesson 12 — Constitutive Relations from the Gibbs Free Energy
- **Objective:** Derive stress-strain laws in each regime from a damage-dependent Gibbs free energy.
- **Content:** §5.1; W(σ, D) in Regimes II and III; regime-transition criteria.

### Lesson 13 — Damage Evolution and Dynamic Fracture Toughness
- **Objective:** Close the model with a crack-tip equation of motion.
- **Content:** §5.2; dynamic stress intensity factor Kᵈ_I(t); dynamic initiation toughness K^D_IC and propagation toughness Kᵈ_IC(v); crack branching speed vₘ; the combined nonlinear equation for crack-tip speed (Eq. 104).
- **Activity:** Solve Eq. (104) numerically (bisection) for a given loading, using data from Figs. 4–5.

### Lesson 14 — Validation and Capstone: From Marble to Earthquakes
- **Objective:** See the full model validated against laboratory data and then applied at fault scale.
- **Content:** §5.3–5.7; Dionysus-Pentelicon marble experiments (strain rates 10⁻⁶–10³ s⁻¹); ABAQUS/VUMAT implementation and mesh convergence (Figs. 9–10); comparison of peak stress vs. strain rate (Fig. 12); Mode-II earthquake rupture along a damaged/undamaged interface (Fig. 13) — asymmetric dynamic damage generation.
- **Wrap-up discussion:** What assumptions made in Lesson 11 (single crack size, fixed orientation, no nucleation) most limit the extrapolation from mm-scale lab specimens to km-scale faults?
- **Project deliverable due.**

---

*Course materials adapted from lecture notes prepared with support from the SPARC scheme (Ministry of Education, Government of India, Grant SPARC/2019-2020/P1928/SL) and the European Research Council (PERSISMO grant No. 865411).*
