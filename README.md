# Environmental Extended Input–Output (EEIO) Analysis  
## Sustainability analytics using multi-regional input–output modelling  

**Dataset:** EXIOBASE 3.9.6 (June 2025 release)

---

## Project Overview

This project applies **Environmental Extended Input–Output (EEIO) analysis** to quantify economy-wide and consumption-based material use using **multi-regional input–output (MRIO)** modelling. The analysis focuses on **Material Flow Accounts (MFA)** and **Material Flow Accounts in Raw Material Equivalents (MFA-RME)** to capture upstream raw material extraction embodied in global supply chains.

The workflow uses the **EXIOBASE 3.9.6** MRIO database and processes the system to calculate material footprints and sustainability indicators aligned with **economy-wide material flow accounting (EW-MFA)** concepts.

---

## Objectives

- Construct an EEIO system from EXIOBASE MRIO data  
- Compute economy-wide material flow indicators (DMI, DMC, PTB, NAS)  
- Estimate raw material equivalents (RME) of imports, exports, and final demand  
- Allocate upstream material extraction along global supply chains  
- Visualise global and material-specific material footprints  

---

## Data Sources

- EXIOBASE 3.9.6 multi-regional input–output database  
- Environmental and material extraction extensions  
- EW-MFA methodological framework (Eurostat-aligned)

---

## Methodology

1. **MRIO System Construction**  
   - Import EXIOBASE tables  
   - Build technical coefficient matrix (A)  
   - Compute Leontief inverse (L)

2. **Material Flow Integration**  
   - Attach material extraction accounts  
   - Classify materials by EW-MFA categories

3. **MFA-RME Calculation**  
   - Allocate upstream raw material extraction to final demand  
   - Calculate RMI and RMC indicators

4. **Analysis and Visualization**  
   - Generate tables and plots for material flows  
   - Visualized Global MFA-RME and Regional MFA-RME 

---

## Project Structure

- `data/` – Raw and processed MRIO datasets (e.g., EXIOBASE tables, environmental extensions)
- `EEIO-report.Rmd` – RMarkdown file containing the full EEIO–MFA analysis
- `EEIO-report.html` – Rendered HTML report with results and visualisations
- `README.md` – Project description and documentation

---

## Key Outputs

- Direct Material Input (DMI)  
- Domestic Material Consumption (DMC)  
- Raw Material Input (RMI)  
- Raw Material Consumption (RMC / material footprint)  
- Material-specific flow breakdowns  

---

## Tools and Packages

- R (data processing and analysis)  
- EXIOBASE MRIO database  
- EEIO / MFA accounting methods  
- ggplot2 / plotly for visualisation  
- RMarkdown for reproducible reporting  

---

## Applications

- Circular economy and resource efficiency analysis  
- Consumption-based sustainability indicators  
- Policy-relevant material footprint assessments  
- Academic and applied EEIO research

---

## Notes

This project demonstrates a **reproducible EEIO–MFA workflow** for sustainability analytics using publicly available MRIO data and standard material flow accounting principles.