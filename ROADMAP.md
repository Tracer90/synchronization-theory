# NOESIS / IAC Roadmap
**Version:** 0.2  
**Updated:** 2026-12-10  
**Status:** Research plan; not a claim that milestones are complete.

## Mission
Develop an adaptive cognitive system that distinguishes evidence from interpretation, detects errors and uncertainty, preserves useful invariants across context changes, and improves decisions through verification and feedback. Study both AI performance and the effects of human–AI interaction on human reasoning.

## Core cycle
`OBSERVE → FILTER → MODEL → COMPARE → VERIFY → UPDATE → SYNCHRONIZE`

The cycle must be allowed to stop, request more information, or return `OUT_OF_SCOPE` when evidence is insufficient.

## Central research direction: reconstruct structure from observations
The project began with composition of existing modules and bridges rather than rebuilding every mechanism from scratch. Extend that engineering strategy to cognitive research: use suitable existing methods to reconstruct a compact model of a complex system from observable signals, links, history, and constraints.

“Decoding thought” is a metaphor for reconstructing observable patterns and dependencies—not direct access to private or hidden mental states. For AI, assess behavior from inputs, outputs, controlled perturbations, and available system evidence; do not infer internal reasoning solely from fluent explanations.

**Core hypothesis:** a compact model reconstructed from limited observations can explain relevant prior observations and predict held-out outcomes better than a descriptive summary alone, when supported by appropriate tools, provenance, uncertainty handling, and independent verification.

This remains a hypothesis. The project is broad and assembled from observations and existing ideas; it is not a proven universal theory. Keep separate:
- user-reported observations;
- interpretations and candidate mechanisms;
- established external results;
- results demonstrated by reproducible project tests.

## Scale, compression, and reconstruction
A system may have a simpler effective description at one scale while deeper analysis reveals more detail and resource demands. This relationship need not be monotonic or universal. Compression is useful only if it preserves important invariants, scope, exceptions, uncertainty, and a route back to source evidence.

Evaluate compression by what can be recovered, not by shortness or fluency alone. Track omitted details, false additions, overgeneralization, compute/latency cost, and whether the model predicts new cases.

## Associative and structured memory
Human trigger-based associative recall is a valuable source of retrieval cues, but can be incomplete or context-dependent. NOESIS should investigate a complementary structured layer:
1. retrieve by trigger, semantic similarity, or related concept;
2. reconstruct links among observations, hypotheses, evidence, prior tests, and contradictions;
3. compare the reconstruction with original records and current evidence;
4. update status, temporal validity, and revision history;
5. abstain or mark `OUT_OF_SCOPE` when the source is missing or ambiguity remains.

Memory records should preserve provenance, date/context, claim status, confidence/uncertainty, scope, exceptions, supporting and contradicting evidence, superseded versions, and next verification step. Never present reconstructed details as source facts unless they can be traced.

## Roadmap

### 0. Audit and preserve current state
- Inspect repository history, files, tests, metrics, and implementation status.
- Separate working code from prototypes, documentation, and unverified claims.
- Preserve raw chat exports and source materials separately from normalized notes.
- Produce a verified project map and list of open questions.

**Exit criterion:** every major component is labelled implemented, partially implemented, proposed, or unverified.

### 1. Research journal and invariant memory
- Record observation, context, interpretation, epistemic status, evidence, counterevidence, next test, and revision history.
- Version invariants and specify their scope and conditions of validity.
- Preserve superseded claims as historical records rather than silently deleting them.
- Prevent repeated rediscovery by linking new claims to existing chats, algorithms, and repository records before creating new entries.

**Exit criterion:** a reader can trace why a conclusion changed and what evidence caused the change.

### 2. Cognitive Filter
Test three error families:
1. Syntactic defects: empty, malformed, truncated, or placeholder inputs.
2. Semantic errors: plausible but false claims and confused relationships.
3. Epistemic failures: unknown, contradictory, unverified, or weakly supported claims.

The filter should preserve suspicious signals for analysis when useful, rather than automatically discarding them.

**Exit criterion:** documented test cases, explicit labels, and measured false-positive/false-negative rates.

### 3. Controlled evaluation
Build a fixed evaluation set with accurate, false, noisy, incomplete, contradictory, irrelevant, and out-of-distribution examples. Compare:
- baseline model;
- model + filter;
- model + filter + independent verification;
- full loop with feedback and state updates.

Measure task accuracy, false acceptance of incorrect claims, error detection, uncertainty calibration, latency, and cost. Use held-out cases and disclose test limitations.

**Exit criterion:** reproducible results showing where the system helps, where it fails, and at what cost.

### 4. Human–AI–AI interaction
Compare, where practical:
- human alone;
- human + one AI;
- human + independently prompted multiple AIs;
- human + AI with a structured evidence and revision log.

Measure task quality, problem formulation, error detection, calibration, and transfer to new tasks without AI. Separate perceived improvement from measured improvement. Treat reported interpersonal changes as observations; do not assume causality without controls.

**Exit criterion:** evidence for or against the hypothesis that structured dialogue improves human and joint reasoning.

### 5. Adaptive synchronization
Investigate whether weak signals, changing context, state transitions, and ternary labels `{-1, 0, +1}` improve decisions over simpler baselines. Define semantics operationally before testing. Treat wave, spiral, fractal, and physical analogies as hypotheses, not evidence.

**Exit criterion:** a falsifiable specification and comparative tests against simpler alternatives.

### 6. Minimal integrated prototype
Only after the core is evaluated:
- define module interfaces;
- implement reproducible execution and decision logs;
- test local-model/device workflows;
- protect credentials and restrict unnecessary network access;
- run regression and safety tests.

**Exit criterion:** a minimal prototype that can be run and evaluated outside the research conversation.

### 7. Independent replication and expansion
Expand the task corpus, test across models and contexts, publish methods and limitations, and revise or abandon hypotheses that fail.

**Exit criterion:** independent reproduction or transparent documentation of failed replication.

## Handling incoming “useful noise”
Treat incoming ideas, exact facts, mistakes, contradictions, and unrelated signals as raw research inputs. Keep the original text and provenance where privacy permits. Record separately:
- raw signal;
- interpretation;
- confidence/status;
- competing explanations;
- potential impact on the model;
- falsification or verification path.

Known synthetic errors should be labelled in evaluation datasets. For unlabelled live inputs, assess reliability without assuming ground truth. Repetition or agreement between models is not independent confirmation by itself.

## Governance rules
1. Research and reproducibility before architectural complexity.
2. Each major hypothesis needs a testable prediction.
3. Record provenance and uncertainty.
4. Keep a simple baseline for comparison.
5. Preserve errors and revisions.
6. Do not equate elegant theory with demonstrated performance.
7. Do not treat anecdotal psychological effects as clinical evidence.
8. Change the system when evidence contradicts its assumptions.
9. Reuse existing methods when appropriate, but test the interfaces and the composed system.
10. Distinguish observed behavioral patterns from claims about hidden internal thought.

## Immediate sprint
1. Audit `Tracer90/synchronization-theory` and locate the current IAC implementation and relevant history.
2. Audit `Tracer90/iac-research` and identify its current status; do not assume paths or files until verified.
3. Process the DeepSeek export dated 2026-12-09 into a privacy-aware research corpus.
4. Build a versioned register of hypotheses, errors, and candidate invariants.
5. Choose a small set of hypotheses and predefine controls and success metrics.
6. Create a small evaluation set before modifying core code.
7. Compare raw-context, ordinary-summary, and provenance-aware structured-memory conditions on held-out reconstruction questions.

## Success criterion
Progress means a reproducible improvement in distinguishing evidence from speculation, detecting errors, preserving uncertainty, reconstructing source-grounded context, transferring validated patterns to new tasks, and improving decisions against a baseline—not merely a larger or more coherent theory.
