# Exploring-NHS-Elective-Waiting-Pressures-across-England
- Overview:

This repository contains the materials for an applied data analysis project examining variation in elective waiting pressures across NHS England regions and clinical specialties. Using publicly available Referral to Treatment (RTT) data for October 2025, the project investigates how backlog size, proportional waiting severity, and incoming demand interact at both regional and service levels.
The analysis combines structured data preparation with exploratory and comparative visual analysis to identify patterns, inequalities, and mismatches in elective care pressure that are not visible in national summary statistics.

- Data Sources:
  
The project integrates three publicly available datasets:

1) RTT backlog and severity data (incomplete pathways with decision to admit)
2) RTT demand data (new RTT clock starts)
3) NHS England regional boundaries shapefile

All datasets were harmonised at the NHS England commissioning region level prior to analysis.

- Analytical Approach:
  
The analytical workflow follows a structured, multi-stage process:

1) Data harmonisation and integration across datasets
2) Definition of key metrics for backlog, severity, and demand
3) Aggregation at both regional and specialty levels
4) Visual exploration of spatial, relational, and distributional patterns

The workflow is documented visually in the analytical workflow diagram included in this repository.

- Research Questions:
  
The analysis is organised around four analytical questions:

1) Regional waiting pressure – How does proportional waiting severity vary across NHS England regions?
2) Demand vs backlog – Is regional pressure driven primarily by inflow demand or accumulated backlog?
3) Specialty variability – Which treatment functions show consistently high or variable waiting severity?
4) Demand–severity mismatch – Are there specialties where high waiting severity is not explained by high demand?

Each question is addressed using targeted visualisations to support interpretation and comparison.

- Repository Contents:

1. Report_.pdf – Final project report
2. Maps_NHS.pdf – Individual visualisations used in the analysis
3. Maps_NHS_dashboard.pdf – Dashboard-style compilation of key visuals
4. flowchart_NHS.drawio.png – Analytical workflow diagram

- Key Findings:

1) Elective waiting pressure varies substantially across regions and specialties and is not driven by a single factor.
2) Proportional severity reveals pressures not captured by backlog volume alone.
3) Surgical specialties account for a large share of high waiting severity, with marked regional variation.
4) Several specialties exhibit demand–severity mismatches, indicating capacity or pathway constraints rather than excess inflow.

- Notes:

This repository is intended for academic and demonstrative purposes. The analysis reflects a single reporting month and does not make causal claims.
