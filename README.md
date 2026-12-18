# Bank Churn Prediction in R

> Predicts which credit card customers will close their account, chooses the decision threshold that maximises the bank's gain from a retention offer, and clusters wholesale customers by their purchases, in a reproducible R Markdown report.

## TL;DR
- **Problem:** 16% of 7,597 bank customers closed their credit card account; the bank wants to find them in time to make a retention offer.
- **Approach:** EDA, logistic regression (Income x Gender, stepwise AIC/BIC selection, PCA scores), k-NN, model selection by validation AUC, and a cost-based choice of the classification threshold. A second task clusters 440 wholesale customers with k-means and hierarchical clustering.
- **Result:** the stepwise logistic model reaches AUC 0.916 on the validation set. With the bank's costs, a threshold of about 0.3 to 0.36 raises the gain on the validation customers from 67,100 (no offers) to 77,810 (+16%).
- **Stack:** R 4.2.2, R Markdown, pROC, class, cluster, corrplot, ggplot2, renv.

## Demo
Full report (code, plots and discussion): https://mturco3.github.io/bank-churn-prediction-r/

![Financial gain by classification threshold](Images/threshold_gain.png)

Gain on the validation set for every threshold of the best model. The dotted line is the gain without any offer; the red line marks the best threshold (0.36).

## Data
The course provided three files, in `data/raw/`:
- `bank_accounts_train.csv` (7,597 customers, 21 columns) and `bank_accounts_test.csv` (2,532 customers, no target): demographics, card category, relationship length, credit limit, revolving balance, transaction amounts and counts, annual income and `Closed_Account` (1,217 closures in the training file). The rows match the public Kaggle dataset [Credit Card customers](https://www.kaggle.com/datasets/sakshigoyal7/credit-card-customers) (BankChurners), with a numeric `Income` column in place of the income category. The license of the Kaggle dataset was not verified.
- `purchases.csv` (440 customers): annual spending in six product categories plus `Channel` and `Region`. This is the UCI [Wholesale customers](https://archive.ics.uci.edu/dataset/292/wholesale+customers) dataset (Cardoso, 2013, CC BY 4.0), with the Horeca channel labelled `Food Service`.

The course files are committed because they differ from the public versions. Three ratio columns lost their decimal point in the course file (see Limitations).

## Approach
**Part I, churn prediction**
1. Data cleaning: "Unknown" values (1,613 rows, only in `Education_Level` and `Marital_Status`) are recoded as missing and filled with the most frequent category of the training split.
2. EDA: churn by categorical variable, distributions, correlation matrix and correlation of each numerical variable with the target.
3. Logistic regression of churn on Income, Gender and their interaction, with fitted probability curves.
4. 75/25 train/validation split (`set.seed(10)`). k-NN on `Total_Trans_Amt` and `Total_Trans_Ct`, scaled with the training statistics, k from 1 to 25 chosen by balanced accuracy.
5. Model selection by validation AUC: stepwise logistic regression (forward, backward and both, with AIC and BIC; all six select the same 13-coefficient model) and a logistic model on the first 11 principal components (95% of the variance). The best model predicts the test file (`Outputs/my_prob.csv`).
6. Threshold: an offered customer stays and is worth 20; a customer without the offer is worth 50 if they stay and costs 50 if they leave. The offer pays off when the churn probability exceeds 0.3; the report checks this on the validation set for every threshold from 0.01 to 0.99.

**Part II, customer segmentation**
Spending is log-transformed and standardised. k-means (k from 2 to 8, chosen by silhouette) and hierarchical clustering with Euclidean distance (Ward linkage) and 1 - correlation (average linkage). The clusters are compared with `Channel` through confusion matrices, the adjusted Rand index (ARI) and the share of matching customers.

## Results
Validation set: 1,900 customers (25% of the training file), 279 closures.

| Model | Validation AUC |
|-------|----------------|
| Logistic, stepwise AIC/BIC (13 coefficients) | **0.916** |
| Logistic, 11 principal components | 0.860 |

k-NN with only the two transaction variables: k = 11, accuracy 0.913, sensitivity 0.613 (balanced accuracy 0.789).

![Validation ROC curve of the stepwise logistic model](Images/validation_roc.png)

Threshold choice for the stepwise logistic model on the validation set (gain without any offer: 67,100):

| Threshold | Financial gain | Precision | Recall |
|-----------|----------------|-----------|--------|
| 0.20 | 76,430 | 0.523 | 0.785 |
| 0.30 | 77,620 | 0.623 | 0.728 |
| **0.36** | **77,810** | 0.678 | 0.688 |
| 0.50 | 76,560 | 0.755 | 0.563 |
| 0.80 | 71,670 | 0.864 | 0.251 |

Clustering of the wholesale customers (two clusters) against `Channel`:

| Method | ARI | Share matching Channel |
|--------|-----|------------------------|
| k-means | **0.514** | **0.859** |
| Hierarchical, Euclidean, Ward | 0.415 | 0.823 |
| Hierarchical, 1 - correlation, average | 0.353 | 0.798 |

- The numerical variables most correlated with churn are the transaction count (0.37 in absolute value) and the revolving balance (0.27); Income has almost no effect (correlation 0.007, p = 0.89 in the Income x Gender model) and is dropped by the stepwise selection.
- The gain curve is flat between about 0.25 and 0.45, so the exact threshold matters less than not using the default 0.5, which misses 44% of the customers who leave.
- The Retail-like cluster spends more on Milk, Grocery and Detergents_Paper, the Food Service-like cluster more on Fresh and Frozen products.

## How to run
Requires R 4.2.2 and pandoc (bundled with RStudio).

```bash
git clone https://github.com/Mturco3/bank-churn-prediction-r.git
cd bank-churn-prediction-r
Rscript -e "renv::restore()"
Rscript -e "rmarkdown::render('bank_churn_report.Rmd', output_format = 'html_document')"
```

Or open `bank-churn-prediction-r.Rproj` in RStudio, run `renv::restore()` and click Knit. The knit takes about a minute and writes `bank_churn_report.html` and `Outputs/my_prob.csv`.

## Project structure
```
bank_churn_report.Rmd         # full analysis (Part I and Part II)
data/raw/                     # course data files
Outputs/my_prob.csv           # predicted churn probabilities for the test file
Images/                       # figures used in this README
docs/index.html               # knitted report, served by GitHub Pages
renv.lock, renv/, .Rprofile   # pinned package versions
```

## Limitations and next steps
- In the course file, `Total_Amt_Chng_Q4_Q1`, `Total_Ct_Chng_Q4_Q1` and `Avg_Utilization_Ratio` lost their decimal point (0.736 is stored as 736, 0.74 as 74), so their values are on mixed scales. They are used as provided; rebuilding them from the public Kaggle file would fix this.
- The test file has no target, so there is no test score. All reported metrics come from one 75/25 validation split, which is also used to pick the model and the threshold, so they are slightly optimistic.
- k-NN uses only two predictors, as required by the assignment, so it is not comparable with the logistic models.
- Two clusters match the business sector only in part: 54 to 82 Food Service customers spend like Retail customers, depending on the method.

## Authors
Group project for Data Analysis for Business (LUISS, 2023-24): Michele Turco, Edoardo Brown, Giulio Presaghi, Irene Benvenuti. Cleanup, bug fixes, clustering part and reproducibility work (2026) by Michele Turco.

## License
No license yet.
