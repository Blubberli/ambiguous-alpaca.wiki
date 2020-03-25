## Tune transformations

| embeddings                                             | dropout | hidden size | transformations |add_single_word| valid loss | valid f1 |
|--------------------------------------------------------|---------|-------------|-----------------|-----------------|------------|----------|
| german-skipgram-mincount-30-ctx-10-dims-300.fifu | 0.2     | 100         | 5               |    |    | |
| german-skipgram-mincount-30-ctx-10-dims-300.fifu | 0.2     | 100         | 10              |    |    | |
| german-skipgram-mincount-30-ctx-10-dims-300.fifu | 0.2     | 100         | 30              |    |    | |
| german-skipgram-mincount-30-ctx-10-dims-300.fifu | 0.2     | 100         | 50              |    |    |  |
| german-skipgram-mincount-30-ctx-10-dims-300.fifu | 0.2     | 100         | 100             |    |   |  |
| german-skipgram-mincount-30-ctx-10-dims-300.fifu | 0.2     | 100         | 200             |    |    |  |

## tune hidden size

| embeddings                                             | dropout | hidden size | transformations add_single_word||add_single_word|  valid loss | valid f1 |
|--------------------------------------------------------|---------|-------------|-----------------|------------|----------|
| german-skipgram-mincount-30-ctx-10-dims-300.fifu | 0.2     | 50          |               |    |    |   |
| german-skipgram-mincount-30-ctx-10-dims-300.fifu | 0.2     | 100         |              |     |    |   |
| german-skipgram-mincount-30-ctx-10-dims-300.fifu | 0.2     | 200         |               |     |    |   |
| german-skipgram-mincount-30-ctx-10-dims-300.fifu | 0.2     | 300         |               |    |    |   |
| german-skipgram-mincount-30-ctx-10-dims-300.fifu | 0.2     | 400         |               |     |    |  |
| german-skipgram-mincount-30-ctx-10-dims-300.fifu | 0.2     | 500         |               |    |    |   |
| german-skipgram-mincount-30-ctx-10-dims-300.fifu | 0.2     | 1000         |               |    |    |   |
| german-skipgram-mincount-30-ctx-10-dims-300.fifu | 0.2     | 2600         |               |    |    |   |
| german-skipgram-mincount-30-ctx-10-dims-300.fifu | 0.2     | 7400        |               |    |    |   |

## tune dropout

| embeddings                                             | dropout | hidden size | transformations add_single_word||add_single_word|  valid loss | valid f1 |
|--------------------------------------------------------|---------|-------------|-----------------|------------|----------|
| german-skipgram-mincount-30-ctx-10-dims-300.fifu | 0.0     |          |               |    |    |   |
| german-skipgram-mincount-30-ctx-10-dims-300.fifu | 0.2     |          |               |     |    |   |
| german-skipgram-mincount-30-ctx-10-dims-300.fifu | 0.4     |          |               |    |    |  |
| german-skipgram-mincount-30-ctx-10-dims-300.fifu| 0.6     |          |               |    |    |   |
| german-skipgram-mincount-30-ctx-10-dims-300.fifu | 0.8     |          |               |     |    |   |

# add single word: TRUE/FALSE
