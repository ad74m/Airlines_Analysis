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

**The problem.** Judging an airline means weighing three kinds of evidence that are published in separate places: where it flies, what passengers say about it, and what has gone wrong. No single view puts them side by side, so a well-rated airline can carry a troubling safety record and a safe airline can be poorly reviewed. Raw numbers mislead as well, because an airline with a handful of reviews or half-empty records distorts any ranking it lands in.

**The goal.** One trusted report that compares airlines on network, reputation and safety at the same time, and that shows its own limits instead of hiding them.

**What was built.** A single Power BI report: **16 report pages plus 2 tooltip pages**, a **12-table star-style model** fed by five cleaned workbooks, and **300 DAX measures in 15 display folders**. One airline dimension drives routes, reviews and accidents, so every page reads the same airline the same way.

<img src="Readme_Assets/coverage.svg" alt="Only 90 of 12,188 airlines are covered by all three lenses" width="100%">

> [!IMPORTANT]
> Only **90 airlines** of 12,188 have routes, reviews and a safety record together. The report is built around this fact rather than hiding it: the Executive Summary page shows the coverage of each lens before any comparison starts.

### How the project was built

Eight steps took the five sheets to the finished report, and each one produced something the next depends on.

<img src="Readme_Assets/build_steps.png" alt="The eight build steps from brief to delivery" width="100%">

- **00 Brief.** The brief asked for 16 pages, 2 tooltips, 12 tables, 239 measures and 44 visuals. The data arrived cleaned once already, but still carried traps that would break any measure written before they were handled.
- **01 Sources.** Five workbooks loaded into Power BI: airlines, routes, reviews, accidents and a per-airline safety summary.
- **02 Profile.** Every table profiled before a single measure existed: columns, data types, blanks, duplicates, and which rows do not belong in a ranking.
- **03 Clean.** Types, dates, blanks, duplicates and encoding fixed in Power Query, with a decision written down for each trap.
- **04 Model.** Twelve tables joined on `airline_id`, a bridge table for the routes-to-aircraft many-to-many, and inactive relationships for the alternative keys.
- **05 Measures.** 300 measures in 15 folders, covering KPIs, rankings, thresholds, dynamic labels and the validation checks.
- **06 Design.** Every page layout, header bar, card frame and colour drawn in Figma as a background image before any visual was placed.
- **07 Build.** Visuals, slicers, page navigation, drill-through, bookmarks and tooltip pages placed on those backgrounds.
- **08 Deliver.** Nine reconciliation checks at zero, ten data decisions logged on page P15, then documentation and the presentation.

<img src="Readme_Assets/divider.svg" width="100%" alt="">

<a id="dashboard-gallery"></a>

## <img src="Readme_Assets/icon_dashboard-gallery.svg" width="30" alt="">&nbsp; Dashboard Gallery

The Home page is the navigation hub: 15 page cards grouped by lens, the All / Active / Defunct buttons, and a shortcut to the data decisions. The pages then run network, then reputation, then safety.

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

Five workbooks, one grain each, joined on `airline_id`.

<img src="Readme_Assets/sources_pipeline.png" alt="Five workbooks, twelve tables, one report: the shape of the pipeline" width="100%">

| File | Model table | Rows | Content |
|---|---|---:|---|
| `airlines_clean.xlsx` | Dim_Airline | 12,188 | Airline profile: country, status, start and end year, fleet, hubs |
| `routes_enriched.xlsx` | Fact_Routes | 59,627 | Origin, destination, distance, international flag, aircraft codes |
| `skytrax_reviews.xlsx` | Fact_Reviews | 20,815 | Ratings, traveller type, cabin, review text |
| `accidents_events_clean.xlsx` | Fact_Accidents | 919 | Event type, date, aircraft, fatalities, hull loss |
| `airline_safety_summary.xlsx` | Safety_Summary | 558 | Per-airline accident totals |

The five files do not cover the same airlines, and that shapes the whole report:

| Coverage | Airlines | What it means |
|---|---:|---|
| In the airline list | 12,188 | 2,545 active, 9,643 defunct |
| With route data | 350 | A network can only be described for 2.9% of the list |
| With matched reviews | 426 | 19,876 of 20,815 reviews found an airline; 939 did not |
| With a safety record | 558 | A row exists only for airlines with at least one recorded event |
| **On all three lenses** | **90** | The only airlines that can be compared end to end |

<img src="Readme_Assets/divider.svg" width="100%" alt="">

<a id="data-model"></a>

## <img src="Readme_Assets/icon_data-model.svg" width="30" alt="">&nbsp; Data Model

One central table, **Dim_Airline**, sits at the centre and connects the facts: routes, reviews and accidents all join to it on `airline_id`. The diagram below is the entity-relationship view of all twelve tables, each one listing its full set of columns, with every relationship drawn from one key column to the other. It is drawn in one colour on a light ground: a thin frame around each table, a light band across its header, a solid line for an active relationship and a dashed line for an inactive one. Each end uses crow's-foot notation: a single bar with a `1` on the one side, three prongs on the many side.

<div align="center">
<img src="Readme_Assets/Airlines_Data_Model.svg" alt="Star schema: Dim_Airline at the centre with Fact_Routes, Fact_Reviews and Fact_Accidents around it, every table listing its columns, every relationship drawn from key column to key column" width="100%">
</div>

<p align="center"><sub><b>Animated diagram.</b> If it does not render, open <code>Readme_Assets/Airlines_Data_Model.png</code> for the same diagram as a still image.</sub></p>

<br>

| Table | Type | One row = | Why it exists |
|---|---|---|---|
| `Dim_Airline` | Dimension | one airline | The spine of the model: profile, status, country, lifespan, lens flags |
| `Fact_Routes` | Fact | airline + origin + destination | One route with distance, international flag, codeshare and stops |
| `Bridge_Route_Equipment` | Bridge | route + aircraft code | Splits the aircraft codes into 84,040 rows to break the many-to-many |
| `Dim_Aircraft` | Dimension | one aircraft code | Filters routes by aircraft through the bridge |
| `Dim_Airport` | Dimension | one IATA code | City and country for both ends of a route |
| `Fact_Reviews` | Fact | one review | Rating, recommendation, cabin, traveller type, review text |
| `Fact_ReviewScores` | Fact | review + category | The seven category scores unpivoted, with their own real/imputed flag |
| `Review_Words` | Fact | review + word | Word split of the review text, for the word cloud |
| `Fact_Accidents` | Fact | one event | Event type, date, fatalities, hull loss, shared-across-airlines flag |
| `Safety_Summary` | Aggregate | airline with an event | Totals per airline, used for validation only |
| `Dim_Date` | Date | one day | Year, month, era, and the old/new cutoff |
| `Dim_Year` | Date | one year | Decades, five-year periods and partial-period flags |

<br>

- **12 tables**, 15 relationships, 4 of them inactive. The inactive ones exist because airports and years each need more than one link, and they are switched on inside the measures with `USERELATIONSHIP`.
- Two relationships reach `Dim_Airport` from `Fact_Routes`. Origin is active and drives Routes Out; destination is inactive and drives Routes In, Airlines at Airport and Selected Routes.
- `Safety_Summary` joins `Dim_Airline` one to one. `Bridge_Route_Equipment` sits between `Fact_Routes` and `Dim_Aircraft` to carry the aircraft codes.
- Airline names are not unique (12,188 identifiers, 10,997 distinct names), so **`airline_id` is the only join key**. Joining on names would silently merge different airlines.

<img src="Readme_Assets/divider.svg" width="100%" alt="">

<a id="data-preparation"></a>

## <img src="Readme_Assets/icon_data-preparation.svg" width="30" alt="">&nbsp; Data Preparation

Cleaning was done in Power Query, and each problem and its decision is recorded in a Data Decision Log on page P15. Each trap below would have broken a measure if it had been left alone.

<img src="Readme_Assets/data_traps.png" alt="Ten data traps and the decision taken for each" width="100%">

| Problem | Decision |
|---|---|
| 939 reviews with no airline match (`airline_id = 0`) | Kept in total reviews, excluded from every airline-level measure |
| Imputed ratings (`imputed_cols`, 94.4% of reviews have at least one) | Replaced by null in the `*_real` columns, so averages use observed values only |
| Garbled text such as `Star PerÃº` from a wrong file encoding | Files read as UTF-8 (65001) and joined on `airline_id`, never on names |
| Mixed date formats: real dates, `YYYY-MM` text and year-only numbers | The `year` column used for yearly analysis; day-precision kept where it exists |
| Missing data | Kept as blank, never converted to 0. Blank fleet size means unknown, not zero |
| No safety summary row for an airline | Read as no recorded accident, and labelled that way. It is not proof of a clean record |
| Non-country rows (273 subnational, 101 continent lists) | Excluded from country visuals and the map |
| Routes without distance or international flag | Kept in totals, excluded from calculations that need those fields |
| "Unknown" cabin, traveller type and verification | Preserved as a separate category, not deleted |
| Duplicate or blank accident IDs | Removed |

<img src="Readme_Assets/divider.svg" width="100%" alt="">

<a id="analytical-method"></a>

## <img src="Readme_Assets/icon_analytical-method.svg" width="30" alt="">&nbsp; Analytical Method

**Eligibility before comparison.** An airline needs a minimum number of matched reviews (default 30) before it is rated, ranked or scored. Yearly ratings require at least 5 reviews, so a single review cannot become a trend.

### Quadrant Classification (Risk vs Reputation)

<div align="center">
<img src="Readme_Assets/quadrant.png" alt="Quadrant: Star, Loved but risky, Safe but disliked, Watch list" width="760">
</div>

### Health Score

<img src="Readme_Assets/health_score.png" alt="Health score weights: Reputation 40%, Safety 40%, Network 20%" width="100%">

```
Reputation = 10 x Bayesian average rating
Safety     = max(0, 100 x (1 - accidents per 1,000 routes / 20))
Network    = percentile rank on total routes

Health     = (40 x Reputation + 40 x Safety + 20 x Network) / 100     default weights
```

> [!NOTE]
> The Bayesian adjustment pulls the ratings of airlines with few reviews toward the overall average, so a high score requires both a good rating and enough evidence.

> [!NOTE]
> An airline with no recorded accident receives full safety points. Zero means nothing is recorded, not that nothing happened, and the ranking says so.

<img src="Readme_Assets/divider.svg" width="100%" alt="">

<a id="key-observations"></a>

## <img src="Readme_Assets/icon_key-observations.svg" width="30" alt="">&nbsp; Key Observations

<img src="Readme_Assets/observations.png" alt="Key observations: only 90 airlines overlap; ratings fell from 5.60 to 3.32; China holds 11.8% of routes but 1.6% of reviews; most safety counts lack an exposure denominator" width="100%">

- **Most of the list is defunct.** 2,545 of 12,188 airlines are still active, and they fly about 83% of all routes.
- **Ratings fell.** The average rating is 5.60 before 2020 and 3.32 from 2020 on. Seven of the eight airlines with the most recent reviews lost rating after the cutoff.
- **Every category scores low.** The seven rating categories all sit below 3.1 out of 5. Wifi is weakest at 2.22, then ground service at 2.45, and Wifi is also imputed in 83% of reviews, so it needs the most caution.
- **A bigger network does not mean a better rating.** The United States holds 12,784 routes and rates 3.87, while China holds 7,061 and rates 6.22. China holds 11.8% of all routes but only 1.6% of the reviews.
- **Safety is concentrated.** Crashes account for roughly two thirds of the 8,940 fatalities. Events peaked at 206 in 2005-2009 and have fallen since.
- **Age drives the safety counts.** Defunct airlines last a median of 5 years, and accidents per airline rise with age: 0.46 for airlines active 50 years or more against 0.01 for the youngest.

### What the report does not claim

- **Zero accidents is not a clean record.** A safety row exists for 558 of 12,188 airlines, so the other 11,630 are absent, not proven safe.
- **Accident counts are raw.** Only the health score normalises them, per 1,000 routes, because older airlines had more years in which to record an event.
- **Only 90 airlines can be compared end to end.** Every other airline is read one lens at a time.
- **Ratings rest partly on estimates.** 94.4% of reviews have at least one imputed category score, and Wifi is imputed in 83% of them.
- **Association is not cause.** The key influencers visual shows which category travels with a recommendation, not what produced it.
- **939 reviews belong to no airline** and appear only in totals.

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

### `Data Source` (13 MB)

The five cleaned workbooks the model is built from. Each holds a single sheet, exported from the CSV it was cleaned in, and every row is keyed on `airline_id`.

- **`airlines_clean.xlsx`**: 12,188 rows, 17 columns. Identity, country and `country_level`, status, `start_year` and `end_year`, `years_active`, `fleet_size` (filled for 23 airlines), hubs, and precomputed route summaries. Builds `Dim_Airline`.
- **`routes_enriched.xlsx`**: 59,627 rows, 13 columns. Origin and destination with city and country, `distance_km`, `is_international`, `codeshare`, `stops`, and the `equipment` list of aircraft codes. Builds `Fact_Routes`, and its equipment list is split into `Bridge_Route_Equipment`.
- **`skytrax_reviews.xlsx`**: 20,815 rows, 30 columns. Publication and flight dates, author country, verified flag, review title and text, overall rating, recommendation, the seven category scores, `imputed_cols` and `n_imputed`, traveller type, cabin class, aircraft and route. Builds `Fact_Reviews`, `Fact_ReviewScores` and `Review_Words`.
- **`accidents_events_clean.xlsx`**: 919 rows, 13 columns. Event date with a precision flag, event type, aircraft type, fatalities, fatal and hull-loss flags, and the shared-across-companies flag. Builds `Fact_Accidents`.
- **`airline_safety_summary.xlsx`**: 558 rows, 10 columns. Accident totals per airline with first and last accident year. Builds `Safety_Summary`, the table the validation checks reconcile against.

### `Documentation` (7.9 MB)

The written record of the project, 79 A4 pages, in Word and PDF.

- **`Airlines_Analysis_Documentation.docx`**: the editable source. Ten sections plus two appendices: project overview, report architecture and navigation, data overview and model, data preparation, analytical method and business rules, page-by-page documentation for all 16 pages and the tooltips, cross-page insights, data quality and limitations, technical implementation, and conclusions, followed by the measure inventory and a verification log.
- **`Airlines_Analysis_Documentation.pdf`**: the same document exported for reading, with the page screenshots and the model diagram in place.

### `Figma Backgrounds` (9.6 MB)

Eighteen PNG backgrounds, one per page: sixteen at 3840x2160 and the two tooltip backgrounds at 600x450. Each shows the empty page as it was designed, with the header bar, home button, reset button, section colour and empty card frames, and no text. These are the images set as the page background in Power BI.

### `Figma Backgrounds Titled` (11 MB)

The same eighteen pages with the title, subtitle and visual captions drawn into the background. Use these to see the intended layout of a page before any data is placed on it; the two tooltip versions are 1800x1350.

### `Presentation` (6.3 MB)

- **`FinalProject_Presentation.pptx`**: 65 slides at 16:9. It follows the order the work happened: the problem statement and the goal, the five-step roadmap, the cleaning decisions, the twelve tables and their relationships, the six business questions and the 300 measures, the three lenses and their coverage, the sixteen pages and two tooltips page by page, the delivery steps, and the team.

### `Project Files` (28 MB)

- **`Airlines_Analysis.pbix`**: the report itself, in Power BI import mode: the 16 report pages and 2 tooltips, the 12-table model, the 300 measures in 15 display folders, 204 visuals, 52 action buttons and 19 bookmarks.
- **`Modeling.png`**: the original dbdiagram.io export of the model at 2441x1530, with all twelve tables, their keys and their links. Kept as the historical reference; the Data Model section is drawn from `Readme_Assets/Airlines_Data_Model.svg` instead.

### `Project Requirements` (3 MB)

- **`Final Project Requirements.pdf`**: the brief the project was graded against, 76 pages. It sets the business case, the source data guide, the eight data traps, the twelve required tables, the page-by-page contents and visual mockups, the measure catalogue and the validation rules, so it is the reference for what each page had to contain.

### `Readme_Assets` (9.3 MB)

The images this README is built from. None of them is used inside the report.

- **`hero.svg` / `hero.png`**: the title banner at the top, drawn as a boarding pass with the four headline counts and the 90-airline badge.
- **`stats.png`**: the six-number strip under the banner: airlines, routes, reviews, safety events, measures and pages.
- **`Airlines_Data_Model.svg` / `Airlines_Data_Model.png`**: the entity-relationship diagram in the Data Model section, drawn in one colour on a light ground with a thin frame around every table. The SVG draws itself once on load and stays still when the reader asks for reduced motion; the PNG is the same diagram as a still image.
- **`build_steps.png` / `build_steps.svg`**: the eight build steps, from brief to delivery.
- **`sources_pipeline.png` / `sources_pipeline.svg`**: the five workbooks feeding the twelve tables.
- **`data_traps.png` / `data_traps.svg`**: the ten data traps and the decision taken for each.
- **`icon_*.svg`** (9 files): the section icons used in the navigation table and in the section headings.
- **`section_*.svg`** (5 files) with matching `.png`: the coloured banners that open each part of the gallery (network, reputation, safety, deep dives, documentation).
- **`divider.svg`**: the thin divider between sections.
- **`coverage.png` / `coverage.svg`**: the coverage chart in the overview, showing how few airlines carry all three lenses.
- **`quadrant.png`**: the risk-versus-reputation quadrant with its four named groups.
- **`health_score.png`**: the health score formula with its three weights.
- **`observations.png`**: the four headline findings.
- **`team.png`**: the team strip: team leader and two participants.
- **`Airlines_Poster.jpg`**: the project poster at 4320x5400, with the sixteen report pages and the team.
- **`footer.png`**: the closing banner.

### `Reports` (3.7 MB)

Eighteen PNG screenshots exported from Power BI, one per page, 1152-1159 px wide. `P00` to `P15` are the sixteen report pages and `T1`, `T2` are the two tooltip pages at 596x444. The `P` numbers follow the section grouping of the report (network, reputation, safety, deep dives, documentation), not the tab order of the pages, so the file names are the stable reference for a page.

<img src="Readme_Assets/divider.svg" width="100%" alt="">

<a id="team"></a>

## <img src="Readme_Assets/icon_team.svg" width="30" alt="">&nbsp; Team

Team Maadi: Adham Ashraf as team leader, with Ahmed Sameh and Muhammad Tarek. This is the graduation project of the Route Academy Data Analysis Diploma.

<img src="Readme_Assets/team.png" alt="Adham Ashraf (Team Leader), Ahmed Sameh and Muhammad Tarek (Team Participants)" width="100%">

<br>

<img src="Readme_Assets/Airlines_Poster.jpg" alt="Airlines Analysis poster: the dashboard pages and Team Maadi, Route graduation project" width="100%">

<br>

<img src="Readme_Assets/footer.png" alt="Airlines Analysis, Final Project, Route Academy" width="100%">
