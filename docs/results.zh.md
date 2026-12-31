# 用 Claude Code 减面，如何选出保住五个通孔的最轻版本

[English](results.md) · **简体中文** · [返回项目](../README.zh.md)

**保住五孔时，1,024 面和 4,590 面该选哪个？** 快速预览可用 1,024 面。若每个孔的投影交并比至少要有 95%，面积变化最多 4%，这批结果里最轻的合格版本是 4,590 面。

| 实际面数 | 通孔数 | 最低单孔交并比 | 最大单孔面积偏差 | 严格检查 |
| ---: | ---: | ---: | ---: | --- |
| 31,234 | 5 | 100% | 0% | 原件 |
| 11,151 | 5 | 96.57% | 3.55% | 通过 |
| 4,590 | 5 | 97.83% | 1.39% | 通过 |
| 1,024 | 5 | 93.98% | 4.21% | 未通过 |

![四档网格的通孔投影](comparison.svg)

浅色是重合区域，橙色是丢失区域，蓝绿色是新增区域。最轻版的总表面积只增加了 0.410%，局部开口面积偏差却达到 4.21%。

## 复跑严格检查

在仓库根目录执行。使用空输出目录，保留已有结果。

```sh
blender -b --factory-startup --python-exit-code 1 \
  --python scripts/bores.py -- \
  examples/source.glb examples/target-10000.glb \
  examples/target-4000.glb examples/target-1000.glb \
  --expect 5 --minimum .95 --area .04 --out out/strict --require-pass
```

预期选中 `target-4000.glb`。名字里是请求值，实测为 4,590 面。删掉 `--minimum .95 --area .04` 并换个输出目录，可以复核默认阈值下选中的 1,024 面版本。

## 孔数不对时

先看孔轴方向。样例沿 Blender 的 Z 轴投射，自己的模型可尝试 `--axis x` 或 `--axis y`。从一个方向看到的凹槽可能有底。检查器要求射线穿过整个零件。接近临界值时，用相同的判定条件在另一档分辨率复查。

实际生成与三次独立减面由 Codex 调用 Tripo Studio MCP 完成，本地用 Blender 5.2.2。Claude Code 可以按此流程调度工具。投影检查无法确认加工公差、壁厚或可打印性。

[默认 512²](report.json) · [默认 768²](fine.json) · [严格 512²](tight.json) · [工作流](workflow.md)
