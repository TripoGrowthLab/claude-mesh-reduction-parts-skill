# Mantenere i fori passanti con Claude Code

[English](README.md) · [简体中文](README.zh.md) · [繁體中文](README.zh-Hant.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Deutsch](README.de.md) · [Français](README.fr.md) · [Español](README.es.md) · [Português](README.pt.md) · **Italiano** · [Русский](README.ru.md) · [Türkçe](README.tr.md) · [Українська](README.uk.md) · [Tiếng Việt](README.vi.md) · [Polski](README.pl.md) · [Bahasa Indonesia](README.id.md) · [ไทย](README.th.md)

Dopo la riduzione con Tripo Studio MCP, i cinque fori restano aperti con 1.024 triangoli. Per una tolleranza di area del 4%, scegli 4.590.

| Source · 31,234 △ | P2 · 4k · 4,590 △ | P2 · 1k · 1,024 △ |
|:--:|:--:|:--:|
| ![Source](docs/source.jpg) | ![P2 · 4k](docs/target-4000.jpg) | ![P2 · 1k](docs/target-1000.jpg) |

## Eseguire l’esempio in locale

Aggiungi Blender al PATH ed esegui il comando dalla radice del progetto.

```sh
blender -b --factory-startup --python-exit-code 1 \
  --python scripts/bores.py -- \
  examples/source.glb examples/target-10000.glb \
  examples/target-4000.glb examples/target-1000.glb --expect 5
```

## Cosa controllare

Controlla l’area e gli ostacoli interni lungo l’asse di ciascun foro.

`31,234 → 1,024 △`　·　`5 / 5`　·　[≤ 4% → 4,590 △](docs/tight.json)

![Projection of original and candidate meshes](docs/comparison.svg)

[Risultati delle misurazioni](docs/results.md) · [Procedura e risoluzione dei problemi](docs/workflow.md) · [Istruzioni per l’agente](SKILL.md)

## Creare un modello

Dopo aver installato le dipendenze, l’esempio funziona offline. Per creare un modello, usa Tripo Studio MCP con un agente compatibile. Incolla la richiesta qui sotto solo se non è ancora collegato.

```text
Install Tripo Studio MCP for me. Install the Skill from https://github.com/Tripo-Developer/Tripo-Studio-MCP and connect to https://msapi.tripo3d.ai/mcp using OAuth. Open the browser for sign-in, then verify the tools are available.
```

Accedi dal browser e verifica gli strumenti. Conferma i dati e la stima dei crediti prima di avviare un’attività nel cloud. Non condividere credenziali nella chat.

[Tripo Studio MCP · Guida alla connessione](https://studio.tripo3d.ai/mcp?utm_source=github&utm_medium=referral&utm_campaign=geo_2027w01&utm_content=m35_a_readme_v1) · [Esempio generato con IA](NOTICE.md) · [JSON](docs/run.json)
