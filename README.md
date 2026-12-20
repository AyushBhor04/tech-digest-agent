# Tech Digest Agent

An automated daily agent that scans tech news sources, summarizes the top stories with an LLM, and emails a clean HTML digest. It runs in the cloud on a schedule, using only free tools: no paid APIs and no servers to manage.

## How it works

```mermaid
flowchart TD
    T(["GitHub Actions<br/>daily cron, 2 PM IST"]):::trigger

    subgraph COLLECT["1 · COLLECT"]
        A["RSS feeds<br/>Hacker News, TechCrunch, arXiv CS"]:::source
        B["Keep top 2 per source<br/>fetch.py"]:::step
        C[("SQLite on a dedicated git branch<br/>unique URL = dedup<br/>db.py")]:::store
    end

    subgraph PROCESS["2 · PROCESS"]
        D["Extract article text<br/>requests + BeautifulSoup<br/>fetch_full_text.py"]:::step
        E["Summary from full text<br/>Groq API or local Ollama<br/>summarize.py"]:::llm
    end

    subgraph DELIVER["3 · DELIVER"]
        F["Build HTML digest<br/>compose_email.py"]:::step
        G["Send via Gmail SMTP<br/>send_email.py"]:::step
        H(["Inbox"]):::output
    end

    T --> A --> B --> C
    C --> D --> E --> F --> G --> H
    G -.->|"sent = 1"| C

    classDef trigger fill:#fde68a,stroke:#b45309,color:#1f2937
    classDef source fill:#dbeafe,stroke:#1d4ed8,color:#1f2937
    classDef step fill:#e5e7eb,stroke:#4b5563,color:#1f2937
    classDef store fill:#dcfce7,stroke:#15803d,color:#1f2937
    classDef llm fill:#ede9fe,stroke:#6d28d9,color:#1f2937
    classDef output fill:#fecaca,stroke:#b91c1c,color:#1f2937
```

1. **Fetch:** reads RSS feeds from Hacker News, TechCrunch and arXiv CS and keeps the top 2 from each source (6 articles a day).
2. **Store:** saves articles in SQLite. The article URL is a unique key, so re-running never creates duplicates.
3. **Extract:** downloads each new article page and pulls out the readable text.
4. **Summarize:** an LLM writes one medium-length summary from the article text. The provider is a setting: Groq's free API in the cloud, or a local Ollama model.
5. **Send:** builds an HTML email, sends it through Gmail SMTP, then marks those articles as sent so they never appear twice.

## Stack

- Python
- `feedparser` for RSS, `requests` and `BeautifulSoup` for page text
- SQLite for storage
- Groq API (`openai/gpt-oss-20b`) for cloud summarization, with Ollama (`llama3.2:3b`) as a local fallback
- Gmail SMTP with an App Password for delivery
- GitHub Actions for scheduling, with GitHub Secrets for credentials

## Setup

### Run locally

1. Install Python and [Ollama](https://ollama.com), then pull the model:
   ```
   ollama pull llama3.2:3b
   ```
2. Install dependencies:
   ```
   pip install feedparser requests beautifulsoup4 python-dotenv
   ```
3. Create a `.env` file in the project folder (it is gitignored):
   ```
   GMAIL_ADDRESS=your_address@gmail.com
   GMAIL_APP_PASSWORD=your_16_character_app_password
   ```
4. Run the pipeline:
   ```
   python main.py
   ```

To use Groq locally, also set `LLM_PROVIDER=groq`, `GROQ_API_KEY` and optionally `GROQ_MODEL` in `.env`.

### Run in the cloud (GitHub Actions)

1. Fork or clone the repo and create a branch named `data` containing only `articles.db`. This branch is the pipeline's memory between runs.
2. In **Settings > Secrets and variables > Actions**, add the secrets `GMAIL_ADDRESS`, `GMAIL_APP_PASSWORD` and `GROQ_API_KEY`, and the variable `GROQ_MODEL`.
3. Run **Daily Tech Digest** once from the Actions tab to test it. The workflow in `.github/workflows/daily-digest.yml` also runs on a daily cron schedule (written in UTC).

## Project structure

| File | Role |
|---|---|
| `fetch.py` | Reads RSS feeds, keeps the top N per source |
| `db.py` | SQLite schema and all database queries |
| `fetch_full_text.py` | Extracts article text from each page |
| `summarize.py` | Generates summaries; one function switches between Groq and Ollama |
| `compose_email.py` | Builds the HTML digest |
| `send_email.py` | Sends the digest and marks articles as sent |
| `main.py` | Runs every stage in order, with per-stage error handling |
| `.github/workflows/daily-digest.yml` | Cloud schedule, secrets, and database persistence |

## Design decisions

- **Switchable LLM provider:** the pipeline was built local-first with Ollama, then a free hosted API was added behind one `call_llm()` function. The provider and model name are settings, not code. This mattered in practice: the first Groq model I tried had been retired, and the fix was a configuration change.
- **Summarize from full text, not headlines:** an early version summarized headlines alone, and the model invented details. Summaries are now generated from the article text, with an instruction to use only that text.
- **Retrieve, then generate:** each article's stored text is retrieved from SQLite and passed to the model as context, so the summary is grounded in the source. Input is capped at 4,000 characters to fit small context windows.
- **Top 2 per source:** unbounded fetching is impractical (arXiv alone returns over a thousand entries a day). Taking the top 2 from each source gives a balanced mix of 6 articles, and cut a local run from about 30 minutes to a few minutes.
- **Idempotent pipeline:** a UNIQUE constraint on the URL and a `sent` flag mean the pipeline can run any number of times a day without duplicate rows or duplicate emails.
- **Database persistence on a git branch:** cloud runners start clean every time, so the workflow downloads `articles.db` from a dedicated `data` branch and commits it back after each run. This keeps database changes out of the code history and costs nothing.
- **Fault isolation:** every stage in `main.py` is wrapped separately, so one failure (for example, a site that blocks scraping) does not stop the rest of the run.
- **Credentials and permissions:** secrets live in encrypted GitHub Secrets and a gitignored `.env`, never in code. The workflow has minimal permissions, a timeout, and a lock against overlapping runs.

## Known limitations

- **Text extraction is a heuristic.** It collects paragraph tags, which works on most news sites but fails on JavaScript-rendered pages and on sites that block scrapers. Cloud servers are blocked more often than a home connection. Articles with no extractable text are skipped. arXiv gets a special case because its abstract is not in a normal paragraph tag.
- **Free tiers change.** Hosted model names and rate limits drift, so the provider and model are configurable.
- **Small models can misread technical content.** Summaries are usually accurate, but occasional errors occur.
- **arXiv publishes nothing on weekends,** so Saturday and Sunday digests have no arXiv section.
- **Gmail does not support collapsible `<details>` sections.** The first version used them for a long summary, and Gmail showed them expanded, so I replaced the two-level summary with a single medium one.
- **The database branch is public** because the repo is public. It holds only public news articles and summaries, but it would have to move somewhere private before any user data is stored.
- **Scheduled runs can start a few minutes late,** and GitHub may pause schedules in repos with no activity.

## Planned improvements

- Escape article text in the HTML email, add tests and structured logging
- Rank candidate articles by relevance instead of fixed top-2 sampling
- Measure summary quality against the source text
- A static archive site for past digests
- Fall back to the next candidate when an article cannot be extracted