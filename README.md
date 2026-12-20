# Stock Selling Strategies — Exploratory Market Analytics

A notebook-based exploration of NVIDIA historical price and volume data, with statistical features, clustering and supervised learning. Includes a Power BI visualization artifact.

## Before treating signals as decisions

The notebook uses a random holdout. For time-ordered evaluation, choose a cutoff, estimate scaling parameters from the past only and score the following window. Compare sale proceeds against an equal-size periodic sale after transaction costs. This comparison remains future work.

## Workflow

```mermaid
flowchart TD
 A[NVDA CSV] --> B[Cleaning and feature preparation]
 B --> C[Daily returns and normalized volume]
 C --> D[Exploratory plots]
 C --> E[K-means clustering]
 C --> F[Train test split and scaling]
 F --> G[Regression and classification]
 G --> H[Evaluation metrics]
 D --> I[Visual analysis]
```

## Methods

The notebook includes K-means with elbow analysis, linear and logistic regression, k-nearest neighbors, Random Forest regression and evaluation using accuracy, confusion matrices, MSE and R². Additional imports include TensorFlow and SVM; imports alone do not establish completed experiments.

## Files

- Stock_selling_strategies.ipynb — analytical notebook.
- Nvidia_Stock_portfolio.pbix — Power BI report.
- Nvidia_Stock_portfolio.png — existing report image.

![Existing Power BI report](Nvidia_Stock_portfolio.png)

## Reproduction

Install Jupyter, NumPy, pandas, matplotlib, seaborn, scikit-learn and TensorFlow in an isolated environment. Supply the required historical NVDA CSV and replace the notebook's machine-specific input path. Execute the notebook in order.

## Limitations

The notebook uses randomized train/test splitting in multiple experiments, which is unsuitable for establishing forward-looking financial performance without further temporal validation. Feature leakage, transaction costs, slippage and execution constraints need review. No profitable selling strategy or trading returns are established here. Results were not rerun. This is educational analysis, not investment advice.

[Lokesh Kanna Rajaram](https://github.com/Lokeshkanna7) · [LinkedIn](https://www.linkedin.com/in/lokeshkannarajaram/) · [Portfolio](https://lokeshkanna7.github.io/Lokesh-kanna-rajaram/)
