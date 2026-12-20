# Bank customer segmentation with K-Means

I wanted to see whether bank transactions fall into groups that a bank could actually act on: different offers for different customers, or closer monitoring for some of them. I clustered about 2,000 transactions using amount, balance, session length, age, channel and occupation, and ended up with 4 segments.

The one I find most interesting is also the smallest. About 4% of transactions have a median of 4 login attempts, which is the group I'd hand to a security team first.

## Data

A synthetic bank transactions dataset (2,537 rows): amount, balance, transaction type, channel, session duration, login attempts, customer age and occupation. I'm not sure about the license of the original, so the CSV isn't in this repo. Save your copy as `data/bank_transactions.csv` to run the notebooks.

## What I did

1. Cleaned the data. Dropped rows with missing values or duplicates (2,537 down to 2,135), plus the ID, IP and date columns. Removed outliers with the IQR rule, but only on amount, balance, duration and age (2,042 rows left). More on why below.
2. Scaled the numeric columns and one-hot encoded transaction type, channel and occupation. I left out `Location`, since 43 cities as one column didn't add anything useful.
3. Picked k with silhouette scores and an elbow plot for k = 2 to 8.
4. Ran K-Means and plotted the result in 2D with PCA.
5. Profiled each segment on the original scale.
6. Trained a small decision tree on the segment labels to get a few simple rules for placing a new customer (`02_segment_rules.ipynb`).

## Results

| Segment | Share | Median age | Median balance | Median login attempts | Main occupation |
|---|---|---|---|---|---|
| 0: young students | 31.6% | 25 | 1,152 | 1 | Student (78%) |
| 1: established professionals | 32.2% | 45 | 9,092 | 1 | Doctor (64%), Engineer (35%) |
| 2: retirees | 32.5% | 61 | 4,150 | 1 | Retired (70%) |
| 3: repeated logins | 3.7% | 46 | 5,117 | 4 | Mixed |

Transaction amount, channel and debit/credit share barely differ between segments. The groups are mostly about who the customer is, not how they pay.

The silhouette score is 0.19 at k = 4 (the best of k = 2 to 8). That's low, and I think it's honest: the segments overlap, so they describe the customer base more than they draw hard lines.

![PCA view of the segments](reports/figures/pca_clusters.png)

A depth-3 decision tree gets the segment right 89% of the time on held-out data (97% at depth 4, 98% with a random forest). It mostly splits on age around 28, balance, and 3+ login attempts.

What I'd suggest to a bank based on this:
- Look at the repeated-login segment first. It's only 75 transactions and stands out on login attempts and session length.
- Offer starter savings products and digital onboarding to the student segment, which has the lowest balances.
- Pitch investment or premium products to the professionals, who hold the most money.

## Mistakes I made the first time

- I label-encoded `Location` (codes 0 to 42) and didn't scale it, while everything else was standardized. K-Means basically clustered by city code. That's why my first segments looked identical on every other feature.
- I ran the IQR rule on `LoginAttempts` too, which deleted every transaction with more than one login attempt. Those are exactly the rows a bank would care about.
- My first silhouette score was 0.57. It looked great, but it came from the city codes. After fixing the scaling it dropped to 0.19.
- I trained a classifier to predict the cluster labels and got 100% accuracy. That only says the clusters are separable by the same features they were built from. It doesn't predict anything new.

## Running it

```bash
pip install -r requirements.txt
# save the dataset as data/bank_transactions.csv, then run in order:
jupyter notebook notebooks/01_clustering.ipynb
jupyter notebook notebooks/02_segment_rules.ipynb
```

```
data/        local only, not committed
notebooks/   01_clustering.ipynb, 02_segment_rules.ipynb
reports/     figures/
requirements.txt
```
