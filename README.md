# misconception-llm

A small notebook exploring **LLM-based misconception detection** in
introductory statistics — a domain-specific use of LLMs that doesn't show
up in generic prompt-engineering tutorials.

The point of this repo is not to build a product. The point is to demonstrate
what an EdTech-aware approach to LLM classification looks like, and where it
diverges from "ask GPT if the answer is wrong."

---

## What's in here

```
misconception-llm/
├── data/
│   └── student_responses.csv    # 15 hand-labeled synthetic responses
├── notebooks/
│   └── misconception_detection.ipynb
├── taxonomy.md                  # the misconception taxonomy + sources
├── requirements.txt
├── .env.example
└── LICENSE
```

The notebook walks through three things:

1. **A taxonomy of misconceptions** drawn from the statistics-education
   literature (Garfield, delMas, Castro Sotos and colleagues), not invented
   for the demo. `taxonomy.md` documents the source per category.

2. **Two prompting approaches**:
   - *Naive* — "is this answer correct?" (binary, throws away the
     instructional signal a teacher actually needs)
   - *Structured* — classify into the taxonomy AND extract an evidence
     span AND output a confidence (the things that make output usable to
     a teacher)

3. **An evaluation** on the 15 labeled examples: where the structured
   approach succeeds, and the failure modes that need design attention
   beyond a better prompt.

---

## Why this matters for the field

A general-purpose LLM application book will tell you to use JSON mode,
few-shot prompting, and structured output. That's not wrong. What it
doesn't tell you is what *to put inside* the structure when the use case
is education:

- **Why an evidence span**, not just a label — teachers don't trust a
  classifier that won't show its receipts.
- **Why a confidence score**, not just a top-1 prediction — the system
  has to know when to route to the teacher instead of acting alone.
- **Why a taxonomy from the literature**, not from your imagination — the
  pedagogical research on common misconceptions is decades old; ignoring
  it is wasteful and produces categories teachers don't recognize.
- **Why "compound misconceptions" are real** — students often exhibit
  more than one error in the same answer, and single-label classifiers
  silently lose half the signal.

The notebook makes each of these points concrete with code and shows where
the simple version breaks.

---

## Run it

```bash
python -m venv .venv
source .venv/bin/activate          # on Windows: .venv\Scripts\activate
pip install -r requirements.txt
cp .env.example .env                # add your OPENAI_API_KEY
jupyter lab notebooks/misconception_detection.ipynb
```

If you don't want to run it, the notebook is readable as-is on GitHub —
the markdown cells walk through the design choices in order.

---

## Companion repo

A working RAG-based tutor lives at
[Alchemist-nula/edutor-rag](https://github.com/Alchemist-nula/edutor-rag).
Both repos are prototypes for an upcoming Packt book on AI Learning Agents.

## License

MIT.
