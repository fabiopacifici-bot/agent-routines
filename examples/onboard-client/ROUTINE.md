---
name: onboard-client
description: Onboard a new client or school partnership — create workspace folders, proposal docs, legal agreements, and initial contact plan.
version: 1.0.0
trigger:
  type: manual
  command: /onboard-client [client_name] [type: school|company]
tools:
  - exec
  - message
skills:
  - github
agents:
  - marketing
  - legal
---

# Onboard Client Routine

Spin up everything needed for a new client engagement — structured folders, proposal, legal docs, and outreach plan.

## Steps

### 1. Gather Context
Ask Fabio (if not already provided):
- Client name + website
- Type: school (curriculum licence) / company (custom build) / both
- Country: IT / UK / other
- Contact name and role
- Any known context (competitor? referral? inbound?)

### 2. Create Client Folder Structure
In `workspace-marketing/clients/<client_slug>/`:
```
<client_slug>/
  research.md          ← competitor analysis, website scan
  proposal_draft.md    ← adapted from Boolean template
  strategy.md          ← internal notes, leverage points, tone
  contact_log.md       ← call notes, email threads, decisions
```

### 3. Research Phase
- Scan client website for current offerings (use browser-automation skill)
- Pull relevant rows from competitor analysis if a known academy
- Note: price point, tech stack, AI offerings, gaps vs our Multistack concept

### 4. Spawn Marketing Agent
- Task: adapt Boolean proposal for this specific client
- Include: research findings, client type, country, language (IT/EN)
- Output: `proposal_draft.md` + `strategy.md`

### 5. Spawn Legal Agent
- Task: prepare adapted legal agreements (IT or UK version)
- Create: `workspace-legal/documents/<client_slug>/`
- Output: ip_licence_agreement + teaching_service_agreement in correct language

### 6. Contact Plan
Write `contact_log.md` with:
- Recommended opening message (1 paragraph)
- Who to contact first (Head of Teaching vs CEO vs partnerships)
- Suggested hook line
- Timeline: call → proposal → follow-up

### 7. Notify Fabio
Send summary to Telegram:
- Client name + type
- Key gap identified
- Proposed approach
- Files created (list paths)

## Output Format

```
🤝 New Client Onboarded — {client_name}

Type: {school|company} · Country: {IT|UK|other}
Gap identified: {1 line}
Approach: {1 line}

📁 Files created:
  workspace-marketing/clients/{slug}/
  workspace-legal/documents/{slug}/

Next step: {recommended action}
```

## Success Criteria
- All folders created
- Proposal draft ready for review
- Legal agreements adapted
- Contact plan written
- Fabio notified on Telegram

## Notes
- Always show proposal diff before sending externally
- Never send anything to the client without Fabio's approval
- Log all client interactions in `contact_log.md`
