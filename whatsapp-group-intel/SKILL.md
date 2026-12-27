---
name: whatsapp-group-intel
description: Triage new entries in a class WhatsApp feed into private alerts, academic notes, and routine conversation.
---

# Class WhatsApp updates

Use this skill when the coordinator checks a class group feed or answers a question about a class announcement. The host provides a read-only feed, a bookmark for the last processed line, a local time zone, a notes destination, and a private alert destination. A deployment can schedule triage every ten minutes and run a separate feed-health check every thirty minutes.

1. Read every new entry after the bookmark in chronological order. Read nearby messages for context when a reply corrects an earlier announcement. Convert times to the class time zone before interpreting “today” or “tomorrow.”
2. Classify each academic update. An imminent class cancellation, surprise quiz, or deadline within 24 hours can justify a private alert. Record ordinary assignment instructions, schedule changes, and course materials for the briefing. Skip greetings and unrelated conversation.
3. Record the group, source, time, fact, and action for each relevant update. Keep each group's notes separate. Mark unresolved conflicts and distinguish a confirmed change from a suggestion.
4. Send a private alert once per urgent item. Keep routine summaries for the briefing. Remain read-only in the class group.
5. Advance the bookmark after processing. If the feed is missing or disconnected, report its status. An empty feed alone cannot establish that the class has no new assignments.
