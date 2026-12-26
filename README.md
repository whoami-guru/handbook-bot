# Riverbend handbook bot

_Replace every line in italics. Keep the headings._

A chatbot that answers questions about the fictional Riverbend Student Help Handbook (`data/riverbend-handbook.md`)
with retrieval-augmented generation: it finds the closest parts of the handbook, answers only from them, names the
section it used, and says it does not know when the handbook has no answer.

## How to run it

```
pip install -r requirements.txt
python -m unittest discover -s tests -v      # the tests (no key needed)
copy .env.example .env                        # Windows; on macOS or Linux: cp .env.example .env
python -m aikit                               # choose a model in .env first; this checks the set-up
python build_index.py                         # split, embed and store the handbook in index/
python ask.py "When does the library close on Saturdays?"
python run_questions.py                       # the 10 test questions -> results/answers.md
streamlit run app.py                          # the web page (optional)
```

_Python version, the model that writes the answers, and its settings._

## How it works

_Five or six lines, with your settings: how the handbook is split (`CHUNKING`, `CHUNK_WORDS`, `CHUNK_OVERLAP`), the
embedder, the vector store, how many chunks go into the prompt (`TOP_K`), your `MIN_SCORE` and how you chose it, and
the rules in the prompt._

## The 10 test questions

_One row per question, from `results/answers.md` and your scores in the workbook. Shorten long answers with "..."._

| # | Question | Covered? | Bot's answer | Expected | Correct (0-2) | Grounded (0-2) |
|---|---|---|---|---|---|---|
| Q1 | _..._ | _yes, section ..._ | _..._ | _..._ | _..._ | _..._ |

_Totals: covered questions answered correctly, uncovered questions refused, and the total score out of 40._

## What went wrong, and what I changed

_The biggest failures, what caused each one (retrieval or answer: show the evidence), what you changed, and the
result of the next run. If nothing failed, say what you tried that would have caught a failure._

## Experiments

_Optional. The settings you compared (for example two chunkings or two embedders) and what changed in the results._

## The web page

_Optional. The link, a screenshot of a covered answer with its sections open and of an "I don't know" answer, the
model and embedder the online page uses, and a note that a free app may need waking up._

## Limits

_What the bot cannot do well, what the 10 questions cannot show, and what you would change for a real handbook of 300
pages that changes every term._

## Safety

- _No API key in the code or the history: keys live in `.env` (ignored by git) or the host's Secrets._
- _The handbook is fictional. The page asks people not to type personal information, and says that AI can be
  wrong._

## Files

- `rag/`: chunking, embeddings, vector store, index and the bot
- `build_index.py`, `ask.py`, `run_questions.py`, `app.py`: the commands
- `questions.csv`: the 10 test questions with expected answers
- `results/answers.md` and `results/answers.csv`: the bot's answers and the checks
- `docs/chatbot-record.xlsx`: the workbook with the scores
