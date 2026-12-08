# seo-geo-audit

An agent skill that audits a website for **classic Google SEO** and **AI-search visibility** (GEO / AEO: Google AI Overviews, AI Mode, ChatGPT Search, Perplexity, Claude). Each score comes with its evidence, and every fix is ready to paste.

It merges the best rules of three open-source skills ([AgriciDaniel/claude-seo](https://github.com/AgriciDaniel/claude-seo), [zubair-trabzada/geo-seo-claude](https://github.com/zubair-trabzada/geo-seo-claude), [SNLabat/SEO-GEO-AEO-Skill](https://github.com/SNLabat/SEO-GEO-AEO-Skill)) into one `SKILL.md` that needs no scripts. It is grounded in [Google's own AI optimization guide](https://developers.google.com/search/docs/fundamentals/ai-optimization-guide).

## Install

**Claude Code, Codex, Cursor and other agents** (via [skills.sh](https://skills.sh)):

```bash
npx skills add AlfGoto/seo-geo-audit
```

**Claude.ai:** download [`skills/seo-geo-audit/SKILL.md`](skills/seo-geo-audit/SKILL.md), zip its folder, and upload it in Settings → Capabilities → Skills.

**ChatGPT:** create a GPT (Explore GPTs → Create → Configure), paste [`chatgpt/seo-geo-audit-chatgpt.md`](chatgpt/seo-geo-audit-chatgpt.md) into *Instructions* (it fits the 8,000-character limit), and turn on Web Search.

## Use

```
audit minesweeper.fr
full SEO + GEO audit of example.com
fix it   ← when the site's code is in your repo
```

Modes: **quick** (default: homepage + 5 key pages), **full** (whole sitemap), **page** (one URL, deep rewrite), **fix** (edits your code).

You get a 3-line score table (SEO, AI search, citability), the top 3 fixes, and a full report. The report includes a crawler-by-crawler access table, rewrites of your weakest passages, and filled-in JSON-LD, `robots.txt` lines and titles.

## What it gets right that most SEO skills don't

- **It follows Google over SEO folklore.** Google says AI Overviews optimization "is still SEO", and that you don't need `llms.txt`, content chunking or AI-specific rewrites. The skill never sells those as Google levers.
- **It separates search bots from training bots.** Blocking `GPTBot` doesn't hide you from ChatGPT Search; blocking `OAI-SearchBot` does. Most audits mix them up.
- **It doesn't make up problems.** It checks the pages it fetched before calling something missing, quotes the real title and the real broken line, and says what it couldn't measure.

## 🚀 The real superpower: give the agent Search Console

The HTML audit is good. The audit becomes much more useful when the agent can also read **your Google Search Console**: queries, positions, CTR, and the indexing status of every page. Connect it with a Search Console MCP connector, or let the agent browse Search Console in a browser.

The agent then stops guessing and works from first-party data. It finds:
- **striking-distance queries** (position 5–20): a better title or section can move them to page 1,
- **pages with lots of impressions and low CTR**: rewrite the title and meta description,
- **pages Google didn't index**, and why,
- **canonical mismatches**: the canonical Google picked differs from the one you declared.

Then it fixes them page by page in your repo.

### Real example: minesweeper.fr

[minesweeper.fr](https://minesweeper.fr) is a small free online Minesweeper. On **22 Nov 2026** an agent ran this audit with the site's Search Console exports in hand. It opened one fix issue per problem in the repo, and agents shipped the fixes on 22–23 Nov: 301s for old URLs, a robots cleanup, a sitemap without thin pages and with real `lastModified` dates, and new pages added to the sitemap.

Google Search Console, web search, two weeks before vs two weeks after:

| | 8–22 Nov (before) | 23 Nov – 6 Dec (after) | |
|---|---|---|---|
| Impressions / day | 67 | **166** | **×2.5** |
| Clicks / day | 2.0 | **4.3** | **×2.1** |
| Best day (impressions) | 85 | **251** (2 Dec) | |

In the 8 months before the audit, the site never went above 113 impressions a day. After the fixes, it went over 200 a day for four days in a row.

> Honest caveat: this is one site, and the dates line up with the fixes but don't prove them. Seasonality, a Google update, new links or the page redesigns shipped the same week could play a part. Watch your own Search Console, not this table.

## Files

```
skills/seo-geo-audit/SKILL.md        ← the skill (Agent Skills format)
chatgpt/seo-geo-audit-chatgpt.md     ← same skill, as ChatGPT GPT instructions
```

## License

MIT. Credits to the authors of the three skills above, which this one learned from.
