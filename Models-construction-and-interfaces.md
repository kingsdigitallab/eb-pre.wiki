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
<td><p>An input corpus is formed from the text files of all the entries
in the digitised 7th edition. A new <strong>language model (LM)</strong>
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
<td><span class="image placeholder"
data-original-image-src="media/image1.png" data-original-image-title=""
width="2.13772in" height="3.0248in"></span></td>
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
<td><span class="image placeholder"
data-original-image-src="media/image2.png" data-original-image-title=""
width="2.07216in" height="3.38782in"></span></td>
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
<td><span class="image placeholder"
data-original-image-src="media/image3.png" data-original-image-title=""
width="2.00356in" height="2.77636in"></span></td>
</tr>
</tbody>
</table>

# User interface

Figure that could be added following discussion of classification of
SCRIPTURE, HOLY entry.

> <span class="image placeholder" original-image-src="media/image4.png"
> original-image-title="" width="4.26413in" height="3.40451in"></span>

Figure that could be added following discussion of LD of natural_history
domain.

<span class="image placeholder" original-image-src="media/image5.png"
original-image-title="" width="4.53536in" height="3.69771in"></span>
