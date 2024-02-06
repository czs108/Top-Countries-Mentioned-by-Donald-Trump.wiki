Two statistics will be generated in this process and each statistic has two different counting forms: *total* and *annual* counts.

- The top countries mentioned by *Donald Trump*.

  ![total-table](https://github.com/czs108/Top-Countries-Mentioned-by-Donald-Trump/blob/main/docs/images/total-table.png)

  ![annual-table](https://github.com/czs108/Top-Countries-Mentioned-by-Donald-Trump/blob/main/docs/images/annual-table.png)

- The top diplomatic relations mentioned by *Donald Trump*.

  ![total-relation-table](https://github.com/czs108/Top-Countries-Mentioned-by-Donald-Trump/blob/main/docs/images/total-relation-table.png)

  ![annual-relation-table](https://github.com/czs108/Top-Countries-Mentioned-by-Donald-Trump/blob/main/docs/images/annual-relation-table.png)

### Sentence Segmentation

The analysis is based on the sentence, so at first I use [*NLTK*](https://www.nltk.org) to separate paragraphs into sentences.

![sentence-segment](https://github.com/czs108/Top-Countries-Mentioned-by-Donald-Trump/blob/main/docs/images/sentence-segment.png)

### Noun Extraction

In order to count each country, all nouns in the sentence should be extracted.

![noun-extract](https://github.com/czs108/Top-Countries-Mentioned-by-Donald-Trump/blob/main/docs/images/noun-extract.png)

After extracting, we can check every word to see if it is a country's name. It should be noticed that some countries have several synonyms, like *U.S.A.* and *America*, *U.K.* and *United Kingdom*.

![country](https://github.com/czs108/Top-Countries-Mentioned-by-Donald-Trump/blob/main/docs/images/country.png)

### Counting Diplomatic Relations

This part is not so accurate because we cannot truly analyze the meaning of *Donald Trump*'s statements. So I use a simple way to get rough statistics.

If two or more countries are always mentioned closely at the same time, they might have diplomatic relations.

![diplomatic-relation](https://github.com/czs108/Top-Countries-Mentioned-by-Donald-Trump/blob/main/docs/images/diplomatic-relation.png)