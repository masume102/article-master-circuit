# Technical screening and analysis — selected 3D-IC papers

> **Status (2 December 2026):** The current shortlist contains five original journal research papers (O01–O05) and one separate review (R01). Two of the five original papers currently have local PDFs in this repository: O04 (Cool-3D author preprint) and O05 (Scientific Reports publisher PDF). O01–O03 have verified publisher records but their PDFs have not yet been obtained. Therefore, this document is a screening/technical synthesis, **not a claim that all five full texts have been read**. Full-text critical reading, exact extraction of tables/figures/equations, and reproducibility assessment remain pending for papers without PDFs.

## 1. Final selection and rationale

The selected set aims to cover complementary layers of advanced 3D integrated-circuit design: predictive thermal routing, TSV-aware routing reliability, physical floorplanning, early-stage thermal design-space exploration with microfluidic cooling, and runtime task migration using reinforcement learning.

| ID | Paper | Main layer / topic | PDF in repository |
|---|---|---|---|
| O01 | Thermal-aware routing in 3D NoCs using PCA and ANFIS | Thermal prediction + NoC routing | No |
| O02 | CTWR: congestion, temperature and wear-aware routing | NoC routing + TSV/link reliability | No |
| O03 | MOGASA: TSV- and thermal-aware 3D-IC floorplanning | Physical design / floorplanning | No; publisher labels Open Access |
| O04 | Cool-3D: thermal-aware design-space exploration for microfluidic-cooled 3DICs | Early design exploration + cooling | Yes; arXiv author preprint v2, not IEEE version of record |
| O05 | Reinforcement learning-driven task migration for temperature management in 3D NoC | Runtime thermal management / RL | Yes; publisher Open Access PDF |

## 2. O01 — Thermal-aware routing with PCA and ANFIS

**Journal:** Engineering Applications of Artificial Intelligence, 164 Part B, 113334 (2026)  
**DOI:** https://doi.org/10.1016/j.engappai.2025.113334

### Problem and method
The work addresses temperature-aware packet routing in 3D Networks-on-Chip. Its central idea is to predict router temperatures using dimensionality reduction (PCA) and an adaptive neuro-fuzzy inference system (ANFIS), then feed thermal predictions into routing decisions. A multi-objective genetic algorithm is reported for balancing prediction quality and model complexity.

### Reported evidence from publisher metadata/abstract
The previously indexed abstract reports MAE 0.0022, mean inference time 1.086 μs, model size below 1.94 KB, and evaluation using AccessNoxim. It also reports improvements in average delay and thermal uniformity against selected baselines.

### Critical questions for full-text reading
- What is the target temperature scale and normalization behind MAE=0.0022?
- How are training, validation and test samples separated over time and across workloads?
- What are the network sizes, traffic patterns, prediction horizons and update periods?
- Are area, power, memory, communication overhead and router integration cost measured?
- Are the reported delay/thermal-uniformity gains consistent across all traffic patterns and topologies?

**Preliminary relevance:** high for thermal-aware 3D NoC architecture; not the same as physical wire routing in place-and-route.

## 3. O02 — CTWR: congestion, temperature and wear-aware routing

**Journal:** Computers and Electrical Engineering, 124 Part B, 110421 (2025)  
**DOI:** https://doi.org/10.1016/j.compeleceng.2025.110421

### Problem and method
This paper studies routing in partially connected 3D NoCs, where vertical links/elevators are constrained. The proposed CTWR routing method combines congestion, temperature and vertical-link wear/lifetime considerations. A fuzzy approach is reported for estimating link lifetime, with local/global network information used in routing.

### Reported evidence from indexed publisher sections
The publisher-indexed material describes evaluation with Access-Noxim/SystemC, including a 7×7×4 topology, wormhole switching and FIFO input buffers. The article reports comparisons against several routing baselines and improvements in packet delay and throughput.

### Critical questions for full-text reading
- What is the exact lifetime/wear model and how is it calibrated against physical TSV reliability?
- Are deadlock freedom, starvation, fairness and QoS guarantees established?
- What are absolute latency and throughput values, not only relative percentage changes?
- What are the energy, area and power costs of the fuzzy logic and global information?
- Were all baselines run with identical topologies, traffic and simulation parameters?

**Preliminary relevance:** high for 3D NoC reliability and thermal-aware routing.

## 4. O03 — MOGASA: TSV- and thermal-aware 3D-IC floorplanning

**Journal:** Case Studies in Thermal Engineering, 74, 106944 (2025)  
**DOI:** https://doi.org/10.1016/j.csite.2025.106944

### Problem and method
The paper considers multi-objective 3D-IC floorplanning where wirelength, TSV count, area and temperature interact. The reported method combines B*-Tree floorplan representation with a global Genetic Algorithm and local Simulated Annealing.

### Reported evidence from publisher metadata
The publisher identifies it as an original research article and marks it Open Access under a Creative Commons licence. The indexed summary reports GSRC benchmark evaluation and reductions of 7.9% in wirelength, 2.9% in TSV count and 19.8% in temperature.

### Critical questions for full-text reading
- What are the exact objective functions, constraints and thermal model?
- Does “multi-objective” produce a Pareto front or a weighted/scalarized solution?
- Are results reported per benchmark with variance over random seeds?
- What is runtime and scalability as block count and tier count increase?
- Are TSV placement, keep-out zones, congestion and manufacturability constraints represented realistically?

**Preliminary relevance:** the most direct physical-design/floorplanning paper in this shortlist. The PDF has not yet been placed in the repository; download the publisher's OA version before claiming full-text review.

## 5. O04 — Cool-3D: thermal-aware design-space exploration for microfluidic-cooled 3DICs

**Journal:** IEEE Journal on Emerging and Selected Topics in Circuits and Systems, 15(4), 659–673 (2025)  
**DOI:** https://doi.org/10.1109/JETCAS.2025.3590065  
**Local file:** `Cool-3D_arXiv-v2_author-preprint.pdf`

### Problem and method
Cool-3D targets early/pre-RTL design-space exploration for 3D ICs cooled by embedded microfluidic channels. It combines architecture/performance and thermal/power modeling, reported with tools including gem5, McPAT and HotSpot, to study design decisions before detailed RTL/physical implementation.

### Why it is included
It extends the shortlist beyond routing to the interaction between architecture, power, thermal behavior and cooling technology. The work is a journal article, but the local PDF is an arXiv author preprint, not the final IEEE version of record.

### Critical questions for full-text reading
- Which microfluidic geometry, coolant and boundary conditions are assumed?
- How are fluidic pressure drop, pumping power, leakage and fabrication constraints modeled?
- How closely do HotSpot and fluid/thermal models match experimental measurements?
- What are the runtime and accuracy trade-offs of the design-space exploration?
- Which conclusions remain valid when moving from early abstraction to detailed physical design?

**Preliminary relevance:** high for thermal-aware 3DIC architecture and cooling co-design. Cite the published IEEE journal record, and label the local copy as a preprint.

## 6. O05 — Reinforcement learning-driven task migration for temperature management in 3D NoC

**Journal:** Scientific Reports, 15, 11933 (2025)  
**DOI:** https://doi.org/10.1038/s41598-025-96335-6  
**Local file:** `s41598-025-96335-6.pdf`

### Problem and method
The paper addresses thermal management in 3D NoC systems by dynamically migrating tasks using reinforcement learning. The decision must balance temperature reduction against migration and communication overhead.

### Reported evidence from the article record
The publisher record identifies this as an original open-access research article. The previously indexed summary reports up to 31% reduction in peak temperature under the evaluated conditions.

### Critical questions for full-text reading
- What RL algorithm, state/action space, reward and training setup are used?
- Are training and evaluation workloads separated to test generalization?
- What is the migration overhead in latency, energy and communication?
- How does it compare with heuristic, threshold-based and non-RL task-migration baselines?
- Are stability, oscillation, fairness and thermal constraints guaranteed?

**Preliminary relevance:** high for adaptive runtime thermal management in 3D NoCs.

## 7. R01 — Review: monolithic 3D integration

**Journal:** Nano Research, 18(3), 94907225 (2025)  
**DOI:** https://doi.org/10.26599/NR.2025.94907225  
**Local file:** stored separately in `../review_papers/`

The publisher explicitly classifies this as a Review Article. It surveys monolithic 3D integration from bulk semiconductors to low-dimensional materials, including 2D materials, CNTs and applications such as logic, memory, sensors and AI. Use it for background and taxonomy, not as one of the five original research papers.

## 8. Cross-paper synthesis and candidate research gaps

These are **candidate gaps inferred from the current shortlist**, not proof of novelty:

1. **Cross-stage thermal co-optimization:** O03 addresses floorplanning, while O01/O02/O05 address runtime routing or task migration. A framework connecting physical placement/TSV choices to runtime thermal control could be studied.
2. **Cooling-aware runtime control:** O04 studies microfluidic cooling in early design exploration; O01/O02/O05 study thermal response at NoC/runtime level. Their joint optimization is a possible direction.
3. **Reliability-aware sensing and routing:** O02 considers vertical-link wear, while a sensing/monitoring layer could inform route selection and lifetime-aware control.
4. **Comparable cost models:** papers report different metrics. A fair comparison should include temperature, delay, throughput, energy, area, TSV count, controller overhead and runtime.
5. **Reproducibility and generalization:** simulation results should be tested across workloads, topologies, tier counts, process assumptions and independent benchmarks.

## 9. Recommended reading order

For a course centered on advanced high-density ICs and 3D physical design:
1. O03 — floorplanning and TSV placement;
2. O04 — architecture/thermal co-design and cooling;
3. O01 — ML-based temperature prediction and routing;
4. O02 — congestion/temperature/reliability-aware routing;
5. O05 — RL-based runtime task migration;
6. R01 — background review, read alongside the originals.

## 10. Verification and completion checklist

| Check | Current status |
|---|---|
| Five journal research articles selected | Yes, bibliographic records in `papers.csv` |
| Conference papers excluded | Yes, based on journal publication records |
| One review kept separately | Yes |
| PDF files for all five originals | **No — two of five currently stored** |
| Correct version of every PDF | Cool-3D is a preprint; Scientific Reports is publisher PDF |
| Full-text reading of all five | **Pending** |
| Q1 status in exact JCR/SJR category and year | **Pending authoritative verification** |
| Extracted equations, detailed tables, figures and experimental settings | Pending full-text reading |

## Publisher records

- O01: https://doi.org/10.1016/j.engappai.2025.113334
- O02: https://doi.org/10.1016/j.compeleceng.2025.110421
- O03: https://doi.org/10.1016/j.csite.2025.106944
- O04: https://doi.org/10.1109/JETCAS.2025.3590065
- O05: https://doi.org/10.1038/s41598-025-96335-6
- R01: https://doi.org/10.26599/NR.2025.94907225
