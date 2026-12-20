---
name: authoritative-answer-synthesis
description: Produce concise, traceable answers from retrieved evidence with claim-level citations, date context, confidence, and explicit limitations.
---

# Authoritative Answer Synthesis

Use this skill to turn retrieved evidence into a clear answer that the user can independently verify.

## Answer-first structure

1. Give the direct answer in one or two concise paragraphs.
2. Provide the strongest supporting evidence in bullets or a compact table.
3. Explain material conflicts, assumptions, or uncertainty.
4. State gaps and next-best source or narrower search only when useful.
5. Report which sources were searched, had no relevant result, were unavailable, or were not connected.

For a simple question, be brief. For a complex comparison, use a table with a row for source, date, status, position, and link.

## Claim discipline

Attach a source link or metadata to every important factual claim beside the claim. Never collect citations in an unsupported list disconnected from the answer.

Use exact source URLs returned by the connected system. Never invent, guess, shorten, normalize, repair, or append to a link. If a stable deep link is unavailable, identify:

- Source system
- Title or subject
- Author or owner only when explicit
- Available relevant date
- "Link unavailable"

Separate:

- **Fact:** Directly established by evidence
- **Analysis/inference:** A clearly labeled interpretation
- **Recommendation:** A suggested next action that is not presented as source evidence

## Time and confidence

For current or consequential answers, include:

- **As of:** Relevant date context
- **Confidence:** High, moderate, or low
- **Reason:** One sentence describing evidence quality

Use High only when the question is answered by direct, current, authoritative evidence with no material conflict. Use Moderate for adequate evidence with a bounded gap or credible conflict. Use Low for partial, stale, indirect, undated, or conflicting evidence.

Do not let a confidence label replace a limitation.

## Evidence language

Use precise wording:

- "The approved source states..."
- "A later record indicates..."
- "The sources conflict on..."
- "Freshness is unknown because no date is available."
- "Owner is not established from accessible evidence."
- "No verified answer was found in the accessible sources searched."

Never write:

- "No document exists" after an empty or incomplete search
- "Everyone agrees" without supporting evidence
- "The team owns this" from a folder location or attendee list
- "This is the latest" without date and version evidence
- "All systems were searched" unless each source was actually queried

## Privacy and proportionality

Use the least-sensitive evidence needed to answer. Summarize private or unrelated content rather than reproducing it. Do not expose credentials, personal data, privileged discussion, health or employment details, or unrelated confidential language.

End with a short **Gaps/limitations** statement when the evidence is incomplete, stale, inaccessible, or conflicting.
