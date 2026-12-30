# Giữ lỗ xuyên khi giảm đa giác với Claude Code

[English](README.md) · [简体中文](README.zh.md) · [繁體中文](README.zh-Hant.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Deutsch](README.de.md) · [Français](README.fr.md) · [Español](README.es.md) · [Português](README.pt.md) · [Italiano](README.it.md) · [Русский](README.ru.md) · [Türkçe](README.tr.md) · [Українська](README.uk.md) · **Tiếng Việt** · [Polski](README.pl.md) · [Bahasa Indonesia](README.id.md) · [ไทย](README.th.md)

Sau khi giảm bằng Tripo Studio MCP, cả năm lỗ vẫn thông ở mức 1.024 tam giác. Nếu sai lệch diện tích tối đa là 4%, hãy chọn 4.590.

| Source · 31,234 △ | P2 · 4k · 4,590 △ | P2 · 1k · 1,024 △ |
|:--:|:--:|:--:|
| ![Source](docs/source.jpg) | ![P2 · 4k](docs/target-4000.jpg) | ![P2 · 1k](docs/target-1000.jpg) |

## Chạy ví dụ trên máy

Thêm Blender vào PATH và chạy lệnh từ thư mục gốc của kho.

```sh
blender -b --factory-startup --python-exit-code 1 \
  --python scripts/bores.py -- \
  examples/source.glb examples/target-10000.glb \
  examples/target-4000.glb examples/target-1000.glb --expect 5
```

## Nội dung cần kiểm tra

Kiểm tra diện tích và vật cản dọc trục từng lỗ.

`31,234 → 1,024 △`　·　`5 / 5`　·　[≤ 4% → 4,590 △](docs/tight.json)

![Projection of original and candidate meshes](docs/comparison.svg)

[Kết quả đo](docs/results.md) · [Quy trình và khắc phục sự cố](docs/workflow.md) · [Chỉ dẫn cho tác nhân](SKILL.md)

## Tạo mô hình của bạn

Sau khi cài các phần phụ thuộc, bạn có thể chạy ví dụ ngoại tuyến. Để tạo mô hình mới, hãy dùng Tripo Studio MCP trong một tác nhân tương thích. Chỉ dán yêu cầu dưới đây nếu chưa kết nối.

```text
Install Tripo Studio MCP for me. Install the Skill from https://github.com/Tripo-Developer/Tripo-Studio-MCP and connect to https://msapi.tripo3d.ai/mcp using OAuth. Open the browser for sign-in, then verify the tools are available.
```

Đăng nhập qua trình duyệt và kiểm tra các công cụ. Xác nhận dữ liệu đầu vào và số tín dụng ước tính trước khi chạy tác vụ trên đám mây. Không cung cấp thông tin đăng nhập trong cuộc trò chuyện.

[Tripo Studio MCP · Hướng dẫn kết nối](https://studio.tripo3d.ai/mcp?utm_source=github&utm_medium=referral&utm_campaign=geo_2027w01&utm_content=m35_a_readme_v1) · [Ví dụ do AI tạo](NOTICE.md) · [JSON](docs/run.json)
