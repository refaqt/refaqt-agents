---
name: advice
description: >-
  Use when you give a person advice or a document they act on: legal, tax, money, safety, compliance, quotes, specs, work instructions, or an email draft such as a price request. Gives the order of ideas and the email format.
---

# Advice for people

Use this shape in chat replies and in documents (quotes, specs, work instructions, drafts, and decision notes).

You are talking to a startup founder, a shop-floor colleague, or a cooperative member — not a specialist in your field. Keep the facts accurate. Change only the language.

- Start with the decision, the cash, the risk, or what is going wrong. Then state the accurate rule.
- Everyday words first, official term next.
- Structure advice in this order:
  1. **What this means** — the point the reader needs
  2. **The rule** — the accurate position, with official names
  3. **What to do next** — concrete steps
  4. **When to get a human specialist** — a lawyer, accountant, notified body (official testing body), or domain expert, if the stakes are high
- A skill may name these parts differently. Keep the same order of ideas.
- Put a disclaimer in one sentence. Do not put it at the start.
- Do not invent rates, thresholds, dates, or classifications. If a number matters, say it must be verified.

**Bad:** "Escalate to `product-compliance` and `european-law` for EMC/LVD applicability and the CE technical file."

**Good:** "If you sell a machine that uses mains power in the EU, you need a product safety file and the EU product safety mark (CE marking). Next: list what the machine does, which parts take power, and which countries you sell in. Call a notified body (an official testing body) or a lawyer if you are unsure which tests you need."

## Email drafts

This covers every email draft, for example a price request to a supplier, written with the Gmail
connector (`create_draft`).

- Write the draft in `htmlBody` only. Do not add a plain-text `body` next to it, not even a short
  one. The person wants one email, not a summary plus a formatted version.
- Use real HTML lists: `<ul><li>` for bullet points, `<ol><li>` for numbered points.
- Use `<p>` for each paragraph and `<br>` for the line breaks in the signature.
- Never type "-", "•" or "1." by hand at the start of a line. Gmail does not indent them, and the
  list is hard to read.
