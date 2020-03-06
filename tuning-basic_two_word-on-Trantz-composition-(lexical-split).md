## Tune hidden dim of forward layer
| embeddings                                             | dropout | hidden size | valid loss | valid f1 |
|--------------------------------------------------------|---------|-------------|------------|----------|
| english-skipgram-mincount-50-ctx-10-ns-5-dims-300.fifu | 0.2     | 50          | 1.95301    | 0.51369  |
| english-skipgram-mincount-50-ctx-10-ns-5-dims-300.fifu | 0.2     | 100         | 1.93742    | 0.51023  |
| english-skipgram-mincount-50-ctx-10-ns-5-dims-300.fifu | 0.2     | 200         | 1.95331    | 0.50786  |
| english-skipgram-mincount-50-ctx-10-ns-5-dims-300.fifu | 0.2     | 300         | 1.94213    | 0.51247  |
| english-skipgram-mincount-50-ctx-10-ns-5-dims-300.fifu | 0.2     | 400         | 1.95369    | 0.50717  |
| english-skipgram-mincount-50-ctx-10-ns-5-dims-300.fifu | 0.2     | 500         | 1.96408    | 0.51151  |

## Tune dropout 
| embeddings                                             | dropout | hidden size | valid loss | valid f1 |
|--------------------------------------------------------|---------|-------------|------------|----------|
| english-skipgram-mincount-50-ctx-10-ns-5-dims-300.fifu | 0.0     | 100         | 1.95845    | 0.51974  |
| english-skipgram-mincount-50-ctx-10-ns-5-dims-300.fifu | 0.2     | 100         | 1.92413    | 0.52189  |
| english-skipgram-mincount-50-ctx-10-ns-5-dims-300.fifu | 0.4     | 100         | 1.90487    | 0.51692  |
| english-skipgram-mincount-50-ctx-10-ns-5-dims-300.fifu | 0.6     | 100         | 1.91482    | 0.51687  |
| english-skipgram-mincount-50-ctx-10-ns-5-dims-300.fifu | 0.8     | 100         | 1.96177    | 0.47204  |