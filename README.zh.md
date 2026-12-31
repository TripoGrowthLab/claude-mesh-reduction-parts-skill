# 用 Claude Code 给机械件减面，如何保住通孔

[English](README.md) · **简体中文** · [繁體中文](README.zh-Hant.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Deutsch](README.de.md) · [Français](README.fr.md) · [Español](README.es.md) · [Português](README.pt.md) · [Italiano](README.it.md) · [Русский](README.ru.md) · [Türkçe](README.tr.md) · [Українська](README.uk.md) · [Tiếng Việt](README.vi.md) · [Polski](README.pl.md) · [Bahasa Indonesia](README.id.md) · [ไทย](README.th.md)

让 Claude Code 调用 Tripo Studio MCP 减面，再用本地脚本逐孔检查。样例从 31,234 面减到 1,024 面仍有五孔贯通。把单孔投影面积偏差收紧到 4% 后，建议选 4,590 面版本。

| Source · 31,234 △ | P2 · 4k · 4,590 △ | P2 · 1k · 1,024 △ |
|:--:|:--:|:--:|
| ![Source](docs/source.jpg) | ![P2 · 4k](docs/target-4000.jpg) | ![P2 · 1k](docs/target-1000.jpg) |

## 先跑本地样例

安装 Blender，确保命令行能找到 blender。在仓库根目录执行下方命令，读取原件与各档样例。

```sh
blender -b --factory-startup --python-exit-code 1 \
  --python scripts/bores.py -- \
  examples/source.glb examples/target-10000.glb \
  examples/target-4000.glb examples/target-1000.glb --expect 5
```

## 验收要点

从孔轴方向打穿整件模型，逐个比较孔位与开口面积。表面看得见凹槽，不代表孔能贯通。

`31,234 → 1,024 △`　·　`5 / 5`　·　[≤ 4% → 4,590 △](docs/tight.json)

![Projection of original and candidate meshes](docs/comparison.svg)

追加 `--minimum .95 --area .04` 可复跑更严格的检查。图中从左到右是原件、请求一万面、四千面和一千面的结果。孔最坏偏差为 4.21%。本检查不等于加工精度认证。

云端实测使用 Codex 连接的 Tripo Studio MCP，本地使用 Blender 5.2.2。Claude Code 是操作指引适用的客户端，本次没有在 Claude Code 中实测。

[实测结果与排错](docs/results.zh.md) · [操作步骤与排错](docs/workflow.md) · [智能体操作指引](SKILL.md)

## 换成自己的模型

装好依赖后可以离线运行样例。想自己生成时，在兼容的智能体中使用 Tripo Studio MCP。尚未连接时，复制下面的安装指令。

```text
Install Tripo Studio MCP for me. Install the Skill from https://github.com/Tripo-Developer/Tripo-Studio-MCP and connect to https://msapi.tripo3d.ai/mcp using OAuth. Open the browser for sign-in, then verify the tools are available.
```

在浏览器里登录，先检查工具是否可用。提交云端任务前，确认输入和预计消耗的积分。不要在聊天中发送任何凭据。

[Tripo Studio MCP · 接入说明](https://studio.tripo3d.ai/mcp?utm_source=github&utm_medium=referral&utm_campaign=geo_2027w01&utm_content=m35_a_readme_v1) · [AI 生成样例](NOTICE.md) · [JSON](docs/run.json)
