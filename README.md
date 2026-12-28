# Olympics-Data-Analysis-
End-to-end data analysis project using Python, SQL, and Power BI
# 🏅 Olympics Data Analysis

An end-to-end data analysis project on **120+ years of Olympic history (1896–2016)** using **Python (pandas)** for data wrangling, **SQL** for exploratory analysis, and **Power BI** for interactive dashboards.

---

## 📌 Project Overview

The goal of this project is to explore how the Olympic Games have evolved over time: who participates, which countries dominate, how sports and events have grown, and what patterns exist across seasons, genders, ages and regions.

**Workflow:**

```
Raw CSVs  ──►  Python (Data Wrangling)  ──►  Cleaned CSVs  ──►  SQL (EDA Queries)  ──►  Power BI (EDA Report + Dashboards)
```

---

## 🗂️ Repository Structure

```
Olympics-Data-Analysis/
│
├── Data/
│   └── CSV/                                   # Raw source data (11 tables)
│       ├── games.csv
│       ├── city.csv
│       ├── games_city.csv
│       ├── person.csv
│       ├── person_region.csv
│       ├── noc_region.csv
│       ├── games_competitor.csv
│       ├── competitor_event.csv
│       ├── event.csv
│       ├── sport.csv
│       └── medal.csv
│
├── Data_Wrangling_code.ipynb                  # Python data cleaning & merging
├── SQL_EDA_QUERIES.sql                        # SQL exploratory analysis queries
├── OLYMPIC__DATA__analysis_EDA.pbix           # Power BI EDA report (18 questions)
├── OLYMPICS_DATA_ANALYSIS_DASHBOARDS.pbix     # Power BI interactive dashboards
└── README.md
```

---

## 🧾 Dataset Description

The data is a relational model of 11 tables:

| Table | Rows | Columns | Description |
|---|---:|---|---|
| `games` | 51 | id, games_year, games_name, season | Each Olympic edition (Summer / Winter) |
| `city` | 42 | id, city_name | Host cities |
| `games_city` | 52 | games_id, city_id | Links games to host city (1956 Summer had two hosts) |
| `person` | 128,854 | id, full_name, gender, height, weight | Athlete details |
| `person_region` | 130,521 | person_id, region_id | Links athletes to their country/NOC |
| `noc_region` | 231 | id, noc, region_name | National Olympic Committees and regions |
| `games_competitor` | 180,252 | id, games_id, person_id, age | An athlete's participation in a specific games |
| `competitor_event` | 260,971 | event_id, competitor_id, medal_id | Events entered by each competitor and medal won |
| `event` | 757 | id, sport_id, event_name | Individual Olympic events |
| `sport` | 66 | id, sport_name | Olympic sports |
| `medal` | 4 | id, medal_name | Gold, Silver, Bronze, NA (no medal) |

### Entity Relationship

```
games ──< games_city >── city
  │
  └──< games_competitor >── person ──< person_region >── noc_region
              │
              └──< competitor_event >── event >── sport
                          │
                          └── medal
```

---

## 🐍 Step 1 – Data Wrangling (Python)

**Notebook:** `Data_Wrangling_code.ipynb`
**Libraries:** `pandas 3.0.1`, `numpy 2.4.3`

For every table, the following steps were applied:

1. **Inspection:** `info()`, `isnull().sum()`, `duplicated().sum()`, `describe()`
2. **Column standardisation:** lower-case, trimmed, spaces replaced with `_`
3. **Key renaming:** generic `id` renamed to meaningful keys (`games_id`, `city_id`, `person_id`, `sport_id`, `event_id`, `medal_id`, `region_id`, `competitor_id`)
4. **Text cleaning:** names trimmed and converted to Title Case; `gender` and `noc` converted to upper case
5. **Referential integrity checks:** every foreign key verified against its parent table (e.g. `event.sport_id` ⊂ `sport.sport_id`). **No orphan records were found.**
6. **Export:** each cleaned table saved as `<table>_cleaned.csv`

### Key data-quality fixes

| Table | Issue | Action |
|---|---|---|
| `competitor_event` | 1,232 duplicate rows | Dropped (260,971 → 259,739 rows) |
| `medal` | Missing medal name for "no medal" | Filled with `No Medal` |
| `games_competitor` | Ages range from 10 to 97 | Added `valid_age` flag (12–60) instead of deleting rows |
| `person` | Height / weight recorded as `0` for missing values | Identified; raw values kept so no athletes are lost (filter with height > 100 and weight > 30 when analysing body metrics) |
| `noc_region` | Regions with no athletes (Crete, Singapore `SIN`, Unknown) | Identified and retained |

### Final merged dataset

All tables were joined (left joins starting from `competitor_event`) into a single flat file:

- **File:** `final_olympics_data.csv`
- **Shape:** 271,437 rows × 23 columns
- **Nulls:** none

> Row count is higher than `competitor_event` (259,739) because some athletes are mapped to more than one region and the 1956 Summer Games had two host cities.

---

## 🗄️ Step 2 – Exploratory Analysis (SQL)

**File:** `SQL_EDA_QUERIES.sql`

The cleaned tables were loaded into a SQL database and queried to answer business questions such as:

**Games & Hosting**
- Trends in the frequency of hosting Olympic Games
- Cities that have hosted the most games

**Sports & Events**
- Emerging sports recently added to the Olympics
- Sports with the most events
- New events introduced and events discontinued over time

**Participants**
- Gender distribution of participants
- Trends in average height and weight over time
- Growth in participation across editions

**Countries & Medals**
- Dominant countries/regions overall and by sport
- Countries that consistently appear across multiple editions
- Regions with a notable impact on the overall medal tally
- Surprising medal wins (regions with fewer than 10 medals)
- Influence of geography/culture on performance in Athletics, Swimming and Wrestling

---

## 📊 Step 3 – Power BI Reports

### 1. EDA Report – `OLYMPIC__DATA__analysis_EDA.pbix`

An 18-page storytelling report. Each page answers one question with a visual and a written insight:

| # | Question | Visual |
|---|---|---|
| 1 | Games held per season (Summer vs Winter) | Donut chart |
| 2 | Distribution of games across decades | Column chart |
| 3 | Cities that hosted the most games | Table |
| 4 | Sports in Summer vs Winter Olympics | Column chart |
| 5 | Sports with the highest number of events | Bar chart |
| 6 | Evolution of participation in each sport | Line chart |
| 7 | Number of events per sport | Bar chart |
| 8 | Events by gender (Men / Women / Mixed) | Donut chart |
| 9 | Change in number of events over time | Line chart |
| 10 | Participants by gender | Donut chart |
| 11 | Countries with the most participants | Bar chart |
| 12 | Age distribution across games | Column chart (age bins) |
| 13 | Medals awarded in each Olympics | Column chart |
| 14 | Countries with the most gold medals | Bar chart + medal slicer |
| 15 | Medal distribution across sports | Stacked bar chart |
| 16 | Regions/NOCs participating in each games | Line chart |
| 17 | Regions with the most participants | Bar chart |
| 18 | Medal distribution among regions | Stacked bar chart |

### 2. Interactive Dashboards – `OLYMPICS_DATA_ANALYSIS_DASHBOARDS.pbix`

**Page 1 – Olympics Overview**
- KPI cards: Total Medals, Total Athletes, Total Olympic Games, Total Sports
- Top Countries by Medals (bar chart)
- Medal Distribution – Gold / Silver / Bronze (pie chart)
- Medals Over Years (line chart)
- Sports table
- Slicers: Country, Games Year

**Page 2 – Country Performance Analysis**
- KPI cards: Top Country, Total Countries, Total Gold Medals, Medal Efficiency
- Medal Distribution by Country (stacked bar)
- Participation vs Medals (scatter chart)
- Country Comparison Trend over years (line chart)
- Slicers: Medal type, Sport, Country

**DAX measures used:** `Gold Medals`, `Top Country Medals`, `Medal Efficiency`, `Total Games`, plus calculated columns `Decade`, `Gender Category` and `age (bins)`.

---

## 💡 Key Insights

- **Summer Olympics** have been held more often than Winter Olympics, as they started earlier (1896 vs 1924).
- The **number of games, events, medals and participating nations has grown steadily** over the decades, showing the global expansion of the Olympics.
- **Athletics, Shooting and Swimming** have the highest number of events and contribute the most medals.
- **Men's events still outnumber women's events**, but female participation has been rising consistently.
- Most athletes are in the **20–30 age group**.
- **USA** leads in both participation and gold medals, with a small group of countries dominating the overall medal tally.
- Host cities rarely repeat. London is the main exception, hosting three times (1908, 1948, 2012).

---

## 🛠️ Tools & Technologies

| Stage | Tools |
|---|---|
| Data Wrangling | Python, pandas, NumPy, Jupyter Notebook |
| Exploratory Analysis | SQL (MySQL) |
| Visualisation | Microsoft Power BI (DAX, Power Query) |
| Version Control | Git, GitHub |

---

## ▶️ How to Run

1. **Clone the repository**
   ```bash
   git clone https://github.com/<your-username>/Olympics-Data-Analysis.git
   cd Olympics-Data-Analysis
   ```
2. **Install dependencies**
   ```bash
   pip install pandas numpy jupyter
   ```
3. **Run the data wrangling notebook**
   - Open `Data_Wrangling_code.ipynb`
   - Update the CSV file paths to point to your local `Data/CSV/` folder
   - Run all cells. Cleaned CSVs and `final_olympics_data.csv` will be created.
4. **Run the SQL analysis**
   - Create a database and import the `*_cleaned.csv` files as tables
   - Execute the queries in `SQL_EDA_QUERIES.sql`
5. **Open the dashboards**
   - Open the `.pbix` files in Power BI Desktop
   - If prompted, update the data source path in *Transform Data → Data source settings*

---

## 🚀 Future Enhancements

- Add 2020 Tokyo and 2024 Paris Olympics data
- Add host-country advantage analysis
- Build medal-prediction models with machine learning
- Publish dashboards to Power BI Service

---

## 👤 Author

**[Your Name]**
[LinkedIn](#) · [GitHub](#)

⭐ If you found this project useful, please give it a star!
