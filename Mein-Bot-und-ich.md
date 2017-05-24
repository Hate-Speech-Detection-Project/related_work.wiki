# Mein Bot und ich

[article available here](http://www.zeit.de/digital/2016-09/kuenstliche-intelligenz-kommentar-bot-zeit/komplettansicht)

## What they did

* First quick try to use machine learning to classify comments on ZEIT ONLINE articles

## What we can learn

* ~200 comments/day are being flagged as dubious, are shortened or deleted
* _Bayesian bag-of-words_ approach on 5000 deleted and 5000 published comments: **70%** accuracy
* _Neural net_ approach (7500 comments learning set and 2500 test set): **75%** accuracy
* Higher comment count -> more covered topics -> worse performance
* After removal of stop words: **75,3%** accuracy