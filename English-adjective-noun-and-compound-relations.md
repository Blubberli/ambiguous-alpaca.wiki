## First line of experiments - English adjective noun and compound relations

We are working with two datasets: One for English compound relations and one for English adjective noun attributes. An Overview of the dataset can be found here:

https://www.overleaf.com/7681572997jshmhycmxbkf

In contrast to the German datasets, these datasets unfortunately differ a lot more regarding the relations. HeiPlas has only one (very very) fine-grained annotation and the dataset includes 254 labels, while the fine-grained annotations of Tratz contain 37 labels. One idea one might think of: Can we convert the 254 labels into a coarse-grained set? (might be some work but could worth it especially because some labels are just named by the adjective (e.g. accurate accounting has the label "accuracy"). Maybe he already developed some ideas, we should check his thesis about that:
https://pdfs.semanticscholar.org/fe90/653bdebfc729e1f926eb9d2d9d2f31042cc1.pdf?_ga=2.207194970.890023588.1583311759-1927021377.1583311759
Habe gerade herausgefunden dass es ein core-annotated dataset gibt. Es ist aber vom Server gelöscht worden irgendwie. Ich werde Mal eine E-Mail schreiben, eventuell an ihn oder Frau Frank, und nachfragen ob die das verfügbar machen können.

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
