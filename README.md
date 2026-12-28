
<h1 align="center">Towards Cleaner Steelmaking</h1>

<p align="center">
  <b>Quantifying the Health and Economic Impact of Industrial Air Pollution</b>
</p>

<p align="center">
  Tata Steel · Women of Mettle 25' (TOP 30) · IIT Guwahati
</p>

<p align="center">
  <a href="https://www.canva.com/design/DAGz-iNaGM8/uBoqLaHft8HaRaRQMwmvAg/edit">
    <img src="https://img.shields.io/badge/Presentation-View_PPT-555555?style=for-the-badge&logo=canva&logoColor=white"/>
  </a>
  <a href="https://youtu.be/ZgRpg2mTgz4">
    <img src="https://img.shields.io/badge/Demonstration-Watch_Video-555555?style=for-the-badge&logo=youtube&logoColor=white"/>
  </a>
  <a href="./dashboard/index.html">
    <img src="https://img.shields.io/badge/Dashboard-Source_Code-555555?style=for-the-badge&logo=github"/>
  </a>
</p>

---

## Overview

What is the actual cost of industrial air pollution when we account for its impact on human health?

I worked on this problem as part of **Tata Steel's Women of Mettle 2025**, a month-long technical challenge under the guidance of mentors from Tata Steel.

My approach was to develop a framework that connects industrial particulate matter emissions with population exposure, associated health risks and their economic consequences. I also developed an interactive dashboard prototype to visualise these impacts and explore emission reduction scenarios.

**The project resulted in an internship offer from Tata Steel.**

## Project at a Glance

| Parameter | Details |
| :--- | :--- |
| Organisation | Tata Steel |
| Programme | Women of Mettle 2025 |
| Duration | One month |
| Study area | Gamharia, Jharkhand |
| Study population | Approximately 278,000 |
| Exposure radius | 0–10 km |
| Pollutants | PM₂.₅ and PM₁₀ |
| Outcome | Internship offer |

## Methodology

```mermaid
flowchart TD
    A[Industrial Emissions] --> B[Population Exposure]
    B --> C[Epidemiological Modelling]
    C --> D[Mortality]
    C --> E[Morbidity]
    D --> F[Economic Valuation]
    E --> F
    F --> G[Interactive Dashboard]
    G --> H[Emission Reduction Strategies]
```

The project was divided into four major components.

### 01 — Population Exposure Assessment

- Analysed rural and urban demographic datasets from Census 2011.
- Projected population estimates to 2025 using a compound annual growth rate of 1.2%.
- Examined settlements within 0–5 km and 5–10 km of the Gamharia facility.
- Modelled potential exposure across different industrial pollution attribution scenarios.


### 02 — Health Impact Modelling

Applied epidemiological concentration-response relationships to estimate the potential health burden associated with particulate matter exposure.

The attributable mortality model follows:

<p align="center">
  <strong>M = P × y₀ × [(RR − 1) / RR]</strong>
</p>

| Symbol | Definition |
| :---: | :--- |
| M | Estimated attributable mortality |
| P | Exposed population |
| y₀ | Baseline mortality rate |
| RR | Relative risk associated with exposure |

The framework considers premature mortality, years of life lost, respiratory illnesses, hospital admissions and productivity losses.

### 03 — Economic Impact Assessment

Explored environmental economics methodologies to quantify the monetary burden of pollution-related health impacts.

| Method | Application |
| :--- | :--- |
| VSL | Valuation of mortality risk |
| VOLY | Valuation of years of life lost |
| Benefit Transfer | Adaptation of international valuation estimates |
| PPP Adjustment | Accounting for differences in purchasing power |
| Morbidity Valuation | Economic burden of non-fatal health outcomes |

VSL and VOLY were considered alternative mortality valuation approaches rather than additive costs.

### 04 — Dashboard Development

Developed an interactive dashboard prototype to communicate the research through:

- Pollution and population exposure indicators
- Health impact visualisations
- Economic damage estimates
- Interactive scenario controls
- Location-based filtering interface
- Comparative analytical charts

## Scenario Analysis

Industrial emissions represent only a portion of total ambient air pollution. To account for uncertainty in source attribution, three hypothetical contribution scenarios were examined.

```mermaid
xychart-beta
    title "Attributed Particulate Matter Concentration"
    x-axis ["Low (10%)", "Moderate (25%)", "High (50%)"]
    y-axis "Concentration (μg/m³)" 0 --> 16
    bar [2.89, 7.22, 14.44]
```

| Scenario | Industrial Attribution | Attributed Concentration |
| :--- | ---: | ---: |
| Low | 10% | 2.89 μg/m³ |
| Moderate | 25% | 7.22 μg/m³ |
| High | 50% | 14.44 μg/m³ |

*Illustrative scenarios calculated using a reference ambient concentration of 28.875 μg/m³. These are modelling assumptions, not independently verified source-apportionment measurements.*

## Dashboard Demonstration

<p align="center">
  <a href="https://youtu.be/ZgRpg2mTgz4">
    <img src="https://img.youtube.com/vi/ZgRpg2mTgz4/hqdefault.jpg" width="600"/>
  </a>
</p>

<p align="center">
  <i>Click to watch the project demonstration.</i>
</p>

## Technology Stack

| Component | Technologies |
| :--- | :--- |
| Dashboard | HTML5, JavaScript |
| User Interface | Tailwind CSS |
| Data Visualisation | Chart.js |
| Research | Epidemiological and environmental economic modelling |
| Data | Census and demographic datasets |

The broader system architecture explored React, FastAPI, PostgreSQL/PostGIS, Redis and geospatial data processing for a potential scalable implementation.

## Repository Structure

```text
.
├── dashboard/
│   └── index.html
├── data/
│   ├── sub-district-rural.csv
│   ├── sub-district-urban.csv
│   └── sub-district-combined.csv
└── README.md
```

| Resource | Description |
| :--- | :--- |
| [Dashboard](./dashboard/index.html) | Interactive frontend prototype |
| [Rural Dataset](./data/sub-district-rural.csv) | Rural demographic data |
| [Urban Dataset](./data/sub-district-urban.csv) | Urban demographic data |
| [Combined Dataset](./data/sub-district-combined.csv) | Consolidated population data |
| [Presentation](https://www.canva.com/design/DAGz-iNaGM8/uBoqLaHft8HaRaRQMwmvAg/edit) | Detailed research and methodology |
| [Video](https://youtu.be/ZgRpg2mTgz4) | Project demonstration |

## Running Locally

Download or clone this repository and open `dashboard/index.html` in a browser.

Alternatively, run a local server:

```bash
cd dashboard
python3 -m http.server 8000
```

Visit `http://localhost:8000`.

An internet connection is required for externally hosted frontend dependencies.

## Research References

- WHO — Health Risks of Air Pollution in Europe (HRAPIE)
- CE Delft — Environmental Prices Handbook, EU28
- European Commission — Handbook on the External Costs of Transport
- Census of India, 2011
- World Bank — Purchasing Power Parity Indicators

## Limitations

This project is a research-oriented proof of concept. Population projections, pollution attribution and transferred economic parameters involve modelling assumptions.

The standalone dashboard contains illustrative data and prototype-level functionality. It is not a validated operational monitoring system.

## Acknowledgements

Developed under the guidance of mentors from Tata Steel during Women of Mettle 2025.

The experience gave me an opportunity to work on an industrial sustainability problem at the intersection of environmental science, public health, economics and technology.

---

<p align="center">
  <b>Kritika Shree</b><br/>
  Indian Institute of Technology Guwahati<br/>
  <a href="https://github.com/shreespace">GitHub</a>
</p>

<p align="center">
  <sub>Personal competition project. Not an official Tata Steel software product.</sub>
</p>
