# Air Crashes Data Analysis

A comprehensive data analysis project exploring historical airplane crash data from 1908 to present, using Python for statistical analysis and visualization.

## Overview

This project analyzes historical air crash data to identify trends, patterns, and insights related to aviation safety. The analysis includes temporal trends, fatality statistics, aircraft manufacturer safety records, location-based analysis, and time series forecasting.

## Dataset

**File**: `aircrashesFullData.csv`

The dataset contains detailed information about airplane crashes with the following attributes:

- **Year, Quarter, Month, Day**: Temporal information about when the crash occurred
- **Country/Region**: Geographic location of the incident
- **Aircraft Manufacturer**: Manufacturer of the aircraft involved
- **Aircraft**: Specific aircraft model
- **Location**: Detailed location of the crash
- **Operator**: Airline or operator of the aircraft
- **Sum of Ground**: Number of ground casualties
- **Sum of Fatalities (air)**: Number of fatalities among passengers and crew
- **Sum of Aboard**: Total number of people aboard the aircraft

## Analysis Performed

The Jupyter notebook (`full_analysis_air_crashes.ipynb`) includes the following analyses:

### 1. Data Cleaning and Preprocessing
- Column standardization (lowercase with underscores)
- Handling missing values (N/A replacement and removal)
- Data type conversions for temporal analysis

### 2. Temporal Trend Analysis
- Analysis of crash frequency over years, quarters, and months
- Identification of seasonal patterns
- Visualization of trends using interactive Plotly charts

### 3. Fatality and Survivor Statistics
- Average fatalities per crash: ~22.4
- Average survivors per crash: ~31.1
- Median fatalities per crash: 11.0
- Median survivors per crash: 16.0
- Trend analysis of fatalities and survivors over time

### 4. Aircraft Analysis
**Top Aircraft Manufacturers Involved in Crashes:**
- Douglas: 946 crashes
- Boeing: 375 crashes
- Antonov: 263 crashes
- Lockheed: 201 crashes
- de Havilland Canada: 149 crashes

**Most Common Aircraft Types in Crashes:**
- Boeing B 737: 73 crashes
- Boeing B 727: 55 crashes
- Boeing B 707: 50 crashes
- McDonnell Douglas DC 9: 39 crashes

**Statistical Testing:**
- Chi-square tests performed to analyze associations between manufacturers/aircraft types and fatality rates

### 5. Location Analysis
- Identification of locations with highest crash frequency
- Geographic distribution of incidents

### 6. Operator Analysis
- Identification of operators with most crashes
- Safety record patterns over time

### 7. Ground Casualties
- Statistical summary of ground casualties
- Mean ground casualties: ~1.8 per incident
- Maximum ground casualties in a single incident: 2,750

### 8. Time Series Analysis
- Seasonal decomposition of crash data
- ARIMA modeling for trend forecasting
- Identification of patterns, seasonality, and outliers

## Requirements

The project requires the following Python packages:

```
pandas
matplotlib
plotly
scipy
numpy
statsmodels==0.14.0
jupyter
```

## Installation

1. Clone this repository
2. Install required packages:
```bash
pip install pandas matplotlib plotly scipy numpy statsmodels==0.14.0 jupyter
```

## Usage

1. Ensure the `aircrashesFullData.csv` file is in the same directory as the notebook
2. Launch Jupyter Notebook:
```bash
jupyter notebook full_analysis_air_crashes.ipynb
```
3. Run all cells to perform the complete analysis

## Key Findings

- Air crash frequency has varied significantly over time, with notable trends corresponding to the growth of commercial aviation
- The majority of crashes involve a relatively small number of fatalities (median: 11)
- Douglas and Boeing are the manufacturers with the highest number of crashes, though this correlates with their market dominance
- Statistical analysis shows no significant association between specific manufacturers/aircraft types and fatality rates
- Ground casualties are relatively rare, with most crashes having zero ground casualties

## Visualizations

The notebook generates interactive visualizations including:
- Line plots showing crash trends over time
- Bar charts of top manufacturers and operators
- Time series decomposition plots
- ARIMA model diagnostics

## Data Source

The analysis is based on historical air crash data compiled in `aircrashesFullData.csv`.

## Contributing

Feel free to fork this repository and submit pull requests for improvements or additional analyses.

## License

This project is available for educational and research purposes.
