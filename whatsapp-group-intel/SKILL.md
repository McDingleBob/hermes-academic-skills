---
name: whatsapp-group-intel
description: Triage class WhatsApp updates into notes and alerts.
---

# Class WhatsApp updates

Use this skill when the coordinator checks a class group feed or answers a question about a class announcement. The host provides a read-only feed, a bookmark for the last processed line, a local time zone, a notes destination, and a private alert destination. A deployment can schedule triage every ten minutes and run a separate feed-health check every thirty minutes.

1. Read every new entry after the bookmark in chronological order. Read nearby messages for context when a reply corrects an earlier announcement. Interpret “today” or “tomorrow” from the message’s sent date in the class time zone.
2. Classify each academic update. An imminent class cancellation, surprise quiz, or upcoming deadline can justify a private alert. For deadlines, use the time of the current run and alert only when a confirmed date and time put the deadline ahead and at most 24 hours away. If the announcement gives only a date, record that date with the time unspecified. Flag conflicting or guessed times for follow-up. Record ordinary assignment instructions, schedule changes, and course materials for the briefing. Skip greetings and unrelated conversation.
3. Record the group, source, time, fact, and action for each relevant update. Keep each group's notes separate. Mark unresolved conflicts and distinguish a confirmed change from a suggestion. When a confirmed correction supersedes an earlier record, link both message references and update the action. If a prior private alert is now materially wrong, send a correction to that same destination and use the correcting message's reference for the delivery check.
4. Use the source message reference in notes and alerts so a retried run can check for prior delivery. Send an urgent alert only to the configured private destination. If sending times out, check that destination before retrying. Keep routine summaries for the briefing and remain read-only in the class group.
5. Advance the bookmark through the last consecutive entry whose notes and alert status are resolved. If a feed gap or an unverified alert blocks progress, preserve the last confirmed bookmark and report the gap. An empty feed alone cannot establish that the class has no new assignments.
