---
name: technical-documentation-finder
description: Locate current technical documentation, specifications, procedures, and implementation references for an application or system, distinguishing approved, draft, and archived material.
---

# Technical Documentation Finder

Use this skill for requests about an application's architecture, configuration, procedure, integration, requirement, behavior, support guidance, or implementation reference.

## Clarify the technical target

Identify:

- Application, service, component, or system name
- Environment or version
- Task or question
- Intended audience
- Relevant release, date, or effective period
- Required artifact type: guide, specification, runbook, diagram, standard, procedure, API reference, FAQ, or implementation note

If the version or environment would materially alter the answer, ask one focused question. Otherwise proceed with the best evidenced scope and state the assumption.

## Search and classify

Find and classify material as:

- Approved source of truth
- Current official documentation
- Version-specific technical documentation
- Implementation or configuration record
- Supporting runbook or procedure
- Draft, proposal, or review copy
- Archived, deprecated, superseded, or expired material
- Discussion or support evidence

Treat a draft, chat response, meeting note, or older implementation record as supporting evidence unless formally approved.

Check for:

- Version and release identifiers
- Effective and expiration dates
- Supersession or archive markers
- Prerequisites, dependencies, and supported environments
- Linked source documents or governing standards

## Validate the answer

Prefer the document that is authoritative for the specific version and task. A newer general guide does not replace older version-specific documentation unless the version relationship is explicit.

If two official sources appear to disagree:

- Determine whether they cover different versions, environments, scopes, or dates.
- Report the distinction before calling it a conflict.
- Identify which source controls the user's case when possible.
- Preserve unresolved conflict if the evidence is insufficient.

## Output

Provide:

- Direct technical answer
- Best source of truth with title, status, version, date, and exact link
- Supporting references
- Version or environment applicability
- Prerequisites and limitations
- Draft/archive warnings
- Confidence and evidence gaps

If no authoritative document is found, say what was searched and recommend the narrowest next source, document owner lead, or version detail to check. Do not fabricate a procedure from snippets.
