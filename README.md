
# Wine Quality Analysis with NumPy

## Project Overview

This project performs data analysis on the Wine Quality dataset using NumPy and Pandas.
It demonstrates how numerical Python operations can be applied to explore data, compute statistics, perform filtering, broadcasting, and correlation analysis — all without heavy ML libraries. The goal is to practice NumPy skills while drawing useful insights about what makes wine “good” or “poor.”



## Tech Stack

**Python** 3.10+

**NumPy** – numerical computing

**Pandas** – data handling & preprocessing

**(Optional) Matplotlib** – plotting results


## Features

- Load dataset and convert into NumPy arrays
- Descriptive statistics (mean, median, mode, std, min, max)
- Filtering rows with conditions (e.g., wines with pH >= 3.20)
- Broadcasting (e.g., doubling residual sugar, adjusting wine quality)
- Comparative statistics (good vs. poor quality wines)
- Correlation analysis of all features with wine quality


## Installation

**Clone the repository**

```bash
  git clone https://github.com/MohammadAsad123/wine-quality-numpy.git
  cd wine-quality-numpy
```

**Install dependencies**

```bash
  pip install numpy pandas scipy
```

**Run Jupyter Notebook**

```bash
  jupyter notebook analysis.ipynb
```


    
## Sample Insights

- Wines with higher alcohol content generally have higher quality scores.
- Volatile acidity has a negative correlation with quality.
- Residual sugar has minimal impact on wine quality.
- Several outliers exist in sulphates and density values.


## Project Structure

```bash
wine-quality-numpy/
│── data/
│   └── WineQT.csv
│── notebooks/
│   └── analysis.ipynb
│── README.md
```
## Future Improvements

- Add data visualization with Matplotlib/Seaborn
- Implement a simple ML model (Linear Regression / Random Forest)
- Build a dashboard version with Streamlit
## Author

- [@MohammadAsad](https://github.com/MohammadAsad123)

