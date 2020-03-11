## Tune transformations
validation_metric: f1 

| embeddings                                             | dropout | hidden size | transformations | valid loss | valid f1 |
|--------------------------------------------------------|---------|-------------|-----------------|------------|----------|
| english-skipgram-mincount-50-ctx-10-ns-5-dims-300.fifu | 0.4     | 100         | 5               | 7.69243    | 0.10264  |
| english-skipgram-mincount-50-ctx-10-ns-5-dims-300.fifu | 0.4     | 100         | 10              | 6.83061    | 0.07890  |
| english-skipgram-mincount-50-ctx-10-ns-5-dims-300.fifu | 0.4     | 100         | 30              |  5.46486   | 0.02123  |
| english-skipgram-mincount-50-ctx-10-ns-5-dims-300.fifu | 0.4     | 100         | 50              | 5.52357| 0.00048 |
| english-skipgram-mincount-50-ctx-10-ns-5-dims-300.fifu | 0.4     | 100         | 100             |  5.83457 |  0.05338 |
| english-skipgram-mincount-50-ctx-10-ns-5-dims-300.fifu | 0.4     | 100         | 200             | 6.33264   | 0.09097 |
