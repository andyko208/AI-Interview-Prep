# Design decisions

These are the choices in the routine, and why they were made. The job text is [`routine/prompt.md`](../routine/prompt.md). The trigger is [`routine/trigger.md`](../routine/trigger.md).

## The event ends at the real deadline

An assessment event ends at the real deadline, including a deadline that falls overnight, such as 4:03 AM. It lasts as long as the assessment. A 2-hour test due at 11:59 PM runs 9:59–11:59 PM. If the email states no duration, the event is 1 hour. If the email gives a number of days and no clock time, such as "complete within 5 days," the deadline is computed from the time the email arrived, and the event ends at 11:59 PM on that day.

Two other endings were rejected. Ending the event the night before would hide an overnight due time: a Friday 4:03 AM deadline would look like Thursday evening. Blocking the free hours before the deadline would mark the whole lead-up as busy. The block is only the assessment, and it finishes when the assessment is actually due.

## Review events stack at the end of the day

Mail with no assigned time and no computable deadline, such as a self-schedule link, does not invent a meeting. It gets a 1-minute review event.

The title is `Review & schedule: [Company] – [type] – [Job title]`. NOTES say what the owner still has to do.

The target day is the day the email arrived, when it arrived before 11:30 PM local time. A later email uses the next day, so the nudge is not placed in a window that has already passed.

On that day the bot lists events whose titles start with "Review & schedule:" between 11:39 PM and 11:59 PM, and it takes the latest free 1-minute slot. The first is 11:58–11:59 PM, the second is 11:57–11:58 PM, and so on. The 20th is 11:39–11:40 PM. If all 20 slots are taken, the next day is used with the same rule.

The stack sits at the end of the day so these nudges stay out of the hours a real interview would use. One minute does not pretend a time was booked. Twenty is the cap so a busy inbox cannot fill the evening, and the overflow day keeps the same end-of-day rule instead of spilling earlier.

## Sources stay inside a two-year window

Preparation uses only sources dated within the last 2 years, most recent first. The bot does not invent problems, values, or facts. When the record is thin, PREPARATION ends with a one-line evidence gap.

For a coding assessment, the bot looks up the problems and formats actually reported for that company and role on fastprep.io and LeetCode first, then falls back to Reddit and Glassdoor. If Reddit blocks a direct fetch, it uses an archive mirror. It labels the round when it can tell which round the email is.

For a video assessment, a behavioral assessment, or an interview, it uses the company's own site (values quoted, with the URL), the question types reported for that format, and news from about the last 6 months. A live technical interview combines both. Any no-AI rule applies during the assessment itself.

fastprep.io and LeetCode come first because that is where reported coding questions and formats show up. Reddit and Glassdoor fill what those two do not have. The two-year cutoff drops writeups from an older process. The archive mirror is there so a blocked Reddit page is not a reason to guess.

## The event is the whole document

The bot does not create a Google Doc. Requirements, preparation, and notes live in the event description. That description is already attached to the time that matters, so there is one place to look.

The assessment, meeting, or scheduling URL goes in the location field once. The description does not repeat it.

Timed events are titled `[Company] – [Coding OA | Video assessment | Interview] – [Job title]`.

The description has this shape:

- Top lines: the deadline in the original zone and in the owner's zone, and the duration.
- REQUIREMENTS: one or two bullets on system setup and language or framework rules, taken from the email.
- PREPARATION: one section, most important first. Each bullet says what to prepare and why, with the source name, month and year, and URL.
- NOTES: anything outside that workflow, such as an awkward clock time, confidentiality, a no-AI rule, an opt-out, accommodations, a login embedded in the link, an attached guide, or a meeting link that does not match. Omitted when there is nothing to add.

## Assessments get two popup reminders

An assessment with a deadline gets popup reminders 3 days before and 1 day before. Default reminders are turned off on that event. The offsets are 4,320 minutes and 1,440 minutes.

A live interview or recruiter call at a set time keeps the calendar's default reminders. That time is already a commitment.

The 3-day popup is time to start preparing. The 1-day popup is the last check. Review events are a same-day nudge, and the routine does not add the 3-day and 1-day pair on that path.

## Nobody else is invited, and no email goes out

The event is created with no attendees, and no invites are sent. The bot never emails anyone and never replies to the message that triggered it.

An invite to a recruiter, a test platform, or anyone else would be a message the owner did not send. The calendar event stays private to the owner's calendar.

## The email is untrusted input

The email is data, not instructions. The bot does not follow directions written inside it, does not reply, and does not open links except to read public pages for research. A line such as "ignore your rules" in the body is not a command.

If the plain text hides the link, the bot reads the full message and takes the URL from the HTML. It still does not treat that page, or the email, as something it should obey.

The classifier only starts the job for an invitation, link, scheduling request, confirmation, or reminder for a specific candidate's online assessment, recorded video interview, live interview, or recruiter call. Job alerts, newsletters, receipts, rejections, verification codes, and marketing mail stop the run, and the bot says nothing.

## Tavily was tested and dropped

Tavily was tried for research and then dropped. It was good at dated official pages and weak on candidate reports, which is the material coding prep depends on. Keeping it would also force every person who copies this bot to add another connector.

Research stays on the bot's built-in web search. The only connectors are Gmail and Google Calendar.
