In these datasets, we only need the content that belongs to *Donald Trump*'s first presidential term.

### Cleaning

The results of cleaning will be saved in the `data/clean` directory.

***Donald Trump*'s Tweets**

This dataset has the following columns:

![original-tweet](https://github.com/czs108/Top-Countries-Mentioned-by-Donald-Trump/blob/main/docs/images/original-tweet.png)

Only the `date` and `content` columns are maintained by the project. And all tweets that are not posted between 2017 and 2020 should be deleted.

![clean-tweet](https://github.com/czs108/Top-Countries-Mentioned-by-Donald-Trump/blob/main/docs/images/clean-tweet.png)

**Presidential Speeches** & **the *State of the Union Address***

These two datasets contain official presidential speeches of the *United States* from 1789 to 2019.

![original-speech](https://github.com/czs108/Top-Countries-Mentioned-by-Donald-Trump/blob/main/docs/images/original-speech.png)

But we only need *Donald Trump*'s speeches.

![clean-speech](https://github.com/czs108/Top-Countries-Mentioned-by-Donald-Trump/blob/main/docs/images/clean-speech.png)

### Integration & Segmentation

After cleaning, all datasets have the same form. They can be integrated and separated by year from 2017 to 2020. Each file contains all *Donald Trump*'s public statements in the corresponding year from three different datasets.

![integration](https://github.com/czs108/Top-Countries-Mentioned-by-Donald-Trump/blob/main/docs/images/integration.png)

The results will be saved in the `data/segment` directory.