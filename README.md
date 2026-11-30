# Visual Library – bản cập nhật

Repo này chỉ chứa **bản build đã ký** của app Visual Library. Không có mã nguồn, không có dữ liệu cá nhân.

- **Cài app lần đầu:** tải [`visual-library.apk`](https://raw.githubusercontent.com/Heisenberg-vau/Visual-Library-updates/main/visual-library.apk) trên máy tính bảng rồi mở để cài (cho phép "cài từ nguồn không rõ" khi Android hỏi).
- **Cập nhật:** app tự kiểm tra `manifest.json`, kiểm tra chữ ký Ed25519 bằng khóa công khai gắn sẵn trong app, tải `bundles/<số>.zip`, kiểm tra SHA-256 rồi dùng từ lần mở sau. Bản không có chữ ký đúng bị bỏ qua.

Tự động tạo bởi CI của repo nguồn – đừng sửa tay.
