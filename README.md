# IDX-Exchange-Data-Analyst
Code and documentation from my Data Analyst Internship at IDX Exchange, covering the cleaning, analysis, and visualization of MLS real estate data with Python, pandas, and Tableau. MLS data is confidential, so raw data files and credentials are excluded from this repository.

# Week 0
Week 0 focused on software setup and downloading files from the FTP.

## Files
- `python/crmls_listed.py` extracts MLS listing data.
- `python/crmls_sold.py` extracts MLS sold data.
- Monthly csv file stored in `csv`.

## Week 0 Tasks
- Organized the project files.
- Exported the files: monthly listing and sold datasets.
- Reviewed Trestle Property Metadata.
- Analyzed the data.

# Week 1
Load and concatenate monthly listing and sold datasets for analysis.

## Week 1 Tasks
- Loaded and concatenated monthly listed and sold files from January 2024 until the recently completed month.
- Combined listing into one dataset.
- Combined sold into another dataset.
- Confirmed row counts before and after concatenation.
- Confirmed row counts before and after the Residential filter.

# Week 2
Used EDA to analyze the dataset, and inspected the data to make sure only relevant property records are used.

## Week 2 Tasks
- Flagged columns that were >90% null, identified number of rows and columns, and decided which columns to drop.
- Produced a numeric distribution summary with the .py script.
- Created visualizations.
- Median and average close prices
    - SOLD (median = $823k. average = $1,193, 864.08)
    - LISTING (median = $850k. average = $1, 203, 601.57)
- Percentage of homes sold above list price: 40.1%
- Percentage of homes sold below list price: 42.5%

# Week 3
Fetched live data from a public API (FRED), left merging external economic data onto a transaction dataset.

## Week 3 Tasks
- Learned the background of FRED how to fetch live data from it.
- Resampled time-series data from weekly to monthly frequency.
- Merged them with `listings_residential_filtered.csv` and `sold_residential_filtered.csv`.
- Validated the merge with null checks.

# Week 4 & 5
Data cleaning, flagging invalid numeric values, checking data consistency.

## Week 4 Tasks
- Converted date fields to datetime format.
- Removed columns over 90% null (may remove more).
- Flagged invalid values
  - in SOLD: 3 columns containing invalid information.
  - in LISTINGS: 2 columns containing invalid information.
- Listed the number of rows and columns before and after cleaning.

## Week 5 Tasks
- Checked for date and geographical data inconsistencies.
- Prepared and cleaned my datasets for analysis.

# Week 6
Engineering the key market indicators that power the Tableau dashboards.

## Week 6 Tasks
- Installed geopandas to reference the California school districts.
- Added school districts using the properties' latitude and longitude values.
- Created key metrics.
- Generated summary statistics for different market segments.

# Week 7
Outlier detection and data quality checks.

## Week 7 Tasks
- Flagged extreme values first, saved that as a dataset without removing anything.
- Used the IQR method to detect outliers and remove the ones that fell outside of the statistical range. Saved as a second dataset.
- Built analysis-ready filtered datasets while preserving raw records.
- saved datasets: `listings_filtered`, `listings_flagged`, `sold_filtered`, `sold_flagged`. I used the two filtered datasets to create my Tableau dashboards.

# Tableau Dashboards

**[Market Analysis](https://public.tableau.com/app/profile/makayla.king6268/viz/market_analysis_17960703506450/MonthlyMedianClosePrice)**
Monthly median close price, average days on market, average close-to-original-list
ratio, new listings, and closed sales volume, plus a comparison of 30-year mortgage
rates against closing activity.

**[Competitive Analysis](https://public.tableau.com/app/profile/makayla.king6268/viz/competitive_analysis_17960680638960/OfficeVolumevs_DaysonMarket)**
Top 100 listing agents and top 100 listing offices by closed dollar volume, median
price and sales count by ZIP code, and an analysis of office scale against median
days on market.
