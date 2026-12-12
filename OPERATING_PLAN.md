# VIR STUDIO — Delivery Plan (Free-tier first)

## Immediate goal
Get the Instagram page moving again with a repeatable, measurable workflow while building a single team dashboard.

## Phase 1 — Current prototype
- Static Team Command Center at the repository root.
- Six role cards and local instruction draft box.
- Owner approval policy displayed.
- This is not yet an AI runtime and localStorage does not sync between browsers.

## Phase 2 — Content sprint
1. Audit the latest 30 days of Instagram Reels (or all available posts if fewer).
2. Establish baseline: views, reach, average watch time, skip rate, saves, shares, profile actions, follows.
3. Build a two-pillar calendar: doctors/clinics + freelance editing/AI workflow.
4. Prepare 3 distinct reel packs: concept, hooks, script, caption, voice direction, visual plan, edit decision list.
5. Owner reviews before any post.

## Phase 3 — Free-tier team runtime
- Use a provider with a genuinely available free tier; confirm current quota before integration.
- Keep API keys on a server-side function or local server, never in browser JavaScript or a public repository.
- Add task persistence, event log, status updates, and approval queue.
- Add voice only after verifying the provider's current free plan and the owner's account access.
- If Claude Code or an API requires a paid plan, do not silently switch to a paid route. Offer a manual/ChatGPT-assisted workflow instead.

## Required owner inputs
- Latest Instagram Insights export/screenshots (last 30 days; include Reels retention metrics if available).
- Confirm the intended Instagram handle and that the owner wants analysis only, not auto-posting.
- Optional: a sample raw clip and its finished edit, for editor-style calibration.
- Optional: existing brand assets/logo and approved portfolio examples.
- Voice: no ElevenLabs key needed yet. First check whether the account's free quota is available; never ask the owner to paste a secret into chat.

## Guardrails
- No paid subscription, API billing, domain purchase, or external service activation without explicit approval.
- No automated posting or DMs.
- No invented analytics, clients, leads, or completed edits.
- All medical-client content is subject to owner and client review and applicable professional rules.
