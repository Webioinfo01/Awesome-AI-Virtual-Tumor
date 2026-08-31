# How to Update

## Add or Update Data (Contributors)

Choose **one** of the following methods:

### Method 1: Ask an AI Agent

If you are working inside Claude Code, Codex, Cursor, or another coding agent, tell it:

```text
Read https://github.com/Webioinfo01/awescholar/blob/main/README.ai.md and follow it to install awescholar for this agent.
```

Then ask the agent in natural language. For example:

```text
Using awescholar skills, search for recent perturbation prediction papers and update the project.
```

```text
用 awescholar skills，搜索最近的 perturbation prediction 论文并更新到项目。
```

The agent will automatically execute the following steps:

1. **Merge** filtered papers into `docs/data.json` — deduplication by DOI, new categories appended, existing entries preserved
2. **Regenerate** `docs/rss.xml` — channel metadata preserved, only item entries updated

> Note: the README is a website-first landing page. Paper tables are no longer embedded in the README — the website (`docs/index.html` + `docs/data.json`) is the canonical browsing surface.

### Method 2: Direct Edit

Add entries to `docs/data.json` following this format:

```json
{
    "year": "2025.07",
    "title": "Paper Title",
    "team": "Team Name",
    "team website": "https://...",
    "affiliation": "",
    "domain": "Research Domain",
    "venue": "Journal/Conference",
    "paperUrl": "https://...",
    "codeUrl": "https://github.com/...",
    "githubStars": "https://img.shields.io/github/stars/owner/repo",
    "doi": ""
}
```

### Method 3: Interactive Mode

```bash
awescholar updater add --archive docs/data.json
```

### Method 4: Search from Semantic Scholar

```bash
# Search by title and save for review
awescholar updater search --json-file papers.json --by title

# Search by DOI
awescholar updater search --json-file papers.json --by doi

# Search and add directly to the archive
awescholar updater search --archive docs/data.json --by title
```

> After updating data, submit a Pull Request.

---

## Merge and Publish (Maintainers Only)

Before merging, review `updater_filter.json` and confirm the content is appropriate.

### Step 1: Merge New Data into Archive

```bash
awescholar updater update --direction new2old --input updater_filter.json --archive docs/data.json
```

### Step 2: Refresh README Counts

```bash
awescholar updater counts --archive docs/data.json
```

The README is website-first (no embedded tables) — this refreshes the papers badge and the per-category counts on the "Browse the Collection" bullets from the archive.

### Step 3: Generate RSS Feed

```bash
awescholar updater rss --archive docs/data.json
```

Steps 1 and 3 can also run automatically after the discovery pipeline — set `merge_new_to_old: true` and `data_json_path: "docs/data.json"` in `config.json`, then:

```bash
awescholar --config config.json crawler run
```

---

## Install awescholar

```bash
pip install awescholar
```

For skill-based AI agent integration, see [README.ai.md](https://github.com/Webioinfo01/awescholar/blob/main/README.ai.md).

For viewing `docs/index.html` locally (browsers block direct `file://` loading of `data.json`), see [docs/README.md](docs/README.md).
