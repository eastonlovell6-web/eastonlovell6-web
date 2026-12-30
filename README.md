# Hi, I'm Easton 👋

Student at BYU. I build AI agents that do real work, and the tooling that keeps them honest.

At my current job I build and run a fleet of scheduled AI agents (Claude Code) for a startup's
sales and marketing team. They find prospects, keep outreach flowing, turn customer calls into
testimonials and product feedback, and write release notes. Most of my time goes into making
them reliable: monitoring, fail-closed permissions, and "it ran" ≠ "it worked."

## Featured

**[ai-agent-fleet-case-study](https://github.com/eastonlovell6-web/ai-agent-fleet-case-study)**:
how I monitor that fleet in production. A report-only "fleet doctor" that catches missed runs,
silent no-op runs, and pipelines that succeed with zero output (and says which stage hit zero),
behind a fail-closed tool guard, because the agents read untrusted text all day. Python,
171 tests, CI.

**[linkedin-mcp-server](https://github.com/eastonlovell6-web/linkedin-mcp-server)**: my fork of an
open-source server that connects AI assistants to LinkedIn. I added structured inbox and thread
reading, support for LinkedIn's redesigned messaging page (with delivery checks), and more reliable
connection requests. Python, with browser tests against sample page layouts.

## Side projects

- **[Wing](https://github.com/eastonlovell6-web/WingDatingApp)**: a dating app where two people
  only match if a mutual friend introduces them. Rules like silent rejection came out of user
  interviews. *(in progress)*
- **[personal-budgeting-app](https://github.com/eastonlovell6-web/personal-budgeting-app)**: a
  budgeting app on Plaid that connects to my own accounts.
- **[Naymly](https://github.com/eastonlovell6-web/Naymly-App)**: an app for remembering names
  ([website](https://github.com/eastonlovell6-web/Naymly-Website)). *(in progress)*

## What I work with

Claude Code & the Claude API · Python · TypeScript · Next.js · Postgres (Drizzle) ·
MCP servers · GitHub Actions
