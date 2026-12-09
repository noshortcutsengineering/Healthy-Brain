# AGENTS.md

Guidance for agents working in this Healthy Brain GitHub Pages privacy-policy repo.

## Security first
When making architectural trade-offs, security is the first priority, ahead of convenience, speed and cost. This covers authentication, authorization (least privilege, deny by default), the OWASP Top 10 (classic web and API) and the OWASP Top 10 for LLM/GenAI applications (prompt injection, insecure output handling, sensitive data disclosure, excessive agency, supply chain), and reducing the exposed attack surface (fewer endpoints, ports, permissions, dependencies and secrets). When a design choice weakens any of these, call it out explicitly and pick the safer option unless the captain approves otherwise.

- Keep this site static content only: no scripts, trackers, analytics, or third-party embeds.
- Never commit secrets, credentials, or signing material.
- Keep the privacy pages accurate to what the apps actually collect.
