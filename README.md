# High-Throughput Screening of Solid Electrolytes for Na-ion All-Solid-State Batteries

Author: Hyunwoo Lee (Department of Chemical Engineering)

---

## 1. Overview

- Background: Sodium (Na) is approximately 1,200 times more abundant and 70 times cheaper in raw material cost than lithium (Li). Replacing flammable liquid electrolytes with non-flammable solid electrolytes improves safety and enables the use of high-energy-density Na metal anodes (0 V).
- Problem Statement: Conventional Na-ion solid electrolytes have narrow electrochemical stability windows (ESW).
  - Sulfide-based (Na<sub>3</sub>PS<sub>4</sub>): Exhibits high ionic conductivity, but its narrow stability window (1.4 - 2.3 V) leads to decomposition at both the anode and cathode interfaces.
  - Oxide-based (NZSP): Stable up to ~3.3 V against oxidation, but undergoes reduction when in contact with Na metal (0 V).
- Objective: Identify solid electrolyte candidates that remain thermodynamically stable across the entire 0 to 3 V operating window (from Na metal anode to a ~3 V NaCrO<sub>2</sub> cathode) and evaluate their interfacial stability and Na<sup>+</sup> ion diffusivity.

---

## 2. Screening Workflow

Starting from 154,377 entries in the Materials Project database (10,242 Na-containing compounds in the initial dataset), a multi-step screening funnel was applied:

1. Composition and Basic Property Filtering
   - Restricted to ternary to quinary (3-5 element) systems and excluded toxic or expensive elements: 2,106 candidates
   - Thermodynamic stability (E<sub>hull</sub> <= 0.05 eV/atom): 1,296 candidates
   - Electronic insulation (band gap >= 2.0 eV): 922 candidates

2. Electrochemical and Interfacial Stability (Linear Programming Convex Hull)
   - Oxidation limit >= 3.0 V: 762 candidates
   - No metallic phase formation upon reduction at 0 V: 403 candidates
   - Zero reaction energy with NaCrO<sub>2</sub> cathode: 277 candidates
   - Experimentally reported structures (theoretical = False): 108 candidates
   - Completely stable against Na metal (0 V) without decomposition: 10 final candidates

---

## 3. Key Results

### Thermodynamic and Interfacial Stability Validation
- The custom linear programming (LP) convex hull implementation reproduced Materials Project E<sub>hull</sub> values with a mean absolute error of 4.9 meV/atom.
- Among the top 10 candidates, Na<sub>3</sub>PO<sub>4</sub> (0 - 3.22 V) and NaTaO<sub>3</sub> (0 - 3.56 V) showed zero chemical reaction energy (0 eV/atom) against both the NaCrO<sub>2</sub> cathode and the high-conductivity oxide electrolyte NZSP.

### Na<sup>+</sup> Ion Diffusivity via M3GNet Molecular Dynamics
- NVT MD simulations were performed at 800 K for 3 ps (1 fs timestep) to compare the mean squared displacement (MSD) of Na<sup>+</sup> ions.
  - Reference (Na<sub>3</sub>PS<sub>4</sub>): MSD reached ~1.0 - 1.1 Å<sup>2</sup>, confirming long-range Na<sup>+</sup> diffusion.
  - Candidates (Na<sub>3</sub>PO<sub>4</sub>, NaTaO<sub>3</sub>): MSD remained at 0.30 Å<sup>2</sup> and 0.22 Å<sup>2</sup>, respectively, indicating localized rattling rather than bulk diffusion.

### Proposed Architecture: Interlayer Design
- Because Na<sub>3</sub>PO<sub>4</sub> offers full electrochemical stability (0 - 3.22 V) and chemical compatibility with both Na metal and NZSP despite its low bulk ionic conductivity, applying a thin Na<sub>3</sub>PO<sub>4</sub> protective interlayer between the Na metal anode and NZSP electrolyte is proposed to prevent reduction while maintaining fast ion transport.

---
