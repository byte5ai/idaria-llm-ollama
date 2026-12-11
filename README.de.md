<div align="center">

# @idaria/plugin-llm-ollama

### Betreibe dein ganzes idaria-Team lokal auf Ollama, ohne API-Key und ohne dass Daten die Maschine verlassen.

Der lokale Modell-Provider ohne API-Key für idaria. Modelle laufen auf der eigenen Hardware und kein Prompt-Token verlässt die Maschine, das ist die Basis für einen vollständig lokalen idaria-Workflow: Agenten, Helfer und Faktenprüfung alle auf lokalen Modellen.

[![License: MIT](https://img.shields.io/badge/License-MIT-black.svg)](LICENSE)
[![Built for idaria](https://img.shields.io/badge/built%20for-idaria-2496ED.svg)](https://github.com/byte5ai/idaria)
[![TypeScript](https://img.shields.io/badge/built%20with-TypeScript-3178C6.svg?logo=typescript&logoColor=white)](https://www.typescriptlang.org/)

[**Haupt-Repo**](https://github.com/byte5ai/idaria) · [**Website**](https://idaria.ai) · [**idaria Hub**](https://hub.idaria.ai) · [**Modelle**](#modelle) · [**Installation**](#installation)

🇬🇧 This guide is also available [in English](./README.md).

</div>

---

idaria ist ein selbst-hostbares agentisches OS: stelle Multi-Agent-Teams aus signierten Plugins zusammen, betreibe sie auf der eigenen Maschine und erhalte für jede Aktion eine nachvollziehbare Spur. Dieses Plugin macht Ollama zu einem der Modell-Provider, auf denen diese Agenten laufen, und hält dabei jeden Prompt auf lokaler Hardware. Haupt-Repo: [byte5ai/idaria](https://github.com/byte5ai/idaria).

## Modelle

| Modell | Klasse |
| --- | --- |
| `llama3.2:3b` | fast |
| `qwen3:4b` | fast |
| `llama3.1:8b` | balanced |
| `qwen3:8b` | balanced |
| `gpt-oss:20b` | frontier |
| `llama3.3:70b` | frontier |

Diese Modelle werden nicht automatisch geladen. Hole jedes gewünschte Modell zuerst mit `ollama pull <model>`, zum Beispiel `ollama pull llama3.1:8b`.

Agenten fragen eine Klasse an (`fast`, `balanced`, `frontier`). idaria bildet die Klasse auf das Modell ab, ein Agent nennt also nie ein festes Modell.

## So funktioniert es in idaria

Ein Modell-Plugin (Kind `model`); nur das Modell-Gateway des Kernels ruft es auf. Es ist ein deklaratives Provider-Plugin. Das Manifest deklariert `policy.requires_api_key: false`, also veröffentlicht die Agentenlaufzeit auf einem idaria-Kernel, der Provider ohne API-Key unterstützt, ihren Chat-Agenten ohne Vault-Key, und die Admin-UI blendet den Hinweis zur Drittanbieter-Verarbeitung aus, denn ein lokales Modell ist kein Drittanbieter-Verarbeiter. Auf älteren Kernel-Versionen trägst du einen beliebigen, nicht-leeren Platzhalter ins Key-Feld ein, da Ollama den `Authorization`-Header ignoriert.

Ollama liefert ein OpenAI-kompatibles Wire-Format unter `/v1`, also fährt idaria es über den eingebauten OpenAI-kompatiblen Adapter.

## Voraussetzungen

1. Installiere und starte Ollama. Der Daemon hört auf `http://localhost:11434`.
2. Lade mindestens ein Modell, zum Beispiel `ollama pull llama3.1:8b`.

## Installation

Für diesen Provider gibt es keinen API-Key. Du füllst nur die Setup-Felder unten aus. Weise zuerst einem Agenten ein Modell zu, danach können der Kanal und weitere Agenten ihn nutzen.

1. Installiere über den [idaria Hub](https://hub.idaria.ai) in idaria Admin (Store, Upload), oder lade das gebaute ZIP direkt hoch.
2. Lasse auf der Providers-Seite in idaria Admin das API-Key-Feld leer oder setze einen Platzhalter.
3. Weise Ollama und ein Modell einem Agenten, einem seiner Helfer oder der Faktenprüfung zu.

## Konfiguration

| Setup-Feld | Pflicht | Default | Hinweis |
| --- | :---: | --- | --- |
| `ollama_base_url` | nein | `http://localhost:11434/v1` | Im Container `http://host.docker.internal:11434/v1` nutzen, oder den Compose-Servicenamen `http://ollama:11434/v1`. |

Hinweis zum Kontext: Ollama liefert standardmäßig `num_ctx=4096`, unabhängig von der Fähigkeit eines Modells. Starte den Daemon mit `OLLAMA_CONTEXT_LENGTH=<n>` für größere agentische Prompts.

## Aus dem Quellcode bauen

```bash
npm ci
npm run build   # tsc, schreibt dist/
npm test        # prüft manifest.yaml gegen die Kernel-Invarianten
```

`npm ci` ist das ganze Setup: Die Typen kommen aus `@idaria/plugin-api` von npm, exakt gepinnt in `devDependencies`. Diese Version ist zugleich die Untergrenze von `compat.core` in `manifest.yaml`; `npm run package` bricht bei Abweichung ab, beide also zusammen anheben. `@idaria/plugin-api` und `@idaria/llm-provider` stellt der idaria-Host zur Laufzeit bereit (optionale Peer-Dependencies).

## Lizenz

[MIT](LICENSE), byte5 GmbH