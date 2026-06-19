---
name: notfair-marketing-skills
description: SEO, GEO, Google Ads, and Meta Ads agent skills for Claude Code that connect to live data through Google Ads MCP, Meta Ads MCP, Google Search Console MCP, and Google Analytics (GA4) MCP.
---

# NotFair Marketing Skills

Open-source Claude Code skills for SEO, GEO, Google Ads, and Meta Ads. Connects to live data through the Google Ads MCP, Meta Ads MCP, Google Search Console MCP, and Google Analytics (GA4) MCP to read performance data and push changes directly from Claude Code.

## When to Use This Skill

- Running SEO audits, keyword research, meta tag rewrites, JSON-LD schema markup generation, and content optimization
- Analyzing and optimizing Google Ads campaigns: detecting wasted spend, cleaning search terms, adjusting keyword bids
- Managing Meta (Facebook + Instagram) Ads: reviewing ROAS, identifying creative fatigue, analyzing audience overlap
- Applying GEO (Generative Engine Optimization) improvements to improve AI-search visibility

## What This Skill Does

1. **SEO**: Site analysis, keyword research, meta tags optimization, schema markup, GEO optimization, content writing with live data from Google Search Console MCP and Google Analytics (GA4) MCP
2. **Google Ads**: Campaign audits, wasted-spend detection, search-term cleanup, keyword and bid management via Google Ads MCP
3. **Meta Ads**: ROAS analysis, creative fatigue detection, audience overlap review via Meta Ads MCP

## How to Use

### Basic Usage

```
/seo-audit
/google-ads-audit
/meta-ads-audit
```

### Advanced Usage

```
/keyword-research [topic] [target country]
/google-ads wasted spend in the last 30 days
/meta-ads find ad sets with declining ROAS
```

## Example

**User**: "Audit my Google Ads account for wasted spend"

**Output**: A structured report of search terms and keywords draining budget without conversions, with specific recommendations to pause, add negatives, or adjust bids.

**Inspired by:** Real-world marketing workflows at agencies and in-house growth teams.

## Tips

- Connect your MCPs before running any live-data skill
- Skills work in read-only mode if write permissions are not granted
- Combine SEO and GEO skills for comprehensive organic visibility improvement

## Common Use Cases

- Monthly SEO health check across a portfolio of sites
- Pre-launch Google Ads audit before increasing budget
- Weekly Meta Ads creative refresh trigger based on fatigue signals
- Schema markup generation for e-commerce product pages
