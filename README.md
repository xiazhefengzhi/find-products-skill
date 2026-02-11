# 🔍 find-products

**Give your AI agent the ability to search 200+ ProductHunt products with semantic understanding.**

> "帮我找一个在线卖东西的工具" → Finds e-commerce tools even though no product contains those exact Chinese words.

[![Install Skill](https://img.shields.io/badge/npx_skills_add-find--products-blue?style=for-the-badge)](https://skills.sh)
[![Powered by](https://img.shields.io/badge/API-trend--hunt.com-orange?style=for-the-badge)](https://trend-hunt.com)

## Why This Skill?

Most product search tools rely on keyword matching — search "video editor" and you'll miss products tagged as "content creation" or "media tools". **find-products uses hybrid semantic search** (vector similarity 70% + text matching 30%) powered by `text-embedding-3-large`, so your agent actually *understands* what the user is looking for.

### What Makes It Different

- **Semantic Search** — "在线卖东西" finds e-commerce products, "make my app faster" finds performance tools
- **Bilingual** — Search in English or Chinese, get results in both
- **Structured Analysis** — Not just names and links. Every product comes with hype scores, utility scores, pros/cons, metaphors ("It's like Canva but for video"), and beginner Q&A
- **Zero Auth** — Free, open API, no API key needed
- **One-line Install** — Works with Claude Code, Cursor, Windsurf, and any agent that supports skills

## Quick Install

```bash
npx skills add xiazhefengzhi/find-products-skill
```

Or tell your AI agent:

```
Install this skill: https://github.com/xiazhefengzhi/find-products-skill
```

## What Your Agent Can Do After Installing

| User Says | Agent Does |
|-----------|-----------|
| "What are the best AI writing tools?" | Searches and presents top-rated AI writing products with scores |
| "帮我找电商相关的产品" | Semantic search in Chinese, returns bilingual results |
| "Find alternatives to Notion" | Finds similar productivity/note-taking products |
| "Compare video editing tools" | Returns multiple products with pros/cons for comparison |

## How It Works

```
User question → Agent triggers skill → curl trend-hunt.com/api/search → Structured JSON → Formatted response
```

### Example Request

```bash
curl -s "https://trend-hunt.com/api/search?q=AI+writing&locale=zh&limit=5"
```

### Example Response

```json
{
  "success": true,
  "mode": "hybrid",
  "query": "AI writing",
  "count": 5,
  "products": [
    {
      "name": "WriteBot",
      "tagline": "AI-powered writing assistant",
      "upvotes": 523,
      "hypeScore": 85,
      "utilityScore": 78,
      "metaphor": "It's like Grammarly but with creative superpowers",
      "positiveReviews": ["Great UI", "Fast generation"],
      "negativeReviews": ["Limited free tier"],
      "_score": { "hybrid": 0.612, "vector": 0.734, "text": 0.3 }
    }
  ]
}
```

## API Reference

**Endpoint:** `GET https://trend-hunt.com/api/search`

| Parameter  | Required | Default | Description |
|------------|----------|---------|-------------|
| `q`        | Yes      | —       | Search query (English or Chinese) |
| `locale`   | No       | `en`    | Response language: `en` or `zh` |
| `limit`    | No       | `10`    | Results count (1–20) |
| `category` | No       | —       | Filter by category |
| `mode`     | No       | `hybrid`| Search mode: `hybrid`, `semantic`, or `keyword` |

### Categories

`AI` · `Productivity` · `Developer Tools` · `Design` · `Marketing` · `Analytics` · `Writing` · `Video` · `Audio` · `Education` · `Finance` · `Social` · `Health` · `E-commerce`

## Data Quality

Every product in the database includes:

- **Hype Score** (1-10) — Community excitement level
- **Utility Score** (1-10) — Practical value rating
- **Metaphor** — "It's like X for Y" one-liner
- **Pros & Cons** — Extracted from real user reviews
- **Beginner Q&A** — Common questions answered
- **Bilingual** — Full Chinese translations available

## Powered By

**[trend-hunt.com](https://trend-hunt.com)** — A ProductHunt analytics platform that crawls, analyzes, and translates products daily. Built with Next.js 14, PostgreSQL + pgvector, and updated automatically via a CI pipeline.

## License

MIT
