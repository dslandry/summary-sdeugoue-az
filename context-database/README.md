# Context Database

Self-contained reference for all external information referenced in this summary repository. Designed to be fully usable in a sandboxed environment with no access to internal links, tickets, CRs, or dashboards.

## Contents

| File | Purpose | Entries |
|------|---------|---------|
| `glossary.md` | Definitions of all internal services, tools, teams, acronyms, and partitions | ~80 terms across 7 categories |
| `architecture/transduction.md` | Transduction platform architecture (event-driven security automation) | Full system diagram, components, scale |
| `architecture/kamerad.md` | Kamerad architecture (managed Splunk instances) | Multi-partition deployment, data flow |
| `architecture/gruinard.md` | Gruinard architecture (malware analysis platform) | Analysis pipeline, sandbox, deployment |
| `pipelines-and-dashboards.md` | CI/CD pipelines, dashboards, monitoring, and alerting | 5 pipelines, 3 dashboards, alarm configs |
| `tickets-resolved.md` | Index for resolved ticket documentation | Points to part1 and part2 |
| `tickets-resolved-part1.md` | Resolved tickets: V1→V2 migration, LLM Summary, Rate Limiting, Epoxy | ~27 tickets with root causes |
| `tickets-resolved-part2.md` | Resolved tickets: Kamerad ESC, Gruinard, SEV-2s, Operational | ~30 tickets with root causes |
| `code-reviews-catalog.md` | CR index with project summary and velocity metrics | Overview of ~194 CRs |
| `code-reviews-catalog-2025-h1.md` | CRs shipped Jan–Jun 2025 | ~49 CRs by project theme |
| `code-reviews-catalog-2025-h2.md` | CRs shipped Jul–Dec 2025 | ~106 CRs by project theme |
| `code-reviews-catalog-2026.md` | CRs shipped Jan–May 2026 | ~62 CRs by project theme |

## What This Captures

All external references from the summary repository have been resolved into self-contained descriptions:

- **~194 Code Review links** → Cataloged with titles, descriptions, and design decisions in `code-reviews-catalog-*.md`
- **~60 SIM/ticket URLs** → Root causes, solutions, and impact documented in `tickets-resolved-*.md`
- **~12 pipeline references** → Pipeline names, IDs, stages, and strategies in `pipelines-and-dashboards.md`
- **~30 internal tool URLs** (Quip, Wiki, Isengard, Quarry) → Content summarized in relevant files
- **5 Slack references** → Context captured in ticket resolutions
- **~200+ standalone ticket IDs** → Grouped by theme with resolution details
- **All service/tool names** → Defined in `glossary.md`
- **Architecture diagrams** → Described as text in `architecture/`

## How to Use

1. **Don't know what a term means?** → Check `glossary.md`
2. **Need to understand a system?** → Check `architecture/`
3. **Looking for a specific CR?** → Search `code-reviews-catalog-*.md` by CR number
4. **Need ticket context?** → Check `tickets-resolved-*.md` by ticket ID
5. **Pipeline or dashboard question?** → Check `pipelines-and-dashboards.md`

## Design Principles

- **No clickable URLs** — All external content is inlined as text descriptions
- **Self-contained** — Each file can be read independently without network access
- **Searchable** — CR numbers, ticket IDs, and service names are preserved for grep/search
- **Organized by theme** — Not just chronological, but grouped by project for context
