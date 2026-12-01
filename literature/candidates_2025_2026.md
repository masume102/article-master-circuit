# Fresh 2025–2026 original research candidates — 3D IC thermal management

Search date: 2026-12-01  
Status: **candidate screening only**. None of these papers has been approved or copied into `literature/original_research/`.

## Selection criteria
- Publication record dated 2025 or 2026.
- Publisher/record identifies the item as a research article, research paper, or journal article; not a review.
- Direct relevance to 3D-IC thermal management, TSV cooling, 3D/2.5D packaging, thermal interface characterization, or thermal-aware design.
- Q1 and Open Access are separate checks. **Neither is asserted as confirmed here**; verify the exact year/category against the instructor's accepted ranking database before final selection.

## Strongest candidates

### A. 2026 — ML-based thermal-interface characterization in hybrid-bonded 3D ICs
**Physics-guided, uncertainty-aware machine learning for non-invasive deep thermal interface characterization in hybrid-bonded 3D ICs without prior geometric knowledge**
- Journal: *International Journal of Heat and Mass Transfer*, Volume 263, Article 128717; published 1 August 2026 (early online 21 March 2026).
- DOI: https://doi.org/10.1016/j.ijheatmasstransfer.2026.128717
- Publisher record: https://www.sciencedirect.com/science/article/abs/pii/S0017931026003935
- Type: original journal research (ML framework and thermal-interface characterization).
- Contribution: combines surface thermograms, a Swin Transformer and Bayesian neural network to infer buried Cu–Cu pad geometry and interfacial thermal conductance in hybrid-bonded Cu/SiO2 3D IC stacks; uncertainty-aware active learning is included.
- Relevance: **very high** for thermal interfaces, hybrid bonding, data-driven thermal characterization and ML.
- Limitation: it is not a microchannel or liquid-cooling architecture paper.
- Evidence note: journal metadata and abstract need full-text confirmation of detailed validation and dataset split.

### B. 2026 — TSV-integrated microchannel and thermomechanical reliability
**Optimization of the thermomechanical reliability of TSV pin-fin microchannels via an electro-thermal-fluid-stress multiphysics coupled model**
- Journal: *International Journal of Heat and Mass Transfer*, Volume 264, 15 August 2026, Article 128785.
- DOI: https://doi.org/10.1016/j.ijheatmasstransfer.2026.128785
- Publisher record: https://www.sciencedirect.com/science/article/abs/pii/S0017931026004618
- Type: original multiphysics modeling and optimization study.
- Contribution: designs coaxial open-annulus TSV pin-fins in interlayer microchannels; couples electrical, thermal, fluid and stress fields; optimizes geometry.
- Reported result: maximum stress reported as 98.8 MPa versus 152.4 MPa for the comparison structure; optimization further reduces maximum stress by 17.1%.
- Relevance: **very high** for TSV cooling and thermal-reliability co-design.
- Limitation: numerical study; scrutinize validation and manufacturability.

### C. 2026 — fabricated microfluidic cooling for 2.5D TSV interposer
**Flow and heat transfer characteristics of embedded microfluidic cooling in TSV interposer for 2.5D packaging**
- Journal: *International Communications in Heat and Mass Transfer*, Volume 173, April 2026, Article 110866.
- DOI: https://doi.org/10.1016/j.icheatmasstransfer.2026.110866
- Publisher record: https://www.sciencedirect.com/science/article/pii/S0735193326003878
- Type: original research; abstract explicitly says a TSV interposer with embedded microfluidic cooling was designed and fabricated, then numerically studied.
- Contribution: investigates flow and conjugate heat transfer under non-uniform power distribution and compares micro-pin-fin geometry/arrangement.
- Reported result: staggered square pin-fins give a reported PEC of 1.57.
- Relevance: **high**, especially because the abstract reports fabrication; however, this is **2.5D packaging**, not a conventional vertically stacked 3D-IC study.
- Limitation: obtain full text to establish what was experimentally measured versus simulated.

### D. 2026 — topology optimization of TSV-embedded microchannel heat sinks
**Multi-objective topology optimization of through-silicon-via (TSV)-embedded microchannel heat sinks for integrated chip thermal management**
- Journal: *International Journal of Thermal Sciences*, April 2026, Article 110568.
- DOI: https://doi.org/10.1016/j.ijthermalsci.2025.110568
- Publisher record: https://www.sciencedirect.com/science/article/pii/S1290072925008919
- Type: original research article.
- Contribution: proposes multi-objective topology optimization of TSV-embedded microchannel heat sinks, balancing thermal resistance and flow dissipation; extends a 2D topology into a 3D conjugate heat-transfer model.
- Reported result: optimized designs report up to 6 K lower average temperature and PEC up to 1.51 under the stated configurations.
- Relevance: **very high** for computational design and optimization of TSV cooling.
- Limitation: DOI contains 2025, but journal issue/publication record is April 2026; record the journal publication year as 2026 unless the course specifies another convention.

### E. 2025 — electrothermal co-optimization with thermal TSVs
**Electrothermal co-optimization of 2.5D power distribution network with TTSV cooling**
- Journal: *Scientific Reports*, Volume 15, Article 25716; published 16 July 2025.
- DOI: https://doi.org/10.1038/s41598-025-09914-y
- PubMed record: https://pubmed.ncbi.nlm.nih.gov/40670457/
- Type: journal article / original research.
- Contribution: co-optimizes a 2.5D power-distribution network and thermal TSV cooling, balancing electrothermal performance and manufacturing cost.
- Reported result: average absolute errors of 3.97% for impedance and 0.35% for temperature versus finite-element simulation.
- Relevance: **high** for thermal TSVs, power integrity and chiplet/2.5D integration.
- Limitation: focus is PDN/electrothermal co-design, not direct cooling-channel design.

### F. 2025 — coupled multiphysics analysis of interlayer microchannels and TSV pin-fins
**Multiphysics coupled analysis of interlayer microchannels with coaxial-like shielded TSV pin-fins in 3D integrated circuits**
- Journal: *Applied Thermal Engineering*, Volume 281, Part 3; 15 December 2025, Article 128759.
- DOI: https://doi.org/10.1016/j.applthermaleng.2025.128759
- Publisher record: https://www.sciencedirect.com/science/article/pii/S1359431125033514
- Type: publisher identifies it as Research Paper.
- Contribution: electro-thermal-fluid-solid coupled model for coaxially shielded TSV pin-fin structures; studies heat transfer, stress and signal integrity.
- Reported result: staggered diamond TSV pin-fins reduce maximum temperature by 5.85 K and TSV thermal stress by 29.44% relative to inline cylindrical pin-fins in the reported comparison.
- Relevance: **very high** for coupled thermal, mechanical and signal-integrity constraints.
- Limitation: simulation-based; inspect validation and avoid redundancy with candidate B.

### G. 2025 — electrothermal optimization of TSV microchannel geometry
**Study on microfluidic heat dissipation enhancement and thermal stress analysis in three-dimensional integrated circuit with through silicon via structures**
- Journal: *Applied Thermal Engineering*, Volume 279, Part C; 15 November 2025, Article 127699.
- DOI: https://doi.org/10.1016/j.applthermaleng.2025.127699
- Publisher record: https://www.sciencedirect.com/science/article/pii/S1359431125022914
- Type: publisher identifies it as Research Paper.
- Contribution: fluid-solid coupled CFD model for TSV-embedded 3D-IC cooling; evaluates TSV layouts, channel cross-sections and flow paths; adds thermal-stress analysis and multi-objective optimization.
- Reported result: wave/cavity microchannels lower maximum temperature by about 15 K with pressure drop below 20,000 Pa.
- Relevance: **very high** for microfluidic cooling + TSV + thermal stress.
- Limitation: numerical study; the paper describes reproducing prior experimental data for simulation feasibility, so do not mistake that for new experimental validation.

## Existing papers in the repository (avoid duplicate additions)
- **Cool-3D: An End-to-End Thermal-Aware Framework for Early-Phase Design Space Exploration of Microfluidic-Cooled 3DICs**, *IEEE Journal on Emerging and Selected Topics in Circuits and Systems*, 2025, DOI https://doi.org/10.1109/JETCAS.2025.3590065. Original research; the PDF currently uploaded is an arXiv version, so cite the journal version.
- **Reinforcement Learning-Driven Task Migration for Effective Temperature Management in 3D NoC Systems**, *Scientific Reports*, 2025, DOI https://doi.org/10.1038/s41598-025-96335-6. Original research, but more about thermal-aware task migration in 3D NoC than physical cooling.

## Recommended order for full-text screening
1. Candidate A — ML and hybrid-bond thermal interfaces (adds a distinct ML research angle).
2. Candidate C — fabricated 2.5D TSV microfluidic interposer (experimental/fabrication angle).
3. Candidate B or F — choose one based on the exact research question; both study TSV pin-fin microchannels and may overlap.
4. Candidate D — topology optimization (adds a distinct computational-design method).
5. Candidate E — electrothermal power delivery/thermal TSV (useful if power integrity is in scope).

## Before final acceptance
For each selected paper, independently verify: (1) exact publication year and article type; (2) Q1 status in the required ranking source, year and subject category; (3) peer-review and early-access eligibility; (4) open-access status if required; (5) full-text methods, validation, dataset, limitations and reproducibility. Search-result abstracts alone are not sufficient for final critical appraisal.

**None of the candidates above has been approved or copied into `literature/original_research/`.**
