<div align="center">

# @idaria/plugin-llm-ollama

### Run your whole idaria team locally on Ollama, with no API key and no data leaving the machine.

The local, keyless model provider for idaria. Models run on your own hardware and no prompt token leaves the machine, so this is the basis for a fully local idaria workflow: agents, helpers, and fact check all on local models.

[![License: MIT](https://img.shields.io/badge/License-MIT-black.svg)](LICENSE)
[![Built for idaria](https://img.shields.io/badge/built%20for-idaria-2496ED.svg)](https://github.com/byte5ai/idaria)
[![TypeScript](https://img.shields.io/badge/built%20with-TypeScript-3178C6.svg?logo=typescript&logoColor=white)](https://www.typescriptlang.org/)

[**Main repo**](https://github.com/byte5ai/idaria) · [**Website**](https://idaria.ai) · [**idaria Hub**](https://hub.idaria.ai) · [**Models**](#models) · [**Install**](#install)

🇩🇪 Diese Anleitung gibt es auch [auf Deutsch](./README.de.md).

</div>

---

idaria is a self-hostable agentic OS: compose multi-agent teams from signed plugins, run them on your own machine, and get an auditable trail for every action. This plugin makes Ollama one of the model providers those agents can run on, keeping every prompt on local hardware. Main repo: [byte5ai/idaria](https://github.com/byte5ai/idaria).

## Models

| Model | Class |
| --- | --- |
| `llama3.2:3b` | fast |
| `qwen3:4b` | fast |
| `llama3.1:8b` | balanced |
| `qwen3:8b` | balanced |
| `gpt-oss:20b` | frontier |
| `llama3.3:70b` | frontier |

These models are not auto-pulled. Fetch each one you want with `ollama pull <model>` first, for example `ollama pull llama3.1:8b`.

Agents ask for a class (`fast`, `balanced`, `frontier`). idaria maps the class to the model, so an agent never hard-codes one.

## How it works in idaria

A model plugin (kind `model`); only the kernel's model gateway calls it. It is a declarative provider plugin. The manifest declares `policy.requires_api_key: false`, so on an idaria kernel that supports keyless providers the agent runtime publishes its chat agent without a vault key, and idaria Admin drops the third-party-processing note, because a local model is not a third-party processor. On older kernels, leave any non-empty placeholder in the key field, since Ollama ignores the `Authorization` header.

Ollama serves an OpenAI-compatible wire format under `/v1`, so idaria drives it through its built-in OpenAI-compatible adapter.

## Prerequisites

1. Install and run Ollama. The daemon listens on `http://localhost:11434`.
2. Pull at least one model, for example `ollama pull llama3.1:8b`.

## Install

There is no API key for this provider. You just fill the setup fields below. Assign a model to an agent first, then the channel and other agents can use it.

1. Install from the [idaria Hub](https://hub.idaria.ai) in idaria Admin (Store, Upload), or drop the built ZIP in directly.
2. On the Providers page of idaria Admin, leave the API key blank or set a placeholder.
3. Assign Ollama and a model to an agent, one of its helpers, or the fact check.

## Configuration

| Setup field | Required | Default | Notes |
| --- | :---: | --- | --- |
| `ollama_base_url` | no | `http://localhost:11434/v1` | In a container use `http://host.docker.internal:11434/v1`, or the compose service name `http://ollama:11434/v1`. |

Context note: Ollama serves `num_ctx=4096` by default, regardless of a model's capability. Start the daemon with `OLLAMA_CONTEXT_LENGTH=<n>` for larger agentic prompts.

## Build from source

```bash
npm ci
npm run build   # tsc, emits dist/
npm test        # validates manifest.yaml against the kernel's invariants
```

`npm ci` is the whole setup: the types come from `@idaria/plugin-api` on npm, pinned exactly in `devDependencies`. That version is also the lower bound of `compat.core` in `manifest.yaml`; `npm run package` fails if they differ, so raise both together. `@idaria/plugin-api` and `@idaria/llm-provider` are provided by the idaria host at runtime (optional peer deps).

## License

[MIT](LICENSE), byte5 GmbH