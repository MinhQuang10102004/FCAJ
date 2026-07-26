---
title: "Event 4: FCAJ x Agentic AI Build Week"
date: 2026-07-25
weight: 4
chapter: false
pre: " <b> 4.4. </b> "
---

# Bài thu hoạch “FCAJ x Agentic AI Build Week: Show Up. Build. Pitch. WIN!”

### Mục Đích Của Sự Kiện

- **Thử thách bản thân trong môi trường Hackathon 24h:** Trải nghiệm quy trình xây dựng sản phẩm từ ý tưởng (Ideation), phát triển MVP dưới áp lực thời gian cho đến khi Pitching trước Ban giám khảo.
- **Thực hành với công nghệ Generative AI & Agentic AI tiên tiến:** Tiếp cận và vận dụng các công cụ AI Agent tiên tiến (Amazon Bedrock AgentCore, Strands Agent, LangFuse, Apify, TinyFish) cùng hạ tầng đám mây AWS.
- **Rèn luyện kỹ năng làm việc nhóm & thiết kế kiến trúc:** Học cách phân chia công việc hiệu quả trong thời gian ngắn, thiết kế kiến trúc giải pháp (Solution Architecture) tối ưu về chi phí và hiệu năng.
- **Giao lưu và kết nối cộng đồng:** Học hỏi kinh nghiệm thực chiến từ các chuyên gia, mentors AWS và các đội ngũ lập trình viên trẻ tài năng trong cộng đồng FCAJ (First Cloud AI Journey).

---

### Danh Sách Diễn Giả & Các Đội Thi Tiêu Biểu

- **Đơn vị tổ chức & Mentors:** Cộng đồng First Cloud AI Journey (FCAJ) & AWS Study Group
- **Đội tuyển Signal Scout:** 
  - Thành viên: Lê Tấn Lực, Đỗ Hoàng Hiếu, Triệu Quốc Hảo, Nguyễn Văn Duy Khiêm, Nguyễn Công Minh, Nguyễn Trần Minh Quân.
  - Dự án: **Signal Scout** - Hệ thống phát hiện sớm các tín hiệu thay đổi chiến lược doanh nghiệp.
- **Đội tuyển 3KA:**
  - Thành viên: Huỳnh An Khương, Nguyễn Quốc Huy, Ngô Quang Khôi, Hoàng Lê Thành Đức, Đặng Nguyễn Phước Lộc, Đặng Trường Hưng.
  - Dự án: **S.H.E.P.H.E.R.D** - Hệ thống giám sát, dự đoán mật độ đám đông và cảnh báo rủi ro hàng đợi thời gian thực.
- **Đội tuyển Plan V:**
  - Thành viên: Phạm Tiến Thuận Phát, Huỳnh Hoàng Long, Lê Minh Nghĩa, Trần Đại Vĩ, Nguyễn An.
  - Dự án: **SA Professional AI Native App** - Trợ lý AI hỗ trợ Solution Architect tự động hóa phân tích yêu cầu, vẽ sơ đồ kiến trúc AWS và ước tính chi phí.

---

### Nội Dung Nổi Bật

#### 1. Tổng quan Hackathon 24h & Xu hướng Agentic AI
- **Chuyển dịch sang Agentic AI Workflow:** Không chỉ dừng lại ở các câu lệnh prompt cơ bản hay chat đơn thuần, xu hướng hiện nay là xây dựng các hệ thống **Multi-Agent** tự chủ có khả năng phối hợp, tự lập kế hoạch (planning), gọi tool (tool-use) và xử lý luồng công việc phức tạp.
- **Trải nghiệm 24h dốc sức:** Từ 9h sáng hôm trước đến 9h sáng hôm sau, các đội trải qua 4 giai đoạn cốt lõi: 
  1. *Đăng ký & Chọn bài toán*: Xác định nỗi đau thực tế của thị trường.
  2. *Xây dựng MVP dưới áp lực*: Thức đêm lập trình, tích hợp AWS API, sửa lỗi liên tục.
  3. *Demo Day & Pitching*: Thuyết trình ý tưởng và trình diễn demo trực tiếp trước Ban giám khảo.
  4. *Đánh giá & Bài học*: Nhận phản hồi sâu sắc từ các chuyên gia.

#### 2. Dự án Signal Scout - Detect Corporate Strategic Changes
- **Bài toán:** Các đội ngũ quản trị rủi ro và chiến lược doanh nghiệp gặp khó khăn trong việc kết nối các dữ liệu phân tán (tin tức, báo cáo, thay đổi nhân sự) để phát hiện sớm các biến động chiến lược của đối thủ hoặc đối tác.
- **Giải pháp & Kiến trúc:**
  - Sử dụng **Apify / TinyFish** để thu thập dữ liệu web đa nguồn và xác minh bằng chứng.
  - Tích hợp **Amazon Bedrock** và **AgentCore Short-Term Memory** cùng **LangFuse** để theo dõi, quản lý luồng dữ liệu agent và tối ưu chi phí token.
  - Xây dựng giao diện Dashboard tương tác trên **AWS Amplify Hosting**, **API Gateway**, **Lambda** và **DynamoDB**.
- **Tối ưu chi phí:** Phân tích chi tiết mức chi phí hạ tầng AWS chỉ từ **$17 - $130/tháng**, giúp doanh nghiệp dễ dàng tiếp cận giải pháp mà vẫn đảm bảo tính minh bạch và có thể kiểm chứng (verifiable evidence).

#### 3. Dự án S.H.E.P.H.E.R.D (Team 3KA) - Smart Human-flow Evaluation & Hazard Detection
- **Bài toán:** Ban quản lý sự kiện và trung tâm thương mại gặp khó khăn khi giám sát hàng đợi và mật độ đám đông qua nhiều camera thủ công, dễ dẫn đến phản ứng chậm khi xảy ra ùn tắc.
- **Giải pháp & Kiến trúc:**
  - Tích hợp **YOLO + ByteTrack** xử lý video real-time để phát hiện và theo dõi dấu vết người di chuyển.
  - Triển khai mô hình trên **Amazon SageMaker** kết hợp với lớp **Agentic AI Layer** (Amazon Bedrock AgentCore + Strands Agent).
  - Cung cấp **Autonomous Monitor** tự động phát hiện nguy cơ ùn tắc và **Operator Copilot** giúp nhân viên tương tác bằng ngôn ngữ tự nhiên để truy vấn chỉ số trực tiếp từ camera.

#### 4. Dự án SA Professional AI Native App (Team Plan V)
- **Bài toán:** Solution Architect mất nhiều thời gian đọc tài liệu BRD/PRD dài hàng chục trang, vẽ sơ đồ hạ tầng thủ công từ trang trắng và ước tính chi phí AWS bằng tay cho từng dự án.
- **Giải pháp & Kiến trúc:**
  - Tự động hóa trích xuất yêu cầu hệ thống từ tài liệu tự nhiên thành danh mục yêu cầu (Requirements Catalogue).
  - Tự động sinh sơ đồ kiến trúc đám mây dạng **Draw.io** dùng bộ **AWS Architecture Icons** chuẩn hóa.
  - Sinh mã hạ tầng dưới dạng mã (**IaC**) và dự toán chi phí AWS sơ bộ cho vùng `ap-southeast-1`.
- **Tác động:** Giảm thời gian chuẩn bị kiến trúc ban đầu từ nhiều giờ/ngày xuống còn vài phút, tăng năng suất và độ chính xác cho đội ngũ kỹ thuật.

---

### Những Gì Học Được

#### Tư Duy Thiết Kế & Xây Dựng Sản Phẩm
- **Small, finished work beats big, broken ideas:** Một sản phẩm hoàn chỉnh với tính năng cốt lõi (MVP) luôn có giá trị vượt trội so với ý tưởng hoành tráng nhưng không chạy được khi demo.
- **Business-First & Evidence-Based AI:** Ứng dụng AI phải luôn bắt nguồn từ bài toán thực tế của người dùng và các câu trả lời của AI Agent cần đi kèm bằng chứng có thể kiểm chứng.

#### Kiến Trúc Kỹ Thuật & Đám Mây AWS
- **Agentic Infrastructure:** Hiểu cách kết hợp giữa mô hình ngôn ngữ lớn (LLM), Agent Orchestrator (Amazon Bedrock AgentCore, Strands Agent) và các dịch vụ quan sát (LangFuse).
- **Computer Vision & Cloud Integration:** Phương pháp kết hợp mô hình thị giác máy tính edge/cloud (YOLO) với hệ thống Copilot dựa trên Agentic AI.
- **Serverless Ecosystem:** Vận dụng linh hoạt AWS Lambda, Amplify, DynamoDB, SageMaker để xây dựng ứng dụng với tốc độ nhanh nhất.

#### Kỹ Năng Mềm & Quản Lý Dự Án
- **Pitching & Rehearsal:** Bài học về cách cô đọng thông điệp sản phẩm trong 3-5 phút thuyết trình và chuẩn bị kịch bản demo kỹ lưỡng.
- **Team Collaboration Under Pressure:** Kỹ năng phân chia vai trò (Dev, Architecture, Pitching) và giữ vững tinh thần đồng đội trong suốt 24 giờ liên tục.

---

### Ứng Dụng Vào Công Việc

- **Áp dụng Agentic Workflow:** Nghiên cứu tích hợp các AI Agents có khả năng tự động hóa tác vụ vào các dự án hiện tại thay vì sử dụng các script tĩnh.
- **Sử dụng dịch vụ AI của AWS:** Áp dụng Amazon Bedrock và các mô hình Foundation Models vào xây dựng các ứng dụng trợ lý ảo (Copilot) cho doanh nghiệp.
- **Rèn luyện quy trình Prototyping nhanh:** Áp dụng bài học về việc đóng gói MVP nhỏ gọn để kiểm thử ý tưởng nhanh chóng trước khi triển khai quy mô lớn.
- **Tối ưu hóa kiến trúc Serverless:** Vận dụng các pattern về thiết kế hệ thống Serverless tiết kiệm chi phí đã học được từ các bài thuyết trình tại sự kiện.

---

### Trải nghiệm trong event

Tham gia **"FCAJ x Agentic AI Build Week"** là một trải nghiệm thực sự bùng nổ, thách thức giới hạn bản thân và mang lại nhiều kỷ niệm đáng nhớ cùng đồng đội:

#### Thử thách 24 giờ vượt qua giới hạn
- Cảm giác trải qua đầy đủ các cung bậc cảm xúc: Lo lắng ban đầu khi tiếp nhận đề bài, tập trung cao độ trong giai đoạn "In the zone", thức đêm debugging đến 3h sáng cùng vài lon Redbull và KFC, và cuối cùng là sự vỡ òa tự hào khi sản phẩm chạy thành công.
- Học được cách "sống sót" và giữ sự tỉnh táo để phối hợp nhịp nhàng giữa các thành viên trong nhóm dưới áp lực thời gian khắt khe.

#### Học hỏi từ môi trường chuyên nghiệp
- Trực tiếp lắng nghe phản hồi sắc bén và những gợi ý quý giá từ Ban giám khảo và Mentors của AWS và FCAJ.
- Quan sát các đội thi khác trình bày các ý tưởng đột phá, từ đó mở rộng góc nhìn về khả năng ứng dụng thực tế của Agentic AI.

#### Kết nối cộng đồng
- Gặp gỡ và giao lưu với những người bạn cùng chung niềm đam mê công nghệ cloud và AI.
- Tinh thần "Show Up. Build. Pitch. WIN!" đã tiếp thêm động lực mạnh mẽ để tiếp tục hành trình khám phá công nghệ mới.

#### Một số hình ảnh khi tham gia sự kiện
* Thêm các hình ảnh của các bạn tại đây

> **Tổng kết:** Sự kiện không chỉ là một cuộc thi Hackathon thuần túy mà là một hành trình học tập thực chiến vô giá, giúp nâng cao kỹ năng chuyên môn về Agentic AI/AWS, rèn luyện bản lĩnh làm việc nhóm và truyền cảm hứng mạnh mẽ trên con đường phát triển sự nghiệp.
