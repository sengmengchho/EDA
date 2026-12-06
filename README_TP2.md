# TP2 - Bivariate Analysis

**Course:** Exploratory Data Analysis & Unsupervised Learning  
**Instructors:** Dr. HAS Sothea & Dr. Ms. UANN Sreyvi

## Overview

This project focuses on Bivariate Analysis, exploring the relationships between two variables using the Gapminder dataset. The analysis examines how variables such as life expectancy, GDP per capita, and population interact with each other over time (from 1952 to 2007) and across different continents.

## Dataset

The dataset used is the Gapminder dataset, which contains data for 142 countries across 5 continents. The core quantitative variables analyzed are:

- `lifeExp`: Life Expectancy at birth
- `gdpPercap`: GDP per capita
- `pop`: Population

## Key Sections & Findings

### 1. Pearson vs. Spearman Correlations

- **Pearson (Linear):** In 1952, the linear correlation between life expectancy and GDP was weak (0.278). This is because the data contains non-linear patterns and extreme outliers (e.g., oil-rich countries).
- **Spearman (Monotonic):** Measuring the monotonic relationship using ranks shows a much stronger correlation (0.768). This confirms that the true relationship between wealth and health follows a curve rather than a straight line.
- **Population:** The population variable shows near-zero correlation with both wealth and health across all analyzed years.

### 2. Visualizations & Eta-Squared

- **Bubble Charts:** Scatterplots with point sizes defined by population confirmed visually that population size has no distinct pattern or relationship with a country's wealth or health.
- **Eta-Squared Effect Size:** We used ANOVA to measure how much a country's continent explains its wealth and health.

- `lifeExp`: Consistently high effect size across all years, indicating that geography strongly dictates health outcomes.
- `gdpPercap`: The effect size started very low in 1952 (0.048) but increased significantly by 2007. This shows that global wealth has become increasingly divided along continental lines over time.

### 3. ANOVA & Statistical Reliability

- While one-way ANOVA showed highly significant p-values for both variables, the results for GDP per capita are technically unreliable.
- **Limitations:** ANOVA assumes normal distribution and equal variances (homoscedasticity). GDP data is heavily right-skewed with extreme outliers.
- **Solutions:** To solve this, alternative methods include using a log transformation on the data, applying Welch's ANOVA, or using the non-parametric Kruskal-Wallis test.

### 4. Time Evolution (1952 - 2007)

- **Global Trends:** Tracking the evolution of correlation coefficients over time shows that the relationship between wealth and health has grown stronger over the decades. Additionally, wealth has become progressively concentrated by continent.
- **Case Study: Cambodia vs. Thailand:**

- Thailand experienced smooth, steady growth in life expectancy and GDP.
- Cambodia showed a severe drop in life expectancy during the 1970s due to the Khmer Rouge regime, from which it took decades to recover. By 2007, a massive development gap remained between the two neighboring countries.

## Technologies Used

- **Python**
- **Data Manipulation:** `pandas`, `numpy`
- **Statistical Analysis:** `scipy.stats` (ANOVA), `pingouin` (Eta-squared)
- **Data Visualization:** `plotly` (Interactive Scatterplots and Line Charts)

## Setup & Execution

1. Clone this repository.
2. Install the required dependencies:

```bash
pip install pandas numpy scipy pingouin plotly gapminder
```

3. Open the Jupyter Notebook (`TP2_Bivariate_Analysis.ipynb`) and execute the cells sequentially.