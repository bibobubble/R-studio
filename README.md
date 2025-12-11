# R-studio


##  2019-2025.R Environment Setup


### 1\. Install Dependencies

The provided script relies on specific R packages for time-series modeling (`forecast`), data manipulation (`dplyr`), and JSON export (`jsonlite`).

Open **RStudio**, copy the code below into the **Console**, and run it to install all necessary environment dependencies at once:

```r
# List of required packages for the project
required_packages <- c(
  "forecast",   # Core package: provides auto.arima, holt, naive models
  "readr",      # For fast reading of CSV files
  "jsonlite",   # For exporting processed data to standard JSON format
  "dplyr"       # For data manipulation, piping (%>%), and merging data frames (bind_rows)
)

# Automatically check for missing packages and install them
new_packages <- required_packages[!(required_packages %in% installed.packages()[,"Package"])]
if(length(new_packages)) {
  install.packages(new_packages)
}

print("✅ Environment setup complete! All dependencies are ready.")
```

### 2\. Data File Placement

The script depends on a specific raw data file. Please ensure the file location is correct:

  * **Filename**: Must be named exactly **`clean_data_for_excel 1.csv`** (pay attention to the spaces).
  * **Location**: Place this file in the **Root Directory** of your R project (the same folder as your `.Rproj` file or the script itself).

### 3\. Verification

After installation, you can run the following code in RStudio to verify that the environment is working correctly:

```r
library(forecast)
library(dplyr)
library(jsonlite)
print("Environment is ready to run.")
```








##  frequency-based insights.R Environment Setup (Monthly Ranking Analysis)

This script performs advanced date manipulation (aggregating daily/weekly data into monthly averages) and generates comparative visualizations.


### 1\. Install Dependencies

This script relies heavily on the `lubridate` package for handling date conversions (decimal year to date objects) and `ggplot2` for visualization.

Open **RStudio**, copy the code below into the **Console**, and run it to install all necessary environment dependencies at once:

```r
# List of required packages for this analysis
required_packages <- c(
  "lubridate",  # Essential for date_decimal() and month extraction
  "dplyr",      # For data manipulation (group_by, summarise)
  "tidyr",      # For reshaping data (pivot_wider)
  "jsonlite",   # For reading the source JSON file
  "ggplot2"     # For plotting the bar charts
)

# Automatically check for missing packages and install them
new_packages <- required_packages[!(required_packages %in% installed.packages()[,"Package"])]
if(length(new_packages)) {
  install.packages(new_packages)
}

print("✅ Environment setup complete! All analysis packages are ready.")
```

### 2\. Data File Requirement

This script **analyzes the output** of your previous forecasting step. Therefore:

  * **File Required**: `banana_data.json` (or `banana_data_multi_model.json` if you updated the previous step).
  * **Location**: Ensure this JSON file exists in the **Root Directory** of your R project before running this analysis script.

### 3\. Verification

Run the following check in your RStudio Console to ensure the date processing library is working correctly:

```r
library(lubridate)
# Test if decimal date conversion works
print(date_decimal(2025.5)) 
# Expected Output: "2025-07-02 12:00:00 UTC" (approximate mid-year date)
```









##  Trends.R Environment Setup (Seasonality Analysis,Monthly Competitiveness Patterns,Consistency and risk )

This script performs advanced date processing to extract seasonal patterns (monthly aggregation) and visualizes the trade-off between price and volatility (risk).


### 1\. Install Dependencies

This analysis relies on `lubridate` for date handling and `ggplot2` for creating the complex bubble chart.

Open **RStudio**, copy the code below into the **Console**, and run it to install all necessary environment dependencies at once:

```r
# List of required packages for seasonality analysis
required_packages <- c(
  "lubridate",  # Essential for date_decimal() and month extraction
  "dplyr",      # For data manipulation (group_by, summarise)
  "tidyr",      # For data tidying
  "jsonlite",   # For reading the source JSON file
  "ggplot2"     # For plotting the bubble chart
)

# Automatically check for missing packages and install them
new_packages <- required_packages[!(required_packages %in% installed.packages()[,"Package"])]
if(length(new_packages)) {
  install.packages(new_packages)
}

print("✅ Environment setup complete! All seasonality analysis packages are ready.")
```

### 2\. Data File Requirement

This script **analyzes the output** of your previous forecasting step. Therefore:

  * **File Required**: `banana_data.json` (or `banana_data_multi_model.json` if you generated the multi-model version).
  * **Location**: Ensure this JSON file exists in the **Root Directory** of your R project before running this analysis script.

### 3\. Verification

Run the following quick check in your RStudio Console to ensure the date processing library works as expected:

```r
library(lubridate)
# Test if decimal date conversion works (e.g., converting 2025.5 to a date)
print(date_decimal(2025.5)) 
# Expected Output: "2025-07-02 12:00:00 UTC" (approximate mid-year date)
```












##  Boxplot.R Environment Setup (Stability Analysis)

This script calculates statistical stability metrics (Variance, SD) and generates distribution visualizations (Boxplots & Density Plots) to identify the most reliable markets.


### 1\. Install Dependencies

This analysis relies on `dplyr` for statistical aggregation and `ggplot2` for advanced plotting capabilities.

Open **RStudio**, copy the code below into the **Console**, and run it to install all necessary environment dependencies at once:

```r
# List of required packages for stability analysis
required_packages <- c(
  "jsonlite",   # For importing the prediction data
  "dplyr",      # For calculating variance, SD, and ranking data
  "ggplot2"     # For drawing Boxplots and Density plots
)

# Automatically check for missing packages and install them
new_packages <- required_packages[!(required_packages %in% installed.packages()[,"Package"])]
if(length(new_packages)) {
  install.packages(new_packages)
}

print("✅ Environment setup complete! Stability analysis packages are ready.")
```

### 2\. Data File Requirement

This script **consumes the output** from your forecasting model.

  * **File Required**: **`banana_data.json`** (or `banana_data_multi_model.json` if you are using the multi-model version).
  * **Location**: Ensure this JSON file is located in the **Root Directory** of your R project. The script will fail if it cannot find this file to read the historical data.

### 3\. Verification

Run the following code in your RStudio Console to ensure the plotting library is ready:

```r
library(ggplot2)
# Quick test to see if ggplot is loaded
print("ggplot2 is loaded and ready for boxplot generation.")
```











## Alternative Benchmark Models.R Environment Setup (Benchmark Comparison)

This script trains multiple time-series models (ARIMA, Naïve, SES, Holt) and generates comparative visualizations to evaluate predictive performance.


### 1\. Install Dependencies

This analysis relies heavily on the `forecast` package for modeling and `ggplot2` for the comparison plots.

Open **RStudio**, copy the code below into the **Console**, and run it to install all necessary environment dependencies at once:

```r
# List of required packages for benchmark modeling
required_packages <- c(
  "forecast",   # Essential for auto.arima(), naive(), ses(), holt()
  "readr",      # For fast CSV reading
  "ggplot2"     # For plotting the comparison charts
)

# Automatically check for missing packages and install them
new_packages <- required_packages[!(required_packages %in% installed.packages()[,"Package"])]
if(length(new_packages)) {
  install.packages(new_packages)
}

print("✅ Environment setup complete! Benchmark modeling packages are ready.")
```

### 2\. Data File Requirement

This script processes the raw historical data directly.

  * **File Required**: **`clean_data_for_excel 1.csv`**
  * **Location**: Ensure this file is in the **Root Directory** of your R project.
  * *Note:* The script is currently configured to analyze the **"colombia"** column. Ensure this column header exists in your CSV.

### 3\. Verification

Run the following code in your RStudio Console to verify that the forecasting library is correctly loaded:

```r
library(forecast)
# Quick test: Run a simple naive forecast on dummy data
print(naive(ts(c(1,2,3)), h=1))
```

















## forecast evaluation metrics.R Environment Setup (Radar Chart Evaluation)

This script performs out-of-sample testing (Train/Test split) and visualizes the model's accuracy using Radar Charts (Spider Plots).



### 1\. Install Dependencies

The critical package here is **`fmsb`**, which is required to draw the radar charts. The standard `forecast` and data manipulation packages are also needed.

Open **RStudio**, copy the code below into the **Console**, and run it to install all necessary environment dependencies at once:

```r
# List of required packages for model evaluation and radar plotting
required_packages <- c(
  "fmsb",       # ✨ Special package for Radar/Spider charts
  "forecast",   # For ARIMA modeling and prediction
  "readr",      # For reading CSV files
  "dplyr"       # For data manipulation
)

# Automatically check for missing packages and install them
new_packages <- required_packages[!(required_packages %in% installed.packages()[,"Package"])]
if(length(new_packages)) {
  install.packages(new_packages)
}

print("✅ Environment setup complete! Radar chart packages are ready.")
```

### 2\. Data File Requirement

This script processes the raw historical data to perform the train/test split.

  * **File Required**: **`clean_data_for_excel 1.csv`**
  * **Location**: Ensure this file is in the **Root Directory** of your R project.
  * *Note:* If the file is missing, the script is designed to generate dummy data for demonstration purposes, but for your report, you must have the real file.

### 3\. Verification

Run the following code in your RStudio Console to verify that the radar chart library is correctly loaded:

```r
library(fmsb)
# Quick test: Create a dummy radar chart
radarchart(data.frame(Max=20, Min=0, A=10, B=5, C=15))
```


















