# Vox-Style Explanatory Video Maker

A modular explanatory-video workflow inspired by modern editorial visual storytelling. It is designed for historical anecdotes, real-life stories, social context and “how this happened” narratives. Provide the context and receive a detailed Markdown episode packet with narration, scene-by-scene image prompts and matching image-to-multishot VideoExpress prompts for manual production.

The workflow is designed for historical anecdotes and real-life stories, including South Asian history, society and culture.

## What this adaptation changes

- A clear editorial hook, visual explanation, timeline and evidence-aware narration.
- A consistent narrator voice that can be changed later and recorded in the voice registry.
- A five-minute maximum by default.
- Faceless narration by default, with an optional on-screen narrator if requested.
- A `World Lock` for architecture, clothing, materials, light and geography in each period.
- Source-first research notes, claim labels and a “what we know / what we infer” pass.
- Visual reconstructions are clearly framed as reconstructions; they do not pretend to be recovered footage.
- Each episode has its own navigation from research brief → storyboard → prompt pack → edit checklist → export.

## Quick start

1. Open [SYSTEM_PROMPT.md](SYSTEM_PROMPT.md) in a browser-capable assistant.
2. Provide the historical anecdote, real-life story or context notes. The defaults are up to 5 minutes, 16:9 and a consistent conversational documentary narrator voice.
3. Provide source links or notes when available.
4. Receive one detailed `.md` packet. Generate the images and then paste the following multishot video prompts into VideoExpress manually.

## Episode principles

Historical claims should be traceable. Separate primary evidence, scholarly interpretation and creative reconstruction. Avoid invented quotations, false certainty, modern stereotypes and “walking through” scenes presented as literal evidence. Prefer ordinary people and material culture alongside rulers and monuments.

## Files

| File | Purpose |
|---|---|
| [SYSTEM_PROMPT.md](SYSTEM_PROMPT.md) | Copy-ready assistant prompt |
| [PLAYBOOK.md](PLAYBOOK.md) | Full production workflow |
| [PROMPT_COMPACT.md](PROMPT_COMPACT.md) | Compact project instructions |
| [docs/research-and-ethics.md](docs/research-and-ethics.md) | Evidence, uncertainty and representation rules |
| [docs/visual-language.md](docs/visual-language.md) | Period reconstruction and camera language |
| [examples/README.md](examples/README.md) | Episode packet format |
| [templates/episode-output.md](templates/episode-output.md) | Required Markdown output structure |

## License and attribution

This repository is an adaptation of [Realistic Consistent Character Videos](https://github.com/ai-playbooks/realistic-consistent-character-videos). Preserve upstream attribution and check the upstream license before redistributing or publishing modified copies.
