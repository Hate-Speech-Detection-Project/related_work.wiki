# Smokey - Automatic Recognition of Hostile Messages

[paper available here](https://pdfs.semanticscholar.org/cfdb/d493474a8f5ac2d222e507437495a9877dc3.pdf)

## What they did

* recognition of abusive messages sent via feedback forms
* building a 47-feature vector based on the _syntax_ and _semantics_ of each sentence
* combination of the vectors for the sentences within each message
* training set: 720 messages, _decision-tree generator_ to determine feature-based rules, test set: 460 messages
* sensitivity (TPR): **64%**, specificity (TNR): **98%**

## What we can learn

* **[wip]**