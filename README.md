# 🕵️ AI Competitive Intelligence Agent

> Fully automated weekly competitive monitoring — scrapes competitor websites, fetches news, runs AI analysis on each competitor, and emails a polished executive briefing report to your team every Monday.

## What It Does

1. Runs automatically every week on schedule
2. For each competitor: scrapes their blog/website + fetches latest news
3. GPT-4o analyzes each competitor for threats, opportunities, strategic moves
4. Logs all findings to a Google Sheets intelligence database
5. Generates a full HTML executive briefing report
6. Emails the report to your team automatically

## Workflow Architecture

```
Weekly Schedule (every Monday)
      │
      ▼
Define Competitors List
      │
      ▼
Split → Process Each Competitor in Parallel
      │
      ├── Scrape Website/Blog
      └── Fetch News API (5 latest articles)
            │
            ▼
      Merge Data Sources
            │
            ▼
      GPT-4o: Deep Competitive Analysis
      │  → recent_product_updates
      │  → new_features
      │  → strategic_moves
      │  → threats_to_us
      │  → opportunities_for_us
      │  → competitive_score (0-100)
            │
            ▼
      Log to Google Sheets Intelligence DB
            │
            ▼
      Aggregate All Competitor Reports
            │
            ▼
      GPT-4o: Generate Executive Briefing (HTML)
            │
            ▼
      Email Report to Team ✅
```

## Sample Report Output

```
🔍 Weekly Competitive Intelligence — Week of 2025-05-19

EXECUTIVE SUMMARY
• OpenAI launched GPT-4o real-time voice API — direct threat to our voice product
• Anthropic raised Series E at $18B valuation — significant capital advantage
• Google DeepMind released Gemini 2.0 with 2M context window

KEY THREATS THIS WEEK
1. OpenAI's new pricing cut makes their API 40% cheaper than last month
2. Anthropic now offering enterprise contracts with SLA guarantees

OPPORTUNITIES
1. None of the competitors are targeting the SMB Arabic-language market
2. Gap in real-time RAG products for legal/compliance verticals

RECOMMENDED ACTIONS
→ Accelerate voice feature roadmap (Q3 priority)
→ Explore Arabic NLP market positioning
```

## Intelligence Database (Google Sheets)

| date | competitor | recent_updates | threats | opportunities | score | key_takeaway |
|---|---|---|---|---|---|---|
| 2025-05-19 | OpenAI | GPT-4o voice API... | Pricing undercut | SMB gap | 92 | Voice API is immediate threat |

## Setup Instructions

1. Import `competitive_intelligence_agent.json` into n8n
2. Add **OpenAI API key** credentials
3. Get a free **NewsAPI key** at newsapi.org and add to the Fetch News node
4. Connect **Gmail** OAuth2 for sending the report
5. Connect **Google Sheets** OAuth2
6. Edit the `competitors` array in "Define Competitors List" with your actual competitors
7. Update your team email in the "Email Report to Team" node
8. Activate — runs every Monday automatically

## What I Learned
- Building scheduled autonomous agents that run without human intervention
- Parallel processing of multiple data sources per competitor
- Aggregating results from multiple workflow branches into a single report
- Multi-step AI pipeline: extract → analyze per item → synthesize across items
- Designing business intelligence systems with LLMs

## Tech Stack
`n8n` · `OpenAI GPT-4o` · `NewsAPI` · `Google Sheets API` · `Gmail API`
