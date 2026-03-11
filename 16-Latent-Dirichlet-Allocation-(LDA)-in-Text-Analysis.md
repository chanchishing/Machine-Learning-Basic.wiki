## Latent Dirichlet Allocation (LDA) in Text Analysis

Latent Dirichlet Allocation (LDA) is a Generative Probabilistic Model used for **Topic Modeling**. Unlike Linear Discriminant Analysis (which is supervised), Latent Dirichlet Allocation is an **unsupervised** learning technique used to discover hidden semantic structures (topics) within a large collection of documents.

[note: not to confuse with Linear Discriminant Analysis. Both are Generative Models, but Linear LDA is for supervised classification, whereas Latent LDA is for unsupervised topic discovery.]

### Text Preprocessing

Before the model can learn, raw text data (which is symbolic and unstructured) must be converted into numerical inputs. The standard pipeline involves:

- **Tokenization:** Splitting documents into individual semantic units (tokens/words).
- **Stop Word Removal:** Filtering out common words that carry little semantic weight (e.g., "the", "is", "and").
- **Normalization:** Lowercasing, stemming (chopping word ends), or lemmatization (converting to root form) to unify the vocabulary.

**The Term-Document Matrix**
Once preprocessed, the corpus is represented as a matrix where rows are documents ($d$) and columns are unique words ($v$). Each cell contains the count of how many times a term appears in a document. This is known as a "Bag of Words" representation, as it preserves word counts but ignores grammatical structure and word order.

### How LDA Models Text (The Generative Story)

LDA assumes that documents are **mixtures of topics**, and topics are **distributions over words**. It posits a "Generative Story"—an imaginary probabilistic process by which documents are created:

1.  **Topics:** There exist $K$ topics, where each topic $k$ is a distribution over the vocabulary, $\beta_k$ (e.g., a "Sports" topic has high probability for words like "game", "team").
2.  **Document Topic Proportions:** For each document $d$, we choose a distribution of topics $\theta_d$ (e.g., Document $A$ is 60% Sports, 40% Business).
3.  **Word Generation:** For every word position $n$ in document $d$:
    - Choose a topic assignment $z_{d,n}$ based on the document's topic distribution $\theta_d$.
    - Choose the actual word $w_{d,n}$ from that topic's word distribution $\beta_{z_{d,n}}$.

Mathematically, the joint probability of the hidden variables (topics, proportions) and observed variables (words) is:

$$ P(W, Z, \theta, \beta | \alpha, \eta) = \prod_{k=1}^K P(\beta_k|\eta) \prod_{d=1}^M P(\theta_d|\alpha) \left( \prod_{n=1}^{N_d} P(z_{d,n}|\theta_d) P(w_{d,n}|z_{d,n}, \beta) \right) $$

### How LDA Learns (Inference)

In reality, we only observe the documents and words ($W$). We do not know the topics, proportions, or assignments. The goal of LDA learning is to **reverse engineer** the generative process using Bayes' Theorem to infer the posterior probability:

$$ P(\theta, Z, \beta | W, \alpha, \eta) = \frac{P(\theta, Z, \beta, W | \alpha, \eta)}{P(W | \alpha, \eta)} $$

Similar to Linear LDA, the denominator $P(W)$ (the probability of seeing these exact words across all documents) is intractable to calculate directly. Therefore, we use approximation algorithms like **Gibbs Sampling**.

The algorithm iterates through every word in the corpus and asks: *"Given the current topic assignments of all other words, which topic is this specific word most likely to belong to?"*

It updates the topic assignment $z$ for a word $w$ in document $d$ based on two criteria:
1.  **Prevalence of the word in the topic:** How often does word $w$ appear in topic $k$?
2.  **Prevalence of the topic in the document:** How dominant is topic $k$ in document $d$?

$$ P(z_{d,n}=k | \dots) \propto (n^{(d)}_{k} + \alpha) \times \frac{v^{(k)}_{w} + \eta}{\sum_w v^{(k)}_{w} + V \eta} $$

By repeating this process, the model converges, clustering words that frequently co-occur into coherent topics.