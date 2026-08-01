# Questions about the embedding and classification methods 

# Preliminary concepts

For a more detailed description, refer to the [Models construction and interfaces](Models-construction-and-interfaces) page.

Our classification is a multi-staged process that involves:
1. training from scratch of a model of word (1 and 2-grams, to be accurate) and entry embeddings from [the digitised version of the 7th edition of Enc. Britannica](https://tu-plogan.github.io/source/r_7th_edition.html) using a third party python tool called [top2vec](https://github.com/ddangelov/Top2Vec) (which internally uses [Gemsin](https://github.com/piskvorky/gensim)'s doc2vec implementation of [a paragraph vectorisation method](https://arxiv.org/abs/1405.4053))
2. computing knowledge domain embeddings from the embeddings of their seed words and entries (manually selected by the research team); those domains are then added to our model
3. computing the pair-wise [cosine similarity](https://www.ibm.com/think/topics/cosine-similarity) of every entry with each domain (resulting in a number between -1 (opposite meaning) and 1 (same meaning), where 0 indicates no similarity at all)
4. classifying each entry according its most similar domain (i.e. [k-nearest neighbours](https://www.ibm.com/think/topics/knn) (k-nn) with k=1) (which is the nearest in the embedding space of our model)

There are therefore two key inputs: the digitised corpus of 7th edition entries and our domain seeds; two key outputs: a joint embedding  model (containing vectors for words, entries and domains) and the classes (domains) assigned to each entry; and two algorithmic methods: doc2vec (to produce the embeddings model) and k-nn (to assign classes).

# Multi-label

## (C) What does the similarity between nearest neighbour(s) means?

## (S) How should negative similarities be treated?

## (C) How are composite entries classified?

TODO: EPIDERMIS, BREAST

## (S) Is there a pattern in the distribution of the entries wrt to their domains

TODO: add chart

## (B) Where does the tall vertical bar on the left of the chart come from?

Chart taken from this [analytical notebook](https://github.com/kingsdigitallab/eb-pre/blob/main/notebooks/domain_closeness.ipynb).

<img width="889" height="390" alt="image" src="https://github.com/user-attachments/assets/91c15fe7-047a-41b5-9d5e-38c78573e3ec" />

The vertical bar on the left indicates around ~1800 entries with second closest domain almost totally dissimilar to the entry. Which is plausible except for that spike being totally discontinuous in the chart...

## (B) Why is NAVIGATION, INLAND assigned to sacred history with a similarity of 0.00?

It seems odd for an entry to have such a low similarity with its nearest domain.

The nearest neighbour according to the semsearch is civil_history with a score of 0.105, which looks much more likely. Sacred history has a score of -0.015 (and philosophy -0.052).



# Model stability

## (M) Is the training of the embedding model deterministic?

## (M) What effects does this have on the classification?

## (M) How reliable is the classification if the model construction is stochastic?

