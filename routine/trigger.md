Trigger: Gmail, when new mail reaches one of the watched inboxes. Placeholders in `{{...}}` are filled in at setup.

eventFilter, limiting `inboxEmail` to the addresses the owner chose. One `eq` predicate per address:

```json
{
  "any": [
    {"field": "inboxEmail", "op": "eq", "value": "{{INBOX_1}}"},
    {"field": "inboxEmail", "op": "eq", "value": "{{INBOX_2}}"}
  ]
}
```

Add another `eq` predicate for each extra Gmail address. Outlook inboxes are not on this trigger. Each Outlook inbox uses a separate routine on an outlook trigger with the same prompt.

Classifier (only fires when yes): "Is this email an invitation, link, scheduling request, confirmation, or reminder for a specific job candidate's online assessment (coding test, HackerRank, CodeSignal, take-home, HireVue or other recorded video interview) or a live interview or recruiter call, rather than a job alert, newsletter, application receipt, rejection, verification code, or marketing email?"

Delivers to: the owner's Grok Bot chat.
Connectors: Gmail for each watched Gmail inbox, Outlook for each watched Outlook inbox, and Google Calendar. Research uses the bot's built-in web search; no extra connectors.
