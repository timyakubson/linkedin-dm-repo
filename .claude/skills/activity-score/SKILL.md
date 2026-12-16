---
name: activity-score
description: >
  Score each LinkedIn profile on a list with an Apify LinkedIn activity actor and
  keep only the people who are actually active. Use after find-leads and before
  anyone is added to a campaign.
---

# Activity score

Many people on a list are rarely on LinkedIn, so they will never see the message. Filter them out before enrolling anyone. It is not optional. A list of 100 can drop to around 30 worth messaging.

## Steps

1. Take the cleaned list from `lists/`.
2. Ask the user which Apify LinkedIn activity actor they use. If they have none, search the Apify Store with the Apify tools, show the user the top options with ratings and price, and let them choose. Do not pick a paid actor without approval.
3. Fetch the actor's input schema first, then run it on the profile URLs. Start with 5 profiles as a test and show the result before running the full list.
4. Add an `activity_score` column to the list. Show the user the distribution and propose a cut-off. Do not pick the cut-off silently.
5. Keep only profiles above the cut-off. Save the filtered list as a new CSV and report how many dropped off.
6. If the data is available, also flag whether each profile is open (accepts messages without a connection). Open profiles can get a message straight away. Closed profiles need the connection request first. Record this in an `open_profile` column.

## Next

Run `linkedin-dm-framework`, then `launch-heyreach`.
