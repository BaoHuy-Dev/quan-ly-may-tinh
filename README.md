# Quản lý máy tính

Trang web quản lý máy tính văn phòng: xếp hạng cấu hình, người đang dùng từng máy, sổ bàn giao máy, bảng điểm và thống kê.

**Mở trang:** https://baohuy-dev.github.io/quan-ly-may-tinh/

## Dữ liệu

- Dữ liệu lưu trong trình duyệt (localStorage) của máy đang mở trang. Repo này chỉ chứa mã trang, không chứa dữ liệu.
- Lần đầu mở trang: bấm **Nạp dữ liệu** và chọn file sao lưu `.json`.
- Bấm **Sao lưu** định kỳ để tải file `.json` mới. Không commit file sao lưu vào repo (`.gitignore` đã chặn `*.json`, `*.xlsx`, `*.csv`).

## Cập nhật trang

Sửa `index.html`, commit rồi push lên nhánh `main`. GitHub Pages tự cập nhật sau khoảng 1 phút.
