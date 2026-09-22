# Prism-Ai

> **Project status:** 🧪 Early working prototype and active research project  
> **Last updated:** September 2026  
> **Repository:** [DudeSquad999/Prism-Ai](https://github.com/DudeSquad999/Prism-Ai)

Prism-Ai is a student-built **neurosymbolic AI engine**: a project that combines language understanding with explicit logical reasoning, a knowledge graph, contradiction detection, and persistent memory.

The goal is to explore a more transparent kind of AI system—one that can extract facts from language, store them in a structured graph, track where those facts came from, recognize when they conflict, and explain why it currently believes something.

> **Author note:** I used AI to help organize and write parts of this documentation because I am dyslexic. The coding, extraction logic, graph setup, truth-maintenance ideas, research direction, and project concepts are my own work. AI helped turn my ideas into clearer writing.  
>
> I am a student building this in my free time. The project is still growing, and I welcome constructive feedback, corrections, issues, and ideas.

## What Prism-Ai is exploring

Prism-Ai is designed around a simple idea:

- Use a language model or language-processing component to understand text.
- Extract structured facts from that text.
- Store those facts as relationships in a knowledge graph.
- Check new facts against existing beliefs.
- Mark conflicts, preserve history, and update beliefs when better evidence arrives.
- Use graph-based reasoning to produce more grounded, explainable responses.

## Current prototype capabilities

The current prototype includes or explores:

- Fact extraction from natural language into triples.
- Knowledge-graph storage using Python and NetworkX.
- Basic contradiction detection.
- A truth-maintenance approach for replacing or deactivating conflicting facts.
- Confidence scores from `0.0` to `1.0`.
- Fact metadata such as source, timestamp, and active/inactive state.
- Real-time belief updates without retraining a language model.
- Early documentation of the architecture and roadmap.

## Important limitations

Prism-Ai is an experimental prototype. It does **not** guarantee that stored facts are true.

The system is only as reliable as:

- The text it receives.
- The extraction logic that converts text into facts.
- The source and confidence information available.
- The contradiction rules it knows about.
- The reasoning rules that have been implemented.

A contradiction checker can catch conflicts inside its own memory, but it cannot automatically prove that every claim matches the real world.

## Wiki guide

- [Getting Started](Getting-Started)
- [How Prism-Ai Works](How-Prism-Ai-Works)
- [Knowledge Graph and Memory](Knowledge-Graph-and-Memory)
- [Truth Maintenance](Truth-Maintenance)
- [World Model and Reasoning](World-Model-and-Reasoning)
- [LLMs vs Neurosymbolic AI](LLMs-vs-Neurosymbolic-AI)
- [Development Roadmap](Development-Roadmap)
- [Metrics and Evaluation](Metrics-and-Evaluation)
- [Known Limitations](Known-Limitations)
- [Contributing](Contributing)
- [FAQ](FAQ)

## Project links

- [Source code](https://github.com/DudeSquad999/Prism-Ai)
- [Issues](https://github.com/DudeSquad999/Prism-Ai/issues)
- [Pull requests](https://github.com/DudeSquad999/Prism-Ai/pulls)
- Contact: [aakgaming2011@gmail.com](mailto:aakgaming2011@gmail.com)