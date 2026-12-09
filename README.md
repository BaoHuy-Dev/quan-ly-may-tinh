# Quản lý máy tính Song Anh

Trang web quản lý máy tính văn phòng: xếp hạng cấu hình, người đang dùng từng máy, sổ bàn giao máy, bảng điểm và thống kê.

**Mở trang:** https://baohuy-dev.github.io/quan-ly-may-tinh/

## Dữ liệu

- Dữ liệu lưu trong trình duyệt (localStorage) của máy đang mở trang. Repo này chỉ chứa mã trang, không chứa dữ liệu.
- Lần đầu mở trang: bấm **Nạp dữ liệu** và chọn file sao lưu `.json`.
- Bấm **Sao lưu** định kỳ để tải file `.json` mới. Không commit file sao lưu vào repo (`.gitignore` đã chặn `*.json`, `*.xlsx`, `*.csv`).

## Cho người khác xem

Người quản lý bấm **Xuất bản**: dữ liệu được mã hoá (AES-GCM, khoá sinh từ mật khẩu bằng PBKDF2) rồi ghi vào file `du-lieu-xem.enc` trong repo. Việc ghi cần một GitHub token loại fine-grained, chỉ có quyền Contents trên repo này. Người xem mở trang và nhập mật khẩu để xem, không sửa được. Tạo token: GitHub → Settings → Developer settings → Fine-grained tokens, chỉ chọn repo này, quyền Contents: Read and write.

## Cập nhật trang

Chạy `git pull` trước (mỗi lần Xuất bản tạo một commit trên GitHub), sửa `index.html`, commit rồi push lên nhánh `main`. GitHub Pages tự cập nhật sau khoảng 1 phút.
