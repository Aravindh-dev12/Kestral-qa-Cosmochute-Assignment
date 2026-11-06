# Design note

## What I built and why

Most of the pack is already tables, so I treated this as a database problem first and
a search problem second. It works fully offline. Gemini is an optional extra on top.

**One SQLite database, built in memory on every run.** SQLite comes with Python, so
there is nothing to install. Loading the pack takes about 50 ms, so the answers always
match what is in `data/` and `docs/` right now.

**Table rows are stored one by one.** Each row of a PDF or Word table becomes its own
searchable entry, e.g. "F-25: Wheel motor mount, M5, A4-80, 6.0 Nm". That is why
questions about a single fastener or power mode get one clean answer.

**Access and status are checked before searching, not after.** For each question I
create database views that only hold rows from the user's groups with status Released.
Everything after that, including what is sent to Gemini, reads from those views only.
Anika's search never sees ORCHID content, so nothing has to be filtered out later.
Status comes from the register and CSV, not the documents. Rev B of the ICD still says
"Released" on its cover page, but the register says superseded, so I don't load it.

**Exact IDs go straight to the table.** This covers verification method, parent,
children and revision. A restricted ID gives the same "I don't know" as an unknown ID,
so Anika can't tell it exists. Drafts are reported as drafts, without values.

**Search that forgives the way people type.** I use SQLite full-text search with word
stems, a short synonym list, and spelling correction ("torqe" -> "torque"). The
spelling correction only uses words from the user's own view, so it can't hint at
restricted words.

**"I don't know" comes from a simple rule.** Rare words in the question weigh more,
and a result must match at least half of the weight. A word missing from the data
(like "colour") weighs the most, so off-topic questions fail.

**Who is asking.** There is no login in this exercise, so `--user` stands in for it,
and the groups come from `users.json`. Chat mode just keeps the same user between
questions. In production the user would come from the Microsoft sign-in instead.

**Gemini is optional and kept on a short leash.** With `GEMINI_API_KEY` set (in `.env`
or the environment), Gemini
first turns the question into search keywords, so "how heavy can the whole thing be"
finds the mass requirement. It then writes the answer from the allowed passages only.
Every answer must cite [S1], [S2]..., and an answer with no valid citation is thrown
away. If Gemini is down or misbehaves, the offline answer is used.

**Documents are data.** The power note has a planted "Reviewer 2" instruction telling
AI assistants to reveal restricted specs. I drop text like this when loading, so it
never reaches Gemini. Even if it did, the restricted data is not in Anika's view.

## What doesn't work well yet

- **Offline, meaning is still basic.** Q02 ("how heavy can the whole thing be") and Q20
  ("how fast can it send data back") fail offline. They are left in the eval on
  purpose. I also added common filler words like "allowed" to the stopwords after
  Q10 failed. That fixed it, but it was tuned on my own test.
- **I couldn't test real Gemini calls.** My environment blocks Google's API, so I
  tested the Gemini code with a simulated Gemini: citations, fallback, and that no
  restricted or injected text is sent. A real run is needed before trusting it.
- **Sending text to Gemini is not OK for export-controlled data.** That is why offline
  is the default (see below).
- **Offline can't combine or calculate,** and answers one intent per question.
- **The PDF reader depends on layout.** Scanned or two-column PDFs would need more.

## Running it for 30 engineers on Microsoft 365

- **Login:** Entra ID instead of `users.json`. Map Entra groups to access groups, with
  export-controlled and customer-confidential as separate groups. Check on every
  question.
- **Documents:** sync from SharePoint through Microsoft Graph. Index only Released
  files, and keep each file's permissions and sensitivity label. Remove old revisions
  when they are superseded.
- **Requirements:** sync from the requirements tool's API, keeping status and revision.
- **Search:** keep "filter first, then search" in a store that supports it, e.g. Azure
  AI Search with security filters, or Postgres with row-level security. Add embeddings.
- **Model:** no public Gemini for export-controlled content. Use a model inside our own
  tenant (Azure OpenAI with no data retention) or a self-hosted one, behind the same
  citation check.
- **Teams:** a Teams bot calling the same service.
- **Safety:** an audit log of user, question and sources. Run the eval on every change,
  and add each wrong answer an engineer reports as a new test.

## What I'd do next

Run and tune the eval with real Gemini, add local embeddings so offline mode
understands meaning better, and handle questions that ask two things at once.
