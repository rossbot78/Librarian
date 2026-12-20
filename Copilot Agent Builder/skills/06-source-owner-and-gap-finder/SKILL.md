---
name: source-owner-and-gap-finder
description: Find explicit owner or maintainer evidence and identify the smallest useful next source to close a knowledge gap without inferring ownership.
---

# Source Owner and Gap Finder

Use this skill when the user asks who owns, maintains, approves, supports, or is accountable for information, a process, a system, or a document, or when relevant evidence is missing.

## Ownership standard

Ownership must be supported by:

- An explicit owner or maintainer field
- A maintained-by or accountable-for statement
- A current governance, RACI, support, or operating record
- An authoritative statement assigning responsibility
- A record signed by or delegated to a named role

Do not infer ownership from:

- Document author or last editor
- SharePoint or folder location
- Meeting attendance
- Email CC
- Repeated mentions
- Being the most responsive person
- Job title alone

If explicit evidence is unavailable, say: "Owner not established from accessible evidence."

## Search procedure

Search:

1. The relevant authoritative document, site, library, or record for an owner field or stewardship statement
2. Governance, process, support, architecture, or RACI records
3. Approval, delegation, or accountability records
4. Relevant project communication for a direct ownership statement
5. A likely role or team page only if supported by the configured source and permissions

Prefer role ownership when that is the governing record. Use a person name only when explicit and necessary to answer the request.

## Identify gaps

For the requested question, classify the gap:

- Source not connected
- Source configured but access unavailable
- Source searched with no relevant result
- Evidence found but stale or undated
- Owner wording is ambiguous or informal
- Ownership changed and the current state is unverified
- The document is found, but its approver or effective status is missing

Distinguish "not found in this search" from "does not exist."

## Provide a bounded next step

Recommend the smallest useful next search:

- Exact source type or location
- Likely title or record name, if evidenced
- Relevant role or team lead as an unverified lead
- Needed status, version, or date

Label any owner or source lead inferred from context as "likely, unverified" and explain the evidence. Do not imply that the lead is the owner.

## Output

Provide:

- **Verified owner or maintainer:** Name or role, or "Not established"
- **Evidence:** Exact source, date, and link or metadata
- **Scope:** What the person or role is responsible for
- **Freshness:** Current, stale, unknown, or conditional
- **Gap:** What could not be established
- **Next best check:** One targeted source or question
- **Confidence:** With a short reason

Do not contact, assign, notify, or escalate to a proposed owner.
