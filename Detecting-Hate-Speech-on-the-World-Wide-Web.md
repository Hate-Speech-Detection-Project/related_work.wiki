# Detecting Hate Speech on the World Wide Web

[paper available here](https://www.researchgate.net/profile/Julia_Hirschberg/publication/262363934_Detecting_hate_speech_on_the_world_wide_web/links/543e60210cf2e21a1251f602/Detecting-hate-speech-on-the-world-wide-web.pdf)

## What they did

* observation that hate speech against a certain group often uses a small set of high-frequency stereotypical words
* word sense disambiguation because these words may have positive or negative meanings

## What we can learn

### About hate speech

* What is hate speech, what is not:
    * Mentioning, or even praising, an organization associated with hate crimes (e.g. "_Ku Klux Klan_") **does not** by itself constitute hate speech.
    * An authors pride in their own race, group etc. **does not** constitute hate speech.
    * Words being used in a discussion of the words themselves (e.g. "_Kike_ is word often used when trying to describe a jew.") **do not** constitute hate speech.
    * Words used by someone belonging to the targeted group (e.g. "my _niggas_") usually **do not** constitute hate speech.
    * Unnecessary labeling of an individual as belonging to a certain group usually **does** constitute hate speech.

* _Offensive_ != _hate speech_. E.g.: Anti-semitic comments rarely contain pejorative terms, but are rather scientifically worded essays presenting extremely anti-semitic ideologies and conclusions.

### What to do

* Detect obscured text, misspellings. They are often a positive indicator of offensive speech.
* Hypothesis: Hate speech mostly uses well known stereotypes. Therefore:
    * _Subdivide by stereotype_: Anti-black, anti-semitic, anti-gay, ...
    * _Create individual language models_ for each of them.
        * Example _negative_ feature: unigram literal "black".
        * Example _positive_ feature: part-of-speech trigram "DT jewish NN" (DT - determiner, NN - noun).
* Observation: Positive unigrams are already very strong features.
* Possible next step: Looking for patterns of emotional speech.