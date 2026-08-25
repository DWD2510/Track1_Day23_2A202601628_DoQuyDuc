# BÀI TẬP DAY 23: PRODUCT METRICS FRAMEWORK
## NORTH STAR METRIC, RETENTION & ENGAGEMENT, NATURE VS NURTURE, PRODUCT LOOP & TRACKING CONTRACT

---

### 👤 THÔNG TIN HỌC VIÊN & DỰ ÁN
* **Họ và tên:** **Đỗ Quý Đức**
* **Mã học viên (MHV):** **2A202601628**
* **Tên Repository:** `Track1_Day23_2A202601628_DoQuyDuc`
* **Dự án lựa chọn:** **SmartStudy AI** — Trợ lý AI phân rã kế hoạch học tập, bóc tách đề cương và quản lý tiến độ ôn thi theo tuần học dành cho sinh viên đại học theo học chế tín chỉ.

---

### 🔗 LIÊN KẾT BỘ TÀI LIỆU METRICS PACK

1. **📄 Bản Markdown Đầy đủ (Full Documentation):** [`METRICS_PACK.md`](./METRICS_PACK.md)
   * *Bao gồm toàn bộ 8 mục chi tiết (từ Mục 00 đến Mục 07) tuân thủ 100% chuẩn mực bài giảng Day 23.*
2. **🌐 Bản Trình bày Trực quan Dashboard (Interactive Visual Viewer):** [`index.html`](./index.html)
   * *Giao diện trực quan hiện đại (Vanilla HTML/CSS + Mermaid.js) tích hợp sơ đồ luồng dữ liệu, bảng kiểm tra 5 Gates và biểu đồ Product Loop.*
3. **🤖 Nhật ký Sử dụng AI (AI Support Log):** [`ai-support-log.md`](./ai-support-log.md)

---

### 📋 TỔNG HỢP CẤU TRÚC METRICS PACK (SMARTSTUDY AI)

| Mục | Nội dung trọng tâm | Kết luận & Quyết định then chốt |
| :-: | :--- | :--- |
| **00** | **Phạm vi Dự án** | • Persona: Nguyễn Hoàng Long (21t, sinh viên năm 3 học tín chỉ).<br/>• Core Job: Làm chủ bài vở theo tuần, không bị quá tải trước kỳ thi. |
| **01** | **Core Action Card** | • Core Action: **Học và hoàn thành một nhiệm vụ học tập vi mô (Micro-study task) theo lộ trình AI** ($\ge 10$p + quiz $\ge 70\%$).<br/>• Phân biệt dứt khoát với việc "mở app" hoặc "AI tạo tóm tắt".<br/>• **Gate 1: PASSED (5/5 tiêu chí)**. |
| **02** | **Nature & Cadence** | • Natural Trigger: Lịch học giảng đường & Hạn nộp bài tập hàng tuần.<br/>• Template Cadence: Chu kỳ **Hàng tuần (Weekly / 7-day Window)** ở cấp độ **Cá nhân Sinh viên**.<br/>• **Gate 2: PASSED (Tôn trọng Nature, không ép Daily)**. |
| **03** | **Metric System** | • **Activation:** Start: `syllabus_uploaded` $\rightarrow$ Event: `first_qualified_task_completed` trong **72 giờ**.<br/>• **North Star Metric (NSM):** **Weekly Qualified Completed Tasks (WQCT)** = *[Unit: Completed Task]* + *[Quality: $\ge 10$p & Quiz $\ge 70\%$]* + *[Frequency: Weekly]*.<br/>• **Leading Indicators:** TTFT ($< 24$h), Plan Customization Rate, Mid-week Progress.<br/>• **Counter-Metrics:** Instant Mark Rate ($< 30$s), Plan Abandonment Rate, AI Cost/Task.<br/>• **Gate 3: PASSED**. |
| **04** | **Retention (6 phần)** | • **Unit:** User (Sinh viên).<br/>• **Cohort Entry:** `course_created` + `first_task_completed` tại W0.<br/>• **Return Event:** `task_completed` đạt chuẩn.<br/>• **Window:** **Weekly Bracket Window (W1..W16)**.<br/>• **Threshold:** $\ge 2$ tasks/tuần.<br/>• **Segment:** Sinh viên chính quy đăng ký $\ge 3$ môn.<br/>• **Target Retention:** W1 (65%) $\rightarrow$ W4 (48%) $\rightarrow$ W16 (42% - Plateau vững chắc). |
| **05** | **Product Loop** | • **Loop Type:** **Progress & Investment Loop** (2 chu kỳ hoàn chỉnh).<br/>• **Reason to return:** Dữ liệu Knowledge Graph và flashcard đã tích lũy (không phụ thuộc vào notification).<br/>• **Metric Hypothesis:** "W4 Retention tăng từ 28% lên 45% và NSM tăng 35% trong 60 ngày nhờ dữ liệu tích lũy giúp AI tối ưu đề xuất tuần sau."<br/>• **Gate 4: PASSED**. |
| **06** | **Tracking & Contract** | • 7 sự kiện chuẩn `object_action` ánh xạ 100% về bộ chỉ số.<br/>• **Tiêu chí 1 (Completion Integrity):** Không bắn `task_completed` sớm, chỉ ghi nhận từ Backend khi đủ thời gian học và điểm quiz.<br/>• **Tiêu chí 2 (Idempotency):** Khóa `user_id_task_id` chống duplicate do F5/reload mạng lag.<br/>• **Gate 5: PASSED**. |
| **07** | **Revision & Rationale** | • Lý do đổi Core Action từ AI Output sang User Qualified Action.<br/>• Lý do đổi Cadence từ Daily sang Weekly Bracket Retention. |

---

### 💡 ĐIỀU TÔI MANG VỀ ÁP DỤNG CHO DỰ ÁN THẬT (KEY TAKEAWAYS)

1. **Tư duy "Nature trước, Nurture sau" là cốt lõi của Product Design:** 
   Không bao giờ được dùng push notification, gamification hay áp đặt các chỉ số vanity (như DAU, Daily Streak) để cố tình bóp méo hoặc "bịa ra" một nhịp quay lại không tồn tại trong đời thực của người dùng. Sản phẩm theo tuần phải đo theo tuần; tôn trọng nhịp sống tự nhiên của user mới tạo ra sự gắn kết bền vững.
2. **Phân biệt rạch ròi giữa AI Output và Core Value Event:** 
   Trong kỷ nguyên GenAI, việc AI sinh ra văn bản, tóm tắt PDF hay tạo kế hoạch chỉ là **Output của hệ thống** (đầu vào của người dùng). Giá trị chỉ thực sự xuất hiện khi người dùng **hành động dựa trên kết quả đó và hoàn thành mục tiêu trong đời thực** (đọc hiểu, làm bài tập, ra quyết định). Đo lường sản phẩm AI phải gắn liền với *Quality Gates* và *Completion Integrity*.
3. **Metric Definition Contract là vũ khí chống "Data Garbage":** 
   Một định nghĩa Retention hay Event tracking mập mờ sẽ khiến hai người nhìn vào dashboard ra hai kết luận trái ngược nhau. Mọi sự kiện đo lường phải được định nghĩa bằng Hợp đồng dữ liệu chặt chẽ (Idempotency, điều kiện loại trừ, thời điểm bắn chính xác từ Backend), đảm bảo dữ liệu luôn trung thực và phản ánh đúng sức khỏe sản phẩm.
