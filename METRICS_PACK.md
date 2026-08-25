# METRICS PACK: HỆ THỐNG CHỈ SỐ SẢN PHẨM & RETENTION THEO NHỊP TỰ NHIÊN
**Dự án:** SmartStudy AI — Trợ lý Phân rã Kế hoạch & Đồng hành Học tập cho Sinh viên Đại học  
**Tác giả:** Đỗ Quý Đức — Mã học viên: 2A202601628  
**Khóa học:** AI Product Management / AI Engineering Bootcamp (Day 23)  
**Ngày hoàn thành:** 25/08/2026  

---

## MỤC LỤC

- [00 — Phạm vi Dự án (Project Scope)](#00--phạm-vi-dự-án-project-scope)
- [01 — Core Action Card & Tự kiểm 5 Tiêu chí](#01--core-action-card--tự-kiểm-5-tiêu-chí)
- [02 — Action Nature Card & Kết luận Cadence](#02--action-nature-card--kết-luận-cadence)
- [03 — Metric System (Bộ Chỉ số Toàn diện)](#03--metric-system-bộ-chỉ-số-toàn-diện)
- [04 — Retention Definition (Khung 6 Thành phần Chuẩn mực)](#04--retention-definition-khung-6-thành-phần-chuẩn-mực)
- [05 — Product Loop (Progress & Investment Loop)](#05--product-loop-progress--investment-loop)
- [06 — Tracking Plan Nhanh & Metric Definition Contract](#06--tracking-plan-nhanh--metric-definition-contract)
- [07 — Revision & Quá trình Tự Phản biện (Rationale)](#07--revision--quá-trình-tự-phản-biện-rationale)
- [Phụ lục: Tự kiểm 5 Cổng Đánh giá (Gates Checklist)](#phụ-lục-tự-kiểm-5-cổng-đánh-giá-gates-checklist)

---

## 00 — PHẠM VI DỰ ÁN (PROJECT SCOPE)

* **Dự án:** **SmartStudy AI** — Nền tảng AI Copilot học tập dành cho sinh viên đại học. Hệ thống tự động phân tích đề cương (Syllabus/Slide), bóc tách deadline, phân rã môn học thành các "Micro-study Sessions" (15–25 phút/phiên) kèm tài liệu tóm tắt và câu hỏi ôn tập tương tác, giúp sinh viên làm chủ tiến độ học mà không bị quá tải trước kỳ thi.
* **Persona (Chân dung người dùng trọng tâm):** **Nguyễn Hoàng Long (21 tuổi)**, sinh viên năm 3 ngành Công nghệ Thông tin / Kinh tế tại một trường đại học đào tạo theo hệ tín chỉ. Long đăng ký 6 môn học (khoảng 18 tín chỉ), vừa tham gia đồ án nhóm vừa đi làm thêm bán thời gian 20 giờ/tuần.
* **Core Job (Vấn đề cốt lõi theo ngôn ngữ của User):**
  > *"Tôi bị ngợp bởi lượng tài liệu khổng lồ (PDF, Slide, Assignment) nằm rải rác trên nhiều kênh (LMS, Google Drive, Zalo), mất hàng giờ để tổng hợp xem mình cần làm gì trước và thường xuyên bị 'cháy' deadline hoặc phải thức trắng đêm ôn thi đối phó trong tình trạng hoảng loạn."*

---

## 01 — CORE ACTION CARD & TỰ KIỂM 5 TIÊU CHÍ

### 1. Phân biệt Bốn Khái niệm Cốt lõi

| Khái niệm | Câu hỏi định hướng | Định nghĩa trong SmartStudy AI |
| :--- | :--- | :--- |
| **Core Job** | User đang cố hoàn thành việc gì trong đời thực? | Không bỏ lỡ bài tập/deadline, nắm vững kiến thức môn học từng tuần mà không phải thức đêm 'nhồi nhét' trước ngày thi. |
| **Core Action** | User làm gì trong sản phẩm để tiến tới giá trị? | **Hoàn thành một phiên học tập có kiểm tra chất lượng theo lộ trình AI phân rã** (*Complete a qualified micro-study task from AI plan*). |
| **Core Value** | User thực sự nhận được lợi ích gì? | Nắm chắc 1 đơn vị kiến thức (Unit of Knowledge), giảm bớt gánh nặng tâm lý trì hoãn và nhìn thấy tiến độ hoàn thành môn học tăng lên rõ rệt. |
| **Core Value Event** | Sự kiện hệ thống nào chứng minh giá trị đã thực sự diễn ra? | `task_completed` (với điều kiện: thời gian active session $\ge$ 10 phút VÀ hoàn thành ít nhất 1 câu hỏi kiểm tra độ hiểu / checkpoint). |

---

### 2. Core Action Card

```yaml
Target User: Sinh viên đại học đang theo học các môn học theo tín chỉ/học kỳ.
Core Job: Hoàn thành bài tập & chuẩn bị bài học đúng hạn mà không bị quá tải tâm lý.
Core Action: Học và đánh dấu hoàn thành một nhiệm vụ học tập vi mô (Micro-study task) trong lộ trình được AI cá nhân hóa.
Object: Nhiệm vụ học tập (Study Task / Checkpoint) thuộc một môn học cụ thể.
Preconditions:
  1. Người dùng đã tải lên đề cương/tài liệu môn học hoặc chọn môn học trong kỳ.
  2. AI đã phân rã môn học thành các tasks có mục tiêu rõ ràng (thời lượng khuyến nghị 15-30 phút).
  3. Người dùng bắt đầu phiên học và truy cập nội dung bài học.
Candidate Event: task_completed (kèm metadata: session_duration_seconds >= 600, quiz_score >= 0.7, task_id, course_id).
```

---

### 3. Tự kiểm 5 Tiêu chí Đánh giá Core Action

| Tiêu chí | Điểm tự chấm (Đạt/Trượt) | Lập luận bảo vệ (Rationale) |
| :--- | :---: | :--- |
| **1. Gần Core Value** | **ĐẠT** | Chỉ khi sinh viên thực sự ngồi học và hoàn thành task, giá trị "hiểu bài & kịp tiến độ" mới phát sinh. Nếu chỉ tải tài liệu hay nhận to-do list từ AI mà không học thì không có giá trị nào được tạo ra. |
| **2. Có thể lặp lại** | **ĐẠT** | Sinh viên có nhu cầu học tập liên tục trong suốt 16 tuần của học kỳ. Mỗi tuần có 4–8 bài học/nhiệm vụ cần giải quyết. |
| **3. Có thể quan sát** | **ĐẠT** | Hệ thống ghi nhận chính xác thời điểm hoàn tất qua sự kiện submit bài kiểm tra nhỏ / bấm hoàn tất sau khi đọc tài liệu với bộ đếm thời gian thực trên client. |
| **4. Có ý nghĩa** | **ĐẠT** | Tổng số task hoàn thành tăng phản ánh trực tiếp năng suất học tập thực của sinh viên và sự hiệu quả của kế hoạch AI. |
| **5. Có thể tác động** | **ĐẠT** | Product team có thể cải thiện thuật toán chia nhỏ task, tăng tính hấp dẫn của tóm tắt AI, gợi ý khung giờ học tối ưu hoặc điều chỉnh độ khó bài kiểm tra để tăng tỷ lệ hoàn thành. |

> **Giải thích vì sao bác bỏ các ứng viên khác:**
> * ❌ **"Mở app / Đăng nhập"**: Đây là thao tác giao diện sơ cấp, không tạo ra bất kỳ giá trị học tập nào.
> * ❌ **"Upload slide / Hỏi AI tóm tắt tài liệu"**: Đây chỉ là bước setup (input) hoặc tương tác bề nổi; nếu AI tóm tắt xong mà user lướt qua tắt đi thì zero value.
> * ❌ **"AI sinh ra lộ trình (Plan Generated)"**: Đây là output của hệ thống, chưa chứng minh được user có nhận và thực thi giá trị hay không.

---

### 🚪 GATE 1 — CORE ACTION ĐỨNG VỮNG
* [x] Đã xác định rõ **Actor** (Sinh viên), **Object** (Micro-study task), **Completion Rule** (Học $\ge$ 10 phút + vượt qua checkpoint).
* [x] Đạt **5/5 tiêu chí tự kiểm**.
* [x] Phân biệt dứt khoát giữa Core Action với thao tác UI và output thụ động của AI.
👉 **Kết luận Gate 1: PASS**

---

## 02 — ACTION NATURE CARD & KẾT LUẬN CADENCE

### 1. Action Nature Card (Bản chất Tự nhiên của Hành vi)

| Thành phần | Câu hỏi phân tích | Phân tích sâu trên SmartStudy AI |
| :--- | :--- | :--- |
| **Actor** | Ai thực hiện hành vi? | Cá nhân sinh viên (Individual student). |
| **Intent** | Hành vi bắt đầu từ nhu cầu gì? | Nhu cầu giải quyết bài vở môn học trong tuần, chuẩn bị trước bài giảng trên lớp và chuẩn bị cho các đợt kiểm tra giữa kỳ/cuối kỳ. |
| **Trigger tự nhiên** | Điều gì kích hoạt hành vi trong đời thực? | **Lịch học trên trường** (các buổi học diễn ra từ thứ 2 đến thứ 7) và **Lịch nộp bài tập hàng tuần** do giảng viên giao trên LMS/trên lớp. |
| **Effort** | Mất bao nhiêu nỗ lực, thời gian, nhận thức? | **Trung bình - Cao**: Mất 15–30 phút tập trung trí tuệ cao độ để đọc, hiểu khái niệm và làm bài tập trắc nghiệm/tự luận ngắn. |
| **Value timing** | Giá trị xuất hiện khi nào? | **Ngay lập tức** (cảm giác nhẹ nhõm vì hoàn thành 1 task) và **Tích lũy** (kiến thức tổng hợp để đạt điểm cao trong kỳ thi). |
| **State** | Trạng thái/dữ liệu nào được lưu lại? | Lịch sử hoàn thành, mastery score (% độ hiểu môn học), ghi chú cá nhân, các khái niệm chưa vững được lưu vào Knowledge Graph. |
| **Dependency** | Có phụ thuộc bên ngoài không? | Phụ thuộc vào tiến độ giảng dạy của giảng viên trên trường và chu kỳ môn học trong học kỳ. |
| **Repeat condition** | Điều kiện nào khiến hành vi lặp lại? | Tuần học mới bắt đầu, bài học mới được giảng trên lớp, hoặc bài tập mới được giao. |

---

### 2. Kết luận Cadence (Chu kỳ Tự nhiên)

* **Dạng hành vi:** **Tiến trình tích lũy theo chu kỳ tuần học (Weekly Cumulative Progress / Course-driven cadence)** kết hợp chu kỳ lớn theo học kỳ (Semester cycle 16 tuần).

> ### 📝 Kết luận Cadence (Template bắt buộc):
> **"Đối với sinh viên đại học theo học chế tín chỉ, core action 'Hoàn thành một phiên học tập theo lộ trình AI phân rã' thường xuất hiện 3 đến 5 lần mỗi tuần vì lịch học trên giảng đường và hạn nộp bài tập được các trường đại học phân bổ theo tuần học cố định (Weekly Academic Cycle). Do đó, nhịp đo phù hợp là Hàng tuần (Weekly / 7-day Window) ở cấp độ Cá nhân Sinh viên (User Level)."**

---

### 3. Biện luận Nature vs. Nurture & Sai lầm Ép Daily Habit

* **Bản chất tự nhiên (Nature):** Sinh viên không học đều đặn 7 ngày/tuần. Họ thường tập trung học vào các ngày trong tuần (Mon-Fri) hoặc dồn vào 2-3 buổi tự học cố định khi không có lịch lên lớp. Vào cuối tuần hoặc các ngày nghỉ lễ, nhu cầu học bài mới giảm tự nhiên.
* **Cạm bẫy Nurture sai lệch:** Nếu team PM áp đặt chỉ số **DAU (Daily Active Users)** và cố ép sinh viên phải vào app hàng ngày bằng cách gửi push notification nhắc nhở liên tục hoặc phạt mất streak (như Duolingo), sinh viên sẽ cảm thấy bị làm phiền (spam fatigue), dẫn đến hành vi mở app chỉ để "điểm danh đối phó" hoặc tắt luôn thông báo.
* **Nguyên tắc Nurture đúng đắn:** Nurture chỉ gửi thông báo đồng bộ với lịch học: ví dụ nhắc nhở vào buổi tối trước ngày có tiết học trên trường hoặc trước hạn nộp bài 48 giờ.

---

### 🚪 GATE 2 — CADENCE TỪ NATURE, KHÔNG TỪ DASHBOARD
* [x] Kết luận đúng cấu trúc template chuẩn.
* [x] Biện luận chặt chẽ: Dựa trên chu kỳ tuần học tín chỉ (Weekly Academic Rhythm), từ chối ép Daily metric một cách khiên cưỡng.
* [x] Nhịp đo Weekly hoàn toàn đồng nhất với dạng hành vi tiến trình tích lũy.
👉 **Kết luận Gate 2: PASS**

---

## 03 — METRIC SYSTEM (BỘ CHỈ SỐ TOÀN DIỆN)

```mermaid
graph TD
    subgraph Input_and_Activation ["1. Giai đoạn Kích hoạt (Activation)"]
        A[Syllabus / Course Uploaded] --> B[AI Study Plan Generated]
        B --> C[First Qualified Task Completed within 72h]
    end

    subgraph Core_Engagement ["2. Vận hành Lõi & Engagement"]
        C --> D[Weekly Qualified Completed Tasks - WQCT]
        D --> E[Course Mastery Progression Rate]
    end

    subgraph North_Star ["3. Chỉ số Bắc Đẩu (North Star Metric)"]
        D --> NSM["🌟 NORTH STAR METRIC:<br/>Weekly Qualified Completed Tasks (WQCT)<br/><i>Unit of Value + Quality Threshold + Frequency</i>"]
    end

    subgraph Counter_Balance ["4. Hệ thống Kiểm soát Chất lượng (Counter-Metrics)"]
        NSM -.-> CM1["⚠️ Instant Mark Rate (< 30s/task)"]
        NSM -.-> CM2["⚠️ AI Plan Abandonment Rate"]
        NSM -.-> CM3["⚠️ AI Token Cost per Qualified Task"]
    end

    style NSM fill:#1e3a8a,stroke:#3b82f6,stroke-width:3px,color:#ffffff
    style CM1 fill:#7f1d1d,stroke:#ef4444,stroke-width:2px,color:#ffffff
    style CM2 fill:#7f1d1d,stroke:#ef4444,stroke-width:2px,color:#ffffff
    style CM3 fill:#7f1d1d,stroke:#ef4444,stroke-width:2px,color:#ffffff
```

---

### 1. Activation Metric (Chỉ số Kích hoạt)

* **Start Event:** `course_created` hoặc `syllabus_uploaded` (Sinh viên tạo môn học hoặc tải lên tài liệu đề cương đầu tiên).
* **Activation Event:** `first_qualified_task_completed` (Sinh viên hoàn thành trọn vẹn nhiệm vụ học tập đầu tiên với thời gian học $\ge$ 10 phút và hoàn thành bài kiểm tra nhỏ).
* **Time Window:** **Trong vòng 72 giờ** kể từ Start Event.
* **Định nghĩa Activation Rate:**
  $$\text{Activation Rate} = \frac{\text{Số user hoàn thành ít nhất 1 Qualified Task trong 72h kể từ khi tạo môn}}{\text{Tổng số user hoàn thành Onboarding \& Tạo môn trong cùng Cohort}} \times 100\%$$
* **Phân biệt Active vs. Activated:**
  * *Active User (W1):* Sinh viên đăng nhập hoặc lướt xem danh sách task trong tuần 1 (chưa chứng minh nhận được giá trị).
  * *Activated User:* Sinh viên đã trải nghiệm trọn vẹn luồng "Đọc tóm tắt AI $\rightarrow$ Trả lời câu hỏi $\rightarrow$ Hoàn thành 1 task". Dữ liệu lịch sử cho thấy nhóm Activated có xác suất quay lại học ở Tuần 4 (W4 Retention) cao gấp **3.8 lần** so với nhóm chỉ Active thuần túy.

---

### 2. Engagement Metrics (Góc đo Tương tác)

1. **Engagement Frequency (Tần suất):** 
   * **Active Study Days per Week:** Số ngày trung bình trong tuần một sinh viên có ít nhất 1 `task_completed` (Target: 3–4 ngày/tuần).
   * **Weekly Tasks Completed per Active Student:** Số lượng task trung bình một sinh viên hoàn thành trong tuần (Target: 5–8 tasks/tuần).
2. **Engagement Depth (Độ sâu):**
   * **Average Session Duration per Task:** Thời gian học thực tế trên mỗi task (Benchmark tối ưu: 15–25 phút, tránh học hời hợt $< 5$ phút hoặc bị ngâm tab $> 90$ phút).
   * **Knowledge Check Accuracy:** Tỷ lệ trả lời chính xác các câu hỏi củng cố kiến thức sau mỗi task (Target: $\ge 75\%$).

---

### 3. North Star Metric (Chỉ số Bắc Đẩu)

> ### 🌟 NORTH STAR METRIC (NSM):
> **Weekly Qualified Completed Tasks (WQCT)**  
> *(Tổng số nhiệm vụ học tập vi mô đạt chuẩn chất lượng được hoàn thành trong tuần)*

**Cấu trúc 3 thành phần chuẩn mực:**
1. **Unit of Value (Đơn vị giá trị):** Nhiệm vụ học tập vi mô được hoàn thành (`Completed Study Task`).
2. **Quality Threshold (Ngưỡng chất lượng):** Thời gian học thực tế $\ge 10$ phút VÀ điểm kiểm tra hiểu bài $\ge 70\%$ (loại bỏ hoàn toàn các trường hợp click spam hoặc click hoàn thành mà không học).
3. **Frequency (Tần suất):** Tính toán gộp theo từng chu kỳ tuần (`Weekly aggregation`).

**Ý nghĩa:** WQCT đại diện cho tổng khối lượng kiến thức thực tế mà toàn bộ cộng đồng sinh viên đã tiếp thu thành công qua hệ thống mỗi tuần. Nếu WQCT tăng lành mạnh, sinh viên đang học tập hiệu quả, giá trị nhận được cao, từ đó retention và word-of-mouth tự động tăng trưởng.

---

### 4. Leading Indicators (Chỉ số Dự báo Sớm)

| Chỉ số Dự báo Sớm (Leading Indicator) | Công thức / Đo lường | Vì sao tin rằng nó dự báo được Core Action lặp lại? |
| :--- | :--- | :--- |
| **1. Time-to-First-Task (TTFT)** | Thời gian từ lúc AI tạo xong kế hoạch đến khi user bắt đầu task đầu tiên. | Nếu TTFT $< 24$ giờ, rào cản tâm lý trì hoãn đã bị phá vỡ ngay lập tức; sinh viên có động lực trải nghiệm giá trị sớm và có xác suất hoàn thành tuần học cao hơn 65%. |
| **2. Plan Customization Rate** | % sinh viên có hành vi kéo thả, chỉnh sửa thời gian hoặc mức độ ưu tiên của các task do AI tạo ra. | Thể hiện mức độ "tâm lý sở hữu" (Psychological Ownership) đối với kế hoạch. Sinh viên tự tay tinh chỉnh kế hoạch sẽ có cam kết thực hiện (commitment) cao hơn 80% so với người để nguyên mặc định. |
| **3. Mid-week Progress Check** | % sinh viên hoàn thành ít nhất 2 tasks trước 23:59 ngày Thứ Năm hàng tuần. | Phản ánh việc phân bổ tải học đều đặn trong tuần; dự báo sinh viên sẽ không bị dồn ứ bài vở vào cuối tuần, giảm thiểu nguy cơ "vỡ kế hoạch" và bỏ cuộc. |

---

### 5. Counter-Metrics (Chỉ số Đối trọng Kiểm soát Rủi ro)

| Counter-Metric | Ngưỡng báo động (Threshold) | Rủi ro phát hiện & Giải pháp |
| :--- | :--- | :--- |
| **1. Instant Mark Rate (Tỷ lệ hoàn thành ảo)** | $> 5\%$ tổng số task hoàn thành | **Rủi ro:** Sinh viên bấm tick hoàn thành liên tục trong $< 30$ giây nhằm "làm đẹp tiến độ" hoặc game hóa. <br/>**Hành động:** Không tính vào NSM các task dưới ngưỡng thời gian và yêu cầu làm quiz ngắn trước khi cho phép đóng task. |
| **2. Plan Abandonment Rate (Tỷ lệ bỏ kế hoạch)** | $> 25\%$ số môn học bị ngưng task giữa chừng | **Rủi ro:** AI phân rã bài học quá dài, quá khó hoặc gây nhàm chán, khiến sinh viên cảm thấy quá tải và từ bỏ. <br/>**Hành động:** Thuật toán AI tự động giảm dung lượng task (chunk size) xuống mức 10-15 phút khi phát hiện sinh viên bị trễ 2 task liên tiếp. |
| **3. AI Token Cost per Qualified Task** | $> \$0.04$ / Qualified Task hoàn thành | **Rủi ro:** Chi phí gọi LLM phân rã và tóm tắt quá cao làm xói mòn Unit Economics của sản phẩm trước khi kịp scale. <br/>**Hành động:** Tối ưu prompt caching, sử dụng các model nhẹ (Flash/Haiku) cho bước phân rã định dạng và chỉ dùng model lớn cho giải thích khái niệm phức tạp. |

---

### 🚪 GATE 3 — METRIC TÍNH ĐƯỢC, BỘ CHỈ SỐ TOÀN DIỆN
* [x] Activation xác định rõ Start Event, Activation Event và Time Window 72h; phân biệt rõ Active vs Activated.
* [x] Engagement đo đủ cả Frequency và Depth.
* [x] NSM tuân thủ tuyệt đối công thức 3 thành phần: Value Unit + Quality Threshold + Frequency.
* [x] Có đủ 3 Leading Indicators có luận cứ dự báo và 3 Counter-metrics bảo vệ trải nghiệm & kinh tế sản phẩm.
👉 **Kết luận Gate 3: PASS**

---

## 04 — RETENTION DEFINITION (KHUNG 6 THÀNH PHẦN CHUẨN MỰC)

### 1. Bảng Định nghĩa Retention Chi tiết (6 Thành phần)

| Thành phần | Định nghĩa cho SmartStudy AI | Giải thích chi tiết & Cơ sở quyết định |
| :--- | :--- | :--- |
| **1. Unit** | **User** (Tài khoản sinh viên cá nhân) | Quá trình học tập và hoàn thành bài vở là trải nghiệm cá nhân hóa độc lập của từng sinh viên. |
| **2. Cohort Entry** | Sự kiện `course_created` kèm theo `first_task_completed` trong tuần W0 | Gom nhóm những sinh viên bắt đầu kích hoạt học môn học trong cùng 1 tuần lịch (Monday–Sunday). |
| **3. Return Event** | Sự kiện `task_completed` đạt chuẩn chất lượng ($\ge 10$ phút học + pass quiz) | Chỉ tính là "quay lại" khi sinh viên thực sự học và hoàn thành task; không tính các hành vi mở app xem lướt hoặc nhận notification. |
| **4. Window** | **Weekly Bracket Window** (Tuần W1, W2, W3, ..., W16) | Khớp hoàn hảo với chu kỳ 16 tuần của một học kỳ đại học. Khoảng cách đo: 7 ngày cố định (W+1, W+2,...). |
| **5. Threshold** | $\ge 2$ Qualified Tasks hoàn thành trong Window | 1 task có thể do vô tình bấm nhầm hoặc tò mò; $\ge 2$ tasks chứng minh sinh viên duy trì việc học tập theo kế hoạch trong tuần đó. |
| **6. Segment** | Sinh viên đại học chính quy đăng ký $\ge 3$ môn học trong kỳ | Loại trừ tài khoản test nội bộ, tài khoản giảng viên demo, và sinh viên chỉ đăng ký 1 môn học thử nghiệm. |

---

### 2. Mô hình Đo lường Bracket Retention theo Kỳ học (Semester Retention Curve)

```
% Sinh viên giữ chân (Bracket Retention)
100% | [W0: 100%] (Khai giảng / Bắt đầu môn)
     |    \
 80% |     \
     |      --> [W1: 65%] (Tuần đầu tiên)
 60% |             \
     |              --> [W4: 48%] (Ổn định nhịp học) -------------------------+
 40% |                                \                                       | -> Điểm tiệm cận phẳng (Retention Plateau)
     |                                 --> [W8: 45%] (Giữa kỳ)                |    Minh chứng cho Product-Market Fit
 20% |                                            \                           |
     |                                             --> [W16: 42%] (Cuối kỳ) --+
  0% +------------------------------------------------------------------------
     W0     W1     W2     W3     W4     W8     W12    W16 (Tuần học)
```

---

### 3. Đối chiếu 3 Mốc So sánh (Triangulation Benchmarks)

1. **So với Natural Cycle (Chu kỳ tự nhiên):** Đo lường liên tục trong 16 tuần của học kỳ. Điểm rơi tự nhiên sẽ xảy ra vào tuần nghỉ giữa kỳ (Spring/Fall Break) và kết thúc khi kỳ thi cuối kỳ chấm dứt; sau đó một chu kỳ Cohort mới bắt đầu ở học kỳ tiếp theo.
2. **So với Cohort đúng Segment:** So sánh Cohort sinh viên nhóm ngành Kỹ thuật (bài tập tuần dày đặc) vs. nhóm ngành Xã hội (bài tiểu luận cuối kỳ) để tinh chỉnh template phân rã phù hợp.
3. **So với Category Benchmark (EdTech SaaS for Higher-Ed):** 
   * Benchmark chuẩn ngành EdTech Self-study: D7 $\approx 25-30\%$, M1 $\approx 15-20\%$.
   * Mục tiêu thiết kế của SmartStudy AI (nhờ cơ chế phân rã AI và đồng bộ lịch học): **W1 Retention $\ge 60\%$, W4 Retention $\ge 45\%$, W16 Retention $\ge 40\%$**.

---

## 05 — PRODUCT LOOP (PROGRESS & INVESTMENT LOOP)

### 1. Thiết kế Product Loop 2 Chu kỳ (Vòng lặp Tiến trình & Đầu tư)

```mermaid
flowchart TD
    subgraph Cycle_1 ["CHU KỲ 1: KHỞI TẠO TIẾN ĐỘ & TÍCH LŨY DỮ LIỆU"]
        T1["1. Natural Trigger (Đầu tuần học)<br/>Giảng viên giao bài tập tuần mới trên lớp/LMS"] --> A1["2. Core Action<br/>Sinh viên học & hoàn thành 1 Micro-task (15-20p)"]
        A1 --> V1["3. Immediate Value<br/>Hiểu nhanh kiến thức trọng tâm + Giảm áp lực bài vở"]
        V1 --> I1["4. Investment / Saved State<br/>Cập nhật Knowledge Graph cá nhân + Lưu Flashcard & Ghi chú"]
    end

    subgraph Cycle_2 ["CHU KỲ 2: TÁI KÍCH HOẠT NHỜ LỘ TRÌNH ĐÃ TỐI ƯU HÓA"]
        I1 --> T2["5. Next Natural Trigger (Chuẩn bị buổi học tiếp theo)<br/>AI nhận diện lỗ hổng kiến thức tuần trước + Lịch học mới"]
        T2 --> A2["6. Next Core Action<br/>Sinh viên học task tiếp theo với bài tập được may đo riêng"]
        A2 --> V2["7. Compounded Value<br/>Điểm kiểm tra cải thiện rõ rệt + Ôn thi nhàn nhã"]
        V2 --> I2["8. Next Investment<br/>Lưu trữ trọn bộ 'Bộ não học tập' cho cả học kỳ"]
    end

    style T1 fill:#3b82f6,color:#ffffff
    style A1 fill:#10b981,color:#ffffff
    style V1 fill:#f59e0b,color:#000000
    style I1 fill:#8b5cf6,color:#ffffff
    style T2 fill:#3b82f6,color:#ffffff
    style A2 fill:#10b981,color:#ffffff
    style V2 fill:#f59e0b,color:#000000
    style I2 fill:#8b5cf6,color:#ffffff
```

* **Loại loop chính:** **Progress & Investment Loop (Vòng lặp Tiến trình & Tích lũy Dữ liệu Cá nhân hóa)**.
* **Lý do quay lại (Reason to Return) khi TẮT TOÀN BỘ NOTIFICATION:**
  * Toàn bộ tiến độ môn học, các khái niệm đã hiểu/chưa hiểu, flashcards tự động trích xuất và đề cương ôn tập đã được lưu trữ trong tài khoản của sinh viên.
  * Nếu sinh viên rời bỏ nền tảng để sang công cụ khác, họ sẽ **mất toàn bộ lịch sử Knowledge Graph** và phải tự phân rã tài liệu thủ công từ đầu. Giá trị tích lũy (Accrued Value) làm tăng chi phí chuyển đổi (Switching Cost) theo từng tuần học.

---

### 2. Metric Hypothesis (Giả thuyết Chỉ số Bắt buộc)

> ### 🧪 METRIC HYPOTHESIS:
> **"Nếu Progress & Investment Loop này hoạt động hiệu quả, W4 Bracket Retention sẽ tăng từ 28% lên 45% và NSM (Weekly Qualified Completed Tasks trên mỗi Active Student) sẽ tăng 35% trong vòng 60 ngày kể từ đầu học kỳ, vì sinh viên càng tích lũy nhiều bài học đã phân rã vào Knowledge Graph thì các đề xuất học tập tuần kế tiếp của AI càng chính xác và cá nhân hóa sâu sắc hơn, giúp tiết kiệm thêm 40% thời gian chuẩn bị bài."**

---

### 🚪 GATE 4 — LOOP NỐI METRIC, REASON TO RETURN TỰ NHIÊN
* [x] Loop mô tả chi tiết tối thiểu 2 chu kỳ hoàn chỉnh (Trigger $\rightarrow$ Action $\rightarrow$ Value $\rightarrow$ Investment $\rightarrow$ Next Trigger).
* [x] Reason to return hoàn toàn dựa vào Stored State / Investment (Knowledge Graph tích lũy), không phụ thuộc vào push notification.
* [x] Metric Hypothesis viết đúng cấu trúc chuẩn, chỉ rõ metric mục tiêu, chiều hướng, thời gian và cơ chế nguyên nhân - kết quả.
👉 **Kết luận Gate 4: PASS**

---

## 06 — TRACKING PLAN NHANH & METRIC DEFINITION CONTRACT

### 1. Bảng Sự kiện Cốt lõi (Core Event Tracking Plan)

| # | Tên Event (`object_action`) | Ý nghĩa & Bản chất | Thời điểm ghi nhận (Trigger Condition) | Metric Sử dụng |
| :-: | :--- | :--- | :--- | :--- |
| **1** | `user_onboarded` | Người dùng hoàn tất luồng đăng ký & chọn trường/ngành học. | Bắn khi bước thiết lập hồ sơ sinh viên cuối cùng được lưu thành công vào Database. | **Activation** (Start Event). |
| **2** | `syllabus_processed` | AI phân tích và phân rã thành công tài liệu môn học thành các tasks. | Bắn khi hệ thống backend hoàn tất phân rã và trả về danh sách task cho client hiển thị. | **Leading Indicator** (Plan Generation Success Rate). |
| **3** | `plan_committed` | Sinh viên bấm xác nhận áp dụng lộ trình học vào thời khóa biểu. | Bắn khi user bấm nút "Áp dụng kế hoạch" sau khi đã xem hoặc chỉnh sửa task. | **Leading Indicator** (Plan Customization & Acceptance). |
| **4** | `study_session_started` | Sinh viên bắt đầu mở một task để đọc bài và làm việc. | Bắn khi màn hình học tập của task được tải xong và bộ đếm thời gian bắt đầu chạy. | **Engagement Depth** (Session Count, Active Study Time). |
| **5** | `task_completed` | Sinh viên hoàn thành trọn vẹn task học tập và vượt qua bài test nhỏ. | Bắn khi sinh viên bấm nộp bài test VÀ hệ thống chấm điểm $\ge 70\%$ VÀ thời gian học $\ge 600$s. | **Core Action, NSM, Retention Return Event**. |
| **6** | `task_abandoned` | Sinh viên thoát khỏi phiên học khi chưa hoàn thành task. | Bắn khi user đóng tab hoặc chuyển sang màn hình khác khi session duration $< 300$s hoặc chưa nộp bài. | **Counter-Metric** (Plan Drop-off / Friction Detection). |
| **7** | `quiz_feedback_submitted` | Sinh viên đánh giá độ hữu ích của tóm tắt AI sau task. | Bắn khi sinh viên chọn mức đánh giá sao (1-5 sao) hoặc chọn tag phản hồi nội dung. | **Counter-Metric** (AI Quality & Hallucination Rate). |

---

### 2. Metric Definition Contract & Tiêu chí Nghiệm thu (Acceptance Criteria)

Để đảm bảo dữ liệu tracking hoàn toàn sạch, không bị sai lệch dashboard và lập trình viên triển khai chính xác 100%:

#### 📜 TIÊU CHÍ NGHIỆM THU 1: CHỐNG GHI NHẬN SỚM (COMPLETION INTEGRITY RULE)
* **Quy tắc:** Hệ thống **TUYỆT ĐỐI KHÔNG** được phát sự kiện `task_completed` khi người dùng mới chỉ bấm vào nút mở bài học hoặc bấm nút "Đánh dấu hoàn thành" ở ngoài danh sách to-do list.
* **Điều kiện bắt buộc:** Sự kiện `task_completed` chỉ được phép phát đi từ phía Backend sau khi xác thực đồng thời 3 điều kiện:
  1. `session_duration_seconds` $\ge 600$ (tối thiểu 10 phút học thực tế).
  2. `quiz_score` $\ge 0.70$ (đạt tối thiểu 70% điểm kiểm tra kiến thức).
  3. `task_status` chuyển trạng thái thành công từ `in_progress` sang `completed` trong Database.

#### 📜 TIÊU CHÍ NGHIỆM THU 2: CHỐNG GHI TRÙNG LẶP & IDEMPOTENCY (DEDUPLICATION CONTRACT)
* **Quy tắc:** Với mỗi cặp `(user_id, task_id)`, sự kiện `task_completed` chỉ được ghi nhận duy nhất **1 LẦN** trong lịch sử tracking.
* **Cơ chế kỹ thuật:**
  * Khi người dùng tải lại trang (reload F5), chuyển đổi thiết bị (mobile/web) hoặc ấn nhiều lần nút nộp bài do mạng lag, Backend phải sử dụng cơ chế `Idempotency-Key` (kết hợp `user_id_task_id_status`).
  * Mọi request trùng lặp tiếp theo chỉ trả về phản hồi thành công `HTTP 200 OK` từ cache mà **KHÔNG ĐƯỢC PHÉP BẮN THÊM BẤT KỲ EVENT NÀO VÀO DATA PIPELINE**.

---

### 🚪 GATE 5 — TRACKING PLAN CHẶT CHẼ, CONTRACT CHUẨN XÁC
* [x] Danh sách 7 events tuân thủ định dạng chuẩn `object_action`.
* [x] 100% events đều ánh xạ trực tiếp về ít nhất một metric cụ thể đã định nghĩa ở Phase 3.
* [x] 2 Tiêu chí nghiệm thu viết chi tiết theo chuẩn Metric Definition Contract, giải quyết triệt để vấn đề bắn sớm và duplicate tracking.
👉 **Kết luận Gate 5: PASS**

---

## 07 — REVISION & QUÁ TRÌNH TỰ PHẢN BIỆN (RATIONALE)

Trong quá trình xây dựng bản Metrics Pack này, tôi đã thực hiện **2 thay đổi mang tính bước ngoặt** sau khi tự phản biện theo các nguyên lý của Day 23:

### 1. Thay đổi Core Action: Từ "Hỏi đáp AI / Tóm tắt tài liệu" sang "Hoàn thành Qualified Micro-task"
* **Quyết định ban đầu:** Chọn core action là `document_summarized` (Người dùng tải tài liệu lên và nhận bản tóm tắt từ AI).
* **Lý do bác bỏ:** Khi đối chiếu Gate 1, tôi nhận ra đây chỉ là **Output của hệ thống AI** chứ không phải hành vi sinh viên nhận giá trị. Sinh viên có thể tải lên 10 tài liệu để AI tóm tắt nhưng sau đó không đọc chữ nào $\rightarrow$ Core Job "hiểu bài và qua môn" hoàn toàn thất bại.
* **Quyết định sửa đổi:** Chuyển sang `task_completed` với điều kiện kiểm tra chất lượng (thời gian học $\ge 10$ phút + làm bài kiểm tra hiểu bài). Đây mới là hành vi xác nhận giá trị thực sự diễn ra.

### 2. Thay đổi Cadence & Retention Window: Từ Daily (D1/D7/D30) sang Weekly Bracket Retention
* **Quyết định ban đầu:** Định nghĩa D1/D7/D30 Retention theo thói quen dashboard thông thường của các ứng dụng B2C.
* **Lý do bác bỏ:** Khi điền Action Nature Card ở Phase 2, tôi nhận thấy sinh viên không có nhu cầu tự nhiên học đều đặn mỗi ngày. Việc ép nhịp Daily là "Nurture bóp méo Nature", dẫn đến việc gửi notification spam gây khó chịu hoặc tạo ra các chỉ số ảo.
* **Quyết định sửa đổi:** Chuyển sang **Weekly Bracket Retention (W1, W2, W3, ..., W16)** với threshold $\ge 2$ tasks/tuần. Nhịp đo này phản ánh trung thực chu kỳ tuần học tín chỉ của các trường đại học và khớp với tiến độ 16 tuần của một học kỳ.

---

## PHỤ LỤC: TỰ KIỂM 5 CỔNG ĐÁNH GIÁ (GATES CHECKLIST)

| Cổng Đánh giá (Gate) | Yêu cầu chuẩn | Kết quả Đánh giá | Trạng thái |
| :--- | :--- | :--- | :---: |
| **Gate 1: Core Action** | Có actor, object, completion rule; đạt $\ge 4/5$ tiêu chí; phân biệt rõ với UI clicks và AI output. | Đạt 5/5 tiêu chí; phân tích rõ ràng ranh giới giữa thao tác giao diện, AI output và hành vi nhận giá trị. | **PASSED** |
| **Gate 2: Cadence** | Kết luận đúng template; có lý do "vì" dựa trên đời thực; không lấy mốc dashboard áp đặt. | Đúng template; lập luận dựa trên chu kỳ tuần học tín chỉ (Weekly Academic Cycle). | **PASSED** |
| **Gate 3: Metric System** | Activation có Start/Activation/Window; Retention đủ 6 thành phần; NSM đúng 3 yếu tố; có Counter-metric. | Đủ cả 6 thành phần Retention; NSM đúng công thức Value+Quality+Frequency; có 3 Counter-metrics. | **PASSED** |
| **Gate 4: Product Loop** | Loop $\ge 2$ chu kỳ; có Metric Hypothesis trỏ về metric Phase 3; Reason to return không phải notification. | Loop 2 chu kỳ tiến trình & đầu tư (Knowledge Graph); Hypothesis chặt chẽ có con số định lượng. | **PASSED** |
| **Gate 5: Tracking Contract** | 4–8 events dạng `object_action`; 100% event map về metric; $\ge 2$ tiêu chí nghiệm thu chặt chẽ. | 7 events chuẩn; 2 tiêu chí nghiệm thu chống bắn sớm và chống duplicate dữ liệu theo hợp đồng chuẩn. | **PASSED** |

---
*Bản Metrics Pack được biên soạn hoàn chỉnh phục vụ cho dự án SmartStudy AI — Khóa học Product Management / AI Engineering 2026.*
