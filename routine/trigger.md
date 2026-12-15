Trigger: Gmail, when new mail reaches the owner's connected inbox (filter: inboxEmail eq <owner's address>).
Classifier (only fires when yes): "Is this email an invitation, link, scheduling request, confirmation, or reminder for a specific job candidate's online assessment (coding test, HackerRank, CodeSignal, take-home, HireVue or other recorded video interview) or a live interview or recruiter call, rather than a job alert, newsletter, application receipt, rejection, verification code, or marketing email?"
Delivers to: the owner's Grok Bot chat.
Connectors: Gmail, Google Calendar. Research uses the bot's built-in web search; no extra connectors.
