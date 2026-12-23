<div align="center">

<img src="Readme_Assets/hero.svg" alt="Airlines Analysis: Routes, Reviews, Safety" width="100%">

<br>

![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![Power Query](https://img.shields.io/badge/Power_Query-2E7D6B?style=for-the-badge)
![DAX](https://img.shields.io/badge/DAX-300_Measures-4B2E83?style=for-the-badge)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Figma](https://img.shields.io/badge/Figma-A259FF?style=for-the-badge&logo=figma&logoColor=white)

<br>

<table>
<tr>
<td align="center" width="130"><a href="#overview"><img src="Readme_Assets/icon_overview.svg" width="40" alt=""><br><b>Overview</b></a></td>
<td align="center" width="130"><a href="#dashboard-gallery"><img src="Readme_Assets/icon_dashboard-gallery.svg" width="40" alt=""><br><b>Dashboards</b></a></td>
<td align="center" width="130"><a href="#data-model"><img src="Readme_Assets/icon_data-model.svg" width="40" alt=""><br><b>Data Model</b></a></td>
<td align="center" width="130"><a href="#analytical-method"><img src="Readme_Assets/icon_analytical-method.svg" width="40" alt=""><br><b>Method</b></a></td>
<td align="center" width="130"><a href="#key-observations"><img src="Readme_Assets/icon_key-observations.svg" width="40" alt=""><br><b>Findings</b></a></td>
<td align="center" width="130"><a href="#team"><img src="Readme_Assets/icon_team.svg" width="40" alt=""><br><b>Team</b></a></td>
</tr>
</table>

</div>

<br>

<img src="Readme_Assets/stats.png" alt="12,188 airlines, 59,627 routes, 20,815 reviews, 919 safety events, 300 DAX measures, 16 report pages" width="100%">

<img src="Readme_Assets/divider.svg" width="100%" alt="">

<a id="overview"></a>

## <img src="Readme_Assets/icon_overview.svg" width="30" alt="">&nbsp; Overview

Choosing an airline means weighing three kinds of evidence that are normally published in separate places: where the airline flies, what passengers say about it, and what has gone wrong. A highly rated airline can have a troubling safety record, and a safe one can be poorly reviewed. Raw numbers also mislead, because airlines with very few reviews or incomplete records distort rankings.

This project joins the three sources into a single model keyed on one airline identifier, and delivers a **sixteen-page Power BI report** that compares airlines on **network, reputation and safety**, while keeping every data limitation visible.

<img src="Readme_Assets/coverage.svg" alt="Only 90 of 12,188 airlines are covered by all three lenses" width="100%">

> [!IMPORTANT]
> Only **90 airlines** are covered by all three lenses. The report is built around this fact rather than hiding it.

<img src="Readme_Assets/divider.svg" width="100%" alt="">

<a id="dashboard-gallery"></a>

## <img src="Readme_Assets/icon_dashboard-gallery.svg" width="30" alt="">&nbsp; Dashboard Gallery

The Home page is the navigation hub. Pages are grouped into five sections.

<img src="Reports/P00_Home.png" alt="Home page" width="100%">

<br>

<img src="Readme_Assets/section_network.svg" alt="Network, 5 pages" width="100%">

<table>
<tr>
<td width="50%"><h4 align="center">Executive Summary</h4><sub>How large is the dataset, and how much of it supports each lens?</sub><br><br><img src="Reports/P01_Executive_Summary.png" alt="Executive Summary" width="100%"></td>
<td width="50%"><h4 align="center">Network Overview</h4><sub>How large and how international is the route network?</sub><br><br><img src="Reports/P03_Network_Overview.png" alt="Network Overview" width="100%"></td>
</tr>
<tr>
<td width="50%"><h4 align="center">Country Summary</h4><sub>How do home markets compare on routes and ratings?</sub><br><br><img src="Reports/P04_Country_Summary.png" alt="Country Summary" width="100%"></td>
<td width="50%"><h4 align="center">Airport and Route Explorer</h4><sub>Which airports hold the network together?</sub><br><br><img src="Reports/P09_Airport_and_Route_Explorer.png" alt="Airport and Route Explorer" width="100%"></td>
</tr>
<tr>
<td width="50%"><h4 align="center">Aircraft and Equipment</h4><sub>What flies, and how much fleet data exists?</sub><br><br><img src="Reports/P10_Aircraft_and_Equipment.png" alt="Aircraft and Equipment" width="100%"></td>
<td width="50%"></td>
</tr>
</table>

<br>

<img src="Readme_Assets/section_reputation.svg" alt="Reputation, 3 pages" width="100%">

<table>
<tr>
<td width="50%"><h4 align="center">Reviews By Date Summary</h4><sub>Have ratings changed since the 1 Jan 2024 cutoff?</sub><br><br><img src="Reports/P02_Reviews_By_Date_Summary.png" alt="Reviews By Date Summary" width="100%"></td>
<td width="50%"><h4 align="center">Reviews Analysis</h4><sub>What do passengers say, and which categories drive dissatisfaction?</sub><br><br><img src="Reports/P05_Reviews_Analysis.png" alt="Reviews Analysis" width="100%"></td>
</tr>
<tr>
<td width="50%"><h4 align="center">Traveller and Cabin</h4><sub>Who is unhappy?</sub><br><br><img src="Reports/P11_Traveller_and_Cabin.png" alt="Traveller and Cabin" width="100%"></td>
<td width="50%"></td>
</tr>
</table>

<br>

<img src="Readme_Assets/section_safety.svg" alt="Safety, 2 pages" width="100%">

<table>
<tr>
<td width="50%"><h4 align="center">Safety Analysis</h4><sub>What events occurred, how severe were they, and when?</sub><br><br><img src="Reports/P06_Safety_Analysis.png" alt="Safety Analysis" width="100%"></td>
<td width="50%"><h4 align="center">Safety Deep Dive</h4><sub>What is behind the figures: event mix, airline age, status?</sub><br><br><img src="Reports/P13_Safety_Deep_Dive.png" alt="Safety Deep Dive" width="100%"></td>
</tr>
</table>

<br>

<img src="Readme_Assets/section_deepdives.svg" alt="Deep Dives, 4 pages" width="100%">

<table>
<tr>
<td width="50%"><h4 align="center">Airline Scorecard</h4><sub>How does each airline look on all three lenses?</sub><br><br><img src="Reports/P07_Airline_Scorecard.png" alt="Airline Scorecard" width="100%"></td>
<td width="50%"><h4 align="center">Airline Profile</h4><sub>The full picture for one airline (drill-through)</sub><br><br><img src="Reports/P08_Airline_Profile.png" alt="Airline Profile" width="100%"></td>
</tr>
<tr>
<td width="50%"><h4 align="center">Airline Lifecycle</h4><sub>How do airlines start, survive and end?</sub><br><br><img src="Reports/P12_Airline_Lifecycle.png" alt="Airline Lifecycle" width="100%"></td>
<td width="50%"><h4 align="center">Risk vs Reputation</h4><sub>Which airlines are both well regarded and safe?</sub><br><br><img src="Reports/P14_Risk_vs_Reputation.png" alt="Risk vs Reputation" width="100%"></td>
</tr>
</table>

<br>

<img src="Readme_Assets/section_docs.svg" alt="Documentation and Tooltips, 3 pages" width="100%">

<table>
<tr>
<td width="50%"><h4 align="center">Data Quality and Documentation</h4><sub>Can I trust the numbers?</sub><br><br><img src="Reports/P15_Data_Quality_and_Documentation.png" alt="Data Quality and Documentation" width="100%"></td>
<td width="50%"><h4 align="center">Tooltip: Airline Trend</h4><sub>Hover preview for any airline</sub><br><br><img src="Reports/T1_Tooltip_Airline.png" alt="Tooltip: Airline Trend" width="100%"></td>
</tr>
<tr>
<td width="50%"><h4 align="center">Tooltip: Airport</h4><sub>Hover preview for any airport</sub><br><br><img src="Reports/T2_Tooltip_Airport.png" alt="Tooltip: Airport" width="100%"></td>
<td width="50%"></td>
</tr>
</table>

<br>

### Interaction Design

| Feature | What it does |
|---|---|
| **Synchronized slicer** | One Active/Defunct selection applied across all pages |
| **Reset buttons** | Clear every filter on a page in one click |
| **Drill-through** | Jump from any airline to its full profile |
| **Tooltip pages** | Two custom tooltips for airlines and airports |
| **Adjustable thresholds** | Minimum reviews, minimum routes, top N, score weights, cutoff date |

<img src="Readme_Assets/divider.svg" width="100%" alt="">

<a id="data-sources"></a>

## <img src="Readme_Assets/icon_data-sources.svg" width="30" alt="">&nbsp; Data Sources

| File | Model table | Rows | Content |
|---|---|---:|---|
| `airlines_clean.xlsx` | Dim_Airline | 12,188 | Airline profile: country, status, start and end year, fleet, hubs |
| `routes_enriched.xlsx` | Fact_Routes | 59,627 | Origin, destination, distance, international flag, aircraft codes |
| `skytrax_reviews.xlsx` | Fact_Reviews | 20,815 | Ratings, traveller type, cabin, review text |
| `accidents_events_clean.xlsx` | Fact_Accidents | 919 | Event type, date, aircraft, fatalities, hull loss |
| `airline_safety_summary.xlsx` | Safety_Summary | 558 | Per-airline accident totals |

<img src="Readme_Assets/divider.svg" width="100%" alt="">

<a id="data-model"></a>

## <img src="Readme_Assets/icon_data-model.svg" width="30" alt="">&nbsp; Data Model

One central table, **Dim_Airline**, connects the facts. Facts hold events, dimensions describe them. Dark boxes are fact tables, outlined boxes are dimensions and shaded boxes are helper tables. Dashed lines are inactive relationships, activated only inside specific DAX measures.

<div align="center">
<img src="Project%20Files/Modeling.png" alt="Data model" width="100%">
</div>

<br>

- **12 core tables**, 15 relationships, 4 of them inactive.
- A **bridge table** splits aircraft codes into 84,040 route-aircraft rows to resolve the many-to-many link.
- Airline names are not unique (12,188 identifiers, 10,971 distinct names), so **`airline_id` is the only join key**.

<img src="Readme_Assets/divider.svg" width="100%" alt="">

<a id="data-preparation"></a>

## <img src="Readme_Assets/icon_data-preparation.svg" width="30" alt="">&nbsp; Data Preparation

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

<img src="Readme_Assets/divider.svg" width="100%" alt="">

<a id="analytical-method"></a>

## <img src="Readme_Assets/icon_analytical-method.svg" width="30" alt="">&nbsp; Analytical Method

**Eligibility before comparison.** An airline needs a minimum number of matched reviews (default 30) before it is rated, ranked or scored. Yearly ratings require at least 5 reviews.

### Quadrant Classification (Risk vs Reputation)

<div align="center">
<img src="Readme_Assets/quadrant.png" alt="Quadrant: Star, Loved but risky, Safe but disliked, Watch list" width="760">
</div>

### Health Score

Weights are adjustable from the report.

<img src="Readme_Assets/health_score.png" alt="Health score weights: Reputation 40%, Safety 40%, Network 20%" width="100%">

```
Reputation = 10 x Bayesian average rating
Safety     = max(0, 100 x (1 - accidents per 1,000 routes / 20))
Network    = percentile rank on total routes

Health     = (40 x Reputation + 40 x Safety + 20 x Network) / 100     default weights
```

> [!NOTE]
> The Bayesian adjustment pulls the ratings of airlines with few reviews toward the overall average, so a high score requires both a good rating and enough evidence.

<img src="Readme_Assets/divider.svg" width="100%" alt="">

<a id="key-observations"></a>

## <img src="Readme_Assets/icon_key-observations.svg" width="30" alt="">&nbsp; Key Observations

<img src="Readme_Assets/observations.png" alt="Key observations: only 90 airlines overlap; ratings fell from 5.60 to 3.32; China holds 11.8% of routes but 1.6% of reviews; most safety counts lack an exposure denominator" width="100%">

<img src="Readme_Assets/divider.svg" width="100%" alt="">

<a id="repository-structure"></a>

## <img src="Readme_Assets/icon_repository-structure.svg" width="30" alt="">&nbsp; Repository Structure

```
.
├── Data Source               Five cleaned Excel workbooks
├── Documentation             Full project documentation (DOCX and PDF)
├── Figma Backgrounds         Page background designs
├── Figma Backgrounds Titled  Page backgrounds with titles
├── Presentation              Final project presentation
├── Project Files             Power BI file and data model image
├── Project Requirements      Final project requirements
├── Readme_Assets             Graphics used in this README
└── Reports                   Screenshots of every report page
```

<img src="Readme_Assets/divider.svg" width="100%" alt="">

<a id="team"></a>

## <img src="Readme_Assets/icon_team.svg" width="30" alt="">&nbsp; Team

<img src="Readme_Assets/team.png" alt="Adham Ashraf (Team Leader), Ahmed Sameh and Muhammad Tarek (Team Participants)" width="100%">

<br>

<img src="Readme_Assets/Airlines_Poster.jpg" alt="Airlines Analysis poster: the dashboard pages and Team Maadi, Route graduation project" width="100%">

<br>

<img src="Readme_Assets/footer.png" alt="Airlines Analysis, Final Project, Route Academy" width="100%">
