# Central Limit Theorem Simulation

A Python simulation that demonstrates the Central Limit Theorem: as sample size grows, the distribution of sample means approaches a normal distribution, whatever the shape of the population.

## What it does

1. Loads a population dataset (heights) and reports its mean (μ) and standard deviation (σ).
2. Plots the population distribution.
3. Draws 100 random samples at each size n = 5, 20, 50 and 100.
4. Compares the distribution of sample means across sizes.

## Requirements

```bash
pip install pandas numpy matplotlib openpyxl
```

## Running it

The script was exported from Google Colab. To run it:

- **On Colab:** upload your spreadsheet to Drive and keep the `drive.mount` lines.
- **Locally:** remove the `google.colab` import and the `drive.mount` call, then point `pd.read_excel(...)` at your local `.xlsx` file. It needs a `Height` column.

```bash
python extraactivity5.py
```

## Notes

The input dataset isn't included in this repository.
