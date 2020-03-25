german-skipgram-mincount-30-ctx-10-dims-300.fifu are slightly better than the other embeddings 

## Tune transformations

| embeddings                                             | dropout | hidden size | transformations |add_single_word| valid loss | valid f1 |
|--------------------------------------------------------|---------|-------------|-----------------|-----------------|------------|----------|
| german-skipgram-mincount-30-ctx-10-dims-300.fifu | 0.2     | 100         | 5               |  true  | 4.40621   |0.31852 |
| german-skipgram-mincount-30-ctx-10-dims-300.fifu | 0.2     | 100         | 10              |  true  |   2.98766 | 0.31529|
| german-skipgram-mincount-30-ctx-10-dims-300.fifu | 0.2     | 100         | 30              |  true  |3.82387 |0.31008 |
| german-skipgram-mincount-30-ctx-10-dims-300.fifu | 0.2     | 100         | 50              |  true  |  3.80555  | 0.20641 |
| german-skipgram-mincount-30-ctx-10-dims-300.fifu | 0.2     | 100         | 100             |  true  | 3.39730  | 0.27906 |
| german-skipgram-mincount-30-ctx-10-dims-300.fifu | 0.2     | 100         | 200             |  true  |   3.76180 | 0.27393  |

## tune hidden size

| embeddings                                             | dropout | hidden size | transformations |add_single_word| valid loss | valid f1 |
|--------------------------------------------------------|---------|---------|-------------|-----------------|------------|----------|
| german-skipgram-mincount-30-ctx-10-dims-300.fifu | 0.2     | 50          |    true  | 100   |  3.28699  | 0.17956  |
| german-skipgram-mincount-30-ctx-10-dims-300.fifu | 0.2     | 100         |  true  | 100 |  3.50854  |  0.28656 |
| german-skipgram-mincount-30-ctx-10-dims-300.fifu | 0.2     | 200         |   true  | 100   |  3.37371  | 0.38749  |
| german-skipgram-mincount-30-ctx-10-dims-300.fifu | 0.2     | 300         |    true   | 100  |  4.46355 |  0.35625 |
| german-skipgram-mincount-30-ctx-10-dims-300.fifu | 0.2     | 400         | true   | 100   | 3.37310  | 0.34429 |
| german-skipgram-mincount-30-ctx-10-dims-300.fifu | 0.2     | 500         | true  | 100    | 3.12128 |  0.36603 |
| german-skipgram-mincount-30-ctx-10-dims-300.fifu | 0.2     | 1000         | true | 100   |  2.99343  |  0.33335 |
| german-skipgram-mincount-30-ctx-10-dims-300.fifu | 0.2     | 2600         |  true   | 100   |3.04692  |  0.27301 |
| german-skipgram-mincount-30-ctx-10-dims-300.fifu | 0.2     | 7400        |  true  | 100    |  4.25328 | 0.34307  |

## tune dropout

| embeddings                                             | dropout | hidden size | transformations |add_single_word| valid loss | valid f1 |
|--------------------------------------------------------|---------|---------|-------------|-----------------|------------|----------|
| german-skipgram-mincount-30-ctx-10-dims-300.fifu | 0.0     |  true  |               |    |    |   |
| german-skipgram-mincount-30-ctx-10-dims-300.fifu | 0.2     | true  |               |     |    |   |
| german-skipgram-mincount-30-ctx-10-dims-300.fifu | 0.4     |          |               |    |    |  |
| german-skipgram-mincount-30-ctx-10-dims-300.fifu| 0.6     |          |               |    |    |   |
| german-skipgram-mincount-30-ctx-10-dims-300.fifu | 0.8     |          |               |     |    |   |

# add single word: TRUE/FALSE
