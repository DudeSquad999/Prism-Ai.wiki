# Truth Maintenance

> **Historical research note:** This page describes an earlier proposed truth-maintenance design, not a capability claim about the current Prism Chat and Prism Studio release. See the [current product architecture](Architecture) and [release notes](https://github.com/DudeSquad999/Prism-Ai/blob/Main/CHANGELOG.md).

Truth maintenance is the part of Prism-Ai that tries to keep its knowledge graph internally consistent.

It does not magically determine universal truth. Instead, it tracks what the system currently believes, what evidence supports those beliefs, and what should happen when new information conflicts with old information.

## Basic process

When a new fact arrives, Prism-Ai can follow this process:

1. Extract a structured fact from language.
2. Look for existing facts about the same subject and relationship.
3. Check whether the new fact conflicts with active facts.
4. Compare confidence, source reliability, timestamps, and provenance.
5. Accept, reject, flag, or archive facts.
6. Update dependent inferences if necessary.
7. Store an explanation of the decision.

```mermaid
flowchart TD
    A["New fact arrives"] --> B["Find related existing facts"]
    B --> C{"Conflict found?"}
    C -- No --> D["Store as active fact"]
    C -- Yes --> E["Compare evidence"]
    E --> F{"Which claim is stronger?"}
    F -- New fact --> G["Archive or lower confidence in old fact"]
    F -- Existing fact --> H["Reject or flag new fact"]
    F -- Unclear --> I["Keep both claims and flag uncertainty"]
    G --> J["Update dependent inferences"]
    D --> K["Save provenance and explanation"]
    H --> K
    I --> K
    J --> K
```

## Example: conflicting diet facts

Existing fact:

```text
(Alex, follows_diet, Omnivore)
confidence: 0.85
source: Older user statement
active: true
```

New fact:

```text
(Alex, follows_diet, Vegan)
confidence: 0.95
source: Newer user statement
active: pending
```

Possible decision:

```text
- Newer fact has higher confidence.
- Newer fact is more recent.
- The relationship is treated as mutually exclusive in the current context.
- Old fact becomes inactive.
- New fact becomes active.
```

## Confidence is not truth

A confidence score is a system estimate, not proof.

For example, `0.95` does not mean a fact has a 95% chance of being objectively true. In an early prototype, it may simply represent a heuristic based on:

- Whether the fact was directly stated.
- How clear the language was.
- Whether the source is trusted.
- Whether the fact agrees with current graph information.
- How recent the information is.
- Whether a rule-based sanity check accepts it.

As Prism-Ai develops, confidence scoring may become more calibrated and evidence-based.

## Provenance chains

Prism-Ai aims to record why it believes a fact.

Example:

```text
(Alex, avoids, Meat)
```

could be supported by:

```text
Direct fact:
(Alex, follows_diet, Vegan)

Rule:
IF a person follows a vegan diet
THEN that person avoids meat

Inferred fact:
(Alex, avoids, Meat)
```

If the diet fact changes later, the system can revisit or deactivate the derived belief.

## Contradiction strategies

Possible conflict-resolution strategies include:

| Strategy | Description |
|---|---|
| Recency-first | Prefer newer information when all other evidence is similar |
| Confidence-first | Prefer the fact with stronger confidence |
| Source-reliability-first | Prefer information from more trusted sources |
| Keep both | Preserve incompatible claims and mark the conflict unresolved |
| Ask for clarification | Request more information from the user |
| Context separation | Keep both facts if they apply at different times, places, or contexts |

The best strategy depends on the type of fact and available evidence.