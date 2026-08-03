# Questions about the embedding and classification methods 

Note that the the data analysis notebooks used to answer some of the questions below were generate by an AI code assistant (opencode/GLM 5.2 on KCL e-Research platform). This document and the interpretations it contains were not AI-assisted.

# Preliminary concepts

For a more detailed description, refer to the [Models construction and interfaces](Models-construction-and-interfaces) page.

Our classification is a multi-staged process that involves:
1. training from scratch of a model of word (1 and 2-grams, to be accurate) and entry embeddings from [the digitised version of the 7th edition of Enc. Britannica](https://tu-plogan.github.io/source/r_7th_edition.html) using a third party python tool called [top2vec](https://github.com/ddangelov/Top2Vec) (which internally uses [Gemsin](https://github.com/piskvorky/gensim)'s [doc2vec implementation](https://radimrehurek.com/gensim/models/doc2vec.html) of [a paragraph vectorisation method](https://arxiv.org/abs/1405.4053))
2. computing knowledge domain embeddings from the embeddings of their seed words and entries (manually selected by the research team); those domains are then added to our model
3. computing the pair-wise [cosine similarity](https://www.ibm.com/think/topics/cosine-similarity) of every entry with each domain (resulting in a number between -1 (opposite meaning) and 1 (same meaning), where 0 indicates no similarity at all)
4. classifying each entry according its most similar domain (i.e. [k-nearest neighbours](https://www.ibm.com/think/topics/knn) (k-nn) with k=1) (which is the nearest in the embedding space of our model)

There are therefore two key inputs: the digitised corpus of 7th edition entries and our domain seeds; two key outputs: a joint embedding  model (containing vectors for words, entries and domains) and the classes (domains) assigned to each entry; and two algorithmic methods: doc2vec (to produce the embeddings model) and k-nn (to assign classes).

# Multi-label

## (C) What does the similarity between nearest neighbour(s) mean?

## How should negative similarities be treated?

The cosine similarity measure produces a value between -1.0 and 1.0. 1.0 is considered the highest level of semantic similarity between an entry and a domain. In our model the highest similarity score is 0.716, between the entry SACRED and the domain sacred_history.

Any pair with a similarity close to 0.0 is considered semantically orthogonal. They refer to completely different topics.

What about -1.0? This can be interpreted as related but in a complete opposite sense. Although negative values can be interpreted as higher relevancy than 0.0, we decided to treat them as less relevant. In practice this choice shouldn't matter too much as the -0.150 is the lowest pair-wise similarity in our system.

## Do all entries get assigned a domain?

Some entries among the 21118 in the 7th edition drop out of the embedding and classification process. This happens in three places:
1. 279 are not used to train the model as they contain 10 characters or fewer
2. 51 overwrite other entries with the same title in the model (this is possibly an issue with the source dataset)
3. 262 don't figure within the top 10,000 nearest neighbours of any domain and are therefore assumed non-relevant to the classification (although the cut-off and associated assumption have not been verified empirically); the cut-off was also introduced for optimisation purposes (i.e. speed of classification and size of intermediary models).

Should all entries get assigned a primary domain? Perhaps not when they are semantically too remote to any domain, or when the margin with second closest domain is too small. (See discussion about margin lower down this document). The problem is where and how to draw a line.

## How are composite entries classified?

TODO: EPIDERMIS, BREAST

## (B) Why is NAVIGATION, INLAND assigned to sacred history with a similarity of 0.00?

It seems odd for an entry to have such a low similarity with its nearest domain.

The nearest neighbour according to the semsearch is civil_history with a score of 0.105, which looks much more likely. Sacred history has a score of -0.015 (and philosophy -0.052).

Explanation: 262 entries like NAVIGATION, INLAND have a similarity score of 0.0 in the index and keyword search interface and their domain is arbitrarily assigned. What they have in common is that they don't belong to the top 10k nearest neighbours of any domain. The 10k cut off is a speed and disk optimisation in semantic_search.py based on the assumption that those remote entries wouldn't be relevant. But **the assignment of an arbitrary domain is a bug**.

<img width="273" height="268" alt="image" src="https://github.com/user-attachments/assets/91ff4ddf-ff77-49d5-a8ce-b87582a52c22" />

The [list of nearest domains to NAVIGATION, INLAND, as seen on the Semantic Search interface](https://kingsdigitallab.github.io/eb-pre/semsearch.html?q=NAVIGATION,%20INLAND&l=25&ml=1000&xl=0) shows different and more plausible values. That's because they are dynamically computed from the compressed (and more approximate) embedding model rather than drawing from the classification labels. However the underlying principle is the same and that list indicates what primary domain (civil_history by a small margin) the entry could have been assigned to without the aforementioned bug.

It's also interesting to note that despite the similarity scores with domains being very low for that entry, the actual ranking of the domain according to their score looks plausible. That feeds into our question about whether all entries should be classified or not and where to draw a line if not.

## Is there a pattern in the distribution of the entries wrt to their domains

See this [analytical notebook](https://github.com/kingsdigitallab/eb-pre/blob/main/notebooks/domain_closeness.ipynb) for some investigation of the notion of "margin" which is how much closer, relatively, and entry is to its nearest domain compared to its second nearest. 

A high margin could be interpreted as confidence indicator in the single domain assigned to an entry.

Whereas entries with a low margin are could plausibly have been assigned to the second domain. 

More importantly the classification of entries with a low margin is more susceptible to change when a model is retrained. That's the area on the right of the following chart. 

<img width="889" height="390" alt="image" src="https://github.com/user-attachments/assets/91c15fe7-047a-41b5-9d5e-38c78573e3ec" />

All entries on the right of the red vertical line has a second domain which is 95% as similar as the nearest. For instance RHYTHM similarity to philosophy and fine_arts is respectively 0.391224 and 0.386828 with a ratio of 99% (or, said differently, a margin of 1%). 

<img width="856" height="323" alt="image" src="https://github.com/user-attachments/assets/4a189799-a4a0-4897-bcac-b8d0ad58f268" />

The chart shows a distribution of entries strongly skewed toward multiple memberships. According to our model, a **large majority of entries have a margin lower than 50%**. This shows that an analysis of the results (e.g. linguistic diversity) based on the nearest domain only will lack valuable information. Unless there is a way to concentrate on the high margin entries only or properties correlated with it. It would be useful to know if the entry size is one such property. In the above screenshot, ELCESAITES has a high similarity score with its two nearest domains. It seems to support the hypothesis that **a high score can't be taken as a sign of high margin**. 

## (B) Where does the tall vertical bar on the left of the chart come from?

The vertical bar on the left indicates around ~1800 entries with second closest domain almost totally dissimilar to the entry. Which is plausible except for that spike being totally discontinuous in the chart...

Explanation: this is an artefact of the 10k cut-off among domain neighbours explained earlier. There are 1757 entries within the top 10k nearest neighbours of only one domain. So the second similarity is unknown and artificially set to 0.0. The ratio second / closest score is therefore 0.0 for all those entries.

## Margin per domain 

<img width="884" height="698" alt="image" src="https://github.com/user-attachments/assets/e6355524-2775-49a9-bd98-438efad317f5" />

theology has the lowest margin, and useful_arts the highest. This could be explained by the domains having, respectively, more (e.g. theology and philosophy closely related) and less topical overlap with other domains.

## Margin vs article size

<img width="884" height="398" alt="image" src="https://github.com/user-attachments/assets/5001b06a-5313-4978-b944-3c60a59badc7" />

The plot and the correlation measures indicate **no significant correlations between margin and article size**. 

# Model stability

## Is the method deterministic?

The k-nn classification itself is deterministic.

But **the training of the embedding model is stochastic** as briefly explained in [Gensim's documentation](https://radimrehurek.com/gensim/auto_examples/tutorials/run_doc2vec_lee.html):

> Also note that because the underlying training/inference algorithms are an iterative approximation problem that makes use of internal randomization, repeated inferences of the same text will return slightly different vectors.

In fact there are many sources of randomness in doc2vec, as explained on [this FAQ by the author of Gensim, Question 11](https://github.com/piskvorky/gensim/wiki/Recipes-&-FAQ#user-content-q11-ive-trained-my-word2vec--doc2vec--etc-model-repeatedly-using-the-exact-same-text-corpus-but-the-vectors-are-different-each-time-is-there-a-bug-or-have-i-made-a-mistake-2vec-training-non-determinism).

### Is it possible to make it deterministic? 

Possibly, according to that FAQ. But not so easily and it will prohibitively slow down the training.

### So how can I reproduce the results?

Unfortunately the full top2vec embedding model takes half a gigabyte, which is too large for a github repository. We do keep some offline copies on our machine. We include [a heavily quantised version of the latest model on github](https://github.com/kingsdigitallab/eb-pre/blob/main/data/semantic_search/semantic_search-edition_7-doc2vec-learn-mc_40-ng_1-tm_0.5-ch_sentence-de_2.tv2.json), to enable live searches on the Semantic Search interface.

The code repository contains tested instructions on how to recreate all the files albeit with some variation due to the stochastic effect explained above.

## What effects does the stochastic training have on your method?

The absolute position of the word and entry embeddings in the vector space will be completely different between two models trained with exactly the same input data. However their relative distribution and therefore some measures of proximity among related embeddings should remain compatible (e.g. surgery and medicine will always have a high cosine similarity).

The variations will have an effect on the classification itself. The order of the ranking among the top N neighbours of any domain will change. And entries with low margin of assignment to a domain can swing to another primary domain after retraining the model. So this raises questions about the stability of our classifier and classification.

## (M) How reliable is the classification if the model construction is stochastic?

**NOTE: analysis below is provisional and needs review**.

The first table shows the number of entries under the primary domains before and after retraining the embedding model. The method (code) and the source data are exactly the same between the two classification; the only variation are the embeddings due to the stochasticity of the training (i.e. "stochastic effect").

<img width="701" height="231" alt="image" src="https://github.com/user-attachments/assets/e76ffe70-f590-4448-8ffe-806827876d93" />

It's important to understand that the differences above are only the lower bound of the noise introduced by the stochastic effect. For instance a 3% difference in the size of the civil_history domain hides the movement of the underlying entries. Say, if 500 civil_history entries got reclassified as something else and 400 other domain entries get reclassified as civil_history, the fluctuation in size would only by 100 (500-400). The following tables take that sort of entry movement into account.

The second table shows the number entries, among the N nearest to their closest domain in the first model that are a) no longer in the top N (after retraining); then b) assigned to a different domain (after retraining).

<img width="600" height="211" alt="image" src="https://github.com/user-attachments/assets/be8976ab-5384-4dcd-b42f-2f6004f1cd3f" />

To understand the first row, consider the top 10 entries for the 8 domains, that is 80 entries. 24 of which are no longer in the top 10 after reclassification (that's 30%). But none of them have been assigned to a different domain after reclassification. That means that among the top 10, **on average**, there is 100% stability against the stochastic effect. That **drops to 98% among the top 100, and 90% among the top 1000**. On average, when measuring the lexical diversity over the top 1000 entries for a domain, there's a 10% error due to the stochastic effect.

The third table is a break down per domain.

<img width="461" height="353" alt="image" src="https://github.com/user-attachments/assets/24515f5a-343b-4e0c-9853-510a7f54f954" />

Looking at the number of top 1000 entries that get a different domain, the variance is quite strong compared to the average. The worst affected in this test is theology with 261 entries out of 1000 (26%) being reclassified to another domain. Whereas only 1 entry in useful_art swings to another domain. **So although we see that the average fluctuation is 10% in the top 1000 among any domain, individual domains can see a 26% variation due to the stochastic effect**.

## (S) Could margin information be used to reduce instability in the classification?

If we knew some entries are less susceptible to variation across retraining, we could focus our research on those. One hypothesis is that entries with higher margin (i.e. entry is much more similar to nearest domain than second nearest) are more robust against model variance caused by the stochastic effect. If proven right, we could filter out entries below a certain margin threshold from our top N selection for each primary domain. With the hope that this would bring much more significant comparison of linguistic attributes among the domains.

TODO: check correlation of margin with other properties (entry stability, size and score).