---
name: find-eu-climate-grants
description: Find, verify and rank open EU climate and net zero funding (EIC, Horizon Europe, LIFE, Innovation Fund, EIB, national schemes) for a named applicant, plus recent winners as leads. Use for EU climate funding or deadlines.
license: MIT
---

# Find EU climate grants

Finds open or upcoming EU-level and member-state climate, net zero and clean-tech funding, scores fit for a stated applicant, and can list recent winners as leads. Applicant location matters a great deal: always establish whether the applicant is in an EU member state, a Horizon Europe associated country (the UK is associated), or elsewhere.

## Inputs (ask only if missing)
- **Applicant profile:** legal entity and status (incorporated? date, trading history), country and region, headcount, turnover, stage, sector, who holds equity, whether grants may claim IP. Do not invent any of these; mark unknowns as "assumed".
- **Mode:** `full` (all source types), `quick` (main government portals plus newsletters), or `leads` (winner lists only).
- **Time window:** default is deadlines within 6 months, plus anything opening within 3 months.

## Workflow
1. **Load the source map.** Read `references/sources.md`. Re-check every entry marked P on the official page before relying on it.
2. **Confirm the applicant profile** and list assumptions.
3. **Sweep the core portals** for open and upcoming calls, then each plausible call page for funder, dates, eligibility and funding split.
4. **Sweep thematic funders** (energy, agriculture, transport, industry, nature, digital/AI), then regional and local sources.
5. **Sweep non-government funders:** foundations, prizes, accelerators, corporate programmes.
6. **Fill gaps with web search**, treating adviser blogs and aggregators as pointers only.
7. **Verify** each shortlisted item on the official page: status, closing date, amount, who can apply. Write "unconfirmed" for anything you could not confirm. Never invent deadlines or amounts.
8. **Score fit** (rubric below). Drop items under 30 unless they are lead sources.
9. **Leads pass (if requested):** from award decisions, cohort lists and funded-project databases, extract company, what it won, amount, date. Dedupe against any existing company list the user supplies.
10. **Output** as below. If the user keeps run files, save as `runs/YYYY-MM-DD.md` and mark New / Changed / Closed against the previous run.

## Fit score (0-100)
- Eligibility (0-30): entity type, trading-history rules, size, location, subsidy-control or state-aid limits, prior-funding exclusions.
- Thematic fit (0-25): climate explicit; the applicant's work type (software, services, hardware, research) is actually fundable.
- Ticket versus effort (0-15): amount relative to application burden; match funding or investor requirement.
- Timing (0-15): at least 3 weeks to deadline; rolling or recurring scores higher.
- Strategic value (0-15): builds a product, creates case studies or lead flow, fits the applicant's goals.
Penalise: capex-only, university-only, consortia of 3+ with long lead times, IP claims that conflict with the applicant's client terms, large required match, payment in arrears the applicant cannot float.

## Output format
Start with a five-line summary: count of opportunities, top 3 by fit, next 3 deadlines, new since last run, sources that could not be checked.

Table sorted by fit then deadline:
| Fit | Name | Funder | Deadline | Amount / split | Eligibility (key points) | Why it fits / risks | Link | Verified (Y/N + date) |

Then sections: Apply now (under 6 weeks), Prepare (6 weeks to 6 months), Watch list (expected but unannounced), Leads (recent winners), Sources not checked.

## Rules
- Official funder pages are the record. Adviser sites and aggregators are pointers.
- Report what could not be fetched. Do not fill gaps from memory.
- Do not submit applications, create accounts or email funders without explicit approval.
- Keep the applicant's private details (equity, pay, finances) out of outside queries.
- This is research support, not eligibility or legal advice; the applicant confirms against each funder's guidance.

## Suggested cadence
Weekly quick sweep; monthly full sweep with source-map refresh; extra sweeps after budgets or spending reviews and 4 weeks before known recurring deadlines.

## EU specifics
- Core portal: EU Funding & Tenders Portal (search by programme, status Open/Forthcoming, topic). Call pages hold the record: topic ID, deadline, budget, eligible countries, TRL, lump-sum or cost-based funding.
- Establish early: applicant country, whether it is an SME, and whether a consortium of entities from several countries is mandatory (most Horizon collaborative calls) or single applicants are allowed (EIC Accelerator, some LIFE and Innovation Fund small-scale calls).
- Check each call for: associated-country rules, co-financing rate, two-stage processes, evaluator-based GO/NO-GO steps, and lead time to the next cut-off. Funding & Tenders portal deadlines are exact times in Brussels time.
- Add the applicant's own member state: national and regional schemes are often a better fit than EU calls for small applicants. Ask which country, then build the national list as a section of the output.
