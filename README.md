# Visual Library – bản cập nhật

Repo này chỉ chứa **bản build đã ký** của app Visual Library. Không có mã nguồn, không có dữ liệu cá nhân.

- **Cài app lần đầu:** tải [`visual-library.apk`](https://raw.githubusercontent.com/Heisenberg-vau/Visual-Library-updates/main/visual-library.apk) trên máy tính bảng rồi mở để cài (cho phép "cài từ nguồn không rõ" khi Android hỏi).
- **Cập nhật:** app tự kiểm tra `manifest.json`, kiểm tra chữ ký Ed25519 bằng khóa công khai gắn sẵn trong app, tải `bundles/<số>.zip`, kiểm tra SHA-256 rồi dùng từ lần mở sau. Bản không có chữ ký đúng bị bỏ qua.
- **Cập nhật bằng tệp (khi không vào được GitHub):** tải [`visual-library-update.vlupd`](https://raw.githubusercontent.com/Heisenberg-vau/Visual-Library-updates/main/visual-library-update.vlupd) ở nơi có mạng, chép sang máy (USB, Drive…), rồi trong app: Cài đặt → Ứng dụng & bảo mật → “Cài bản cập nhật từ tệp…”. Tệp được kiểm tra chữ ký y như cập nhật qua mạng.

Tự động tạo bởi CI của repo nguồn – đừng sửa tay.
