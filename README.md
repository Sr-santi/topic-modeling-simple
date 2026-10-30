# Challenge 2

Topic modeling of Mauricio Macri's speeches with LDA, then naming each topic two ways and comparing them.

## Task

From *NLP Avanzado: Reto II* (Bourbaki):

1. Fit LDA on the speeches.
2. Name each topic from the weights of its top words, as in class (`modulo2/lda.ipynb`).
3. Name each topic by sending an LLM the speeches where that topic weighs most.
4. Compare the two sets of names.

## Data

[`contepablod/NLP_Bourbaki` › `Semana2/Data/MM`](https://github.com/contepablod/NLP_Bourbaki/tree/master/Semana2/Data/MM). 663 speeches, one `.txt` each, Spanish, 4.3 MB. File name is `MM_<mm>_<dd>_<yyyy>_<n>.txt`.

| year | speeches |
|---|---:|
| 2015 | 17 |
| 2016 | 178 |
| 2017 | 174 |
| 2018 | 152 |
| 2019 | 142 |

Smallest file 178 bytes, largest 40 KB. Speeches carry stage notes such as `(APLAUSOS)`. 4 files repeat another file's text, which leaves 659 distinct speeches.

## Setup

```bash
uv sync
mkdir -p data/MM && cd data/MM
gh api repos/contepablod/NLP_Bourbaki/contents/Semana2/Data/MM --jq '.[].download_url' \
  | xargs -n 50 -P 8 curl -sSf --remote-name-all
```

`data/` is gitignored. For the LLM step, put the OpenRouter key in `challenge_2/.env`:

```bash
OPENROUTER_API_KEY=your-key
```
