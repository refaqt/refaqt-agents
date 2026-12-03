# 2026-12-03 — An email draft had typed dashes instead of real lists

## What happened

An agent in [refaqt/aqtuator](https://github.com/refaqt/aqtuator) wrote a price request to the
supplier SERAD as a Gmail draft. It put the lists in the plain-text body as lines that start with
"- ". Gmail does not indent such lines, so the email was hard to read. The user had to ask twice
before the draft used real lists.

## Why it went wrong

- No skill said how to format an email draft. The agent used plain text, because that is shorter.
- A plain-text body cannot hold a real list. Only an HTML body can.

## Prevention rule

- Write every email draft in `htmlBody` only. Do not add a plain-text `body` next to it.
- Use `<ul><li>` for bullet points, `<ol><li>` for numbered points, `<p>` for paragraphs and
  `<br>` for the line breaks in the signature.
- Never type "-", "•" or "1." by hand at the start of a line.

## Related

- [Advice skill, Email drafts](../../skills/advice/SKILL.md#email-drafts)
