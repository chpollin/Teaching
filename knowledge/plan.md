---
title: Plan
project:
  name: Teaching
  repository: https://github.com/chpollin/Teaching
method:
  name: Promptotyping
  url: https://dhcraft.org/Promptotyping/
status: active
created: 2026-10-15
updated: 2026-11-10
language: en
---

# Plan

The shared Teaching collection is implemented through a complete learning unit and a verified path from the academic teaching page to that unit. Work follows the dependencies below and is selected against concrete teaching needs.

## Existing foundation

The repository contains a chapter renderer, historical course sources and workshop material. The academic website contains course metadata, course detail pages and material references. The shared direction and competence profile are documented. Current code still presents the former textbook organisation. The revised public material navigation is pending.

## Implementation sequence

| Step | Input | Inspectable result | Completion criterion |
|---|---|---|---|
| Select a reuse case | A concrete course or workshop need and original material | Bounded unit with audience, outcome, task, sources and proposed target | The material and the required adaptation have been read and the rights are clear |
| Prepare the unit | Selected material and the editorial contract | One complete unit with input, task, worked comparison and assessment | Formal checks, source review and professional assessment are distinguished |
| Connect the material entry | Verified unit target and existing course navigation | Local website entry and appropriate course links under Integration | Existing course references resolve and the new material path works |
| Verify and present | Unit and locally generated pages | Read-back of text, links, desktop and narrow-screen behaviour | Technical evidence and remaining subject decisions are reported |
| Publish the accepted scope | Identified source state and explicit human acceptance | A published unit and reachable entry | Publication is authorised and the deployed targets are checked |

## Selected unit

On 2026-10-17 the first two steps were carried out with the KCE draft on verification, validation and acceptance. The resulting unit is [`units/verification-validation-acceptance-de.md`](../units/verification-validation-acceptance-de.md), listed in the local [material entry](../units/README.md). It is a draft without author review, subject acceptance or publication. The next open step is the website material entry under Integration. No existing ai-literacies repository is assumed.

## Existing implementation contracts

The existing chapter format and renderer remain active until a separately checked implementation supports the broader unit model. Topic entry can start through explicit material links. Existing paths and historical sources remain accessible. The superseded textbook roadmap and D-programme are retained as source history under the routing described in INDEX.

## Related

- [Specification](specification.md)
- [Integration](integration.md)
- [Handoff](handoff.md)
