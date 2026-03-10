# Tuberculose - Monitoring & Segmentation

Interactive Shiny dashboard for WHO tuberculosis data analysis and clustering.

## Overview

This project provides an interactive visualization tool for monitoring and segmenting global tuberculosis data from the World Health Organization (WHO). It applies multivariate analysis to reveal operational typologies of global health risks.

**Author:** Arthur Danjou  
**Program:** M2 ISF - Dauphine PSL  
**Course:** Data Visualisation (2025-2026)

## Features

- Interactive world map with cluster visualization
- K-means clustering for country segmentation (Low/Moderate/Critical Impact)
- Time series analysis with year selector (animated)
- Region filtering by WHO regions
- Key Performance Indicators (KPIs) dashboard
- Raw data exploration with data tables

## Project Structure

```
├── app.R                    # Shiny application
├── NoticeTechnique.Rmd      # Technical report (R Markdown)
├── NoticeTechnique.pdf      # Compiled technical report
├── data/
│   ├── TB_analysis_ready.RData          # Processed data with clusters
│   └── TB_burden_countries_2025-12-09.csv # Raw WHO data
└── renv/                    # R package management
```

## Requirements

- R (>= 4.0.0)
- R packages (see `renv.lock`):
  - shiny
  - shinydashboard
  - leaflet
  - plotly
  - dplyr
  - sf
  - RColorBrewer
  - DT
  - rnaturalearth

## Installation

1. Clone this repository
2. Open R/RStudio in the project directory
3. Restore packages with `renv::restore()`
4. Run the application:
   ```r
   shiny::runApp("app.R")
   ```

## Live Demo

- **Application:** https://go.arthurdanjou.fr/datavis-app
- **Source Code:** https://go.arthurdanjou.fr/datavis-code

## License

© 2026 Arthur Danjou. All rights reserved.