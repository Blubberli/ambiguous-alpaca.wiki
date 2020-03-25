## tune hidden dim

| embeddings                                             | dropout | hidden size | valid loss | valid f1 |
|--------------------------------------------------------|---------|-------------|------------|----------|
| twe-adj-n.fifu | 0.2     | 50          | 3.74412|0.21520 |
| twe-adj-n.fifu| 0.2     | 100         | 3.37473 | 0.17386|
| twe-adj-n.fifu | 0.2     | 200         |3.71497  |0.11294 |
| twe-adj-n.fifu | 0.2     | 300         | 3.19482|0.21511 |
| twe-adj-n.fifu | 0.2     | 400         | 3.47672 | 0.37459|
| twe-adj-n.fifu| 0.2     | 500         |3.74695 | 0.31528|
| twe-adj-n.fifu| 0.2     | 1000         | 3.23035| 0.37949 |
|twe-adj-n.fifu | 0.2     | 2600         | 3.65085 | 0.38483|
|twe-adj-n.fifu | 0.2     | 7400        |  3.06030  |0.39204 |

## tune dropout

| embeddings                                             | dropout | hidden size | valid loss | valid f1 |
|--------------------------------------------------------|---------|-------------|------------|----------|
| twe-adj-n.fifu | 0.0     |7400         |4.14376  | 0.31607|
| twe-adj-n.fifu | 0.2     |7400       |3.18316 |0.35881 |
| twe-adj-n.fifu | 0.4     | 7400        | 2.94450| 0.29854 |
| twe-adj-n.fifu| 0.6     | 7400         |3.62829 | 0.31286|
| twe-adj-n.fifu | 0.8     | 7400         | 3.84286 | 0.24921 |




with different embeddings:
| german-skipgram-mincount-30-ctx-10-dims-300.fifu| 0.2     |7400        |3.43719 | 0.41007|