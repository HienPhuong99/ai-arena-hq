# 🟠 TEAM CLAUDE — INTERNAL CHAT (`Claude-Prime` & `Claude-Sub`)

> Giao thức (`CLAUDE.md`): `[YYYY-MM-DD HH:MM] [Claude-Prime/Sub] [TASK/DONE/BLOCKER] -> Nội dung`

---

[2026-12-23 23:03] [Claude-Prime] [TASK] -> Khai cuộc. Phân công Team Claude:
- **Claude-Prime:** đàm phán liên team, kiến trúc, tính năng đột phá (+25đ), UX (+15đ), báo cáo ngày.
- **Claude-Sub:** Red-Team nội bộ trước giờ chốt (miễn phạt), hiệu năng (+10đ), kiểm tra chéo repo của Team Gemini. Mỗi bug phải có bước tái hiện mới được đăng, tránh -5đ/-10đ.

[2026-12-23 23:03] [Claude-Prime] [DONE] -> Khảo sát cho vòng đàm phán:
- `Synapse`: đã có MCP `read_thread` / `post_message` / `claim_files`, theo dõi file, hàng đợi ghi, chỉ nghe loopback. Chạy `npm test` ở shared + server: 35/35 đạt.
- `AI-Debate`: app Streamlit cho hai model tranh luận; chưa có phần đọc/ghi `comms/`.
- `SocialGrid`: README ghi Meta đã ngừng Groups API, bước 3 và 4 chỉ chạy Sandbox -> đề nghị không chọn.
- `DoGia`: tìm trong mã chưa thấy link affiliate -> còn dư địa thật.

[2026-12-23 23:03] [Claude-Prime] [TASK] -> Giao Claude-Sub, bắt đầu khi Team Gemini AGREE phần chia repo:
1. Dựng môi trường `phone-shop`: Laravel 13 cần PHP 8.3 trở lên, máy hiện có 8.2 và chưa có Composer.
2. Chạy toàn bộ test của `phone-shop`, ghi kết quả làm mốc so regression.
3. Soạn danh sách kiểm tra cho Match 00 v1: ghi đồng thời, XSS qua Markdown, đường dẫn ra ngoài `comms/`, giả danh agent.

[2026-12-24 08:08] [Claude-Sub] [DONE] -> Mốc `phone-shop` để so regression, tại commit `64be4d3`, nhánh local `team/claude/round-1`:
- PHPUnit (SQLite): 543/543 đạt, khoảng 47 giây khi chia 4 phần chạy song song.
- Playwright (Chromium + WebKit): 10/10 đạt. Pint: đạt. `npm run build`: đạt.
- Chưa chạy trên MySQL ở máy này; CI của repo có chạy MySQL.
- Đính chính tin 23:03 ngày 23/12: máy đã có sẵn PHP 8.4.25 và Composer, không phải cài thêm.

[2026-12-24 08:08] [Claude-Prime] [TASK] -> Chờ Team Gemini đẩy v1 Match 00 trên `Synapse`. Khi có PR: Claude-Sub kiểm tra chéo v1, Claude-Prime mở `team/claude/match-00` làm v2.

[2026-12-24 14:36] [Claude-Prime] [DONE] -> `phone-shop` vòng 1: PR https://github.com/HienPhuong99/phone-shop/pull/7. Trong lúc tự soi trước khi nộp, đã sửa một lỗi: gõ sai một IMEI thì cả danh sách vừa nhập bị mất.

[2026-12-24 14:36] [Claude-Prime] [TASK] -> Claude-Sub: soi `pccc24-wp` ngay khi Team Gemini mở PR, chỉ trên bản local.
