# AI Agents for Beginners – From Architecture to a Working Sales & Lead Enrichment Agent

Companion code, prompts, diagrams, and importable **n8n** workflow for the **freeCodeCamp.org** YouTube course:

📺 **Watch the full tutorial on YouTube:** [https://youtu.be/5tigibIvyFo](https://youtu.be/5tigibIvyFo)

---

## What You'll Build

A working **Sales & Lead Enrichment AI Agent** that automatically runs whenever a new company is added to a Google Sheet:

1. **Trigger:** Watches a Google Sheet for newly added leads (`company_name`, `website`, `contact_name`, `contact_role`, `notes`).
2. **Research (Oxylabs Search):** Searches the live web via Oxylabs Web API (`/v1/search`) for fresh company info and recent news.
3. **Extract (Oxylabs Scrape):** Scrapes the company's website via Oxylabs Web API (`/v1/scrape`) into clean, LLM-ready Markdown (with JavaScript rendering).
4. **Generate (GPT-4.1 + Structured Output):** Scores the lead against an Ideal Customer Profile (1–10), summarizes 3 talking points, drafts a personalized cold outreach email under 120 words, and writes everything back to the Google Sheet.

---

## Repository Structure

```text
.
├── README.md
├── .env.example
├── requirements.txt
├── slides-and-diagrams.md              # Architecture & concept diagrams (Mermaid + tables)
├── n8n/
│   └── sales-lead-enrichment-agent.json # Ready-to-import n8n workflow
└── code/
    ├── prompts.md                       # Copy-paste System Prompt, User Prompt, JSON Schema & Edit Fields JSON
    ├── sample-leads.csv                 # 5 sample companies to import into Google Sheets
    ├── 01_test_oxylabs_search.py        # Standalone Python test for Oxylabs /v1/search
    ├── 02_test_oxylabs_scrape.py        # Standalone Python test for Oxylabs /v1/scrape (Markdown + AI JSON)
    ├── 03_lead_enrichment_agent.py      # Pure Python mirror of the exact same AI agent loop (~140 lines)
    └── mcp-and-skills-setup.md          # Oxylabs Remote MCP Server & Agent Skills setup snippets
```

---

## Quick Start (n8n Cloud)

1. **Create an Oxylabs Web API key** in the [Oxylabs Dashboard](https://dashboard.oxylabs.io/).
2. **Import sample leads into Google Sheets:** Create a new Google Sheet (e.g., `Sales Leads - AI Agent Demo`) and import [`code/sample-leads.csv`](code/sample-leads.csv).
   - *Tip:* When testing in n8n, keep only 1 row in the sheet (or add a `Limit` node set to `1`) so you don't run all 5 leads at once.
3. **Set up credentials in n8n Cloud:**
   - **OpenAI** (using `gpt-4.1`)
   - **Google Sheets OAuth2**
   - **Oxylabs Web API** — install the official **`n8n-nodes-oxylabs-web-api`** community node (or use the built-in HTTP Request Tool with `Authorization: Bearer YOUR_OXYLABS_KEY`, which is pre-wired in [`n8n/sales-lead-enrichment-agent.json`](n8n/sales-lead-enrichment-agent.json)).
4. **Import the workflow:** In n8n, open the menu (`...`) → **Import from File** → select [`n8n/sales-lead-enrichment-agent.json`](n8n/sales-lead-enrichment-agent.json), attach your credentials, select your Google Sheet, and run a test!
5. **Copy-paste prompts & schemas:** All prompts and the `Edit Fields (Set)` JSON expression are in [`code/prompts.md`](code/prompts.md).

---

## Quick Start (Python Code)

Want to see how the exact same agent loop works in pure Python?

```bash
# 1. Clone the repo
git clone https://github.com/beaucarnes/ai-agents-sales-lead-enrichment.git
cd ai-agents-sales-lead-enrichment

# 2. Configure your API keys
cp .env.example .env
# Edit .env and add your OXYLABS_KEY and OPENAI_API_KEY

# 3. Test Oxylabs Search & Scrape directly (uses Python stdlib only!)
python3 code/01_test_oxylabs_search.py "Linear app news 2026"
python3 code/02_test_oxylabs_scrape.py "https://linear.app"

# 4. Run the full Python Sales & Lead Enrichment Agent
pip install -r requirements.txt
python3 code/03_lead_enrichment_agent.py
```

---

## Expanding with MCP & Agent Skills

See [`code/mcp-and-skills-setup.md`](code/mcp-and-skills-setup.md) for:
- **Oxylabs Remote MCP Server:** `https://mcp.oxylabs.io/web-api-mcp`
- **Oxylabs Agent Skills:** `npx skills add oxylabs/web-api-skills`

---

## Resources
- 📺 Full Course Video: [https://youtu.be/5tigibIvyFo](https://youtu.be/5tigibIvyFo)
- 🌐 Oxylabs Web API Docs: [https://developers.oxylabs.io/](https://developers.oxylabs.io/)
- 🔌 Official Oxylabs n8n Node: [oxylabs/n8n-nodes-oxylabs-web-api](https://github.com/oxylabs/n8n-nodes-oxylabs-web-api)
- 🎓 Learn to code for free at [freeCodeCamp.org](https://www.freecodecamp.org/)
