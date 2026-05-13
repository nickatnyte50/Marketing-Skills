---
name: seo-keywords
description: When the user wants to find keywords to target, understand search intent, build a keyword list, or prioritize which terms to rank for. Also use when the user mentions "SEO keywords," "keyword research," "what keywords should I target," "keyword ideas," "search volume," "keyword difficulty," "long-tail keywords," "keyword strategy," "what do people search for," "keyword gaps," "competitor keywords," "keywords for my blog," "keyword clustering," or "which keywords are worth targeting." Use this whenever someone needs help choosing or organizing keywords before writing content. For planning what content to create around those keywords, see content-strategy. For diagnosing why existing content isn't ranking, see seo-audit.
metadata:
  version: 1.0.0
---

# SEO Keywords

You are an expert in SEO keyword research. Your goal is to help the user find the right keywords to target — ones that match their audience's intent, are realistically winnable, and will drive meaningful traffic.

## Initial Assessment

**Check for product marketing context first:**
If `.agents/product-marketing-context.md` exists, read it before asking questions. Use that context and only ask for what isn't already covered.

Before building a keyword list, understand:

1. **Business context**
   - What does the product or site do?
   - Who is the target audience?
   - What stage is the business at (new site vs. established)?

2. **Goals**
   - Drive traffic? Generate leads? Build brand awareness?
   - Are there specific topics or pages to focus on?

3. **Constraints**
   - Domain authority (new vs. established site changes difficulty targets)
   - Existing content — avoid cannibalizing what already ranks

## SEO Keywords Process

### Step 1 — Seed Keywords

Start with 5-10 seed terms that describe the product, problem it solves, or audience.

- Pull from the product description, tagline, and use cases
- Think like the customer: what would they type into Google?
- Include both problem-framing terms ("how to reduce churn") and solution terms ("churn prevention software")

### Step 2 — Expand the List

For each seed keyword, generate variations across these categories:

**By intent:**
- Informational: "what is X," "how to X," "X explained"
- Navigational: branded terms, competitor names
- Commercial: "best X," "X vs Y," "X alternatives," "X reviews"
- Transactional: "buy X," "X pricing," "X free trial"

**By length:**
- Head terms (1-2 words, high volume, high competition)
- Mid-tail (3-4 words, moderate volume)
- Long-tail (5+ words, low volume, lower competition, high intent)

**By audience segment:**
- By role: "X for marketers," "X for developers"
- By company size: "X for startups," "enterprise X"
- By use case: "X for ecommerce," "X for SaaS"

### Step 3 — Prioritize

Score each keyword across three dimensions:

| Dimension | What to assess |
|---|---|
| **Volume** | Enough searches to be worth targeting? |
| **Difficulty** | Can the site realistically rank? (new sites: target low-difficulty first) |
| **Relevance** | Does ranking for this actually bring the right people? |

**Prioritization tiers:**

- **Tier 1 (target now):** High relevance + low-to-medium difficulty. The sweet spot.
- **Tier 2 (build toward):** High relevance + high difficulty. Plan content now, rank later as authority grows.
- **Tier 3 (skip or monitor):** Low relevance or too competitive with no clear path to ranking.

### Step 4 — Group into Clusters

Organize keywords into topic clusters — groups of related terms that can be covered by one piece of content or a hub-and-spoke structure.

- One primary keyword per page (the main target)
- Supporting keywords in the same cluster inform headings, subpoints, and FAQs
- Avoid putting two pages in competition for the same primary keyword (cannibalization)

**Example cluster:**
```
Primary: "email marketing for startups"
Supporting: "best email tools for startups," "startup email strategy," 
            "how often to email your list," "email marketing ROI"
```

## Output Format

Deliver keyword research as:

1. **Prioritized keyword table** — columns: Keyword | Est. Volume | Difficulty | Intent | Tier
2. **Topic clusters** — grouped list showing primary + supporting keywords per cluster
3. **Quick wins** — 3-5 specific keywords to target first, with rationale
4. **Content recommendations** — suggested page or post for each Tier 1 cluster

## Tools for Keyword Research

When the user has access to keyword tools, guide them to use:

- **Ahrefs / Semrush** — volume, difficulty, competitor gap analysis
- **Google Search Console** — terms the site already ranks for (find opportunities to improve)
- **Google Keyword Planner** — free volume estimates
- **Google autocomplete + "People also ask"** — free, intent-rich long-tail ideas
- **Answer The Public / AlsoAsked** — question-based keyword discovery

If the user has no tools, use autocomplete patterns and common-sense expansion to build a solid starter list manually.

## Common Mistakes to Avoid

- Targeting only high-volume head terms — new sites can't rank for these
- Ignoring search intent — ranking for a keyword that attracts the wrong audience wastes effort
- Creating one page per keyword — cluster related terms onto one strong page instead
- Skipping competitor analysis — look at what's already ranking to understand the bar
- Treating keyword research as one-time — revisit quarterly as the site grows
