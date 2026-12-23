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
