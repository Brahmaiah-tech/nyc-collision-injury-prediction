# NYC Motor Vehicle Collision Injury Prediction

PySpark-based machine learning pipeline to predict injury outcomes from NYC motor vehicle collision data.

## Overview
- **Dataset:** NYC Motor Vehicle Collisions (5.9M rows). Binary injury classification (`INJURYBINARY`).
- **Challenge:** Severe class imbalance (7:1 ratio) addressed via downsampling.
- **Repository:** `Brahmaiah.ipynb` contains the end-to-end PySpark setup, EDA, feature engineering, modeling, and scalability benchmarks.

## Key Results
- **Top Model:** Gradient Boosted Trees (ROC-AUC: 0.867, PR-AUC: 0.875).
- **Key Predictors:** Person Type (40.5%), Person Sex (32.7%), Ejection Status (8.6%).
- **Scalability:** Optimal strong scaling found at 50 partitions (28.17s) vs 200 partitions (62.74s) due to lower overhead.

## Dashboards

Dashboard 1:
https://public.tableau.com/views/BrahmaiahDashboard1/Dashboard1?:language=en-US&publish=yes&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link

Dashboard 2:
https://public.tableau.com/views/BrahmaiahDashboard2/Dashboard1?:language=en-US&publish=yes&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link

Dashboard 3:
https://public.tableau.com/views/BrahmaiahDashboard3/Dashboard1?:language=en-US&publish=yes&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link

Dashboard 4:
https://public.tableau.com/views/BrahmaiahDashboard4/Dashboard1?:language=en-US&publish=yes&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link

## How to Run

1. **Install dependencies:**
   ```bash
   pip install pyspark pandas
   ```
2. **Launch notebook:**
   ```bash
   jupyter notebook Brahmaiah.ipynb
   ```

## Technologies
PySpark 4.1.1, Pandas, PySpark ML (executed in Google Colab).

---
*Analysis conducted for academic purposes using NYC Open Data.*