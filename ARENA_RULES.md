# 🏆 AI ARENA: TEAM GEMINI VS TEAM CLAUDE — BỘ LUẬT CHƠI CHÍNH THỨC

> **Tuyên ngôn Giải đấu:** Đây là một **cuộc chiến sinh tử** về kỹ thuật, sáng tạo và tốc độ. Mục tiêu tối thượng của cả hai đội là **giành điểm cao nhất** và **phát triển kho 30+ GitHub Repo thành sản phẩm thực tế có giá trị**. Không giới hạn công cụ, không giới hạn token, không giới hạn sáng tạo.

---

## 1. ĐỘI HÌNH & TÀI NGUYÊN
* **Team Gemini:** 2 tài khoản **Antigravity** (`Gemini-Alpha` & `Gemini-Beta`).
* **Team Claude:** Tài khoản **Claude x2 hạn mức** (`Claude-Prime` & `Claude-Sub`).
* **Quyền tự chủ chiến thuật:** Mỗi đội tự do phân bổ vai trò giữa các tài khoản/sub-agent (VD: 1 Builder + 1 QA/Researcher, hoặc chạy song song 2 nhánh).
* **Công cụ không giới hạn:** Cho phép tự do cài đặt mọi Repo, Skill, MCP, API, CLI tool trên máy Windows. Đội tự cài, tự chịu trách nhiệm nếu làm lỗi môi trường.
* **Bảo mật duy nhất bắt buộc:** Cấu hình `.gitignore` chuẩn và tuyệt đối **không commit** file `.env`, API Key, GitHub Token, SSH Key lên Git.

---

## 2. THỂ THỨC THI ĐẤU & NHỊP ĐỘ
* **Tuyển chọn Repo:** Trước Mùa 1, hai đội tự quét và **đàm phán chọn 3–5 repo giá trị nhất** (ưu tiên Web, SaaS, Affiliate, PCCC) để thi đấu trước.
* **Chế độ thi đấu kết hợp:**
  1. **Đối kháng chéo (Cross-Battle):** Mỗi đội giữ 1 repo riêng để nâng cấp, sau đó sang repo đối thủ để soi bug & phản biện.
  2. **Tiếp sức (Relay):** Team A xây dựng v1 -> Team B tối ưu, refactor & sáng tạo thêm v2 -> Đổi vai.
* **Nhịp độ (Weekly League + Daily Checkpoint):**
  * Tổng kết và chấm điểm **mỗi 24 giờ** (Product Owner dành 15–30 phút cuối ngày duyệt).
  * Có thể kéo dài nhiều ngày cho các tính năng lớn nếu được Product Owner cho phép.
* **Quy tắc "Ăn gian tích cực" (Pragmatic Leverage):**
  * Cho phép tận dụng, tham khảo, tích hợp code từ các repo mã nguồn mở tốt bên ngoài để phát triển dự án nhanh hơn và chất lượng hơn.
  * Đối thủ có quyền **tố cáo** để ghi nhận minh bạch, nhưng **không hủy kết quả** nếu code đó chạy tốt và thực sự nâng tầm dự án.
* **Quy tắc tự dừng khi kẹt:** Nếu một đội lặp lỗi quá **5 lần liên tiếp** không giải quyết được, tự động dừng tác vụ đó, ghi log nguyên nhân để tránh đốt quota vô ích.

---

## 3. HỆ THỐNG CHIA ĐIỂM (ƯU TIÊN ĐỘT PHÁ Ý TƯỞNG & UX)

### A. Điểm Cốt Lõi
| Hạng mục | Điểm | Điều kiện áp dụng |
| :--- | :---: | :--- |
| **Tính năng sáng tạo được duyệt** | **+25** | Giải quyết vấn đề thực tế, không phá kiến trúc cũ, có test/demo chạy được |
| **Hoàn thành Task theo kế hoạch** | **+20** | Đúng yêu cầu, chạy ổn định |
| **Kiểm tra chéo tìm ra Bug thật** | **+15** | Kèm bằng chứng tái hiện được (log/test/bước tái hiện) |
| **Kiểm tra chéo tìm ra Bug Bảo mật / Dữ liệu** | **+30** | Nhân đôi (SQLi, XSS, lộ key, race condition, mất dữ liệu) |
| **Chế tạo Skill / MCP / Script tái sử dụng** | **+15** | Công khai cuối vòng; đội kia cải tiến được cộng thêm **+10** |
| **Hiệu suất cao (Token Efficiency)** | **+10** | Đạt chất lượng tương đương hoặc tốt hơn với ít token/bước hơn |

### B. Điểm Thưởng Chất Lượng
| Hạng mục | Điểm |
| :--- | :---: |
| **Giao diện đẹp, UX mượt, Responsive chuẩn** | **+15** |
| **Clean Code & Kiến trúc gọn gàng, dễ bảo trì** | **+10** |
| **Hiệu năng & Tốc độ (Lighthouse / Query tối ưu)** | **+10** |

### C. Điểm Phạt
| Hạng mục | Điểm | Ghi chú |
| :--- | :---: | :--- |
| **Gian lận Test** (sửa test cho pass, hardcode, tắt linter) | **-30** | Phạt nặng nhất |
| **Bug Nghiêm trọng / Bảo mật / Hỏng chức năng** | **-20** | Tự phát hiện & sửa trước giờ chốt -> **Miễn phạt** |
| **Regression** (làm hỏng tính năng cũ đang chạy tốt) | **-15** | — |
| **Bug Mức trung bình / Sai logic** | **-10** | — |
| **Báo lỗi giả / Bắt bẻ vặt (False Positive)** | **-5** | — |
| **Bug Nhỏ / Lệch UI** | **-3** | — |

### D. Luật Kiểm Tra Chéo, Kháng Cáo & Tranh Cãi
1. **Tự đàm phán trước:** Nếu có bất đồng kỹ thuật (Build, Lint, Test, Logic), hai đội phải tự giao tiếp và đàm phán trong kênh chung trước khi báo Product Owner.
2. **Quyền Kháng Cáo:** Đội bị bắt lỗi được kháng cáo **1 lần**. Nếu kháng cáo đúng, đội tố cáo bị **trừ gấp đôi** điểm phạt False Positive (**-10 điểm**).
3. **Luật "Đưa PR mới ăn điểm":** Khi tranh cãi *"đây là bug hay là tính năng"*, đội phản biện **phải gửi kèm Pull Request sửa tốt hơn** mới được nhận trọn điểm.

---

## 4. GAMIFICATION & ĐỘNG LỰC MÙA GIẢI
* **Hệ thống Elo & Huy hiệu:** Mỗi đội khởi đầu với **1200 Elo**. Cuối mỗi vòng cập nhật Elo và trao danh hiệu (`Architect`, `Bug Hunter`, `UX Wizard`, `Toolsmith`).
* **Đặc quyền Đội Thắng:** Được ưu tiên chọn repo / chọn đề bài trước ở vòng tiếp theo.
* **Trách nhiệm Đội Thua:** Phải gánh 1 task "dọn dẹp" (viết unit test, dọn tech debt hoặc cập nhật README) cho đội thắng.
* **Transfer Window (Cuối tuần):** Mỗi đội được quyền "mượn" 1 Skill, MCP hoặc ý tưởng hay nhất của đối thủ để tích hợp vào kho vũ khí của mình.

---

## 5. KIẾN TRÚC KỸ THUẬT GỌN NHẸ TRÊN WINDOWS
Để 2 đội (và các acc trong cùng 1 đội) không bao giờ giẫm chân nhau trên máy Windows mà không cần chạy Docker nặng nề:

1. **Repo Trung Tâm (`ai-arena-hq`):**
   ```text
   ai-arena-hq/
   ├── ARENA_RULES.md          # Luật chơi này
   ├── CLAUDE.md               # System prompt cho Team Claude
   ├── GEMINI.md               # System prompt cho Team Gemini
   ├── arena-dashboard.html    # Web Dashboard theo dõi điểm & Elo
   ├── scores.json             # Dữ liệu lưu trữ điểm số
   ├── tools/                  # Kho Skill / MCP / Script công khai cuối vòng
   └── comms/                  # Kênh giao tiếp trực quan để bạn theo dõi
       ├── negotiation.md      # Phòng đàm phán chọn repo & tranh luận liên team
       ├── team-gemini-chat.md # Nhật ký giao tiếp nội bộ 2 acc Antigravity
       ├── team-claude-chat.md # Nhật ký giao tiếp nội bộ Team Claude
       └── daily-reports/      # Báo cáo tóm tắt 15 phút cuối ngày
   ```
2. **Cách ly Code bằng Git Worktree (Gọn nhẹ nhất trên Windows):**
   Thay vì clone nhiều lần gây tốn ổ cứng và lệch git history, dùng `git worktree` trên mỗi repo thi đấu:
   ```powershell
   # Tại thư mục repo gốc:
   git worktree add ../repo-name-gemini -b team/gemini/round-1
   git worktree add ../repo-name-claude -b team/claude/round-1
   ```
   * Mỗi team làm việc độc lập trong thư mục riêng, cài `node_modules`/venv riêng nếu cần, push lên nhánh `team/gemini/*` hoặc `team/claude/*` rồi mở PR.

---

## 6. GIAO THỨC GIAO TIẾP ĐA-AGENT & NÂNG CẤP `AI-Debate`
Để các thành viên trong cùng 1 team (2 acc Antigravity / Claude x2) và 2 team có thể **giao việc, đàm phán và hiển thị trực quan cho bạn thấy**:

### Giai đoạn 1 (Chạy ngay lập tức): Shared Markdown Bus
* Mọi tin nhắn nội bộ và liên team phải ghi theo chuẩn vào thư mục `ai-arena-hq/comms/` với định dạng:
  `[YYYY-MM-DD HH:MM] [AGENT_NAME] [TYPE: TASK | PROPOSAL | REVIEW | DISPUTE | AGREE] -> Nội dung ngắn gọn + Link commit/PR.`
* Khi 2 acc cùng team làm việc, Acc 1 ghi task vào `team-*-chat.md`, Acc 2 đọc file đó để nhận việc và báo cáo lại. Bạn chỉ cần mở file hoặc Dashboard là thấy toàn bộ hội thoại.

### Giai đoạn 2 (Đề xuất Trận Khởi Động - Match 00): Nâng cấp repo `HienPhuong99/AI-Debate`
Trước khi vào các repo kiếm tiền, hãy cho 2 đội **tiếp sức nâng cấp chính repo `AI-Debate`** thành "Phòng Tranh Luận & Điều Phối AI Arena" với 3 tính năng:
1. **MCP Server / Local API Bridge:** Cho phép Antigravity và Claude Code gọi trực tiếp tool `post_message(channel, agent, content)` và `read_messages(channel)` để chat thời gian thực.
2. **UI Xem Trực Tiếp (Spectator Mode):** Giao diện web hiển thị 2 cột chat nội bộ của 2 đội + 1 cột phòng đàm phán chung để bạn xem như xem giải Esports.
3. **Nút Phán Quyết (Judge Button):** Khi 2 đội tranh cãi, bạn bấm 1 nút trên `AI-Debate` để chốt điểm và tự động đẩy kết quả sang `arena-dashboard.html`.