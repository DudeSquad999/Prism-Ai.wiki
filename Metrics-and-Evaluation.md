# Metrics and Evaluation

> **Historical research note:** This page proposes evaluation ideas for an earlier neurosymbolic-AI direction. These metrics are not a report of current Prism Chat or Prism Studio test results. See the [current release notes](https://github.com/DudeSquad999/Prism-Ai/blob/Main/CHANGELOG.md) for shipped changes.

Prism-Ai needs measurable tests to show whether the system is improving.

The project is not only about making a system that looks impressive in a demo. It should also be tested for extraction quality, graph consistency, reasoning quality, response grounding, and performance.

## Core metrics

| Metric | What it measures |
|---|---|
| Extraction precision | Of the facts Prism-Ai extracts, how many are correct? |
| Extraction recall | Of the facts present in the text, how many did Prism-Ai successfully extract? |
| Contradiction precision | Of the conflicts it flags, how many are genuine conflicts? |
| Contradiction recall | Of genuine conflicts in a test set, how many did it detect? |
| Confidence calibration | Whether high-confidence facts are actually more likely to be correct |
| Reasoning accuracy | How often multi-step graph questions are answered correctly |
| Provenance coverage | How often a stored or inferred fact has an explainable source chain |
| Query latency | How fast the graph can retrieve and reason over facts |
| Memory growth | How graph size and performance change as facts are added |
| Error recovery | Whether correcting a fact updates dependent beliefs correctly |

## Precision and recall

For fact extraction:

```text
Precision = correct extracted facts / all extracted facts
Recall = correct extracted facts / all facts that should have been extracted
```

Example:

```text
A sentence contains 10 facts.
Prism-Ai extracts 8 facts.
6 of the 8 extracted facts are correct.

Precision = 6 / 8 = 75%
Recall = 6 / 10 = 60%
```

A system can have high precision but low recall if it extracts only a few safe facts. It can have high recall but low precision if it extracts too many incorrect facts.

Both are important.

## Contradiction tests

A contradiction benchmark should include examples like:

```text
Alex lives in Boston.
Alex lives in Seattle.
```

But it should also include cases that only look contradictory:

```text
Alex lived in Boston in 2024.
Alex lives in Seattle in 2026.
```

The second example is not necessarily a contradiction. It may describe a change over time.

Other useful test categories:

- Negation.
- Time-dependent facts.
- Different sources disagreeing.
- Ambiguous language.
- Pronouns and entity references.
- Rules with exceptions.
- Facts that apply only in specific contexts.
- Direct statements versus inferences.

## Reasoning tests

A reasoning test should verify both the result and the explanation.

Example:

```text
Fact:
(Alex, follows_diet, Vegan)

Rule:
IF follows_diet = Vegan
THEN avoids_consuming = Meat

Question:
Does Alex avoid consuming meat?
```

Expected result:

```text
Yes, as an inference based on the recorded vegan diet rule.

Confidence: derived
Evidence:
- (Alex, follows_diet, Vegan)
- dietary_rule_001
```

## Performance benchmarks

Useful performance measurements include:

- Facts extracted per second.
- Average graph query time.
- Average contradiction-check time.
- Time to update dependent inferences.
- Memory usage as the graph grows.
- Storage size of saved graphs.
- Startup and loading time for persistent memory.

## Evaluation principle

Prism-Ai should be evaluated honestly.

A fluent response is not proof of reasoning. A graph lookup is not proof that the stored fact is true. A high confidence score is not proof of correctness.

The goal is to measure where the system works, where it fails, and whether each version improves on the last.