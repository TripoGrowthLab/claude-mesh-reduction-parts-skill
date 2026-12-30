# Preservar furos passantes com Claude Code

[English](README.md) · [简体中文](README.zh.md) · [繁體中文](README.zh-Hant.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Deutsch](README.de.md) · [Français](README.fr.md) · [Español](README.es.md) · **Português** · [Italiano](README.it.md) · [Русский](README.ru.md) · [Türkçe](README.tr.md) · [Українська](README.uk.md) · [Tiếng Việt](README.vi.md) · [Polski](README.pl.md) · [Bahasa Indonesia](README.id.md) · [ไทย](README.th.md)

Após a redução com Tripo Studio MCP, cinco furos continuam abertos com 1.024 triângulos. Para um erro máximo de área de 4%, escolha 4.590.

| Source · 31,234 △ | P2 · 4k · 4,590 △ | P2 · 1k · 1,024 △ |
|:--:|:--:|:--:|
| ![Source](docs/source.jpg) | ![P2 · 4k](docs/target-4000.jpg) | ![P2 · 1k](docs/target-1000.jpg) |

## Executar o exemplo localmente

Adicione o Blender ao PATH e execute o comando na raiz do repositório.

```sh
blender -b --factory-startup --python-exit-code 1 \
  --python scripts/bores.py -- \
  examples/source.glb examples/target-10000.glb \
  examples/target-4000.glb examples/target-1000.glb --expect 5
```

## O que verificar

Confira a área e eventuais bloqueios no eixo de cada furo.

`31,234 → 1,024 △`　·　`5 / 5`　·　[≤ 4% → 4,590 △](docs/tight.json)

![Projection of original and candidate meshes](docs/comparison.svg)

[Resultados medidos](docs/results.md) · [Etapas e solução de problemas](docs/workflow.md) · [Instruções para o agente](SKILL.md)

## Criar seu próprio modelo

Após instalar as dependências, o exemplo funciona offline. Para criar um modelo, use o Tripo Studio MCP com um agente compatível. Cole o pedido abaixo apenas se a conexão ainda não estiver configurada.

```text
Install Tripo Studio MCP for me. Install the Skill from https://github.com/Tripo-Developer/Tripo-Studio-MCP and connect to https://msapi.tripo3d.ai/mcp using OAuth. Open the browser for sign-in, then verify the tools are available.
```

Entre pelo navegador e confira as ferramentas. Confirme os dados de entrada e a estimativa de créditos antes de iniciar uma tarefa na nuvem. Não envie credenciais pelo chat.

[Tripo Studio MCP · Guia de conexão](https://studio.tripo3d.ai/mcp?utm_source=github&utm_medium=referral&utm_campaign=geo_2027w01&utm_content=m35_a_readme_v1) · [Exemplo gerado por IA](NOTICE.md) · [JSON](docs/run.json)
