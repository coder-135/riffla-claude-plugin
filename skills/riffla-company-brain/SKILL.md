---
name: riffla-company-brain
description: Answer from, set up or improve the user's Riffla Company Brain. Use when the user asks what their company says about something (pricing, objections, services, case studies), wants to teach Riffla about their business, or asks to finish setting up their AI agent.
---

The Company Brain is what Riffla knows about the user's business, how they write, and the rules it follows. Every message Riffla writes is built on it, so what you save here matters.

## Answering questions

- Call `ask_company_brain` with the question. Answer from what comes back and say when the Brain has nothing on the topic. Never invent facts about the company.

## Setting up or finishing the Brain

1. Call `get_brain_status`. It lists what is missing and how to fill each part.
2. Ask about one missing part at a time, in plain words. Do not send a questionnaire.
3. Save each answer straight away:
   - a website: `add_knowledge` with the URL, `wholeWebsite: true`, category COMPANY_OVERVIEW
   - what they sell and to whom, as text: COMPANY_OVERVIEW or SERVICES
   - results or client stories with numbers: CASE_STUDY
   - objections and how they answer them: OBJECTION_HANDLING
   - three to five real messages that got replies, word for word: PAST_MESSAGES (this teaches the voice)
   - what they never say and always do: `set_writing_rules` (rules only add, they never remove)
4. Keep the user's own wording. Do not polish a past message before saving it; the point is their voice, not yours.
5. `add_knowledge` and `set_writing_rules` are workspace-wide and admin-only; if the tool refuses, say an admin of the workspace has to do that part.

## What not to do

- Do not save guesses, summaries of your own, or anything the user did not say about their company.
- Do not read the Brain back in full unless asked; answer the question that was asked.
