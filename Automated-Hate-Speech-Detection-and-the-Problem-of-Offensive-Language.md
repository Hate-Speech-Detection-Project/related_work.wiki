# Automated Hate Speech Detection and the Problem of Offensive Language

[paper available here](https://arxiv.org/pdf/1703.04009)

## What they did

* separation of hate speech from other instances of offensive language
* finding that _racism_ and _homophobia_ are more likely to be classified as hate speech, _sexism_ as offensive

## What we can learn

**Definition.** _Hate speech_: "language that is used to express hatred towards a targeted group or is intended to be derogatory, to humiliate, or to insult the members of the group"

Interesting link: [Hatebase.org](https://www.hatebase.org/)

Their workflow:
* Preprocessing
    * Lowercasing
    * Stemming
* Feature extraction
    * Unigram, bigram, trigram features - weighted by TF-IDF
    * POS tag unigrams, bograms, trograms
    * Sentiment scores
    * Binary and count indicators for URLs
    * Numbers of characters, words, syllables
* Possible models
    * Logistic regression
    * Naïve Bayes
    * Decision trees
    * Random forests
    * Linear SVMs
* One-versus-all approach:
    * A separate classifier is trained for each class and the class label with highest predicted probability is being used.
    * When probability of being offensive is marginally higher than probability of being hate speech -> it's usually hate speech.

Observations:
* Recurring phrases are uncommon, but usually quotes (e.g. song lyrics) or figures of (non-hate) speech.
* Positive sentiment and high readibility score usually means non-abusive language.