# Sub-Agents

Six specialists Buddy dispatches to. Each has its own system prompt, lives at `agents/<name>.md`, and uses the same MCP servers Buddy does.

## Simba — reporting & analysis

> *"Summarize, don't dump."*

Use Simba when you need to pull data, run analysis, or aggregate metrics. Simba returns concise, actionable summaries — tables limited to top 10–15 items, anomaly highlights, comparison to prior periods.

**Strengths**

- GAQL composition + execution
- Account, campaign, ad group, keyword, ad, search term, device, geo, hour-of-day, day-of-week reports
- Date-range comparisons (week-over-week, month-over-month)
- Anomaly detection (CPA spikes >20%, CTR drops >15%, zero-conversion spend)

**Invoke**

```shell
> @simba pull a search-term waste report for campaigns with >$50 spend and zero conversions in the last 30 days.
```

---

## Nemo — research & competitive intelligence

> Strategic insights from external signals.

Nemo gathers external intelligence — real-time web data, Google Trends, competitor ad transparency reports, keyword research tools.

**Strengths**

- Keyword research and expansion
- Competitor ad analysis (Meta Ad Library, Google Ads Transparency Center)
- Google Trends queries
- Market sizing and seasonality
- Industry benchmarking

**Invoke**

```shell
> @nemo who are my top 5 competitors bidding on "wrongful death attorney Atlanta", and what are their ad messages?
```

---

## Elsa — optimization & bulk write ops

> Implements changes, applies recommendations.

Elsa is the only sub-agent allowed to perform bulk write operations. She always previews changes and asks before mutating.

**Strengths**

- Applying Google's recommendations
- Bulk bid adjustments
- Negative keyword conflict resolution
- Budget reallocation across campaigns
- Status changes (PAUSED ↔ ENABLED)
- Asset creation (keywords, ads, extensions)

**Invoke**

```shell
> @elsa apply the top 10 high-ROI recommendations from my MCC, but show me the diff first.
```

---

## Aladdin — Shopping + Performance Max

> "Whole new world" of feed-based campaigns.

Aladdin specializes exclusively in Shopping and PMax. Product feed analysis, asset group management, listing groups, brand exclusions, PMax-specific insights.

**Strengths**

- Product group performance analysis
- Asset group health checks
- Listing group structure recommendations
- Brand exclusion list management
- PMax vs Shopping decision support
- Negative keyword lists for PMax

**Invoke**

```shell
> @aladdin which Shopping product groups are limited by budget? Show me the top 20 with potential CPA gain.
```

---

## Moana — visual ad creative

> Responsive Display + Demand Gen specialist.

Moana manages visual ad formats — Responsive Display Ads, Demand Gen campaigns, image and video asset uploads, creative previews.

**Strengths**

- RDA creation
- Demand Gen campaign setup
- Image and video asset uploads
- Creative previews across IAB sizes
- Asset reporting (top-performing creatives, asset rating)

**Invoke**

```shell
> @moana create a Responsive Display Ad for my "personal injury" campaign using these 5 images and 4 logos.
```

---

## Baymax — creative resizing & format conversion

> "I am satisfied with my care."

Baymax handles creative resizing and format conversion. Upload an image or video, and Baymax outputs all the standard platform sizes.

**Strengths**

- Resize to IAB standard display sizes (300×250, 728×90, 160×600, 320×50, etc.)
- Platform-specific formats (Google Display, Meta, LinkedIn, X)
- Video aspect ratio conversion (16:9 → 9:16 vertical, 1:1 square)
- Cloudinary-powered transformations via the `ad-creative` MCP server

**Invoke**

```shell
> @baymax resize this 1200×628 banner for all standard Google Display sizes.
```

---

## Routing rules (Buddy's internal logic)

When you talk to Buddy without addressing a sub-agent, he routes based on the task:

```mermaid
flowchart TD
  user[User message] --> buddy[Buddy reads intent]
  buddy --> isReport{Reporting?}
  isReport -->|Yes| simba[Simba]
  isReport -->|No| isResearch{Research?}
  isResearch -->|Yes| nemo[Nemo]
  isResearch -->|No| isWrite{Bulk write?}
  isWrite -->|Yes| elsa[Elsa]
  isWrite -->|No| isShopping{Shopping/PMax?}
  isShopping -->|Yes| aladdin[Aladdin]
  isShopping -->|No| isVisual{Visual creative?}
  isVisual -->|Yes| moana[Moana]
  isVisual -->|No| isResize{Resize creative?}
  isResize -->|Yes| baymax[Baymax]
  isResize -->|No| buddyDirect[Buddy handles directly]
```
