## Tune transformations

| embeddings                                             | dropout | hidden size | transformations |add_single_word| valid loss | valid f1 |
|--------------------------------------------------------|---------|-------------|-----------------|-----------------|------------|----------|
| german-skipgram-mincount-30-ctx-10-dims-300.fifu | 0.2     | 100         | 5               | True   |   5.53056 |0.23957 |
| german-skipgram-mincount-30-ctx-10-dims-300.fifu | 0.2     | 100         | 10              |  True  |  4.63437  | 0.27161|
| german-skipgram-mincount-30-ctx-10-dims-300.fifu | 0.2     | 100         | 30              | True   |  4.45175  | 0.25640|
| german-skipgram-mincount-30-ctx-10-dims-300.fifu | 0.2     | 100         | 50              | True   |    4.53063|0.27484  |
| german-skipgram-mincount-30-ctx-10-dims-300.fifu | 0.2     | 100         | 100             |  True  |  4.35632 | 0.26511 |
| german-skipgram-mincount-30-ctx-10-dims-300.fifu | 0.2     | 100         | 200             | True   |  4.90882  | 0.25850 |

## tune hidden size

| embeddings                                             | dropout | hidden size | transformations |add_single_word| valid loss | valid f1 |
|--------------------------------------------------------|---------|---------|-------------|-----------------|------------|----------|
| german-skipgram-mincount-30-ctx-10-dims-300.fifu | 0.2     | 50       |50   |  True   | 5.40802  | 0.23619  |
| german-skipgram-mincount-30-ctx-10-dims-300.fifu | 0.2     | 100    |50 |  True | 4.82531   | 0.26505  |
| german-skipgram-mincount-30-ctx-10-dims-300.fifu | 0.2     | 200     |50| True |  4.76589   | 0.25945  |
| german-skipgram-mincount-30-ctx-10-dims-300.fifu | 0.2     | 300    |50| True|  5.00780  | 0.25416  |
| german-skipgram-mincount-30-ctx-10-dims-300.fifu | 0.2     | 400    |50|True |   6.29510   | 0.27356 |
| german-skipgram-mincount-30-ctx-10-dims-300.fifu | 0.2     | 500    |50| True |  5.43779  | 0.28533  |
| german-skipgram-mincount-30-ctx-10-dims-300.fifu | 0.2     | 1000    |50 |  True  | 3.86856   | 0.26693  |
| german-skipgram-mincount-30-ctx-10-dims-300.fifu | 0.2     | 2600    |50| True |  4.21966  | 0.28730  |
| german-skipgram-mincount-30-ctx-10-dims-300.fifu | 0.2     | 7400   |50| True | 5.13136  |0.27413   |

## tune dropout

| embeddings                                             | dropout | hidden size | transformations |add_single_word| valid loss | valid f1 |
|--------------------------------------------------------|---------|---------|-------------|-----------------|------------|----------|
| german-skipgram-mincount-30-ctx-10-dims-300.fifu | 0.0     | 7400 |  50   |  True  |  4.82827  | 0.27995  |
| german-skipgram-mincount-30-ctx-10-dims-300.fifu | 0.2     |      7400 |  50     | True | 5.50913   | 0.28131  |
| german-skipgram-mincount-30-ctx-10-dims-300.fifu | 0.4     |   7400 |  50       | True| 4.10765   | 0.25560 |
| german-skipgram-mincount-30-ctx-10-dims-300.fifu| 0.6     |   7400 |  50       | True | 4.19977   |  0.25102 |
| german-skipgram-mincount-30-ctx-10-dims-300.fifu | 0.8     |   7400 |  50     | True |  4.18107  | 0.26452  |


