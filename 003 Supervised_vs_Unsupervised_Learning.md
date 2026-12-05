# Supervised vs Unsupervised Learning (Audit Context)

## 1. Supervised Learning

Supervised learning trains a model on examples that already have the correct answer attached (a "label"). The model learns the link between inputs and labels, then predicts labels for new data.

Think of a teacher marking practice exam papers with the right answers, so the student learns to answer the real exam.

**Audit example:** Past journal entries were tagged by the audit team as "misstatement" or "clean." A model trained on those tags scores this year's entries for the same risk.

## 2. Unsupervised Learning

Unsupervised learning works with data that has no labels. Nobody has told the model the answers. It looks for structure on its own, such as groups or unusual items.

Think of sorting a box of mixed receipts into piles by similarity, without anyone telling you the pile names.

### 2.1 Clusters

Clustering groups similar items together. The groups are discovered by the model, not defined in advance.

**Audit example:** Cluster a year of sales transactions by customer, amount, and product. The auditor then checks whether each cluster matches expected business patterns, and investigates any cluster that does not.

### 2.2 Outlier Detection

Outlier detection finds items that differ strongly from the rest of the data. These are not necessarily errors, but they deserve a look.

**Audit example:** Most monthly supplier payments fall within a normal range. A payment far outside that range, or to a supplier that rarely appears in the ledger, is flagged for review.

## 3. Supervised vs Unsupervised Learning

| | Supervised Learning | Unsupervised Learning |
|---|---|---|
| **Data needed** | Labelled examples (known answers) | Unlabelled data (no answers) |
| **Main goal** | Predict a known category or amount | Discover groups or unusual items |
| **Typical tasks** | Classification, regression | Clustering, outlier detection |
| **Audit example** | Predict which entries are misstatements, based on past audit findings | Group transactions and highlight the odd ones out |
| **Main strength** | Accurate when good labelled history exists | Useful when no labels exist or new patterns may appear |
| **Main limitation** | Needs reliable labels, which can be costly to produce | Results need human judgment to interpret |

**Simple rule:** If you have past answers to learn from, use supervised learning. If you want the data to reveal its own patterns or outliers, use unsupervised learning.

**Practical note:** The two are often combined. Clustering can first group transactions, then a supervised model can be trained on the auditor's labels for each group.

## One-sentence summary

Supervised learning learns from answers you already have, while unsupervised learning finds groups and outliers in data that has no answers.
