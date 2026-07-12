# Customer Segmentation: Method and Business Notes

## Feature preparation

The raw file is transaction-line data, so the unit of analysis is changed to one row per customer. Rows without `CustomerID` cannot be assigned to a customer and are removed. Cancellation invoices (invoice numbers beginning with `C`), non-positive quantities, and non-positive prices are excluded from purchase-based RFM calculations. These removals are reported in the notebook rather than being silent.

RFM is defined as:

- **Recency:** days between a customer's most recent valid purchase and one day after the dataset's last valid transaction date. Lower is better.
- **Frequency:** number of distinct valid purchase invoices. This avoids inflating frequency when one invoice contains many product lines.
- **Monetary:** total valid sales, calculated as `Quantity * UnitPrice` and summed by customer.

The raw RFM distributions are strongly right-skewed. `log1p` is applied to each feature to reduce the influence of extreme values while retaining every customer. The transformed variables are standardized with `StandardScaler`, so Euclidean-distance methods do not let Monetary dominate merely because it has a larger numeric scale. The fitted transformations are kept conceptually separate from raw RFM; raw values remain available for interpretation.

## Choosing and comparing clusters

K-Means and Ward hierarchical clustering are evaluated over several cluster counts. The business brief calls for distinct targeting strategies, so a minimum of three production segments is declared before model scoring. K-Means selection is based primarily on the highest average silhouette score among candidates from 3 through 10, with inertia shown as a secondary elbow diagnostic. DBSCAN is evaluated over a small parameter grid and compared using silhouette on non-noise observations plus its noise rate. A sampled dendrogram provides a structural check without making the full dataset visualization unreadable.

The final segmentation is selected reproducibly from the actionable K-Means candidate with the highest silhouette score, rather than choosing a cluster count by eye. A two-cluster solution may score better statistically, but it is treated as too coarse for the stated marketing use case under the predeclared three-segment minimum. This is appropriate here because the transformed RFM space is compact and continuous, while DBSCAN is used mainly to test whether a density/noise interpretation is more convincing. The notebook prints a comparison table so the decision remains auditable on reruns.

Silhouette is useful but not sufficient on its own: it rewards separation and cohesion, not business value. Therefore the final check also considers cluster size, raw RFM medians, stability of the profiles, and whether each group suggests a distinct action.

## Business meaning

Cluster numbers are arbitrary, so the notebook assigns descriptive names from each cluster's relative RFM profile:

- **Champions:** recent, frequent, and high-spending customers. Protect with recognition, early access, and premium loyalty benefits.
- **Loyal Customers:** repeat buyers with strong frequency and value. Use cross-sell, replenishment reminders, and tier progression.
- **Big Spenders:** high monetary value but not necessarily the most frequent. Offer high-value bundles and personal service; avoid blanket discounts.
- **Promising:** recent customers with lower established frequency/value. Use onboarding and a timely second-purchase incentive.
- **At Risk:** historically valuable or active customers whose recency has deteriorated. Prioritize personalized win-back outreach.
- **Hibernating:** old, low-frequency, low-value customers. Use low-cost reactivation channels and suppress after repeated non-response.

Only the names supported by the selected number of clusters will appear. The assignment is based on relative cluster centroids and is intentionally separated from the clustering itself; it does not change membership.

## Bonus analysis and limitations

Isolation Forest flags a small fraction of unusual RFM profiles for manual review. These points are not automatically removed because extreme customers may be strategically important rather than erroneous. DBSCAN noise labels provide a second anomaly signal.

This is a behavioral snapshot, not a causal model. Results depend on the observation window, returns are excluded from purchase RFM, and no margin or acquisition-cost data is available. Before operational use, validate segment stability on a later period, monitor migration between segments, and test campaigns with controlled experiments.
