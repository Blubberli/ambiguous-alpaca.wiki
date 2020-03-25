## coarse grained as supportingg task
(train transweigh model on predicting coarse grained relations (0.8, 2600, 30), load saved, best model and predict fine-grained relations)
dataset: Tratz (coarse- and fine-grained)
embeddings: TACL embeddings 
try out: different transformation numbers, with add_single_words or without 

| embeddings                                             | dropout | hidden size | transformations |add_single_words| valid loss | valid f1 |
|--------------------------------------------------------|---------|-------------|-----------------|------------|------------|----------|
| encow-sample-compounds.fifu| 0.8     | 7400        |10            |   false  |  2.53920   | 0.53285 |
|  encow-sample-compounds.fifu| 0.8     | 7400         |50            |  false   |  2.14710  | 0.52477|
|  encow-sample-compounds.fifu|0.8     | 7400         |100            |   false    | 2.99516,  | 0.52712 |
| encow-sample-compounds.fifu| 0.8     | 7400        |10            |   true  |  2.01410   | 0.54939 |
|  encow-sample-compounds.fifu| 0.8      | 7400         |50            |  true   | 1.93055   | 0.55431|
|  encow-sample-compounds.fifu| 0.8      | 7400         |100            |   true    | 2.01110  | 0.55538 |