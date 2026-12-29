# Outlier Detection and Handling

Finding and handling outliers in the `Aluminum Cans` column of a solid waste dataset (2000–2014, 15 rows).

## Steps
1. Sorted the values
2. Plotted a box plot and a distribution plot
3. Applied the IQR rule
4. Removed the outlier row
5. Plotted both charts again to compare

## Result
| Measure | Value |
|---|---|
| Q1 | 13,375 |
| Q3 | 16,344.5 |
| IQR | 2,969.5 |
| Lower limit | 8,920.75 |
| Upper limit | 20,798.75 |
| Outlier | 21,098 (year 2009) |

Removing the 2009 row changed the mean from about 15,103 to 14,675.

## Before and after

**Before removal**

![Box plot before removal](box_plot_before.png)
![Distribution plot before removal](distribution_plot_before.png)

**After removal**

![Box plot after removal](box_plot_after.png)
![Distribution plot after removal](distribution_plot_after.png)

## Tools
Python, pandas, NumPy, seaborn

## How to run
Open `outlier_detection_iqr.ipynb` in Google Colab, upload `waste.csv`, and run all cells.
The notebook reads the file from `/content/waste.csv`.
