## First line of experiments - English adjective noun and compound relations

We are working with two datasets: One for English compound relations and one for English adjective noun attributes. An Overview of the dataset can be found here:

https://www.overleaf.com/7681572997jshmhycmxbkf

In contrast to the German datasets, these datasets unfortunately differ a lot more regarding the relations. 

HeiPlas has only one (very very) fine-grained annotation and the dataset includes 254 labels, while the fine-grained annotations of Tratz contain 37 labels. One idea one might think of: Can we convert the 254 labels into a coarse-grained set? (might be some work but could worth it especially because some labels are just named by the adjective (e.g. accurate accounting has the label "accuracy"). 
Looking at those attributes and making a more coarse-grained classification might be a lot of work actually. The only way of doing it could be to take our coarse-grained categorisation and try to assign a coarse-grained category to each one of the 254 attribute. It might be difficult but I can try to do it over the weekend.
I was wondering why Vered Shwartz does not include all triplets that Hartung has in his dataset...? Can't we find context sentences for those she does not include? 



The datasets are both enriched with context sentences by Vered Shwartz. We have to extract these sentences form the positive examples here so that we can use the context for embeddings or context experiments:
https://github.com/vered1986/lexcomp

Here are some research questions we might want to investigate:

* can we train a model that captures the interactions between the two words to create a composed representation that is useful for classifying the semantic relation and is that better than a simple concatenation of the two words?

### Experiment concat vs. composed
Train the basic two word classifier and the trans weigh two word classifier on the datasets and compare the performance. 

* can we transfer knowledge from a more general taks? 
### Experiment pretrain composition model
Pretrain composition model on reconstruction goal. (TACL datasets for English compounds and adjective nouns are available). Then load the pretrained model and fine-tune it on the classification task. Do results improve?

* does context help? 
### Experiment : Try contextualized embeddings vs static, eventually try adding LSTM encoded context sentence as well.

* can we transfer knowledge from one classification task to the other?
### Experiment : Train a composition model on compound relation classification and then fine-tune on adjective nouns or jointly train the model on both datasets
