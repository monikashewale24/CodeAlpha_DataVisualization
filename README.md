# Netflix Movies & TV Shows — Data Visualization & Executive Dashboard

A portfolio-ready **Data Visualization** project built with Python, Pandas, NumPy, Matplotlib, Seaborn, and Jupyter Notebook for the **CodeAlpha Data Analytics Internship — Task 3: Data Visualization**.

This project transforms the Netflix Movies and TV Shows catalog into **7 high-resolution individual visualizations** and **1 executive combined dashboard**, backed by clean data preparation and dynamically calculated analytical insights.

---

## Dashboard Preview

![Netflix Content Catalog Executive Dashboard](visualizations/netflix_dashboard.png)

---

## Internship Information

- **Program:** CodeAlpha Data Analytics Internship
- **Task:** Task 3 — Data Visualization
- **Project Name:** `CodeAlpha_DataVisualization`
- **Deliverables:** Fully executed Jupyter Notebook, 7 individual 300 DPI visualizations, 1 combined executive dashboard, and documented project repository.

---

## Project Objectives

1. Perform safe, reproducible data preparation on the Netflix catalog dataset (handling missing values, whitespace, multi-value fields, and shifted rating/duration entries).
2. Visualize catalog composition, annual content growth, geographic production leaders, maturity ratings, genre distribution, movie runtimes, and TV show season counts.
3. Combine headline KPIs and core charts into a clean, presentation-ready single-page dashboard.
4. Generate accurate, dynamically calculated insights directly from the dataset without hardcoded or fabricated statistics.

---

## Dataset Information

- **File:** `data/netflix_titles.csv`
- **Source:** Copied directly (read-only, unmodified) from the completed Task 2 project (`CodeAlpha_EDA/data/netflix_titles.csv`)
- **Size:** **8,807 rows** × **12 columns** (exact duplicate rows: `0`; duplicate `show_id`: `0`)
- **Columns:** `show_id`, `type`, `title`, `director`, `cast`, `country`, `date_added`, `release_year`, `rating`, `duration`, `listed_in`, `description`
- **Date Range (`date_added`):** January 01, 2008 – September 25, 2021
- **Release Year Range:** 1925 – 2021

### Data Quality Notes
- Missing values were handled safely without fabricating records: `director` (2,634), `country` (831), `cast` (825), `date_added` (10), `rating` (4 originally, 7 after cleanup), `duration` (3 originally, 0 after cleanup).
- Three movie records (`Louis C.K. 2017`, `Louis C.K.: Hilarious`, `Louis C.K.: Live at the Comedy Store`) contained duration strings (`74 min`, `84 min`, `66 min`) accidentally shifted into the `rating` column; these were moved back to `duration` and their `rating` set to missing (`NaN`).
- Multi-country (`country`) and multi-genre (`listed_in`) entries were split, stripped, and filtered to remove empty strings before counting.

---

## Technologies Used

- **Python** (3.12+)
- **Pandas** — data loading, cleaning, transformation, and aggregation
- **NumPy** — numeric operations
- **Matplotlib** — custom chart styling, annotations, and executive dashboard layout
- **Seaborn** — statistical visualizations (`countplot`, `histplot` with KDE)
- **Jupyter Notebook** — interactive analysis and narrative documentation

---

## Project Folder Structure

```text
CodeAlpha_DataVisualization/
│
├── data/
│   └── netflix_titles.csv
│
├── visualizations/
│   ├── movies_vs_tvshows.png
│   ├── content_added_by_year.png
│   ├── top_10_countries.png
│   ├── content_ratings.png
│   ├── top_10_genres.png
│   ├── movie_duration_distribution.png
│   ├── tv_show_seasons.png
│   └── netflix_dashboard.png
│
├── screenshots/
│   └── .gitkeep
│
├── data_visualization.ipynb
├── requirements.txt
├── README.md
└── .gitignore
```

---

## Visualizations Generated

All charts are exported as **300 DPI PNG** images with tight bounding boxes inside `visualizations/`:

| # | Visualization | Chart Type | Output File |
|---|---|---|---|
| 1 | Movies vs TV Shows | Pie Chart | `visualizations/movies_vs_tvshows.png` |
| 2 | Content Added by Year | Bar Chart | `visualizations/content_added_by_year.png` |
| 3 | Top 10 Countries | Horizontal Bar Chart | `visualizations/top_10_countries.png` |
| 4 | Content Ratings Distribution | Count Plot | `visualizations/content_ratings.png` |
| 5 | Top 10 Genres | Horizontal Bar Chart | `visualizations/top_10_genres.png` |
| 6 | Movie Duration Distribution | Histogram + KDE | `visualizations/movie_duration_distribution.png` |
| 7 | TV Show Seasons Distribution | Bar Chart | `visualizations/tv_show_seasons.png` |
| 8 | **Combined Executive Dashboard** | KPI Cards + 4 Charts | `visualizations/netflix_dashboard.png` |

---

## Key Insights (Calculated from Dataset)

1. **Movie-Heavy Catalog:** Movies account for **69.6%** (**6,131** titles), compared to **30.4%** (**2,676** titles) for TV Shows.
2. **Rapid Expansion & Peak Year:** Yearly content additions surged by **369.9%** from **2016** (**429** titles) to the peak year **2019** (**2,016** titles), moderating to **1,879** in 2020 and **1,498** in 2021 *(data through September 25, 2021)*.
3. **Top Content-Producing Countries:** Across **122** unique countries (**1,320** multi-country co-productions), the leaders are the **United States** (**3,690**), **India** (**1,046**), and the **United Kingdom** (**806**).
4. **Content Ratings Distribution:** **`TV-MA`** is the most common rating with **3,207** titles (**36.4%** of the 8,800 rated titles). Together with **`TV-14`** (**2,160**), the top two ratings represent **61.0%** of all rated content.
5. **Most Common Genres:** Across **42** unique categories (**6,787** multi-genre titles), the top three tags are **International Movies** (**2,752**), **Dramas** (**2,427**), and **Comedies** (**1,674**).
6. **Movie Runtime Distribution:** Across **6,131** movies, the average runtime is **99.56 minutes** (median: **98 minutes**, std dev: **28.29 minutes**), spanning from **3 minutes** (*Silent*) to **312 minutes** (*Black Mirror: Bandersnatch*).
7. **TV Show Season Structure:** **1-season** series dominate with **1,793** shows (**67.0%** of all 2,676 TV Shows), and **82.9%** (**2,218**) have **2 seasons or fewer**. The longest-running series is *Grey's Anatomy* at **17 seasons**.

---

## Installation Instructions

1. Clone or open the project folder:
   ```bash
   cd CodeAlpha_DataVisualization
   ```

2. Create and activate a virtual environment:
   - **Windows (PowerShell):**
     ```powershell
     python -m venv .venv
     .venv\Scripts\Activate.ps1
     ```
   - **macOS / Linux:**
     ```bash
     python3 -m venv .venv
     source .venv/bin/activate
     ```

3. Install required dependencies:
   ```bash
   pip install -r requirements.txt
   ```

---

## How to Run the Notebook

Launch Jupyter Notebook from the project root:

```bash
jupyter notebook data_visualization.ipynb
```

Or execute it headlessly end-to-end (regenerating all PNG files inside `visualizations/`):

```bash
jupyter nbconvert --to notebook --execute --inplace data_visualization.ipynb
```

---

## Author

- **CodeAlpha Data Analytics Intern**
- Task 3 Submission — `CodeAlpha_DataVisualization`
