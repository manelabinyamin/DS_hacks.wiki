# Table of Content
* Data loading
* Data cleaning
> * Nans visualization
> * Nans cleaning
* Exploratory Data Analysis
> * Correlation matrix
> * Plots numeric features
> * Plots of numeric and categorical features
> * Plots of categorical features
* Feature engineering

# Functions

***

## Data loading
***load_from_kaggle(comp_api)***

**Description:** This function downloads the datasets straight to your colab notebook using kaggle's API.

**Arguments:**
* *Comp_api* (str) – The API of the data. To get it, just copy the API from the competition website.

**How to use:**
Before using this function you first need to have an API token. The API token can be downloaded from your Kaggle account. Save the file as `Kaggle.json` to your computer. The function may raise an error in the first run after resetting the runtime. If it happens, try to run it again.

**Output:**

The function will download the data to the notebook's memory. To read it use pandas' function `pd.read_csv(file_name.csv)`.

***
## Data cleaning

***nan_analysis(df)***

**Description:** 

This function plots the nans' patterns in the data.

**Arguments:**
* *df* (pd.DataFrame) – The DataFrame to analyze

**How to use:**

The output of this function will be readable for up to 50 features.

**Output:**

* bar-chart of the number of nans over features
* plot of nans over row. It also plots the number of not-nans over the rows.
* nans' correlation matrix



***
***load_from_kaggle(comp_api)***

**Description:** 

**Arguments:**
* 
*

**How to use:**


**Output:**
