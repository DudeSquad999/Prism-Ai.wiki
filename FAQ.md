# Prism AI FAQ

## What is Prism AI?

Prism AI is an early-stage Windows research and writing workspace with two companion apps: Prism Chat for research projects and Markdown notes, and Prism Studio for LaTeX writing, references, and PDF workflows.

## Can I try Prism without installing it?

Yes. The [browser demo](https://dudesquad999.github.io/Prism-Ai/) runs without an account or download. It is a preview with fictional sources and scripted responses—not live AI, web search, or the full Windows apps.

## How do I install Prism?

Download the Windows `.exe` from the [latest release](https://github.com/DudeSquad999/Prism-Ai/releases/latest). The [installation guide](https://github.com/DudeSquad999/Prism-Ai/blob/Main/docs/installation.md) has the full steps.

## Which AI providers are supported?

The 3.1.0 release notes list Ollama for local models and Google Gemini, Anthropic, and OpenAI for cloud AI. Check the [release notes](https://github.com/DudeSquad999/Prism-Ai/blob/Main/CHANGELOG.md) for the version you use. Cloud-provider requests send the content you include to that provider.

## Does Prism work offline?

Local model inference runs on your computer after Ollama and a model are set up. This does not make every feature offline: research retrieval, initial downloads, and some first-time PDF compilation setup may need internet. The browser demo is a local-only scripted preview and does not provide live AI.

## Does a demo reply mean that my model is connected?

No. Prism Chat may show offline demo behavior when live AI is unavailable. Follow the [Ollama setup guide](https://github.com/DudeSquad999/Prism-Ai/blob/Main/docs/local-models.md) and check for a provider connection error.

## Are research answers or citations guaranteed to be correct?

No. AI answers and retrieved material can be incomplete, mismatched, or wrong. Review original sources, verify important claims, and inspect edits before using them in submitted or published work.

## Where is my content stored or sent?

The browser demo stores its workspace in that browser's local storage and does not upload project content. In the Windows apps, local-model inference runs on your computer; cloud AI requests are sent to the configured provider. See the [privacy and setup notes](https://github.com/DudeSquad999/Prism-Ai/blob/Main/docs/installation.md).

## Can I use an Overleaf project?

Prism Studio supports importing and exporting project ZIP files, including Overleaf-compatible projects. Review imported files and compile the document in your own setup.

## How can I report a bug or contribute?

Search the [existing issues](https://github.com/DudeSquad999/Prism-Ai/issues) or open a new one with reproduction steps and non-sensitive details. See [Contributing](Contributing) before making a code change.
