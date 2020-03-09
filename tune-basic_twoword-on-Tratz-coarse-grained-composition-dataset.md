## tune hidden dim

| embeddings                                             | dropout | hidden size | valid loss | valid f1 |
|--------------------------------------------------------|---------|-------------|------------|----------|
| english-skipgram-mincount-50-ctx-10-ns-5-dims-300.fifu | 0.2     | 50          | 1.83008    | 0.48205  |
| english-skipgram-mincount-50-ctx-10-ns-5-dims-300.fifu | 0.2     | 100         | 1.76047    | 0.49909  |
| english-skipgram-mincount-50-ctx-10-ns-5-dims-300.fifu | 0.2     | 200         | 1.80753    | 0.47796  |
| english-skipgram-mincount-50-ctx-10-ns-5-dims-300.fifu | 0.2     | 300         | 1.79189    | 0.49623  |
| english-skipgram-mincount-50-ctx-10-ns-5-dims-300.fifu | 0.2     | 400         | 1.97650    | 0.48459  |
| english-skipgram-mincount-50-ctx-10-ns-5-dims-300.fifu | 0.2     | 500         | 1.89607    | 0.49375  |

## tune dropout

| embeddings                                             | dropout | hidden size | valid loss | valid f1 |
|--------------------------------------------------------|---------|-------------|------------|----------|
| english-skipgram-mincount-50-ctx-10-ns-5-dims-300.fifu | 0.0     | 100         | 1.78721    | 0.49775  |
| english-skipgram-mincount-50-ctx-10-ns-5-dims-300.fifu | 0.2     | 100         | 1.85526    | 0.48536  |
| english-skipgram-mincount-50-ctx-10-ns-5-dims-300.fifu | 0.4     | 100         | 1.81584    | 0.46738  |
| english-skipgram-mincount-50-ctx-10-ns-5-dims-300.fifu | 0.6     | 100         | 1.95512    | 0.45628  |
| english-skipgram-mincount-50-ctx-10-ns-5-dims-300.fifu | 0.8     | 100         | 1.97155    | 0.41528  |