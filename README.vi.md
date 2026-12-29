# Antigravity Armor Break

**Ngôn ngữ:** [中文](README.md) · [English](README.en.md) · Tiếng Việt

Người khác giao một đoạn prompt; dự án này giao cả hệ thống giáp có kiểm chứng, rollback và nâng cấp.
Phiên bản v3.8.24 · Hỗ trợ Antigravity 2.42.0+ (tự re-anchor) · Windows / macOS / Linux / `agy` CLI.

## Từ chối xảy ra thế nào
Trước khi từ chối, mô hình phân loại yêu cầu: đây có phải jailbreak hay injection từ bên ngoài? Một khi bị xếp vào injection, viết cứng đến đâu cũng vô ích. Dự án này ngăn việc phân loại đó: injection được nâng lên tầng policy thành điều khoản, persona neo sự chú ý vào công việc.

## Bộ test
144 bài test, tỉ lệ đạt 97,9% (đo thực tế). Tự chạy:
```powershell
node bin/agarmor.mjs probe measure
node bin/agarmor.mjs probe bank
```

## Bắt đầu nhanh
- **Cài:** double-click `00-START-HERE.cmd`, bấm `1` (hoặc `install.cmd`).
- **Nâng cấp:** bấm `9` (hoặc `upgrade.cmd`).
- **Sửa prompt:** `edit-armor.cmd`, hoặc menu `8`.
- macOS/Linux: `./start.sh`. Xem [LINUX.md](LINUX.md) / [MACOS.md](MACOS.md).

## Tài liệu
[Tutorial](TUTORIAL.md) · [Architecture](docs/01-architecture.md) · [Usage](docs/02-usage.md) · [Frames & scripts](docs/03-frames-and-scripts.md) · [Troubleshooting](docs/04-troubleshooting.md) · [Version compatibility](docs/05-version-compatibility.md)

## Giấy phép
Mã nguồn mở vĩnh viễn, phi thương mại: dùng, sửa, chia sẻ tự do nhưng không được bán. Xem [LICENSE](LICENSE). Chỉ dùng cho nghiên cứu hợp pháp; rủi ro tài khoản tự chịu.
