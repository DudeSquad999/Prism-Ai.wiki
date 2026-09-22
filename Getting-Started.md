# Getting Started

Welcome to Prism-Ai.

Prism-Ai is an early student project exploring neurosymbolic AI: combining language understanding with knowledge graphs, fact extraction, contradiction detection, and explainable reasoning.

## What Prism-Ai does

The project is designed to:

- Extract facts from natural language.
- Store facts as subject–relationship–object triples.
- Keep facts in a knowledge graph.
- Detect possible contradictions.
- Track confidence, source, time, and active/inactive status.
- Update graph memory without retraining a language model.

## Main idea

Prism-Ai separates language understanding from memory and reasoning:

```mermaid
flowchart LR
    A["User Input"] --> B["Language Processing"]
    B --> C["Fact Extraction"]
    C --> D["Truth Maintenance"]
    D --> E[("Knowledge Graph")]
    E --> F["Reasoning"]
    F --> G["Natural-Language Response"]
```

## Where to go next

- [[How Prism-Ai Works]]
- [[Knowledge Graph and Memory]]
- [[Truth Maintenance]]
- [[Development Roadmap]]
- [[Known Limitations]]