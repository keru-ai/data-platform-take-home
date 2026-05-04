# Kepler Data Platform Take-Home

## Getting Started

**Please do not fork this repo or open pull requests against it.** Instead:

1. Clone this repo to your local machine
2. Create a **new, private repository** under your own GitHub account
3. Push your work there
4. Share a link to your repo (or a zip) when you submit

---

## Provenance System for SEC Filings

Kepler builds infrastructure that makes AI trustworthy. Our core principle: **every answer traces to its source**. When our system returns a number or a quote, users need to know exactly where it came from, not "somewhere in Apple's 10-K" but "Apple Inc., Form 10-K (FY2019), Item 1A, paragraph 12."

Your task is to build a data pipeline that ingests SEC 10-K filings and stores them with full provenance, enabling precise citations for any piece of content.

- **Time:** ~3 hours (you have 72 hours to submit)
- **AI tools:** Allowed, but you'll need to explain your decisions in a follow-up call

---

## The Problem

SEC 10-K filings are annual reports that public companies must file. They contain critical information, business descriptions, risk factors, financial data, that analysts and AI systems need to reference precisely.

The challenge: these documents are messy HTML files with inconsistent structure. Your job is to ingest them, parse them into citable units, and build a system where any piece of content can be traced back to its exact source.

---

## Quick Start

### Requirements

- Python 3.11+
- SQLite or PostgreSQL (your choice)

There is no scaffold to install. You'll set up your own project structure (see "Deliverables" below for the expected layout).

---

## What to Build

### 1. Data Ingestion Pipeline

Fetch 10-K filings from the SEC EDGAR API for **5 companies**:

| Ticker | Company | CIK |
| --- | --- | --- |
| AAPL | Apple Inc. | 0000320193 |
| MSFT | Microsoft Corporation | 0000789019 |
| GOOGL | Alphabet Inc. | 0001652044 |
| AMZN | Amazon.com Inc. | 0001018724 |
| NVDA | NVIDIA Corporation | 0001045810 |

For each company, fetch their **most recent 10-K filing**.

**SEC EDGAR API basics:**

```text
# Get company filings list
https://data.sec.gov/submissions/CIK{cik}.json

# Filing documents are linked from there
# You'll need to find the 10-K and fetch the primary document (usually .htm)

# Required: Set a User-Agent header with your email
User-Agent: YourName your@email.com
```

The SEC API has quirks. Figuring it out is part of the exercise, but don't spend more than 30-40 minutes on ingestion. If you get stuck, you can manually download the 5 files and document that in your notes.

---

### 2. Document Parsing

Parse each 10-K into **sections** based on the standard Item structure:

| Item | Title |
| --- | --- |
| 1 | Business |
| 1A | Risk Factors |
| 1B | Unresolved Staff Comments |
| 2 | Properties |
| 3 | Legal Proceedings |
| 4 | Mine Safety Disclosures |
| 5 | Market for Registrant's Common Equity |
| 6 | [Reserved] |
| 7 | Management's Discussion and Analysis (MD&A) |
| 7A | Quantitative and Qualitative Disclosures About Market Risk |
| 8 | Financial Statements and Supplementary Data |
| 9 | Changes in and Disagreements with Accountants |
| 9A | Controls and Procedures |
| 9B | Other Information |
| 10 | Directors, Executive Officers and Corporate Governance |
| 11 | Executive Compensation |
| 12 | Security Ownership |
| 13 | Certain Relationships and Related Transactions |
| 14 | Principal Accountant Fees and Services |

You won't find all items in every filing. Some will be missing or combined. Handle this gracefully.

Within each section, break content into **paragraphs** or another citable unit of your choosing. Each unit needs enough metadata to be precisely cited later.

---

### 3. Provenance-First Data Model

Design a database schema (PostgreSQL or SQLite) that stores:

- **Companies** — basic metadata
- **Filings** — the 10-K documents with filing dates, accession numbers, source URLs
- **Sections** — parsed sections with item numbers and titles
- **Content chunks** — your citable units with precise location metadata

The key requirement: **any chunk of content must be fully traceable to its source**. Given a chunk ID, you should be able to reconstruct exactly where it came from.

---

### 4. Citation API

Build a simple API (FastAPI, Flask, or your preference) with these endpoints:

**`GET /companies`**
List ingested companies.

**`GET /companies/{ticker}/filings`**
List filings for a company.

**`GET /filings/{filing_id}/sections`**
List sections in a filing.

**`GET /sections/{section_id}/chunks`**
List citable chunks in a section.

**`GET /chunks/{chunk_id}`**
Get a chunk with full provenance:

```json
{
  "chunk_id": "aapl-2024-10k-1a-p12",
  "content": "The Company's business, results of operations, and financial condition could be adversely affected by global health concerns...",

  "provenance": {
    "company": {
      "ticker": "AAPL",
      "name": "Apple Inc.",
      "cik": "0000320193"
    },
    "filing": {
      "type": "10-K",
      "fiscal_year": 2024,
      "filed_date": "2024-11-01",
      "accession_number": "0000320193-24-000123",
      "source_url": "https://www.sec.gov/Archives/edgar/data/320193/..."
    },
    "location": {
      "item_number": "1A",
      "item_title": "Risk Factors",
      "section_id": "aapl-2024-10k-1a",
      "chunk_index": 12,
      "char_offset_start": 45023,
      "char_offset_end": 45847
    }
  },

  "citation": {
    "full": "Apple Inc., Annual Report (Form 10-K), Fiscal Year 2024, Item 1A (Risk Factors), ¶12",
    "short": "AAPL 10-K 2024 §1A ¶12"
  }
}
```

**`GET /search?q={query}`**
Basic text search across chunks, returning results with provenance references:

```json
{
  "query": "supply chain risk",
  "results": [
    {
      "chunk_id": "aapl-2024-10k-1a-p12",
      "excerpt": "...global supply chain disruptions could materially impact...",
      "citation_short": "AAPL 10-K 2024 §1A ¶12",
      "relevance_score": 0.87
    }
  ]
}
```

Full-text search is fine. Vector/semantic search is a bonus if you have time but not required.

---

### 5. DESIGN.md (required)

Fill out the provided `DESIGN.md` template. This is an important part of your submission, it's where you explain your thinking.

---

## Deliverables

Your submission should have this structure:

```text
your-submission/
├── README.md           # Setup instructions
├── DESIGN.md           # Your design rationale
├── schema.sql          # Your database schema (or migrations)
├── src/
│   ├── ingest.py       # Fetches filings from SEC
│   ├── parse.py        # Parses 10-Ks into chunks
│   ├── db.py           # Database operations
│   └── api.py          # FastAPI/Flask endpoints
├── requirements.txt
└── data/               # Downloaded filings (if not fetched dynamically)
```

We should be able to run:

```bash
# Setup
pip install -r requirements.txt

# Initialize DB and ingest data
python src/ingest.py

# Start API
python src/api.py

# Test
curl http://localhost:8000/companies
curl http://localhost:8000/chunks/{some_chunk_id}
curl "http://localhost:8000/search?q=supply%20chain"
```

---

## Time Guidance

| Task | Suggested time |
| --- | --- |
| SEC API + ingestion | 30-40 min |
| Parsing logic | 45-60 min |
| Schema design + DB | 30 min |
| API endpoints | 30-45 min |
| DESIGN.md | 20 min |
| Buffer for debugging | 15-30 min |

If ingestion is taking too long, manually download the files and move on. If parsing is painful, handle the common cases and document limitations. A working system with known limitations beats an incomplete "perfect" solution.

---

## What We Look For

- A working pipeline we can run
- A schema that actually supports full provenance, any chunk traces to its exact source
- Sensible handling of real-world document messiness
- Clean, readable code with reasonable error handling
- Clear thinking in DESIGN.md, especially around tradeoffs

## What We Don't Look For

- Perfect parsing of every 10-K edge case
- Production-ready deployment
- Comprehensive test coverage
- Vector search or ML

---

## What Happens Next

After you submit, we'll schedule a **30-45 minute call** to:

- Walk through your implementation
- Discuss your schema and parsing decisions
- Explore edge cases: "What if a section spans multiple HTML files?" / "How would you handle amended filings?"
- Talk about how you'd extend this

This is a conversation, not an interrogation. We want to see how you think about data problems.

---

## FAQ

**What database should I use?**
SQLite is fine for this exercise. PostgreSQL if you prefer. Your choice, justify it briefly in DESIGN.md.

**What if I can't parse all the sections?**
That's okay. Handle what you can, document what you can't. Real 10-Ks are messy; we don't expect perfect parsing.

**How should I define chunk boundaries?**
Your call. Paragraphs are a reasonable default, but some sections have tables, lists, or other structures. Make a decision and explain it.

**Can I use libraries for HTML parsing?**
Yes. BeautifulSoup, lxml, whatever you want.

**What if the SEC API is slow or rate-limited?**
Download files manually if needed. Don't waste hours fighting the API.

**Should I include the downloaded filings in my submission?**
Yes, include them in a `data/` folder so we can run your code without re-fetching.

---

## Submission

When you're done, share a link to your **private repo** (or a zip). Do **not** open a pull request against this repo.

Please include:

- Any setup notes beyond what's in this README
- Known limitations or things you'd do differently with more time

For ambiguities in the requirements: make a reasonable choice and document it. How you handle ambiguity is part of what we're evaluating.
