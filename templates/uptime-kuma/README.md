# Uptime Kuma

Công cụ tự host để theo dõi website, API, cổng TCP, DNS… và báo ngay khi dịch vụ ngừng qua email, Telegram, Slack, Discord và hơn 90 kênh khác. Mã nguồn: [louislam/uptime-kuma](https://github.com/louislam/uptime-kuma), giấy phép MIT.

## Mẫu này tạo gì

| | |
| --- | --- |
| Service | `uptime-kuma` |
| Image | `louislam/uptime-kuma:2.5.13-slim`, ghim digest |
| Cổng | 3001 (HTTP và WebSocket) |
| Volume | `data` gắn tại `/app/data`, 2 GB: cơ sở dữ liệu và cấu hình |
| Tài nguyên mặc định | 512 MB RAM, 0,5 CPU |

Bản `slim` không kèm MariaDB và Chromium nên nhẹ hơn. Vì không có Chromium, loại kiểm tra "Browser Engine" không dùng được; mọi loại kiểm tra khác vẫn đủ.

## Làm ngay sau khi tạo

1. **Mở tên miền của service và tạo tài khoản quản trị ngay.** Ai mở trang trước sẽ tạo được tài khoản quản trị, nên đừng để trang ở màn hình cài đặt ban đầu.
2. Khi được hỏi chọn cơ sở dữ liệu, chọn **SQLite**.
3. Vào **Settings → Reverse Proxy**, đặt **Trust Proxy** là **Yes** để Uptime Kuma thấy đúng IP người truy cập phía sau proxy của LenVPS.
4. Vào **Settings → Security** để bật xác thực hai lớp (2FA).

## Biến

| Biến | Ý nghĩa | Mặc định |
| --- | --- | --- |
| `TZ` | Múi giờ dùng trong giao diện và thông báo | `Asia/Ho_Chi_Minh` |

## Dữ liệu

Mọi dữ liệu (lịch sử kiểm tra, cấu hình, tài khoản) nằm trong volume `data`. Xoá volume là mất toàn bộ. Muốn giữ lịch sử ngắn hơn để tiết kiệm dung lượng, chỉnh ở **Settings → Monitor History**.

## Cập nhật

Khi mẫu có phiên bản mới (image mới), LenVPS báo "có bản mới" và bạn tự bấm cập nhật; service không tự nâng phiên bản.
