## compound relation as supporting task 
(train transweigh model on predicting compound relations, load saved, best model and predict adjective noun relations)
- pretrain on coarse-grained data (also on fine-grained?), best parameters from last week's experiments: Hidden layer size: 2600, dropout: 0.8, transformation number: 30, add_single_words = True
- dataset: Hartung (train on Tratz)
- embeddings: TACL embeddings 
- try out: different transformation numbers, with add_single_words or without 

| embeddings                                             | dropout | hidden size | transformations |add_single_words| valid loss | valid f1 |
|--------------------------------------------------------|---------|-------------|-----------------|------------|------------|----------|
| encow-adj-n.fifu| 0.2     | 7400        |10            |   false  |     |  |
|  encow-adj-n.fifu| 0.2     | 7400         |50            |  false   |    | |
|  encow-adj-n.fifu| 0.2     | 7400         |100            |   false    |   |  |
| encow-adj-n.fifu| 0.2     | 7400        |10            |   true  |     |  |
|  encow-adj-n.fifu| 0.2     | 7400         |50            |  true   |    | |
|  encow-adj-n.fifu| 0.2     | 7400         |100            |   true    |   |  |