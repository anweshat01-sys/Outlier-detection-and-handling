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

![Box plot before removal](<img width="520" height="432" alt="box_plot_before" src="https://github.com/user-attachments/assets/78cb045e-530d-4f08-8927-9d50c22a347b" />
)
![Distribution plot before removal](<img width="489" height="489" alt="distribution_plot_before" src="https://github.com/user-attachments/assets/58744dcd-f8ff-4ad1-a286-f9eedf8053bb" />
)

**After removal**

![Box plot after removal](<img width="524" height="432" alt="box_plot_after" src="https://github.com/user-attachments/assets/30477af9-cd1a-4d8e-b13b-b18c16d9beeb" />
)
![Distribution plot after removal](<img width="490" height="489" alt="distribution_plot_after" src="https://github.com/user-attachments/assets/ca4ceb32-982a-47b4-a99c-a3cf7ff8cee1" />
)

## Tools
Python, pandas, NumPy, seaborn

## How to run
Open `outlier_detection_iqr.ipynb` in Google Colab, upload `waste.csv`, and run all cells.
The notebook reads the file from `/content/waste.csv`.
