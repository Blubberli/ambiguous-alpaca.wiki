## Tune transformations

| embeddings                                             | dropout | hidden size | transformations | valid loss | valid f1 |
|--------------------------------------------------------|---------|-------------|-----------------|------------|----------|
| english-skipgram-mincount-50-ctx-10-ns-5-dims-300.fifu | 0.4     | 100         | 5               | 5.24649    | 0.44850  |
| english-skipgram-mincount-50-ctx-10-ns-5-dims-300.fifu | 0.4     | 100         | 10              | 4.03903    | 0.43949  |
| english-skipgram-mincount-50-ctx-10-ns-5-dims-300.fifu | 0.4     | 100         | 30              | 4.02778    | 0.43901  |
| english-skipgram-mincount-50-ctx-10-ns-5-dims-300.fifu | 0.4     | 100         | 50              | 3.37517    | 0.45551  |
| english-skipgram-mincount-50-ctx-10-ns-5-dims-300.fifu | 0.4     | 100         | 100             | 3.54122,   | 0.41206  |
| english-skipgram-mincount-50-ctx-10-ns-5-dims-300.fifu | 0.4     | 100         | 200             | 3.37973,   | 0.42273  |

## tune hidden size

| embeddings                                             | dropout | hidden size | transformations | valid loss | valid f1 |
|--------------------------------------------------------|---------|-------------|-----------------|------------|----------|
| english-skipgram-mincount-50-ctx-10-ns-5-dims-300.fifu | 0.4     | 50          | 50              | 3.70067    | 0.41174  |
| english-skipgram-mincount-50-ctx-10-ns-5-dims-300.fifu | 0.4     | 100         | 50              | 3.37517    | 0.45551  |
| english-skipgram-mincount-50-ctx-10-ns-5-dims-300.fifu | 0.4     | 200         | 50              | 4.52751    | 0.45068  |
| english-skipgram-mincount-50-ctx-10-ns-5-dims-300.fifu | 0.4     | 300         | 50              | 2.75496    | 0.43582  |
| english-skipgram-mincount-50-ctx-10-ns-5-dims-300.fifu | 0.4     | 400         | 50              | 4.40143    | 0.46266  |
| english-skipgram-mincount-50-ctx-10-ns-5-dims-300.fifu | 0.4     | 500         | 50              | 3.29067    | 0.44763  |

## tune dropout

| embeddings                                             | dropout | hidden size | transformations | valid loss | valid f1 |
|--------------------------------------------------------|---------|-------------|-----------------|------------|----------|
| english-skipgram-mincount-50-ctx-10-ns-5-dims-300.fifu | 0.0     | 400         | 50              | 4.79867    | 0.46494  |
| english-skipgram-mincount-50-ctx-10-ns-5-dims-300.fifu | 0.2     | 400         | 50              | 4.29853    | 0.44613  |
| english-skipgram-mincount-50-ctx-10-ns-5-dims-300.fifu | 0.4     | 400         | 50              | 3.65899    | 0.43952  |
| english-skipgram-mincount-50-ctx-10-ns-5-dims-300.fifu | 0.6     | 400         | 50              | 2.55980    | 0.44315  |
| english-skipgram-mincount-50-ctx-10-ns-5-dims-300.fifu | 0.8     | 400         | 50              | 2.89109    | 0.45265  |