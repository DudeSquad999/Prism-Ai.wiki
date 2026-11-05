# How Prism-Ai Works

> **Historical research note:** This page describes an earlier proposed neurosymbolic-AI design. It is not a description of the current Prism Chat and Prism Studio release. See the [current product architecture](Architecture) and [release notes](https://github.com/DudeSquad999/Prism-Ai/blob/Main/CHANGELOG.md).

Prism-Ai is a neurosymbolic project. “Neuro” refers to language-model or machine-learning-style language understanding. “Symbolic” refers to explicit facts, rules, relationships, and logical checks.

The system is designed to use the strengths of both approaches:

| Component | Main job |
|---|---|
| Language component | Interpret text, extract candidate facts, and write readable responses |
| Logic component | Store facts, check conflicts, apply rules, and track belief changes |
| Knowledge graph | Keep structured memory as connected entities and relationships |
| Truth-maintenance system | Track conflicting beliefs and update dependent assumptions |

## Two-part architecture

```mermaid
flowchart LR
    A["User message"] --> B["Language Brain"]
    B -->|"Candidate triples"| C["Logic Brain"]
    C -->|"Checks conflicts"| D[("Knowledge Graph")]
    D -->|"Stored facts and metadata"| C
    C -->|"Verified or qualified result"| B
    B --> E["Natural-language reply"]
```

## Language component

The language side is responsible for turning messy human language into structured information.

Example input:

```text
Alex moved to Boston in 2025 and now works at Prism Labs.
```

Possible facts:

```text
(Alex, lives_in, Boston)
(Alex, moved_to, Boston)
(Alex, move_date, 2025)
(Alex, works_at, Prism Labs)
```

In practice, extraction is difficult because natural language includes ambiguity, implied context, negation, time, uncertainty, pronouns, and multi-clause sentences.

For example:

```text
Alex used to live in Boston, but she moved to Seattle last year.
```

A good extraction system must recognize:

- `Alex` and `she` refer to the same entity.
- The Boston fact may be historical rather than currently active.
- Seattle is likely the current location.
- “Last year” requires a reference date to interpret correctly.

## Logic component

The logic side is responsible for maintaining a coherent memory.

It can:

- Store triples and metadata.
- Search for conflicting facts.
- Compare confidence, source, and timestamp.
- Mark outdated or rejected facts as inactive.
- Track which inferred facts depended on older facts.
- Use rules to infer additional relationships.
- Explain why a fact is currently active.

## Why separate the two?

Language models are strong at handling flexible text, paraphrasing, and conversation. They are less reliable as a permanent source of structured truth.

Symbolic systems are strong at explicit storage, rules, consistency checks, and traceability. They are weak at understanding unstructured natural language by themselves.

Prism-Ai is intended to combine the two rather than treating either one as sufficient on its own.