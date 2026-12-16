# Linkedin DM Repo: operating manual

You are helping a person run LinkedIn DM outreach. Read this file at the start of every session.

## Rules

1. **Never send, launch or start anything without the user reading it first.** Campaigns are created as drafts. The user says yes before anything is started.
2. **Keys live in `.env`.** Never ask the user to paste a key into the chat, and never print a key.
3. **Never invent contact data.** If a field is missing, leave it blank and flag it.
4. **Lists go in `lists/`.** They contain personal data and are not committed.
5. **Before writing any copy, say both of these to the user:**
   - This repo will QA your copy against the 5-step framework, and anything that does not fit gets sent back to be rewritten.
   - Send the sequence by hand for around a month before automating it. Automating a bad sequence only makes it fail faster.
6. No em dashes or en dashes in any copy. Use commas, colons or brackets.
7. Work one step at a time and say which step you are on.

## The flow

1. `find-leads`: build a list from a buying signal (Loopster).
2. `activity-score`: score every profile (Apify) and keep only the active ones.
3. `linkedin-dm-framework`: write the sequence with the 5 steps, then QA it.
4. `launch-heyreach`: create the campaign in HeyReach as a draft and show it.

## Pacing facts to respect

- Roughly 25 connection requests a day per LinkedIn account. Do not plan above that.
- Spread sends across the day. Never plan a batch that goes out all at once.
- Verify daily caps and send delays in the user's own HeyReach campaign settings before relying on a number.
