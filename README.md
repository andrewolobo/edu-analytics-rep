# Education — Reporting & Analytics

Power BI reporting and supporting analytics for the Ministry of Education. The Power BI report consumes the Indicative Planning Figures (IPFs), school registry, and administrative-unit data in [data/](data/); the notebook in this repo produces clustering and budget-prediction models from the same inputs.

## Contents

### Reports & decks

- [\_alpha_report.pbix](Ministry%20of%20Education%20Reports.pbix) — Power BI report bound to Postgres Database.
- [architecture-diagram.pptx](architecture-diagram.pptx) — solution architecture.
- [moe-demo.pptx](moe-demo.pptx) — demo deck.
- [UNBS Breakdown.xlsx](UNBS%20Breakdown.xlsx) — supporting breakdown workbook.

### Source data — [data/](data/)

    - Proprietary

### Machine-learning assets

- [moe-kmeans.ipynb](moe-kmeans.ipynb) — notebook that trains the two models below.
- [k-means/data.csv](k-means/data.csv) — flattened training set (cost centre, IPF SNE, IPF UPE, approved budget, total enrolment, year, sub-region).
- [models/clustering_model.pkl](models/clustering_model.pkl) — `sklearn.cluster.KMeans`, `n_clusters=5`, groups cost centres by IPF/enrolment/budget profile.
- [models/linear_regression_model.pkl](models/linear_regression_model.pkl) — `sklearn.linear_model.LinearRegression` predicting `Approved Budget` from `IPF SNE`, `IPF UPE`, `Total`, `Year`, and cluster label.

## Working with the Power BI report

Open [\_alpha_report.pbix](Ministry%20of%20Education%20Reports.pbix) in Power BI Desktop. The report's data sources are the workbooks in [data/](data/) — refresh after replacing any of them with an updated fiscal-year file.

## Reproducing the models

```powershell
pip install pandas scikit-learn category_encoders matplotlib joblib jupyter
jupyter notebook moe-kmeans.ipynb
```

The notebook reads `data.csv` from the working directory; run it from [k-means/](k-means/) or copy the CSV next to the notebook. It writes refreshed `.pkl` files which can replace the ones in [models/](models/).

## Glossary

- **IPF** — Indicative Planning Figure (budget allocation guideline issued by MoFPED).
- **UPE / USE** — Universal Primary / Secondary Education.
- **SNE** — Special Needs Education.
- **BCC** — Budget Call Circular.
- **PTC** — Primary Teachers' College.
