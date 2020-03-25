## tune hidden dim

| embeddings                                             | dropout | hidden size | valid loss | valid f1 |
|--------------------------------------------------------|---------|-------------|------------|----------|
| twe-adj-n.fifu | 0.2     | 50          | 4.14378 | 0.23203 |
| twe-adj-n.fifu| 0.2     | 100         |  3.81282  |  0.23550 |
| twe-adj-n.fifu | 0.2     | 200         |  3.93518  |  0.24302 |
| twe-adj-n.fifu | 0.2     | 300         | 3.82711  |  0.24706 |
| twe-adj-n.fifu | 0.2     | 400         |  3.83937  |0.23890  |
| twe-adj-n.fifu| 0.2     | 500         |  4.41533  |  0.25423 |
|twe-adj-n.fifu | 0.2     | 2600         |  5.59433   |  0.27110 |
|twe-adj-n.fifu | 0.2     | 7400        |  4.36358   |  0.26277 |

## tune dropout

| embeddings                                             | dropout | hidden size | valid loss | valid f1 |
|--------------------------------------------------------|---------|-------------|------------|----------|
| twe-adj-n.fifu | 0.0     |2600         |   5.86148 |  0.26701 |
| twe-adj-n.fifu | 0.2     |2600        | 5.35255 |  0.26270 |
| twe-adj-n.fifu | 0.4     | 2600         |  5.26965  | 0.25708 |
| twe-adj-n.fifu| 0.6     | 2600         | 5.00167  | 0.25656  |
| twe-adj-n.fifu | 0.8     | 2600         |  4.23433| 0.24867  |




with different embeddings:
| german-skipgram-mincount-30-ctx-10-dims-300.fifu| 0.2     |2600        | 4.06201 |  0.27186 |