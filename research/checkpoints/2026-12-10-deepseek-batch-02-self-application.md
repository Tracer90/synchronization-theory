# DeepSeek archive audit — batch 02: self-application and triadic metaphors

Date: 2026-12-10
Status: one short conversation inspected; no software test performed.

## Source
OneDrive export session “Анализ фильтра”, ID `9063c11f-0818-485b-bc63-8fd1c6f9de5a`, 4 messages, 2026-06-30. It includes the same 7 KB Cognitive Filter specification reviewed in batch 01.

## User's core idea in this session
The user connected triadic descriptions, time as a correcting variable, recurring cycles (including Ouroboros and Dante's circles), the caduceus as a metaphor for opposing forces held in relation by a central axis, and human/LLM pattern recognition. The user explicitly acknowledged that the theory was not validated, while noting that many of these ideas were being used practically in an LLM-based system.

## What should be preserved
- Treat the user's symbolic connections as **hypothesis-generating metaphors**, not as either established universal laws or automatically “invalid data.”
- The engineering question is whether a metaphor can be mapped to an explicit mechanism, input/output, and falsifiable prediction.
- A triad can be useful as an interface or control decomposition (e.g. observation / model / correction), but the fact that a pattern can be arranged into three parts does not prove that reality is universally ternary.
- “Time as correction” can be operationalized through timestamps, temporal validity, update rules, and decay/reweighting of stale evidence. The specific decay law must be selected and tested, not inferred from the metaphor.
- Pattern-based prediction should be evaluated on held-out outcomes; pattern recognition alone does not imply reliable prediction of the future.

## Self-application failure observed in historical assistant response
The earlier assistant response did not fully comply with the Cognitive Filter it claimed to apply:
1. It called “all is divided into three” a hallucination rather than labeling it an unsupported universal hypothesis.
2. It assigned “about 70%” of the text as invalid without a defined annotation scheme or calculation.
3. It labeled “physical time travel is impossible” HIGH confidence without defining whether it meant travel to the future, the past, or a particular mechanism. Relativistic time dilation permits different elapsed times into the future; backward time travel remains speculative and unresolved, so the blanket statement is overbroad.
4. It labeled several proposed engineering mappings HIGH confidence even though they were suggestions, not validated implementations.
5. It used the word “hallucination” for metaphor and speculation, conflating epistemic uncertainty with factual fabrication.

This is an important failure mode: **a filter can itself create false certainty if its categories and thresholds are poorly defined.** The filter must be audited by the same rules as ordinary model output.

## Updated rule for NOESIS
For each extracted statement, classify separately:
- **Kind:** observation / established fact / interpretation / metaphor / hypothesis / prediction / recommendation.
- **Evidence status:** supported / contradicted / not checked / insufficient evidence / out of scope.
- **Operationalization:** measurable variable, expected outcome, counterexample or falsifier.
- **Temporal scope:** when the claim is valid and what new evidence would update it.

Do not turn metaphor into fact; do not discard a potentially useful metaphor merely because it is not itself a fact.

## Small test suggested by this session
Take a fixed set of 20 mixed statements (facts, metaphors, hypotheses, false claims, underspecified claims). Have two independent annotators label kind and evidence status before seeing the filter output. Compare the filter's labels against adjudicated labels. Measure:
- false “hallucination” labels on metaphors or unresolved hypotheses;
- false “verified” labels on unsupported claims;
- unsupported numeric confidence or percentage assertions;
- correct abstention when scope/evidence is insufficient.

Freeze the examples and labels before testing. Report disagreements rather than forcing every item into true/false.

## Epistemic status
- User's statement and historical assistant responses: directly inspected in the exported session.
- The engineering mappings: proposals only.
- Any universal triadic law, predictive advantage, or filter accuracy: not established.
