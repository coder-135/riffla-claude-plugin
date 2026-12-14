---
name: riffla-linkedin-posts
description: Write, schedule and review the user's LinkedIn posts with Riffla, on their own profile or a company page, and turn the people who reacted into leads. Use when the user wants to write a LinkedIn post, post something at a certain time, see how a post did, or follow up with the people who engaged with it.
---

Riffla publishes a LinkedIn post from the user's own connected account at the time they choose. Publishing is the one thing here that goes out to other people, so you never schedule or publish on your own: the user sees the text and says yes first.

## Writing and saving a post

1. Call `posts_status`. If posting is not available to the user, say why in plain words and stop; an admin can switch it on. Note `account`, `pages`, `hours` and `aiReady`.
2. Ask what the post is about, and for any facts to use. Call `write_post` with a `topic` or `notes` (or `replaceText` to improve a draft the user wrote). Use `authorKind` PROFILE for the user's own profile and PAGE with a `pageId` from `list_company_pages` for a company page. It saves nothing.
3. Show the text exactly as Riffla wrote it, and read out its `notes` (what to check or add). Do not add facts about the company: if the user has a detail to add, put it in `notes` and call `write_post` again, or let them edit the text themselves.
4. When the user is happy, call `create_post` with the text as it stands. Without `schedule` it is saved as a draft and nothing is published.

## Publishing

- Only after the user has seen the exact text, whether it goes on their profile or a company page, and the time, and has clearly said yes, call `schedule_post` (or `create_post` with `schedule` true). To post now, use the current time.
- With no running LinkedIn sequence the user must also give `latestAt`, the latest time Riffla may start. Riffla posts a few minutes after the time, never before, and at most 2 posts a day on a profile and 1 on a company page.
- If a call is refused (`POST_DAY_FULL`, `POST_HOURS_CLOSED`, a page the user cannot post on), say what it means and offer another time.
- `cancel_post` takes a scheduled post back to a draft. `delete_post` removes a draft or scheduled post for good: confirm first. A published post cannot be deleted from here.

## After it is live

- `list_posts` and `get_post` show status and numbers. `get_post_engagement` shows what a post did over its first week and who reacted or commented.
- To follow up, call `save_post_people_as_leads` with the `personIds` the user picks: it costs no credits and contacts nobody. Then use the prospecting skill's flow (`check_contact`, then a sequence) for any outreach.
- To follow up a post in one step, call `create_sequence_from_post` (a `goal` in the user's words, optionally `kinds` or `personIds`): Riffla designs a DRAFT sequence from the post, saves the people who reacted or commented as leads and adds them after Contact Guard has looked. The AI Agent then writes each message with the post and what that person did on it in front of it. Nothing is sent until `launch_sequence`: show the user the steps (`get_sequence`) and who is in it, and get their OK first.
