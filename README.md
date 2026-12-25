
# Swynex Data Analyst Internship
## Project: Clean Transaction Records

### 1. Objective
Clean the fictional retail transaction dataset and inspect
duplicate order IDs, invalid dates and missing prices.

### 2. Input
retail-sales-raw.csv

Original dataset: 525 rows and 8 columns.

### 3. Tools Used
- Python
- Pandas
- NumPy
- Jupyter Notebook

### 4. Cleaning Steps
- Inspected duplicate order IDs.
- Identified exact duplicate records.
- Converted transaction dates into datetime format.
- Checked missing and invalid unit prices and unit costs.
- Removed exact duplicate rows.
- Excluded records with invalid dates or missing/invalid prices
  from the clean analytical dataset.
- Flagged repeated order IDs for investigation.

### 5. Output Files
- retail-sales-clean.csv
- quality-log.csv
- validation-evidence.csv

### 6. Validation
Three validation tests were executed:
- Invalid date check.
- Missing unit price check.
- Exact duplicate row check.

All three reported PASS on the cleaned dataset.

### 7. Assumptions and Limitations
Repeated order IDs were not automatically deleted because
an order may contain multiple products.
Records excluded from the clean dataset require review.
No missing values were filled with invented prices.

### 8. Reproducibility
Place the original CSV and Jupyter Notebook in the same
folder. Install pandas, numpy and openpyxl, then run
the notebook cells in order.
