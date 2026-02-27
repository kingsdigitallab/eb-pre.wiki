This tables compares six different methods we've tried to apply to the Encyclopaedia dataset within a short exploratory sprint (~3 days).

[Classifier comparison matrix - full screen](https://raw.githubusercontent.com/kingsdigitallab/eb-pre/main/out/eb-matrix-2.svg)

![Classifier comparison matrix - preview](https://raw.githubusercontent.com/kingsdigitallab/eb-pre/main/out/eb-matrix-2.svg)

The **semantic search method** was selected because:
* it was the simplest to develop;
* it works well with minimal customisation;
* it obtained the highest classification accuracy on our testing samples;
* it is by far the most inductive (i.e. the model does not make use of extrinsic knowledge such as pre-labelled entries);
* the resulting language model can be used to freely search the corpus by any term or discipline;
* it’s easy to train on more than 1 word n-grams (e.g. forensic medicine). 

Five other classification tools were briefly tested:
* **Topic modeling** (with [BerTopic](https://github.com/MaartenGr/BERTopic) and Top2vec tools) generated more than one hundred topics. The majority of them clustered a few entries by overly specific topics such as a type of place, buildings or roles. The rest of the corpus is lumped together into a few formless topics. Quick attempts at reducing the number of generated topics didn't bring much improvement. Marginally better clustering can in principle be achieved but would require much more effort into experimental fine-tuning. Lack of control over the relevance and quality of the clusters is a well-known issue with unsupervised clustering. 
* **Zero-shot classification** using an off-the-shelf large language model already pre-trained on modern corpora - which constitutes a large injection of extrinsic knowledge - performed quite poorly; with 53% accuracy when applied to the full text of the entries. Interestingly application of that model to the entry headings only improved the accuracy (60%). In both cases most classification errors were quite poor (e.g. PHYSIOLOGY classified as Fine Arts). 
* We also tried to derive domain classes from **three** standard **subject taxonomies**, namely Wikidata, LCSH (Library of Congress Subject Headings) and its successor, FAST (Faceted Application of Subject Terminology). The process is two-fold. First an entry is mapped to specific subject terms in the taxonomy. Then an algorithm climbs up the taxonomic hierarchy of terms to reach top level domains. Both steps resulted to be problematic with all three taxonomies due to several factors:
   * the input dataset incomplete, irrelevant or misapplied; 
   * difficulty in climbing up the hierarchy (e.g. neither Wikidata nor LCSH seem to have a single and consistent relationship we could rely on to navigate to broader topics with the relationship being often circular, tangential and disconnected from high-level domains; while FAST is much more deterministic, we were faced with two new issues: how to reconcile or choose from the multitude of high-level terms we arrive at from many specific subject terms extracted from the entry? when do we stop climbing, considering that the top-level terms are too broad? extesnive manual validation making the classification even less inductive would have been necessary).


