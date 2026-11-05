# Known Limitations

> **Historical research note:** The fact-extraction and graph limitations below refer to an earlier research prototype and do not describe the current Prism Chat and Prism Studio release. For current limitations, see the [browser demo guide](https://github.com/DudeSquad999/Prism-Ai/blob/Main/docs/browser-demo.md), [installation guide](https://github.com/DudeSquad999/Prism-Ai/blob/Main/docs/installation.md), and [release notes](https://github.com/DudeSquad999/Prism-Ai/blob/Main/CHANGELOG.md).

Prism-Ai is an early working prototype and research project. It has important limitations that are being worked on.

## Fact extraction can be wrong

Natural language is complicated. The system can misunderstand:

- Pronouns, such as “he,” “she,” or “they.”
- Negation, such as “Alex did not say Sam was vegan.”
- Historical facts, such as “Alex used to live in Boston.”
- Multiple clauses in the same sentence.
- Ambiguous names or references.
- Implied information that was not directly said.

## Confidence scores are early estimates

Current confidence scoring is heuristic-based. A score such as `0.95` means the system currently has strong confidence based on its rules or evidence—it does not prove that something is objectively 95% true.

## Contradictions need context

Two facts may look contradictory but both be true in different situations.

Example:

```text
Alex lived in Boston in 2024.
Alex lives in Seattle in 2026.
```

These facts are not necessarily contradictory because they apply at different times.

## Rules can overgeneralize

A rule such as:

```text
If someone is vegan, they dislike meat.
```

is too broad. Someone may avoid meat without disliking it.

Prism-Ai needs to separate direct facts, strong deductions, weak guesses, and unknown information.

## Graph scaling

NetworkX is useful for an early prototype, but large graphs may become slower as the number of nodes and relationships grows.

Future work may include:

- Persistent graph storage.
- Better indexing.
- Database-backed graphs.
- Query optimization.
- Caching.
- Performance benchmarks.

## More tests are needed

The project needs more tests for:

- Negation.
- Time-dependent facts.
- Pronoun resolution.
- Multiple sources that disagree.
- Incorrect extraction.
- Inference chains.
- Rollback after belief changes.
- Large graph performance.

## No guarantee against hallucinations

Prism-Ai may reduce some errors by storing facts explicitly and checking them for conflicts. However, it cannot guarantee that every extracted fact, inference, or generated response is correct.

The system should clearly identify:

- Directly stated facts.
- Stored memory.
- Rule-based inferences.
- Low-confidence guesses.
- Unresolved conflicts.
- Unknown information.