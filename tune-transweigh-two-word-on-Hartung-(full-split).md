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



## tune hidden size

| embeddings                                             | dropout | hidden size | transformations | valid loss | valid f1 |
|--------------------------------------------------------|---------|-------------|-----------------|------------|----------|
| english-skipgram-mincount-50-ctx-10-ns-5-dims-300.fifu | 0.4     | 50          | 5              |   5.51373  |0.00126   |
| english-skipgram-mincount-50-ctx-10-ns-5-dims-300.fifu | 0.4     | 100         | 5              |  5.50336   | 0.00794 |
| english-skipgram-mincount-50-ctx-10-ns-5-dims-300.fifu | 0.4     | 200         | 5              |    6.53812 |  0.08829 |
| english-skipgram-mincount-50-ctx-10-ns-5-dims-300.fifu | 0.4     | 300         | 5              |  5.49434  |  0.04380 |
| english-skipgram-mincount-50-ctx-10-ns-5-dims-300.fifu | 0.4     | 400         | 5              |   5.43339 |  0.00043 |
| english-skipgram-mincount-50-ctx-10-ns-5-dims-300.fifu | 0.4     | 500         | 5              |   7.77960  |  0.07266 |


## tune dropout

| embeddings                                             | dropout | hidden size | transformations | valid loss | valid f1 |
|--------------------------------------------------------|---------|-------------|-----------------|------------|----------|
| english-skipgram-mincount-50-ctx-10-ns-5-dims-300.fifu | 0.0     | 200         | 5              |  6.64565   | 0.10965 |
| english-skipgram-mincount-50-ctx-10-ns-5-dims-300.fifu | 0.2     | 200         | 5              | 7.33946   |   0.06652|
| english-skipgram-mincount-50-ctx-10-ns-5-dims-300.fifu | 0.4     | 200         | 5              |  6.06013  |  0.08059|
| english-skipgram-mincount-50-ctx-10-ns-5-dims-300.fifu | 0.6     | 200         | 5              |  5.46203   | 0.00057  |
| english-skipgram-mincount-50-ctx-10-ns-5-dims-300.fifu | 0.8     | 200         | 5              |  5.44534  | 0.00703 |