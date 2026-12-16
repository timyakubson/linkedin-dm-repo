# Linkedin DM Repo

A starter repo for running LinkedIn DM outreach with Claude Code. It gives Claude the 5-step DM framework, then walks it through four jobs: find leads, filter them by LinkedIn activity, write the messages, and build the campaign in HeyReach as a draft you approve.

Companion to the video "LinkedIn Outreach is Hard Until You Build This AI System".

## What is inside

| Skill | What it does |
|---|---|
| `linkedin-dm-framework` | Writes your DM sequence with the 5-step framework, then checks every message against it |
| `find-leads` | Builds a lead list from a buying signal using Loopster |
| `activity-score` | Scores each LinkedIn profile with an Apify actor and drops the people who are never on LinkedIn |
| `launch-heyreach` | Creates the campaign in HeyReach as a draft, with sensible daily caps and spread-out sends |

## Setup

1. Install Claude Code (needs a paid Claude plan). Mac or Linux terminal: `curl -fsSL https://claude.ai/install.sh | bash`, then run `claude` and sign in. Windows: use WSL.
2. Download this repo and unzip it somewhere you will keep it.
3. Open a terminal **inside** the folder and run `claude`. If you start Claude outside the folder, the skills will not load.
4. Copy `.env.example` to `.env` and paste your keys into the file yourself. Never paste keys into the chat.
5. Connect HeyReach as a connector in Claude: in HeyReach go to Integrations, open the HeyReach connection, create a new key, then paste the workspace link and the key into Claude's connector settings. Loopster and Apify connect the same way.
6. Paste the contents of `PROMPT.txt` into Claude Code. It asks every question up front in one message, then runs the whole flow: find leads, score activity, write and QA the sequence, and build the HeyReach campaign as a draft. It never starts the campaign without your yes.

## Read this before you automate anything

Claude can only automate a message that already works when a human sends it. Send your sequence by hand for around a month first (roughly 30 to 40 connection requests a day, then DM the ones who accept). Automating a sequence that does not work only makes it fail faster, at scale.

Also, do not hand the authority-building message (step 3) fully to AI until you have written around 100 of them by hand for real prospects. AI written from scratch for a niche it does not know reads as slop.

## Credits

The 5-message framework is Aiden Collins' (Unlock GTME Weekly Expert Session, 27 Aug 2026). Closing-in-the-DMs notes are from Euan's Expert Session (15 Oct 2026).

## Keep your lists private

Lead lists contain personal data. The `lists/` folder is ignored by git. Do not commit lists, keys or call notes to a public repo.
