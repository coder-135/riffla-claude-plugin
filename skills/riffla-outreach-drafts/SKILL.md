---
name: riffla-outreach-drafts
description: Draft LinkedIn or email outreach in the user's own voice with Riffla, plan a campaign, add leads to a sequence, read replies, and record outcomes. Use when the user wants to write to a prospect or candidate, follow up, reply to someone, start a campaign, or report that a meeting was booked.
---

Riffla writes in the user's voice from their Company Brain. No tool here sends a message to a person: you draft, the user decides, and anything that goes out later goes out from Riffla only after the user has said yes.

## Drafting a message

1. Find the lead with `search_my_leads` (or save them first, see the prospecting skill).
2. Run `check_contact` for that lead. On BLOCK, stop and explain who already contacted them; do not draft around it.
3. Call `draft_outreach` with the `leadId`, the `channel` (linkedin_connect, linkedin_message, inmail or email) and, only if the user gave one, a short `instructions` line ("mention our Munich office", "shorter"). The draft comes back with variants on different angles, each with its reasoning and evidence. Show the recommended one, mention the alternatives briefly, and keep the words as Riffla wrote them: they are in the user's voice, which is the point.
4. Say that the draft is saved in Riffla for review. There is no tool that sends it. If the user asks you to send it, explain that messages go out from Riffla, inside a sequence the user launches, and offer to add the lead to a sequence instead.

## Sequences and campaigns

- `list_sequences` shows the sequences the user already designed. `enroll_leads` adds leads to one; the Contact Guard runs first and skips anyone a teammate is working, who said no, or who is live elsewhere, with the reason. Report the skipped people by name and reason.
- For a new campaign, `create_campaign_brief` captures who, why and what success looks like, and `plan_campaign` turns a brief into a draft sequence the user finishes in Riffla. Nothing launches without the user's clear OK.

## Replies and outcomes

- `get_replies` lists prospect replies triaged by intent, with a suggested answer where one is ready. Escalated replies (complaints, "is this automated?", negotiation, privacy) need a person: say so plainly.
- When the user says a meeting was booked, a deal won or someone said no, call `record_outcome` so Riffla learns which angles work. `get_performance` shows what is working.

## Style

- Riffla's drafts already avoid filler and long dashes. Do not add them back.
- Keep your own commentary short; the user wants the message, not an essay about it.
