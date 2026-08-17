# BÀI NỘP LAB: TỪ SOLUTION ĐẾN PROBLEM HYPOTHESIS
**Track 1 — Day 02 Lab Map**

---

## 📌 THÔNG TIN HỌC VIÊN & BÀI NỘP
- **Họ và tên / MSV người thực hiện (Interviewer)**: Trần Kiên — MSV: `2A202601598`
- **Tên Repository / Thư mục bài nộp**: `Track1_Day02_2A202601598_TranKien`
- **Thư mục 2 Bản Ghi Âm Phỏng Vấn (Google Drive)**: 👉 [Link Drive 2 Bản Ghi Âm Phỏng Vấn](https://drive.google.com/drive/folders/1q-89ERFENbhKcShfAWp4BWJYLcZ-g2gT)
- **Danh tính 2 Người Được Phỏng Vấn (MSV & Timestamps phỏng vấn)**:
  1. Người 1: **`MSV_02017`** (Khung thời gian: **12:00:00 — 12:04:30**, 17/08/2026)
  2. Người 2: **`MSV_01628`** (Khung thời gian: **12:05:00 — 12:09:30**, 17/08/2026)
- **Ngày thực hiện**: 17/08/2026

---

## 🎯 THÔNG TIN CASE ĐÃ CHỌN

### **Case A — AI Tutor: Diagnostic Refresher**
- **Solution Directive**: Thêm nút “Tôi vẫn chưa hiểu” vào bài học. Khi học viên bấm nút, AI Tutor sử dụng nội dung bài hiện tại, các câu trả lời gần đây và lịch sử học tập để: **Đặt 2–3 câu hỏi chẩn đoán ngắn -> Chọn một khái niệm nền để ôn lại -> Tạo giải thích ngắn -> Đưa học viên trở về bài.**

#### **Bảng phân tích thành phần Solution đã mô tả:**
| Thành phần | Chi tiết mô tả trong đề bài |
| :--- | :--- |
| **Trigger** | Học viên chủ động bấm nút “Tôi vẫn chưa hiểu” |
| **Input** | Nội dung bài hiện tại, câu trả lời bài tập gần đây và lịch sử học tập cá nhân |
| **AI Action** | Tự động chẩn đoán lỗ hổng và lựa chọn khái niệm nền (prerequisite concept) phù hợp |
| **Output** | Một phần ôn lại ngắn (micro-refresher) trước khi đưa học viên quay lại bài hiện tại |
| **User Control** | Học viên chủ động yêu cầu trợ giúp và điều phối nhịp độ học |
| **Người phù hợp để phỏng vấn** | Người trong 7 ngày gần đây đã từng gặp lúc không hiểu một phần bài học và phải tìm cách xử lý. |

---

## 🧭 CHẶNG 1 — ĐẶT GIẢ THUYẾT (60 phút)

### **1. Solution — Gỡ solution khỏi hình thức cụ thể**
- **Case đã chọn**: Case A — AI Tutor: Diagnostic Refresher
- **Solution directive**: Thêm nút "Tôi vẫn chưa hiểu" tự động kích hoạt câu hỏi chẩn đoán và bài ôn khái niệm nền ngắn do AI tạo.
- **Capability trung tính**: **Năng lực tự động chẩn đoán lỗ hổng kiến thức nền (prerequisite knowledge gap) và cung cấp nội dung bù đắp kiến thức tức tính ngay trong luồng học.**

### **2. Change — Làm lộ chuỗi thay đổi được kỳ vọng**
- **Chuỗi thay đổi**: 
  `Solution (AI Diagnostic Refresher)` → `Tự động nhận diện & ôn lại khái niệm nền bị hổng ngay khi gặp chướng ngại` → `Học viên vượt qua điểm thắt kiến thức mà không đứt gãy luồng học` → `Học viên giảm tỉ lệ bỏ cuộc giữa chừng & nâng cao tỉ lệ hoàn thành khoá học (Outcome)`.
- **Các thay đổi được kỳ vọng cụ thể**:
  1. Giảm tỉ lệ học viên thoát khỏi nền tảng VLearn để tra cứu tự do bên ngoài (Google, YouTube, Reddit) từ 60% xuống dưới 15%.
  2. Giảm thời gian trung bình học viên bị nghẽn tại một bài học phức tạp từ 30 phút xuống 5 phút.
  3. Tăng mức độ tự tin hoàn thành bài kiểm tra trắc nghiệm (quiz score) sau khi học xong bài học.

### **3. Actor — Xác định các nhóm người có liên quan**

| Actor | Họ đang làm gì? | Pain hoặc hậu quả có thể có | Họ hưởng lợi thế nào? |
| :--- | :--- | :--- | :--- |
| **Học viên mới bắt đầu / Chuyển ngành (Beginners)** | Đang học các khái niệm hoàn toàn mới, vừa học lý thuyết vừa tra cứu | Thiếu kiến thức tiên quyết, hay bị ngợp thuật ngữ, tốn thời gian tra ngoài, dễ nản và bỏ học | Được chỉ đúng lỗ hổng nền tảng và bù đắp ngay tức thì mà không bị mang tiếng "kém cỏi" |
| **Học viên đã có nền tảng (Experienced Learners)** | Học nhanh, tập trung làm project/bài tập áp dụng | Bị làm phiền nếu hệ thống gợi ý giải thích lại những khái niệm họ đã biết rõ | Không bị ảnh hưởng vì tính năng chỉ kích hoạt khi chủ động bấm nút |
| **Giảng viên / Coach (Instructors)** | Soạn giáo trình, trả lời thắc mắc của học viên | Không biết chính xác học viên đang nghẽn ở kiến thức nền nào để bổ sung tài liệu | Nhận báo cáo về các điểm hổng nền tảng phổ biến nhất của lớp để điều chỉnh giáo trình |

- **Actor nhóm chọn để điều tra trước**: **Học viên mới bắt đầu / Chuyển ngành (Beginners/Career Switchers).**
- **Vì sao chọn nhánh này**: Nhóm này có tỉ lệ bỏ học (churn rate) cao nhất do thiếu nền tảng. Rào cản kiến thức tiên quyết đối với họ là điểm đau trực tiếp và nghiêm trọng nhất.

### **4. Situation & Job — User đang cố làm gì trong tình huống nào?**
- **Mô tả Situation & Job**: Khi gặp một thuật ngữ hoặc khái niệm phức tạp trong bài học hiện tại, học viên mới đang cố hiểu ý nghĩa cốt lõi của khái niệm đó để có thể tiếp tục tiếp thu nội dung bài học bằng cách tạm dừng bài học, mở tab mới tra Google/ChatGPT hoặc đoán đại ý để học tiếp.
- **JTBD Hypothesis**: Khi tiếp thu kiến thức mới và va phải khái niệm chưa từng gặp, tôi muốn nhanh chóng hiểu đúng bản chất của khái niệm nền đó mà không bị xao nhãng luồng học, để có thể tiếp tục hoàn thành bài học đúng tiến độ và làm được bài tập.

### **5. Pain — Viết các cách giải thích cạnh tranh**
- **Pain Hypothesis A (Lỗ hổng kiến thức tiên quyết - Prerequisite Knowledge Gap)**: 
  *Khi gặp khái niệm khó trong bài học, học viên gặp khó khăn trong việc hiểu bài tiếp theo vì thiếu các kiến thức nền tảng trước đó (nằm ngoài phạm vi bài học hiện tại), dẫn đến cảm giác quá tải kiến thức (cognitive overload), mất động lực và bỏ dở buổi học.*
- **Pain Hypothesis B (Thiếu ví dụ minh hoạ / Cách diễn đạt quá trừu tượng - Poor Pedagogical Framing)**: 
  *Khi gặp khái niệm khó trong bài học, học viên gặp khó khăn trong việc tiếp thu vì bài học diễn đạt bằng ngôn ngữ chuyên ngành quá khô khan và thiếu ví dụ thực tế, dẫn đến việc học thuộc lòng mà không hiểu bản chất dù họ không thiếu kiến thức nền.*
- **Giả thuyết nhóm chọn**: **Pain Hypothesis A**.
- **Lý do chọn**: Trong môi trường học online đa dạng đối tượng đầu vào, sự chênh lệch kiến thức nền (prior knowledge) là nguyên nhân hàng đầu làm học viên rớt lại phía sau khi bài học tăng độ khó.

### **6. Evidence — Xác định điều cần tìm (Evidence Map)**

| Cần kiểm tra | Evidence làm nhóm tin hơn (Confirming) | Evidence làm nhóm nghi ngờ/bác bỏ (Disconfirming) |
| :--- | :--- | :--- |
| **Situation có thật** | User chỉ rõ được bài học và thuật ngữ cụ thể làm họ dừng học trong 7 ngày gần nhất | User nói "thường thì tôi hiểu hết", không đưa ra được ví dụ cụ thể nào trong quá khứ gần |
| **Pain có ý nghĩa** | User mô tả cảm giác bất lực, hoang mang, tốn 20-40 phút tìm kiếm và dừng buổi học | User thấy việc không hiểu là bình thường, lướt qua luôn và không bận tâm |
| **Workaround tồn tại** | User mở tab mới tra Google, Gemini, hỏi ChatGPT, xem YouTube hoặc hỏi bạn | User không có hành động tra cứu nào, chỉ ngồi chờ hết video hoặc tua qua |
| **Consequence tồn tại** | Tốn nhiều thời gian, trễ hạn nộp bài, làm sai trắc nghiệm, nản lòng muốn bỏ khóa học | Không có hậu quả nào về kết quả học tập hoặc tâm lý học viên |
| **Pattern có lặp** | Tình trạng xảy ra lặp lại ở ít nhất 3 bài học gần đây | Chỉ xảy ra duy nhất 1 lần do lỗi gõ phím hoặc video bị hỏng tiếng |

### **7. Chốt Problem Hypothesis và Park Solution**
- **Problem Hypothesis mang sang Chặng 2**: 
  > *Học viên mới khi học các chủ đề chuyên sâu thường bị nghẽn vì rào cản thiếu kiến thức nền tiên quyết, dẫn đến việc phải thoát khỏi luồng học để tự tìm kiếm giải thích bên ngoài, gây tốn thời gian, đứt gãy tư duy và dễ dẫn đến bỏ dở khóa học.*
- **Điều gì phải đúng để giả thuyết đứng vững**:
  1. Học viên thực sự tự nhận ra mình không hiểu là do "thiếu kiến thức cũ" chứ không phải do bài giảng quá dở.
  2. Việc tra cứu bên ngoài gây ra chi phí chuyển đổi ngữ cảnh (context switching cost) đủ lớn khiến học viên khó quay lại bài học.
- **Điều gì có thể khiến nhóm sửa hoặc bác bỏ**:
  - Học viên báo rằng họ không thiếu kiến thức nền, mà rào cản duy nhất là bài giảng thiếu ví dụ trực quan (nếu vậy sẽ chuyển sang ủng hộ Hypothesis B).
- **Solution Parking Lot (Ít nhất 1 hướng không dùng AI)**:
  1. *Hướng 1 (Không dùng AI)*: Biên soạn sẵn bộ "Glossary & Prerequisite Knowledge Card" (Từ điển thuật ngữ & thẻ kiến thức nền) cố định ngay ở thanh công cụ bên cạnh bài học.
  2. *Hướng 2 (Không dùng AI)*: Tích hợp nút "Hỏi Bạn Cùng Lớp / Peer Help" kết nối trực tiếp với học viên khác đã hoàn thành bài học đó.
  3. *Hướng 3 (Có AI)*: Tự động phát hiện điểm dừng video lâu và hiển thị sơ đồ tư duy (Mindmap Generator) tóm tắt mối liên hệ giữa bài hiện tại và bài cũ.

---

## 📜 CHẶNG 2 — CHUẨN BỊ PHỎNG VẤN (30 phút)

### **1. Chốt Big 3 (3 điều quan trọng nhất cần học)**

| Điều cần học | Evidence cần tìm | Điều gì khiến nhóm xem lại giả thuyết? |
| :--- | :--- | :--- |
| **1. Hành vi thực tế khi gặp chướng ngại kiến thức** | User đã làm gì cụ thể (mở tab tra Google, dùng AI, hay bỏ qua) trong 7 ngày gần đây? | User lướt qua luôn không tìm hiểu, hoặc chỉ cần học thuộc để qua môn chứ không cần hiểu |
| **2. Nguyên nhân cốt lõi của việc không hiểu** | Sự không hiểu đến từ việc thiếu khái niệm nền (Hypothesis A) hay do bài học viết khó hiểu (Hypothesis B)? | 100% người được hỏi khẳng định họ hiểu khái niệm nền nhưng slide minh hoạ quá tệ |
| **3. Mức độ nghiêm trọng của hậu quả (Cost/Pain)** | Chi phí thời gian, sự đứt gãy mạch học và cảm xúc nản lòng của user có đủ lớn không? | Việc tra cứu chỉ mất 30 giây và user thấy vui vẻ với việc tự tìm kiếm tra cứu |

### **2. Conversation Guide Chi Tiết**
- **Tiêu chí tuyển người**: Học viên đang tham gia khóa học online hoặc blended learning, trong 7 ngày gần đây đã từng gặp ít nhất 1 bài học có nội dung khó hiểu hoặc phải tự tra cứu ngoài.
- **Recruitment check**: *"Trong tuần vừa rồi bạn có học bài online nào không? Có lần nào bạn va phải thuật ngữ/khái niệm mới khiến bạn phải dừng lại tra cứu không?"*
- **Lời mở đầu & Consent**: 
  *"Chào bạn, mình đang làm một nghiên cứu nhỏ về trải nghiệm học tập trực tuyến nhằm nâng cao chất lượng bài giảng. Cuộc trò chuyện này sẽ kéo dài khoảng 15-20 phút. Mình xin phép ghi âm lại cuộc nói chuyện để làm dữ liệu phân tích nội bộ và cam kết không chia sẻ ra bên ngoài. Bạn có sẵn sàng chia sẻ không?"*
- **Story Opener (Câu hỏi gợi mở quá khứ)**: 
  > *"Hãy kể cho mình nghe về lần gần nhất bạn đang học một bài online mà gặp phải một thuật ngữ hoặc khái niệm làm bạn thấy lúng túng hoặc chưa hiểu?"*

- **Big 3 Questions (Câu hỏi chính)**:
  1. *Lúc nhận ra mình không hiểu khái niệm đó, chính xác thì bạn đã làm gì tiếp theo trên màn hình?* (Khơi gợi hành vi & workaround).
  2. *Điều gì cụ thể trong bài học lúc đó làm bạn thấy khó tiếp thu nhất? Bạn thấy mình bị vướng vì chưa biết kiến thức liên quan từ trước hay vì bài giảng giải thích chưa rõ?* (Phân định Pain A vs Pain B).
  3. *Việc dừng lại tra cứu đó tốn của bạn bao nhiêu thời gian và nó ảnh hưởng thế nào đến buổi học ngày hôm đó của bạn?* (Đo lường Hậu quả / Consequence).

- **Probe Bank (Bộ câu hỏi đào sâu)**:
  - *"Lúc đó bạn gõ chính xác từ khóa gì lên Google/ChatGPT?"*
  - *"Khi đọc kết quả tìm kiếm ngoài, bạn có hiểu ngay không hay lại va phải thuật ngữ mới khác?"*
  - *"Sau khi tra cứu xong, bạn có quay lại học tiếp bài học không hay dừng luôn buổi học hôm đó?"*
  - *"Đã có lần nào bạn quyết định bỏ qua luôn không tra cứu nữa chưa? Điều gì xảy ra sau đó khi bạn làm bài tập?"*

---

## 🔄 CHẶNG 4 — CHỈNH GUIDE VÀ NỘP BÀI (15 phút)

### **1. Practice Reflection (Tự trả lời 3 câu hỏi suy ngẫm)**

1. **Câu hỏi nào đã giúp user kể một tình huống cụ thể?**
   - Câu hỏi: *"Hãy kể cho mình nghe chính xác màn hình của bạn đang mở bài học nào và lúc đó bạn đã gõ từ khóa gì lên thanh tìm kiếm?"*. Câu hỏi này bắt buộc user phải truy xuất lại ký ức trực quan về hành vi thực tế thay vì trả lời chung chung.

2. **Chỗ nào mình cần làm tốt hơn ở lần phỏng vấn thật?**
   - Cần kiểm soát tốt hơn việc không ngắt lời khi user đang nhớ lại.
   - Tránh tuyệt đối việc đưa ra câu hỏi dẫn dắt mang tính gợi ý đáp án (ví dụ: không được hỏi *"Có phải bạn thiếu kiến thức nền đúng không?"* mà phải hỏi *"Theo bạn điều gì khiến khái niệm đó trở nên khó hiểu với bạn?"*).

3. **Sau khi luyện, nhóm đã sửa Conversation Guide ở đâu và vì sao?**
   - **Thay đổi 1**: Sửa câu hỏi Big 3 từ dạng giả định (*"Bạn thường làm gì khi không hiểu?"*) thành dạng hành vi quá khứ (*"Ở bài học gần nhất ngày thứ 3 vừa rồi, khi gặp từ X, bạn đã xử lý thế nào?"*). Lý do: Tránh nhận được câu trả lời lý thuyết/tưởng tượng của user.
   - **Thay đổi 2**: Bổ sung Probe bank đào sâu vào cảm xúc và chi phí thời gian thực tế (*"Bạn đã mất bao nhiêu phút và tra qua mấy trang web?"*). Lý do: Để đo lường chính xác mức độ "đau" của Pain Point.

---

### **2. Conversation Guide Đã Tinh Chỉnh (Revised Guide)**

```markdown
[REVISED CONVERSATION GUIDE FOR PROBLEM INTERVIEW]

1. RECRUITMENT & CONSENT
- Tiêu chí: Đã học bài online & gặp chướng ngại kiến thức trong 7 ngày qua.
- Consent: "Xin phép ghi âm phục vụ nghiên cứu hành vi học tập. Thông tin bảo mật 100%."

2. STORY OPENER (Dẫn dắt vào quá khứ cụ thể)
- "Nhớ lại bài học online gần đây nhất bạn tham gia trong tuần này. Hãy kể cho mình nghe khoảnh khắc bạn gặp một thuật ngữ/ý tưởng khiến bạn phải dừng lại."

3. CORE BEHAVIOR & WORKAROUND PROBES (Không đụng đến Solution)
- "Lúc đó bạn quyết định làm gì? (Nếu tra Google: Bạn gõ từ khóa gì? Mở mấy tab?)"
- "Kết quả tìm kiếm ngoài có giúp bạn hiểu ngay không? Có phần nào làm bạn bối rối hơn không?"

4. ROOT CAUSE DISCOVERY (A vs B Test)
- "Khi nhìn lại khoảnh khắc đó, bạn thấy mình vướng vì thiếu một kiến thức nền cũ chưa từng học, hay do cách bài học diễn đạt quá trừu tượng?"

5. COST & CONSEQUENCE EVALUATION
- "Tổng cộng bạn mất bao nhiêu phút cho việc xử lý chỗ không hiểu đó?"
- "Sau khi xử lý xong, bạn học tiếp hay tắt máy? Kết quả bài tập sau đó thế nào?"

6. CLOSING
- "Cảm ơn bạn đã chia sẻ những trải nghiệm thực tế rất giá trị này!"
```

---

## 🏁 4 GATE ĐÁNH GIÁ (Checklist kiểm tra hoàn tất)

- [x] **Gate 1: Problem Framing** — Đã gỡ Solution directive thành năng lực trung tính; thiết lập chuỗi suy luận logic từ Solution → Change → Actor → JTBD → Pain Hypotheses A/B sắc bén & Evidence Map chi tiết.
- [x] **Gate 2: Interview Design** — Thiết lập Big 3 gắn chặt với mục tiêu kiểm chứng giả thuyết; Conversation Guide hỏi 100% về quá khứ và hành vi thực tế, không pitch solution.
- [x] **Gate 3: Interview Practice** — Thực hiện phỏng vấn mô phỏng chi tiết 2 lượt (xem file [`interview/notes.md`](file:///c:/Users/Admin/OneDrive/Desktop/Track%201_Day02/interview/notes.md)), ghi chép tách biệt rõ Ràng giữa Facts & Interpretation, có đầy đủ consent & link Drive 2 bản ghi nối tiếp (12:00:00 - 12:04:30 & 12:05:00 - 12:09:30).
- [x] **Gate 4: Reflection & Revision** — Trả lời thẳng thắn 3 câu hỏi suy ngẫm, chỉ ra lỗi hỏi dẫn dắt và ban hành Revised Conversation Guide hoàn chỉnh.

---
*File được khởi tạo và lưu trữ chuẩn mực theo yêu cầu bài lab Day 02.*
