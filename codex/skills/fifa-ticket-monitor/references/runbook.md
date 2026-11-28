# FIFA Ticket Monitor Runbook

## Trigger

Use this runbook when the user asks to monitor, start, resume, refine, or debug FIFA World Cup 2026 ticket checks for their configured criteria.

## Tools

- Chrome: primary tool for existing FIFA tabs and logged-in browser state.
- Computer Use: fallback for visible UI interaction that Chrome automation cannot handle.
- Gmail: read-only search for recent FIFA validation or OTP emails when login asks for a code.
- Slack: notify the configured channel when there is an actionable result or blocker.
- Codex automations: use for hourly monitoring or recurring follow-ups.

## Target Surfaces

- Last-minute sales: `fwc26-shop-usd.tickets.fifa.com` and `access.tickets.fifa.com` waiting-room flows.
- Resale/marketplace: `fwc26-resale-usd.tickets.fifa.com`.
- FIFA public tickets page may be used only as a launch page to reach official sales or marketplace links.

## Monitoring Workflow

1. Claim existing FIFA Chrome tabs when present. Prefer tabs already in a queue, ticket listing, cart, or authenticated state.
2. If a waiting room is active, watch for the Enter button. Click it while available. Do not reload away from an active queue/cart state unless necessary.
3. If login is required, proceed only through the official FIFA login flow. If a validation code is requested, search Gmail for recent FIFA verification/validation/OTP emails from the last 10 minutes, read the latest plausible code, enter it, and continue. Do not modify, send, archive, or label email.
4. If CAPTCHA appears, stop the run path and ask the user to solve or authorize handoff. Do not bypass it.
5. Once inventory or match listings are visible, inspect both last-minute sales and resale if accessible.
6. Filter matches by teams, knockout stage, US venue, and Boston/Foxborough priority.
7. Click into eligible games with available tickets. Capture category, quantity, price, fees/total if visible, availability, and URL.
8. If tickets clearly meet all criteria and adding to cart does not require payment, try to add tickets using the priority order. Do not proceed to checkout/payment.
9. If any criterion is ambiguous, do not add to cart. Report the ambiguity.

## Match Filters

Eligible if any condition matches:

- Team includes France, Argentina, England, Japan, Korea, or South Korea.
- Round is knockout stage, including Round of 32, Round of 16, quarter-final, semi-final, third-place match, or final.

Venue preference:

- Must be US-based unless the user overrides.
- Prioritize Boston, Foxborough, Gillette Stadium, or Boston Stadium references.

Price:

- Only consider tickets under USD 1200 per ticket.
- Include visible fees in the evaluation when the UI exposes them.
- If only subtotal/total is visible, compute per-ticket price only when quantity is clear.

Category priority:

1. Category 1 / Cat 1.
2. Category 2 / Cat 2.
3. Supporter tickets.
4. Category 3 / Cat 3.
5. Other eligible categories.

## Slack Notifications

Search for channel `fifa-ticket` on each run unless a known channel ID has been supplied in the conversation. If not found, report in the Codex thread and do not create a Slack channel unless the user explicitly authorizes it.

Send Slack notification only for:

- Eligible tickets found.
- Tickets added to cart.
- Cart requires immediate user checkout/action.
- CAPTCHA or login blocks progress.
- Gmail code retrieval fails.
- Slack channel resolution fails after previously working.

Avoid posting verification codes, personal data, payment details, or sensitive account information.

Suggested Slack format:

```text
FIFA ticket monitor: eligible tickets found
Source: <last-minute|resale>
Match: <teams/round>
Venue/date: <venue>, <date/time>
Ticket: <category>, <quantity>, <price/fees>
Action: <added to cart|not added because ...>
URL: <current URL>
```

## Safety Boundaries

- Do not solve or bypass CAPTCHA without user involvement.
- Do not complete payment or checkout.
- Do not save payment methods or passwords.
- Do not accept final financial confirmations.
- Do not create Slack channels unless explicitly authorized.
- Do not expose Gmail verification codes in Slack or final reports unless the user explicitly asks and it is necessary.

## Run Notes To Preserve

After actual runs, update this runbook with:

- Stable selectors or page text for queue, enter, login, inventory, category, price, quantity, cart, and errors.
- Known FIFA URLs that work or redirect.
- CAPTCHA/login failure modes.
- Slack channel ID if resolved.
- Example listing shapes and parsing decisions.
- Any page behavior that affects whether a cart hold is safe.
