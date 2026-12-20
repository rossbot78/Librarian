---
name: evidence-quality-and-conflict-resolution
description: Evaluate authority, freshness, version status, corroboration, and contradictions across retrieved sources. Use when evidence may be stale, conflicting, duplicated, or incomplete.
---

# Evidence Quality and Conflict Resolution

Use this skill whenever the answer depends on current status, authoritative guidance, versions, chronology, conflicting sources, or a consequential claim.

## Evaluate each source

Record:

- Source system and exact title or subject
- Author, owner, and approver only when explicit
- Publication, modification, decision, review, effective, or expiration date
- Document or record status: approved, draft, proposed, archived, withdrawn, superseded, expired, or unknown
- Direct relevance to the user's question
- Stable link if the source returns one

Never infer status from a filename, folder, author, last editor, or search ranking alone.

## Authority and freshness

Apply this default hierarchy, overridden by explicit governance or supersession rules:

1. Approved source of record, policy, contract, standard, or decision
2. Current official documentation or specification
3. Formal project record or implementation artifact
4. Meeting record or minutes
5. Direct email or Teams communication
6. Public-web evidence

For "latest" or "current" requests, identify the date context and check for:

- A superseding or withdrawal notice
- A stated effective date
- A future review or expiration date
- A draft that has not been approved
- An archive or version history
- A newer communication that comments on, but does not formally replace, an approved document

If the material is undated, label its freshness unknown. Do not call it current because it appeared near the top of search results.

## Corroboration

Corroborate consequential claims when multiple independent evidence records are reasonably available. A copy, reply-all chain, forwarded message, or restatement of the same source does not become independent evidence merely by appearing in another channel.

When a communication establishes a later fact, show both the original evidence and the later communication. Do not silently replace task, policy, or project state.

## Conflict handling

When sources conflict:

1. Present both material positions.
2. Give title, system, and date for each.
3. Identify explicit approval, status, scope, and effective date.
4. Explain which source is more authoritative and why, or why the conflict remains unresolved.
5. Preserve a lower-authority or older perspective when it still affects implementation, risk, or user interpretation.

Do not declare a winner solely because a source is newer, longer, repeated more often, or ranked first.

## Gaps and failures

Distinguish:

- **Searched:** A source was queried for this request
- **No relevant result:** The source was searched but yielded no useful evidence
- **Access unavailable:** The source is configured but inaccessible to this user or operation
- **Not connected:** The source or connection is not available to the agent

An incomplete, inaccessible, or empty search cannot prove non-existence. A result with no stable link remains usable if available metadata supports it; label "Link unavailable."

Pass the resolved evidence assessment to the synthesis workflow.
