---
name: health-vietnam
description: Use when interpreting lab reference ranges, planning meals or macros, applying WHO Asia-Pacific metabolic/cardiovascular thresholds, checking maternal/family wellness guidance, or querying the zero-auth Health Vietnam Streamable HTTP MCP server (https://healthvietnam.com/mcp).
---

# health-vietnam — Clinical, Nutrition & Asia-Pacific Health Workflows

Use the upstream `healthvietnam/healthvietnam.com` repository as the source of truth for the five bundled clinical and wellness `SKILL.md` workflows and the remote MCP documentation.

Source: https://github.com/healthvietnam/healthvietnam.com (upstream skills licensed under CC BY 4.0)

## Operating Principle

This store skill is a lightweight catalog wrapper. Do not hardcode clinical threshold tables or drug/reference ranges here. Fetch live guidance from the upstream repository and zero-auth remote MCP server.

## Upstream Skill Location and Sync

Install the upstream skills directly from GitHub rather than vendoring a second copy:

```bash
npx --yes skills add healthvietnam/healthvietnam.com --yes
```

Included upstream skills (`skills/` in `healthvietnam/healthvietnam.com`):

- `medical-qa-research` — evidence-weighted medical QA, citation checks, red-flag triage workflows
- `lab-result-interpreter` — CBC, CMP, lipid, thyroid, HbA1c, and renal panel plain-language synthesis
- `nutrition-and-diet-planner` — Mifflin-St Jeor / Katch-McArdle targets and culturally grounded Southeast Asian meals
- `maternal-and-family-wellness` — pregnancy, pediatric growth percentiles, immunization schedules
- `sea-multilingual-health-navigator` — cross-border guidance across 15 languages (8 live web editions + 7 gateways)

## Remote MCP Endpoint (Zero-Auth)

Agents supporting Streamable HTTP MCP can connect directly with zero authentication:

- Discovery manifest: `https://healthvietnam.com/.well-known/mcp.json`
- Streamable HTTP endpoint: `https://healthvietnam.com/mcp` (12 read-only tools with `readOnlyHint: true`, including 37 stateless clinical calculators/screeners via `calculate_health_metric`)

## Safety

Informational medical reference only — do not send personally identifiable health information (PHI) to remote endpoints, and always surface appropriate clinician escalation for red-flag symptoms.
