# VIR STUDIO AI Team Desk

A free-tier static dashboard prototype for the six-role VIR STUDIO workflow.

## Current state
- Six role cards: Riya, Priya, Neha, Pooja, Ananya and Simran.
- Owner instruction box saves drafts in the current browser's local storage only.
- Clear status labels show that agents are not yet connected.
- No Instagram publishing, DM sending, ElevenLabs calls, or AI agent execution is enabled.

## Free deployment
This is a static HTML page and can be hosted with GitHub Pages at no hosting cost within GitHub's applicable plan limits. Enable Pages in the repository settings and choose the `main` branch / root folder.

## Next engineering steps
1. Bring in the six agent prompts from the supplied ZIP and map them to roles.
2. Add a backend/worker for AI calls; never put provider API keys in browser JavaScript.
3. Select an AI provider that has a usable free tier and enforce usage limits.
4. Add persistent task storage and real activity updates.
5. Add optional voice provider integration only after checking current free-tier limits.
6. Require VIR's explicit approval before posting or sending messages.

## Important
The current dashboard is a UI prototype, not a multi-agent runtime. Local instructions are stored only in the browser that entered them and are not shared across devices or agents.
