# Guy Skills

28 B2B revenue skills for [OpenClaw](https://openclaw.ai) agents — built for Guy and shared openly.

Drop these into your agent's skills directory to get RevOps, GTM, ICP, positioning, deal velocity, partner ecosystem, and operating cadence expertise on demand.

Each skill encodes the operational layer of a B2B revenue system: frameworks, benchmarks, diagnostic patterns, and implementation playbooks that revenue teams use daily.

## Install

```bash
git clone https://github.com/MKTGuy-AI/guy-skills.git
cp -r guy-skills/<skill-name>/ ~/.openclaw/workspace/skills/
```

Each skill is a folder with a `SKILL.md` file and optional `references/` directory. OpenClaw discovers and loads skills automatically.

## Skills

### RevOps Core (12 skills)

| Skill | What it does |
|---|---|
| `revops-strategy` | Revenue operations strategy, pipeline architecture, strategic advisory |
| `revops-diagnostic` | System diagnostics, constraint identification, root cause analysis |
| `revops-metrics` | Revenue measurement, funnel math, unit economics, benchmarks |
| `revops-forecasting` | Forecast methodology, accuracy measurement, pipeline analysis |
| `revops-data-governance` | Data governance, quality operations, field management |
| `revops-tech-stack` | Tech stack architecture, platform evaluation, capability mapping |
| `revops-handoffs` | Revenue handoff design across the full bow-tie model |
| `revops-change-management` | Change management for revenue operations adoption |
| `revops-crisis` | Emergency response when multiple revenue systems break |
| `revops-org-chart` | RevOps team design, role structure, hiring sequencing by stage |
| `revops-hubspot` | HubSpot implementation patterns for RevOps |
| `revops-salesforce` | Salesforce implementation patterns for RevOps |

### GTM and Domain (6 skills)

| Skill | What it does |
|---|---|
| `gtm-planning` | GTM motion selection, org design, territory and capacity planning |
| `gtm-compensation` | Compensation plans, quota setting, OTE structures |
| `marketing-operations` | Lead scoring, attribution, campaign tracking, MQL handoff |
| `cs-operations` | Customer success operations, health scoring, renewal management |
| `sales-methodology` | SPICED, MEDDIC, Challenger, SPIN, Gap Selling — multi-framework |
| `partner-channel-operations` | Partner programme design, enablement, co-selling, deal registration |

### Pipeline and Data (4 skills)

| Skill | What it does |
|---|---|
| `pipeline-visibility` | Pipeline reporting, dashboard design, hygiene, forecast reporting |
| `lead-routing` | Lead assignment logic, round-robin, territory design, speed-to-lead |
| `data-enrichment` | Enrichment strategy, provider evaluation, integration patterns |
| `revenue-operating-cadence` | Meeting architecture, data pyramid, board reporting |

### ICP, Positioning, and Growth (6 skills)

| Skill | What it does |
|---|---|
| `icp-builder` | Build and validate ICPs using the GAP method and SPICED framework |
| `positioning-messaging-designer` | Positioning frameworks using Use Case Canvas and Opposites method |
| `deal-velocity-engineer` | Sales cycle diagnostics, stage exit criteria, pipeline deflation |
| `expansion-revenue-architect` | NRR/GRR systems, whitespace analysis, CS-Sales handback |
| `partner-ecosystem-architect` | Ecosystem-led growth, nearbound methodology, partner strategy |
| `operating-cadence-designer` | Operating cadence design — rituals, dashboards, escalation rules |

## How Skills Chain Together

- **Diagnose then fix:** `revops-diagnostic` → relevant specialist skill
- **ICP to close:** `icp-builder` → `positioning-messaging-designer` → `sales-methodology`
- **Deal flow:** `deal-velocity-engineer` → `pipeline-visibility` → `revops-forecasting`
- **Partner motion:** `partner-ecosystem-architect` → `partner-channel-operations` → `revops-handoffs`
- **Cadence:** `operating-cadence-designer` → `revenue-operating-cadence` → `revops-metrics`

## Contributing

PRs welcome. Add new skills as folders with a `SKILL.md` at the root. See existing skills for structure.

## License

MIT — see [LICENSE](LICENSE).
