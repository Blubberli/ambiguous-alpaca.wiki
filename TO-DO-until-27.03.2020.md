# Ranking, Transfer and German Data
- until end of this week (20th of March): finish German Adj-N Dataset
- experiments until meeting on the 25th of March (in order to be able to send him an overview earlier)
- very general: transfer, ranking and German experiments


## Eva
1. prepares Corina's comp dataset into 3 types of splits (experiments will only be on full split)
2. classification tasks:
- transfer experiments:
    1) compound relation as supporting task (train transweigh model on predicting compound relations, load saved, best model and predict adjective noun relations) 
    2) coarse grained as supporting task (is not possible for Hartung, right?)
    transfer experiments with best parameters from earlier experiments (hidden layer size: 7400, dropout (for Eva): 0.2)
    for transfer experiments we set `add_single_words` as both true and false (only kind of tuning we do?)
   Try out some different numbers of transformations (but not too many) [10, 50, 100]
- try matrix model:
    1) Try hidden layer size [100, 500, 5000, 7400]
    2) Tune dropout
  
3. classification tasks with German:
   1) everything we did for last meeting + matrix model
   2) transfer tasks 

4. (if time allows) Implement matrix as transfer model (once simple classification model is done)



## Neele
general:
- write composition function matrix model
- write classifier matrix model
- read about transfer learning (what to keep in mind regarding weights etc.)
- maybe look at the other compound dataset or reformulate the relations from Tratz so that they can be used for ranking.

1. ranking:
   - write ranking scripts
   - write both ranking models as transfer models (they look like the classification transfer models without the forward layer)

2. simple experiments:
  - all experiments with ranking (only possible for Hartung dataset and German datasets)

3. transfer experiments
  - pretrain model on compound relations, then do adjective noun relations (only possible for German)


