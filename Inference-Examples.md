## Model Details

* requested features: dependency, frequency, length, levenshtein
* effective batch size: 64 (batch size = 16 and update frequency = 4)
* number of epochs: 90
* learning rate: 0.00001

Evaluation results on test split:
* BLEU: 63.813
* Sari: 62.895
* Fkgl: 5.658
* Bertscore F1: 0.65

## Example Dataset

The sentence in the small test data set from which the examples are taken was created by selecting 10 very recent (August 2022) news articles from www.zeit.de and www.spiegel.de to avoid the possibility that the articles could be part of the training data. 

## Example Sentences

