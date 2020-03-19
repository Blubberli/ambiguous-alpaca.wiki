# Ranking, Transfer and German Data
- until end of this week (20th of March): finish German Adj-N Dataset
- experiments until meeting on the 25th of March (in order to be able to send him an overview earlier)
- very general: transfer, ranking and German experiments


## Eva
1. prepares Corina's comp dataset into 3 types of splits (experiments will only be on full split)
2. classification tasks:
- transfer experiments:
⋅⋅⋅ 1) compound relation as supporting task (train transweigh model on predicting compound relations, load saved, best model and predict adjective noun relations) 
⋅⋅⋅ 2) coarse grained as supporting task (is not possible for Hartung, right?)
⋅⋅⋅ transfer experiments with best parameters from earlier experiments (hidden layer size: 7400, dropout (for Eva): 0.2)
⋅⋅⋅ for transfer experiments we set `add_single_words` as both true and false (only kind of tuning we do?)
⋅⋅⋅ I forgot about the number of transformations...

3. classification tasks with German:
⋅⋅⋅1) everything we did for last meeting
⋅⋅⋅2) transfer tasks 



## Neele
1. ranking experiments
⋅⋅⋅ write code for matrix model
