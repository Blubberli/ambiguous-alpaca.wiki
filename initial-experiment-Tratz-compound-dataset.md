## fine-grained
| embeddings                  | model type | dropout | hidden size | transformations | valid loss | valid f1 |
|-----------------------------|------------|---------|-------------|-----------------|------------|----------|
| encow-sample-compounds.fifu | pretrain comp - classify with additional input          | 0.8     | 7400         |   50              | 2.04062    | 0.54670  |
| encow-sample-compounds.fifu | transweigh with additional input           | 0.8     | 400         |50                 | 2.14629    | 0.49854  |
| encow-sample-compounds.fifu | transweigh with additional input           | 0.8     | 7400         | 50                | 2.04504    | 0.56112  |
| encow-sample-compounds.fifu | basic twoword          | 0.6     | 7400         |     --            | 1.82306    | 0.55775  |
| encow-sample-compounds.fifu |   basic twoword         | 0.0     | 300         |        --         | 1.79743,    | 0.56963  |

## coarse-grained
| embeddings                  | model type | dropout | hidden size | transformations | valid loss | valid f1 |
|-----------------------------|------------|---------|-------------|-----------------|------------|----------|
| encow-sample-compounds.fifu | pretrain comp - classify with additional input          | 0.8     | 2600         |   50              | 2.35747,    | 0.58138  |