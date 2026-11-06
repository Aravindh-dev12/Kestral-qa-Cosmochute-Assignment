# Kestrel KR-1 question answering

A small command-line tool that answers engineering questions about the Kestrel KR-1
rover (fictional) using only the files in this pack.

Every answer:

- uses only **released** information (no drafts, no superseded revisions)
- uses only what the **asking user is allowed to see**
- shows a **source** (requirement ID, or document ID and revision) for every line
- says **"I don't know"** when the answer isn't in that user's data

It runs **fully offline** by default. If you add a Gemini API key, it also uses
Gemini to understand vague wording and to answer in normal sentences. If Gemini
fails for any reason, it quietly falls back to the offline answer.

---

## 1. Set it up locally

You need **Python 3.10 or newer**. Check with:

```
python --version
```

(On macOS/Linux you may need `python3` instead of `python` in every command below.)

**Step 1: unzip and open a terminal in the folder**

```
cd kestrel-qa
```

**Step 2: create a virtual environment (recommended, keeps things clean)**

Windows (PowerShell or cmd):
```
python -m venv .venv
.venv\Scripts\activate
```

macOS / Linux:
```
python3 -m venv .venv
source .venv/bin/activate
```

If PowerShell refuses to run the activate script, run this once and try again:
`Set-ExecutionPolicy -Scope CurrentUser RemoteSigned`

**Step 3: install the two libraries** (one reads PDFs, one reads Word files)

```
python -m pip install -r requirements.txt
```

(`python -m pip` works even on machines where a security policy blocks `pip.exe`.)

That's it. Nothing else to install: SQLite is built into Python.

---

## 2. Ask a question

One question (this is the format from the assignment brief):

```
python ask.py --user u_anika "What is the verification method for KR-PWR-042?"
```

```
- KR-PWR-042 (Payload inrush limit) is verified by Test. [1]

Sources:
  [1] KR-PWR-042 Rev B
```

Chat mode: leave out the question, then keep asking until you type `exit`.

```
python ask.py --user u_anika
Signed in as Anika Rao (general), offline. Type 'exit' to stop.

Ask: whats the torqe for wheel hub bolts
- s5 Fastener torque table, F-24: Location: Wheel hub; Thread: M4; Grade: A4-80; Torque (Nm): 3.5 [1]
...
```

**Users** (from `data/users.json`):

| User | Name | Can see |
|---|---|---|
| `u_anika` | Anika Rao, Mechanical Engineer | general |
| `u_rahul` | Rahul Menon, Payload Systems Lead | general + restricted (ORCHID) |

Try the same question as both users to see access control working:

```
python ask.py --user u_anika "What is the ORCHID payload mass allocation?"
python ask.py --user u_rahul "What is the ORCHID payload mass allocation?"
```

**Options**

| Option | What it does |
|---|---|
| `--offline` | Don't use Gemini, even if a key is set |
| `--json` | Print the answer and sources as JSON |
| `--debug` | Show the search scores (useful to see why something matched) |

---

## 3. Optional: turn on Gemini

1. Get a free key at https://aistudio.google.com/apikey
2. Copy the sample file and put your key in it:

   Windows:
   ```
   copy .env.example .env
   ```
   macOS / Linux:
   ```
   cp .env.example .env
   ```
3. Open `.env` and fill in `GEMINI_API_KEY=your-key`.
4. Run `ask.py` exactly as before. Chat mode will say "Gemini on".

`.env` is in `.gitignore`, so the key is never committed. You can also set
`GEMINI_API_KEY` as a normal environment variable instead; that takes priority over `.env`.

**What Gemini is sent:** the question (to turn it into search keywords), and the
passages this user is already allowed to see. Restricted, draft and superseded
content is filtered out before Gemini is called. Every Gemini answer must cite those
passages; an answer without a valid citation is thrown away and the offline answer is
used instead.

---

## 4. Run the evaluation

```
python eval/run_eval.py --offline      # writes eval/results.md
python eval/run_eval.py                # with a Gemini key: writes eval/results_gemini.md
```

`eval/questions.csv` has 20 questions covering both users: exact IDs, the right
revision, tables in PDF and Word, meaning-based wording, access control, drafts, the
planted instruction in the Word file, and questions with no answer.

Each answer is checked for text it must contain, text it must NOT contain (old
revision values, restricted values), the expected sources, and a leak check that
works out what the user may see directly from the CSVs and fails if any cited
source is outside that.

**Offline result: 18 / 20.** The two failures (Q02 "how heavy can the whole thing be",
Q20 "how fast can it send data back") are vague wordings I kept in on purpose. They
show where offline search stops and where Gemini is meant to help.

---

## 5. How it works

```
data/*.csv + docs/*.pdf + docs/*.docx
          |
     build_db.py   loads everything into SQLite in memory (~50 ms, every run)
          |
       ask.py      1. creates views with only this user's groups + status Released
                   2. exact IDs (KR-PWR-042, KR-ICD-MECH-001, F-25) -> straight lookup
                   3. otherwise full-text search + synonyms + spelling fix
                   4. offline: show the matching rows with sources, or "I don't know"
                      Gemini:  answer from those rows only, citations checked
```

| File | What it does |
|---|---|
| `ask.py` | The command-line tool. Per-user views, ID lookup, search, answer. |
| `build_db.py` | Loads the CSVs and the released documents into SQLite. |
| `readers.py` | Splits PDFs and Word files into sections and table rows. Drops text aimed at AI assistants. |
| `gemini.py` | Optional Gemini calls (keywords + cited answer). Standard library only. |
| `synonyms.csv` | Small engineering vocabulary (moon -> lunar, bolt -> fastener...). |
| `.env.example` | Sample settings file for the Gemini key. |
| `eval/` | Test questions, the runner and the results. |
| `data/`, `docs/` | The pack as provided, unchanged. |
| `DESIGN_NOTE.md` | Design choices, weak spots, and how this would run in production. |
| `AI_TOOLS.md` | AI tools used to build this. |

---

## 6. Troubleshooting

| Problem | Fix |
|---|---|
| `python` not found | Install Python 3.10+ from python.org (tick "Add to PATH"), or try `py` / `python3` |
| `No module named pypdf` / `docx` | Activate the virtual environment, then `python -m pip install -r requirements.txt` |
| `pip.exe was blocked by your organization` | Use `python -m pip ...` instead of `pip ...` |
| `no such module: fts5` | Your Python's SQLite lacks full-text search; install the latest Python from python.org |
| `(Gemini unavailable, using offline answer: ...)` | Key wrong, no internet, quota used, or model retired. The answer still works offline. Check the key, or set `GEMINI_MODEL` in `.env` to a current model |
| `Unknown user` | Use `u_anika` or `u_rahul` |

---

## 7. Sample Questions

python ask.py --user u_anika "What is the verification method for KR-PWR-042?"

python ask.py --user u_anika "What torque for the lander interface bracket?"

python ask.py --user u_anika "What is the parent requirement of KR-PWR-043?"

python ask.py --user u_anika "What is the solar array peak output?"

python ask.py --user u_anika "How much power does the radio use in comms mode?"

python ask.py --user u_anika "What does Rev B say about the camera mast base torque?"

python ask.py --user u_rahul "What data link does the ORCHID payload get?"
