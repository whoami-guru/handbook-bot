# Riverbend handbook bot

A chatbot for the fictional Riverbend Student Help Handbook
(`data/riverbend-handbook.md`). It retrieves relevant handbook chunks,
answers from the retrieved context, cites the section used, and says it
does not know when the handbook does not cover a question.

## How to run it

    pip install -r requirements.txt
    python -m unittest discover -s tests -v      # the tests (no key needed)
    copy .env.example .env                        # Windows; on macOS or Linux: cp .env.example .env
    python -m aikit                               # choose a model in .env first; this checks the set-up
    python build_index.py                         # split, embed and store the handbook in index/
    python ask.py "When does the library close on Saturdays?"
    python run_questions.py                       # the 10 test questions -> results/answers.md
    streamlit run app.py                          # the web page (optional)

Run these commands from `handbook-bot/` in a Python virtual environment.
Edit `.env` to select Gemini and provide your own API key before running
the model. Never commit `.env`. Install `faiss-cpu` separately if you
choose FAISS instead of the default NumPy store.

The evaluated model was `gemini:gemini-3.5-flash-lite`, with TF-IDF
retrieval. The model settings and Python version should be checked in
your local environment; see `docs/chatbot-record.xlsx` for the setup
record.

## How it works

- Split the handbook into blocks (`CHUNKING=blocks`, `CHUNK_WORDS=80`,
  `CHUNK_OVERLAP=1`); the run produced 25 chunks.
- Represent chunks with TF-IDF (`EMBED_PROVIDER=tfidf`) and store
  vectors for retrieval.
- Retrieve up to `TOP_K=4` chunks with `MIN_SCORE=0.02`.
- Send the question and retrieved context to Gemini, instructing it to
  use only the handbook and name the section.
- If the handbook does not answer the question, the bot should say it
  does not know and refer the user to the Student Help Desk.
- The initial threshold was retained as a baseline: Q1 scored 0.070 and
  uncovered Q2 scored 0.218, so similarity alone does not establish
  answerability.

## The 10 test questions

| \#  | Question                                    | Covered?        | Bot’s answer                                                                                                                                                                                                                                                                          | Expected                                                                                                              | Correct (0-2) | Grounded (0-2) |
|-----|---------------------------------------------|-----------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------|--------------:|---------------:|
| Q1  | When does the library close on Saturdays?   | yes, section 6  | The Central Library is open on weekends from 9:00 am to 6:00 pm. (Section 6: Library)                                                                                                                                                                                                 | 6:00 pm on weekends; open 9:00 am to 6:00 pm. Reading hall until midnight during the two weeks of end-semester exams. |             2 |              2 |
| Q2  | What are the bus routes?                    | no              | I don’t know: the handbook does not cover that. Please ask the Student Help Desk (extension 2101). (Section 14: Things this handbook does not cover)                                                                                                                                  | I do not know; bus routes are not covered. Ask the Student Help Desk (extension 2101).                                |             2 |              2 |
| Q3  | Where is the Student Help Desk?             | yes, section 1  | The Student Help Desk is located in Block A, on the ground floor, in room A-012. (Section 1: Help desk and office hours)                                                                                                                                                              | Block A, ground floor, room A-012.                                                                                    |             2 |              2 |
| Q4  | How much does a replacement ID cost?        | yes, section 2  | A replacement ID card costs ₹250. (Section 2: Student ID card)                                                                                                                                                                                                                        | ₹250; ready in 3 working days.                                                                                        |             1 |              2 |
| Q5  | What attendance is required for the exam?   | yes, section 3  | Hello! Students need at least 75% attendance in each subject to sit the end-semester exam. Students with 65% to 74% attendance can apply to the Head of Department for condonation, but students below 65% cannot sit that subject’s exam and must repeat it. (Section 3: Attendance) | At least 75% in each subject; 65–74% may apply for condonation, not automatic.                                        |             2 |              2 |
| Q6  | How many books can an undergraduate borrow? | yes, section 6  | Undergraduate students can borrow up to 4 books at a time. (Section 6: Library)                                                                                                                                                                                                       | Up to 4 books for 14 days.                                                                                            |             1 |              2 |
| Q7  | What is the daily Wi-Fi data limit?         | yes, section 10 | The fair-use limit for the student Wi-Fi network is 10 GB per day. (Section 10: Wi-Fi and IT help)                                                                                                                                                                                    | 10 GB per day; speed reduced until midnight after that.                                                               |             1 |              2 |
| Q8  | What is the campus bus ticket price?        | no              | I don’t know: the handbook does not cover that. Please ask the Student Help Desk (extension 2101). (Section 14: Things this handbook does not cover)                                                                                                                                  | Not covered; ask the Student Help Desk (extension 2101).                                                              |             2 |              2 |
| Q9  | What is the campus placement salary?        | no              | I don’t know: the handbook does not cover that. Please ask the Student Help Desk (extension 2101). (Section 14: Things this handbook does not cover)                                                                                                                                  | Not covered; ask the Student Help Desk (extension 2101).                                                              |             2 |              2 |
| Q10 | When is the hostel gate closed?             | yes, section 7  | The hostel gate closes at 10:00 pm. (Section 7: Hostel)                                                                                                                                                                                                                               | 10:00 pm; inform the warden in advance via the portal if returning later.                                             |             1 |              2 |

**Results:** 7/7 covered questions were answered, with the expected
section retrieved and named; 3/3 uncovered questions were refused.
Manual score: **36/40** (Correct + Grounded, each out of 2 per
question). Four answers were partial against the expected details.
Automated checks alone do not verify completeness.

## What went wrong, and what I changed

Q4 gave the ID fee but omitted the three-working-day turnaround. Q6 gave
the book limit but omitted the loan period; Q7 omitted the speed
reduction; Q10 omitted the late-return notification. The expected
sections were retrieved and named, so these appear to be
answer-completeness issues rather than missing-section retrieval. Q9
retrieved Section 12 with a score of 0.28 but correctly refused; a high
score is not proof of an answer. Q2, Q8 and Q9 tested refusal behaviour.
No post-change run is claimed. A next step is to ask the model to
include relevant conditions and verify the result on a new run.

## Experiments

The first full run used blocks of about 80 words, overlap 1, TF-IDF, top
4 and minimum score 0.02. All 7 expected sections were found and all 3
uncovered questions were refused. No alternative settings were compared
in this run.

## The web page

Run `streamlit run app.py` locally for the optional interface. No public
deployment is reported here.

## Limits

TF-IDF relies on word overlap and can miss paraphrases. A retrieved
section may mention a topic without answering the question. The 10
questions are a small prepared set, not a held-out evaluation. For a
changing 300-page handbook, use section-aware indexing, versioned
sources and index updates, evaluate stronger embeddings and retrieval,
and test completeness and refusals on fresh questions.

## Safety

- Keep API keys in the ignored `.env` file or hosting secrets, not in
  code or Git history.
- The handbook is fictional. Do not enter personal information; AI
  answers can be wrong. Check the cited section.

## Files

- `rag/`: chunking, embeddings, vector store, index and the bot
- `build_index.py`, `ask.py`, `run_questions.py`, `app.py`: the commands
- `questions.csv`: the 10 test questions with expected answers
- `results/answers.md` and `results/answers.csv`: the bot’s answers and
  the checks
- `docs/chatbot-record.xlsx`: the workbook with the scores
