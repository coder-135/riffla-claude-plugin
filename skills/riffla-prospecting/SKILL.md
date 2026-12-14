---
name: riffla-prospecting
description: Find and save prospects with Riffla. Use when the user wants to find people or companies to contact (candidates, buyers, decision makers), search their saved leads, or asks whether someone has already been contacted by their team.
---

Riffla's tools do the work; your job is to keep the user in control of credits and of who gets contacted.

## Finding people

1. Turn the request into one plain-English query for `find_people` (role, location, seniority, industry). Say first that a new search page costs one Riffla credit, then run it. Re-running the same query and page is free.
2. Show the people as a short list: name, title, company, location. Do not invent email addresses; `find_people` never reveals contact details.
3. To get more, call `find_people` again with the same query and the next `page`. Each new page costs a credit, so ask before paging far.
4. Before saving, run `check_contact` on the people the user wants. Respect a BLOCK verdict: say who contacted them and when, and leave them out unless the user explicitly says otherwise. A WARN still saves but tell the user why.
5. Save with `save_people_as_leads` using the `searchId` and the chosen `personId`s. Only pass `revealEmails: true` when the user asked for emails: each reveal costs a credit.

## People the user already has

- Use `add_leads` for people from the user's own data (a CRM export, a spreadsheet, your own research). It costs nothing, dedupes by LinkedIn URL and links each person to their employer.
- Use `search_my_leads` and `get_lead` for leads already in Riffla. These are read-only and free.

## Finding companies

`find_companies` takes a plain-English description ("UK software companies with 50 to 200 staff hiring SAP people") and returns companies with the facts that matched. One credit per page of 25. Nothing is watched until the user asks: then `watch_companies`.

## What not to do

- Never say the search is free beyond the first page; it is not.
- Never name or guess at the data source behind the professional database. Call it Riffla's professional database.
- Never contact anyone yourself. Riffla has no tool that sends a message.
