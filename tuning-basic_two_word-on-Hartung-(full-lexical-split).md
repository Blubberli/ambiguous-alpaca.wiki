## Tune hidden dim of forward layer
| embeddings                                             | dropout | hidden size | valid loss | valid f1 |
|--------------------------------------------------------|---------|-------------|------------|----------|
| english-skipgram-mincount-50-ctx-10-ns-5-dims-300.fifu | 0.2     | 50          | 4.37551   | 0.12094  |
| english-skipgram-mincount-50-ctx-10-ns-5-dims-300.fifu | 0.2     | 100         | 4.33156   | 0.19390  |
| english-skipgram-mincount-50-ctx-10-ns-5-dims-300.fifu | 0.2     | 200         | 4.06559    | 0.22296  |
| english-skipgram-mincount-50-ctx-10-ns-5-dims-300.fifu | 0.2     | 300         | 3.95922    | 0.26595  |
| english-skipgram-mincount-50-ctx-10-ns-5-dims-300.fifu | 0.2     | 400         | 3.80856   | 0.27668 |
| english-skipgram-mincount-50-ctx-10-ns-5-dims-300.fifu | 0.2     | 500         | 3.85571    | 0.24020  |

## Tune dropout 
| embeddings                                             | dropout | hidden size | valid loss | valid f1 |
|--------------------------------------------------------|---------|-------------|------------|----------|
| english-skipgram-mincount-50-ctx-10-ns-5-dims-300.fifu | 0.0     | 400         | 3.74972   | 0.25473  |
| english-skipgram-mincount-50-ctx-10-ns-5-dims-300.fifu | 0.2     | 400         | 3.88849    | 0.27764  |
| english-skipgram-mincount-50-ctx-10-ns-5-dims-300.fifu | 0.4     | 400         | 3.88367    | 0.24902  |
| english-skipgram-mincount-50-ctx-10-ns-5-dims-300.fifu | 0.6     | 400         | 4.01987    | 0.24786  |
| english-skipgram-mincount-50-ctx-10-ns-5-dims-300.fifu | 0.8     | 400         | 4.40615   | 0.15257  |