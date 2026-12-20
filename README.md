# Bank customer segmentation with K-Means

I wanted to see whether bank customers fall into groups that a bank could actually act on: different offers for different customers, or closer monitoring for some of them. I grouped about 2,100 transactions into 493 accounts, described each account by how it transacts, and clustered the accounts.

The answer turned out to be simpler than I expected. Once you look at customers instead of single transactions, there's really one split: 18% of accounts had at least one transaction that needed more than one login attempt, and the rest never did. That's the group I'd hand to a security team.

## Data

A synthetic bank transactions dataset (2,537 rows): account ID, amount, balance, transaction type, channel, session duration, login attempts, customer age and occupation. I'm not sure about the license of the original, so the CSV isn't in this repo. Save your copy as `data/bank_transactions.csv` to run the notebooks.

## What I did

1. Cleaned the data. Dropped rows with missing values or duplicates (2,537 down to 2,135, so about 16% of rows), plus the transaction, device, merchant, IP, location and date columns. I kept `AccountID`.
2. Checked whether age and occupation belong to the account. They don't: 92% of accounts show more than one age and 89% more than one occupation. In this data they describe the transaction row, not the person, so I left them out.
3. Built one row per account (493 accounts): number of transactions, average amount, average balance, average session length, share of transactions that needed more than one login attempt, share of debits, and most used channel.
4. Scaled the numeric features, one-hot encoded the channel, and picked k with silhouette scores and an elbow plot for k = 2 to 8.
5. Ran K-Means, plotted the result in 2D with PCA, and profiled each segment on the original scale.
6. Trained a small decision tree on the segment labels to turn them into a readable rule (`02_segment_rules.ipynb`).

## Results

| Segment | Accounts | Share | Median share of multi-login transactions | Mean transactions per account | Main channel ATM |
|---|---|---|---|---|---|
| Repeated logins | 90 | 18% | 20% | 5.5 | 53% |
| Everyone else | 403 | 82% | 0% | 4.1 | 44% |

Average amount, balance, session length and debit share are almost identical in both segments. The silhouette score is 0.18 at k = 2 (the best of k = 2 to 8), so apart from login behaviour the accounts don't form clear groups.

![PCA view of the segments](reports/figures/pca_clusters.png)

The decision tree needs only one split: if more than about 5% of an account's transactions needed more than one login attempt, it's in the repeated-login segment. That rule is 100% accurate on held-out accounts, which mostly confirms that this one feature is what separates the clusters.

What I'd suggest to a bank based on this:
- Review the 90 repeated-login accounts first, starting with the ones that have the highest share of multi-login transactions.
- Don't build product offers on this data. Age, occupation and balance don't separate customers here, so segments like "students" or "retirees" wouldn't hold up.

## Mistakes I made the first time

- I clustered transactions, not customers. A customer with 10 transactions counted 10 times, and the same person could land in two segments. My earlier "students, professionals, retirees" segments described rows, not people: in this dataset one account shows several ages and occupations.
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
