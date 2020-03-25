## compound relation as supporting task 
(train transweigh model on predicting compound relations, load saved, best model and predict adjective noun relations)
- pretrain on fine-grained data, best parameters from last week's experiments: Hidden layer size: 2600, dropout: 0.8, transformation number: 30, add_single_words = True
- dataset: Hartung (train on Tratz)
- embeddings: TACL embeddings 
- try out: different transformation numbers, with add_single_words or without 

| embeddings                                             | dropout | hidden size | transformations |add_single_words| valid loss | valid f1 |
|--------------------------------------------------------|---------|-------------|-----------------|------------|------------|----------|
| encow-sample-compounds.fifu| 0.2     | 7400        |10            |   false  | 6.04320  | 0.02955 |
|  encow-sample-compounds.fifu| 0.2     | 7400         |50            |  false   |  8.05380  |0.06910 |
| encow-sample-compounds.fifu| 0.2     | 7400         |100            |   false    |  5.46265 |  0.03450|
| encow-sample-compounds.fifu| 0.2     | 7400        |10            |   true  |  3.56010   |  0.34299|
|  encow-sample-compounds.fifu| 0.2     | 7400         |50            |  true   |  3.49994  |0.33206 |
|  encow-sample-compounds.fifu| 0.2     | 7400         |100            |   true    | 3.52836  | 0.34310 |