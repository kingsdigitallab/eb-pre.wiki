# Description and constructions of the models 

## Step 1: vectorisation (output: Language Model)

<table>
<tbody>
<tr class="odd">
<td><strong>Description</strong></td>
<td><p><strong>Illustration</strong></p>
<p>top2vec(Corpus) -&gt; LM</p></td>
</tr>
<tr class="even">
<td><p>An input corpus is formed from the plain text files of all the entries
in the digitised 7th edition from the The Project project [dataset](https://github.com/TU-plogan/kp-editions) publicly available on github. The 7td edition is made of 38,754 entries (20,982 entries published from 1830 to 1842). Entry length ranges from a few words to 150,000 words. Only entries with more than 10 characters are processed, stripped of the heading and converted to lower case prior to performing the training for the language model. A new <strong>language model (LM)</strong>
is trained from scratch by top2vec from that corpus. The language model
is made of vectors in a 300 dimensional space. Each type of 1-gram and
2-gram, and each entry (made of n-grams types) in the corpus correspond
to a vector called an <strong>embedding</strong>. To keep descriptions
simple from this point on we just call 1- and 2-grams "words". Top2vec
ensures that vectors of words with similar patterns of usage in the
corpus are close to each other in the embedding space. This embedding
method is known to represent <strong>semantic </strong>(and syntactic)
similarities between words with proximity between their vectors.
Likewise, entries with similar patterns of word usage have proximal
vectors. This is also called a <strong>joint embedding</strong> model
because it contains vectors for two types of <strong>entities</strong>
(full entries and n-grams).<br />
<br />
The model also contains an <strong>index</strong> mapping word types and
entry headings or titles (i.e. index <strong>keys</strong>) to their
respective vectors. As a convention in our index, the keys for words are
always in lowercase and keys for entry titles in uppercase.</p></td>
<td>
<img alt="image" src="https://github.com/user-attachments/assets/3b3d3219-02fb-442c-8aec-b7b64bdfd0a4" />
</td>
</tr>
</tbody>
</table>

## Step 2: domain embeddings calculation (output: domain augmented LM)

<table>
<tbody>
<tr class="odd">
<td><strong>Description</strong></td>
<td><p><strong>Illustration</strong></p>
<p>avg(LM(seed)) -&gt; LM(domain)</p></td>
</tr>
<tr class="even">
<td><p>In our methodology, <strong>knowledge domains</strong> are
defined with a minimal set of manually selected representative
<strong>seeds</strong>. A seed is any key (i.e. a word type or an entry
heading or title) in our model index that is used to define a
domain.</p>
<p>We embed a domain simply by calculating the average of the embeddings
of its seeds stored in our model. A new <strong>domain augmented
language model (DALM)</strong> is formed by union of the LM with these
new domain embeddings and their own keys. The DALM thus contains three
types of entities (for words, for full entries and for domains). Because
of the way embeddings are constructed, semantically related words,
entries and domains are expected to be neighbours in the vector space.
Our distance metric for any two vectors is the cosine of the angle
between them, ranging from -1 (opposite) to 1 (identical), and passing
through 0 (totally unrelated).</p></td>
<td>
<img alt="image" src="https://github.com/user-attachments/assets/727062ed-7663-4b45-a778-e30f1704df91" />
</td>
</tr>
</tbody>
</table>

## Step 3: semantic classification (output: domain assignation)

<table>
<tbody>
<tr class="odd">
<td><strong>Description</strong></td>
<td><p><strong>Illustration</strong></p>
<p>k-nn(entry) --&gt; domain</p></td>
</tr>
<tr class="even">
<td><p>We classify the entries into knowledge domains using a K nearest
neighbours algorithm (k-nn). We call it a "<strong>semantic
k-nn</strong>" because the similarity is measured in the DALM. </p>
<p>One notable characteristic of this classifier is that we assign to
each entry its nearest domain. In other words, the similarity is between
entries and domains, rather than directly between entries and labelled
(i.e. manually pre-classified) entries. This choice simplifies the
algorithm, as we can set k to 1, since there is only one vector for each
domain. But it is arguably less prescriptive and more inductive. In
reality, the predictiveness of the solution is defined in the previous
stage (DALM) albeit confined to the choice of seeds defining each domain
(a mix of references to words and entries). In that sense the semantic
k-nn is <strong>weakly supervised</strong>, since it works from a tiny
proportion (8 domains) of pre-classified entities.</p></td>
<td>
<img alt="image" src="https://github.com/user-attachments/assets/18e4504d-5c9b-4917-9bf2-d212a56f3505" />
</td>
</tr>
</tbody>
</table>

# User interface

KDL developed two web pages or interfaces (keyword search/cluster and semantic search) to interact with the dataset, the domains and the language model. 

## Keyword search and clusters 

The keyword search web page allows users to find entries by their heading, their subject terms (extracted by Knowledge Project) or their domain (assigned by KDL via step 3 in the process outlined above). Content of the entries are displayed in the right column. 

* [Web page](https://kingsdigitallab.github.io/eb-pre/kwsearch.html)
* [Documentation](https://github.com/kingsdigitallab/eb-pre/wiki/Keyword-Search)

### Examples of use
The figure below illustrate the use of this interface for the analysis of the classification of
SCRIPTURE, HOLY and IRELAND entries under _philosophy_ and _sacred_history_ domains respectively.
<img alt="image" src="https://github.com/user-attachments/assets/7a97faa0-b821-478e-926e-e4b51a538bdb" />

The figure below illustrate the use of this interface for the analysis of Lexical Diversity of _natural_history_
domain and one of the entries (SERPENTS) assigned to this domain.
<img alt="image" src="https://github.com/user-attachments/assets/02541c49-011c-4d1a-b084-3e8182d39499" />

## Semantic search 

The semantic search web page allows users to interact directly with a copy of the language model. This copy was heavily compressed for the web, which slightly degrades its quality. One can type a word (in lowercase) or an entry heading (in UPPERCASE) to retrieve the semantically closest entries and words. A click on any result will trigger a new query. This interface lets users break free from the pre-defined domains and interrogate the dataset for any frequent terms, whether they are high level categories of knowledge, specific concepts or actual persons or places. 

* [Web page](https://kingsdigitallab.github.io/eb-pre/semsearch.html?q=medicine&l=25&ml=10000)
* [Documentation](https://github.com/kingsdigitallab/eb-pre/wiki/Semantic-Search)  