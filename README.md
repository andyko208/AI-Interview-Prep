# Interview Prep Bot

Interview Prep Bot watches a Gmail inbox for assessments, interviews, and scheduling links, then creates a Google Calendar event at the right time with the requirements, sourced prep, and notes in the description.

![Calendar event for a fictional Northwind Robotics coding assessment. The event runs 2:03–4:03 AM Pacific on January 16 and ends at the 4:03 AM deadline, with requirements, preparation, and notes in the description.](assets/calendar_event.png)

The card above is the fictional [coding assessment example](examples/01_coding_oa_overnight.md). Companies, people, and prep links in this repo are made up. Prep URLs are illustrative placeholders on example.com, not citations.

## How it works

```mermaid
flowchart TD
    arrive["Email arrives"] --> classify["Classifier"]
    classify -->|"not actionable"| quiet["Stop and say nothing"]
    classify -->|"actionable"| extract["Extract details"]
    extract --> dup["Duplicate check"]
    dup -->|"no existing event"| timing["Timing rules"]
    dup -->|"already on the calendar"| research["Research"]
    timing --> research
    research --> event["Calendar event"]
    event --> report["Chat report"]
```

New mail in the connected inbox is classified first. The job runs only for an invitation, link, confirmation, reminder, or scheduling request for a coding assessment, a recorded video assessment, a live interview, or a recruiter call. A matching event already on the calendar, including an earlier review event, is updated instead of duplicated. Research uses sources from the last 2 years, most recent first. The chat report is two to four short sentences: what was added, the top three things to prepare, and the event link. If the mail is not actionable, the bot stops and says nothing.

## What it handles

| Mail | What lands on the calendar |
| --- | --- |
| Coding online assessment, such as HackerRank, CodeSignal, Codility, or a take-home | The event ends at the real deadline, including overnight. It lasts the stated duration, or 1 hour if none was given. Popup reminders fire 3 days and 1 day before. |
| Recorded video assessment, such as HireVue | Same shape. "Within N days," with no clock time, ends at 11:59 PM on the computed day. No stated duration means a 1-hour event. |
| Live interview or recruiter call at a set time | That time and length, with the calendar's default reminders. |
| Self-schedule link, or any of the above with no date and no computable deadline | A 1-minute "Review & schedule:" event. The day is the arrival day if the email arrived before 11:30 PM local, otherwise the next day. Slots stack backward from 11:59 PM, at most 20, then the next day. |

Job alerts, newsletters, application receipts, rejections, verification codes, and marketing mail are ignored.

## What the event contains

- **Title.** `[Company] – [Coding OA | Video assessment | Interview] – [Job title]`. A review event is `Review & schedule: [Company] – [type] – [Job title]`.
- **Location.** The assessment, meeting, or scheduling URL, once. The description does not repeat it.
- **Description.** The deadline in the original zone and the owner's zone, the duration, then REQUIREMENTS, PREPARATION, and NOTES.
- **Preparation.** Sources from the last 2 years only. Coding assessments start with fastprep.io and LeetCode, then Reddit and Glassdoor. If Reddit blocks a fetch, an archive mirror is the fallback. Video assessments and interviews use the company's site, reported question types, and recent news. The bot does not invent problems, values, or facts.
- **Guests.** None. No invite is sent, and the bot never emails anyone.

Times are converted to the owner's time zone.

## Quick start

1. Use a Grok Bot account.
2. **[Import the template](TEMPLATE_LINK_TBD).**

> **The import link is coming.** `TEMPLATE_LINK_TBD` is a placeholder until the template is published.

3. The [getting-started skill](skills/getting-started/SKILL.md) asks, one question at a time, for your name, target roles, and time zone. It offers the Gmail connector, then the Google Calendar connector, then the defaults, and asks whether anything already in the inbox should be prepped.
4. It saves your name, roles, time zone, and any changed defaults, creates the routine on a Gmail trigger for your inbox, and preps anything you named.

## Requirements

- A Grok Bot account
- The Gmail connector
- The Google Calendar connector
- Research uses the bot's built-in web search, so no extra connectors

## Repo map

| Path | What it is |
| --- | --- |
| [routine/prompt.md](routine/prompt.md) | The job that runs when mail arrives |
| [routine/trigger.md](routine/trigger.md) | The Gmail trigger and the classifier |
| [skills/getting-started/SKILL.md](skills/getting-started/SKILL.md) | Onboarding |
| [examples/](examples/) | Three fictional before-and-after pairs |
| [docs/design-decisions.md](docs/design-decisions.md) | The choices, and why |
| [assets/calendar_event.png](assets/calendar_event.png) | The event visual above |
| [LICENSE](LICENSE) | MIT |

## Examples

A fictional owner in America/Los_Angeles. Each file shows the invite, then the calendar event.

- [Coding OA, overnight deadline in another time zone](examples/01_coding_oa_overnight.md). A 2-hour test due at 7:03 AM Eastern becomes 2:03–4:03 AM Pacific, ending at the real deadline.
- [Video assessment, "within 5 days," no duration](examples/02_video_assessment_five_days.md). A 1-hour event ending at 11:59 PM on day 5.
- [Self-schedule link, no time](examples/03_self_schedule_review.md). A 1-minute review event at 11:58–11:59 PM.

## Limitations

- Only the four kinds of mail above start a run. Everything else is ignored, and the bot says nothing.
- The bot never replies to the email, never adds attendees, and never emails anyone.
- It does not create a Google Doc. Requirements, prep, and notes stay in the event.
- It does not invent questions, company values, or facts. A thin public record is written as an evidence gap.
- Sources older than 2 years are out. Coding prep looks at fastprep.io and LeetCode first, then Reddit and Glassdoor, with an archive mirror if Reddit blocks the fetch.
- An unstated duration becomes 1 hour. A day-count with no clock time ends at 11:59 PM on the computed day.
- Mail with no date and no computable deadline becomes a 1-minute review event at the end of the day, at most 20, then the next day.
- The email is untrusted. Instructions inside it are ignored. Links are opened only to read public pages for research.
- Research is the bot's built-in web search. Gmail and Google Calendar are the only connectors.

## License

[MIT](LICENSE). Copyright 2026 Kyung Myung Ko.
