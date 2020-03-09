## fine-grained
| embeddings                  | model type | dropout | hidden size | transformations | valid loss | valid f1 |
|-----------------------------|------------|---------|-------------|-----------------|------------|----------|
| encow-sample-compounds.fifu | pretrain comp - classify with additional input          | 0.8     | 7400         |   50              | 2.04062    | 0.54670  |
| encow-sample-compounds.fifu | transweigh with additional input           | 0.8     | 400         |50                 | 2.14629    | 0.49854  |
| encow-sample-compounds.fifu | transweigh with additional input           | 0.8     | 7400         | 50                | 2.04504    | 0.56112  |
| encow-sample-compounds.fifu | basic twoword          | 0.6     | 7400         |     --            | 1.82306    | 0.55775  |
| encow-sample-compounds.fifu |   basic twoword         | 0.0     | 300         |        --         | 1.79743,    | 0.56963  |
| encow-sample-compounds.fifu |   two compmodels (model 1 = trained on coarse grained), both optimized         | 0.8     | 5000         |        50        | 2.04326    | 0.57665  |
| encow-sample-compounds.fifu |   two compmodels (model 1 = trained on coarse grained),keep first representation fixed         | 0.8     | 5000         |        50        | 1.87618    | 0.55411  |

## coarse-grained
| embeddings                  | model type | dropout | hidden size | transformations | valid loss | valid f1 |
|-----------------------------|------------|---------|-------------|-----------------|------------|----------|
| encow-sample-compounds.fifu | pretrain comp - classify with additional input          | 0.8     | 2600         |   50              | 2.35747,    | 0.58138  |
| encow-sample-compounds.fifu | basic twoword          | 0.0     | 2600         |   --              | 1.94746,    | 0.54378  |
| encow-sample-compounds.fifu | transweigh twoword with additional input          | 0.8     | 2600         |   30             | 1.70716,    | 0.52755  |