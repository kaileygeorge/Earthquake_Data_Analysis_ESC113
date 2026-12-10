# ESC 113 Engineering Coding Project: USGS Earthquake Data Analysis

## Objective
Analyze worldwide earthquake events recorded by the USGS during November 1-30, 2026 (UTC). The project examines event frequency, magnitude, depth, and basic engineering relevance.

## Data source
USGS ANSS Comprehensive Earthquake Catalog (ComCat), accessed through the FDSN Event API:
https://earthquake.usgs.gov/fdsnws/event/1/

The code requests CSV data for November 2026 with a minimum magnitude of 2.5. The cutoff keeps the dataset manageable and provides a useful number of events for analysis. Events below magnitude 2.5 are not part of this study.

## Files
- `earthquake_analysis.py` — complete Python analysis.
- `project_report_template.docx` — report structure to complete with actual results after running the code.
- `plots/` — generated automatically when the script runs.
- `usgs_earthquakes_nov_2026.csv` — downloaded automatically on first run and saved locally.

## How to run
1. Install Python 3 and the required packages:
   `pip install pandas matplotlib`
2. Put `earthquake_analysis.py` in a folder where you want the data and plots saved.
3. Run:
   `python earthquake_analysis.py`
4. The script downloads the USGS CSV if it is not already present, prints statistics and classifications, and saves four plots in the `plots` folder.
5. Use the actual output and plots to complete the report. Do not invent or estimate results.

You can also upload the script to Google Colab and run it there. If you use Colab, download the generated plots and CSV if you want to include them in the repository.

## Analysis included
- Data loading, preview, record count, and missing-value checks
- Average, minimum, and maximum magnitude and depth
- Magnitude categories: 2.5-2.9, 3.0-3.9, 4.0-4.9, 5.0-5.9, 6.0-6.9, and 7.0+
- Depth categories: shallow (<70 km), intermediate (70-300 km), and deep (>300 km)
- Engineering event filter: magnitude >= 5.0
- Largest-magnitude and deepest events
- Four plots: magnitude histogram, magnitude-versus-depth scatter plot, magnitude-category bar chart, and daily event counts

## Important limitation
USGS event information can be revised. Record the date you ran the analysis. Magnitude and depth alone do not determine damage; a fuller engineering study would also need ground-motion/shaking data, local soil conditions, building characteristics, and infrastructure exposure.

## Suggested Git commit history
Make at least four separate commits:
1. `add project structure and USGS data loading`
2. `add earthquake statistics and classifications`
3. `create required earthquake visualizations`
4. `complete report and README`
