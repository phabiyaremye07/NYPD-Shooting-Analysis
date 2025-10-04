# NYPD Shooting Incident Data Report (2006–2021)

This repository contains a reproducible analysis of NYPD shooting incidents (historic table, 2006–2021) sourced from NYC Open Data. The report includes borough-level comparisons, yearly trends, daily patterns, and a time-of-day analysis with a quadratic fit.

## Files

- **NYPD_Shooting_Report.Rmd** — R Markdown that downloads the data and generates all figures.
- **NYPD_Shooting_Report_Final.pdf** — Polished PDF with visuals ready to share.
- **README.md** — This file, describing the project and how to reproduce it.

## View the Report

- 📄 **Open the PDF:** [NYPD_Shooting_Report_Final.pdf](NYPD_Shooting_Report_Final.pdf)

> Tip: After you push to GitHub, the link above will work directly in the repository.

## Reproduce the Analysis

1. Open `NYPD_Shooting_Report.Rmd` in RStudio.
2. Ensure you have these packages installed:
   ```r
   install.packages(c("tidyverse", "lubridate", "ggplot2"))
   ```
3. Click **Knit** (PDF).
4. The figures will be regenerated from the live NYC Open Data endpoint; no local files required.

## Data Source

- NYC Open Data – NYPD Shooting Incident Data (Historic):  
  https://data.cityofnewyork.us/api/views/833y-fsy8

## License

This project is provided for educational purposes. Please cite NYC Open Data if you use or adapt the work.

