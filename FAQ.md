# Frequently Asked Questions

## What is Prism-Ai?

Prism-Ai is an early neurosymbolic AI project that combines language processing with explicit graph memory, contradiction detection, confidence tracking, and logical reasoning.

## What does “neurosymbolic” mean?

It means combining two approaches:

- **Neural or language-model methods** for understanding and generating natural language.
- **Symbolic methods** for explicit facts, rules, relationships, graph queries, and logical checks.

## Is Prism-Ai a finished product?

No. It is an early working prototype and an active student project.

Some capabilities are already implemented or explored, while others are roadmap goals.

## Does Prism-Ai use a knowledge graph?

Yes. The project uses or explores graph-based fact storage. Facts are represented as triples such as:

```text
(Alex, follows_diet, Vegan)
```

## Can Prism-Ai catch contradictions?

It has early contradiction-detection and truth-maintenance ideas.

However, contradiction detection is difficult because facts can differ by time, context, source, or meaning. The system may identify possible conflicts, but it cannot guarantee perfect real-world correctness.

## Does Prism-Ai learn without retraining?

The project can update its graph-based memory without retraining a language model.

That is different from changing the model’s core learned weights. Prism-Ai’s “learning” currently means updating explicit stored facts, confidence values, and graph relationships.

## Does Prism-Ai eliminate hallucinations?

No. No system can guarantee that every generated response or extracted fact is correct.

The goal is to reduce certain errors by:

- Storing explicit facts.
- Recording sources and timestamps.
- Checking for conflicts.
- Separating direct facts from inferences.
- Explaining why a conclusion was reached.

## Can it run offline?

An offline and portable version is a future goal.

The long-term idea is to combine a small local language model with a local graph database and logic engine. This is still a roadmap item, not a guaranteed completed feature.

## Can I contribute?

Yes. See [Contributing](Contributing) and [Development Roadmap](Development-Roadmap).

## How do I contact the creator?

Email: [aakgaming2011@gmail.com](mailto:aakgaming2011@gmail.com)