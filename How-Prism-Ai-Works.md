# How Prism-Ai Works

> **Historical research note:** This page describes an earlier proposed neurosymbolic-AI design. It is not an architecture or feature description for the current Prism Chat and Prism Studio release. See the [current product architecture](Architecture) and [release notes](https://github.com/DudeSquad999/Prism-Ai/blob/Main/CHANGELOG.md).

Prism-Ai is a neurosymbolic AI project. It combines a language-processing side with a logic-and-memory side.

The language side reads user input and turns it into possible facts. The logic side stores those facts, checks for conflicts, tracks confidence, and uses graph relationships to reason about them.

## Two-part system

```mermaid
flowchart LR
    A["User message"] --> B["Language Brain"]
    B -->|"Candidate facts and triples"| C["Logic Brain"]
    C -->|"Checks facts and conflicts"| D[("Knowledge Graph")]
    D -->|"Stored facts and metadata"| C
    C -->|"Verified or qualified result"| B
    B --> E["Natural-language response"]
```

## Step-by-step flow

1. A user enters text.
2. The language component identifies possible factual statements.
3. The extraction layer turns those statements into triples.
4. The truth-maintenance system checks for conflicts with existing facts.
5. The graph stores active facts, inactive facts, confidence, source, and timestamps.
6. The reasoning layer can use graph connections and rules to answer questions.
7. The language component turns the result into a readable response.

## Example

Input:

```text
Alex switched to a vegan diet.
```

Possible extracted fact:

```text
(Alex, follows_diet, Vegan)
```

If the graph already contains:

```text
(Alex, follows_diet, Omnivore)
```

Prism-Ai can treat this as a possible conflict. It can compare the facts using information such as source, timestamp, context, and confidence before deciding what should stay active.

## Important note

Prism-Ai is an early prototype. A fact stored in the graph is not automatically proven true. The system can help organize, compare, trace, and reason about information, but it still depends on reliable sources and correct extraction.