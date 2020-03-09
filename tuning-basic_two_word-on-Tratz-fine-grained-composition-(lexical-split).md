## Tune hidden dim of forward layer
| embeddings                                             | dropout | hidden size | valid loss | valid f1 |
|--------------------------------------------------------|---------|-------------|------------|----------|
| english-skipgram-mincount-50-ctx-10-ns-5-dims-300.fifu | 0.2     | 50          | 2.13371    | 0.47803  |
| english-skipgram-mincount-50-ctx-10-ns-5-dims-300.fifu | 0.2     | 100         | 2.05754    | 0.49379  |
| english-skipgram-mincount-50-ctx-10-ns-5-dims-300.fifu | 0.2     | 200         | 2.03797    | 0.50535  |
| english-skipgram-mincount-50-ctx-10-ns-5-dims-300.fifu | 0.2     | 300         | 2.09316    | 0.51906  |
| english-skipgram-mincount-50-ctx-10-ns-5-dims-300.fifu | 0.2     | 400         | 2.09439    | 0.51740  |
| english-skipgram-mincount-50-ctx-10-ns-5-dims-300.fifu | 0.2     | 500         | 2.00624    | 0.51042  |

## Tune dropout 
| embeddings                                             | dropout | hidden size | valid loss | valid f1 |
|--------------------------------------------------------|---------|-------------|------------|----------|
| english-skipgram-mincount-50-ctx-10-ns-5-dims-300.fifu | 0.0     | 300         | 1.95296    | 0.52277  |
| english-skipgram-mincount-50-ctx-10-ns-5-dims-300.fifu | 0.2     | 300         | 2.03541    | 0.51626  |
| english-skipgram-mincount-50-ctx-10-ns-5-dims-300.fifu | 0.4     | 300         | 2.08269    | 0.49932  |
| english-skipgram-mincount-50-ctx-10-ns-5-dims-300.fifu | 0.6     | 300         | 2.10143    | 0.48719  |
| english-skipgram-mincount-50-ctx-10-ns-5-dims-300.fifu | 0.8     | 300         | 2.27331    | 0.47992  |