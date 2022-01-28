## Problem Statement

We have a timeline of publications from various social media networks, which we need to group into meaningful topics and monitor/predict their growth patterns over time.

We need to capture the evolution of topics discussed in social media over time.
This means that we want the model to allow us to see:
* How prevalent terms in each topic change over time (e.g., what are top 5 words in topic A on week one and on week 2)
* How topic proportions are changing (e.g., what is the ratio of topic A to all modeled topics on week one and week 2)
* Capture emerging topics (recognize if a new issue appeared on social media)

We want to do this with a high degree of automation + without retraining a model from scratch each time a new batch of data gets available (so we can not just the old topics to new data but draw new topics, i.e., update the model)

## Requirements
Algorithms should have multilingual support.

Emerging topic prediction - for the next day.

Topics should be detected but also tracked through time.
