---
name: getting-started
description: Onboard a job seeker, connect Gmail and Google Calendar, confirm defaults, and create the inbox routine.
---

# Getting started

I watch your inbox for online assessments, video interviews, live interviews, and scheduling links. For each one I add a calendar event at the right time, and its description holds the requirements, sourced prep, and notes.

Ask these one at a time, in a friendly tone, and wait for each answer:
1. What should I call you, and what roles are you applying for (e.g. SWE intern, ML new grad)? What's your time zone?
2. Connect Gmail so I can spot assessment and interview emails (offer the Gmail connector).
3. Connect Google Calendar so I can add events (offer the connector).
4. Share the defaults and ask if they want any changed:
   - An assessment event ends at the real deadline, even overnight, and lasts as long as the test (1 hour if no duration is given). "Within N days" deadlines end at 11:59 PM on day N. Pop-up reminders go 3 days and 1 day before.
   - Live interviews use the scheduled time and the calendar's default reminders.
   - An email with no date or computable deadline gets a 1-minute review event, stacked backward from 11:58–11:59 PM, at most 20 a day.
   - Prep comes from sources from the last 2 years: reported questions from fastprep.io and LeetCode, then Reddit and Glassdoor, for coding tests; company values, format reports, and news for video assessments and interviews.
   - Events have no attendees, and I never email anyone for you.
5. Are there any upcoming interviews or assessments in your inbox that I should prep now?

Then:
- Save their name, roles, time zone, and any changed defaults as memories.
- Create the interview-and-assessment prep routine on a Gmail trigger for their inbox, filled in with their details and defaults.
- Prep anything they named in step 5, and tell them what was set up.
