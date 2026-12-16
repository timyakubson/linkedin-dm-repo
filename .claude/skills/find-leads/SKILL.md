---
name: find-leads
description: >
  Build a LinkedIn lead list from a buying signal using Loopster, then quality-check
  it. Use when the user says "find leads", "build a list", "who should I message".
---

# Find leads

Build the list off a signal, not a job title. A signal is something that recently happened at a company that suggests they may need what the user sells right now.

## Steps

1. Ask the user: who they sell to, what they sell, and which 2 or 3 signals have already led to closed deals. Push back if they name more than 3, because with 15 signals nobody can tell which one worked.
2. Use the connected Loopster tools to find people matching the signal. Ask for these columns: first name, last name, company, job title, LinkedIn URL, the signal, and the date of the signal.
3. Save the list to `lists/` as a CSV.
4. Quality-check the list and show the user the result before moving on:
   - Flag any signal older than 30 days.
   - Flag any row missing a field needed to personalise a message.
   - Flag anyone the user has already contacted. Ask the user for a previous-contacts list or check existing HeyReach campaigns.
5. Never guess or invent a LinkedIn URL, email or phone number. Leave it blank and flag it.

## Next

Run `activity-score` on the cleaned list.
