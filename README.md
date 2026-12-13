[README.md](https://github.com/user-attachments/files/36281800/README.md)
# HR Analytics Dashboard (Power BI)

An interactive Power BI report that brings together three HR areas in one place: **workforce overview**, **training & development** and **recruitment**. The report is built on a star-style data model, custom DAX measures, Power Query transformations and a Figma-designed interface (custom page backgrounds, sidebar navigation, pop-out filter panels, drill-through and tooltip pages).

> **Status:** completed portfolio project · **Tool:** Power BI Desktop · **Design:** Figma · **Canvas:** 1280 × 720


![Overview](docs/images/overview.png)

---# HR Analytics Dashboard (Power BI)

An interactive Power BI report that brings together three HR areas in one place: **workforce overview**, **training & development** and **recruitment**. The report is built on a star-style data model, custom DAX measures, Power Query transformations and a Figma-designed interface (custom page backgrounds, sidebar navigation, pop-out filter panels, drill-through and tooltip pages).

> **Status:** completed portfolio project · **Tool:** Power BI Desktop · **Design:** Figma · **Canvas:** 1280 × 720

![Overview](docs/images/overview.png)

---

## Table of contents

1. [Business questions](#business-questions)
2. [Report pages](#report-pages)
3. [Key findings](#key-findings)
4. [Data source and credits](#data-source-and-credits)
5. [Data model](#data-model)
6. [Data preparation (Power Query)](#data-preparation-power-query)
7. [DAX measures](#dax-measures)
8. [Design and UX](#design-and-ux)
9. [Repository structure](#repository-structure)
10. [How to open the report](#how-to-open-the-report)
11. [Limitations](#limitations)
12. [Skills demonstrated](#skills-demonstrated)
13. [Author](#author)

---

## Business questions

The report is designed to answer questions an HR manager would ask:

- How many employees do we have, how long do they stay, and how many people joined and left in 2023?
- Which departments are largest, and how is the workforce structured by age group and employment type?
- How much do we spend on training, which type of training costs most, and how many trainings end successfully?
- Does higher training spend go together with higher employee ratings?
- Where are candidates in the hiring pipeline, how many receive an offer or are rejected, and what salary do they expect?
- How does the number of applications compare to the number of employees over time?

## Report pages

| Page | Purpose | Main content |
|---|---|---|
| **LP** (landing page) | Entry point | Navigation buttons to Overview, Training and Recruitment |
| **Overview Dashboard** | Workforce summary | KPI cards (employees, hires and leavers 2023, tenure), employees by department, age and employment classification donuts, application status table, employees vs. candidates over time, training status table |
| **Training Dashboard** | Training effectiveness and cost | KPI cards (total cost, employees trained, average cost per training, success rate), cost by training type, outcome mix by department, cost over time, cost per employee vs. average rating (scatter), department summary table |
| **Recruitment Dashboard** | Hiring pipeline | KPI cards (total candidates, offer rate, rejection rate, average desired salary), candidates by status, status mix by education level, candidates over time, desired salary bands, top job titles |
| **Department Details** | Drill-through page | Detail for a selected department: employee table, age/gender/race/classification breakdowns, employees vs. candidates trend |
| **Tooltip** | Report-page tooltip | Candidates by education level (treemap) |

Navigation between pages uses the sidebar buttons; **Overview**, **Training** and **Recruitment** have a filter button that opens a pop-out slicer panel (implemented with bookmarks).

| Training | Recruitment |
|---|---|
| ![Training](docs/images/training.png) | ![Recruitment](docs/images/recruitment.png) |

## Key findings

All figures come from the dataset as loaded in the report (no filters applied).

**Workforce (Overview)**
- 3,000 employees; 335 hires and 596 leavers in 2023; average tenure of about 3.3 years.
- Production is by far the largest department (about 2,000 employees).

**Training**
- Total training spend: **$1.79M**, average cost per training: **$597**.
- Success rate (outcome *Completed* or *Passed*): **50.3%**. Differences between departments are small (roughly 49.9% to 52.5%).
- Internal trainings account for about $962K and external for about $830K of the total cost.
- Monthly cost is fairly flat (about $0.12M to $0.16M) with a single clear peak in March (about $0.27M).
- Production concentrates most of the training volume (about 2,020 trained employees and $1.25M of the spend).

**Recruitment**
- 3,000 candidates between May and August 2023 (August is a partial month, data until August 3).
- Offer rate **20.3%**, rejection rate **19.8%**; average desired salary about **65,080**.
- Candidates are spread almost evenly across the five statuses (Applied, In Review, Interviewing, Offered, Rejected) and across education levels, which indicates a synthetic dataset. Conclusions should therefore be read as a demonstration of the analysis, not as real business insight.

## Data source and credits

The dataset and the starting data model come from the Power BI course by **Dagmara Anuszczyk**. I used them to practise data modelling, DAX, Power Query and report design. The visual design (Figma backgrounds), the Training and Recruitment pages and the related measures were built by me as an extension of the course project.

The data remains the property of its original author. This repository is for educational and portfolio purposes only.

## Data model

Tables in the model:

| Table | Role |
|---|---|
| `EmployeeData` | Employee dimension and attributes (department, division, business unit, state, gender, classification, start date and others) |
| `TrainingDevelopmentData` | Training records (employee, type, outcome, cost, training date) |
| `RecruitmentData` | Applications (applicant, application date, job title, education level, desired salary, status and others) |
| `EmployeeEngagementSurvey` | Engagement and satisfaction survey results |
| `DepartmentEngagementScore` | Engagement aggregated by department |
| `Employess vs Candidates` | Helper table used to compare employees and candidates |
| `Dates`, `Dates2` | Calendar tables |
| `_MeasureTable` | Container for all DAX measures |

Key relationships:

- `EmployeeData` ↔ `TrainingDevelopmentData` on Employee ID (one-to-one).
- `RecruitmentData[Application Date]` → `Dates[Date]` (many-to-one, active).
- `TrainingDevelopmentData[Training Date]` → `Dates[Date]` (many-to-one, **inactive**, activated in DAX with `USERELATIONSHIP`).
- `EmployeeData[Start Date]` → `Dates[Date]` (inactive; used in time-based measures).
- `EmployeeData` ↔ `EmployeeEngagementSurvey` and `DepartmentEngagementScore` on employee and department keys.

![Data model](docs/images/data-model.png)

## Data preparation (Power Query)

- Data cleaning and type conversion for all source tables.
- Conditional columns added to control sort order in visuals (a calculated DAX column cannot be used here because it creates a circular dependency with *Sort by column*):
  - `Status Order` for recruitment status: Applied (1), In Review (2), Interviewing (3), Offered (4), Rejected (5).
  - `Educational Order` for education level: High School (1), Bachelor's Degree (2), Master's Degree (3), PhD (4).
  - `Salary Band` and `Salary Band Order` for desired salary: <40K, 40-60K, 60-80K, 80K+.
  - `Training Outcome Order`: Completed (1), Passed (2), Incomplete (3), Failed (4).
- Helper columns are hidden in the report view.

## DAX measures

All measures live in `_MeasureTable`, grouped into display folders (General, Employee Engagement, Employee Performance, Employees, Training, Salary Analysis, Recruitment).

### Training

```dax
Total Training Cost = SUM ( TrainingDevelopmentData[Training Cost] )

Total Trainings = COUNTROWS ( TrainingDevelopmentData )

Employees Trained = DISTINCTCOUNT ( TrainingDevelopmentData[🔑 Employee ID] )

Avg Cost per Training = DIVIDE ( [Total Training Cost], [Total Trainings] )

Training Coverage % = DIVIDE ( [Employees Trained], [Total Employees] )

Success Rate =
DIVIDE (
    CALCULATE (
        [Total Trainings],
        TrainingDevelopmentData[Training Outcome] IN { "Completed", "Passed" }
    ),
    [Total Trainings]
)

Cost per Completed Training =
DIVIDE (
    [Total Training Cost],
    CALCULATE (
        [Total Trainings],
        TrainingDevelopmentData[Training Outcome] = "Completed"
    )
)

Cost Share % =
DIVIDE (
    [Total Training Cost],
    CALCULATE ( [Total Training Cost], ALLSELECTED () )
)

-- Uses the inactive relationship Training Date -> Dates
Training Cost by Training Date =
CALCULATE (
    [Total Training Cost],
    USERELATIONSHIP ( TrainingDevelopmentData[Training Date], Dates[🔑 Date] )
)
```

### Recruitment

```dax
Offer Rate =
DIVIDE (
    COALESCE (
        CALCULATE ( [Total Candidates], RecruitmentData[Status] = "Offered" ),
        0
    ),
    [Total Candidates]
)

Rejection Rate =
DIVIDE (
    COALESCE (
        CALCULATE ( [Total Candidates], RecruitmentData[Status] = "Rejected" ),
        0
    ),
    [Total Candidates]
)

Avg Desired Salary = AVERAGE ( RecruitmentData[Desired Salary] )

-- Tie-breaker so that the Top N filter returns exactly N job titles
Job Title Rank Key =
[Total Candidates] + DIVIDE ( [Avg Desired Salary], 10000000 )
```

### Other measures used in the report

The definitions of these measures are available in the `.pbix` file.

| Measure | Used for |
|---|---|
| `Total Employees` | Employee counts across pages |
| `Total Candidates` | Candidate counts across pages |
| `Number of New Hires 2023`, `Employees Left 2023` | Overview KPIs |
| `Average Employee Tenure in Years` | Overview KPI, Department Details |
| `Employees Starting On Or Before` | Headcount trend |
| `Percentage Of Female` | Overview donut |
| `Applicants for Engineer Positions`, `High Earners Applicants` | Application status table |
| `Average Training Cost Per Employee` | Training scatter and tables |
| `Average Employee Rating`, `Average Age by Department`, `Number Of Active Employees` | Department views |

## Design and UX

- **Figma backgrounds.** Every page uses a custom 1280 × 720 background exported from Figma (rounded tiles, sidebar, title), with visuals placed on top of the tiles. The tiles were designed on a shared grid so all pages look consistent.
- **Colour palette** (defined in the custom report theme):

  | Colour | Hex | Use |
  |---|---|---|
  | Navy | `#003366` | Primary series, KPI values, text |
  | Light blue | `#7BCFFF` | Employees, secondary series |
  | Orange | `#FFA726` | Candidates, accent |
  | Green | `#2E8B57` | Positive outcomes (Completed, Offered) |
  | Red | `#D64545` | Negative outcomes (Failed, Rejected) |

  The same entity keeps the same colour on every page (for example candidates are always orange).
- **Navigation.** Sidebar buttons on every page plus a landing page.
- **Filters on demand.** A filter button toggles a slicer panel using bookmarks, which keeps the main canvas uncluttered.
- **Drill-through.** The department table can drill through to *Department Details* (filtered by `Department Type`).
- **Tooltip page.** A dedicated tooltip page shows candidates by education level.
- **Partial month note.** The candidates-over-time tooltip explains that the last month contains data only until August 3.

## Repository structure

```
.
├── HR-Analytics.pbix            # Power BI report
├── README.md
└── docs/
    ├── images/                  # Screenshots used in this README
    └── figma/                   # SVG page backgrounds exported from Figma
```

## How to open the report

1. Install the latest **Power BI Desktop** (free, Windows).
2. Download the `.pbix` file from this repository.
3. Open it in Power BI Desktop. The data is embedded in the file, so no connection setup is needed.

## Limitations

- The dataset appears to be **synthetic**, so distributions are very even and differences between groups are small. The project demonstrates methods, not real-world conclusions.
- Recruitment data covers May to August 2023 only; August is a partial month.
- `Years of Experience` in the recruitment data is empty, so experience-based analysis was not included.
- Slicers on the Recruitment page filter only recruitment data. There is no relationship between `RecruitmentData` and `EmployeeData`.

## Skills demonstrated

- Data modelling: star-style schema, role-playing date tables, inactive relationships with `USERELATIONSHIP`
- DAX: `CALCULATE`, `DIVIDE`, `COALESCE`, iterators and filter-context control, time-based measures
- Power Query: cleaning, conditional columns for custom sorting
- Report design: Figma-based layout, consistent palette, bookmarks, drill-through, tooltip pages, page navigation
- Data storytelling: KPI-first layout and clear business questions per page

## Author

**Your Name**  
[LinkedIn](https://www.linkedin.com/in/your-profile) · [GitHub](https://github.com/MarekLem)


## Table of contents

1. [Business questions](#business-questions)
2. [Report pages](#report-pages)
3. [Key findings](#key-findings)
4. [Data model](#data-model)
5. [Data preparation (Power Query)](#data-preparation-power-query)
6. [DAX measures](#dax-measures)
7. [Design and UX](#design-and-ux)
8. [Repository structure](#repository-structure)
9. [How to open the report](#how-to-open-the-report)
10. [Limitations](#limitations)
11. [Skills demonstrated](#skills-demonstrated)
12. [Author](#author)

---

## Business questions

The report is designed to answer questions an HR manager would ask:

- How many employees do we have, how long do they stay, and how many people joined and left in 2023?
- Which departments are largest, and how is the workforce structured by age group and employment type?
- How much do we spend on training, which type of training costs most, and how many trainings end successfully?
- Does higher training spend go together with higher employee ratings?
- Where are candidates in the hiring pipeline, how many receive an offer or are rejected, and what salary do they expect?
- How does the number of applications compare to the number of employees over time?

## Report pages

| Page | Purpose | Main content |
|---|---|---|
| **LP** (landing page) | Entry point | Navigation buttons to Overview, Training and Recruitment |
| **Overview Dashboard** | Workforce summary | KPI cards (employees, hires and leavers 2023, tenure), employees by department, age and employment classification donuts, application status table, employees vs. candidates over time, training status table |
| **Training Dashboard** | Training effectiveness and cost | KPI cards (total cost, employees trained, average cost per training, success rate), cost by training type, outcome mix by department, cost over time, cost per employee vs. average rating (scatter), department summary table |
| **Recruitment Dashboard** | Hiring pipeline | KPI cards (total candidates, offer rate, rejection rate, average desired salary), candidates by status, status mix by education level, candidates over time, desired salary bands, top job titles |
| **Department Details** | Drill-through page | Detail for a selected department: employee table, age/gender/race/classification breakdowns, employees vs. candidates trend |
| **Tooltip** | Report-page tooltip | Candidates by education level (treemap) |

Navigation between pages uses the sidebar buttons; **Overview**, **Training** and **Recruitment** have a filter button that opens a pop-out slicer panel (implemented with bookmarks).


| Training | Recruitment |
|---|---|
| ![Training](docs/images/training.png) | ![Recruitment](docs/images/recruitment.png) |

## Key findings

All figures come from the dataset as loaded in the report (no filters applied).

**Workforce (Overview)**
- 3,000 employees; 335 hires and 596 leavers in 2023; average tenure of about 3.3 years.
- Production is by far the largest department (about 2,000 employees).

**Training**
- Total training spend: **$1.79M**, average cost per training: **$597**.
- Success rate (outcome *Completed* or *Passed*): **50.3%**. Differences between departments are small (roughly 49.9% to 52.5%).
- Internal trainings account for about $962K and external for about $830K of the total cost.
- Monthly cost is fairly flat (about $0.12M to $0.16M) with a single clear peak in March (about $0.27M).
- Production concentrates most of the training volume (about 2,020 trained employees and $1.25M of the spend).

**Recruitment**
- 3,000 candidates between May and August 2023 (August is a partial month, data until August 3).
- Offer rate **20.3%**, rejection rate **19.8%**; average desired salary about **65,080**.
- Candidates are spread almost evenly across the five statuses (Applied, In Review, Interviewing, Offered, Rejected) and across education levels, which indicates a synthetic dataset. Conclusions should therefore be read as a demonstration of the analysis, not as real business insight.

## Data model

Tables in the model:

| Table | Role |
|---|---|
| `EmployeeData` | Employee dimension and attributes (department, division, business unit, state, gender, classification, start date and others) |
| `TrainingDevelopmentData` | Training records (employee, type, outcome, cost, training date) |
| `RecruitmentData` | Applications (applicant, application date, job title, education level, desired salary, status and others) |
| `EmployeeEngagementSurvey` | Engagement and satisfaction survey results |
| `DepartmentEngagementScore` | Engagement aggregated by department |
| `Employess vs Candidates` | Helper table used to compare employees and candidates |
| `Dates`, `Dates2` | Calendar tables |
| `_MeasureTable` | Container for all DAX measures |

Key relationships:

- `EmployeeData` ↔ `TrainingDevelopmentData` on Employee ID (one-to-one).
- `RecruitmentData[Application Date]` → `Dates[Date]` (many-to-one, active).
- `TrainingDevelopmentData[Training Date]` → `Dates[Date]` (many-to-one, **inactive**, activated in DAX with `USERELATIONSHIP`).
- `EmployeeData[Start Date]` → `Dates[Date]` (inactive; used in time-based measures).
- `EmployeeData` ↔ `EmployeeEngagementSurvey` and `DepartmentEngagementScore` on employee and department keys.


![Data model](docs/images/data-model.png)

## Data preparation (Power Query)

- Data cleaning and type conversion for all source tables.
- Conditional columns added to control sort order in visuals (a calculated DAX column cannot be used here because it creates a circular dependency with *Sort by column*):
  - `Status Order` for recruitment status: Applied (1), In Review (2), Interviewing (3), Offered (4), Rejected (5).
  - `Educational Order` for education level: High School (1), Bachelor's Degree (2), Master's Degree (3), PhD (4).
  - `Salary Band` and `Salary Band Order` for desired salary: <40K, 40-60K, 60-80K, 80K+.
  - `Training Outcome Order`: Completed (1), Passed (2), Incomplete (3), Failed (4).
- Helper columns are hidden in the report view.

## DAX measures

All measures live in `_MeasureTable`, grouped into display folders (General, Employee Engagement, Employee Performance, Employees, Training, Salary Analysis, Recruitment).

### Training

```dax
Total Training Cost = SUM ( TrainingDevelopmentData[Training Cost] )

Total Trainings = COUNTROWS ( TrainingDevelopmentData )

Employees Trained = DISTINCTCOUNT ( TrainingDevelopmentData[🔑 Employee ID] )

Avg Cost per Training = DIVIDE ( [Total Training Cost], [Total Trainings] )

Training Coverage % = DIVIDE ( [Employees Trained], [Total Employees] )

Success Rate =
DIVIDE (
    CALCULATE (
        [Total Trainings],
        TrainingDevelopmentData[Training Outcome] IN { "Completed", "Passed" }
    ),
    [Total Trainings]
)

Cost per Completed Training =
DIVIDE (
    [Total Training Cost],
    CALCULATE (
        [Total Trainings],
        TrainingDevelopmentData[Training Outcome] = "Completed"
    )
)

Cost Share % =
DIVIDE (
    [Total Training Cost],
    CALCULATE ( [Total Training Cost], ALLSELECTED () )
)

-- Uses the inactive relationship Training Date -> Dates
Training Cost by Training Date =
CALCULATE (
    [Total Training Cost],
    USERELATIONSHIP ( TrainingDevelopmentData[Training Date], Dates[🔑 Date] )
)
```

### Recruitment

```dax
Offer Rate =
DIVIDE (
    COALESCE (
        CALCULATE ( [Total Candidates], RecruitmentData[Status] = "Offered" ),
        0
    ),
    [Total Candidates]
)

Rejection Rate =
DIVIDE (
    COALESCE (
        CALCULATE ( [Total Candidates], RecruitmentData[Status] = "Rejected" ),
        0
    ),
    [Total Candidates]
)

Avg Desired Salary = AVERAGE ( RecruitmentData[Desired Salary] )

-- Tie-breaker so that the Top N filter returns exactly N job titles
Job Title Rank Key =
[Total Candidates] + DIVIDE ( [Avg Desired Salary], 10000000 )
```

### Other measures used in the report

<!-- TODO: paste the DAX of these measures from the model -->

| Measure | Used for |
|---|---|
| `Total Employees` | Employee counts across pages |
| `Total Candidates` | Candidate counts across pages |
| `Number of New Hires 2023`, `Employees Left 2023` | Overview KPIs |
| `Average Employee Tenure in Years` | Overview KPI, Department Details |
| `Employees Starting On Or Before` | Headcount trend |
| `Percentage Of Female` | Overview donut |
| `Applicants for Engineer Positions`, `High Earners Applicants` | Application status table |
| `Average Training Cost Per Employee` | Training scatter and tables |
| `Average Employee Rating`, `Average Age by Department`, `Number Of Active Employees` | Department views |

## Design and UX

- **Figma backgrounds.** Every page uses a custom 1280 × 720 background exported from Figma (rounded tiles, sidebar, title), with visuals placed on top of the tiles. The tiles were designed on a shared grid so all pages look consistent.
- **Colour palette** (defined in the custom report theme):

  | Colour | Hex | Use |
  |---|---|---|
  | Navy | `#003366` | Primary series, KPI values, text |
  | Light blue | `#7BCFFF` | Employees, secondary series |
  | Orange | `#FFA726` | Candidates, accent |
  | Green | `#2E8B57` | Positive outcomes (Completed, Offered) |
  | Red | `#D64545` | Negative outcomes (Failed, Rejected) |

  The same entity keeps the same colour on every page (for example candidates are always orange).
- **Navigation.** Sidebar buttons on every page plus a landing page.
- **Filters on demand.** A filter button toggles a slicer panel using bookmarks, which keeps the main canvas uncluttered.
- **Drill-through.** The department table can drill through to *Department Details* (filtered by `Department Type`).
- **Tooltip page.** A dedicated tooltip page shows candidates by education level.
- **Partial month note.** The candidates-over-time tooltip explains that the last month contains data only until August 3.

## Repository structure

```
.
├── HR-Analytics.pbix            # Power BI report (rename as you prefer)
├── README.md
└── docs/
    ├── images/                  # Screenshots used in this README
    └── figma/                   # SVG page backgrounds exported from Figma
```

## How to open the report

1. Install the latest **Power BI Desktop** (free, Windows).
2. Download the `.pbix` file from this repository.
3. Open it in Power BI Desktop. The data is embedded in the file, so no connection setup is needed.

## Limitations

- The dataset appears to be **synthetic**, so distributions are very even and differences between groups are small. The project demonstrates methods, not real-world conclusions.
- Recruitment data covers May to August 2023 only; August is a partial month.
- `Years of Experience` in the recruitment data is empty, so experience-based analysis was not included.
- Slicers on the Recruitment page filter only recruitment data. There is no relationship between `RecruitmentData` and `EmployeeData`.

## Skills demonstrated

- Data modelling: star-style schema, role-playing date tables, inactive relationships with `USERELATIONSHIP`
- DAX: `CALCULATE`, `DIVIDE`, `COALESCE`, iterators and filter-context control, time-based measures
- Power Query: cleaning, conditional columns for custom sorting
- Report design: Figma-based layout, consistent palette, bookmarks, drill-through, tooltip pages, page navigation
- Data storytelling: KPI-first layout and clear business questions per page

## Author

**Your Name**  
[LinkedIn](www.linkedin.com/in/marek-lemański-14a673412/) · [GitHub](https://github.com/MarekLem/)
