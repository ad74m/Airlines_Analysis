<div align="center">

# Airlines Analysis

### Routes, Reviews and Safety in one Power BI report

![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![Power Query](https://img.shields.io/badge/Power_Query-2E7D6B?style=for-the-badge)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Figma](https://img.shields.io/badge/Figma-A259FF?style=for-the-badge&logo=figma&logoColor=white)

Final Project - Route Academy

<br>

<img src="Reports/P00_Home.png" alt="Airlines Analysis home page" width="860">

</div>

---

## Overview

Choosing an airline means weighing three kinds of evidence that are normally published in separate places: where the airline flies, what passengers say about it, and what has gone wrong. A highly rated airline can have a troubling safety record, and a safe one can be poorly reviewed. Raw numbers also mislead, because airlines with very few reviews or incomplete records distort rankings.

This project joins the three sources into a single model keyed on one airline identifier, and delivers a **sixteen-page Power BI report** that compares airlines on **network, reputation and safety**, while keeping every data limitation visible.

## Project at a Glance

| | |
|---|---|
| **12,188** airlines | 2,545 active and 9,643 defunct |
| **59,627** routes | 350 airlines across 2,983 airports |
| **20,815** passenger reviews | 2002 to 2025, 19,876 matched to 426 airlines |
| **919** safety events | 2000 to 2026, covering 558 airlines |
| **300** DAX measures | Organized in 15 display folders |
| **16** report pages | Plus 2 tooltip pages and 1 drill-through page |

Only **90 airlines** are covered by all three lenses. The report is built around this fact rather than hiding it.

## Report Structure

The Home page is the navigation hub. Pages are grouped into five sections, each with its own color.

| Section | Page | Question it answers |
|---|---|---|
| **Network** | Executive Summary | How large is the dataset, and how much of it supports each lens? |
| | Network Overview | How large and how international is the route network? |
| | Country Summary | How do home markets compare on routes and ratings? |
| | Airport and Route Explorer | Which airports hold the network together? |
| | Aircraft and Equipment | What flies, and how much fleet data exists? |
| **Reputation** | Reviews By Date Summary | Have ratings changed since the 1 Jan 2024 cutoff? |
| | Reviews Analysis | What do passengers say, and which categories drive dissatisfaction? |
| | Traveller and Cabin | Who is unhappy? |
| **Safety** | Safety Analysis | What events occurred, how severe were they, and when? |
| | Safety Deep Dive | What is behind the figures: event mix, airline age, status? |
| **Deep Dives** | Airline Scorecard | How does each airline look on all three lenses? |
| | Airline Profile | What is the full picture for one airline? (drill-through) |
| | Airline Lifecycle | How do airlines start, survive and end? |
| | Risk vs Reputation | Which airlines are both well regarded and safe? |
| **Documentation** | Data Quality and Documentation | Can I trust the numbers? |

**Interaction design:** a synchronized Active/Defunct slicer across all pages, reset buttons, drill-through to any airline, two tooltip pages, and adjustable thresholds (minimum reviews, minimum routes, top N, score weights, cutoff date).

### Page Previews

<details>
<summary><b>Network</b></summary>
<br>

<table>
<tr><td width="50%"><b>Executive Summary</b><br><img src="Reports/P01_Executive_Summary.png" alt="Executive Summary" width="100%"></td><td width="50%"><b>Network Overview</b><br><img src="Reports/P03_Network_Overview.png" alt="Network Overview" width="100%"></td></tr>
<tr><td width="50%"><b>Country Summary</b><br><img src="Reports/P04_Country_Summary.png" alt="Country Summary" width="100%"></td><td width="50%"><b>Airport and Route Explorer</b><br><img src="Reports/P09_Airport_and_Route_Explorer.png" alt="Airport and Route Explorer" width="100%"></td></tr>
<tr><td width="50%"><b>Aircraft and Equipment</b><br><img src="Reports/P10_Aircraft_and_Equipment.png" alt="Aircraft and Equipment" width="100%"></td><td width="50%"></td></tr>
</table>

</details>

<details>
<summary><b>Reputation</b></summary>
<br>

<table>
<tr><td width="50%"><b>Reviews By Date Summary</b><br><img src="Reports/P02_Reviews_By_Date_Summary.png" alt="Reviews By Date Summary" width="100%"></td><td width="50%"><b>Reviews Analysis</b><br><img src="Reports/P05_Reviews_Analysis.png" alt="Reviews Analysis" width="100%"></td></tr>
<tr><td width="50%"><b>Traveller and Cabin</b><br><img src="Reports/P11_Traveller_and_Cabin.png" alt="Traveller and Cabin" width="100%"></td><td width="50%"></td></tr>
</table>

</details>

<details>
<summary><b>Safety</b></summary>
<br>

<table>
<tr><td width="50%"><b>Safety Analysis</b><br><img src="Reports/P06_Safety_Analysis.png" alt="Safety Analysis" width="100%"></td><td width="50%"><b>Safety Deep Dive</b><br><img src="Reports/P13_Safety_Deep_Dive.png" alt="Safety Deep Dive" width="100%"></td></tr>
</table>

</details>

<details>
<summary><b>Deep Dives</b></summary>
<br>

<table>
<tr><td width="50%"><b>Airline Scorecard</b><br><img src="Reports/P07_Airline_Scorecard.png" alt="Airline Scorecard" width="100%"></td><td width="50%"><b>Airline Profile</b><br><img src="Reports/P08_Airline_Profile.png" alt="Airline Profile" width="100%"></td></tr>
<tr><td width="50%"><b>Airline Lifecycle</b><br><img src="Reports/P12_Airline_Lifecycle.png" alt="Airline Lifecycle" width="100%"></td><td width="50%"><b>Risk vs Reputation</b><br><img src="Reports/P14_Risk_vs_Reputation.png" alt="Risk vs Reputation" width="100%"></td></tr>
</table>

</details>

<details>
<summary><b>Documentation and Tooltips</b></summary>
<br>

<table>
<tr><td width="50%"><b>Data Quality and Documentation</b><br><img src="Reports/P15_Data_Quality_and_Documentation.png" alt="Data Quality and Documentation" width="100%"></td><td width="50%"><b>Tooltip: Airline Trend</b><br><img src="Reports/T1_Tooltip_Airline.png" alt="Tooltip: Airline Trend" width="100%"></td></tr>
<tr><td width="50%"><b>Tooltip: Airport</b><br><img src="Reports/T2_Tooltip_Airport.png" alt="Tooltip: Airport" width="100%"></td><td width="50%"></td></tr>
</table>

</details>

## Data Sources

| File | Model table | Rows | Content |
|---|---|---|---|
| `airlines_clean.xlsx` | Dim_Airline | 12,188 | Airline profile: country, status, start and end year, fleet, hubs |
| `routes_enriched.xlsx` | Fact_Routes | 59,627 | Origin, destination, distance, international flag, aircraft codes |
| `skytrax_reviews.xlsx` | Fact_Reviews | 20,815 | Ratings, traveller type, cabin, review text |
| `accidents_events_clean.xlsx` | Fact_Accidents | 919 | Event type, date, aircraft, fatalities, hull loss |
| `airline_safety_summary.xlsx` | Safety_Summary | 558 | Per-airline accident totals |

## Data Model

One central table, **Dim_Airline**, connects the facts. Facts hold events, dimensions describe them. Dark boxes are fact tables, outlined boxes are dimensions and shaded boxes are helper tables. Dashed lines are inactive relationships, activated only inside specific DAX measures.

<div align="center">
<img src="Project%20Files/Modeling.png" alt="Data model" width="860">
</div>

- **12 core tables**, 15 relationships, 4 of them inactive.
- A **bridge table** splits aircraft codes into 84,040 route-aircraft rows to resolve the many-to-many link.
- Airline names are not unique (12,188 identifiers, 10,971 distinct names), so **airline_id is the only join key**.

## Data Preparation

Cleaning was done in Power Query, and each data problem and its decision is recorded in a Data Decision Log inside the report.

| Problem | Decision |
|---|---|
| 939 reviews with no airline match | Kept in total reviews, excluded from every airline-level measure |
| Imputed ratings | Replaced by null in `*_real` columns, so averages use observed values only |
| Missing data | Kept as blank, never converted to 0 |
| Non-country rows (subnational, continent lists) | Excluded from country visuals and the map |
| Routes without distance or international flag | Kept in totals, excluded from calculations that need those fields |
| "Unknown" categories | Preserved as a separate category |
| Duplicate or blank accident IDs | Removed |

## Analytical Method

**Eligibility before comparison.** An airline needs a minimum number of matched reviews (default 30) before it is rated, ranked or scored. Yearly ratings require at least 5 reviews.

**Quadrant classification** on Risk vs Reputation:

| | Not risky | Risky |
|---|---|---|
| **High rating** | Star | Loved but risky |
| **Low rating** | Safe but disliked | Watch list |

**Health Score**, with weights adjustable from the report:

```
Reputation = 10 x Bayesian average rating
Safety     = max(0, 100 x (1 - accidents per 1,000 routes / 20))
Network    = percentile rank on total routes

Health     = (40 x Reputation + 40 x Safety + 20 x Network) / 100     default weights
```

The Bayesian adjustment pulls the ratings of airlines with few reviews toward the overall average, so a high score requires both a good rating and enough evidence.

## Key Observations

- **The three lenses overlap very little.** Only 90 airlines have routes, reviews and safety records together, which limits every cross-lens page.
- **Ratings declined over time.** The average rating is 5.60 before 2020 and 3.32 afterwards, though recent review volume is thin.
- **Review voice is concentrated.** China holds 11.8% of routes but 1.6% of reviews.
- **Most safety counts have no exposure denominator.** Only accidents per 1,000 routes and per 10 airline-years adjust for size.

## Limitations

The report is descriptive and diagnostic. It makes no causal claims and contains no financial, punctuality, pricing or passenger-volume data. Airlines with no recorded accident cannot be distinguished from airlines outside the safety file. It should be read as a structured way of looking at the available evidence, not as a ranking of airlines by safety or quality.

## Repository Structure

```
.
├── Data Source               Five cleaned Excel workbooks
├── Documentation             Full project documentation (DOCX and PDF)
├── Figma Backgrounds         Page background designs
├── Figma Backgrounds Titled  Page backgrounds with titles
├── Presentation              Final project presentation
├── Project Files             Power BI file and data model image
├── Project Requirements      Final project requirements
└── Reports                   Screenshots of every report page
```

## Getting Started

1. Clone or download the repository.
2. Open `Airlines_Analysis.pbix` from the `Project Files` folder in **Power BI Desktop**.
3. If the data does not load, go to **Transform data > Data source settings** and point each source to the local `Data Source` folder.
4. Start from the **Home** page and follow the navigation tiles.

For the full technical reference, including page-by-page notes, the measure inventory and the validation log, see the documentation in the `Documentation` folder.

## Team

| Name | Role |
|---|---|
| **Adham Ashraf** | Team Leader |
| **Ahmed Sameh** | Team Participant |
| **Muhammad Tarek** | Team Participant |
