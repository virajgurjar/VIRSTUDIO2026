# VIR STUDIO Team Command Center

A free static dashboard prototype for the VIR STUDIO content and social workflow.

## Included in this build
- Team roles: Riya (research), Priya (scripts), Neha (voice), Pooja (visuals), Ananya (editing), Simran (social operations), plus two planned hires (graphics designer and social account admin).
- Task board with owner, due date and status.
- Posting slot register that records proposed date, time, platform, format and owner approval.
- Approval queue.
- Manual Reel performance log: views, reach, average watch time, skip rate, saves, shares and team learning notes.
- Account safety checklist.
- Owner approval rule; no auto-publishing, DM sending or account setting changes.

## Free hosting
This is a static HTML/CSS/JavaScript site and can be hosted on GitHub Pages within the applicable free-plan limits. The repository includes a GitHub Actions Pages workflow; enable Pages in repository Settings if it is not already enabled.

## Important limitations
- All dashboard data is stored in the current browser's localStorage. It is not shared between devices or team members and can be lost if browser data is cleared.
- Role cards are workflow assignments, not connected autonomous AI agents.
- Posting slots are records only. They do not schedule or publish to Instagram/Facebook.
- Analytics are entered manually; there is no Meta Insights connection.
- The security checklist is manual; there is no live login monitoring.
- Never enter social passwords, recovery codes, API keys or tokens into this static dashboard.

## Next integration stages
1. Add secure shared storage and user authentication with owner/admin/member permissions.
2. Connect approved AI model runtime and role prompts through a server-side endpoint.
3. Integrate Meta's authorized publishing and insights APIs only after app review/permissions and account eligibility are confirmed.
4. Add schedule verification, publishing status callbacks and owner alerts.
5. Add audit logs and account access monitoring; do not expose secrets in browser code.
