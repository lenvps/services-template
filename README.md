# LenVPS services-template

Kho mẫu service công khai của [LenVPS](https://github.com/lenvps). Mỗi mẫu là một thư mục trong `templates/`. PR được merge thì mẫu được xuất bản lên LenVPS, và khách bấm một nút là có service chạy.

> Repo đang được dựng: các check tự động, giấy phép và hướng dẫn đóng góp sẽ được bổ sung sau.

## Cấu trúc một mẫu

```
templates/<slug>/
├── template.yaml   khai báo mẫu (bắt buộc)
├── README.md       hướng dẫn cho khách (bắt buộc)
└── Dockerfile      chỉ khi mẫu phải build; mã nằm ngay trong thư mục mẫu
```

## template.yaml

```yaml
slug: my-app                    # trùng tên thư mục
name: My App
author: your-github-login       # phải là người mở PR
description: Mô tả một dòng.
category: Công cụ
services:
  web:
    image: ghcr.io/org/app:1.2.3@sha256:…   # bắt buộc ghim digest
    port: 8080
    health_path: /healthz
    volumes:
      - { name: data, path: /data, size_gb: 1 }
    resources: { memory_mb: 256, cpu_millis: 250 }
    variables:
      LOG_LEVEL: info
      SESSION_SECRET: ${{ secret(32) }}     # sinh ngẫu nhiên cho từng khách
```

| Trường | Luật |
| --- | --- |
| `slug` | Chữ thường a-z, số, dấu gạch; 2 tới 31 ký tự; không bắt đầu bằng `lenvps` |
| `name`, `category` | Một dòng, tối đa 64 ký tự |
| `description` | Một dòng, tối đa 500 ký tự |
| `author` | Tài khoản GitHub của tác giả |
| `services.<tên>` | Đúng một nguồn: `image` ghim digest, hoặc `build: { dockerfile: … }` |
| `port` | Bắt buộc, trừ service `worker: true` (không nhận request) |
| `volumes` | Tối đa 5; `size_gb` từ 1 tới 100; không gắn vào thư mục hệ thống như `/etc`, `/proc` |
| `resources` | Bắt buộc: `memory_mb` từ 64 tới 16384, `cpu_millis` từ 50 tới 8000 |
| `variables` | `KEY: giá trị` hoặc `{ description, default, required }`; tối đa 100 biến |

Giá trị biến nhận hai loại biểu thức:

- `${{ secret(n) }}`: n byte ngẫu nhiên (16 tới 64), sinh riêng khi khách tạo service.
- `${{ <service>.<KEY> }}`: biến của một service khác **trong cùng mẫu**.

Biến có tên như `PASSWORD`, `SECRET`, `TOKEN`, `KEY` phải dùng biểu thức, không ghi thẳng giá trị.

Giới hạn khác: `template.yaml` tối đa 64 KiB, không dùng anchor, alias hay tag YAML lạ; mỗi thư mục mẫu tối đa 50 file và 2 MiB.

## Từ PR tới xuất bản

1. Mở PR thêm hoặc sửa đúng một thư mục mẫu (tối đa 10 thư mục mỗi PR).
2. Các check: cấu trúc (`lint`), tác giả (`lenvps/author`), quét lỗ hổng image (`lenvps/scan`), chạy thử trên máy sandbox (`lenvps/sandbox`). Người đóng góp lần đầu: `scan` và `sandbox` chỉ chạy sau khi nhóm duyệt gắn nhãn `ok-to-test`.
3. Nhóm duyệt đọc kỹ image, lệnh chạy, biến, cổng rồi approve và merge.
4. Mẫu được xuất bản thành một phiên bản mới, gắn với commit. Service đang chạy của khách không tự lên phiên bản mới.
