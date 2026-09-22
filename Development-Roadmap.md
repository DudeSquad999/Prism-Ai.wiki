# Prism-Ai Development Roadmap

> **Note:** I use AI to help organize and write documentation because I am dyslexic. The actual coding, extraction logic, graph setup, truth-maintenance system, research direction, and technical ideas are my own work. AI helps me make my ideas easier to read.
>
> I am a student building Prism-Ai in my free time. This roadmap is a direction for the project, not a promise or guarantee. Feedback, corrections, ideas, and contributions are welcome.

**Last updated:** September 2026  
**Current status:** 🧪 Working prototype, actively growing  
**Vision:** Build a neurosymbolic AI engine that combines language understanding with logical reasoning, explainable belief updates, and persistent memory.

---

## What is working so far

The current early prototype includes:

- ✅ Fact extraction from natural language into triples.
- ✅ Knowledge-graph storage using NetworkX.
- ✅ Basic contradiction detection and truth maintenance.
- ✅ Confidence scoring from `0` to `1`.
- ✅ Fact metadata, including source, timestamp, and active/inactive status.
- ✅ Real-time belief updates without retraining a language model.
- ✅ A documented core concept and development direction.

### How the phases connect

```mermaid
flowchart TD
    P0["🧪 Current State<br/>Working Prototype"] --> P1["🚀 Phase 1<br/>Enhanced Core"]
    P1 --> P2["🌍 Phase 2<br/>World Model and Reasoning"]
    P2 --> P3["🧠 Phase 3<br/>Persistent Multi-Turn Memory"]
    P3 --> P4["🔗 Phase 4<br/>Language-Logic Integration"]
    P4 --> P5["🎯 Phase 5<br/>Advanced Features"]

    style P0 fill:#cfe3f7,stroke:#1a1a1a,stroke-width:1px,color:#1a1a1a
    style P1 fill:#cfe3f7,stroke:#1a1a1a,stroke-width:1px,color:#1a1a1a
    style P2 fill:#f6d9cc,stroke:#1a1a1a,stroke-width:1px,color:#1a1a1a
    style P3 fill:#d6e8c2,stroke:#1a1a1a,stroke-width:1px,color:#1a1a1a
    style P4 fill:#f7cfe0,stroke:#1a1a1a,stroke-width:1px,color:#1a1a1a
    style P5 fill:#dcd9fb,stroke:#1a1a1a,stroke-width:1px,color:#1a1a1a
```

---

## Phase 1: Enhanced Core

**Estimated time:** Next 4–8 weeks

The goal of Phase 1 is to make the foundation stronger and more reliable before building larger systems on top of it.

### Language and extraction

- [ ] Improve triple-extraction accuracy.
- [ ] Handle complex sentence structures.
- [ ] Support conditionals, negation, uncertainty, and multi-clause sentences.
- [ ] Support relationship types beyond basic subject-verb-object patterns.
- [ ] Add entity linking and coreference resolution, such as connecting “he” to “Alex.”

### Knowledge graph

- [ ] Expand metadata tracking.
- [ ] Add source-reliability fields.
- [ ] Add uncertainty categories.
- [ ] Add temporal reasoning for time-dependent facts.
- [ ] Implement graph traversal for multi-hop reasoning.
- [ ] Build a query interface for retrieving related facts.

### Truth maintenance

- [ ] Improve confidence-scoring logic.
- [ ] Add multiple contradiction-resolution strategies.
- [ ] Track complete fact-provenance chains.
- [ ] Test edge cases and failure modes.
- [ ] Preserve unresolved conflicts instead of forcing false certainty.

### Phase 1 goals

- [ ] A test suite with more than 50 useful test cases.
- [ ] Updated documentation with examples.
- [ ] Initial performance benchmarks for extraction speed and graph size.
- [ ] Reproducible examples of contradiction detection.

---

## Phase 2: World Model and Reasoning

**Estimated time:** 8–16 weeks

The goal of Phase 2 is to build basic simulation, validation, and logical reasoning.

### World-model foundation

- [ ] Define a starter ontology.
- [ ] Create clear rule and constraint definitions.
- [ ] Implement rule checking for basic sanity checks.
- [ ] Add constraint propagation.
- [ ] Explore cause-and-effect reasoning.

### Inference engine

- [ ] Implement forward chaining.
- [ ] Add backward chaining.
- [ ] Explore assumption-based reasoning.
- [ ] Support hypothetical “what if?” scenarios.
- [ ] Track whether conclusions are direct facts, deductions, or assumptions.

### Guess validation

- [ ] Formalize sanity-check scoring.
- [ ] Check guesses against world-model rules before committing them.
- [ ] Add uncertainty and probabilistic reasoning where appropriate.
- [ ] Explain why a guess was accepted, rejected, or flagged.
- [ ] Avoid presenting weak assumptions as confirmed facts.

### Phase 2 goals

- [ ] A working world model with at least 20 clear rules.
- [ ] A validation system for inferred facts.
- [ ] Example reasoning chains with human-readable explanations.
- [ ] A documented set of rules, limitations, and exceptions.

---

## Phase 3: Persistent Multi-Turn Memory

**Estimated time:** 16–24 weeks

The goal of Phase 3 is to make memory persistent across conversations and sessions.

### Persistent storage

- [ ] Evaluate replacing or supplementing NetworkX with persistent storage.
- [ ] Test graph databases such as Neo4j or local alternatives.
- [ ] Implement save and load for knowledge graphs.
- [ ] Add belief-history versioning.
- [ ] Support rollback to earlier graph states.

### Continuous learning

- [ ] Learn from conversations through memory updates rather than model retraining.
- [ ] Adapt confidence based on corrections and feedback.
- [ ] Identify repeated correction patterns.
- [ ] Implement safe forgetting or confidence decay for weak facts.
- [ ] Require clear provenance before accepting long-term memory updates.

### Memory management

- [ ] Create efficient graph summaries.
- [ ] Improve graph search and retrieval.
- [ ] Consolidate redundant facts.
- [ ] Handle conflicts across multiple sessions.
- [ ] Add privacy controls for viewing, editing, and deleting stored memory.

### Phase 3 goals

- [ ] Working persistent-memory system.
- [ ] Multi-session conversation examples.
- [ ] Belief-history and rollback demonstration.
- [ ] Memory growth and decay analysis.

---

## Phase 4: Language-Logic Integration

**Estimated time:** 24–32 weeks

The goal of Phase 4 is to connect language understanding and logical memory more tightly.

### Semantic understanding

- [ ] Map semantic representations to graph concepts.
- [ ] Improve fact extraction using semantic similarity.
- [ ] Generate natural-language explanations from graph reasoning.
- [ ] Use graph context to handle ambiguity.
- [ ] Distinguish direct statements from interpretations and guesses.

### Response generation

- [ ] Ground responses in verified or clearly labeled facts.
- [ ] Explain reasoning steps in natural language.
- [ ] Separate known facts, inferred facts, uncertain claims, and unknowns.
- [ ] Cite stored sources when possible.
- [ ] Avoid overstating confidence.

### Dialogue state

- [ ] Track conversation context inside the graph.
- [ ] Build multi-turn dialogue memory.
- [ ] Implement clarification questions.
- [ ] Handle topic switching.
- [ ] Improve coherence when facts change during a conversation.

### Phase 4 goals

- [ ] Full dialogue examples with reasoning chains.
- [ ] An explainability system.
- [ ] Initial factual-consistency evaluation.
- [ ] A clear distinction between memory, inference, and generated language.

---

## Phase 5: Advanced Features

**Estimated time:** 32+ weeks, ongoing

The goal of Phase 5 is to improve scale, flexibility, integration, and performance.

### Meta-learning and adaptation

- [ ] Explore learning rules from data.
- [ ] Adapt reasoning strategies by domain.
- [ ] Discover possible new relationship types.
- [ ] Add user-review workflows before accepting learned rules.

### Multi-source reasoning

- [ ] Support multiple belief sources.
- [ ] Add source weighting and trust policies.
- [ ] Handle disagreement between sources.
- [ ] Explore consensus mechanisms.
- [ ] Preserve disputed claims instead of hiding uncertainty.

### External knowledge integration

- [ ] Explore connections to structured knowledge bases.
- [ ] Experiment with Wikidata or DBpedia.
- [ ] Compare external claims against local memory.
- [ ] Add source citations and retrieval timestamps.
- [ ] Investigate federated graph queries.

### Performance and scale

- [ ] Optimize for large graphs.
- [ ] Benchmark graphs with 100,000+ facts.
- [ ] Explore distributed reasoning where it makes sense.
- [ ] Investigate accelerated graph operations.
- [ ] Profile memory use, storage use, and query latency.

### Phase 5 goals

- [ ] A more production-ready architecture.
- [ ] Knowledge-base integration examples.
- [ ] Scaling benchmarks.
- [ ] A documented privacy and security model.

---

## How I am measuring progress

I plan to track these metrics as the project develops:

| Metric | What it measures |
|---|---|
| Accuracy | Percentage of extracted facts that are correct |
| Recall | Percentage of facts in the input that are successfully extracted |
| Consistency | Percentage of genuine contradictions detected correctly |
| Reasoning | Percentage of multi-hop queries answered correctly |
| Speed | Extraction and reasoning latency |
| Memory | Graph size, storage size, and query performance |
| Provenance | Whether the system can explain why it believes a fact |

### Capability progression

```mermaid
flowchart LR
    subgraph capability["System Capability Growth"]
        C1["📝 Phase 1<br/>Core extraction and memory"]
        C2["🧠 Phase 2<br/>Reasoning and validation"]
        C3["💾 Phase 3<br/>Persistence and learning"]
        C4["🗣️ Phase 4<br/>Explanation and grounding"]
        C5["⚡ Phase 5<br/>Scale and advanced features"]
    end

    C1 --> C2 --> C3 --> C4 --> C5

    style C1 fill:#cfe3f7,stroke:#1a1a1a,stroke-width:1px,color:#1a1a1a
    style C2 fill:#f6d9cc,stroke:#1a1a1a,stroke-width:1px,color:#1a1a1a
    style C3 fill:#d6e8c2,stroke:#1a1a1a,stroke-width:1px,color:#1a1a1a
    style C4 fill:#f7cfe0,stroke:#1a1a1a,stroke-width:1px,color:#1a1a1a
    style C5 fill:#dcd9fb,stroke:#1a1a1a,stroke-width:1px,color:#1a1a1a
```

---

## Known rough areas

These are areas I already know need more work:

- Fact extraction still depends too much on prompt quality and needs stronger parsing.
- Confidence scoring is heuristic-based and should become more evidence-based.
- The world model is currently manual and may need to bootstrap some knowledge from data.
- NetworkX graphs can slow down as graph size grows.
- The project needs more tests.
- Some internal logic needs clearer comments and documentation.
- Contradictions can be context-dependent, especially when time, sources, or meanings differ.
- A stored fact is not automatically a verified real-world fact.

---

## Timeline estimate

```mermaid
gantt
    title Prism-Ai Development Timeline
    dateFormat YYYY-MM-DD

    Phase 1: Enhanced Core :p1, 2026-09-01, 56d
    Phase 2: World Model :p2, 2026-10-15, 112d
    Phase 3: Persistent Memory :p3, 2027-01-15, 168d
    Phase 4: Language-Logic Integration :p4, 2027-06-15, 224d
    Phase 5: Advanced Features :p5, 2028-01-01, 240d
```

| Phase | Estimated period | Main focus |
|---|---|---|
| Phase 1 | September–October 2026 | Core extraction, graph quality, truth maintenance |
| Phase 2 | October 2026–February 2027 | Rules, validation, and reasoning |
| Phase 3 | January–July 2027 | Persistent multi-session memory |
| Phase 4 | June 2027–January 2028 | Stronger language-logic integration |
| Phase 5 | January 2028 onward | Scale, external knowledge, and advanced features |

> These dates are flexible because I am working on Prism-Ai around school and in my free time. Some phases overlap intentionally so work can continue smoothly instead of fully stopping between phases.

---

## Want to help?

If you want to contribute, there are different ways to get involved.

### Easy

- Write tests.
- Improve documentation.
- Find bugs.
- Suggest clearer examples.
- Report confusing behavior.

### Medium

- Implement Phase 1 features.
- Improve extraction logic.
- Optimize existing graph code.
- Build evaluation datasets.

### Hard

- Help build the world model.
- Design reasoning systems.
- Improve persistent graph storage.
- Build advanced Phase 2–5 systems.
- Research performance and scaling.

See [[Contributing]] for contribution guidance.

---

## Contact

Questions, ideas, corrections, or feedback are welcome.

Email: [aakgaming2011@gmail.com](mailto:aakgaming2011@gmail.com)

**Last review:** September 18, 2026  
**Next review:** November 1, 2026