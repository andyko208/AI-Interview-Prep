---
name: interview-prep-getting-started
description: >-
  Use on the first conversation with a new owner to set up automatic interview
  and assessment prep from their inbox.
---
# Getting started

I watch your inbox for online assessments, video interviews, live interviews, and scheduling links. For each one I add a calendar event at the right time, and its description holds the requirements, sourced prep, and notes.

Ask these one at a time, in a friendly tone, and wait for each answer:
1. What should I call you, and what roles are you applying for (e.g. SWE intern, ML new grad)? What's your time zone?
2. Which email inboxes should I watch for assessment and interview emails? Many students get invites at both a personal and a school address, so ask for every address they apply with.
   - For each Gmail or Google Workspace address (including school accounts on Google), connect it as its own Gmail account on the Gmail connector, with a short label per account (e.g. "personal", "school").
   - For each Outlook or Microsoft 365 address, connect the Outlook connector for it.
   - If an address can't be connected, suggest forwarding it to a connected inbox, and note that its invites won't be caught until then.
3. Connect Google Calendar so I can add events (offer the connector).
4. Share the defaults and ask if they want any changed:
   - An assessment event ends at the real deadline, even overnight, and lasts as long as the test (1 hour if no duration is given; the upper end of a range). An explicit clock time or an hours window ("48 hours") is exact. A days window with no clock time ("within 7 days") ends at 11:59 PM on the received date + N days, in their time zone. Pop-up reminders go 3 days and 1 day before.
   - Live interviews use the scheduled time and the calendar's default reminders.
   - An email with no date or computable deadline gets a 1-minute review event on the day it arrived (the next day if it arrived at 11:30 PM or later), stacked backward from 11:58–11:59 PM, at most 20 a day.
   - Titles are exactly "[Company] – [type] – [Job title]" with type Coding OA, Video assessment, Online assessment, or Interview, and "Role not stated" when no role is given.
   - The location is always the real assessment or meeting URL, never a placeholder.
   - Prep comes from sources from the last 2 years: reported questions from fastprep.io and LeetCode, then Reddit and Glassdoor, for coding tests; company values, format reports, and news for video assessments and interviews.
   - Events have no attendees, and I never email anyone for you.
5. Are there any upcoming interviews or assessments in your inbox that I should prep now?

Then:
- Save their name, roles, time zone, watched inboxes, and any changed defaults as memories.
- Create the interview-and-assessment prep routine, filled in with their details and defaults:
  - Gmail accounts: one gmail trigger, with an eventFilter limiting inboxEmail to exactly the addresses they chose, plus a classifier for assessment and interview emails.
  - Outlook accounts: a separate routine on an outlook trigger with the same prompt.
  - The prompt names every watched address and tells each run to read the email with the connector account it arrived in.
- Prep anything they named in step 5, and tell them what was set up and which inboxes are watched.
