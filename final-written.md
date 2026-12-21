# Final Exam Solution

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
