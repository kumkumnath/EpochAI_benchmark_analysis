# Epoch AI Benchmark Analysis

## Overview

This project explores the performance of AI models using the GPQA Diamond benchmark dataset from Epoch AI. It investigates the relationship between model training compute and benchmark performance through exploratory data analysis, statistical testing, and data visualization.

The study examines model performance across different release years and organizations, identifies top-performing models, and evaluates whether higher training compute is associated with better benchmark scores.

## Research Question

**Is higher AI model training compute associated with better performance on the GPQA Diamond benchmark?**

## Objectives

- Analyse AI model performance using GPQA Diamond data.
- Identify the top-performing models.
- Compare average benchmark performance across organizations.
- Examine changes in model performance over release years.
- Investigate the relationship between training compute and GPQA scores.
- Evaluate the relationship using Pearson and Spearman correlation.

## Dataset

The project uses benchmark data from [Epoch AI](https://epoch.ai/).

| Dataset information | Value |
|---|---:|
| Unique model versions | 363 |
| Models with available training compute | 99 |
| Models with missing training compute | 264 |
| Missing release dates | 2 |
| Available organization records | 355 |

The detailed performance analysis focuses on GPQA Diamond.

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- SciPy
- Jupyter Notebook

## Analysis Performed

### 1. Data Cleaning and Preprocessing
- Dataset inspection
- Missing-value analysis
- Duplicate record verification
- Data type handling
- Preparation of GPQA model records

### 2. Top 10 Model Performance
Identified the ten highest-performing models based on their average GPQA Diamond scores.

### 3. Organization-wise Performance
Compared average GPQA scores across organizations, using organizations with at least five model entries.

### 4. Year-wise Performance Trends
Analysed how average GPQA scores changed across model release years.

### 5. Training Compute vs Performance
Investigated the relationship between reported training compute and GPQA mean scores using a logarithmic compute scale.

### 6. Statistical Analysis
Applied Pearson and Spearman correlation to evaluate the strength and direction of the relationship.

## Key Findings

| Statistical measure | Result |
|---|---:|
| Models analysed for correlation | 99 |
| Pearson correlation | 0.5741 |
| Pearson p-value | 5.2043 × 10⁻¹⁰ |
| Spearman correlation | 0.6197 |
| Spearman p-value | 7.9500 × 10⁻¹² |

Both correlation measures indicate a statistically significant positive association between training compute and GPQA performance.

The results suggest that models with higher training compute tend to achieve higher GPQA scores. However, compute alone does not explain all differences in model performance.

## Visualizations

### Top 10 Performing Models

![Top 10 Models](visualizations/top_10_models.png)

### Organization-wise Performance

![Organization Performance](visualizations/organization_performance.png)

### Model Performance Trends Over Time

![Yearly Performance](visualizations/yearly_performance.png)

### Training Compute vs GPQA Performance

![Compute vs GPQA](visualizations/compute_vs_gpqa.png)

## Limitations

- Training compute information is available for only 99 of the 363 model records.
- Two model records have missing release dates.
- Organization information is unavailable for eight records.
- The detailed analysis focuses on a single benchmark.
- Correlation does not establish causation.
- Reported compute values may not be consistently available or measured across models.

## Conclusion

This project provides a data-driven examination of AI model benchmarking and performance trends.

The statistical findings show a positive association between training compute and GPQA Diamond performance. However, the observed variation indicates that other factors also contribute to model performance.

The project demonstrates the use of Python-based data analysis, statistical methods, and visualization to investigate an important question in AI model evaluation.

## Project Structure

```text
epoch-ai-benchmark-analysis/
│
├── Epoch_AI_Benchmark_Analysis.ipynb
├── visualizations/
│   ├── top_10_models.png
│   ├── organization_performance.png
│   ├── yearly_performance.png
│   └── compute_vs_gpqa.png
│
├── README.md
└── research_paper.pdf
```

## How to Run

1. Clone this repository.
2. Install the required Python libraries.
3. Download the benchmark dataset from Epoch AI.
4. Place the required data files in the paths expected by the notebook.
5. Open `Epoch_AI_Benchmark_Analysis.ipynb` using Jupyter Notebook or JupyterLab.
6. Execute the notebook cells in order.
