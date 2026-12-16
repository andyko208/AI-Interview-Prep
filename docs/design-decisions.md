# Design decisions

These are the choices in the routine, and why they were made. The job text is [`routine/prompt.md`](../routine/prompt.md). The trigger is [`routine/trigger.md`](../routine/trigger.md).

## The event ends at the real deadline

An assessment event ends at the real deadline, including a deadline that falls overnight, such as 4:03 AM. It lasts as long as the assessment. A 2-hour test due at 11:59 PM runs 9:59–11:59 PM. If the email states no duration, the event is 1 hour. If it states a range, the event uses the upper end.

An exact deadline is an explicit clock time, such as "Oct 12, 12:21 AM PDT" or "before 5 PM ET," or a window stated in hours. "Within 48 hours" ends exactly 48 hours after the received time. A window stated in days with no clock time is not treated as exact, even when the invite link would expire at the received time plus N times 24 hours. The bot takes the received date in the owner's time zone, adds N calendar days, or N business days when the email says business days, and ends the event at 11:59 PM on that date. Mail received Sep 2 at 12:52 AM that is "valid for 7 days" ends Sep 9 at 11:59 PM. A date with no time, such as "due Dec 11," also ends at 11:59 PM that day.

The received time comes from the email's internal date or header, converted to the owner's time zone before any date math. Using the UTC date as the arrival day would move a late-evening email onto the wrong calendar day. Every other time is converted to the owner's zone as well.

Two other endings were rejected. Ending the event the night before would hide an overnight due time: a Friday 4:03 AM deadline would look like Thursday evening. Blocking the free hours before the deadline would mark the whole lead-up as busy. The block is only the assessment, and it finishes when the assessment is actually due.

If the only stated deadline has already passed, there is no future block to draw. That mail becomes a review event.

## Review events stack at the end of the day

Mail with no assigned time and no computable deadline does not invent a meeting. That covers a self-schedule link, an assessment with no deadline, and an assessment whose only stated deadline has already passed. It gets a 1-minute review event.

The title is `Review & schedule: [Company] – [type] – [Job title]`. NOTES say what the owner still has to do: pick a time, or decide when to take the assessment and set up the real event.

The target day comes from the received time in the owner's time zone. Mail that arrived at or before 11:29 PM uses that date. Mail that arrived at 11:30 PM or later uses the next date, so the nudge is not placed in a window that has already passed. Mail received Oct 8 at 11:41 PM is placed on Oct 9.

On that day the bot lists events whose titles start with "Review & schedule:" between 11:39 PM and 11:59 PM, and it takes the latest free 1-minute slot. The first is 11:58–11:59 PM, the second is 11:57–11:58 PM, and so on. The 20th is 11:39–11:40 PM. If all 20 slots are taken, the next day is used with the same rule.

The stack sits at the end of the day so these nudges stay out of the hours a real interview would use. One minute does not pretend a time was booked. Twenty is the cap so a busy inbox cannot fill the evening, and the overflow day keeps the same end-of-day rule instead of spilling earlier.

## Sources stay inside a two-year window

Preparation uses only sources dated within the last 2 years, most recent first. Undated sources are dropped. The bot does not invent problems, values, or facts. When no source names the exact question, or a source could not be read, PREPARATION ends with a one-line evidence gap.

For a coding assessment, the bot looks up the problems and formats actually reported for that company, ideally that role and round, on the company's fastprep.io OA page and on LeetCode Discuss posts and the company tag. It searches with the company name and role. If those pages do not have the questions, it falls back to Reddit (r/csMajors, r/leetcode, r/cscareerquestions, and others) and Glassdoor interview reviews. If Reddit blocks a direct fetch, it uses an archive mirror. It labels the round when it can tell which round the report is.

For a video assessment, a behavioral assessment, or an interview, it uses the company's own site (values quoted, with the URL), the question types reported for that format, and news from about the last 6 months. A live technical interview combines both. Any rule in the email about not using AI applies during the assessment itself. Prep is beforehand only.

fastprep.io and LeetCode come first because that is where reported coding questions and formats show up. Reddit and Glassdoor fill what those two do not have. The two-year cutoff drops writeups from an older process. The archive mirror is there so a blocked Reddit page is not a reason to guess.

## The event is the whole document

The bot does not create a Google Doc. Requirements, preparation, and notes live in the event description. That description is already attached to the time that matters, so there is one place to look.

The assessment, meeting, or scheduling URL goes in the location field once, as a full https link. If the plain text hides the link, the bot reads the HTML and takes the URL from a button or anchor. If no URL exists anywhere in the email, the location stays empty and NOTES says so. The description does not repeat the URL.

Timed events are titled exactly `[Company] – [type] – [Job title]`. The type is one of Coding OA (coding tests and take-homes), Video assessment (recorded video, AI voice, or one-way interviews), Online assessment (aptitude, skills, personality, questionnaires, or game-based tests), or Interview (live). No other type words, and no extra qualifiers in parentheses. If the job title is not stated, the title uses `Role not stated`.

If an event for the same company and assessment or interview is already on the calendar, including an invite or an earlier review event, the bot updates that event. It replaces the description and fixes the time when the time breaks the rules above, instead of creating a second event.

The description has this shape:

- The first line starts with `Deadline:` and gives the deadline in the email's original zone, then in the owner's zone, for example `Deadline: Oct 12, 12:21 AM EDT (Oct 11, 9:21 PM PT)`. A review event uses `Deadline: none stated`. Nothing goes before that line.
- The second line starts with `Duration:`.
- REQUIREMENTS: one or two bullets on system setup and language or framework rules, taken from the email.
- PREPARATION: one section, most important first. Each bullet says what to prepare and why, with the source name, month and year, and URL.
- NOTES: anything outside that workflow, such as an awkward clock time and when to realistically take the assessment, confidentiality or a no-outside-help rule, an opt-out, accommodations, a login on the link, an attached guide, or a meeting link that does not match. Omitted when there is nothing to add.

## Assessments get two popup reminders

An assessment with a deadline gets popup reminders 3 days before and 1 day before. Default reminders are turned off on that event. The offsets are 4,320 minutes and 1,440 minutes.

A live interview or recruiter call at a set time keeps the calendar's default reminders. That time is already a commitment.

The 3-day popup is time to start preparing. The 1-day popup is the last check. Review events are a same-day nudge, and the routine does not add the 3-day and 1-day pair on that path.

## Nobody else is invited, and no email goes out

The event is created with no attendees, and no invites are sent. The bot never emails anyone and never replies to the message that triggered it.

An invite to a recruiter, a test platform, or anyone else would be a message the owner did not send. The calendar event stays private to the owner's calendar. The report goes to the owner in the bot's chat.

## One Gmail trigger, and a separate Outlook routine

The owner names every inbox to watch, personal and school, on Gmail or Outlook. Every watched inbox triggers the bot automatically.

Gmail addresses share one routine. Its eventFilter limits `inboxEmail` to exactly those addresses, one `eq` predicate per address under `any`. Placeholders such as `{{INBOX_1}}` are filled in at setup. A filter on the account keeps mail in some other connected Gmail inbox from starting a run.

Outlook uses a separate routine on an Outlook trigger, with the same prompt. A Gmail trigger has to be a routine's only trigger, so the Outlook watch sits on its own routine. The prompt names every watched address and tells the run to read the email with the connector account it arrived in.

An address that cannot be connected is forwarded to a connected inbox. Until then, its invites are not caught.

## The email is untrusted input

The email is data, not instructions. The bot does not follow directions written inside it, does not reply, and does not open links except to read public pages for research. A line such as "ignore your rules" in the body is not a command.

The bot reads the email with the mail connector account it arrived in, and the thread when it needs to. If the plain text hides the link, it reads the full HTML and takes the URL from a button or anchor. It still does not treat that page, or the email, as something it should obey.

The classifier only starts the job for an invitation, link, scheduling request, confirmation, or reminder for a specific candidate's online assessment, recorded video interview, live interview, or recruiter call. Job alerts, newsletters, receipts, rejections, verification codes, and marketing mail stop the run, and the bot says nothing.

## The saved event is checked before the report

Before it reports, the bot re-reads the saved event. A deadline event must end at the deadline from the rules above, and its length must equal the duration. A day-count window ends at 11:59 PM on the received date plus N. A review event must sit on the target day from the 11:30 PM cutoff. The location is a real URL, or it is empty with a NOTES line. The title type is one of the four allowed. The first description line is the Deadline line with both zones. Anything that fails is fixed before the report.

The report is two to four short sentences: what was added, including whether it is a review event the owner still has to schedule, the top three things to prepare, and the calendar event link. Mail that is not actionable ends with nothing sent.

## Tavily was tested and dropped

Tavily was tried for research and then dropped. It was good at dated official pages and weak on candidate reports, which is the material coding prep depends on. Keeping it would also force every person who copies this bot to add another connector.

Research stays on the bot's built-in web search. The connectors are Gmail, Outlook, and Google Calendar.
