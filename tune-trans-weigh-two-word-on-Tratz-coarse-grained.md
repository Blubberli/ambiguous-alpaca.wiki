## Tune transformations

| embeddings                                             | dropout | hidden size | transformations | valid loss | valid f1 |
|--------------------------------------------------------|---------|-------------|-----------------|------------|----------|
| english-skipgram-mincount-50-ctx-10-ns-5-dims-300.fifu | 0.4     | 100         | 5               | 2.67102    | 0.46641  |
| english-skipgram-mincount-50-ctx-10-ns-5-dims-300.fifu | 0.4     | 100         | 10              | 3.83596    | 0.46713  |
| english-skipgram-mincount-50-ctx-10-ns-5-dims-300.fifu | 0.4     | 100         | 30              | 3.94078    | 0.48048  |
| english-skipgram-mincount-50-ctx-10-ns-5-dims-300.fifu | 0.4     | 100         | 50              | 3.05246    | 0.47374  |
| english-skipgram-mincount-50-ctx-10-ns-5-dims-300.fifu | 0.4     | 100         | 100             | 3.22152,   | 0.46724  |
| english-skipgram-mincount-50-ctx-10-ns-5-dims-300.fifu | 0.4     | 100         | 200             | 2.97251,   | 0.44557  |

## tune hidden size

| embeddings                                             | dropout | hidden size | transformations | valid loss | valid f1 |
|--------------------------------------------------------|---------|-------------|-----------------|------------|----------|
| english-skipgram-mincount-50-ctx-10-ns-5-dims-300.fifu | 0.4     | 50          | 30              | 3.86597    | 0.45852  |
| english-skipgram-mincount-50-ctx-10-ns-5-dims-300.fifu | 0.4     | 100         | 30              | 4.41419    | 0.46622  |
| english-skipgram-mincount-50-ctx-10-ns-5-dims-300.fifu | 0.4     | 200         | 30              | 2.72223    | 0.46212  |
| english-skipgram-mincount-50-ctx-10-ns-5-dims-300.fifu | 0.4     | 300         | 30              | 3.21763    | 0.49610  |
| english-skipgram-mincount-50-ctx-10-ns-5-dims-300.fifu | 0.4     | 400         | 30              | 2.92791    | 0.48171  |
| english-skipgram-mincount-50-ctx-10-ns-5-dims-300.fifu | 0.4     | 500         | 30              | 3.72250    | 0.48462  |

## tune dropout

| embeddings                                             | dropout | hidden size | transformations | valid loss | valid f1 |
|--------------------------------------------------------|---------|-------------|-----------------|------------|----------|
| english-skipgram-mincount-50-ctx-10-ns-5-dims-300.fifu | 0.0     | 300         | 30              | 3.57359    | 0.48697  |
| english-skipgram-mincount-50-ctx-10-ns-5-dims-300.fifu | 0.2     | 300         | 30              | 3.03766    | 0.48315  |
| english-skipgram-mincount-50-ctx-10-ns-5-dims-300.fifu | 0.4     | 300         | 30              | 3.36788    | 0.46665  |
| english-skipgram-mincount-50-ctx-10-ns-5-dims-300.fifu | 0.6     | 300         | 30              | 2.92358    | 0.48170  |
| english-skipgram-mincount-50-ctx-10-ns-5-dims-300.fifu | 0.8     | 300         | 30              | 2.98739    | 0.46167  |