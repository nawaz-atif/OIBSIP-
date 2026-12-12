# Autocomplete and Autocorrect NLP Analysis

A reproducible Jupyter Notebook project comparing frequency-based autocomplete
with two spelling-correction approaches. It uses four English Project
Gutenberg books supplied as EPUBs and evaluates predictions on held-out
sentences and shared spelling test examples.

## Objectives

- Inspect and preprocess the actual book texts while preserving sentence
  boundaries and source filenames.
- Compare bigram and trigram next-word models using held-out contexts.
- Compare `pyspellchecker` with a custom Levenshtein-distance corrector.
- Measure exact corrections and false alarms on misspellings and correct-word
  controls.
- Save the analysis charts in `output/`.

## Dataset sources and preparation

The local raw text files were extracted in EPUB reading order from the
user-supplied editions:

| Local filename | Book | Project Gutenberg |
|---|---|---|
| `alice.txt` | *Alice’s Adventures in Wonderland* — Lewis Carroll | [eBook 11](https://www.gutenberg.org/ebooks/11) |
| `sherlock.txt` | *The Adventures of Sherlock Holmes* — Arthur Conan Doyle | [eBook 1661](https://www.gutenberg.org/ebooks/1661) |
| `pride_and_prejudice.txt` | *Pride and Prejudice* — Jane Austen | [eBook 1342](https://www.gutenberg.org/ebooks/1342) |
| `frankenstein.txt` | *Frankenstein; or, The Modern Prometheus* — Mary Wollstonecraft Shelley | [eBook 84](https://www.gutenberg.org/ebooks/84) |

Each supplied EPUB identifies its book as English and public domain in the
USA. Check the individual edition and applicable redistribution terms before
redistributing any source or extracted text. The raw `.txt` files are retained
locally and ignored by Git; the original EPUB archives are not copied into
this project.

To prepare another checkout:

1. Download the same corresponding Project Gutenberg editions from the links
   above, checking the terms for your jurisdiction.
2. Extract each EPUB’s reading-order XHTML text into the matching UTF-8 `.txt`
   filename in `data/raw/`. Exclude the EPUB cover and Project Gutenberg
   metadata/licence block; preserve the book text and sentence punctuation.
3. Keep the four required names exactly as listed in the table. The notebook
   stops with a clear error if any required text file is missing.

The supplied EPUBs were inspected before extraction. No source archive or raw
text is modified by the notebook.

## Project structure

```text
Level_2_Task_5_Autocomplete_Autocorrect/
├── data/
│   ├── raw/                  # local extracted book text; ignored by Git
│   └── processed/            # reserved for optional derived data
├── notebooks/
│   └── Autocomplete_Autocorrect_Analysis.ipynb
├── output/
│   ├── top_20_words.png
│   ├── autocomplete_comparison.png
│   ├── autocorrect_confusion_matrix.png
│   └── model_performance_comparison.png
├── .gitignore
├── README.md
└── requirements.txt
```

## Technologies

Python, pandas, NumPy, NLTK, `pyspellchecker`, scikit-learn, collections,
Matplotlib, Seaborn, Jupyter Notebook, and IPython.

## Environment setup and run

From this project directory:

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python -m ipykernel install --user --name internship-venv-task5 --display-name "Python (Internship .venv)"
python -m nltk.downloader punkt_tab stopwords
python -m jupyter notebook
```

On Windows PowerShell, activate with
`.\.venv\Scripts\Activate.ps1`. Open
`notebooks/Autocomplete_Autocorrect_Analysis.ipynb`, select the
`Python (Autocomplete)` kernel, and run every cell in order. If an NLTK
download fails, install the official `punkt_tab` and `stopwords` packages
through NLTK’s documented data process over verified HTTPS; do not disable TLS
verification. The notebook reports a clear error if required NLTK resources
are unavailable.

## Workflow and algorithms

1. Load and report file sizes, character/word/sentence counts, empty files,
   encodings, and sample text.
2. Normalize tokens and preserve sentence boundaries. Stopwords are removed
   only for exploratory word frequencies, not from autocomplete sequences.
3. Compare a one-word-context bigram and a two-word-context trigram. The
   prefix interface filters next-word suggestions by a partial-word prefix
   and backs off to shorter contexts or training unigram frequency.
4. Split sentences reproducibly into 80% training and 20% testing. N-gram
   counts and the custom correction vocabulary are learned from training
   sentences only.
5. Compare `pyspellchecker` (English dictionary supplemented by training
   frequencies) with a custom edit-distance corrector over the same 25
   misspellings and 25 correctly spelled controls.
6. Save charts for word frequency, autocomplete performance, correction
   action confusion matrices, and model metrics.

## Evaluation metrics

- **Autocomplete:** top-1 accuracy, Precision@3, and Recall@3 over unique
  two-word contexts found in held-out sentences. The expected continuation
  set is formed only from held-out text; top-3 precision and recall use that
  observed set.
- **Autocorrect:** exact correction accuracy on the misspelling set; precision,
  recall, and F1 use exact-reference corrections as true positives, failed
  exact corrections on misspellings as false negatives, unnecessary changes
  to correct controls as false positives, and unchanged controls as true
  negatives. Wrong replacements on misspellings are additionally counted as
  miscorrections.
- **Confusion matrices:** rows indicate the true input type (correctly spelled
  or misspelled); columns indicate whether the algorithm left the input
  unchanged or changed it. These measure correction action, not exact
  replacement quality.
- **Runtime:** average milliseconds per query/word from repeated in-process
  timings on the current machine; these are not portable performance claims.

## Key findings

The values in this section are generated from the executed notebook and the
current local corpus. They are descriptive results for this four-book
experiment, not production-system benchmarks.

- **Corpus:** 4 books, 1,835,221 characters, approximately 335,520 raw lexical
  tokens, and 18,013 sentences. After normalization, the sequence stream has
  335,196 tokens and 14,053 unique tokens. All four files were readable
  UTF-8, and none was empty.
- **Exploratory frequency:** `said` is the most frequent non-stopword with
  1,456 occurrences. This reflects the books’ dialogue and narration, not
  general English usage.
- **Autocomplete:** Bigram performs better on all three reported measures
  across 34,514 held-out two-word contexts: top-1 accuracy 0.178, Precision@3
  0.115, and Recall@3 0.246. Trigram scores are 0.112, 0.089, and 0.102,
  respectively. The lower trigram scores are consistent with more sparse
  two-word contexts in this corpus.
- **Autocorrect:** On the same 25 misspellings and 25 correct controls,
  `pyspellchecker` exactly corrects 22/25 misspellings (0.880 accuracy; 1.000
  precision, 0.880 recall, 0.936 F1) and changes none of the controls. The
  custom method exactly corrects 18/25 (0.720 accuracy; 0.947 precision,
  0.720 recall, 0.818 F1) and unnecessarily changes one correct control.
  The custom method is faster in this run (13.5691 ms/word versus 17.9080
  ms/word), but has lower exact-match performance. These timings are
  environment-specific.
- **Observed error examples:** `pyspellchecker` suggested `dress` for
  `adress` and `with` for `wich`; the custom model returned `relieve` for
  `recieve` and `thief` for `thier`. The custom vocabulary also contains
  `enviroment` and `maintainence`, illustrating how a corpus-derived
  vocabulary can preserve an observed misspelling.

## Limitations

The corpus is small and literary, with older vocabulary and dialogue unlike
modern conversational typing. N-grams have sparse contexts and no deep
semantic or sentence-level understanding. The custom corrector cannot suggest
words outside its training vocabulary; the dictionary-based corrector may
overcorrect valid words or mishandle names and regional spellings. The fixed
spelling test set is small and hand-selected. This project does not assess
personalization, multilingual performance, mobile latency/memory, user
acceptance, or privacy behavior. Production keyboard comparisons are general
feature considerations, not claims about private implementations.
