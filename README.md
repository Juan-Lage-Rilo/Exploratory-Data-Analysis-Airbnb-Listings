# 🏠 Exploratory Data Analysis: Airbnb Listings

## Portfolio Project — MSc in Data Science

---

## 1. Project Overview

### What you will build

An end-to-end exploratory data analysis of Airbnb listings in a city of your choice. You will ingest real-world data, query it with SQL, clean and transform it with Python, produce publication-quality visualisations, and deliver an interactive Power BI dashboard — all documented in a reproducible repository.

### Business questions you will answer

1. **Pricing** — What is the average nightly price by neighbourhood? Which areas are the most and least expensive?
2. **Supply** — How is the listing inventory distributed across room types (entire home, private room, shared room, hotel room)?
3. **Hosts** — Who are the most prolific hosts? Is there evidence of professional/commercial hosting?
4. **Availability** — Which neighbourhoods have the highest and lowest availability over the next 365 days?
5. **Reviews** — Is there a relationship between the number of reviews and price? What does review frequency tell us about demand?
6. **Geospatial patterns** — Can we identify price clusters or "hot zones" on a map?

### Technologies

| Layer | Tool | Purpose |
|---|---|---|
| Data storage | Parquet / CSV | Raw data files |
| SQL engine | **DuckDB** (via JupySQL `%%sql` magic) | In-memory columnar queries without a server |
| Data manipulation | **pandas** | Cleaning, transformation, feature engineering |
| Visualisation | **matplotlib / seaborn** | Static charts inside notebooks |
| Dashboard | **Power BI Desktop** | Interactive report for stakeholders |
| Environment | **Jupyter Notebook** | Narrative + code + output in one place |

---

## 2. Repository Structure

```
airbnb-eda/
│
├── data/                          # ← raw data goes here (not committed if large)
│   ├── listings.csv.gz
│   └── neighbourhoods.geojson     # optional, for map-based visuals
│
├── notebooks/
│   ├── 01_data_ingestion.ipynb    # Load, schema inspection, first queries
│   ├── 02_eda_sql.ipynb           # All core SQL analysis
│   ├── 03_cleaning_and_features.ipynb  # pandas cleaning + new columns
│   └── 04_visualisation.ipynb     # Charts and maps
│
├── exports/                       # Cleaned datasets for Power BI
│   └── listings_clean.parquet
│
├── dashboard/
│   └── airbnb_dashboard.pbix      # Power BI file
│
├── images/                        # Screenshots of dashboard / key charts
│   └── ...
│
├── requirements.txt
└── README.md                      # ← this file
```

---

## 3. Data Source

Go to **[Inside Airbnb — Get the Data](http://insideairbnb.com/get-the-data/)** and download the **`listings.csv.gz`** file for your chosen city (e.g. Madrid, Barcelona, Lisbon, Rome…).

> **Tip:** Pick a city you are personally interested in — it will make the analysis more engaging and easier to present.

The compressed CSV typically contains 70+ columns and thousands of rows. You will **not** need all columns; part of the exercise is selecting the relevant ones.

If you also want to build map-based visuals, download the corresponding **`neighbourhoods.geojson`** file.

Place both files inside the `data/` folder.

---

## 4. Environment Setup

### 4.1 Create a virtual environment (recommended)

```bash
python -m venv .venv
# Windows
.venv\Scripts\activate
# macOS / Linux
source .venv/bin/activate
```

### 4.2 Install dependencies

```bash
pip install -r requirements.txt
```

**`requirements.txt`** should contain:

```
duckdb
jupysql
duckdb-engine
jupyter
pandas
numpy
matplotlib
seaborn
```

### 4.3 Verify the setup

Open a Jupyter notebook and run:

```python
import duckdb, pandas as pd, seaborn as sns
%load_ext sql
%sql duckdb://
%sql SELECT 'Setup OK' AS status
```

If you see `Setup OK` in the output table, you are ready.

---

## 5. Step-by-Step Instructions

---

### NOTEBOOK 1 — `01_data_ingestion.ipynb`

**Goal:** Load the raw data, understand its shape, and select the working columns.

#### Step 1.1 — Load the file with DuckDB

Use a `%%sql` cell to read the compressed CSV directly:

```sql
SELECT * FROM 'data/listings.csv.gz' LIMIT 5
```

> DuckDB can read `.csv.gz` files natively — no need to decompress first.

#### Step 1.2 — Inspect the schema

```sql
DESCRIBE SELECT * FROM 'data/listings.csv.gz'
```

Write a markdown cell listing the total number of columns and rows. Identify which columns are relevant for the business questions above.

#### Step 1.3 — Select a working subset of columns

Create a **view** with only the columns you need. A suggested starting set:

| Column | Description |
|---|---|
| `id` | Listing identifier |
| `name` | Listing title |
| `host_id` | Host identifier |
| `host_name` | Host display name |
| `neighbourhood_group` | District / borough (may be null in some cities) |
| `neighbourhood` | Neighbourhood name |
| `latitude` | GPS latitude |
| `longitude` | GPS longitude |
| `room_type` | Entire home / Private room / Shared room / Hotel room |
| `price` | Nightly price (as text — needs cleaning) |
| `minimum_nights` | Minimum stay |
| `number_of_reviews` | Total reviews |
| `last_review` | Date of most recent review |
| `reviews_per_month` | Average monthly review rate |
| `availability_365` | Days available in the next year |
| `number_of_reviews_ltm` | Reviews in the last 12 months |

```sql
CREATE OR REPLACE VIEW listings AS
SELECT
    id, name, host_id, host_name,
    neighbourhood_group, neighbourhood,
    latitude, longitude, room_type,
    price, minimum_nights,
    number_of_reviews, last_review,
    reviews_per_month, availability_365,
    number_of_reviews_ltm
FROM 'data/listings.csv.gz'
```

#### Step 1.4 — Basic sanity checks

Write SQL queries to answer:

- How many rows does the view have?
- How many distinct neighbourhoods?
- How many distinct hosts?
- How many nulls in `price`, `last_review`, `reviews_per_month`?

> **Deliverable:** A clean notebook with markdown explanations for each query and a summary of the dataset's dimensions and quality.

---

### NOTEBOOK 2 — `02_eda_sql.ipynb`

**Goal:** Answer the core business questions using **SQL only** (via DuckDB).

> Recreate the view from Notebook 1 at the top of this notebook so it is self-contained.

#### Step 2.1 — Price analysis by neighbourhood

```sql
SELECT
    neighbourhood,
    COUNT(*) AS n_listings,
    ROUND(AVG(REPLACE(REPLACE(price, '$', ''), ',', '')::DOUBLE), 2) AS avg_price,
    ROUND(MEDIAN(REPLACE(REPLACE(price, '$', ''), ',', '')::DOUBLE), 2) AS median_price
FROM listings
GROUP BY neighbourhood
ORDER BY avg_price DESC
```

> **Note:** The `price` column comes as text (e.g. `$1,250.00`). You must strip the `$` and `,` before casting. DuckDB's `REPLACE` function handles this inline.

**Task:** Identify the top 5 most expensive and 5 cheapest neighbourhoods. Write a brief interpretation.

#### Step 2.2 — Supply distribution by room type

```sql
SELECT
    room_type,
    COUNT(*) AS n_listings,
    ROUND(COUNT(*) * 100.0 / SUM(COUNT(*)) OVER(), 2) AS pct
FROM listings
GROUP BY room_type
ORDER BY n_listings DESC
```

**Task:** Comment on whether the city is dominated by entire homes or private rooms. What does this suggest about the market?

#### Step 2.3 — Top hosts (professional hosting detection)

```sql
SELECT
    host_id,
    host_name,
    COUNT(*) AS n_listings
FROM listings
GROUP BY host_id, host_name
ORDER BY n_listings DESC
LIMIT 20
```

**Task:** How many listings does the top host manage? Set a threshold (e.g. 5 listings) and calculate what percentage of all listings belong to hosts above that threshold. Discuss implications.

#### Step 2.4 — Availability analysis

```sql
SELECT
    neighbourhood,
    ROUND(AVG(availability_365), 0) AS avg_availability,
    COUNT(*) AS n_listings
FROM listings
GROUP BY neighbourhood
HAVING COUNT(*) >= 10
ORDER BY avg_availability ASC
LIMIT 10
```

**Task:** Which neighbourhoods are almost fully booked? Which have excess supply? Why might this matter for pricing strategy?

#### Step 2.5 — Reviews as a demand proxy

```sql
SELECT
    room_type,
    ROUND(AVG(number_of_reviews), 1) AS avg_reviews,
    ROUND(AVG(reviews_per_month), 2) AS avg_reviews_month
FROM listings
WHERE reviews_per_month IS NOT NULL
GROUP BY room_type
```

**Task:** Which room type receives the most reviews? Is there a correlation pattern between reviews and price? (You can explore this with a simple `CORR()` if DuckDB supports it, or defer it to the pandas notebook.)

> **Deliverable:** A notebook with at least 8–10 SQL queries, each preceded by a markdown cell explaining the question and followed by a markdown cell interpreting the results.

---

### NOTEBOOK 3 — `03_cleaning_and_features.ipynb`

**Goal:** Produce a clean pandas DataFrame ready for visualisation and Power BI export.

#### Step 3.1 — Load the view into pandas

```python
import duckdb
conn = duckdb.connect()
df = conn.execute("""
    SELECT * FROM 'data/listings.csv.gz'
""").df()
# Select your working columns here
```

#### Step 3.2 — Clean the `price` column

```python
df['price_clean'] = (
    df['price']
    .str.replace('$', '', regex=False)
    .str.replace(',', '', regex=False)
    .astype(float)
)
```

Verify: `df['price_clean'].describe()`

#### Step 3.3 — Handle missing values

- `reviews_per_month`: fill with `0` (a listing with no reviews has 0 reviews/month).
- `last_review`: leave as `NaT` — it is informational.
- Drop rows where `price_clean` is 0 or null (invalid listings).

Document how many rows are removed at each step.

#### Step 3.4 — Remove outliers

Use the **IQR method** or a simple **percentile cap** (e.g. drop prices above the 99th percentile):

```python
upper = df['price_clean'].quantile(0.99)
df = df[df['price_clean'] <= upper]
```

Show the distribution before and after with a histogram.

#### Step 3.5 — Feature engineering

Create at least two new columns:

| New column | Definition | Purpose |
|---|---|---|
| `price_category` | "Budget" / "Mid-range" / "Premium" / "Luxury" based on quartiles | Simplifies dashboard filters |
| `is_professional_host` | `True` if the host has ≥ 5 listings in the dataset | Enables professional vs individual comparison |

For `is_professional_host`, you will need a group count per `host_id` and then merge it back.

#### Step 3.6 — Export

```python
df.to_parquet('exports/listings_clean.parquet', index=False)
```

> **Deliverable:** A clean notebook that takes raw data in and produces `listings_clean.parquet` out, with every transformation justified in markdown.

---

### NOTEBOOK 4 — `04_visualisation.ipynb`

**Goal:** Create 5–6 publication-quality charts that tell the story of the data.

Use `matplotlib` and `seaborn`. Apply a consistent style:

```python
sns.set_style('whitegrid')
plt.rcParams['figure.figsize'] = (12, 6)
```

#### Chart 1 — Price distribution (histogram + KDE)

Show the distribution of `price_clean` after outlier removal. Annotate the median.

#### Chart 2 — Median price by neighbourhood (horizontal bar chart)

Sort descending. Use a colour gradient to reinforce the ranking.

> Only show the top 15 and bottom 5 if there are too many neighbourhoods.

#### Chart 3 — Room type breakdown (pie chart or donut chart)

Show the percentage split. Add count labels.

#### Chart 4 — Availability vs Price (scatter plot)

X-axis: `availability_365`, Y-axis: `price_clean`, coloured by `room_type`. Use `alpha=0.3` for overplotting.

**Task:** Does higher availability correlate with lower prices?

#### Chart 5 — Heatmap of listings per neighbourhood × room type

Use `pd.crosstab` and `sns.heatmap`. This reveals which neighbourhoods specialise in which room type.

#### Chart 6 — Geographic scatter (map)

Plot `latitude` vs `longitude`, coloured by `price_category`. This produces a pseudo-map without needing a mapping library.

```python
scatter = plt.scatter(
    df['longitude'], df['latitude'],
    c=df['price_clean'], cmap='YlOrRd',
    s=5, alpha=0.4
)
plt.colorbar(scatter, label='Price (€)')
```

#### Saving

Save each figure with `plt.savefig('images/chart_name.png', dpi=150, bbox_inches='tight')`.

> **Deliverable:** A visually polished notebook with 5–6 charts, each with a title, axis labels, and a brief interpretation paragraph below.

---

### POWER BI DASHBOARD — `dashboard/airbnb_dashboard.pbix`

**Goal:** Build a 2–3 page interactive report for a non-technical audience.

#### Data connection

Open Power BI Desktop → Get Data → **Parquet** → select `exports/listings_clean.parquet`.

#### Page 1 — Overview

| Visual | Field(s) | Notes |
|---|---|---|
| Card | Count of `id` | Total listings |
| Card | Average of `price_clean` | Average nightly price |
| Card | Count of distinct `host_id` | Total hosts |
| Donut chart | `room_type` by count | Supply breakdown |
| Bar chart | `neighbourhood` by average `price_clean` (top 15) | Sort descending |
| Slicer | `room_type` | Filters entire page |
| Slicer | `price_category` | Filters entire page |

#### Page 2 — Geographic View

| Visual | Field(s) | Notes |
|---|---|---|
| Map visual | Latitude, longitude, size = `price_clean`, colour = `room_type` | Requires map visual enabled in settings |
| Table | `neighbourhood`, count, avg price, avg availability | Detail drill-down |

#### Page 3 — Host Analysis

| Visual | Field(s) | Notes |
|---|---|---|
| Bar chart | Top 20 hosts by listing count | |
| KPI card | % of listings owned by professional hosts | Use `is_professional_host` |
| Clustered bar | Average price: professional vs individual hosts | |

#### Formatting guidelines

- Use a consistent colour palette (max 4–5 colours).
- Add a report title and page titles.
- Include at least one **tooltip** that shows additional detail on hover.
- Export a screenshot of each page into `images/` for the README.

---

## 6. Evaluation Criteria

If this project were graded, the following rubric would apply:

| Criterion | Weight | What we look for |
|---|---|---|
| **Data ingestion & SQL fluency** | 20% | Correct use of DuckDB, meaningful queries, inline cleaning |
| **Data cleaning & transformation** | 20% | Justified decisions, reproducible steps, no data leakage |
| **Exploratory analysis depth** | 20% | Goes beyond simple counts; cross-variable analysis, outlier handling |
| **Visualisation quality** | 20% | Readable, labelled, aesthetically consistent, insights highlighted |
| **Power BI dashboard** | 10% | Interactive, well-structured, answers business questions |
| **Documentation & reproducibility** | 10% | Clear README, markdown narratives in notebooks, requirements file |

---

## 7. Extension Ideas (Optional)

If you finish early or want to push further, consider:

- **Sentiment analysis** of the `name` or `description` columns using `TextBlob`.
- **Price prediction** with a simple `LinearRegression` or `RandomForestRegressor` using neighbourhood, room type, availability, and reviews as features.
- **Time series** — download multiple monthly snapshots from Inside Airbnb and track how prices or listing counts evolve.
- **Neighbourhood clustering** — use `KMeans` on aggregated neighbourhood statistics (avg price, avg availability, listing density) to discover natural groupings.

---

## 8. How to Run

```bash
# 1. Clone the repo
git clone https://github.com/<your-user>/airbnb-eda.git
cd airbnb-eda

# 2. Create environment and install dependencies
python -m venv .venv
source .venv/bin/activate   # or .venv\Scripts\activate on Windows
pip install -r requirements.txt

# 3. Download data
#    Go to http://insideairbnb.com/get-the-data/
#    Place listings.csv.gz in data/

# 4. Run notebooks in order
jupyter notebook
#    Open 01 → 02 → 03 → 04

# 5. Open dashboard/airbnb_dashboard.pbix in Power BI Desktop
```

---

## 9. License

This project is for educational purposes. The Airbnb data is provided by [Inside Airbnb](http://insideairbnb.com/) under a Creative Commons licence. Please check their terms before any commercial use.

---

*Built as a portfolio exercise for the MSc in Data Science.*
