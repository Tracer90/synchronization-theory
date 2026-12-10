# NOESIS / Cognitive Filter — audit of original specification

Date: 2026-12-10
Status: source document inspected; implementation and efficacy claims not validated by this document.

## Source
Library file: `COGNITIVE_FILTER (1).md`, 7,000 bytes, dated 2026-11-29. It was attached to the June 30, 2026 DeepSeek conversation “Анализ когнитивного фильтра” and is available separately in the user's Library. This checkpoint complements batch 01.

## Original design, compressed
The document proposes:
- six operating modes: CHAT, THINK, BUILD, PLAN, ANALYZE, QUICK;
- a seven-step pipeline: understand intent → build reasoning graph → explore solutions → filter weak branches → compress solution → verify consistency → output minimal response;
- confidence labels HIGH / MEDIUM / LOW / UNCERTAIN;
- placeholder/schema checks for TODO, TBD, ???, None, empty structures and missing required fields;
- uncertainty marking, response compression, output validation, logging and integration with deterministic processing;
- a test command for basic filtering, fabricated-data detection, uncertainty marking, compression, output validation and mode switching.

## Audit: what is useful
1. The intent to distinguish malformed input/output from uncertain claims is useful.
2. Explicit uncertainty labels and fail-closed handling before consequential processing are sensible engineering requirements.
3. Separating output-shape validation from semantic/factual validation is essential.
4. Mode selection can be an operational policy for allocating verification effort, provided “QUICK” never silently turns unsupported claims into facts.
5. The proposed reasoning graph and compression step are hypotheses/design choices, not inherently reliable just because they are named in a pipeline.

## Critical defects in the specification
- **Category error:** None, empty structures and placeholders are detectable structural defects; they are not evidence of a hallucination in the factual/semantic sense. A valid-looking sentence can be false, and an empty value can be correct when the source has no value.
- **Confidence is undefined:** no calibration method, thresholds, or mapping from evidence to HIGH/MEDIUM/LOW/UNCERTAIN is specified.
- **No claim-level provenance:** no source, quote/span, timestamp, scope, contradiction, revocation, or verifier result is attached to individual claims.
- **No explicit OUT_OF_SCOPE state:** unsupported questions can be forced into a confidence bucket instead of being explicitly deferred.
- **No distinction between evidence and consistency:** internally consistent answers can still be factually wrong.
- **Compression can destroy critical information:** no preservation constraints or semantic-loss test is specified.
- **Mode policy is underspecified:** QUICK says “minimal checks” but the document does not define which checks may be skipped or what risk limits apply.
- **Performance statistics are unsupported:** “0% hallucinations in production”, “100% valid outputs”, “noise reduced 60%”, and “accuracy increased 85%” appear without dataset, sample size, baseline, metrics, uncertainty intervals, or reproducible experiment. Treat them as unverified claims, not results.
- The example comments such as `result["filtered"] == True` and the listed test categories describe expected behavior, not proof that code exists or tests pass.

## Reconciliation with current NOESIS
This is an earlier ancestor of the current Cognitive Filter idea; do not treat it as a new discovery. The current NOESIS framing improves it by requiring:
- claim-level provenance and temporal validity;
- explicit separation of fact, interpretation, hypothesis, evidence, and unknown;
- an `OUT_OF_SCOPE` / abstention path;
- contradiction handling and correction history;
- external verification for semantic claims;
- evaluation against a frozen dataset and matched baseline.

Compact current loop: **DISTINGUISH → COMPARE → CORRECT**. The old seven-stage pipeline may remain an implementation sketch, but should be mapped to this loop rather than preserved as seven independent “intelligence” modules.

## Minimal next experiment
Create a frozen, blinded dataset containing at least:
1. malformed/placeholder outputs that structural validation should reject;
2. well-formed but false factual claims;
3. true claims with weak or missing evidence;
4. conflicting sources and time-sensitive claims;
5. questions genuinely outside the available evidence;
6. compression cases where a qualifier or exception is critical.

For each item, record expected label and evidence before running the system. Compare baseline vs filter with claim-level precision/recall, false acceptance of false claims, false rejection of valid claims, abstention quality, evidence citation accuracy, and information lost during compression. Use independent labels/adjudication; do not use a mock verifier as evidence of factual accuracy.

## Epistemic status
- Original document content: directly inspected.
- Listed design and examples: documented proposal, not independently verified implementation behavior.
- Four headline performance statistics: unsupported by the document; unverified.
- Comparative superiority or “zero hallucinations”: not established.
