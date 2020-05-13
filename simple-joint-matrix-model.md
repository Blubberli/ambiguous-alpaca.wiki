## basic (matrix) joint model 

#attribute vector 

|embeddings |split |  dataset            | w1 | w2                               | dropout |p@1 | p@5|F1
|---------------------|-------------|-------------|-----------------|------------|----------|-----|------|----|
| twe-adj-n.fifu | split2|basic    |   0.5  |  0.5   |   0.2    |  0.27 | 0.59 |  0.29  |
| twe-adj-n.fifu |split2 |augmented 1   |   0.5   |   0.5  |  0.2       |   0.42  | 0.77| 0.54  |
| twe-adj-n.fifu |split2 |augmented 2     |   0.5  |    0.5 |   0.2     |  0.42  |  0.76 | 0.51  |
| twe-adj-n.fifu |split2 |augmented 3   | 0.5   | 0.5    |    0.2     | 0.49  | 0.83 |  0.60 |
| twe-adj-n.fifu | split3|basic    |   0.5  |  0.5   |   0.2    | 0.11  | 0.33 | 0.14  |
| twe-adj-n.fifu |split3 |augmented 1   |   0.5   |   0.5  |  0.2       |  0.32    | 0.65 | 0.43  |
| twe-adj-n.fifu |split3 |augmented 2     |   0.5  |    0.5 |   0.2     |   0.45  |  0.75 |  0.57 |
| twe-adj-n.fifu |split3 |augmented 3   | 0.5   | 0.5    |    0.2     | 0.49  | 0.84 | 0.68  |

#combined vector 

|embeddings |split |  dataset            | w1 | w2                               | dropout |p@1 | p@5|F1
|---------------------|-------------|-------------|-----------------|------------|----------|-----|------|----|
| twe-adj-n.fifu | split2|basic    |   0.5  |  0.5   |   0.2    |  0.29 | 0.65 |  0.33  |
| twe-adj-n.fifu |split2 |augmented 1   |   0.5   |   0.5  |  0.2       |   0.42  |0.75 | 0.53  |
| twe-adj-n.fifu |split2 |augmented 2     |   0.5  |    0.5 |   0.2     |  0.41  | 0.74  | 0.53   |
| twe-adj-n.fifu |split2 |augmented 3   | 0.5   | 0.5    |    0.2     |  0.45 | 0.85 | 0.59 |
| twe-adj-n.fifu | split3|basic    |   0.5  |  0.5   |   0.2    |  0.14 | 0.41 | 0.20  |
| twe-adj-n.fifu |split3 |augmented 1   |   0.5   |   0.5  |  0.2       |  0.33  |0.65 | 0.50   |
| twe-adj-n.fifu |split3 |augmented 2     |   0.5  |    0.5 |   0.2     |   0.45 | 0.75  | 0.57  |
| twe-adj-n.fifu |split3 |augmented 3   | 0.5   | 0.5    |    0.2     |  0.54  | 0.85 |  0.68 |







w1 = weight
w2 = 
pretrain = False
