# NOESIS checkpoint: associative recall and structured reconstruction

**Date:** 2026-12-10  
**Status:** working hypothesis derived from user-reported experience and project synthesis; not experimentally validated  
**Related roadmap:** `ROADMAP.md`

## Observation and framing
The user describes memory that retrieves connected past experiences and ideas through triggers. This can be valuable, but a trigger-based route may not retrieve every relevant detail or relationship. The project hypothesis is to complement associative retrieval with explicit, source-linked structure.

This is not a claim that machine memory is inherently more accurate than human memory. Both can omit, distort, or invent connections. The comparison must be measured.

## Core hypothesis
A system that combines associative/semantic retrieval with a structured, provenance-aware record of claims and links can reconstruct relevant research context more completely and with fewer unsupported additions than a baseline that uses ordinary summaries or unstructured transcript retrieval.

“Decoding thought” is used only as a metaphor for reconstructing patterns from observable signals and records. It does not imply direct access to private thoughts or that a person's inner process can be uniquely recovered from text.

## Proposed reconstruction loop
1. **Retrieve:** use triggers, semantic search, entities, dates, and known relationships to locate candidate records.
2. **Distinguish:** separate raw observation, user interpretation, assistant interpretation, external fact, hypothesis, and test result.
3. **Reconstruct:** build a compact graph of claims, dependencies, contradictions, temporal changes, and related experiments.
4. **Trace:** link every factual detail to its original source when available; mark missing provenance explicitly.
5. **Compare:** check the reconstructed state against original records and current evidence.
6. **Correct:** update status, preserve superseded versions, record why the state changed, or return `OUT_OF_SCOPE` if evidence is insufficient.

## Required memory fields
- original source or retrievable source pointer;
- timestamp and context;
- raw observation separated from interpretation;
- claim status and uncertainty;
- scope and exceptions;
- supporting and contradicting evidence;
- links to related hypotheses, tests, and decisions;
- temporal validity and invalidation history;
- next verification step.

## Falsifiable predictions
1. Provenance-aware structured memory will answer held-out questions about a past discussion more accurately than an ordinary summary at a comparable token budget.
2. It will reduce unsupported details and repeated rediscovery of previously corrected errors.
3. After intervening unrelated tasks, it will preserve scope, exceptions, and uncertainty better than a transcript-only or summary-only baseline.
4. If the added structure does not improve recovery quality enough to justify its latency, token, and maintenance cost, the proposed method should be simplified or rejected.

## Evaluation plan
- Freeze 20–50 source passages before testing, including exceptions, contradictions, ambiguous claims, and insufficient-evidence cases.
- Create answer keys and scoring rules before generating system outputs.
- Compare at least three conditions: raw transcript/context; ordinary summary; structured summary with provenance, scope, uncertainty, links, and revision history.
- Use held-out questions and blind scoring where practical.
- Measure: relevant facts recovered, relation recovery, omissions, unsupported additions, scope errors, contradiction recurrence, uncertainty calibration, tokens, latency, and cost.
- Include negative cases where the correct answer is that the source does not establish a claim.
- Do not use the assistant's self-assessment as the gold standard.

## Current status
No controlled evaluation has been run for this checkpoint. The current conversation supports only a plausible research direction. Human reports of cognitive change and trigger-based recall remain observations; mechanisms and causal claims require separate evidence.

## Practical design rule
Use associative recall to find candidate memories; use structured links and source verification to decide what those memories support. Never let a plausible reconstruction silently become a historical fact.
