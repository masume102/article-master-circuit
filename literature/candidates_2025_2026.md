# 2025–2026 original-research shortlist: 3D-IC thermal management

Search date: 2026-12-01  
Status: screened candidates; **not yet approved for the main original-research collection**.

## Screening rules
- Publication year must be 2025 or 2026 (journal issue/record year, not merely an arXiv upload date).
- Journal research article / research paper, not review, conference paper, editorial, or preprint-only record.
- Direct relevance to 3D IC / 3D heterogeneous integration / stacked dies / TSV / hybrid bonding / advanced packaging thermal prediction or management.
- Quartile and open-access status are separate checks. They are **not claimed as verified** in this shortlist.

## Priority 1 — strongest direct matches

### 1. Physics-guided, uncertainty-aware machine learning for non-invasive deep thermal interface characterization in hybrid-bonded 3D ICs without prior geometric knowledge
- Authors: publisher record should be checked for complete author list before final bibliography.
- Journal: *International Journal of Heat and Mass Transfer*, Volume 263, Article 128717; published 1 August 2026 (early online 21 March 2026).
- DOI: https://doi.org/10.1016/j.ijheatmasstransfer.2026.128717
- Record: https://www.sciencedirect.com/science/article/abs/pii/S0017931026003935
- Classification: journal research article; original two-stage ML framework described in the abstract and university research portal.
- Contribution: uses surface thermograms and a Swin Transformer plus Bayesian neural network to reconstruct buried Cu–Cu pad geometry and interfacial thermal conductance (ITC) in hybrid-bonded Cu/SiO2 3D IC stacks; includes uncertainty-aware active learning.
- Relevance: **Very high** if the project will address thermal interfaces, hybrid bonding, data-driven thermal characterization, or ML-based prediction.
- Caution: this is thermal-interface characterization/virtual metrology rather than a cooling-architecture design paper.
- Q1 / OA: not verified yet.

### 2. Real-time 3D thermal prediction for advanced packaging via machine learning
- Authors: Chunyuan Yang, Shijun Wang, Xiang Gao, Zhong Zhang, Zhiping Xu.
- Journal: *International Journal of Heat and Mass Transfer*, Volume 267, Article 128936, October 2026.
- DOI: https://doi.org/10.1016/j.ijheatmasstransfer.2026.128936
- Record: https://www.sciencedirect.com/science/article/pii/S0017931026006125
- Classification: publisher search record identifies it as a Research Article.
- Contribution: ML framework for real-time prediction of internal 3D-IC temperatures, constrained by infrared thermography; reports 660× speedup over FEM and 44× over thermal-resistance networks, with transfer learning and under-3 K precision.
- Relevance: **Very high** for a data-driven/ML thermal prediction topic.
- Caution: inspect the full text to establish the exact package architectures and training/validation split before adopting its reported accuracy.
- Q1 / OA: not verified yet.

### 3. Optimization of the thermomechanical reliability of TSV pin-fin microchannels via an electro-thermal-fluid-stress multiphysics coupled model
- Journal: *International Journal of Heat and Mass Transfer*, Volume 264, 15 August 2026, Article 128785.
- DOI: https://doi.org/10.1016/j.ijheatmasstransfer.2026.128785
- Record: https://www.sciencedirect.com/science/article/pii/S0017931026004618
- Classification: original multiphysics modeling and multi-objective optimization study.
- Contribution: proposes coaxial open-annulus TSV pin-fins in microchannels; couples electrical, thermal, fluid, and stress fields; compares thermomechanical stress and optimizes geometry.
- Relevance: **Very high** for TSV-integrated microchannel cooling and thermal-reliability co-design.
- Caution: predominantly numerical modeling; assess validation depth and whether the assumed structure is manufacturable.
- Q1 / OA: not verified yet.

### 4. Optimized immersion boiling-based thermal management of heterogeneous three-dimensional integrated circuits
- Authors: Bingcheng Li, Xingbao An, Zekai Liu, Min Zeng, Qiuwang Wang.
- Journal: *International Journal of Heat and Mass Transfer*, Volume 255, Part 2, February 2026, Article 127891.
- DOI: https://doi.org/10.1016/j.ijheatmasstransfer.2025.127891
- Record: https://www.sciencedirect.com/science/article/abs/pii/S0017931025012268
- Classification: original research study; publisher abstract and methods describe a new coupled boiling model, numerical study, and dedicated experimental validation.
- Contribution: HFE-7100 immersion boiling for heterogeneous 3DICs; models bubble nucleation/growth and examines heat-source distributions and micro-bump heights.
- Relevance: **Very high** for advanced cooling strategies in heterogeneous 3D ICs.
- Caution: distinct from single-phase microchannel cooling; compare practical integration, fluid compatibility, and experimental boundary conditions.
- Q1 / OA: not verified yet; publisher page shows access through organization / purchase PDF, so OA is not established.

## Priority 2 — strong complementary candidates

### 5. Numerical investigation of electro-thermal coupling in TSV-embedded microchannel cooling with variable cross-section cylindrical fin structures
- Authors: Yuwen Shen, Shujin Zhu, Chaobin Hu, Fangqian Ren.
- Journal: *International Communications in Heat and Mass Transfer*, Volume 180, Part 2, November 2026, Article 112486.
- DOI: https://doi.org/10.1016/j.icheatmasstransfer.2026.112486
- Record: https://www.sciencedirect.com/science/article/pii/S0735193326020075
- Classification: publisher search record identifies it as a Research Article.
- Contribution: evaluates concave/convex cylindrical fin profiles in TSV-embedded microchannels with electro-thermal coupling; reports temperature and thermal-hydraulic performance changes.
- Relevance: **High** for microchannel geometry and TSV electro-thermal coupling.
- Caution: close in theme to candidate 3 and the 2025 TSV microfluidic paper; avoid selecting too many papers with nearly identical simulation setups.
- Q1 / OA: not verified yet.

### 6. Enhanced thermal management in 3D integrated circuits: Low-pressure flow boiling in microchannels with multiple ultra-high heat flux sources using deionized water
- Authors: Bingcheng Li, Xianyi Wang, Hongye Yan, Min Zeng, Qiuwang Wang.
- Journal: *International Communications in Heat and Mass Transfer*, Volume 164, Part A, May 2025, Article 108796.
- DOI: https://doi.org/10.1016/j.icheatmasstransfer.2025.108796
- Record: https://www.sciencedirect.com/science/article/abs/pii/S0735193325002210
- Classification: original numerical heat-transfer study.
- Contribution: compares low-pressure flow boiling behavior for deionized water and HFE7100 in microchannels under multiple ultra-high heat-flux sources, using finite-volume and conjugate heat-transfer modeling.
- Relevance: **High** for 3DIC microchannel cooling and multiple hotspots.
- Caution: simulation-focused and overlaps with candidate 4's boiling/cooling family.
- Q1 / OA: not verified yet.

### 7. Study on microfluidic heat dissipation enhancement and thermal stress analysis in three-dimensional integrated circuit with through silicon via structures
- Authors: Shaoxi Wang et al.
- Journal: *Applied Thermal Engineering*, Volume 279, Part C, 15 November 2025, Article 127699.
- DOI: https://doi.org/10.1016/j.applthermaleng.2025.127699
- Record: https://www.sciencedirect.com/science/article/pii/S1359431125022914
- Classification: publisher labels it Research Paper.
- Contribution: TSV-embedded fluid-solid coupled model, microchannel geometry study, thermal stress, and multi-objective optimization.
- Relevance: **Very high** for TSV + microfluidic cooling.
- Caution: overlaps strongly with candidate 3 and 5; select based on method/novelty comparison, not title alone.
- Q1 / OA: Q1 evidence was noted in the previous candidate memo but must be rechecked against the course's accepted ranking database/year. OA not verified.

## Existing 2025 papers already in the repository
- **Cool-3D: An End-to-End Thermal-Aware Framework for Early-Phase Design Space Exploration of Microfluidic-Cooled 3DICs**, *IEEE Journal on Emerging and Selected Topics in Circuits and Systems*, 2025, DOI: https://doi.org/10.1109/JETCAS.2025.3590065. Original research, but note the uploaded PDF is an arXiv version; use the journal version for final citation.
- **Reinforcement Learning-Driven Task Migration for Effective Temperature Management in 3D NoC Systems**, *Scientific Reports*, 2025, DOI: https://doi.org/10.1038/s41598-025-96335-6. Original research, but it focuses on thermal-aware task migration in 3D NoC rather than physical cooling.

## Suggested next screening set
For a balanced and non-redundant set, prioritize candidates **1, 2, 3, and 4** for full-text screening. Keep candidate 5 as a backup because of overlap with candidate 3. Candidate 6 and 7 are useful alternatives if the scope is specifically microchannel/boiling cooling.

**No candidate in this file has been approved or copied into `literature/original_research/`.** Before final inclusion, verify:
1. exact article type and journal publication year;
2. Q1 in the required ranking source and relevant subject category/year;
3. peer-review status and whether early access is accepted;
4. open-access requirement (if any);
5. full-text methods, data, validation, limitations, and topic fit.
