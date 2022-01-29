## Relevant Papers With Implementations

### Cross-lingual Contextualized Topic Models with Zero-shot Learning
[Link to the paper](https://arxiv.org/pdf/2004.07737v2.pdf)
[Link to implementation](https://contextualized-topic-models.readthedocs.io/en/latest/introduction.html#)

#### Research Direction
Topic Modeling

#### Abstract / Brief Introduction
The authors offer a solution for the topic modeling problem: the same domain data with similar topics in different languages requires different models or multilingual models which suffer from an extremely sparse vocabulary. They propose a zero-shot cross-lingual topic model which can be trained on one language and then can be transferred to other languages (for the data from a similar domain).

#### Research Methodology

#### Data Collection / Data Analysis

For training, the authors use English Wikipedia abstracts from DBpedia. The first dataset (W1) contains 20,000 randomly sampled abstracts. The second dataset (W2) contains 100,000 English documents. 99,700 documents are used for training and the remaining 300 documents
for the test. They also add 300 respective instances in Portuguese, Italian, French, and German.

The abstracts are cut up to 200 tokens.

#### Results


## Relevant Papers Without Implementations

## Relevant Datasets
We have found several datasets in English which are relative to our problem (and similar to Ukrainian data). All datasets contain data from Twitter.
 
| Name | Link | Domain | Size | Format | Notes |
| --- | --- | --- | --- | --- | --- |
| Global Political tweets | https://www.kaggle.com/kaushiksuresh147/political-tweets | Politics | 144862 rows | .csv, [columns](https://www.kaggle.com/kaushiksuresh147/political-tweets/code) | The most recent sample from the dataset is from 2022, the data was collected with #politics hashtag. |