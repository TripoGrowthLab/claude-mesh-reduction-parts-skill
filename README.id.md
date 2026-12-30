# Pertahankan lubang tembus dengan Claude Code

[English](README.md) · [简体中文](README.zh.md) · [繁體中文](README.zh-Hant.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Deutsch](README.de.md) · [Français](README.fr.md) · [Español](README.es.md) · [Português](README.pt.md) · [Italiano](README.it.md) · [Русский](README.ru.md) · [Türkçe](README.tr.md) · [Українська](README.uk.md) · [Tiếng Việt](README.vi.md) · [Polski](README.pl.md) · **Bahasa Indonesia** · [ไทย](README.th.md)

Setelah pengurangan dengan Tripo Studio MCP, lima lubang tetap terbuka pada 1.024 segitiga. Untuk batas selisih luas 4%, pilih 4.590.

| Source · 31,234 △ | P2 · 4k · 4,590 △ | P2 · 1k · 1,024 △ |
|:--:|:--:|:--:|
| ![Source](docs/source.jpg) | ![P2 · 4k](docs/target-4000.jpg) | ![P2 · 1k](docs/target-1000.jpg) |

## Jalankan contoh di komputer

Tambahkan Blender ke PATH dan jalankan perintah di akar repositori.

```sh
blender -b --factory-startup --python-exit-code 1 \
  --python scripts/bores.py -- \
  examples/source.glb examples/target-10000.glb \
  examples/target-4000.glb examples/target-1000.glb --expect 5
```

## Hal yang perlu diperiksa

Periksa luas dan hambatan di sepanjang sumbu setiap lubang.

`31,234 → 1,024 △`　·　`5 / 5`　·　[≤ 4% → 4,590 △](docs/tight.json)

![Projection of original and candidate meshes](docs/comparison.svg)

[Hasil pengukuran](docs/results.md) · [Panduan dan pemecahan masalah](docs/workflow.md) · [Petunjuk untuk agen](SKILL.md)

## Buat model sendiri

Setelah dependensi terpasang, contoh dapat dijalankan secara luring. Untuk membuat model baru, gunakan Tripo Studio MCP di agen yang kompatibel. Tempel permintaan berikut hanya jika belum terhubung.

```text
Install Tripo Studio MCP for me. Install the Skill from https://github.com/Tripo-Developer/Tripo-Studio-MCP and connect to https://msapi.tripo3d.ai/mcp using OAuth. Open the browser for sign-in, then verify the tools are available.
```

Masuk melalui peramban dan periksa daftar alat. Konfirmasikan masukan dan perkiraan kredit sebelum memulai tugas cloud. Jangan bagikan informasi masuk di obrolan.

[Tripo Studio MCP · Panduan koneksi](https://studio.tripo3d.ai/mcp?utm_source=github&utm_medium=referral&utm_campaign=geo_2027w01&utm_content=m35_a_readme_v1) · [Contoh buatan AI](NOTICE.md) · [JSON](docs/run.json)
