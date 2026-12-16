# AI Interview Prep

AI Interview Prep watches the inboxes you choose, personal and school, on Gmail or Outlook, for assessments, interviews, and scheduling links, then creates a Google Calendar event at the right time with the requirements, sourced prep, and notes in the description. Every watched inbox triggers it automatically.

Load to Grok Bot: https://x.ai/bot/d6PYXTOWMWsSUINfnEQjL

## How it works

```mermaid
flowchart TD
    arrive["Email arrives in a watched inbox"] --> classify["Classifier"]
    classify -->|"not actionable"| quiet["Stop and say nothing"]
    classify -->|"actionable"| extract["Extract details"]
    extract --> dup["Duplicate check"]
    dup -->|"no existing event"| timing["Timing rules"]
    dup -->|"already on the calendar"| research["Research"]
    timing --> research
    research --> event["Calendar event"]
    event --> check["Self-check"]
    check --> report["Chat report"]
```

New mail in a watched inbox is classified first. Gmail addresses share one Gmail trigger, limited to the addresses chosen at setup. Each Outlook inbox uses a separate routine on an Outlook trigger with the same prompt. The job runs only for an invitation, link, confirmation, reminder, or scheduling request for a coding assessment, another online assessment, a recorded video assessment, a live interview, or a recruiter call. A matching event already on the calendar, including an earlier review event, is updated instead of duplicated, and its time is fixed when it breaks the timing rules. Research uses sources from the last 2 years, most recent first, and drops undated sources. The bot re-reads the saved event before it reports. The chat report is two to four short sentences: what was added, the top three things to prepare, and the event link. If the mail is not actionable, the bot stops and says nothing.

## What it handles

| Mail | What lands on the calendar |
| --- | --- |
| Coding online assessment, such as HackerRank, CodeSignal, Codility, or a take-home | The event ends at the real deadline, including overnight. An explicit clock time, or a window stated in hours, is exact. A window stated in days with no clock time ends at 11:59 PM on the received date plus that many days. The event lasts the stated duration, the upper end of a range, or 1 hour if none was given. Popup reminders fire 3 days and 1 day before. |
| Other online assessment, such as aptitude, skills, personality, or a game-based test | Same shape. The title type is Online assessment. |
| Recorded video or behavioral assessment, such as HireVue, Knockri, SHL, or Spark Hire | Same shape. The title type is Video assessment. |
| Live interview or recruiter call at a set time | That time and length, with the calendar's default reminders. |
| Self-schedule link, no date, or a deadline that has already passed | A 1-minute "Review & schedule:" event. The day is the arrival day if the email arrived at or before 11:29 PM in the owner's time zone, otherwise the next day. Slots stack backward from 11:59 PM, at most 20, then the next day. |

Job alerts, newsletters, application receipts, rejections, verification codes, and marketing mail are ignored.

## What the event contains

- **Title.** Exactly `[Company] – [Coding OA | Video assessment | Online assessment | Interview] – [Job title]`. No other type words. If the job title is missing, it is `Role not stated`. A review event is `Review & schedule: [Company] – [type] – [Job title]`.
- **Location.** The assessment, meeting, or scheduling URL, as a full https link, once. If the email has no URL, the location is empty and NOTES says so. The description does not repeat it.
- **Description.** The first line starts with `Deadline:` and gives the deadline in the email's zone and in the owner's zone, or `Deadline: none stated` for a review event. The second line starts with `Duration:`. Then REQUIREMENTS, PREPARATION, and NOTES.
- **Preparation.** Sources from the last 2 years only. Undated sources are dropped. Coding assessments start with fastprep.io and LeetCode, then Reddit and Glassdoor. If Reddit blocks a fetch, an archive mirror is the fallback. Video assessments and interviews use the company's site, reported question types, and recent news. The bot does not invent problems, values, or facts.

The received time comes from the email's internal date, converted to the owner's time zone before any date math. The UTC date is not used as the arrival day. Every other time is converted to that zone as well.

## Evaluation

I ran the bot on a real inbox of assessment invitations and checked each calendar event for correctness: the date, time, and length follow the deadline rules; the title format; a real assessment URL in the location; and the Deadline line first in the description.

| Category | Successes | Failures |
|---|---|---|
| Technical (HackerRank, CodeSignal, CoderPad, etc.) | 8 | 14 |
| Behavioral (HireVue recorded video, Chakra AI interview, etc.) | 7 | 6 |

## Quick start

1. Use a Grok Bot account.
2. Open the bot: https://x.ai/bot/d6PYXTOWMWsSUINfnEQjL
3. The [getting-started skill](skills/interview-prep-getting-started/SKILL.md) asks, one question at a time, for your name, target roles, and time zone, then which inboxes to watch. Personal and school addresses both count, on Gmail or Outlook. It connects each Gmail address as its own account, and each Outlook address on the Outlook connector. Then it offers Google Calendar, shares the defaults, and asks whether anything already in the inbox should be prepped.
4. It saves your name, roles, time zone, watched inboxes, and any changed defaults. It creates one routine on a Gmail trigger limited to the Gmail addresses you chose, and a separate routine on an Outlook trigger, with the same prompt, for each Outlook inbox. Every watched inbox triggers it automatically. It preps anything you named.

## Requirements

- A Grok Bot account
- The Gmail connector for each watched Gmail inbox, and the Outlook connector for each watched Outlook inbox
- The Google Calendar connector
- Research uses the bot's built-in web search, so no extra connectors

## Repo map

| Path | What it is |
| --- | --- |
| [routine/prompt.md](routine/prompt.md) | The job that runs when mail arrives. Placeholders in `{{...}}` are filled in at setup. |
| [routine/trigger.md](routine/trigger.md) | The Gmail trigger, the classifier, and the Outlook note |
| [skills/interview-prep-getting-started/SKILL.md](skills/interview-prep-getting-started/SKILL.md) | Onboarding |
| [docs/design-decisions.md](docs/design-decisions.md) | The choices, and why |
| [LICENSE](LICENSE) | MIT |

## Limitations

- The bot never replies to the email, never adds attendees, and never emails anyone.
- It does not create a Google Doc. Requirements, prep, and notes stay in the event.
- It does not invent questions, company values, or facts. A thin public record is written as an evidence gap.
- Sources older than 2 years, and undated sources, are out. Coding prep looks at fastprep.io and LeetCode first, then Reddit and Glassdoor, with an archive mirror if Reddit blocks the fetch.
- An unstated duration becomes 1 hour. A stated range uses the upper end. A day-count with no clock time ends at 11:59 PM on the received date plus that many days. A window stated in hours ends that many hours after the received time.
- Mail with no date, no computable deadline, or a deadline that has already passed becomes a 1-minute review event at the end of the day, at most 20, then the next day.
- Research is the bot's built-in web search. Gmail, Outlook, and Google Calendar are the connectors.

## License

[MIT](LICENSE). Copyright 2026.
