# AI tools used

- **Claude (Anthropic)**, used as a coding assistant to read the pack, draft the code,
  the evaluation questions and these notes. I reviewed, ran and adjusted everything,
  and chose the design (SQLite views for access control, offline first with optional
  Gemini).

At run time the program uses no AI model by default. Gemini is used only if you set
`GEMINI_API_KEY`.
