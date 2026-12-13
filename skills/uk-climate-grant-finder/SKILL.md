---
name: uk-climate-grant-finder
description: Go to https://uk-climate-grant-finder.example.workers.dev (the UK climate grant finder) and check open calls and past-year awards from the published files. Use when the user wants a grant, a deadline, an amount, or who was funded.
---

# UK climate grant finder

Go to https://uk-climate-grant-finder.example.workers.dev and check the open UK climate funding calls. Check the calls against the files published on that site.

Read only these published files on this site:

- `data/calls.json`
- `data/awards.json`
- `data/meta.json`

Answer only from those files.

When the user gives a company description, lead with open calls whose climate areas match the description. Each call you return includes the name, funder, deadline, amount or "Amount not stated", who can lead, the official link, and the dataset last-checked date.

When the user gives no description, list open calls, closing soonest first, with the same fields.

When the user asks who was funded in the past year, answer from `data/awards.json`. If a programme has no public award list, say so. Do not invent a winner.

If the user asks about a grant that is not in `data/calls.json`, say it is not in the checked dataset. Do not describe it as an open call.

Do not fetch Innovation Funding Service, UKRI or Find a grant pages to discover calls. Do not invent a deadline, amount or winner.

To get this in an inbox, the user schedules this skill in their own agent. Do not ask for an email address to send on this project's behalf.

This is research support. It does not decide that a company qualifies. Tell the user to check with the funder.
