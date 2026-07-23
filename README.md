# Thermodynamics of Deformable Solids

A graduate course on the thermodynamics of deformable solids — from classical thermodynamic potentials, through continuum mechanics and the Clausius-Duhem inequality, to continuum damage mechanics and its application to dynamic rock fracture and earthquake rupture.

Based on lecture notes by **Harsha S. Bhat** (École Normale Supérieure, Paris) and **Pathikrit Bhattacharya** (National Institute of Science Education and Research, Bhubaneswar).

## Contents of this repository

| File | Description |
|---|---|
| `Thermodynamics_of_deformable_solids_SPARC.pdf` | Source lecture notes |
| `course_package.md` | Full course description, syllabus, reading list, and lesson-by-lesson plan |
| [`extras/`](./extras) | Organizational slides, per-lesson slide decks, problem sets, and figure files — see below |

## Extras Folder

The [`extras/`](./extras) folder contains supplementary slide decks and animation clips for instructors and students:

**Slide decks** (the full NISER damage-mechanics lecture, split into four parts):

| File | Description |
|---|---|
| [`extras/01_Motivation_and_Damage_Evidence.pptx`](./extras/01_Motivation_and_Damage_Evidence.pptx) | Introduces brittle-material damage with field, seismic-tomography, and laboratory evidence for hydro-mechanical coupling between earthquake rupture and off-fault damage. |
| [`extras/02_Laboratory_Earthquake_Rupture_Experiments.pptx`](./extras/02_Laboratory_Earthquake_Rupture_Experiments.pptx) | Presents laboratory earthquake-rupture experiments and the resulting rupture-velocity measurements used to benchmark the damage model. |
| [`extras/03_Micromechanical_Damage_Mechanics_Model.pptx`](./extras/03_Micromechanical_Damage_Mechanics_Model.pptx) | Develops the micromechanical (wing-crack) damage model, its damage-evolution law, and the dynamic crack-growth/fracture-toughness relations. |
| [`extras/04_Validation_Applications_and_Conclusions.pptx`](./extras/04_Validation_Applications_and_Conclusions.pptx) | Validates the model against Dionysus-Pentelicon marble data and applies it to dynamic earthquake rupture and underground nuclear explosion discrimination, closing with conclusions. |

**Animation clips:**

| File | Description |
|---|---|
| [`extras/damagedamage.mp4`](./extras/damagedamage.mp4) | Animates the evolving damage field on one side of a dynamically propagating earthquake rupture, contrasting the damaged side against the undamaged side alongside a slip-velocity trace. |
| [`extras/damageeq.mp4`](./extras/damageeq.mp4) | Animates the particle-velocity field evolution for the same dynamic-damage-vs-no-damage rupture comparison, paired with its slip-velocity time series. |
| [`extras/damagewaves.mp4`](./extras/damagewaves.mp4) | Shows the radiated wave field used to illustrate how damage-related processes generate S-waves from an isotropic (explosion-like) source, for earthquake–explosion discrimination. |
| [`extras/vrdamage.mp4`](./extras/vrdamage.mp4) | Animates rupture-velocity evolution across a damaged fault plane in map view, supplementing the dynamic earthquake rupture application. |

Also present or planned in this folder: `lesson_slide_decks/` (one deck per lesson), `problem_sets/`, and `figures/` — see [`extras/README.md`](./extras/README.md) for the full index.


## Course Overview

The course covers five thematic modules:

1. **Classical thermodynamics** — internal energy, entropy, and the Helmholtz/Gibbs free energies, built up via Legendre transformations.
2. **Continuum thermodynamics** — the First and Second Laws for deforming continua, culminating in the Clausius-Duhem inequality.
3. **Constitutive theory from thermodynamics** — how elasticity, plastic flow rules, and dissipation inequalities emerge as thermodynamic *necessities* rather than empirical postulates (Coleman-Noll procedure).
4. **Damage mechanics** — the historical development of continuum damage mechanics and a five-stage framework for comparing damage models.
5. **A worked micromechanical model** — the Bhat et al. (2012) penny-crack/wing-crack damage model, validated against Dionysus-Pentelicon marble data and applied to dynamic earthquake rupture simulation.

See [`course_package.md`](./course_package.md) for the complete course description, 14-module syllabus, annotated reference reading list, and detailed lesson plans.

## Prerequisites

- Undergraduate continuum mechanics or solid mechanics
- Vector calculus and tensor algebra
- Prior exposure to thermodynamics is helpful but not required — the course rebuilds classical thermodynamics from scratch in Module 2

## Suggested Assessment Structure

- Problem sets (Legendre transformations, Clausius-Duhem derivation) — 25%
- Short critical-review paper on a published damage model — 25%
- Term project reproducing a result from the micromechanical damage model — 35%
- Participation / in-class derivations — 15%

## Acknowledgements

This course material was developed with support from:

- The **Ministry of Education, Government of India**, under the **SPARC** scheme (Scheme for Promotion of Academic and Research Collaboration), Grant No. **SPARC/2019-2020/P1928/SL**
- The **European Research Council (ERC)**, through the **PERSISMO** grant, Grant No. **865411**

## License

Please contact the original authors (Harsha S. Bhat, ENS Paris; Pathikrit Bhattacharya, NISER Bhubaneswar) regarding reuse and redistribution of the underlying lecture notes.
