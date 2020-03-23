## coarse grained as supportingg task
(train transweigh model on predicting coarse grained relations, load saved, best model and predict fine-grained relations)
dataset: Tratz (coarse- and fine-grained)
embeddings: TACL embeddings 
try out: different transformation numbers, with add_single_words or without 

| embeddings                                             | dropout | hidden size | transformations |add_single_words| valid loss | valid f1 |
|--------------------------------------------------------|---------|-------------|-----------------|------------|------------|----------|
| encow-adj-n.fifu| 0.2     | 7400        |10            |   false  |     |  |
|  encow-adj-n.fifu| 0.2     | 7400         |50            |  false   |    | |
|  encow-adj-n.fifu| 0.2     | 7400         |100            |   false    |   |  |
| encow-adj-n.fifu| 0.2     | 7400        |10            |   true  |     |  |
|  encow-adj-n.fifu| 0.2     | 7400         |50            |  true   |    | |
|  encow-adj-n.fifu| 0.2     | 7400         |100            |   true    |   |  |