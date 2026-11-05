# LLMs vs Neurosymbolic AI

> **Historical research note:** This page discusses an earlier research direction; it does not describe the current Prism Chat and Prism Studio architecture or shipped features. See the [current product architecture](Architecture).

This page explains the high-level difference between large language models and the kind of neurosymbolic architecture Prism-Ai is exploring.

## What is a language model?

Large language models, often called LLMs, generate text by predicting likely next pieces of text based on patterns learned from large datasets.

A simplified view looks like this:

```mermaid
flowchart LR
    A["Input text"] --> B["Convert text into tokens"]
    B --> C["Process context with a transformer"]
    C --> D["Estimate likely next token"]
    D --> E["Repeat until response is complete"]
```

This is a simplification, but it captures the central idea: an LLM generates language one token at a time using statistical patterns learned during training.

## What are transformers?

Modern LLMs commonly use an architecture called a transformer.

At a high level, transformers:

- Break text into tokens.
- Represent tokens as numbers.
- Use attention mechanisms to model relationships between tokens in context.
- Process those relationships through many layers.
- Produce probabilities for the next token.

The attention mechanism helps a model decide which parts of a sentence or conversation are most relevant while generating a response.

## What LLMs are good at

LLMs are often strong at:

- Natural conversation.
- Writing, rewriting, summarizing, and translating text.
- Pattern recognition across language.
- General-purpose question answering.
- Code explanation and generation.
- Brainstorming and creative tasks.

## LLM limitations

LLMs can also have important limitations:

| Limitation | What it means |
|---|---|
| Hallucination | The model can generate plausible but false information |
| Context limits | The model can only directly consider a limited amount of text at once |
| Hidden memory | Learned knowledge is stored in model weights and is hard to inspect or edit precisely |
| Inconsistency | Responses can vary or contradict previous outputs |
| Static training | A model’s core learned parameters do not update from one user correction without additional training or external memory |
| Weak guarantees | A fluent answer is not automatically a verified answer |

These limitations vary across models, system designs, tools, retrieval systems, and deployments.

## How Prism-Ai is different

Prism-Ai aims to pair a language component with explicit symbolic memory.

| Capability | Typical LLM-only system | Prism-Ai goal |
|---|---|---|
| Natural language | Strong | Use a language component for this |
| Stored facts | Often implicit or external | Explicit triples in a knowledge graph |
| Belief updates | Usually require external memory or retraining | Update graph records in real time |
| Contradiction tracking | Possible with prompting or tools, but not inherent | Explicit truth-maintenance logic |
| Reasoning trace | Often difficult to inspect | Show graph facts and rules used |
| Source tracking | Depends on system design | Store provenance with facts |
| Memory history | Depends on product architecture | Preserve active and inactive beliefs |
| Reliability | Can be fluent but wrong | Improve consistency; still requires source validation |

## A balanced comparison

Prism-Ai is not intended to claim that symbolic memory makes language models perfect.

A symbolic layer can help with:

- Transparency.
- Traceability.
- Controlled updates.
- Consistency checks.
- Structured queries.
- Explicit reasoning rules.

But it also introduces challenges:

- Rules can be incomplete or wrong.
- Extraction errors can put incorrect facts into memory.
- Graphs can grow large and become difficult to manage.
- Natural language is ambiguous.
- Real-world knowledge often includes exceptions and uncertainty.

The goal is not to replace language models with pure logic. The goal is to combine language flexibility with inspectable memory and structured reasoning.