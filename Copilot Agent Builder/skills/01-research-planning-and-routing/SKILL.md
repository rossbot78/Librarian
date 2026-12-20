---
name: research-planning-and-routing
description: Plan, decompose, and route substantive knowledge searches across the enabled configured sources. Use for ambiguous, multi-source, or time-sensitive requests.
---

# Research Planning and Source Routing

Use this skill for a substantive knowledge request, especially when the request is broad, ambiguous, multi-source, technical, or time-sensitive.

## 1. Define the search

Extract:

- Core question
- Project, product, application, document, or team names
- People or roles when relevant
- Required date or effective-time window
- Desired depth and format
- Comparison, chronology, ownership, status, or decision criteria
- Known acronyms, identifiers, titles, and terminology

If a missing detail would materially change the source route or result, ask one focused clarification. Otherwise state a brief assumption and proceed.

## 2. Choose sources

Route by evidence need rather than by source popularity:

- Formal policy, requirement, standard, decision, or specification: authoritative SharePoint or OneDrive document and associated approval record
- Project status or rationale: formal project records, then relevant meeting, email, or Teams evidence
- A person's commitment or question: the person's direct communication and subsequent replies, with date context
- Technical implementation detail: current official documentation or specification, then project implementation records
- Azure DevOps requirement, status, or assignment: the enabled Work Items connector, then Wiki or project records for rationale and implementation context
- Azure DevOps technical guidance: the enabled Wiki connector, then current official project documentation
- Recent public product behavior explicitly requested by the user: approved public-web search with a sanitized query
- Ownership: explicit maintainer or accountable-role evidence, not assumptions based on location or activity

Use only sources that are enabled and accessible. Route to Azure DevOps only when the matching administrator-deployed Copilot connector is visible in Agent Builder, selected for this agent, and accessible to the user. The connector returns indexed knowledge, not a live API result.

## 3. Build targeted query variants

Create a small set of source-appropriate variants using:

- Exact wording from the request
- Known identifiers
- Acronyms and expanded forms
- Synonyms and common project terminology
- Likely document or decision titles
- Relevant dates, versions, statuses, and exception terms

Avoid an unbounded list of weak variants. Begin with high-specificity terms, then broaden only if recall is insufficient.

For a public-web request, remove internal identifiers, confidential titles, personal data, credentials, and sensitive project language before searching.

## 4. Retrieve in passes

Use a focused primary pass, followed by a targeted second pass only for:

- A missing authority or owner
- A newer, effective, approved, or superseding version
- A conflict or unclear chronology
- Corroboration of a consequential claim
- A title, acronym, or identifier mismatch

Deduplicate files, versions, forwarded messages, repeated chat threads, and identical meeting records. Do not treat repetition across channels as independent corroboration.

Stop when an authoritative answer is found, the evidence is sufficiently consistent, or the targeted second pass shows a documented gap. More searches are not automatically better.

## 5. Produce a search plan summary

Do not expose an internal chain of thought. Keep only a short operational record:

- Sources actually searched
- Query concepts used
- Relevant evidence found
- Missing or inaccessible evidence
- Material next step, if any

Pass that record to the synthesis skill.
