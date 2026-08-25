# AI SUPPORT LOG — NHẬT KÝ SỬ DỤNG AI
**Học viên:** Đỗ Quý Đức  
**Mã học viên:** 2A202601628  
**Dự án:** SmartStudy AI — Trợ lý Phân rã Kế hoạch & Đồng hành Học tập cho Sinh viên Đại học  
**Ngày thực hiện:** 25/08/2026  

---

### 1. AI đã giúp tôi ở đâu?
* **Brainstorming & Khảo sát Persona:** AI hỗ trợ liệt kê nhanh các bối cảnh đời thực và "nỗi đau" (pain points) điển hình của sinh viên đại học học chế tín chỉ (áp lực deadline rải rác từ LMS, Zalo, Drive; thói quen 'nước đến chân mới nhảy' và tình trạng quá tải trước kỳ thi).
* **Đề xuất danh mục tên sự kiện (Event Naming):** AI gợi ý cấu trúc tên sự kiện chuẩn theo quy ước `object_action` (ví dụ: `syllabus_processed`, `plan_committed`, `task_completed`, `quiz_feedback_submitted`).
* **Soạn thảo khung tiêu chí nghiệm thu (Acceptance Criteria Template):** AI hỗ trợ tạo cấu trúc mẫu cho Metric Definition Contract (các điều kiện Idempotency và chặn ghi nhận sớm trên backend).

---

### 2. AI sai, hời hợt hoặc đề xuất metric sai nature ở đâu?
* **Đề xuất Core Action bề nổi & Thao tác UI:** Ban đầu khi được hỏi về core action của app học tập AI, AI đã đề xuất các hành vi như *"Số lượt hỏi đáp với Chatbot AI"* hoặc *"Số lượng tài liệu PDF được AI tóm tắt thành công"*. Đây là lỗi kinh điển: nhầm lẫn giữa **Output của hệ thống AI** với **Hành vi sinh viên nhận giá trị thực**. Người dùng có thể nhận 10 bản tóm tắt nhưng không hề đọc thì giá trị học tập bằng 0.
* **Áp đặt nhịp đo Daily (DAU/D1/D7 Retention) sai lệch bản chất tự nhiên:** AI mặc định đề xuất đo lường *DAU (Daily Active Users)* và *D1/D7/D30 Retention*, đồng thời gợi ý cơ chế *Daily Streak + Push Notification hàng ngày* giống Duolingo. Đề xuất này vi phạm nghiêm trọng nguyên lý **"Nature trước, Nurture sau"**: Sinh viên đại học sinh hoạt và học tập theo **chu kỳ tuần học tín chỉ (Weekly Academic Rhythm)** chứ không học đều đặn 7 ngày/tuần. Việc ép nhịp Daily bằng notification spam sẽ làm phiền sinh viên và tạo ra các phiên đăng nhập ảo.
* **North Star Metric thiếu Quality Threshold:** AI gợi ý NSM là *"Tổng số task được bấm hoàn thành"*. Chỉ số này cực kỳ dễ bị game hóa (sinh viên bấm tick hàng loạt trong 5 giây để làm đẹp to-do list mà không hề học).

---

### 3. Tôi đã tự sửa hoặc quyết định lại điều gì?
* **Tự định nghĩa lại Core Action gắn chặt với Quality Gate:** Quyết định chọn Core Action là **"Học và hoàn thành một nhiệm vụ học tập vi mô theo lộ trình AI phân rã"** với điều kiện kiểm tra nghiêm ngặt: thời gian học thực tế $\ge 10$ phút VÀ vượt qua câu hỏi kiểm tra độ hiểu $\ge 70\%$.
* **Chuyển toàn bộ hệ thống Retention sang Weekly Bracket Retention (W1..W16):** Khớp chính xác với chu kỳ 16 tuần của một học kỳ đại học; ngưỡng quay lại được ấn định là $\ge 2$ qualified tasks/tuần.
* **Thiết lập North Star Metric chuẩn 3 thành phần:** Chốt NSM là **Weekly Qualified Completed Tasks (WQCT)** = *[Unit of Value: Completed Task]* + *[Quality Threshold: Duration $\ge 10$p & Quiz $\ge 70\%$]* + *[Frequency: Weekly aggregation]*.
* **Bổ sung 3 Counter-metrics bảo vệ trải nghiệm & kinh tế:** Thêm *Instant Mark Rate ($< 30$s)*, *Plan Abandonment Rate*, và *AI Token Cost per Task* để ngăn chặn rủi ro gian lận và rủi ro tài chính khi scale.
* **Xây dựng Product Loop dựa trên Investment (Knowledge Graph):** Thiết kế Reason to Return hoàn toàn dựa trên dữ liệu tích lũy và cá nhân hóa lộ trình, đảm bảo kể cả khi tắt toàn bộ notification, sinh viên vẫn chủ động quay lại sử dụng hệ thống.
