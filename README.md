# Dr. Semmelweis Handwashing Discovery 🧼

A data-driven recreation of Dr. Ignaz Semmelweis's 1840s discovery 
that handwashing dramatically reduced maternal deaths from childbed 
fever — built with Pandas, Matplotlib, Plotly, Seaborn, and SciPy.

## What it does
- Cleans and explores yearly and monthly birth/death records from 
  two Vienna General Hospital maternity clinics
- Calculates the overall percentage of women who died in childbirth 
  in the 1840s, and compares clinic-by-clinic death rates over time
- Visualizes total monthly births and deaths on a dual-axis time 
  series chart, with year/month tick locators
- Splits the data into "before" and "after" the mandatory 
  handwashing policy (June 1847) using `np.where()`
- Applies a 6-month rolling average to smooth the death rate trend 
  and highlight the shift after the policy change
- Compares distributions before vs. after handwashing using box 
  plots, an overlaid histogram, and KDE curves
- Runs an independent t-test (SciPy) to statistically confirm 
  whether the drop in death rate was significant, not random chance

## Key Findings
- Death rates dropped sharply after mandatory handwashing was 
  introduced in June 1847, visible clearly across every chart type 
  used (box plot, histogram, KDE, and rolling average line)
- One clinic consistently had a higher death rate than the other 
  throughout the 1840s, pointing to a procedural difference between 
  them even before the citywide policy change
- The t-test returned an extremely small p-value, meaning the drop 
  in death rate after handwashing was not due to random chance — 
  strong statistical evidence the policy itself caused the change

## Tools Used
- Python, Pandas, NumPy, Matplotlib, Plotly Express, Seaborn, SciPy
- Google Colab (Jupyter Notebook)

## Concepts Covered
- Data cleaning and NaN/duplicate checks across two datasets
- `pd.to_datetime()` and datetime comparisons for before/after splits
- `np.where()` for conditional column creation
- `.set_index()` + `.rolling(window=N).mean()` for time-series 
  smoothing
- Dual-axis Matplotlib charts with `twinx()`, `YearLocator()`, and 
  `MonthLocator()`
- Plotly box plots and overlaid histograms (`barmode='overlay'`, 
  `histnorm='percent'`) for distribution comparison
- Seaborn KDE plots for smoothed distribution estimates
- Statistical hypothesis testing with `scipy.stats.ttest_ind()` and 
  interpreting p-values
