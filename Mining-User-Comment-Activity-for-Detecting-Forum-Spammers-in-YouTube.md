# Mining User Comment Activity for Detecting Forum Spammers in YouTube

[paper available here](http://ir.ii.uam.es/usewod2011/usewod2011_sureka.pdf)

## What they did

* mining comment activity log of users and extracting patterns (in YouTube)

## What we can learn

* Comment spamming: comments which are unsolicited, unrelated, _abusive_, _hateful_, _commercial advertisements_ etc.
* Four indicators:
    * **ATCD** (average time difference between comments)  
      very low value -> comments are spam (automated scripts, spam robots)
    * **PCHF** (percentage of comments with hasSpamHint flag)  
      significant percentage of flagged comments -> user is spammer
    * **CRAV** (comment repeatability across videos)  
      user posts same message across videos (or in our case: articles) -> spam (content promotion or similar)
    * **CRR** (comment repetition and redundancy)  
      user posts same message repeatedly on the same video/article -> spam
* Their classifier for YouTube: **SPAMMER** = (ATDC < 150) OR (PCHF > 70) OR (CRAV > 0.60) OR (CRR > 0.60)
* Minimum threshold of past comments is needed (they use 5).