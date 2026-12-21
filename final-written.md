# Final Exam Solution

### Problem 1a

`brown_cfd[w]` is a `FreqDist` containing the counts of tokens occurring immediately after `w`.

`brown_cfd[w1][w2]` is the number of times `[w2]` occurs immediately after `[w1]`. Equivalently, it is the count of the bigram `(w1, w2)`.

### Problem 1b

`brown_char_cfd` is a `ConditionalFreqDist` describing the _character-level_ bigram counts in the Brown corpus. That is, `brown_char_cfd[a][b]` is the number of times the _character_ `b` occurs after the _character_ `a` in the Brown corpus.

There are two differences between `brown_char_cfd` and `brown_cfd`:
- `brown_cfd` uses the default tokenization of the Brown corpus, where most tokens are words, numbers, or punctuation marks; `brown_char_cfd` treats every character of the Brown corpus as a separate token
- `brown_char_cfd` is created from the entire Brown corpus, while `brown_cfd` only includes the first 200 tokens of the Brown corpus.

### Problem 2b

The data on repetitions are as follows.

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
