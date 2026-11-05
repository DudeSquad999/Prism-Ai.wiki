# Knowledge Graph and Memory

> **Historical research note:** This page describes an earlier knowledge-graph research direction, not a feature claim about the current Prism Chat and Prism Studio release. See the [current product architecture](Architecture) and [release notes](https://github.com/DudeSquad999/Prism-Ai/blob/Main/CHANGELOG.md).

Prism-Ai stores memory as a knowledge graph.

A knowledge graph represents information as connected entities and relationships rather than as plain paragraphs of text.

## Triples

The basic unit of memory is a triple:

```text
(subject, relationship, object)
```

Example:

```text
(Alex, follows_diet, Vegan)
```

This can be read as:

> Alex follows a vegan diet.

Another example:

```text
(Alex, works_at, Prism Labs)
```

## Graph representation

```mermaid
flowchart LR
    Alex((Alex)) -- follows_diet --> Vegan((Vegan))
    Alex -- works_at --> PrismLabs((Prism Labs))
    Alex -- lives_in --> Seattle((Seattle))
```

In this model:

- Nodes represent entities, concepts, people, places, or values.
- Edges represent relationships.
- Metadata describes where a fact came from and how reliable it is.

## Fact metadata

Each stored fact is intended to include metadata such as:

| Field | Meaning |
|---|---|
| Subject | The entity the fact is about |
| Relationship | The type of connection |
| Object | The value or connected entity |
| Confidence | How strongly the system currently believes the fact |
| Source | Where the information came from |
| Timestamp | When the fact was recorded or updated |
| Active status | Whether the fact is currently active |
| Provenance | The chain of source facts or rules behind it |
| Inference type | Whether the fact was directly stated or inferred |

Example record:

```json
{
  "subject": "Alex",
  "relationship": "follows_diet",
  "object": "Vegan",
  "confidence": 0.95,
  "source": "User statement",
  "timestamp": "2026-09-18T14:30:00Z",
  "active": true,
  "inference_type": "direct_statement"
}
```

## Active and inactive facts

Prism-Ai should not simply erase older information whenever a newer statement arrives.

Instead, it can preserve history.

For example:

```text
(Alex, follows_diet, Omnivore)
```

may become inactive after a newer, stronger fact is received:

```text
(Alex, follows_diet, Vegan)
```

The earlier fact can remain stored as historical information:

```text
active: false
replaced_by: (Alex, follows_diet, Vegan)
```

This is useful because it allows the system to explain what changed and why.

## Why graph memory?

A graph makes it easier to ask relationship-based questions such as:

```text
What facts are connected to Alex?
What facts support the belief that Alex avoids meat?
Which assumptions depend on Alex being omnivorous?
What changed after Alex updated their diet?
```

This kind of structured memory is easier to inspect than information hidden inside a model’s learned parameters.