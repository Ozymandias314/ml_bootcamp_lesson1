# Wine review dataset

Derived from the *Wine Enthusiast* "wine reviews" dataset (winemag-data-130k-v2),
a public scrape of WineEnthusiast reviews. We:

1. kept the `description` (review text) and `points` (80–100) columns,
2. dropped duplicate descriptions,
3. bucketed the score into 3 classes — `0` bad (≤86), `1` okay (87–89), `2` good (≥90),
4. randomly sampled 30,000 reviews (seed 0) and split 20k / 5k / 5k.

Format matches `data/beer/`: each `.p` is a pickled `list` of
`{"uid": int, "text": str, "y": int}`.

| split | file | n |
| --- | --- | --- |
| train | `overall_train.p` | 20,000 |
| dev   | `overall_dev.p`   | 5,000 |
| test  | `overall_test.p`  | 5,000 |

Source CSV: https://github.com/davestroud/Wine (`winemag-data-130k-v2.csv`).
Original data © WineEnthusiast; used here for educational purposes.
