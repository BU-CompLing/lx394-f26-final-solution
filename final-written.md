# Final Exam Solution

### Problem 1a

`brown_cfd[w]` is a `FreqDist` containing the counts of tokens occurring immediately after `w`.

`brown_cfd[w1][w2]` is the number of times `w2` occurs immediately after `w1`. Equivalently, it is the count of the bigram `(w1, w2)`.

### Problem 1b

`brown_char_cfd` is a `ConditionalFreqDist` describing the _character-level_ bigram counts in the Brown corpus. That is, `brown_char_cfd[a][b]` is the number of times the _character_ `b` occurs after the _character_ `a` in the Brown corpus.

There are two differences between `brown_char_cfd` and `brown_cfd`:
- `brown_cfd` uses the default tokenization of the Brown corpus, where most tokens are words, numbers, or punctuation marks; `brown_char_cfd` treats every character of the Brown corpus as a separate token
- `brown_char_cfd` is created from the entire Brown corpus, while `brown_cfd` only includes the first 200 tokens of the Brown corpus.

### Problem 2a

The Voynich Corpus looks a lot less Zipfian than the _1984_ corpora.

#### Voynich Corpus
![Zipf plot for the Voynich corpus (R^2 = -.785)](plots/voynich.png)

#### 1984 English Corpus
![Zipf plot for the 1984 (en) corpus (R^2 = .590)](plots/orwell_en.png)

#### 1984 Hungarian Corpus
![Zipf plot for the 1984 (hu) corpus (R^2 = .974)](plots/orwell_hu.png)

### Problem 2b

| Corpus      | # of Repetitions | Length    | % Repetitions |
|-------------|------------------|-----------|---------------|
| Brown       | 6,166            | 1,161,192 | 0.531%         |
| Voynich | 6,444 | 137,320 | 4.693% |
| _1984_ (en) | 16 | 118,424 | 0.014% |
| _1984_ (hu) | 27 | 98,426 | 0.027% |

Sophie calculated these data using the following code:
```python
def repetitions(corpus): 
    """ Counts the number of repetitions in a corpus """
    n_repetitions = 0
    prev_word = None
    for w in corpus:
        if w == prev_word:
            n_repetitions += 1
        prev_word = w
    return n_repetitions

# Compute the repetition data
corpus_names = ["Voynich", "1984 (en)", "1984 (hu)"]
corpora = [voynich.words(), orwell_en, orwell_hu]
for name, corpus in zip(corpus_names, corpora):
    n_reps = repetitions(corpus)
    length = len(corpus)
    percentage = n_reps / len(corpus) * 100
    print(f"Corpus: {name}, Repetitions: {n_reps}, Length: {length}, Percentage: {percentage:.3f}%")
```

### Problem 2c

In general, character-level frequencies are not very Zipfian in either the Voynich corpus or the _1984_ corpora.

#### Voynich Corpus
![Character-level Zipf plot for the Voynich corpus (R^2 = .170)](plots/voynich_char.png)

#### 1984 English Corpus
![Character-level Zipf plot for the 1984 (en) corpus (R^2 = -.042)](plots/orwell_en_char.png)

#### 1984 Hungarian Corpus
![Character-level Zipf plot for the 1984 (hu) corpus (R^2 = .173)](plots/orwell_hu_char.png)

### Problem 2d

| Corpus      | Conditional Character Entropy |
|-------------|-------------------------------|
| Brown       | 3.41                          |
| Voynich     | 2.21                          |
| _1984_ (en) | 3.31                          |
| _1984_ (hu) | 3.58                          |

Sophie calculated these data using the following code:
```python
# Feel free to write code to help you solve this problem.
def char_cfd(corpus):
    """ Gets character-level conditional frequencies """
    chars = " ".join(corpus).lower()
    char_bigrams = nltk.bigrams(chars)
    return ConditionalFreqDist(char_bigrams)

    
def entropy(corpus):
    """ Calculates the conditional character entropy of a corpus """
    cfd = char_cfd(corpus)
    return final.cond_entropy(cfd)


# Calculate conditional character entropies
for name, corpus in zip(corpus_names, corpora):
    print(f"{name}: entropy={entropy(corpus):.2f}")
```

### Problem 2e

| Brown     | Voynich | _1984_ (en) | _1984_ (hu) |
|-----------|---------|-------------|-------------|
| qu: 0.981 | qo: 0.974 | qu: 1.000 | wi: 0.989 |
| ve: 0.651 | ch: 0.822 | âc: 1.000 | cs: 0.587 |
| he: 0.479 | sh: 0.634 | ve: 0.729 | ül: 0.575 |
| ze: 0.444 | dy: 0.536 | ze: 0.578 | ít: 0.471 |
| ke: 0.335 | ai: 0.460 | ju: 0.547 | xu: 0.440 |
| ju: 0.317 | he: 0.454 | he: 0.470 | gy: 0.377 |
| be: 0.308 | pc: 0.433 | be: 0.342 | fe: 0.368 |
| th: 0.307 | in: 0.430 | th: 0.329 | ha: 0.356 |
| jo: 0.281 | ii: 0.412 | ke: 0.308 | va: 0.292 |
| in: 0.259 | fc: 0.364 | in: 0.305 | be: 0.287 |

Sophie calculated these data using the following code:

```python
from nltk.probability import FreqDist

def most_predictable_bigrams(corpus, n=10):
    cfd = char_cfd(corpus)

    # Put conditional probabilities into one dict
    cond_probs = dict()
    for a in cfd:
        total = cfd[a].N()
        cond_probs |= {a + b: c / total for b, c in cfd[a].items()}

    # Filter out non-alphanumeric bigrams
    cond_probs = FreqDist({k: v for k, v in cond_probs.items() if k.isalpha()})
    return cond_probs.most_common(n)


# Get 10 most predictable bigrams
for name, corpus in zip(corpus_names, corpora):
    print(name)
    print(", ".join(f"{bigram}: {count:.3f}" for bigram, count in
                    most_predictable_bigrams(corpus)))
```

### Problem 2f

Of the ten most predictable character-level bigrams in English, only two are digraphs: ⟨qu⟩ and ⟨th⟩. In Hungarian, two are digraphs: ⟨cs⟩ and ⟨gy⟩. Therefore, it seems that most of the predictable character-level bigrams are _not_ digraphs.
