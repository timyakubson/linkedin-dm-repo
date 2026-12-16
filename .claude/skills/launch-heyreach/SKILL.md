---
name: launch-heyreach
description: >
  Create a LinkedIn DM campaign in HeyReach as a draft, load the cleaned list, set
  the sequence, accounts and schedule, and show everything to the user before
  anything starts. Use after the sequence has passed the QA in linkedin-dm-framework.
---

# Launch in HeyReach

Nothing is started by this skill. It builds a draft and shows it.

## Before you start

1. Confirm the user has connected HeyReach (workspace link and key). If not, walk them through Integrations > HeyReach connection > create a new key, and have them paste it into the connector settings, not the chat.
2. Confirm the sequence passed the `linkedin-dm-framework` QA.
3. Remind the user to send the sequence by hand for around a month before automating it. If they have not, ask whether they want to continue anyway, and record their answer.

## Steps

1. Use the HeyReach tools to create the campaign as a draft:
   - Leads: the filtered list from `activity-score`.
   - Sequence: a connection request with no pitch, then the framework messages once they accept, each as a separate message.
   - Sending accounts: ask the user which to assign.
   - Schedule: spread sends across the working day. Never put a batch out at once.
2. Do not start the campaign.
3. Show the user the whole draft: leads count, every message, accounts, daily cap per account, and the schedule.
4. Check and say out loud:
   - The daily cap on each account (roughly 25 connection requests a day is the ceiling to plan around).
   - That sends are spread across the day.
   - That "already contacted" exclusions are switched on, so leads in other campaigns or already messaged by teammates are skipped.
5. Only start the campaign after the user clearly says yes.

## After launch

Once a week, look at acceptance rate, reply rate and positive reply rate. Change one thing at a time, and change it in the prompt or sequence, not by editing leads one by one.
