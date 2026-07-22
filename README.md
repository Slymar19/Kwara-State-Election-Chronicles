# Kwara State Election Chronicles: Spatial Analysis of the 2023 Nigerian Presidential Election

**[View Interactive Dashboard →](https://public.tableau.com/views/Kwara_State_Election_Chronicles/KwaraStateElectionOverview?:language=en-GB&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link)**


https://github.com/user-attachments/assets/c0a54ff7-3066-4117-9791-567acdab592d

*(20-30 second screen recording showing filter interactivity and radius selection)*

---

## Overview

This project applies spatial statistics and machine learning to 2,518 polling units across Kwara
State, Nigeria, to identify polling units with statistically unusual voting patterns in the 2023
presidential election — potential indicators warranting further scrutiny. Historical trends from
2015–2023 provide additional context on the state's shifting political landscape.

**Methods used:**
- **DBSCAN** — geographic clustering to identify spatially isolated polling units, run at three
  radii (500m, 1km, 2km)
- **Local Moran's I** — spatial autocorrelation of turnout rate, identifying statistically
  significant clusters of unusually high or low turnout relative to neighboring units
- **Getis-Ord Gi\*** — hotspot/coldspot analysis on party vote counts
- **Isolation Forest** — multivariate anomaly detection on vote-count and turnout features
- **Composite outlier score** — a normalized combination of the above, used to rank the
  highest-risk polling units

## Key Findings

- Local Moran's I (run on turnout rate) identified 986 polling units as statistically significant
  spatial clusters (p < 0.05)
- Cross-referencing against Getis-Ord Gi* flags narrowed this to 288 High-High and 245 Low-Low
  locations — confirmed by two independent methods
- DBSCAN flagged 471 / 329 / 243 polling units as spatial outliers at 500m / 1km / 2km respectively
- The composite outlier score identifies Ajikobi (Ilorin West LGA) and TSsonga 111 (Edu LGA) as the highest-risk areas for
  further investigation
- Labour Party's state-level vote share rose from ~0.01% (2019) to 7.71% (2023), coinciding with
  Peter Obi's candidacy
- APC–PDP vote margins tightened in 6 of 9 tracked LGAs between 2019 and 2023, most notably in
  Patigi and Ilorin East — stronger evidence of increased electoral competitiveness than raw vote
  totals alone

## Data Sources & Limitations

- **Primary polling-unit dataset**: sourced from a crowd-transcribed volunteer effort
  ([Mark Essien, 2023](https://markessien.com/posts/drama_of_transcription/)) that converted
  ~170,000 INEC polling-unit result-sheet photographs into spreadsheets during the 2023 election
  petition period. This is **not** an official INEC digital export. The transcription effort
  documented and mitigated bot-driven data manipulation during collection; the author estimates
  ~90% of entries were clean after cleanup.
- **LGA-level historical data (2015–2023)** was manually compiled from news sources due to limited
  public access to granular Nigerian election archives. It covers 9 of 16 Kwara LGAs, for APC and
  PDP only, for 2019 and 2023 — 2015 LGA-level and LP/NNPP LGA-level figures were not obtainable.
- **Population data** used in the population-vs-turnout analysis is estimated, sourced separately
  from the polling-unit voting data, and may not exactly reconcile with vote totals shown elsewhere
  in the dashboard.
- Findings here are an **exploratory screening tool**, not a definitive determination of electoral
  fraud. Statistical anomalies warrant investigation; they are not proof of wrongdoing on their own.

## Repository Structure

```
├── data/
│   ├── KWARA_crosschecked.csv          # unprocessed source data
│   ├── final_clean_data.csv       # final cleaned dataset used in analysis
│   ├── hist_state_voting.csv                # state-level historical results (2015–2023)
│   ├── hist_lga_voting.csv                  # LGA-level historical results (2019, 2023)
│   └── kwara_state_lga_population_updated.xlsx              # LGA population estimates
│   └── outlier_results.xlsx              # Final data after analysis
├── notebooks/
│   └── Kwara_State_Election_Chronicles_Notebook.ipynb        # full analysis: cleaning, DBSCAN, Moran's I,
│                                                             # Getis-Ord, Isolation Forest, composite score
└── README.md
```

## Tools

Python (pandas, geopandas, scikit-learn, esda, libpysal, folium), Tableau Public

## Live Dashboard

**[View on Tableau Public →](https://public.tableau.com/views/Kwara_State_Election_Chronicles/KwaraStateElectionOverview?:language=en-GB&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link)**
