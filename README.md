# Pipeline Copilot

An Account Executive's toolkit for selling field-service software. It covers the full sales cycle in four tools: decide which leads to call first, prep the discovery call, score the open pipeline, and plan multi-location franchise deals.

**Live demo:** https://haydenandersondenver-create.github.io/pipeline-copilot/

> All companies and deals are fictional sample data.

## Why I built it

I spent five years at Housecall Pro selling to home-service businesses. As an AE I closed about 50 deals a month at a 41% close rate, and I ran enterprise franchise deals averaging around 50 locations each. Later I managed a team of 30+ reps. The habits that mattered most were simple: call the right leads first, run tight discovery, be honest about what's really in the pipeline, and treat franchise deals as a rollout, not a single signature. This tool puts those habits in one place.

## The four tools

### 1. Lead prioritizer
Ranks the day's leads 0–100 and labels them **Call now**, **Today** or **Nurture**. Each score shows the reasons behind it, and each lead gets a call opener matched to how it came in (demo request, trial, referral, webinar or cold outbound).

### 2. Discovery prep
A one-page call brief for any lead: likely pains for their trade, discovery questions in a situation → pain → impact → decision flow, and the objections to expect, with how to handle each one based on their current tools and team size.

### 3. Deal scorer
Estimates each open deal's odds to close from its stage, MEDDIC coverage and activity. It shows weighted pipeline against quota, flags slipped and stalled deals, and drafts the next steps and a follow-up email for each deal, including a "trade, don't discount" response to price pressure.

### 4. Franchise planner
An interactive model for multi-location deals. Enter the brand, number of locations, price per location, pilot size and expected enrollment. It returns contract value, expected ARR, a stakeholder map (franchisor VP of Ops, franchise business consultants, advisory council, owners, IT/Finance) and a dated mutual action plan from pilot to full rollout.

## How the scoring works

**Lead score (0–100)**

| Factor | Points |
|---|---|
| Source | Demo request or referral +30, free trial +25, webinar +15, outbound +5 |
| Fit | 3–20 techs +20, 21+ techs +15, under 3 +5 |
| Pain | Paper +20, spreadsheets +15, competitor renewing within 90 days +15, other competitor +5 |
| Engagement | +5 per pricing-page view (max 15), +3 per email open (max 9) |
| Recency | Active within 2 days +15, within 7 days +8 |

**Deal win odds (5–95%)**

| Factor | Points |
|---|---|
| Stage baseline | Discovery 10, Demo 25, Proposal 45, Negotiation 65 |
| MEDDIC | +5 for each confirmed element (Metrics, Economic buyer, Decision criteria, Decision process, Identified pain, Champion) |
| Silence | −10 for 8–14 days, −20 for more than 14 |
| No next meeting | −10 |
| Slipped close date | −15 |
| Competitor involved | −5 |

**Known limits:** the weights are hand-tuned from experience, not trained on win/loss data. With real CRM data, the next step would be fitting them against historical outcomes.

## Run it

It's a single static HTML file with no build step and no dependencies. Open `index.html` in a browser, or view the live demo above.

## Ideas for next steps

- Import leads and deals from a CRM export (CSV)
- Use an LLM to personalize openers, briefs and emails from call notes
- Fit the scoring weights to historical win/loss data

## Related

- [Renewal Risk Copilot](https://github.com/haydenandersondenver-create/renewal-risk-copilot): the Customer Success side, which scores churn risk and drafts save plans

---

Built by [Hayden Anderson](https://www.linkedin.com/in/hayden-anderson-196a42140)
