## basic two word classifier 
| dataset                                           | dropout | hidden size | transformations | valid loss | valid f1 |
|--------------------------------------------------------|-------------|-------------|-----------------|------------|----------|
| encow-adj-n.fifu | 0.0     | 7400       | n/a              |  3.51692,   |  0.34545  |
| encow-adj-n.fifu | 0.2     | 7400       | n/a              |  3.51841   |  0.36587 |
| encow-adj-n.fifu | 0.4     | 7400       | n/a              |   3.51108  |  0.34139 |
| encow-adj-n.fifu | 0.6     | 7400       | n/a              |  3.63000   |  0.33900 |
| encow-adj-n.fifu | 0.8     | 7400       | n/a              | 3.63506    |  0.24918 |
| english-skipgram-mincount-50-ctx-10-ns-5-dims-300.fifu| 0.0     | 7400       | n/a              |   3.52433  | 0.32842  |
| english-skipgram-mincount-50-ctx-10-ns-5-dims-300.fifu | 0.2     | 7400       | n/a              |  3.58572   |   0.30592 |
| english-skipgram-mincount-50-ctx-10-ns-5-dims-300.fifu | 0.4     | 7400       | n/a              |    3.55527 |  0.31574 |
| english-skipgram-mincount-50-ctx-10-ns-5-dims-300.fifu | 0.6     | 7400       | n/a              |   3.62956  | 0.30546  |
| english-skipgram-mincount-50-ctx-10-ns-5-dims-300.fifu | 0.8     | 7400       | n/a              |   4.02542  | 0.23009  |


## transweigh with adding single embedding, early stopping on f1 
| dataset                                             | dropout | hidden size | transformations | valid loss | valid f1 |
|--------------------------------------------------------|-------------|-------------|-----------------|------------|----------|
| encow-adj-n.fifu | 0.2     | 7400       | 5              |  3.56250  |  0.34534 |
| encow-adj-n.fifu | 0.2     | 7400       | 10              |  3.53833  | 0.36135  |
| encow-adj-n.fifu | 0.2     | 7400       | 30              |  3.55231  |  0.34666 |
| encow-adj-n.fifu | 0.2     | 7400       | 50              |  3.45089   |  0.33998  |
| encow-adj-n.fifu | 0.2     | 7400       | 100              |   3.56065  | 0.34108  |
| encow-adj-n.fifu | 0.2     | 7400       | 200              |   3.54569  |  0.33324  |
| english-skipgram-mincount-50-ctx-10-ns-5-dims-300.fifu | 0.2     | 7400       | 5              | 3.59661    | 0.30735  |
| english-skipgram-mincount-50-ctx-10-ns-5-dims-300.fifu | 0.2     | 7400       | 10              |    3.67136 | 0.29670  |
| english-skipgram-mincount-50-ctx-10-ns-5-dims-300.fifu | 0.2     | 7400       | 30              | 3.61992    |  0.30695 |
| english-skipgram-mincount-50-ctx-10-ns-5-dims-300.fifu | 0.2     | 7400       | 50              |  3.59276   |  0.28797 |
| english-skipgram-mincount-50-ctx-10-ns-5-dims-300.fifu | 0.2     | 7400       | 100              |  3.55957   |  0.29647 |
| english-skipgram-mincount-50-ctx-10-ns-5-dims-300.fifu | 0.2     | 7400       | 200              |   3.68380  | 0.30984  |


