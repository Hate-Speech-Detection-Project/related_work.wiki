# A Lexicon-based Approach for Hate Speech Detection

[paper available here](http://www.sersc.org/journals/IJMUE/vol10_no4_2015/21.pdf)

## What they did

* abstracting hate speech into areas: race, nationality, religion
* identifying polarity of sentiment expressions
* creating a lexicon of hate speech

## What we can learn

* Important to identify hate speech:
  * content of speech
  * tone of speech
  * nature of speech
  * targets of speech
  * consequences/implicaitions of the speech act
* Their process (rule-based):
  1. Extract _subjective sentences_
      * [Subjectivity lexicon](http://mpqa.cs.pitt.edu/lexicons/subj_lexicon/) contains polarity (positive, negative, neutral) and reliability (strongly or weakly subjective)
      * Sentence is subjective if it contains two or more strongly subjective clues
  2. Build a _lexicon of hate words_
      * Words with negative polarity and weak or strong subjectivity -> add to _polarity features lexicon_
      * Starting from a small seed list of hate verbs (e.g. "loot", "riot"), find synsets, hypernyms -> grow _hate verb lexicon_
  3. Build _classifier_ based on features from 2. Hate speech then is:
      * Many strongly negative words
      * Negative words alongside words from the built lexicon
      * Themed nouns (e.g. "jew") co-occurring with strongly negative words or words from the lexicon in the same noun phrase