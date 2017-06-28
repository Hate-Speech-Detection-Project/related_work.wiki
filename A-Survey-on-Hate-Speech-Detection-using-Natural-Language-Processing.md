# A Survey on Hate Speech Detection using Natural Language Processing

[paper available here](http://www.aclweb.org/anthology/W/W17/W17-1101.pdf)

## What they did

* overview paper

## What we can learn

_[most things we already know from original sources, check the other pages for more]_

* bag-of-words, unigrams, larger n-grams are the most common features
* _word generalization_: clustering words, then using their cluster IDs as features
  * -> _Brown clustering_
  * -> _Latent Dirichlet Allocation (LDA)_
* number of positive, negative, and neutral words as features
  * publicly available polarity classifier: _SentiStrength_
* 'good verbs' and 'good adjectives', _politeness rules_ (e.g. 'no thanks', 'please', 'would you')