# Prism AI Architecture

Prism AI is organized as two Windows applications plus a separate browser-only demo. This page describes the user-facing product at a high level; it does not claim that the apps use a particular internal architecture.

```mermaid
flowchart LR
    U["Research and writing work"] --> C["Prism Chat"]
    U --> S["Prism Studio"]
    C --> R["Projects, conversations, sources, Markdown"]
    S --> L["LaTeX documents, references, PDF compilation"]
    C --> A["Configured AI provider"]
    S --> A
    A --> O["Ollama local model"]
    A --> P["Supported cloud provider"]
    D["Browser demo"] --> X["Fictional sample data and scripted replies"]
```

## Prism Chat

Chat is the research workspace for projects, conversations, source material, and Markdown notes. Research sources and AI-generated answers should be checked against their originals; Prism does not guarantee that a claim or citation is correct.

## Prism Studio

Studio supports LaTeX writing, reference workflows, project ZIP import/export, and PDF compilation. Review proposed edits before applying them and inspect the resulting document.

## AI providers

The 3.1.0 release documentation lists Ollama for local models and Google Gemini, Anthropic, and OpenAI as cloud providers. Local inference runs on the computer running the model, while cloud requests send included content to the configured provider. Setup may differ between Chat and Studio.

## Browser demo boundary

The browser demo is a static preview. It saves demo work in browser storage and uses fictional source cards and scripted responses. It has no live AI connection, web search, backend, or upload of project content.

## Sources of truth

- [Current release notes](https://github.com/DudeSquad999/Prism-Ai/blob/Main/CHANGELOG.md)
- [Installation and setup](https://github.com/DudeSquad999/Prism-Ai/blob/Main/docs/installation.md)
- [Local models with Ollama](https://github.com/DudeSquad999/Prism-Ai/blob/Main/docs/local-models.md)
- [Browser demo guide](https://github.com/DudeSquad999/Prism-Ai/blob/Main/docs/browser-demo.md)
