# Customer Segmentation with RFM and Clustering

An end-to-end customer segmentation project using the UCI Online Retail dataset. The analysis cleans transaction data, engineers customer-level RFM features, prepares skewed variables, compares K-Means, hierarchical clustering, and DBSCAN, validates the selected solution, profiles the resulting segments, and detects anomalous customers.

## Run the analysis

1. Create and activate a Python environment.
2. Install dependencies with `pip install -r requirements.txt`.
3. Open `notebooks/customer_segmentation.ipynb` and run all cells from top to bottom.

The notebook expects `data/online_retails.xlsx`. Generated tables are written to `outputs/` and charts to `figures/`.

## Deliverables

- `notebooks/customer_segmentation.ipynb`: complete analysis and business interpretation
- `note.md`: methodology, cluster-selection rationale, and segment actions
- `outputs/customer_segments.csv`: customer-level assignments (created on execution)
- `outputs/cluster_profiles.csv`: segment summary (created on execution)
