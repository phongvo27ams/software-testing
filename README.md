# SOFTWARE TESTING

# Software Testing Fundamentals

## Basic Concepts of Software Testing

### Definition of Software Testing and the Importance of Testing

Theo định nghĩa chuẩn quốc tế **ISTQB Foundation Level**, kiểm thử phần mềm không đơn thuần là việc "chạy thử phần mềm để tìm lỗi". Đó là một quy trình gồm nhiều hoạt động (lập kế hoạch, phân tích, thiết kế, thực thi, báo cáo) bao gồm cả kiểm thử tĩnh (**Static Testing** - xem xét tài liệu, mã nguồn mà không chạy chương trình) và kiểm thử động (**Dynamic Testing** - thực thi phần mềm trên môi trường máy tính), nhằm mục đích xác minh (**Verification** - làm đúng theo đặc tả kỹ thuật) và thẩm định (**Validation** - đáp ứng đúng nhu cầu thực tế của người dùng), đồng thời cung cấp thông tin về chất lượng sản phẩm cho các bên liên quan. Hơn nữa, theo nguyên lý kiểm thử số 3 (Early Testing - Kiểm thử sớm), các hoạt động kiểm thử nên được bắt đầu càng sớm càng tốt trong vòng đời phát triển phần mềm để tối ưu hóa thời gian và chi phí.

- Verification (Xác minh - "Are we building the product right?"): Là quá trình đánh giá xem hệ thống có tuân thủ đúng các yêu cầu kỹ thuật và tài liệu đặc tả đã đề ra ở giai đoạn trước hay không. Nếu lập trình viên đã làm đúng 100% những gì được viết trong tài liệu SRS, hệ thống không có lỗi kỹ thuật, thì Verification đạt yêu cầu.
- Validation (Thẩm định - "Are we building the right product?"): Là quá trình đánh giá xem hệ thống thực tế có đáp ứng được nhu cầu, mong đợi và giải quyết được bài toán thực tiễn của người dùng cuối hay không. Ví dụ, một ứng dụng ngân hàng thiếu bước xác thực bảo mật (OTP/sinh trắc học) là không an toàn và không thể đưa vào sử dụng thực tế, do đó Validation thất bại.

Kiểm thử phần mềm không chỉ là công cụ kiểm tra sự tuân thủ máy móc theo văn bản, mà còn đóng vai trò như một bộ lọc chất lượng mang tính **phản biện nghiệp vụ**. Kiểm thử viên phải đứng ở góc độ của người dùng cuối và bối cảnh vận hành thực tế để đặt câu hỏi về tính hợp lý và an toàn của sản phẩm, ngay cả khi tài liệu đặc tả có sự thiếu sót. Một sản phẩm chỉ thực sự có chất lượng khi thỏa mãn đồng thời cả Verification và Validation.

Trong kỹ thuật phần mềm, tầm quan trọng của kiểm thử được chứng minh qua việc ngăn ngừa các lỗi nghiêm trọng lọt ra môi trường vận hành thực tế (Production). Khi phần mềm được sử dụng trong các hoạt động kinh doanh cốt lõi, một khiếm khuyết nhỏ cũng có thể dẫn đến thiệt hại tài chính khổng lồ, sụp đổ uy tín thương hiệu, mất thị phần và vi phạm pháp luật. Đồng thời, theo mô hình kinh tế học trong kiểm thử, chi phí sửa lỗi tăng theo cấp số nhân qua từng giai đoạn của dự án (chi phí sửa lỗi sau khi phát hành có thể cao gấp 10 đến 100 lần so với khi phát hiện ở giai đoạn kiểm thử).

Một trong những mục tiêu quan trọng của kiểm thử là cung cấp thông tin khách quan, chính xác về **mức độ chất lượng hiện tại** và **các rủi ro còn tồn đọng** của đối tượng kiểm thử, giúp các bên liên quan (Stakeholders/PM) đưa ra quyết định sáng suốt (ví dụ: quyết định có cho phép phát hành sản phẩm hay không). Kiểm thử viên không phải là người tự ý cấm phát hành, nhưng có trách nhiệm phân tích rõ hậu quả của các lỗi chưa được sửa để bảo vệ dự án khỏi thảm họa vận hành.

Về vai trò của đội ngũ Kiểm thử viên (Tester) độc lập, theo Tâm lý học trong kiểm thử (Psychology of Testing) và tính chất Kiểm thử độc lập (Independence of Testing), con người có xu hướng mắc phải thiên kiến xác nhận (Confirmation Bias) khi tự kiểm tra mã nguồn của chính mình — lập trình viên thường có xu hướng kiểm thử theo đúng những luồng logic mà họ đã lập trình, dẫn đến việc vô tình bỏ qua các trường hợp ngoại lệ hoặc các lỗ hổng phát sinh từ sự hiểu sai yêu cầu nghiệp vụ ban đầu. Ngoài ra, tư duy của lập trình viên là tư duy **xây dựng** (tập trung vào việc làm cho code chạy được), trong khi tư duy của kiểm thử viên là tư duy **phản biện** (tập trung vào việc tìm ra các kịch bản ngoại lệ làm hệ thống sụp đổ).

Hơn nữa, Unit Test chỉ kiểm tra từng hàm hoặc từng module riêng lẻ một cách cô lập, trong khi phần lớn các lỗi nghiêm trọng lại xuất hiện khi các module tích hợp với nhau hoặc dưới góc nhìn trải nghiệm tổng thể của người dùng cuối. Sự tham gia của Kiểm thử viên độc lập với góc nhìn khách quan, tư duy phản biện và không bị chi phối bởi giả định của người viết code chính là chốt chặn an toàn cần thiết để đảm bảo sản phẩm thực sự hoàn thiện trước khi đến tay khách hàng.

### Error, Defect (Bug), and Failure

Error (Sai sót của con người): Là hành động sai lầm của con người (lập trình viên, chuyên viên phân tích nghiệp vụ BA, người thiết kế...) tạo ra một kết quả không chính xác. Nguyên nhân có thể do thiếu kinh nghiệm, áp lực tiến độ, mệt mỏi, giao tiếp hiểu lầm hoặc kiến thức nghiệp vụ chưa vững.

Defect/Bug (Khiếm khuyết trong sản phẩm): Là hệ quả trực tiếp từ Error của con người, tồn tại dưới dạng một đoạn mã nguồn sai, một cấu hình sai hoặc một dòng mô tả sai nằm bên trong các sản phẩm công việc (tài liệu đặc tả SRS, bản thiết kế, mã nguồn...). Khi phần mềm chưa chạy, Defect nằm im ở trạng thái tĩnh.

Failure (Sự cố vận hành): Là biểu hiện sai lệch của phần mềm so với kết quả mong đợi khi chương trình được thực thi (chạy) và kích hoạt trúng vào vị trí có chứa Defect.

::: info INFO
Defect không chỉ tồn tại trong mã nguồn (Code), mà tồn tại trong mọi sản phẩm công việc (Work Products) của quy trình phát triển phần mềm — bao gồm tài liệu đặc tả yêu cầu (SRS), tài liệu thiết kế (Design), kịch bản kiểm thử (Test Cases) và hướng dẫn sử dụng. Việc thực hiện Kiểm thử tĩnh (**Static Testing**) ngay từ đầu sẽ giúp phát hiện Defect này trước khi nó lây lan sang mã nguồn.

- Con người làm ra $\rightarrow$ Error
- Tài liệu/Mã nguồn chứa $\rightarrow$ Defect/Bug
- Phần mềm khi chạy bộc lộ ra $\rightarrow$ Failure

Không phải mọi Defect đều dẫn đến Failure, và một Failure cũng có thể xuất phát từ yếu tố môi trường như bức xạ, từ trường, hỏng phần cứng chứ không nhất thiết do Defect trong code.
:::

### Quality Assurance and Quality Control

Mối quan hệ giữa các khái niệm này mang tính chất bao hàm từ rộng đến hẹp: Quality Management $\supset$ QA $\supset$ QC $\supset$ Testing.

- QA (Đảm bảo chất lượng): Hướng tới **quy trình** (Process-oriented), mang tính **phòng ngừa** (Preventive), nhằm tạo ra niềm tin rằng sản phẩm sẽ đạt chất lượng thông qua việc tuân thủ quy trình chuẩn.
- QC (Kiểm soát chất lượng): Hướng tới **sản phẩm** (Product-oriented), mang tính **phát hiện và khắc phục** (Detective/Corrective), bao gồm các hoạt động kiểm tra, đánh giá sản phẩm công việc (work products) để tìm khiếm khuyết.
- Testing (Kiểm thử phần mềm): Là một hoạt động kỹ thuật cốt lõi nằm bên trong QC, bao gồm cả kiểm thử tĩnh (rà soát tài liệu/mã nguồn) và kiểm thử động (chạy phần mềm) để phát hiện lỗi và đánh giá chất lượng sản phẩm.

## Seven Testing Principles

Có bảy nguyên lý kiểm thử cơ bản đóng vai trò kim chỉ nam chung cho mọi hoạt động đảm bảo chất lượng phần mềm, bất kể mô hình phát triển hay loại hình dự án:

1. **Testing shows the presence, not the absence of defects** (Kiểm thử chỉ ra sự hiện diện của khiếm khuyết, không chứng minh được sự vắng mặt của chúng): Kiểm thử có thể phát hiện lỗi đang tồn tại trong phần mềm, từ đó làm giảm xác suất còn sót lại các lỗi chưa được tìm thấy. Tuy nhiên, ngay cả khi không tìm thấy bất kỳ lỗi nào sau khi thực thi kiểm thử, điều đó vẫn không phải là bằng chứng chứng minh phần mềm hoàn toàn sạch lỗi (100% không có khiếm khuyết).

2. **Exhaustive testing is impossible** (Kiểm thử vét cạn là bất khả thi): Việc kiểm thử tất cả các tổ hợp đầu vào và điều kiện tiên quyết là không thể thực hiện trong thực tế (ngoại trừ những trường hợp cực kỳ đơn giản). Thay vì cố gắng kiểm thử mọi thứ, kiểm thử viên phải sử dụng các kỹ thuật thiết kế kiểm thử, phân tích rủi ro (Risk Analysis) và sắp xếp ưu tiên để tập trung nỗ lực vào những khu vực trọng yếu nhất.

3. **Early testing saves time and money** (Kiểm thử sớm giúp tiết kiệm thời gian và chi phí): Những khiếm khuyết được phát hiện và khắc phục sớm ngay từ giai đoạn phân tích yêu cầu hoặc thiết kế (thông qua Static Testing như rà soát tài liệu) sẽ có chi phí xử lý thấp hơn rất nhiều so với khi để lỗi lây lan sang giai đoạn lập trình, kiểm thử hệ thống hoặc vận hành thực tế. Do đó, các hoạt động kiểm thử (cả tĩnh và động) cần bắt đầu sớm nhất có thể trong vòng đời phát triển phần mềm (tư duy Shift-left).

4. **Defects cluster together** (Các khiếm khuyết có xu hướng tập trung thành cụm): Trong thực tế dự án, một số lượng nhỏ các module hoặc thành phần phần mềm thường chứa phần lớn các khiếm khuyết được phát hiện trước và sau phát hành (tương ứng với nguyên lý Pareto 80/20). Các cụm lỗi dự đoán được và cụm lỗi thực tế quan sát từ lịch sử là đầu vào quan trọng cho phân tích rủi ro nhằm tập trung nguồn lực kiểm thử đúng trọng tâm.

5. **Tests wear out** (Các bài kiểm thử bị hao mòn — Beware of the pesticide paradox/Nghịch lý thuốc trừ sâu): Nếu các bài kiểm thử giống hệt nhau được lặp đi lặp lại nhiều lần, theo thời gian chúng sẽ dần mất đi hiệu quả trong việc phát hiện các khiếm khuyết mới. Để khắc phục hiện tượng này, bộ kịch bản kiểm thử và dữ liệu kiểm thử cần được rà soát, chỉnh sửa thường xuyên, đồng thời viết mới kịch bản để bao phủ các phần mềm vừa thay đổi hoặc các hướng tiếp cận chưa từng khai thác.

6. **Testing is context dependent** (Kiểm thử phụ thuộc vào ngữ cảnh): Không tồn tại một phương pháp hay mức độ kiểm thử duy nhất áp dụng đồng loạt cho mọi phần mềm. Cách thức tổ chức kiểm thử phải được điều chỉnh tùy theo ngữ cảnh cụ thể: mức độ an toàn của lĩnh vực (y tế, hàng không khác với trang tin tức), rủi ro kinh doanh, yêu cầu pháp lý, công nghệ và mô hình phát triển (Agile khác với Waterfall).

7. **Absence-of-defects fallacy** (Ngụy biện về việc không có khiếm khuyết — còn gọi là Absence-of-errors is a fallacy): Quan niệm cho rằng chỉ cần tìm và sửa hết lỗi kỹ thuật là hệ thống chắc chắn thành công là một ngụy biện. Việc xác minh (Verification) hệ thống vận hành không lỗi theo đặc tả sẽ trở nên vô nghĩa nếu hệ thống không đáp ứng nhu cầu thực tế của người dùng, khó sử dụng trong bối cảnh vận hành hoặc không mang lại giá trị kinh doanh (Validation).

## Software Development Life Cycle (SDLC)

### Standard Stages in the SDLC

**Software Development Life Cycle (SDLC)** là một quy trình có cấu trúc nhằm định nghĩa chuỗi các giai đoạn để xây dựng, triển khai và duy trì một hệ thống phần mềm đạt chất lượng, đúng tiến độ và tối ưu chi phí. Dù các mô hình phát triển (Waterfall, V-Model, Iterative hay Agile/Scrum) có cách sắp xếp thứ tự và độ dài chu kỳ khác nhau, bản chất của một hệ thống phần mềm vẫn đi qua bảy giai đoạn cốt lõi sau:

1. **Lập kế hoạch và Nghiên cứu khả thi (Planning & Feasibility Study)**
- Mục tiêu: Xác định bài toán kinh doanh, phạm vi tổng thể, ngân sách, nhân sự, lịch trình dự kiến và nhận diện các rủi ro lớn ở tầm chiến lược.
- Hoạt động trọng tâm: Đánh giá Tính khả thi (Feasibility) trên các phương diện kỹ thuật, kinh tế, pháp lý, vận hành và tiến độ; lập Kế hoạch Quản lý Dự án tổng thể (Project Management Plan).
- Vai trò của QA: Tham gia ước lượng sơ bộ nỗ lực kiểm thử, nhận diện rủi ro chất lượng sớm và xác định nhu cầu về môi trường, công cụ kiểm thử.

2. **Thu thập và Phân tích yêu cầu (Requirement Gathering & Analysis)**
- Mục tiêu: Khai thác, phân tích và thống nhất chi tiết mọi yêu cầu chức năng và phi chức năng từ các bên liên quan.
- Sản phẩm đầu ra chính: Tài liệu đặc tả yêu cầu phần mềm (SRS), tài liệu yêu cầu nghiệp vụ (BRD), hoặc danh sách User Stories kèm Acceptance Criteria.
- Vai trò của QA: Thực hiện kiểm thử tĩnh (rà soát tài liệu yêu cầu) để phát hiện điểm mơ hồ, mâu thuẫn, thiếu sót; đánh giá tính kiểm thử được (Testability); đặt câu hỏi làm rõ (Q&A) với BA/PO và bắt đầu lập Test Plan.

3. **Thiết kế hệ thống (System Design)**
- Mục tiêu: Chuyển hóa các yêu cầu nghiệp vụ thành bản thiết kế kỹ thuật làm kim chỉ nam cho giai đoạn lập trình. Giai đoạn này thường chia thành hai tầng:
- Thiết kế kiến trúc mức cao (HLD - High-Level Design): Xác định kiến trúc tổng thể hệ thống, các phân hệ/dịch vụ (microservices), luồng dữ liệu giữa các thành phần, công nghệ nền tảng và hạ tầng triển khai.
- Thiết kế chi tiết mức thấp (LLD - Low-Level Design): Mô tả chi tiết cấu trúc bảng cơ sở dữ liệu (Database Schema), đặc tả giao diện lập trình (API Specification), máy trạng thái, thuật toán xử lý chi tiết và thiết kế giao diện người dùng (UI/UX).
- Vai trò của QA: Tham gia Technical Review cho tài liệu thiết kế để phát hiện lỗ hổng kiến trúc, rủi ro hiệu năng hoặc bảo mật; bắt đầu thiết kế điều kiện kiểm thử, kịch bản kiểm thử cấp hệ thống/tích hợp và chuẩn bị cấu trúc môi trường kiểm thử.

4. **Phát triển và Lập trình (Implementation/Coding)**
- Mục tiêu: Hiện thực hóa bản thiết kế thành mã nguồn phần mềm hoạt động được theo đúng chuẩn mã hóa (Coding Standards).
- Hoạt động trọng tâm: Lập trình viên viết mã, quản lý phiên bản mã nguồn (Git), thực hiện phân tích tĩnh (Static Analysis), rà soát mã nguồn chéo (Code Review) và viết kiểm thử đơn vị (Unit Testing).
- Vai trò của QA: Hoàn thiện bộ kịch bản kiểm thử chi tiết, chuẩn bị dữ liệu kiểm thử (Test Data), thiết lập môi trường kiểm thử (Staging/QA Environment) và phối hợp kiểm thử sớm từng thành phần hoàn thiện.

5. **Kiểm thử phần mềm (Testing)**
- Mục tiêu: Xác minh (Verification) và xác nhận (Validation) phần mềm nhằm phát hiện khiếm khuyết, đánh giá mức độ đáp ứng yêu cầu chức năng và phi chức năng trước khi phát hành.
- Hoạt động trọng tâm: Thực thi đầy đủ các cấp độ kiểm thử (Integration Testing, System Testing, Acceptance Testing - UAT), quản lý vòng đời lỗi (Defect Lifecycle), kiểm thử lại (Confirmation Testing), kiểm thử hồi quy (Regression Testing) và đánh giá tiêu chí kết thúc (Exit Criteria).

6. **Triển khai (Deployment/Release)**
- Mục tiêu: Đưa phần mềm đã đạt chuẩn chất lượng lên môi trường vận hành thực tế (Production) để người dùng cuối sử dụng an toàn.
- Hoạt động trọng tâm: Đóng gói bản phát hành, chuyển đổi dữ liệu (Data Migration), lựa chọn chiến lược triển khai giảm thiểu rủi ro (như triển khai theo giai đoạn - Phased Rollout, triển khai thăm dò - Canary Release, hoặc Blue-Green Deployment), chuẩn bị kế hoạch quay lui (Rollback Plan) và thực hiện kiểm tra xác minh nhanh sau triển khai (Production Smoke Test).

7. **Vận hành và Bảo trì (Operations & Maintenance)**
- Mục tiêu: Giám sát hệ thống hoạt động ổn định lâu dài ngoài thực tế, hỗ trợ người dùng và liên tục điều chỉnh phần mềm theo biến động thực tiễn.
- Theo chuẩn kỹ thuật phần mềm, bảo trì được phân thành bốn loại hình kinh điển:
  - Bảo trì khắc phục (Corrective Maintenance): Sửa chữa các lỗi và sự cố thực tế phát sinh sau khi hệ thống đã đi vào vận hành.
  - Bảo trì thích nghi (Adaptive Maintenance): Điều chỉnh phần mềm để tương thích với sự thay đổi của môi trường bên ngoài như hệ điều hành mới, phần cứng mới, chuẩn giao tiếp mới hoặc quy định pháp luật mới.
  - Bảo trì hoàn thiện (Perfective Maintenance): Bổ sung tính năng mới, cải tiến giao diện hoặc nâng cao trải nghiệm theo phản hồi và nhu cầu mở rộng của người dùng.
  - Bảo trì phòng ngừa (Preventive Maintenance): Tái cấu trúc mã nguồn (Refactoring), tối ưu hóa cơ sở dữ liệu hoặc nâng cấp kiến trúc nội tại nhằm ngăn ngừa sự cố tiềm ẩn và tăng khả năng bảo trì trong tương lai.

### Common Software Development Models

Việc lựa chọn mô hình vòng đời phát triển phần mềm (**SDLC Model**) ảnh hưởng trực tiếp đến thời điểm bắt đầu kiểm thử, mức độ chi tiết của tài liệu kiểm thử, cách thức xử lý thay đổi yêu cầu và vai trò phối hợp của đội ngũ QA:

1. **Waterfall (Mô hình thác nước)**
- Các giai đoạn (Phân tích yêu cầu, Thiết kế, Lập trình, Kiểm thử, Triển khai, Bảo trì) diễn ra tuần tự nối tiếp nhau; giai đoạn sau chỉ bắt đầu khi giai đoạn trước đã hoàn tất và được phê duyệt chính thức.
- Phù hợp với các dự án có yêu cầu cố định, rõ ràng ngay từ đầu, ít biến động và ràng buộc chặt chẽ theo hợp đồng hoặc quy định pháp lý.
- Hạn chế lớn đối với kiểm thử: hoạt động kiểm thử động thường bị dồn về giai đoạn cuối, chi phí sửa lỗi nếu phát hiện muộn rất cao và khả năng thích ứng khi yêu cầu thay đổi giữa chừng rất thấp.

2. **V-Model (Mô hình chữ V)**
- Là mô hình phát triển tuần tự có cấu trúc đối xứng chặt chẽ giữa nhánh phát triển (bên trái) và nhánh kiểm thử (bên phải). Mỗi giai đoạn phát triển tạo ra cơ sở kiểm thử (Test Basis) trực tiếp cho cấp độ kiểm thử tương ứng:
  - Yêu cầu nghiệp vụ/người dùng $\rightarrow$ Acceptance Testing
  - Đặc tả hệ thống $\rightarrow$ System Testing
  - Thiết kế kiến trúc/giao diện $\rightarrow$ Integration Testing
  - Thiết kế chi tiết/Mã nguồn $\rightarrow$ Unit Testing.
- Nhấn mạnh nguyên lý kiểm thử sớm: việc thiết kế kiểm thử được thực hiện song song ngay khi tài liệu đặc tả và thiết kế ở nhánh trái hoàn thành, thay vì chờ đến khi lập trình xong. Rất phù hợp với các hệ thống yêu cầu độ an toàn, độ tin cậy và tính tuân thủ nghiêm ngặt (Safety-critical Systems).

3. **Iterative (Mô hình lặp)**
- Hệ thống được xây dựng, kiểm thử và hoàn thiện dần qua nhiều vòng lặp (Iterations) kế tiếp nhau. Vòng lặp đầu tiên thường tập trung xây dựng phần lõi kiến trúc và các chức năng cốt lõi để chạy thử, đánh giá rủi ro; các vòng lặp tiếp theo mở rộng dần quy mô, tinh chỉnh thuật toán và hoàn thiện tính năng dựa trên phản hồi và kết quả kiểm thử của vòng trước.
- Đặc điểm kiểm thử: mỗi vòng lặp đều có đầy đủ các hoạt động thiết kế, lập trình và kiểm thử; tầm quan trọng của Regression Testing tăng dần qua từng vòng lặp để đảm bảo phần mở rộng mới không làm hỏng phần lõi đã ổn định.

4. **Agile/Scrum (Mô hình linh hoạt/Khung làm việc Scrum)**
- Phát triển phần mềm theo hướng lặp và gia tăng trong các chu kỳ ngắn cố định gọi là Sprint (thường từ 1 đến 4 tuần), hướng tới việc bàn giao liên tục phần mềm hoạt động được (Increment) đạt chuẩn chất lượng (Definition of Done - DoD).
- Đề cao sự cộng tác liên chức năng (Cross-functional Team), sẵn sàng đón nhận thay đổi yêu cầu thông qua việc cập nhật Product Backlog, và thực hiện kiểm thử liên tục song song với lập trình trong suốt Sprint.
- Trong Scrum, QA không đứng tách biệt ở cuối quy trình mà tham gia sâu vào các sự kiện (Backlog Refinement, Sprint Planning, Daily Scrum, Sprint Review, Sprint Retrospective) để phòng ngừa lỗi sớm và bảo vệ chất lượng của từng Increment.

## Software Testing Life Cycle (STLC)

**STLC (Software Testing Life Cycle)** là một chuỗi các hoạt động kiểm thử cụ thể được thực hiện một cách có hệ thống nhằm đảm bảo các mục tiêu chất lượng của phần mềm được đáp ứng. Khác với SDLC (tập trung vào toàn bộ vòng đời xây dựng phần mềm), STLC chỉ tập trung vào các hoạt động liên quan đến kiểm thử và chạy song song với nhiều giai đoạn của SDLC.

Mỗi giai đoạn trong STLC đều được kiểm soát chặt chẽ bằng Tiêu chí đầu vào (Entry Criteria) — các điều kiện tiên quyết phải thỏa mãn trước khi bắt đầu — và Tiêu chí đầu ra (Exit Criteria) — các điều kiện bắt buộc phải đạt được trước khi kết thúc giai đoạn đó.

1. **Giai đoạn 1: Phân tích yêu cầu (Requirement Analysis)**
- Mục tiêu: Đọc hiểu tài liệu yêu cầu (SRS, User Stories, Acceptance Criteria) dưới góc độ kiểm thử để xác định *cần kiểm thử cái gì* (What to test).
- Hoạt động chính: Rà soát tính kiểm thử được (Testability), phát hiện điểm mơ hồ/mâu thuẫn để trao đổi (Q&A) với BA/PO, xác định các loại hình kiểm thử cần thiết, đánh giá tính khả thi của tự động hóa kiểm thử (Automation Feasibility).
- Sản phẩm đầu ra: Ma trận truy vết yêu cầu (RTM - Requirements Traceability Matrix) phiên bản đầu, Báo cáo đánh giá khả thi tự động hóa, Danh sách câu hỏi làm rõ yêu cầu.

2. **Giai đoạn 2: Lập kế hoạch kiểm thử (Test Planning)**
- Mục tiêu: Xác định chiến lược, phạm vi, nguồn lực, lịch trình và cách thức quản trị rủi ro cho toàn bộ đợt kiểm thử (*kiểm thử như thế nào* - How to test).
- Hoạt động chính: Xác định phạm vi kiểm thử (In-scope và Out-of-scope), ước lượng nỗ lực và chi phí, phân công vai trò/nhiệm vụ, lựa chọn công cụ kiểm thử, lập kế hoạch đào tạo (nếu cần), xác định rủi ro và phương án dự phòng.
- Sản phẩm đầu ra: Tài liệu Kế hoạch kiểm thử (Test Plan), Tài liệu Chiến lược kiểm thử (Test Strategy), Bảng ước lượng nỗ lực (Effort Estimation).

3. **Giai đoạn 3: Phát triển kịch bản kiểm thử (Test Case Development)**
- Mục tiêu: Tạo lập, rà soát và phê duyệt các bộ kịch bản kiểm thử chi tiết cùng dữ liệu kiểm thử tương ứng.
- Hoạt động chính: Thiết kế Test Cases/Test Scripts bằng các kỹ thuật kiểm thử phù hợp (EP, BVA, Decision Table...), chuẩn bị dữ liệu kiểm thử (Test Data), rà soát chéo (Peer Review) và chốt phiên bản chuẩn (Baseline), cập nhật ánh xạ vào bảng RTM.
- Sản phẩm đầu ra: Bộ Test Cases/Test Scripts đã được phê duyệt, Bộ Test Data, Bảng RTM cập nhật.

4. **Giai đoạn 4: Thiết lập môi trường kiểm thử (Test Environment Setup)**
- Mục tiêu: Xây dựng và xác minh hạ tầng phần cứng, phần mềm, mạng và dữ liệu nơi các bài kiểm thử sẽ được thực thi.
- Hoạt động chính: Cài đặt máy chủ, cơ sở dữ liệu, cấu hình kết nối các dịch vụ bên thứ ba (hoặc giả lập Mock/Stub), nạp dữ liệu kiểm thử, và chạy Smoke Testing để xác nhận môi trường đã sẵn sàng hoạt động.
- Sản phẩm đầu ra: Môi trường kiểm thử sẵn sàng (Ready Test Environment), Báo cáo kết quả Smoke Testing xác nhận môi trường.

5. **Giai đoạn 5: Thực thi kiểm thử (Test Execution)**
- Mục tiêu: Chạy các kịch bản kiểm thử trên bản dựng phần mềm, ghi nhận kết quả thực tế so với kết quả kỳ vọng và quản lý khiếm khuyết.
- Hoạt động chính: Thực thi Test Cases (thủ công và tự động), ghi nhận báo cáo lỗi (Defect Reporting) theo vòng đời lỗi, thực hiện kiểm thử lại (Re-testing) sau khi lập trình viên sửa lỗi, chạy kiểm thử hồi quy (Regression Testing), cập nhật trạng thái thực thi (Pass, Fail, Blocked) và bảng RTM.
- Sản phẩm đầu ra: Kết quả thực thi kiểm thử (Test Execution Logs), Danh sách báo cáo lỗi (Defect Reports), Bảng RTM cập nhật trạng thái cuối.

6. **Giai đoạn 6: Đóng chu kỳ kiểm thử (Test Cycle Closure)**
- Mục tiêu: Đánh giá tổng thể chất lượng sản phẩm so với tiêu chí kết thúc, tổng hợp số liệu, rút kinh nghiệm và lưu trữ tài sản kiểm thử.
- Hoạt động chính: Đối chiếu kết quả với Exit Criteria, thu thập và phân tích các chỉ số đo lường kiểm thử (Test Metrics như tỷ lệ đạt, mật độ lỗi, hiệu quả phát hiện lỗi), tổ chức họp tổng kết rút kinh nghiệm (Lessons Learned/Retrospective), lưu trữ toàn bộ Testware (kịch bản, dữ liệu, báo cáo) cho các dự án hoặc đợt bảo trì sau.
- Sản phẩm đầu ra: Báo cáo tổng kết kiểm thử (Test Summary Report/Test Closure Report), Tài liệu bài học kinh nghiệm (Lessons Learned), Kho lưu trữ Testware.

# Testing Levels and Testing Types

## Testing Levels

### Unit Testing

**Unit Testing (Kiểm thử đơn vị/Component Testing)** là cấp độ kiểm thử đầu tiên trong vòng đời kiểm thử động (Dynamic Testing), tập trung đánh giá các thành phần nhỏ nhất có thể kiểm thử độc lập được của hệ thống.

1. **Đối tượng kiểm thử (Test Basis & Test Objects):**
- Đối tượng: Các mô-đun, hàm (functions/methods), lớp (classes), thủ tục (procedures) hoặc các thành phần độc lập nhỏ nhất trong mã nguồn.
- Tài liệu căn cứ: Tài liệu thiết kế chi tiết (**LLD - Low-Level Design**), mô hình dữ liệu, đặc tả thành phần.

2. **Người thực hiện và Môi trường (Who & Environment):**
- Thường do chính Lập trình viên (Developer) viết và thực hiện trực tiếp trên mã nguồn của mình, sử dụng các khung kiểm thử đơn vị (Unit Testing Frameworks như JUnit, NUnit, PyTest, Jest...) và các kỹ thuật giả lập sự phụ thuộc (Mocking/Stubbing).
- Môi trường kiểm thử thường tách biệt với môi trường tích hợp chung, cô lập thành phần đang kiểm thử khỏi các thành phần phụ thuộc bên ngoài (cơ sở dữ liệu thật, API thanh toán thật, dịch vụ bên thứ ba...).

3. **Mục đích chính:**
- Phát hiện sớm các khiếm khuyết (Defects) về logic tính toán, xử lý điều kiện rẽ nhánh, giá trị biên và luồng điều khiển ngay tại cấp độ mã nguồn trước khi ghép nối các thành phần với nhau.
- Tạo nền tảng mã nguồn ổn định để chuyển sang các cấp độ kiểm thử cao hơn (Integration Testing và System Testing).

4. **Giới hạn của Unit Testing:**
- Unit Testing kiểm tra từng thành phần riêng lẻ nên không thể phát hiện các lỗi phát sinh do sự tương tác/giao tiếp sai lệch giữa nhiều mô-đun khi ghép nối (đó là nhiệm vụ của Integration Testing) hoặc các lỗi về luồng nghiệp vụ đầu-cuối, hiệu năng toàn hệ thống hay trải nghiệm người dùng (System Testing/Acceptance Testing).

### Integration Testing

**Integration Testing (Kiểm thử tích hợp)** là cấp độ kiểm thử diễn ra sau khi từng thành phần đơn lẻ đã vượt qua kiểm thử đơn vị (Unit Testing).

Mục tiêu cốt lõi:

- Tập trung phát hiện các khiếm khuyết (Defects) trong giao diện (interfaces) và sự tương tác/giao tiếp dữ liệu (interactions) giữa các thành phần đã được tích hợp (Component Integration Testing) hoặc giữa các hệ thống/dịch vụ khác nhau (System Integration Testing — như tích hợp qua API, Microservices, cổng thanh toán bên thứ ba).
- Kiểm thử tích hợp không kiểm tra lại chi tiết logic nội bộ của từng hàm đơn lẻ (việc này thuộc về Unit Testing), mà tập trung vào việc dữ liệu truyền từ mô-đun này sang mô-đun khác có đúng định dạng, đúng kiểu dữ liệu, đúng thứ tự gọi hàm và xử lý đúng các mã lỗi trả về hay không.

Bốn phương pháp tích hợp cơ bản (Integration Strategies):

1. **Big Bang (Tích hợp một lần/Bùng nổ lớn):** Chờ tất cả các mô-đun hoàn thành lập trình xong mới ghép nối toàn bộ lại cùng một lúc để kiểm thử.

- Ưu điểm: Không cần tốn công viết các mô-đun giả lập (Stubs và Drivers); phù hợp với hệ thống rất nhỏ.
- Nhược điểm: Khó khoanh vùng và xác định nguyên nhân gốc rễ khi phát sinh lỗi; phải chờ đợi lâu mới bắt đầu kiểm thử được; các mô-đun quan trọng không được ưu tiên kiểm thử sớm.

2. **Top-down (Tích hợp từ trên xuống):** Bắt đầu tích hợp và kiểm thử từ các mô-đun điều khiển cấp cao (giao diện người dùng, luồng điều phối chính) xuống dần các mô-đun xử lý nghiệp vụ và truy xuất dữ liệu cấp thấp bên dưới.

- Công cụ hỗ trợ: Sử dụng **Stubs (Cuống giả)** để mô phỏng tạm thời các mô-đun cấp dưới chưa được lập trình xong (trả về dữ liệu cố định cho mô-đun cấp trên).
- Ưu điểm: Kiểm thử sớm được các luồng điều khiển chính và giao diện người dùng (dễ trình diễn nguyên mẫu sớm cho khách hàng).
- Nhược điểm: Các mô-đun xử lý logic cốt lõi và cơ sở dữ liệu ở tầng dưới bị kiểm thử muộn; tốn chi phí viết nhiều Stub.

3. **Bottom-up (Tích hợp từ dưới lên):** Bắt đầu tích hợp và kiểm thử từ các mô-đun nền tảng cấp thấp (thao tác cơ sở dữ liệu, thư viện tính toán lõi, tiện ích hệ thống) đi lên dần các mô-đun điều phối cấp cao.

- Công cụ hỗ trợ: Sử dụng **Drivers (Trình điều khiển giả)** để đóng vai trò gọi hàm và truyền dữ liệu đầu vào cho các mô-đun cấp dưới khi mô-đun cấp trên chưa hoàn thiện.
- Ưu điểm: Các mô-đun xử lý dữ liệu quan trọng ở tầng thấp được kiểm thử sớm và kỹ lưỡng; dễ khoanh vùng lỗi ở tầng nền tảng.
- Nhược điểm: Giao diện người dùng và luồng điều phối tổng thể chỉ nhìn thấy ở giai đoạn cuối cùng; tốn chi phí viết nhiều Driver.

4. **Sandwich/Hybrid (Tích hợp kết hợp):** Kết hợp đồng thời cả hai hướng Top-down (từ tầng giao diện đi xuống) và Bottom-up (từ tầng cơ sở dữ liệu đi lên) để gặp nhau ở tầng xử lý nghiệp vụ trung gian, giúp rút ngắn thời gian chờ đợi.

### System Testing

**System Testing (Kiểm thử hệ thống)** là cấp độ kiểm thử đánh giá toàn bộ hệ thống phần mềm hoặc sản phẩm hoàn chỉnh trong một môi trường tương đương hoặc mô phỏng sát nhất với môi trường vận hành thực tế (Production).

Đối tượng kiểm thử và Tài liệu căn cứ (Test Objects & Test Basis):

- Đối tượng kiểm thử: Toàn bộ hệ thống phần mềm tích hợp hoàn chỉnh (bao gồm giao diện người dùng, luồng xử lý nghiệp vụ đầu-cuối, cơ sở dữ liệu, cấu hình hệ thống và các tích hợp liên quan).
- Tài liệu căn cứ: Tài liệu đặc tả yêu cầu hệ thống/yêu cầu phần mềm (SRS), tài liệu thiết kế kiến trúc cấp cao (HLD), đặc tả trường hợp sử dụng (Use Cases/User Stories), tài liệu yêu cầu phi chức năng (hiệu năng, bảo mật, khả năng tương thích...) và tài liệu hướng dẫn người dùng/vận hành.

Mục tiêu cốt lõi của System Testing:

- Đánh giá xem hệ thống có đáp ứng đầy đủ các yêu cầu chức năng (Functional Requirements) và yêu cầu phi chức năng (Non-functional Requirements) đã đề ra hay không.
- Kiểm tra các luồng nghiệp vụ trọn vẹn từ đầu đến cuối (End-to-End Flows) dưới góc nhìn của hệ thống tổng thể, bao gồm cả xử lý ngoại lệ, thông báo lỗi, phân quyền và tính toàn vẹn dữ liệu.
- Cung cấp thông tin khách quan về mức độ sẵn sàng và rủi ro chất lượng của toàn bộ hệ thống trước khi chuyển sang kiểm thử chấp nhận (Acceptance Testing) hoặc phát hành.

Môi trường và Người thực hiện:

- Thường do đội ngũ Kiểm thử viên (Tester) độc lập thực hiện nhằm đảm bảo tính khách quan, tránh thiên kiến từ phía người viết mã nguồn.
- Môi trường kiểm thử hệ thống (System Test Environment/Staging) cần được cấu hình và dữ liệu hóa càng giống môi trường vận hành thực tế càng tốt.

### Acceptance Testing

**Acceptance Testing (Kiểm thử chấp nhận)** là cấp độ kiểm thử thường do khách hàng, người dùng cuối hoặc các bên liên quan có thẩm quyền thực hiện (hoặc phối hợp thực hiện) nhằm xây dựng sự tin tưởng rằng hệ thống đáp ứng nhu cầu nghiệp vụ, sẵn sàng đưa vào vận hành và tuân thủ các điều kiện chấp nhận đã đề ra.

1. **User Acceptance Testing (UAT - Kiểm thử chấp nhận người dùng):**

- Tập trung xác minh tính phù hợp của hệ thống với các quy trình nghiệp vụ, tác vụ thực tế và kỳ vọng của người dùng/khách hàng trong bối cảnh vận hành thực tế (thường thực hiện sau khi System Testing hoàn tất hoặc song song ở giai đoạn cuối).
- Có thể bao gồm cả Operational Acceptance Testing (Kiểm thử chấp nhận vận hành) (sao lưu/phục hồi, bảo trì, phân quyền vận hành, giám sát hệ thống) và Contract/Regulatory Acceptance Testing (tuân thủ hợp đồng, pháp luật, tiêu chuẩn ngành).

2. **Alpha Testing và Beta Testing (Thường gặp ở phần mềm thương mại/sản phẩm đại chúng/COTS):**

- Alpha Testing (Kiểm thử Alpha): Được thực hiện tại cơ sở/môi trường của tổ chức phát triển (hoặc một môi trường kiểm soát nội bộ do đội ngũ phát triển quản lý) bởi nhóm người dùng tiềm năng, đại diện khách hàng hoặc đội ngũ kiểm thử/đại diện độc lập với nhóm lập trình, nhằm phát hiện lỗi trước khi mở rộng cho người dùng bên ngoài.
- Beta Testing (Kiểm thử Beta): Được thực hiện bởi người dùng tiềm năng hoặc khách hàng thực tế tại môi trường/điều kiện sử dụng thực tế của chính họ (ngoài tổ chức phát triển), sau khi bản phát hành Beta được cung cấp. Mục tiêu là thu thập phản hồi về trải nghiệm thực tế, khả năng tương thích đa dạng thiết bị/môi trường và các khiếm khuyết phát sinh trong điều kiện sử dụng thực của người dùng cuối.

## Testing Types

### Functional Testing

1. **Smoke Testing (Kiểm thử khói/Build Verification Testing — BVT):**

- Bản chất: Tập hợp các bài kiểm thử cốt lõi được thực thi ngay khi nhận một bản dựng mới nhằm xác minh nhanh xem các chức năng xương sống quan trọng nhất của hệ thống có hoạt động ổn định hay không trước khi tiến hành kiểm thử chuyên sâu.
- Đặc trưng phạm vi: **Rộng nhưng nông** (Wide and Shallow) — đi qua hầu hết các Module chính ở luồng cơ bản (Happy Path) để ra quyết định Chấp nhận bản dựng (Accept Build) hay Từ chối bản dựng (Reject Build).

2. **Re-testing (Kiểm thử lại — Confirmation Testing):**

- Bản chất: Thực thi lại chính xác **các kịch bản kiểm thử đã từng thất bại** (Failed) trước đó (với cùng dữ liệu, điều kiện và các bước tái hiện lỗi) sau khi lập trình viên thông báo đã sửa lỗi (Bug Fix).
- Mục tiêu duy nhất: Xác nhận chắc chắn rằng khiếm khuyết cụ thể đó đã được khắc phục triệt để và sự cố cũ không còn tái diễn.

3. **Sanity Testing (Kiểm thử hợp lý/Kiểm thử sơ bộ chuyên sâu):**

- Bản chất: Một nhánh kiểm thử nhanh mang tính chọn lọc, thường thực hiện khi nhận bản dựng có **các thay đổi nhỏ, bản vá lỗi** hoặc tinh chỉnh ở một vài module cụ thể.
- Đặc trưng phạm vi: **Hẹp nhưng sâu** (Narrow and Deep) — tập trung kiểm tra tính hợp lý và luồng nghiệp vụ xung quanh khu vực vừa thay đổi để đảm bảo bản sửa lỗi/tính năng nhỏ hoạt động đúng logic trước khi quyết định đổ nguồn lực chạy bộ kiểm thử hồi quy lớn.

4. **Regression Testing (Kiểm thử hồi quy):**

- Bản chất: Thực thi lại các kịch bản kiểm thử đã từng đạt (Passed) trên **các phần chức năng không bị sửa đổi** của hệ thống sau khi có thay đổi mã nguồn (thêm tính năng mới, sửa lỗi, nâng cấp thư viện dùng chung hoặc thay đổi môi trường).
- Mục tiêu: Đảm bảo các thay đổi mới không vô tình gây ra lỗi dây chuyền (Side Effects) hoặc làm hỏng các tính năng đang hoạt động ổn định trước đó. Tùy vào kết quả Phân tích tác động (Impact Analysis) và rủi ro, đội ngũ sẽ chọn Kiểm thử hồi quy một phần có mục tiêu (Partial/Targeted Regression) hoặc Kiểm thử hồi quy toàn phần (Full Regression).

Bảng đối chiếu nhanh bốn phương pháp kiểm thử chức năng

| Tiêu chí | Smoke Testing | Re-testing (Confirmation Testing) | Sanity Testing | Regression Testing |
| --- | --- | --- | --- | --- |
| Mục tiêu cốt lõi | Xác minh độ ổn định cơ bản của bản dựng mới (Go/No-Go). | Xác nhận lỗi cụ thể đã được sửa xong. | Kiểm tra nhanh tính hợp lý tại khu vực có thay đổi nhỏ/bản vá. | Đảm bảo thay đổi mới không làm hỏng các tính năng cũ. |
| Phạm vi kiểm thử | Rộng nhưng nông (luồng chính toàn hệ thống). | Rất hẹp (chỉ các Test Case từng Failed của lỗi đó). | Hẹp nhưng sâu (tập trung vào Module vừa sửa/thay đổi). | Trung bình đến rất rộng (các Module bị ảnh hưởng hoặc toàn hệ thống). |
| Thời điểm thực hiện | Ngay khi nhận bản dựng mới đầu chu kỳ hoặc bản dựng lớn. | Ngay sau khi Dev chuyển trạng thái lỗi sang "Đã sửa / Ready for Test". | Sau khi nhận bản dựng vá lỗi/chỉnh sửa nhỏ ở giai đoạn ổn định. | Sau khi thêm tính năng, sửa lỗi hoặc thay đổi hạ tầng/thư viện lõi. |
| Mức độ tài liệu hóa | Thường được kịch bản hóa cố định và ưu tiên tự động hóa. | Bám sát kịch bản lỗi và bước tái hiện trong Bug Report. | Thường linh hoạt, nhẹ thủ tục, ít kịch bản hóa cố định. | Được thiết kế bài bản trong bộ Regression Suite, cập nhật liên tục. |

### Non-Functional Testing

Nếu **Functional Testing** kiểm tra *"Hệ thống làm được gì?"* (What the system does), thì **Non-Functional Testing** đánh giá *"Hệ thống hoạt động tốt như thế nào?"* (How well the system behaves). Hoạt động này có thể được thực hiện ở mọi cấp độ kiểm thử (từ Unit, Integration, System đến Acceptance Testing).

1. **Performance Testing (Kiểm thử hiệu năng):** Đánh giá tốc độ phản hồi (Response Time), khả năng xử lý đồng thời (Concurrency), thông lượng (Throughput) và độ ổn định tài nguyên (CPU, RAM, băng thông) của hệ thống dưới các mức tải khác nhau. Các dạng phổ biến thường gặp trong thực tế bao gồm:

- Load Testing (Kiểm thử tải): Đo lường hiệu năng ở mức tải dự kiến hoặc tải cao điểm bình thường.
- Stress Testing (Kiểm thử chịu tải cực hạn): Đẩy hệ thống vượt quá giới hạn thiết kế để tìm điểm gãy (Breaking Point) và quan sát cách hệ thống phục hồi.
- Spike Testing (Kiểm thử tải đột biến): Tăng/giảm đột ngột lượng người dùng truy cập trong thời gian cực ngắn (ví dụ: săn mã giảm giá giờ vàng).
- Endurance/Soak Testing (Kiểm thử sức bền): Duy trì mức tải ổn định trong thời gian dài (nhiều giờ hoặc nhiều ngày) để phát hiện lỗi rò rỉ bộ nhớ (Memory Leak) hoặc suy giảm hiệu năng theo thời gian.

2. **Usability Testing (Kiểm thử tính khả dụng/Trải nghiệm người dùng):** Đánh giá mức độ dễ hiểu, dễ học, dễ sử dụng và sự hài lòng của người dùng thực tế khi tương tác với sản phẩm trong một ngữ cảnh sử dụng cụ thể (bao gồm cả tính tiếp cận — Accessibility cho người khuyết tật hoặc người cao tuổi).

3. **Security Testing (Kiểm thử bảo mật):** Đánh giá khả năng bảo vệ dữ liệu và duy trì chức năng của hệ thống trước các truy cập trái phép, tấn công mạng hoặc rò rỉ thông tin nhạy cảm — xoay quanh các thuộc tính cốt lõi như Tính bảo mật (Confidentiality), Tính toàn vẹn (Integrity), Xác thực (Authentication) và Phân quyền (Authorization).

4. **Compatibility Testing (Kiểm thử tính tương thích):** Đánh giá khả năng phần mềm hoạt động ổn định, hiển thị đúng và trao đổi dữ liệu chính xác trên nhiều môi trường khác nhau: đa trình duyệt (Cross-browser), đa hệ điều hành (OS), đa kích thước màn hình/độ phân giải, đa cấu hình phần cứng hoặc khả năng tương thích ngược/xuôi giữa các phiên bản.

## Static Testing and Dynamic Testing

### Kỹ thuật Review tài liệu (Walkthrough, Technical Review, Inspection)

**Static Testing (Kiểm thử tĩnh)** là hình thức đánh giá các sản phẩm công việc (work products — như tài liệu đặc tả yêu cầu SRS, bản thiết kế kiến trúc/giao diện, mã nguồn, kịch bản kiểm thử...) **mà không cần thực thi mã chương trình**. Trong đó, Review (Rà soát/Đánh giá) là một trong hai nhóm chính của Static Testing (bên cạnh Phân tích tĩnh — Static Analysis).

Một quy trình Review tiêu chuẩn thường gồm các bước: Lập kế hoạch (Planning) $\rightarrow$ Khởi động Review (Initiate Review) $\rightarrow$ Đánh giá cá nhân (Individual Review) $\rightarrow$ Phân tích vấn đề và ra quyết định (Issue Analysis & Decision-making) $\rightarrow$ Sửa chữa và báo cáo (Fixing & Reporting). Tùy theo mục tiêu, mức độ trang trọng (formality) và người tham gia, ISTQB phân biệt 3 loại hình Review chính sau:

1. **Walkthrough (Duyệt/Hướng dẫn qua tài liệu):**

- Mục đích chính: Tác giả (hoặc người trình bày) dẫn dắt người tham gia đi qua tài liệu/sản phẩm công việc để tạo sự hiểu biết chung, thu thập phản hồi ban đầu, giải đáp thắc mắc và phát hiện các điểm chưa rõ hoặc sai sót sơ bộ.
- Đặc trưng: Mức độ trang trọng thấp đến trung bình; tác giả thường là người chủ trì/dẫn dắt chính; có thể có hoặc không có người ghi chép (scribe) riêng biệt tùy bối cảnh.

2. **Technical Review (Rà soát kỹ thuật):**

- Mục đích chính: Đánh giá xem tài liệu kỹ thuật hoặc thiết kế (như kiến trúc hệ thống, thiết kế cơ sở dữ liệu, thiết kế giao diện kỹ thuật, đặc tả kỹ thuật) có phù hợp với mục tiêu kỹ thuật, tiêu chuẩn kiến trúc, tính khả thi và sự nhất quán nội bộ hay không, đồng thời phát hiện các khiếm khuyết kỹ thuật sớm.
- Đặc trưng: Mức độ trang trọng trung bình; có sự tham gia của các chuyên gia/đồng nghiệp có năng lực kỹ thuật liên quan (như kiến trúc sư hệ thống, lập trình viên cấp cao, kiểm thử viên); thường có người điều phối/chủ trì riêng (moderator/facilitator) (không nhất thiết là tác giả) và người ghi chép (scribe); có bước chuẩn bị/đánh giá cá nhân trước buổi họp.

3. **Inspection (Thanh tra/Kiểm tra chính thức):**

- Mục đích chính: Là hình thức Review có mức độ trang trọng cao nhất và có cấu trúc chặt chẽ nhất nhằm phát hiện tối đa khiếm khuyết dựa trên các quy tắc, tiêu chí và danh sách kiểm tra (checklists) đã được định nghĩa rõ, đồng thời thu thập dữ liệu đo lường (metrics — như số lượng lỗi tìm được theo từng loại, thời gian rà soát) để cải tiến quy trình.
- Đặc trưng: Tuân thủ quy trình nghiêm ngặt; có các vai trò phân định rõ ràng (Author — Tác giả, Moderator/Facilitator — Người điều phối, Reviewers — Người rà soát, Scribe/Recorder — Người ghi chép, và có thể có Inspection Leader/Management); bắt buộc có giai đoạn đánh giá cá nhân kỹ lưỡng trước buổi họp sử dụng checklist; có tiêu chí đầu vào (Entry Criteria) và tiêu chí thoát/hoàn tất (Exit Criteria) rõ ràng; không dùng buổi họp Inspection để tranh luận cách sửa lỗi (việc sửa lỗi diễn ra sau đó).

Quan điểm *"bỏ qua Review tài liệu để tiết kiệm thời gian và chờ chạy phần mềm rồi mới kiểm thử"* là một sai lầm phổ biến:

- Sự lây lan của khiếm khuyết (Defect Propagation): Một điểm mơ hồ, thiếu sót hoặc mâu thuẫn trong tài liệu đặc tả yêu cầu (SRS) nếu không được phát hiện ở giai đoạn Static Testing (Review) sẽ di truyền sang giai đoạn thiết kế, lập trình và viết kịch bản kiểm thử. Lúc này, một lỗi nhỏ trên văn bản biến thành hàng trăm dòng mã nguồn sai và nhiều ca kiểm thử sai lệch.
- Chi phí sửa lỗi tăng theo cấp số nhân (liên hệ Nguyên lý 3 — Early Testing): Sửa một câu mô tả sai trong tài liệu đặc tả trước khi viết code chỉ mất vài phút chỉnh sửa văn bản với chi phí rất thấp. Ngược lại, nếu để đến giai đoạn Dynamic Testing (khi phần mềm đã lập trình xong) mới phát hiện ra rằng toàn bộ luồng nghiệp vụ hoặc cấu trúc dữ liệu bị xây dựng sai do hiểu nhầm yêu cầu ban đầu, đội ngũ dự án phải tốn chi phí gấp hàng chục lần để cập nhật lại tài liệu, viết lại mã nguồn, chỉnh sửa cơ sở dữ liệu và thực hiện kiểm thử hồi quy toàn bộ hệ thống.
- Phát hiện những loại lỗi mà Dynamic Testing khó tìm thấy: Review tài liệu phát hiện trực tiếp các lỗi về tính nhất quán, tính đầy đủ, sự tuân thủ tiêu chuẩn hoặc các yêu cầu bị bỏ quên hoàn toàn trong đặc tả — những thứ mà việc chạy phần mềm theo kịch bản có sẵn rất dễ bỏ qua.

Ba yếu tố then chốt giúp một buổi Review tài liệu đạt hiệu quả cao

- Mục tiêu rõ ràng, phạm vi vừa phải và có sự chuẩn bị cá nhân kỹ lưỡng trước cuộc họp: Mỗi phiên Review chỉ nên giới hạn khối lượng tài liệu ở mức vừa đủ để người rà soát duy trì sự tập trung; đồng thời mọi thành viên tham gia phải dành thời gian đọc kỹ tài liệu và ghi chú sẵn các vấn đề trước khi bước vào buổi họp chung.
- Sử dụng Danh sách kiểm tra (Checklists) phù hợp và phân công góc nhìn rà soát rõ ràng: Cung cấp checklist tập trung vào các rủi ro trọng yếu (tính đầy đủ, tính nhất quán, điều kiện biên, xử lý ngoại lệ...) và phân công từng Reviewer chịu trách nhiệm rà soát theo vai trò chuyên môn riêng (ví dụ: BA rà soát logic nghiệp vụ, Dev rà soát tính khả thi kỹ thuật, Tester rà soát khả năng kiểm thử được) để tránh bỏ sót lỗi.
- Xây dựng văn hóa làm việc mang tính xây dựng, khách quan và tách bạch vai trò điều phối: Nhấn mạnh nguyên tắc *"đánh giá sản phẩm công việc chứ không phê phán cá nhân tác giả"*, có người điều phối giữ nhịp cuộc họp tập trung vào việc phát hiện và ghi nhận khiếm khuyết thay vì sa đà tranh cãi giải pháp sửa lỗi tại chỗ.

### White-box Testing, Black-box Testing and Grey-box Testing

Trong kiểm thử động (**Dynamic Testing** — thực thi chương trình để đánh giá hành vi và chất lượng), các kỹ thuật và cách tiếp cận kiểm thử thường được phân loại theo mức độ hiểu biết hoặc tiếp cận của người kiểm thử đối với cấu trúc bên trong của đối tượng kiểm thử (**Test Object**):

1. **Black-box Testing (Kiểm thử hộp đen):**

- Bản chất: Dựa trên đặc tả bên ngoài của hệ thống (tài liệu yêu cầu SRS, User Stories, quy tắc nghiệp vụ, giao diện/đầu vào - đầu ra) mà không cần biết hoặc không phụ thuộc vào cấu trúc mã nguồn bên trong.
- Trọng tâm: Đánh giá xem hệ thống có đáp ứng đúng các yêu cầu chức năng và phi chức năng theo đặc tả hay không (tập trung vào đầu vào, đầu ra, điều kiện biên, phân vùng tương đương, bảng quyết định, chuyển đổi trạng thái).

2. **White-box Testing (Kiểm thử hộp trắng/Glass-box/Structural Testing):**

- Bản chất: Dựa trên cấu trúc nội tại, mã nguồn, luồng điều khiển (Control Flow) hoặc luồng dữ liệu (Data Flow) của phần mềm.
- Trọng tâm: Đo lường và nâng cao độ bao phủ cấu trúc (Structural Coverage — như độ bao phủ câu lệnh Statement Coverage, độ bao phủ nhánh/quyết định Decision/Branch Coverage, đường đi độc lập), kiểm tra các nhánh rẽ ẩn, điều kiện logic phức tạp hoặc các đoạn mã khó kích hoạt qua giao diện thông thường.

3. **Grey-box Testing (Kiểm thử hộp xám):**

- Bản chất: Kết hợp giữa Black-box Testing và White-box Testing. Người kiểm thử không nhất thiết đọc toàn bộ mã nguồn như lập trình viên, nhưng có kiến thức một phần về cấu trúc bên trong, kiến trúc hệ thống, cơ sở dữ liệu, API hoặc luồng xử lý để thiết kế các kịch bản kiểm thử hộp đen thông minh, chính xác và có độ bao phủ rủi ro cao hơn.
- Ví dụ điển hình: Kiểm thử API hoặc luồng thanh toán có truy vấn kiểm tra bảng dữ liệu trong cơ sở dữ liệu, đọc nhật ký hệ thống (Logs) hoặc nắm rõ cấu trúc trạng thái/hàng đợi xử lý để tạo dữ liệu kiểm thử trúng vào các nhánh xử lý quan trọng.

::: info INFO
Static Testing là kiểm thử không chạy mã nguồn — như Review tài liệu hoặc phân tích tĩnh, trong khi Black-box, White-box và Grey-box đều là các cách tiếp cận áp dụng trong Dynamic Testing khi thực thi chương trình.
:::

# Test Design Techniques

## Requirement Analysis

### Cách đọc hiểu tài liệu Software Requirement Specification, User Story và Acceptance Criteria

Trong giai đoạn **Requirement Analysis** (Phân tích yêu cầu), nhiệm vụ của kiểm thử viên không chỉ là đọc thuộc lòng tài liệu mà phải đánh giá tính kiểm thử được (Testability), phát hiện sớm các khiếm khuyết trên văn bản (điểm mơ hồ, mâu thuẫn, thiếu sót) và trích xuất các Điều kiện kiểm thử (Test Conditions) chính xác.

1. **Tài liệu SRS (Software Requirement Specification — Đặc tả yêu cầu phần mềm):**

- Thường dùng trong các dự án theo mô hình truyền thống hoặc hệ thống nghiệp vụ phức tạp; mô tả chi tiết các yêu cầu chức năng (Functional Requirements), yêu cầu phi chức năng (Non-functional Requirements), luồng dữ liệu, quy tắc nghiệp vụ (Business Rules), giao diện và ràng buộc hệ thống.
- Cách đọc hiểu hiệu quả cho Tester: Tách bạch từng yêu cầu theo cấu trúc Đầu vào (Inputs) $\rightarrow$ Điều kiện/Quy tắc xử lý (Business Logic/Rules) $\rightarrow$ Đầu ra (Outputs) $\rightarrow$ Ngoại lệ & Xử lý lỗi (Exceptions). Đồng thời kiểm tra 5 tiêu chí chất lượng yêu cầu: *Rõ ràng (Unambiguous), Đầy đủ (Complete), Nhất quán (Consistent), Có thể kiểm chứng được (Verifiable/Testable) và Khả thi (Feasible)*.

2. **User Story (Câu chuyện người dùng — Phổ biến trong Agile/Scrum):**

- Mô tả ngắn gọn giá trị nghiệp vụ dưới góc nhìn người dùng theo cấu trúc chuẩn:
> **As a** `[Vai trò người dùng — Who]`, **I want to** `[Hành động / Chức năng — What]`, **so that** `[Mục tiêu / Giá trị mang lại — Why]`.
- Một User Story tốt thường được đánh giá theo bộ tiêu chí **INVEST** (*Independent — Độc lập, Negotiable — Có thể thương lượng, Valuable — Có giá trị, Estimable — Có thể ước lượng, Small — Đủ nhỏ, Testable — Có thể kiểm thử được*).

3. **Acceptance Criteria (AC — Tiêu chí chấp nhận):**

- Là tập hợp các điều kiện cụ thể mà phần mềm phải thỏa mãn để Product Owner (PO) hoặc khách hàng chấp nhận User Story đó là hoàn thành (Done). AC đóng vai trò là ranh giới phạm vi và là căn cứ trực tiếp để viết Test Conditions và Test Cases.
- Hai cách viết AC phổ biến nhất trong thực tế:
  - Dạng gạch đầu dòng theo quy tắc (Rule-oriented/Checklist): Liệt kê trực tiếp các điều kiện nghiệp vụ và hành vi mong đợi.
  - Dạng kịch bản hành vi (Scenario-oriented — Gherkin): Sử dụng cấu trúc **Given** *(Ngữ cảnh / Điều kiện tiên quyết)* $\rightarrow$ **When** *(Hành động kích hoạt)* $\rightarrow$ **Then** *(Kết quả kỳ vọng quan sát được)*.

### Kỹ năng đặt câu hỏi làm rõ yêu cầu (Q&A) với Business Analyst (BA) và Product Owner (PO)

Trong giai đoạn phân tích yêu cầu và tinh chỉnh backlog (Backlog Refinement), kiểm thử viên đóng vai trò như một "gương soi logic và rủi ro" cho tài liệu đặc tả hoặc User Story trước khi bước vào thiết kế kịch bản kiểm thử và lập trình.

1. **Nguyên tắc đặt câu hỏi hiệu quả với BA/PO:**

- Cụ thể và có dẫn chiếu: Chỉ rõ tên yêu cầu, mã User Story, mục tài liệu hoặc đoạn mô tả đang có điểm mơ hồ/mâu thuẫn/thiếu sót — không hỏi chung chung kiểu *"Tính năng này hoạt động sao?"* khi chưa đọc tài liệu.
- Tập trung vào điều kiện biên, ngoại lệ và xử lý lỗi: Tài liệu thường mô tả tốt luồng thành công cơ bản nhưng dễ bỏ sót giá trị biên (Boundary Values), thao tác hủy/quay lại giữa chừng, trùng lặp dữ liệu, đồng bộ trạng thái và thông báo lỗi.
- Đề xuất phương án (Option-oriented) khi có thể: Thay vì chỉ nêu câu hỏi trống, nên đưa ra các phương án logic có thể xảy ra (ví dụ: Phương án A vs. Phương án B) để BA/PO chốt quyết định nhanh, chính xác và giảm số vòng trao đổi qua lại.
- Tách bạch giữa làm rõ nghiệp vụ và thay đổi phạm vi: Phân biệt rõ câu hỏi nhằm làm rõ yêu cầu vốn mơ hồ với đề xuất bổ sung tính năng mới nằm ngoài phạm vi hiện tại.


2. **Phân biệt đối tượng trao đổi (BA vs. PO):**

- Product Owner (PO): Nắm giữ giá trị kinh doanh, mức độ ưu tiên sản phẩm, mục tiêu người dùng và tiêu chí chấp nhận nghiệp vụ (đặc biệt trong Agile/Scrum).
- Business Analyst (BA): Nắm giữ chi tiết quy trình nghiệp vụ, luồng xử lý, quy tắc tính toán, phân quyền, trạng thái dữ liệu và tài liệu đặc tả yêu cầu.

## Black-box Testing Techniques

### Equivalence Partitioning

**Equivalence Partitioning (EP)** là một kỹ thuật thiết kế kiểm thử hộp đen (Black-box Testing Technique) dựa trên đặc tả yêu cầu. Kỹ thuật này chia miền dữ liệu của đối tượng kiểm thử thành các tập con gọi là các **phân vùng tương đương** (Equivalence Partitions) sao cho mọi giá trị nằm trong cùng một phân vùng đều được kỳ vọng sẽ được hệ thống xử lý theo cùng một cách.

Kỹ thuật này ra đời nhằm giải quyết trực tiếp một trong bảy nguyên lý kiểm thử cơ bản: **kiểm thử vét cạn là bất khả thi**. Thay vì phải kiểm tra hàng triệu giá trị đầu vào khác nhau, kiểm thử viên chỉ cần chọn ít nhất một giá trị đại diện cho mỗi phân vùng để thực thi.

Giả thuyết cốt lõi của EP phát biểu rằng: nếu một giá trị đại diện trong phân vùng phát hiện ra một khiếm khuyết, thì các giá trị khác trong cùng phân vùng đó cũng có xác suất cao phát hiện ra khiếm khuyết tương tự; ngược lại, nếu giá trị đại diện đó đạt yêu cầu (Pass), thì các giá trị còn lại trong cùng phân vùng cũng được kỳ vọng sẽ đạt yêu cầu.

Về mặt lý thuyết tập hợp, việc chia miền dữ liệu thành các phân vùng tương đương phải tuân thủ hai nguyên tắc:

1. Tính rời nhau (Disjoint): Các phân vùng không được giao nhau; một giá trị cụ thể chỉ thuộc về duy nhất một phân vùng.
2. Tính bao phủ toàn diện (Completeness): Hợp của tất cả các phân vùng (cả hợp lệ và không hợp lệ) phải phủ kín toàn bộ miền giá trị có thể xảy ra của biến dữ liệu.

Trong quá trình phân tích đặc tả, kiểm thử viên luôn phải chia miền dữ liệu thành hai nhóm phân vùng cơ bản:

- **Phân vùng hợp lệ (Valid Equivalence Partition):** Chứa các giá trị mà hệ thống chấp nhận và xử lý đúng theo luồng nghiệp vụ thông thường được mô tả trong tài liệu đặc tả.
- **Phân vùng không hợp lệ (Invalid Equivalence Partition):** Chứa các giá trị nằm ngoài quy định, bị hệ thống từ chối, bỏ qua hoặc kích hoạt luồng xử lý ngoại lệ và thông báo lỗi (ví dụ: giá trị vượt ngưỡng, dưới ngưỡng, sai kiểu dữ liệu, sai định dạng, giá trị rỗng).

EP không chỉ áp dụng cho dữ liệu đầu vào (Inputs), mà còn có thể áp dụng cho dữ liệu đầu ra (Outputs), giá trị nội bộ của hệ thống, các mốc thời gian và các tham số giao diện (API).

Cách xác định phân vùng cho các dạng dữ liệu phổ biến:

- Đối với một khoảng giá trị liên tục (ví dụ: số nguyên từ $a$ đến $b$): Thường chia thành 1 phân vùng hợp lệ $[a, b]$ và ít nhất 2 phân vùng không hợp lệ là $(-\infty, a)$ và $(b, +\infty)$, bên cạnh các phân vùng không hợp lệ về kiểu dữ liệu (số thập phân, chữ cái, ký tự đặc biệt, rỗng).
- Đối với một tập hợp giá trị rời rạc (ví dụ: loại tài khoản gồm Thường, Bạc, Vàng): Nếu mỗi giá trị dẫn đến một hành vi xử lý khác nhau của hệ thống, mỗi giá trị đó là một phân vùng hợp lệ riêng biệt; ngoài ra cần có phân vùng không hợp lệ cho các giá trị không nằm trong tập hợp quy định.
- Đối với điều kiện đúng/sai (Boolean): Chia thành 2 phân vùng (giá trị Đúng và giá trị Sai).

Độ bao phủ của kỹ thuật phân vùng tương đương (**Equivalence Partitioning Coverage**) được đo bằng tỷ lệ phần trăm số phân vùng đã được thực thi bởi ít nhất một kịch bản kiểm thử trên tổng số phân vùng đã xác định:

$$\text{Độ bao phủ EP (\%)} = \frac{\text{Số phân vùng tương đương đã được kiểm thử}}{\text{Tổng số phân vùng tương đương đã xác định}} \times 100\%$$

Để đạt độ bao phủ 100%, mỗi phân vùng hợp lệ và không hợp lệ đều phải xuất hiện trong ít nhất một kịch bản kiểm thử.

Khi đối tượng kiểm thử chỉ có một biến đầu vào duy nhất, việc áp dụng EP khá đơn giản. Tuy nhiên, các hệ thống phần mềm ngoài thực tế hầu như luôn tiếp nhận đồng thời nhiều biến đầu vào ($x_1, x_2, \dots, x_n$). Để giải quyết bài toán kết hợp nhiều biến một cách khoa học, lý thuyết kiểm thử mở rộng EP thành **bốn biến thể kinh điển**, được phân loại dựa trên hai trục tư duy:

- Trục thứ nhất phân biệt giữa **Normal** (Chuẩn — chỉ kiểm thử các phân vùng hợp lệ) và **Robust** (Vững mạnh/Bền — kiểm thử cả phân vùng hợp lệ lẫn phân vùng không hợp lệ).
- Trục thứ hai phân biệt giữa **Weak** (Yếu — dựa trên giả định lỗi đơn **Single Fault Assumption**, cho rằng sự cố hiếm khi do hai yếu tố cùng lúc gây ra) và **Strong** (Mạnh — dựa trên giả định đa lỗi **Multiple Fault Assumption**, cho rằng sự cố có thể phát sinh từ sự tương tác đồng thời của nhiều yếu tố).

Giả sử hệ thống có $n$ biến đầu vào; biến thứ $i$ có $V_i$ phân vùng hợp lệ và $I_i$ phân vùng không hợp lệ. Dưới đây là chi tiết của bốn biến thể:

#### Weak Normal EP

- Bản chất: Chỉ tập trung vào các phân vùng hợp lệ của các biến đầu vào.
- Cách thiết kế: Ghép các giá trị đại diện hợp lệ của các biến lại với nhau sao cho mỗi phân vùng hợp lệ của từng biến xuất hiện **ít nhất một lần** trong tập kịch bản kiểm thử.
- Công thức số lượng kịch bản tối thiểu: Bằng số phân vùng hợp lệ của biến có nhiều phân vùng hợp lệ nhất.

$$N_{\text{Weak Normal}} = \max(V_1, V_2, \dots, V_n)$$

- Đánh giá: Số lượng kịch bản rất gọn nhẹ, tiết kiệm thời gian thực thi. Tuy nhiên, biến thể này có hai nhược điểm lớn: bỏ qua hoàn toàn việc kiểm tra xử lý lỗi (dữ liệu không hợp lệ) và dễ bỏ sót các lỗi phát sinh do sự tương tác giữa một cặp phân vùng hợp lệ cụ thể.

#### Weak Robust EP

- Bản chất: Mở rộng trực tiếp từ Weak Normal bằng cách bổ sung kiểm thử các phân vùng không hợp lệ theo nguyên tắc độc lập từng lỗi.
- Cách thiết kế: Gồm hai phần:
  - Phần hợp lệ: Giống hệt bộ kịch bản của Weak Normal (mỗi phân vùng hợp lệ xuất hiện ít nhất một lần).
  - Phần không hợp lệ: Với mỗi phân vùng không hợp lệ của từng biến, tạo riêng một kịch bản kiểm thử trong đó **chỉ có đúng một biến mang giá trị không hợp lệ**, còn tất cả các biến khác đều giữ ở giá trị hợp lệ.
- Công thức số lượng kịch bản tối thiểu:

$$N_{\text{Weak Robust}} = \max(V_1, V_2, \dots, V_n) + \sum_{i=1}^{n} I_i$$

- Đánh giá: Đây là biến thể được sử dụng phổ biến nhất trong thực tế dự án phần mềm và được giáo trình ISTQB khuyến nghị áp dụng rộng rãi. Việc tách riêng từng giá trị không hợp lệ giúp ngăn chặn hiện tượng **che lấp lỗi (Defect Masking)** — tình trạng hệ thống dừng kiểm tra ngay khi gặp lỗi ở trường dữ liệu đầu tiên và bỏ qua việc kiểm tra các trường lỗi phía sau.

#### Strong Normal EP

- Bản chất: Tập trung kiểm thử toàn bộ các phân vùng hợp lệ dưới góc độ tương tác đa biến.
- Cách thiết kế: Tạo ra tất cả các tổ hợp có thể có (tích Descartes — Cartesian Product) giữa các phân vùng hợp lệ của tất cả các biến đầu vào.
- Công thức số lượng kịch bản: Bằng tích số lượng phân vùng hợp lệ của từng biến.

$$N_{\text{Strong Normal}} = V_1 \times V_2 \times \dots \times V_n$$

- Đánh giá: Khắc phục được nhược điểm bỏ sót lỗi tương tác logic giữa các điều kiện hợp lệ (ví dụ: lỗi chỉ xảy ra khi kết hợp đồng thời hạng khách hàng Vàng và khung giờ Khuyến mãi). Nhược điểm là vẫn chưa kiểm tra dữ liệu không hợp lệ và số lượng kịch bản sẽ tăng nhanh nếu có nhiều biến đầu vào.

#### Strong Robust EP

- Bản chất: Là biến thể có độ bao phủ tổ hợp cao nhất, kiểm thử mọi sự kết hợp giữa cả phân vùng hợp lệ và không hợp lệ trên toàn bộ các biến.
- Cách thiết kế: Lấy tích Descartes của tổng số phân vùng (bao gồm cả hợp lệ và không hợp lệ) của tất cả các biến đầu vào.
- Công thức số lượng kịch bản:

$$N_{\text{Strong Robust}} = \prod_{i=1}^{n} (V_i + I_i)$$

- Đánh giá: Bao phủ tuyệt đối mọi tổ hợp trạng thái hợp lệ và lỗi đồng thời. Tuy nhiên, biến thể này dễ dẫn đến hiện tượng **bùng nổ tổ hợp (Combinatorial Explosion)** khi số biến tăng lên, gây tốn kém chi phí và thời gian khổng lồ. Ngoài ra, phần lớn các kịch bản chứa từ hai giá trị không hợp lệ trở lên thường có giá trị thông tin thấp do bị che lấp lỗi ở tầng kiểm tra đầu vào. Do đó, Strong Robust chỉ nên áp dụng cho các hệ thống có yêu cầu an toàn cực kỳ cao (Safety-critical Systems) với số lượng biến nhỏ.

**Bảng tổng hợp so sánh bốn biến thể của EP**

| Tiêu chí so sánh | Weak Normal | Strong Normal | Weak Robust | Strong Robust |
| --- | --- | --- | --- | --- |
| Loại phân vùng xét đến | Chỉ phân vùng hợp lệ | Chỉ phân vùng hợp lệ | Cả hợp lệ và không hợp lệ | Cả hợp lệ và không hợp lệ |
| Giả định lỗi cơ sở | Lỗi đơn (Single Fault) | Đa lỗi / Tương tác (Multiple Fault) | Lỗi đơn (Single Fault) | Đa lỗi / Tương tác (Multiple Fault) |
| Công thức số Test Case | $\max(V_i)$ | $\prod V_i$ | $\max(V_i) + \sum I_i$ | $\prod (V_i + I_i)$ |
| Khả năng phát hiện lỗi tương tác hợp lệ | Thấp | Rất cao | Thấp | Rất cao |
| Khả năng phát hiện lỗi xử lý đầu vào sai | Không có | Không có | Cao (không bị che lấp lỗi) | Cao (nhưng dễ bị dư thừa và che lấp lỗi) |
| Bối cảnh áp dụng phù hợp | Kiểm thử khói (Smoke Testing) hoặc các biến hoàn toàn độc lập, ít rủi ro. | Các mô-đun có công thức tính toán hoặc quy tắc nghiệp vụ phụ thuộc chéo chặt chẽ giữa các biến hợp lệ. | Phần lớn biểu mẫu nhập liệu và chức năng nghiệp vụ thông thường trong dự án. | Hệ thống an toàn trọng yếu (y tế, hàng không, điều khiển công nghiệp) với số lượng biến nhỏ. |

Mặc dù Equivalence Partitioning là nền tảng không thể thiếu trong kiểm thử hộp đen, bạn cần lưu ý hai hạn chế cốt lõi khi vận dụng:

- Không nhạy cảm với lỗi tại điểm biên: Lập trình viên rất thường mắc sai sót khi viết các toán tử so sánh tại ranh giới của phân vùng (ví dụ: viết nhầm dấu `>` thành `>=`, hoặc `<` thành `<=`). Vì EP cho phép chọn bất kỳ giá trị đại diện nào nằm ở giữa phân vùng, nó dễ bỏ sót các lỗi tại biên. Do đó, trong thực tế, EP hầu như luôn được kết hợp song hành với kỹ thuật **Boundary Value Analysis (Phân tích giá trị biên — BVA)**.
- Phụ thuộc vào độ chính xác của tài liệu đặc tả: Nếu tài liệu đặc tả yêu cầu viết mơ hồ hoặc bỏ sót các quy tắc ngoại lệ, việc chia phân vùng tương đương sẽ bị thiếu hụt. Kiểm thử viên cần hoàn thành tốt giai đoạn phân tích yêu cầu (Requirement Analysis) trước khi thiết kế phân vùng.

### Boundary Value Analysis

**Boundary Value Analysis (BVA)** — hay Phân tích giá trị biên — là kỹ thuật thiết kế kiểm thử hộp đen dựa trên việc kiểm tra các giá trị nằm tại ranh giới (biên) giữa các phân vùng tương đương. Kỹ thuật này được xem là phần mở rộng trực tiếp và bổ trợ chặt chẽ cho Equivalence Partitioning (EP).

Cơ sở thực tiễn của BVA xuất phát từ một quy luật phổ biến trong lập trình: các khiếm khuyết có xác suất xuất hiện cao nhất tại các điểm biên của miền dữ liệu, thường được gọi là **lỗi lệch một đơn vị (Off-by-one error)**. Lập trình viên rất dễ viết nhầm toán tử so sánh trong câu lệnh điều kiện (ví dụ: viết nhầm `>` thành `>=`, `<` thành `<=`, hoặc `==` thành `!=`), hoặc xác định sai chỉ số đầu/cuối của mảng và vòng lặp. Trong khi EP chỉ yêu cầu chọn một giá trị đại diện bất kỳ (thường nằm ở giữa phân vùng) nên dễ bỏ sót các lỗi này, BVA tập trung trực tiếp vào các giá trị nhỏ nhất, lớn nhất và các giá trị liền kề ngay sát ranh giới của phân vùng.

Khác với EP có thể áp dụng cho mọi loại dữ liệu (kể cả tập hợp rời rạc không có thứ tự như danh sách màu sắc hay tên quốc gia), BVA **chỉ có thể áp dụng cho các phân vùng có thứ tự (Ordered Partitions)** — tức là các miền giá trị có thể sắp xếp theo thứ tự tăng dần hoặc giảm dần và xác định được giá trị liền kề. Các đối tượng điển hình bao gồm:

- Giá trị số học (số nguyên, số thực có độ chính xác cố định như 2 chữ số thập phân).
- Độ dài chuỗi ký tự (ví dụ: mật khẩu từ 8 đến 20 ký tự).
- Số lượng phần tử trong danh sách, mảng hoặc giỏ hàng.
- Mốc thời gian, ngày tháng (ví dụ: ngày trong tháng, độ tuổi, khung giờ khuyến mãi).
- Dung lượng tệp tin, băng thông hoặc giới hạn bộ nhớ.

BVA có hai phiên bản chính dựa trên số lượng giá trị kiểm thử được chọn xung quanh mỗi điểm biên: **2-value BVA** và **3-value BVA**. Xét một biến đầu vào là số nguyên $x$ có miền hợp lệ là $[1, 100]$. Khi chia theo EP, ta có 3 phân vùng:

- Phân vùng không hợp lệ dưới: $(-\infty, 0]$
- Phân vùng hợp lệ: $[1, 100]$ (biên dưới là `1`, biên trên là `100`)
- Phân vùng không hợp lệ trên: $[101, +\infty)$

**2-value BVA (Phân tích giá trị biên 2 giá trị)**

- Nguyên tắc: Đối với mỗi điểm biên của phân vùng hợp lệ, ta chọn đúng 2 giá trị kiểm thử: chính giá trị biên đó và giá trị liền kề gần nhất nằm ngay bên ngoài (thuộc phân vùng kế cận).
- Áp dụng cho ví dụ $x \in [1, 100]$:
- Tại biên dưới (`1`): chọn `0` (không hợp lệ) và `1` (hợp lệ).
- Tại biên trên (`100`): chọn `100` (hợp lệ) và `101` (không hợp lệ).
- Tập giá trị kiểm thử thu được gồm 4 giá trị: `{0, 1, 100, 101}`.
- Ý nghĩa: 2-value BVA giúp phát hiện hiệu quả các lỗi viết nhầm toán tử biên phổ biến (như viết `x > 1` thay vì `x >= 1`, hoặc `x < 100` thay vì `x <= 100`) với số lượng kịch bản tối giản.

**3-value BVA (Phân tích giá trị biên 3 giá trị)**

- Nguyên tắc: Đối với mỗi điểm biên, ta chọn 3 giá trị kiểm thử: chính giá trị biên, giá trị liền kề ngay dưới nó (giảm đi 1 đơn vị nhỏ nhất) và giá trị liền kề ngay trên nó (tăng thêm 1 đơn vị nhỏ nhất).
- Áp dụng cho ví dụ $x \in [1, 100]$:
- Tại biên dưới (`1`): chọn `0`, `1`, `2`.
- Tại biên trên (`100`): chọn `99`, `100`, `101`.
- Tập giá trị kiểm thử thu được gồm 6 giá trị: `{0, 1, 2, 99, 100, 101}`.
- Ý nghĩa: 3-value BVA chặt chẽ hơn 2-value BVA vì nó có thể phát hiện thêm các lỗi tinh vi mà 2-value BVA có thể bỏ sót. Ví dụ, nếu yêu cầu là `x >= 1` nhưng lập trình viên viết nhầm thành `x == 1`, thì khi kiểm thử bằng 2-value BVA với `0` (Fail) và `1` (Pass), lỗi này vẫn không bị lộ ra. Với 3-value BVA, giá trị `2` sẽ lập tức phơi bày khiếm khuyết đó.

Độ bao phủ của kỹ thuật BVA (**Boundary Value Coverage**) được tính theo tỷ lệ phần trăm số giá trị biên đã được thực thi trên tổng số giá trị biên đã xác định (tùy theo dự án chọn tiêu chuẩn 2-value hay 3-value):

$$\text{Độ bao phủ BVA (\%)} = \frac{\text{Số giá trị biên đã được kiểm thử}}{\text{Tổng số giá trị biên đã xác định}} \times 100\%$$

::: info INFO
Khi xác định bước nhảy liền kề cho số thực, đơn vị liền kề không phải là `1` mà là độ chính xác nhỏ nhất của hệ thống. Ví dụ: nếu số tiền tính đến `0.01`, thì giá trị liền kề của biên `10.00` là `9.99` và `10.01`.
:::

Tương tự như kỹ thuật EP, khi hệ thống có nhiều biến đầu vào độc lập cùng lúc ($n$ biến, mỗi biến $x_i$ có miền hợp lệ $[a_i, b_i]$), lý thuyết kiểm thử chuyên sâu (theo Paul C. Jorgensen) mở rộng BVA thành **bốn biến thể** dựa trên hai tiêu chí: có kiểm tra giá trị ngoài biên hay không (**Normal** vs. **Robust**) và có tổ hợp đồng thời các giá trị biên giữa các biến hay không (**Single Fault Assumption** vs. **Worst-Case**).

Với mỗi biến $x_i \in [a_i, b_i]$, ta định nghĩa các mốc giá trị sau:

- `min`: giá trị biên dưới ($a_i$)
- `min+`: giá trị ngay trên biên dưới ($a_i + \epsilon$)
- `nom`: giá trị danh định nằm ở giữa miền hợp lệ (Nominal)
- `max-`: giá trị ngay dưới biên trên ($b_i - \epsilon$)
- `max`: giá trị biên trên ($b_i$)
- `min-`: giá trị không hợp lệ ngay dưới biên dưới ($a_i - \epsilon$)
- `max+`: giá trị không hợp lệ ngay trên biên trên ($b_i + \epsilon$)

#### Normal BVA

- Bản chất: Dựa trên giả định lỗi đơn (Single Fault Assumption) và chỉ xét các giá trị hợp lệ.
- Cách thiết kế: Giữ tất cả các biến khác ở giá trị danh định (`nom`), lần lượt cho từng biến nhận 4 giá trị biên hợp lệ (`min`, `min+`, `max-`, `max`), cộng thêm 1 kịch bản mà tất cả các biến đều mang giá trị `nom`.
- Công thức số lượng kịch bản:

$$N_{\text{Normal BVA}} = 4n + 1$$

#### Robust BVA

- Bản chất: Mở rộng từ Normal BVA bằng cách bổ sung thêm 2 giá trị không hợp lệ sát biên (`min-` và `max+`) cho từng biến, nhằm kiểm tra khả năng xử lý ngoại lệ của hệ thống khi dữ liệu vượt nhẹ ra ngoài ngưỡng cho phép.
- Cách thiết kế: Giữ tất cả các biến khác ở giá trị `nom`, lần lượt cho từng biến nhận 6 giá trị (`min-`, `min`, `min+`, `max-`, `max`, `max+`), cộng thêm 1 kịch bản tất cả đều là `nom`.
- Công thức số lượng kịch bản:

$$N_{\text{Robust BVA}} = 6n + 1$$

#### Worst-Case BVA

- Bản chất: Từ bỏ giả định lỗi đơn, kiểm tra tình huống nhiều biến đồng thời rơi vào các mốc giá trị biên hợp lệ cùng lúc.
- Cách thiết kế: Lấy tích Descartes (Cartesian Product) của tập 5 giá trị hợp lệ `{min, min+, nom, max-, max}` trên toàn bộ $n$ biến.
- Công thức số lượng kịch bản:

$$N_{\text{Worst-Case BVA}} = 5^n$$

#### Robust Worst-Case BVA

- Bản chất: Là biến thể có độ bao phủ cao nhất, tổ hợp mọi mốc giá trị biên hợp lệ và không hợp lệ trên tất cả các biến.
- Cách thiết kế: Lấy tích Descartes của tập 7 giá trị `{min-, min, min+, nom, max-, max, max+}` trên toàn bộ $n$ biến.
- Công thức số lượng kịch bản:

$$N_{\text{Robust Worst-Case BVA}} = 7^n$$

**Bảng tổng hợp so sánh 2-value BVA và 3-value BVA**

| Tiêu chí | 2-value BVA | 3-value BVA |
| --- | --- | --- |
| Giá trị kiểm thử tại mỗi biên | Giá trị biên và 1 giá trị liền kề ngoài biên | Giá trị biên, 1 giá trị ngay dưới và 1 giá trị ngay trên |
| Số lượng kịch bản | Ít hơn, tối ưu thời gian thực thi | Nhiều hơn (tăng thêm khoảng 50% số điểm biên) |
| Khả năng phát hiện lỗi | Bắt tốt lỗi nhầm toán tử (`>` và `>=`, `<` và `<=`) | Chặt chẽ hơn, bắt thêm lỗi gán cứng (`==`) hoặc sai logic sát biên |
| Mức độ ưu tiên áp dụng | Các chức năng nghiệp vụ thông thường, quỹ thời gian hạn hẹp | Các mô-đun tính toán tài chính, ngưỡng an toàn, rủi ro cao |

**Bảng tổng hợp so sánh 4 biến thể đa biến**

| Biến thể | Công thức số Test Case | Xét giá trị không hợp lệ | Xét tương tác đồng thời nhiều biên |
| --- | --- | --- | --- |
| Normal BVA | $4n + 1$ | Không | Không |
| Robust BVA | $6n + 1$ | Có | Không |
| Worst-Case BVA | $5^n$ | Không | Có |
| Robust Worst-Case BVA | $7^n$ | Có | Có |

Khi vận dụng BVA vào dự án phần mềm thực tế, bạn cần lưu ý ba điểm quan trọng sau:

- **Hạn chế về loại dữ liệu và sự bùng nổ tổ hợp:** BVA không áp dụng được cho dữ liệu kiểu Boolean (chỉ có Đúng/Sai) hoặc các danh sách phân loại không có thứ tự. Ngoài ra, với các biến thể tổ hợp như Worst-Case ($5^n$) hay Robust Worst-Case ($7^n$), số lượng kịch bản tăng theo hàm mũ rất nhanh (ví dụ với $n = 4$ biến, Robust Worst-Case sinh ra tới $7^4 = 2,401$ kịch bản), do đó trong thực tế dự án thông thường, kiểm thử viên chủ yếu sử dụng **Robust BVA** ($6n + 1$) hoặc kết hợp phân tích rủi ro để chỉ tổ hợp biên cho các biến thực sự có tương tác công thức với nhau.
- **Không thay thế được hoàn toàn cho việc kiểm thử giá trị giữa phân vùng:** Dù lỗi thường tập trung ở biên, đôi khi lỗi nghiệp vụ vẫn xuất hiện ở vùng giữa phân vùng hoặc liên quan đến định dạng dữ liệu phi số học (như ký tự đặc biệt, chuỗi rỗng).
- **Nguyên tắc kết hợp chuẩn mực giữa EP và BVA:** Trong quy trình thiết kế kiểm thử hộp đen, EP luôn được thực hiện trước để chia nhỏ toàn bộ miền dữ liệu thành các phân vùng hợp lệ và không hợp lệ (bao quát cả các trường hợp sai kiểu dữ liệu, bỏ trống). Sau đó, BVA được áp dụng lên các phân vùng có thứ tự để chọn ra các giá trị kiểm thử nhạy cảm nhất tại ranh giới. Sự kết hợp này giúp bộ kịch bản kiểm thử vừa đạt độ bao phủ toàn diện, vừa tối ưu hóa khả năng phát hiện lỗi với chi phí thực thi hợp lý nhất.

### Decision Table Testing

**Decision Table Testing** (Kiểm thử Bảng quyết định) là một kỹ thuật thiết kế kiểm thử hộp đen được sử dụng để kiểm tra các yêu cầu nghiệp vụ phức tạp, trong đó kết quả đầu ra hoặc hành động của hệ thống phụ thuộc vào sự kết hợp đồng thời của nhiều điều kiện đầu vào khác nhau.

Trong khi Equivalence Partitioning (EP) và Boundary Value Analysis (BVA) tập trung vào việc chọn giá trị dữ liệu cho từng biến riêng lẻ hoặc các khoảng giá trị có thứ tự, thì hai kỹ thuật này thường gặp khó khăn khi phải mô hình hóa các quy tắc logic phức tạp (chứa nhiều phép toán kết hợp `AND`, `OR`, hoặc các điều kiện loại trừ lẫn nhau). Bảng quyết định giải quyết triệt để bài toán này bằng cách trình bày toàn bộ các tổ hợp điều kiện và hành động tương ứng dưới dạng một ma trận trực quan, giúp kiểm thử viên bao phủ đầy đủ logic nghiệp vụ mà không bỏ sót bất kỳ nhánh xử lý nào.

Ngoài vai trò thiết kế kiểm thử động, việc lập Bảng quyết định còn mang lại giá trị rất lớn trong kiểm thử tĩnh (Static Testing): quá trình điền bảng thường giúp phát hiện sớm các điểm thiếu sót, mâu thuẫn hoặc mơ hồ trong tài liệu đặc tả yêu cầu (SRS) ngay trước khi lập trình.

Một Bảng quyết định tiêu chuẩn được chia thành hai phần chính theo chiều ngang (Điều kiện ở trên, Hành động ở dưới) và hai phần theo chiều dọc (Danh mục ở bên trái, Các quy tắc ở bên phải), tạo thành bốn vùng cơ bản:

1. Vùng danh mục điều kiện (Condition Stub): Liệt kê tất cả các điều kiện đầu vào ảnh hưởng đến quyết định của hệ thống (nằm ở góc trên bên trái).
2. Vùng danh mục hành động (Action Stub): Liệt kê tất cả các kết quả đầu ra, trạng thái hoặc hành động mà hệ thống có thể thực hiện (nằm ở góc dưới bên trái).
3. Vùng giá trị điều kiện (Condition Entries): Thể hiện các tổ hợp giá trị cụ thể của từng điều kiện (nằm ở góc trên bên phải).
4. Vùng giá trị hành động (Action Entries): Thể hiện hành động nào sẽ được kích hoạt tương ứng với từng tổ hợp điều kiện phía trên (nằm ở góc dưới bên phải).

Mỗi cột ở phía bên phải của bảng được gọi là một **Quy tắc quyết định (Decision Rule)**. Một quy tắc định nghĩa chính xác một tổ hợp điều kiện đầu vào và tập hợp các hành động đầu ra kỳ vọng tương ứng. Về nguyên tắc, mỗi cột khả thi trong bảng sẽ trở thành cơ sở để xây dựng ít nhất một kịch bản kiểm thử (Test Case).

Đối với giá trị điều kiện:

- `T` (True) hoặc `Y` (Yes): Điều kiện đúng/được thỏa mãn.
- `F` (False) hoặc `N` (No): Điều kiện sai/không được thỏa mãn.
- `-` (Don't care/Irrelevant): Giá trị của điều kiện này (dù Đúng hay Sai) không ảnh hưởng đến hành động đầu ra của quy tắc đó.
- `N/A` (Infeasible/Not Applicable): Điều kiện không áp dụng hoặc bất khả thi về mặt logic trong tổ hợp hiện tại.

Đối với giá trị hành động:

- `X` (hoặc `T`/`Y`): Hành động này được hệ thống thực thi.
- Để trống (hoặc `F`/`N`): Hành động này không được thực thi.

Dựa trên miền giá trị mà các điều kiện có thể nhận, Bảng quyết định được chia thành hai loại chính:

#### Limited-Entry Decision Table

- Bản chất: Mọi điều kiện trong bảng đều được phát biểu dưới dạng nhị phân (Boolean), chỉ nhận một trong hai giá trị Đúng (`T`) hoặc Sai (`F`). Đây là dạng bảng phổ biến nhất.
- Công thức số lượng quy tắc tối đa (bảng đầy đủ): Với $n$ điều kiện nhị phân độc lập, tổng số cột (quy tắc) trong bảng đầy đủ là:

$$N_{\text{Rules}} = 2^n$$

#### Extended-Entry Decision Table

- Bản chất: Các điều kiện không bị giới hạn ở hai giá trị Đúng/Sai mà có thể nhận nhiều giá trị rời rạc hoặc nhiều khoảng giá trị khác nhau (ví dụ: điều kiện "Hạng thành viên" nhận 3 giá trị `Thường`, `Bạc`, `Vàng`; điều kiện "Độ tuổi" nhận các khoảng `< 18`, `18 - 60`, `> 60`).
- Công thức số lượng quy tắc tối đa: Nếu điều kiện thứ $i$ có $k_i$ giá trị khả dĩ, tổng số cột tối đa trong bảng đầy đủ là:

$$N_{\text{Rules}} = k_1 \times k_2 \times \dots \times k_n$$

::: info INFO
Bảng quyết định đầu vào mở rộng thường gọn hơn về số dòng điều kiện so với việc tách nhỏ thành nhiều dòng nhị phân, tuy nhiên khi thiết kế vẫn có thể chuyển đổi qua lại với dạng Limited-Entry.
:::

Để áp dụng Decision Table Testing một cách bài bản trong thực tế, bạn thực hiện theo 5 bước sau:

1. Bước 1 — Xác định điều kiện và hành động: Đọc kỹ tài liệu đặc tả để tách bạch toàn bộ các điều kiện đầu vào (Conditions) và các hành động đầu ra (Actions).
2. Bước 2 — Lập bảng đầy đủ (Full Decision Table): Tính tổng số tổ hợp ($2^n$ đối với bảng nhị phân) và điền đầy đủ mọi tổ hợp giá trị vào vùng Condition Entries. Một mẹo điền chuẩn để không bị trùng lặp hay thiếu sót là điền xen kẽ theo quy luật lũy thừa của 2 (hàng cuối xen kẽ `T, F, T, F...`; hàng kế trên xen kẽ `T, T, F, F...`; hàng trên cùng chia đôi một nửa `T`, một nửa `F`).
3. Bước 3 — Xác định hành động cho từng cột: Dựa vào quy tắc nghiệp vụ trong đặc tả, đánh dấu `X` vào các hành động tương ứng với từng cột.
4. Bước 4 — Rút gọn bảng quyết định (**Collapsed Decision Table**):
- Loại bỏ các cột bất khả thi (Infeasible Rules): Những tổ hợp điều kiện không thể cùng tồn tại trên thực tế (ví dụ: điều kiện 1 là "Khách hàng chưa đăng nhập = True" nhưng điều kiện 2 là "Khách hàng là thành viên VIP = True").
- Gộp các cột tương đương: Nếu hai cột có kết quả hành động giống hệt nhau và chỉ khác nhau ở giá trị của duy nhất một điều kiện (một cột là `T`, một cột là `F`), ta gộp hai cột đó thành một cột duy nhất và thay giá trị của điều kiện khác biệt đó bằng dấu `-` (Don't care).
5. Bước 5 — Chuyển đổi thành Test Cases: Mỗi cột còn lại sau khi rút gọn sẽ được chuyển thành một kịch bản kiểm thử cụ thể kèm dữ liệu đầu vào và kết quả kỳ vọng rõ ràng.

Ví dụ, giả sử một sàn thương mại điện tử có 3 điều kiện (nhị phân) quyết định việc giảm giá 15% và miễn phí vận chuyển:

- Điều kiện C1: Khách hàng là thành viên VIP (`T`/`F`).
- Điều kiện C2: Tổng giá trị đơn hàng từ 500,000 VNĐ trở lên (`T`/`F`).
- Điều kiện C3: Đơn hàng có áp dụng mã khuyến mãi đặc biệt (`T`/`F`).

Quy tắc nghiệp vụ:

- Hành động A1 (Giảm giá 15%): Áp dụng nếu khách hàng là VIP (bất kể giá trị đơn hay mã khuyến mãi), HOẶC nếu đơn hàng có áp dụng mã khuyến mãi đặc biệt.
- Hành động A2 (Miễn phí vận chuyển): Áp dụng nếu tổng giá trị đơn hàng từ 500,000 VNĐ trở lên (bất kể các điều kiện khác).

Bảng quyết định đầy đủ ($2^3 = 8$ quy tắc):

| Điều kiện / Hành động | R1 | R2 | R3 | R4 | R5 | R6 | R7 | R8 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| C1: Là thành viên VIP | T | T | T | T | F | F | F | F |
| C2: Đơn hàng $\ge$ 500,000 VNĐ | T | T | F | F | T | T | F | F |
| C3: Có mã khuyến mãi đặc biệt | T | F | T | F | T | F | T | F |
| A1: Giảm giá 15% | X | X | X | X | X |  | X |  |
| A2: Miễn phí vận chuyển | X | X |  |  | X | X |  |  |

Rút gọn bảng quyết định (Collapsed Decision Table):

Quan sát bảng đầy đủ, ta thấy:

- Cột R1 và R2 có hành động giống hệt nhau (cùng thực hiện A1 và A2), chỉ khác nhau ở C3 (`T` và `F`) $\rightarrow$ Gộp thành cột R1-2 với C3 là `-`.
- Cột R3 và R4 có hành động giống hệt nhau (chỉ thực hiện A1), chỉ khác nhau ở C3 (`T` và `F`) $\rightarrow$ Gộp thành cột R3-4 với C3 là `-`.

Bảng sau khi rút gọn còn 6 quy tắc tối ưu:

| Điều kiện / Hành động | R1-2 | R3-4 | R5 | R6 | R7 | R8 |
| --- | --- | --- | --- | --- | --- | --- |
| C1: Là thành viên VIP | T | T | F | F | F | F |
| C2: Đơn hàng $\ge$ 500,000 VNĐ | T | F | T | T | F | F |
| C3: Có mã khuyến mãi đặc biệt | - | - | T | F | T | F |
| A1: Giảm giá 15% | X | X | X |  | X |  |
| A2: Miễn phí vận chuyển | X |  | X | X |  |  |

Từ bảng rút gọn này, thay vì phải viết 8 kịch bản kiểm thử, kiểm thử viên chỉ cần thiết kế 6 kịch bản nhưng vẫn đảm bảo bao phủ 100% logic nghiệp vụ.

Độ bao phủ của kỹ thuật Kiểm thử Bảng quyết định (**Decision Table Coverage**) được tính bằng tỷ lệ phần trăm số cột (quy tắc) khả thi đã được thực thi bởi ít nhất một kịch bản kiểm thử trên tổng số cột khả thi có trong bảng:

$$\text{Độ bao phủ Decision Table (\%)} = \frac{\text{Số cột (quy tắc) khả thi đã được kiểm thử}}{\text{Tổng số cột (quy tắc) khả thi trong bảng}} \times 100\%$$

::: info INFO
- Các cột bất khả thi (Infeasible Rules) phải được loại bỏ trước khi tính mẫu số để phản ánh chính xác độ bao phủ thực tế.
- Nếu sử dụng bảng đã rút gọn (Collapsed Decision Table), mỗi cột rút gọn được tính là một đơn vị bao phủ; đạt 100% độ bao phủ nghĩa là mọi cột khả thi trong bảng đều đã được thực thi ít nhất một lần.
:::

Ưu điểm nổi bật:

- Tính hệ thống và độ tin cậy cao: Giúp kiểm thử viên không bỏ sót bất kỳ tổ hợp điều kiện phức tạp nào trong các quy tắc nghiệp vụ tài chính, bảo hiểm, tính thuế, phân quyền hoặc chính sách khuyến mãi.
- Hỗ trợ kiểm thử tĩnh hiệu quả: Khi lập bảng, những cột không tìm được hành động tương ứng trong tài liệu đặc tả sẽ lập tức phơi bày lỗ hổng yêu cầu (Missing Requirements) để nhóm dự án làm rõ sớm với BA/PO.
- Dễ dàng giao tiếp với các bên liên quan: Dạng bảng biểu trực quan giúp BA, lập trình viên và khách hàng dễ dàng đọc hiểu và xác nhận lại tính đúng đắn của quy tắc nghiệp vụ.

Hạn chế cốt lõi:

- Hiện tượng bùng nổ tổ hợp (Combinatorial Explosion): Số lượng cột tăng theo hàm mũ $2^n$ khi số lượng điều kiện tăng lên. Ví dụ: với 4 điều kiện chỉ có $2^4 = 16$ cột, nhưng với 10 điều kiện sẽ sinh ra tới $2^{10} = 1,024$ cột, khiến việc lập bảng thủ công và thực thi toàn bộ trở nên không khả thi.
- Không xử lý được yếu tố trình tự thời gian hoặc trạng thái: Bảng quyết định chỉ mô tả mối quan hệ tĩnh giữa các điều kiện đầu vào và đầu ra tại một thời điểm, không phù hợp để mô tả các luồng có chuỗi trạng thái phụ thuộc vào lịch sử thao tác trước đó (khi đó cần dùng kỹ thuật **State Transition Testing**).

Nguyên tắc kết hợp và tối ưu hóa trong dự án thực tế

- Tách bảng lớn thành các bảng con (Sub-tables): Khi một chức năng có quá nhiều điều kiện (thường từ 6 điều kiện trở lên), cần phân tách theo nhóm nghiệp vụ độc lập thành nhiều bảng quyết định nhỏ hơn có liên kết với nhau.
- Kết hợp với phân tích rủi ro (Risk-based Testing) hoặc rút gọn bảng: Luôn ưu tiên rút gọn bảng bằng cách loại bỏ tổ hợp bất khả thi và gộp các cột có điều kiện không ảnh hưởng (`-`). Nếu số lượng cột vẫn quá lớn, ưu tiên thực thi các quy tắc có rủi ro kinh doanh cao nhất.
- Kết hợp chặt chẽ với EP và BVA: Mỗi điều kiện trong Bảng quyết định (ví dụ: `Đơn hàng >= 500,000 VNĐ`) thực chất đại diện cho một phân vùng tương đương. Khi chuyển đổi từng cột của bảng thành Test Case cụ thể, kiểm thử viên sẽ dùng BVA để chọn dữ liệu nhạy cảm ngay tại điểm biên (ví dụ: chọn `499,999 VNĐ` cho `F` và `500,000 VNĐ` cho `T`) nhằm tối đa hóa khả năng phát hiện lỗi trên cùng một bộ kịch bản.

### State Transition Testing

**State Transition Testing (Kiểm thử chuyển đổi trạng thái)** là kỹ thuật thiết kế kiểm thử hộp đen dùng để mô hình hóa hành vi của hệ thống khi phản hồi của hệ thống không chỉ phụ thuộc vào **đầu vào hiện tại (Current Input/Event)** mà còn phụ thuộc vào **trạng thái hiện tại (Current State)** hoặc lịch sử các sự kiện trước đó.

Kỹ thuật này đặc biệt hiệu quả với các hệ thống có luồng trạng thái rõ ràng như: quy trình khóa tài khoản sau khi nhập sai mật khẩu, vòng đời đơn hàng thương mại điện tử, máy rút tiền ATM, hoặc quy trình duyệt hồ sơ.

**Các thành phần cốt lõi của mô hình trạng thái (Theo chuẩn ISTQB):**

- **State (Trạng thái):** Điều kiện hoặc giai đoạn hiện tại mà hệ thống đang chờ một sự kiện tác động (ví dụ: `Chờ thanh toán`, `Đã thanh toán`, `Đang giao hàng`, `Đã hủy`).
- **Transition (Chuyển đổi):** Sự thay đổi từ trạng thái này sang trạng thái khác khi có sự kiện xảy ra.
- **Event (Sự kiện):** Tác nhân bên ngoài hoặc nội bộ kích hoạt quá trình chuyển đổi trạng thái (ví dụ: `Nhập đúng mật khẩu`, `Thanh toán thành công`, `Bấm Hủy đơn`).
- **Guard Condition (Điều kiện bảo vệ — tùy chọn):** Điều kiện logic bắt buộc phải thỏa mãn để một chuyển đổi được phép diễn ra (ví dụ: `[số lần thử < 3]`).
- **Action (Hành động/Kết quả):** Phản ứng hoặc đầu ra của hệ thống khi thực hiện chuyển đổi (ví dụ: `Gửi email xác nhận`, `Hiển thị thông báo khóa tài khoản`).

**Sơ đồ trạng thái (State Transition Diagram) và Bảng trạng thái (State Table):**

- **Sơ đồ trạng thái (State Transition Diagram):** Biểu diễn trực quan các trạng thái (hình tròn/hình chữ nhật bo góc) và các chuyển đổi hợp lệ (mũi tên có gắn nhãn `Event [Guard] / Action`).

```mermaid
stateDiagram-v2
    [*] --> Idle: Khởi tạo
    Idle --> Try1: Nhập sai PIN (lần 1)
    Try1 --> Try2: Nhập sai PIN (lần 2)
    Try2 --> Locked: Nhập sai PIN (lần 3) / Khóa thẻ
    Try1 --> Authenticated: Nhập đúng PIN
    Try2 --> Authenticated: Nhập đúng PIN
    Idle --> Authenticated: Nhập đúng PIN
    Authenticated --> [*]: Hoàn tất
    Locked --> [*]: Kết thúc
```

- **Bảng trạng thái (State Table):** Là ma trận liệt kê tất cả các trạng thái hiện tại theo hàng và tất cả các sự kiện theo cột. Giao điểm của mỗi hàng và cột cho biết trạng thái đích và hành động tương ứng. **Ưu điểm vượt trội của State Table** là giúp kiểm thử viên dễ dàng phát hiện và kiểm thử cả các **chuyển đổi không hợp lệ (Invalid Transitions)** — những thứ thường không được vẽ trên sơ đồ trạng thái (ví dụ: khi thẻ đã ở trạng thái `Locked`, sự kiện `Nhập đúng PIN` phải bị từ chối và giữ nguyên trạng thái `Locked`).

| Trạng thái hiện tại | Sự kiện: Nhập đúng PIN | Sự kiện: Nhập sai PIN |
| --- | --- | --- |
| `Idle` | `Authenticated` | `Try1` |
| `Try1` | `Authenticated` | `Try2` |
| `Try2` | `Authenticated` | `Locked` (Khóa thẻ) |
| `Locked` | `Invalid / Bị từ chối` (Giữ nguyên `Locked`) | `Invalid / Bị từ chối` (Giữ nguyên `Locked`) |

**Các mức độ bao phủ (Coverage Criteria — Theo ISTQB CTFL v4.0):**

1. **All States Coverage (Bao phủ tất cả trạng thái):** Bộ test case đi qua mọi trạng thái trong mô hình ít nhất một lần. Đây là mức bao phủ yếu nhất.
2. **Valid Transitions Coverage (Bao phủ tất cả chuyển đổi hợp lệ — còn gọi là 0-switch coverage):** Bộ test case thực thi mọi chuyển đổi hợp lệ trên sơ đồ trạng thái ít nhất một lần. Đây là mức bao phủ **được sử dụng phổ biến nhất** trong thực tế.
3. **All Transitions Coverage (Bao phủ tất cả chuyển đổi — cả hợp lệ và không hợp lệ):** Bộ test case thực thi toàn bộ các chuyển đổi hợp lệ **và** cố tình kích hoạt các chuyển đổi không hợp lệ (negative testing) để xác nhận hệ thống từ chối đúng cách. Đây là mức bao phủ chặt chẽ nhất.

$$\text{Độ bao phủ Valid Transitions (\%)} = \frac{\text{Số chuyển đổi hợp lệ đã được kiểm thử}}{\text{Tổng số chuyển đổi hợp lệ}} \times 100\%$$

**Ưu điểm và hạn chế:**

- **Ưu điểm:** Trực quan hóa rõ ràng vòng đời nghiệp vụ; rất mạnh trong việc phát hiện lỗi chuyển trạng thái sai phép hoặc thiếu bước xác thực (đặc biệt khi kết hợp State Table để kiểm tra negative cases).
- **Hạn chế:** Khó mở rộng khi hệ thống có quá nhiều trạng thái và sự kiện (dễ gây rối sơ đồ); không phù hợp cho các hệ thống không có tính chất trạng thái hoặc chỉ xử lý công thức tính toán đơn thuần.

### Use Case Testing

**Use Case Testing (Kiểm thử theo Trường hợp sử dụng)** là kỹ thuật thiết kế kiểm thử hộp đen dùng để thiết kế các kịch bản kiểm thử dựa trên các **tương tác thực tế đầu-cuối (End-to-End Interactions)** giữa người dùng (hoặc hệ thống bên ngoài) và hệ thống phần mềm nhằm hoàn thành một mục tiêu nghiệp vụ cụ thể.

Trong thực tế, kỹ thuật này rất hữu ích cho **System Testing** và **Acceptance Testing (UAT)** vì nó bám sát cách người dùng thật sử dụng phần mềm thay vì chỉ kiểm tra rời rạc từng trường dữ liệu.

**Các thành phần chuẩn của một Use Case:**

- **Actor (Tác nhân):** Người dùng, vai trò hoặc hệ thống bên ngoài tương tác với hệ thống (ví dụ: Khách hàng, Quản trị viên, Cổng thanh toán).
- **Pre-conditions (Điều kiện tiên quyết):** Các điều kiện phải đúng trước khi Use Case bắt đầu (ví dụ: Khách hàng đã đăng nhập và có ít nhất 1 sản phẩm trong giỏ hàng).
- **Main Success Scenario / Basic Flow (Luồng chính / Happy Path):** Chuỗi các bước tương tác thành công phổ biến nhất để đạt được mục tiêu nghiệp vụ.
- **Alternative Flows (Luồng thay thế):** Các nhánh hợp lệ khác nhưng khác với luồng chính (ví dụ: Thanh toán bằng ví điện tử thay vì thẻ tín dụng, hoặc áp dụng mã giảm giá).
- **Exception Flows (Luồng ngoại lệ):** Các tình huống lỗi, gián đoạn hoặc bị từ chối trong quá trình tương tác (ví dụ: Thẻ hết tiền, mất kết nối mạng, nhập sai mã OTP).
- **Post-conditions (Điều kiện hậu kiểm):** Trạng thái của hệ thống và dữ liệu sau khi Use Case kết thúc (ví dụ: Đơn hàng được tạo ở trạng thái `PAID`, số lượng tồn kho giảm đi 1).

**Cách thiết kế kịch bản kiểm thử từ Use Case:**

Để đảm bảo bao phủ toàn diện mà không bị bỏ sót kịch bản:

- Tạo ít nhất **1 test case cho luồng chính (Happy Path)**.
- Tạo ít nhất **1 test case cho mỗi luồng thay thế (Alternative Flow)**.
- Tạo ít nhất **1 test case cho mỗi luồng ngoại lệ (Exception Flow)**.
- Kiểm tra chặt chẽ **Pre-conditions** (hệ thống có chặn đúng khi chưa đủ điều kiện không) và **Post-conditions** (dữ liệu cuối cùng có nhất quán trong cơ sở dữ liệu không).

**Ưu điểm và hạn chế:**

- **Ưu điểm:** Dễ hiểu và dễ trao đổi với khách hàng/BA/PO; phát hiện rất tốt các **lỗi tích hợp (Integration Defects)** và lỗi luồng nghiệp vụ đầu-cuối mà kiểm thử đơn lẻ từng màn hình khó thấy.
- **Hạn chế:** Không đi sâu vào kiểm tra từng giá trị biên hay mọi tổ hợp điều kiện logic nhỏ lẻ. Trong thực tế, nên kết hợp **Use Case Testing** (để kiểm tra luồng tổng thể) cùng **EP, BVA và Decision Table** (để kiểm tra dữ liệu chi tiết tại từng bước của Use Case).

## Experience-based Techniques

### Error Guessing

**Error Guessing (Đoán lỗi)** là kỹ thuật thiết kế kiểm thử dựa trên kinh nghiệm, trong đó kiểm thử viên sử dụng kiến thức, trực giác và kinh nghiệm tích lũy của bản thân để **dự đoán các sai lầm (Errors)** mà lập trình viên có thể mắc phải, các **khiếm khuyết (Defects)** có thể tồn tại trong mã nguồn và các **sự cố (Failures)** có thể xảy ra khi vận hành, từ đó thiết kế các kịch bản kiểm thử nhằm phơi bày chúng.

**Nguồn tri thức làm cơ sở cho Error Guessing:**

- Hiểu biết về cách ứng dụng hoạt động trong quá khứ: Những khu vực chức năng thường xuyên phát sinh lỗi ở các phiên bản trước.
- Hiểu biết về các loại sai lầm lập trình viên thường mắc phải: Ví dụ như quên xử lý giá trị rỗng (Null/Empty), lỗi chia cho số `0`, lỗi tràn bộ nhớ, quên kiểm tra ký tự đặc biệt, lỗi múi giờ/năm nhuận, hoặc không xử lý tình huống người dùng bấm nút liên tục nhiều lần.
- Kinh nghiệm từ các hệ thống tương tự: Những lỗi kinh điển thường gặp trên các ứng dụng web, di động hoặc hệ thống thanh toán có kiến trúc tương đồng.

**Phương pháp tiếp cận có cấu trúc — Fault Attacks (Tấn công lỗi):** Để Error Guessing không chỉ dừng lại ở cảm tính rời rạc, ISTQB đề xuất kỹ thuật **Fault Attacks**: kiểm thử viên xây dựng sẵn một danh sách các lỗi, khiếm khuyết và sự cố tiềm ẩn (Fault/Error List) dựa trên kinh nghiệm, dữ liệu lỗi quá khứ và tri thức chung về phần mềm, sau đó thiết kế có hệ thống các bài kiểm thử để "tấn công" trực tiếp vào từng mục trong danh sách đó.

**Vai trò và giới hạn của Error Guessing:**

- Vai trò bổ trợ: Error Guessing rất hiệu quả trong việc tìm ra các lỗi tinh vi, các tình huống sử dụng bất thường mà các kỹ thuật có hệ thống (như Phân vùng tương đương, Phân tích giá trị biên) có thể bỏ sót.
- Giới hạn: Hiệu quả phụ thuộc rất lớn vào trình độ và kinh nghiệm của người kiểm thử; không thể đo lường độ bao phủ một cách khách quan như các kỹ thuật hộp đen/hộp trắng. Do đó, Error Guessing luôn được **dùng để bổ trợ, không dùng để thay thế hoàn toàn** các kỹ thuật kiểm thử có hệ thống.

### Exploratory Testing

**Exploratory Testing (Kiểm thử thăm dò)** là một cách tiếp cận kiểm thử trong đó kiểm thử viên thiết kế và thực thi các bài kiểm thử một cách linh hoạt, đồng thời học hỏi về hệ thống trong suốt quá trình tương tác, sử dụng thông tin thu được từ các bước kiểm thử trước để định hướng ngay lập tức cho các bước kiểm thử tiếp theo.

Khi nào nên áp dụng Exploratory Testing:

- Tài liệu đặc tả yêu cầu thiếu sót, lỗi thời hoặc không mô tả hết các tình huống tương tác thực tế.
- Áp lực thời gian cao, cần nhanh chóng đánh giá chất lượng và tìm ra các rủi ro nghiêm trọng nhất.
- Dùng để bổ trợ cho các kỹ thuật kiểm thử có kịch bản sẵn (Scripted Testing), đặc biệt ở các luồng nghiệp vụ phức tạp, giao diện người dùng đa trạng thái hoặc tích hợp nhiều dịch vụ.

**Quản lý kiểm thử dựa trên phiên — Session-Based Test Management (SBTM):** Để Exploratory Testing không biến thành việc bấm thử ngẫu hứng, thiếu kiểm soát và khó báo cáo, ISTQB khuyến nghị tổ chức hoạt động này theo SBTM với các thành phần cốt lõi:

- Test Charter (Hiến chương kiểm thử): Bản định hướng mục tiêu ngắn gọn cho một phiên kiểm thử, thường viết theo cấu trúc:

> Khám phá (Explore) `[Đối tượng/Khu vực chức năng]` với (With) `[Công cụ/Dữ liệu/Điều kiện môi trường]` để phát hiện (To discover) `[Rủi ro/Thông tin chất lượng/Khiếm khuyết tiềm ẩn]`.

- Time-boxing (Giới hạn thời gian phiên): Mỗi phiên kiểm thử thăm dò diễn ra liên tục trong một khung thời gian cố định (thường từ `60` đến `120` phút), không bị ngắt quãng bởi họp hành hay công việc khác.
- Session Notes & Debriefing (Ghi chép phiên và Thảo luận tổng kết): Kiểm thử viên ghi lại những gì đã khám phá, các lỗi phát hiện được, các câu hỏi nghi vấn chưa rõ quy tắc và tỷ lệ phân bổ thời gian (TBS: *Test Design & Execution*, *Bug Investigation & Reporting*, *Session Setup*), sau đó trao đổi tổng kết với Test Lead.

Các quy tắc gợi mở (Heuristics) thường dùng khi thăm dò hệ thống phức tạp:

- Biến đổi trạng thái (State & Lifecycle): Đang xử lý giữa chừng thì hủy, quay lại, tạm dừng, chuyển đổi vai trò hoặc nhận sự kiện bất đồng bộ từ bên ngoài.
- Gián đoạn môi trường & Hạ tầng (Interruptions & Environment): Mất mạng đột ngột, mạng chập chờn, chuyển đổi Wi-Fi sang 4G, tắt/mở GPS, ứng dụng chạy ngầm quá lâu, pin yếu.
- Tính nhất quán dữ liệu & Tiền tệ (Data & Financial Integrity): Giới hạn ngưỡng ví, làm tròn số, cộng/trừ đồng thời nhiều giao dịch, đối soát giữa ứng dụng di động và máy chủ trung tâm.
