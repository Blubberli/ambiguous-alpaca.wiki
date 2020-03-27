## Tune transformations

| embeddings                                             | dropout | hidden size | transformations |add_single_word| valid loss | valid f1 |
|--------------------------------------------------------|---------|-------------|-----------------|-----------------|------------|----------|
| german-skipgram-mincount-30-ctx-10-dims-300.fifu | 0.2     | 100         | 5               | True   |  ||
| german-skipgram-mincount-30-ctx-10-dims-300.fifu | 0.2     | 100         | 10              |  True  |  | |
| german-skipgram-mincount-30-ctx-10-dims-300.fifu | 0.2     | 100         | 30              | True   |  | |
| german-skipgram-mincount-30-ctx-10-dims-300.fifu | 0.2     | 100         | 50              | True   |    ||
| german-skipgram-mincount-30-ctx-10-dims-300.fifu | 0.2     | 100         | 100             |  True  | |  |
| german-skipgram-mincount-30-ctx-10-dims-300.fifu | 0.2     | 100         | 200             | True   | | |

## tune hidden size

| embeddings                                             | dropout | hidden size | transformations |add_single_word| valid loss | valid f1 |
|--------------------------------------------------------|---------|---------|-------------|-----------------|------------|----------|
| german-skipgram-mincount-30-ctx-10-dims-300.fifu | 0.2     | 50       |50   |  True   |  |  |
| german-skipgram-mincount-30-ctx-10-dims-300.fifu | 0.2     | 100    |50 |  True |   |  |
| german-skipgram-mincount-30-ctx-10-dims-300.fifu | 0.2     | 200     |50| True |     |   |
| german-skipgram-mincount-30-ctx-10-dims-300.fifu | 0.2     | 300    |50| True|   |   |
| german-skipgram-mincount-30-ctx-10-dims-300.fifu | 0.2     | 400    |50|True |     |  |
| german-skipgram-mincount-30-ctx-10-dims-300.fifu | 0.2     | 500    |50| True |   |  |
| german-skipgram-mincount-30-ctx-10-dims-300.fifu | 0.2     | 1000    |50 |  True  |   |  |
| german-skipgram-mincount-30-ctx-10-dims-300.fifu | 0.2     | 2600    |50| True |   |  |
| german-skipgram-mincount-30-ctx-10-dims-300.fifu | 0.2     | 7400   |50| True |  |  |

## tune dropout

| embeddings                                             | dropout | hidden size | transformations |add_single_word| valid loss | valid f1 |
|--------------------------------------------------------|---------|---------|-------------|-----------------|------------|----------|
| german-skipgram-mincount-30-ctx-10-dims-300.fifu | 0.0     | 7400 |  50   |  True  |   |  |
| german-skipgram-mincount-30-ctx-10-dims-300.fifu | 0.2     |      7400 |  50     | True |  |  |
| german-skipgram-mincount-30-ctx-10-dims-300.fifu | 0.4     |   7400 |  50       | True| |  |
| german-skipgram-mincount-30-ctx-10-dims-300.fifu| 0.6     |   7400 |  50       | True |   |   |
| german-skipgram-mincount-30-ctx-10-dims-300.fifu | 0.8     |   7400 |  50     | True |    |  |


