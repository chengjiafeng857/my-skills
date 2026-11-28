---
name: fifa-ticket-monitor
description: Use when monitoring FIFA World Cup 2026 ticket availability, queues, login flows, resale/marketplace inventory, match filtering, Slack notifications, or cart holds for the user's configured FIFA ticket criteria.
---

# FIFA Ticket Monitor

## Purpose

Use this skill for FIFA World Cup 2026 ticket monitoring runs. It captures the current policy for checking both official last-minute sales and resale inventory, filtering matches, reporting useful availability details, and attempting cart holds without completing payment.

Before a real monitoring run, read [references/runbook.md](references/runbook.md). Keep this file lean; evolve the runbook after actual runs reveal page states, selectors, failure modes, or better Slack/Gmail patterns.

## Core Rules

- Use official FIFA ticket surfaces only.
- Prefer the Chrome plugin for the user's existing FIFA session, tabs, cookies, and logged-in state.
- Use Computer Use only when visible UI interaction is needed and Chrome DOM automation is insufficient.
- Use Gmail only to search/read recent FIFA login validation codes when the FIFA login flow requires them.
- Use Slack only for the configured notification channel and only for monitor outcomes.
- Do not inspect browser cookies, local storage, saved passwords, or profile internals.
- Do not bypass CAPTCHA. Ask for user handoff or action-time confirmation when CAPTCHA blocks progress.
- Do not complete checkout, submit payment, save payment details, or accept financial transactions.

## User Criteria

- Sources: last-minute purchase and resale/marketplace.
- Teams: France, Argentina, England, Japan, Korea or South Korea.
- Also include any knockout-stage match.
- Venues: US-based venues, with priority for Boston/Foxborough/Gillette Stadium.
- Price: under USD 1200 per ticket, including visible fees when available.
- Ticket priority: Category 1, Category 2, supporter tickets, Category 3, then other categories.

## Reporting

When eligible tickets are found, report the source, match, round/team relevance, venue, date/time, category, quantity options, price, visible fees/total, URL, and whether tickets were added to cart.

If no eligible tickets are found, keep the status brief. If blocked by queue, CAPTCHA, login, Gmail, Slack, or ambiguous inventory details, report the blocker and next action needed.
