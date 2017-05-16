# Abusive Language Detection in Online User Content

[paper available here](http://www2016.net/proceedings/proceedings/p145.pdf)

## What they did

* machine learning approach to detect hate speech on online user comments
* development of a corpus of user comments annotated for abusive language
* analysis of language changes over time

## What we can learn

### In general

* There are different tasks to focus on: _Profanity_, _derogatory speech_ (personal attacks), _hate speech_ (directed to a particular group--ethnic, religious, ...).
* Involved fields are _Natural Language Processing_, _Web Sciences_, _Artificial Intelligence_.
* Commonly employed detection methods include _regular expressions_, _blacklists of words_.

### Difficult challenges

* intentional obfuscation (e.g. "nigger" <-> "ni99a")
* blacklists would have to be regularly updated to keep up with language change; also some words have different meanings depending on their context
* abusive language may be very fluent and grammatical
* abusiveness can be across sentence boundaries; one has to take whole paragraphs into account and resolve references (such as "they", "himself" etc.--mainly personal and reflexive pronouns).
* sarcasm (abusive language meaning the opposite) may require knowledge about the community and the users to get correct

### Solutions

* Profanity can be detected by use of _lists_ & _edit distance metrics_--so as to match "ass" <-> "@ss", "shit" <-> "sh1t" etc.
* Older machine learning solution: _SVMs_ (Support Vector Machines) with features:
    * n-grams
    * blacklists
    * regular expressions
    * dependency parse features
* Previous work spell-corrected and normalized before feature extraction. New hypothesis: Noise is a good signal for abuse detection.
* Use of many light-weight features leads to high accuracy. Proposed features:
    * n-gram features
        * character n-grams (3-5)
        * token n-grams (1-2)
    * linguistic features
        * length of comment, average word length
        * number of punctuations (generally or specific)
        * number of one letter tokens, capitalized letters, URLs
        * number of tokens with non-alphabetic characters
        * number of poiteness words, modal words, unknown words (compared to dictionary)
        * number of blacklisted words
    * syntactic features (to capture long-range dependencies between words)
        * parent, grandparent, children of node
        * POS tag of parent, grandparent
        * tuples and permutations thereof
    * distributional semantics features
        * word2vec and the like
* Having _more recent data_ is better than having _larger data_. Improvement by accumulating data is saturated quickly--performance stabilizes.
* Todo: Use referenced _article_, _thread of comments_ and _user's past behavior_ as context.