## coarse grained as supportingg task
(train transweigh model on predicting coarse grained relations (0.8, 2600, 30), load saved, best model and predict fine-grained relations)
dataset: Tratz (coarse- and fine-grained)
embeddings: TACL embeddings 
try out: different transformation numbers, with add_single_words or without 

| embeddings                                             | dropout | hidden size | transformations |add_single_words| valid loss | valid f1 |
|--------------------------------------------------------|---------|-------------|-----------------|------------|------------|----------|
| encow-sample-compounds.fifu| 0.2     | 7400        |10            |   false  |     |  |
|  encow-sample-compounds.fifu| 0.2     | 7400         |50            |  false   |    | |
|  encow-sample-compounds.fifu| 0.2     | 7400         |100            |   false    |   |  |
| encow-sample-compounds.fifu| 0.2     | 7400        |10            |   true  |     |  |
|  encow-sample-compounds.fifu| 0.2     | 7400         |50            |  true   |    | |
|  encow-sample-compounds.fifu| 0.2     | 7400         |100            |   true    |   |  |