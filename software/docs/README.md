# Software Documentation Policy

## Scope

This folder tracks architecture, feature requirements, and research for the Raspberry Pi UI software component.

## Working Rule

For every technical decision, protocol comparison, framework choice, integration plan, or risk analysis request, create a research document first.

Location:
- software/docs/research/

Naming:
- topic-name.md
- Keep names short and specific, e.g. nut-vs-ssh-downstream-management.md

Minimum contents for each research document:
1. Purpose and context
2. Findings from sources
3. Options considered
4. Trade-offs and risks
5. Recommendation
6. Follow-up actions
7. Source links

## Recommended Process

1. Capture assumptions and constraints.
2. Research primary references.
3. Write findings to a new file in software/docs/research/.
4. Add cross-links from architecture or roadmap docs when relevant.
5. If scope changes later, update the same research file with a new section.

## Cross-Linking Guidance

When a research outcome drives design changes, add a related-research link in:
- software/docs/architecture/system-design.md
- software/docs/ROADMAP.md

## Status

This policy is active for all future work in this repository.
