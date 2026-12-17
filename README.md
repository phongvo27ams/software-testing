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

### Seven Testing Principles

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

3. Grey-box Testing (Kiểm thử hộp xám):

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

### Boundary Value Analysis

#### Room Booking Validation

Hệ thống đặt phòng của một trường đại học cho phép người dùng đăng ký đặt phòng bằng cách nhập các dữ liệu sau:

| Data field | Description | Valid range |
| --- | --- | --- |
| `Duration` | Thời gian sử dụng phòng tính bằng phút | 30 <= `Duration` <= 180 |
| `Number of Students` | Số lượng sinh viên tham gia | 1 <= `Number of Students` <= 50 |

Hệ thống áp dụng các quy tắc kiểm tra tính hợp lệ (validation rules) sau:
- Nếu `Duration` nhỏ hơn 30 hoặc lớn hơn 180, yêu cầu phải bị từ chối và hiển thị thông báo lỗi.
- Nếu `Number of Students` nhỏ hơn 1 hoặc lớn hơn 50, yêu cầu phải bị từ chối và hiển thị thông báo lỗi.
- Yêu cầu đặt phòng chỉ được chấp nhận khi cả hai trường dữ liệu đều nằm trong phạm vi hợp lệ của chúng.

Giả định các giá trị danh nghĩa (nominal values) như sau:
- Giá trị danh nghĩa của `Duration` là 90 phút.
- Giá trị danh nghĩa của `Number of Students` là 25 sinh viên.

Sử dụng Boundary Value Analysis (BVA), hãy thiết kế các tập test case cho hệ thống trên bằng cách áp dụng lần lượt bốn phương pháp sau: Normal BVA, Robust BVA, Worst-case BVA, và Robust Worst-case BVA. Đối với mỗi phương pháp, hãy giải thích cách tính số lượng test case được tạo ra, xác định các giá trị kiểm thử (test values) được chọn cho mỗi biến, và trình bày các test case dưới dạng bảng.

Giả định cả hai trường `Duration` và `Number of Students` đều là số nguyên. Hệ thống không chấp nhận giá trị thập phân, ký tự hoặc dữ liệu không đúng định dạng. Các test case trong bài tập tập trung vào kiểm thử ranh giới của miền giá trị số nguyên.

---

Để thiết kế BVA test set, trước tiên ta cần xác định các phạm vi hợp lệ, giá trị danh nghĩa, và sau đó sinh ra các giá trị biên cho từng biến đầu vào. Có 2 biến đầu vào:

| Variable | Valid range | Nominal value |
| --- | --- | --- |
| `Duration` | 30 -> 180 | 90 |
| `Number of Students` | 1 -> 50 | 25 |

Hệ thống chấp nhận việc đặt phòng khi cả `Duration` và `Number of Students` đều hợp lệ. Nếu một hoặc cả hai biến không hợp lệ, hệ thống sẽ hiển thị lỗi tương ứng.

Đối với Normal BVA, ta chọn các giá trị biên và các giá trị ngay bên trong biên, sau đó thay đổi từng biến một trong khi giữ nguyên các biến khác ở giá trị danh nghĩa. Nghĩa là kiểm tra các giá trị biên hợp lệ và các giá trị cận biên hợp lệ, chỉ thay đổi một biến tại một thời điểm trong khi giữ biến còn lại ở giá trị danh nghĩa.

Đối với mỗi biến, ta chọn 5 giá trị:

| Variable | Normal BVA values |
| --- | --- |
| `Duration` | 30, 31, 90, 179, 180 |
| `Number of Students` | 1, 2, 25, 49, 50 |

Số lượng test case là:

$$
4n + 1 = 4 \times 2 + 1 = 9\ \text{test cases}
$$

Thiết kế bảng test case:

| Test case | `Duration` | `Number of Students` | Expected result |
| --- | --- | --- | --- |
| TC-001 | 90 | 25 | Accept booking |
| TC-002 | 30 | 25 | Accept booking |
| TC-003 | 31 | 25 | Accept booking |
| TC-004 | 179 | 25 | Accept booking |
| TC-005 | 180 | 25 | Accept booking |
| TC-006 | 90 | 1 | Accept booking |
| TC-007 | 90 | 2 | Accept booking |
| TC-008 | 90 | 49 | Accept booking |
| TC-009 | 90 | 50 | Accept booking |

Đối với Robust BVA, ta thêm các giá trị ngay bên ngoài mỗi biên hợp lệ để có thể kiểm thử cả các trường hợp biên hợp lệ và không hợp lệ. Đối với mỗi biến, ta chọn 7 giá trị:

| Variable | Robust BVA values |
| --- | --- |
| `Duration` | 29, 30, 31, 90, 179, 180, 181 |
| `Number of Students` | 0, 1, 2, 25, 49, 50, 51 |

Số lượng test case là:

$$
6n + 1 = 6 \times 2 + 1 = 13\ \text{test cases}
$$

Thiết kế bảng test case:

| Test case | `Duration` | `Number of Students` | Expected result |
| --- | --- | --- | --- |
| TC-001 | 90 | 25 | Accept booking |
| TC-002 | 29 | 25 | Error: invalid `Duration` |
| TC-003 | 30 | 25 | Accept booking |
| TC-004 | 31 | 25 | Accept booking |
| TC-005 | 179 | 25 | Accept booking |
| TC-006 | 180 | 25 | Accept booking |
| TC-007 | 181 | 25 | Error: invalid `Duration` |
| TC-008 | 90 | 0 | Error: invalid `Number of Students` |
| TC-009 | 90 | 1 | Accept booking |
| TC-010 | 90 | 2 | Accept booking |
| TC-011 | 90 | 49 | Accept booking |
| TC-012 | 90 | 50 | Accept booking |
| TC-013 | 90 | 51 | Error: invalid `Number of Students` |

Đối với Worst-case BVA, ta sử dụng các giá trị biên hợp lệ giống như Normal BVA, nhưng kiểm thử tất cả các kết hợp giữa các biến bằng cách lấy tích Cartesian của các giá trị biên hợp lệ.

| Variable | Worst-case BVA values |
| --- | --- |
| `Duration` | 30, 31, 90, 179, 180 |
| `Number of Students` | 1, 2, 25, 49, 50 |

Số lượng test case là:

$$
5^n = 5^2 = 25\ \text{test cases}
$$

Thiết kế bảng test case:

| Test case | `Duration` | `Number of Students` | Expected result |
| --- | --- | --- | --- |
| TC-001 | 30 | 1 | Accept booking |
| TC-002 | 30 | 2 | Accept booking |
| TC-003 | 30 | 25 | Accept booking |
| TC-004 | 30 | 49 | Accept booking |
| TC-005 | 30 | 50 | Accept booking |
| TC-006 | 31 | 1 | Accept booking |
| TC-007 | 31 | 2 | Accept booking |
| TC-008 | 31 | 25 | Accept booking |
| TC-009 | 31 | 49 | Accept booking |
| TC-010 | 31 | 50 | Accept booking |
| TC-011 | 90 | 1 | Accept booking |
| TC-012 | 90 | 2 | Accept booking |
| TC-013 | 90 | 25 | Accept booking |
| TC-014 | 90 | 49 | Accept booking |
| TC-015 | 90 | 50 | Accept booking |
| TC-016 | 179 | 1 | Accept booking |
| TC-017 | 179 | 2 | Accept booking |
| TC-018 | 179 | 25 | Accept booking |
| TC-019 | 179 | 49 | Accept booking |
| TC-020 | 179 | 50 | Accept booking |
| TC-021 | 180 | 1 | Accept booking |
| TC-022 | 180 | 2 | Accept booking |
| TC-023 | 180 | 25 | Accept booking |
| TC-024 | 180 | 49 | Accept booking |
| TC-025 | 180 | 50 | Accept booking |

Đối với Robust Worst-case BVA, ta sử dụng cả giá trị hợp lệ và không hợp lệ gần biên, và kiểm thử tất cả các kết hợp bằng cách lấy tích Cartesian của các giá trị biên, cận biên và ngoài phạm vi.

| Variable | Robust Worst-case BVA values |
| --- | --- |
| `Duration` | 29, 30, 31, 90, 179, 180, 181 |
| `Number of Students` | 0, 1, 2, 25, 49, 50, 51 |

Số lượng test case là:

$$
7^n = 7^2 = 49\ \text{test cases}
$$

Thiết kế bảng test case:

| Test case | `Duration` | `Number of Students` | Expected result |
| --- | --- | --- | --- |
| TC-001 | 29 | 0 | Error: invalid `Duration` and `Number of Students` |
| TC-002 | 29 | 1 | Error: invalid `Duration` |
| TC-003 | 29 | 2 | Error: invalid `Duration` |
| TC-004 | 29 | 25 | Error: invalid `Duration` |
| TC-005 | 29 | 49 | Error: invalid `Duration` |
| TC-006 | 29 | 50 | Error: invalid `Duration` |
| TC-007 | 29 | 51 | Error: invalid `Duration` and `Number of Students` |
| TC-008 | 30 | 0 | Error: invalid `Number of Students` |
| TC-009 | 30 | 1 | Accept booking |
| TC-010 | 30 | 2 | Accept booking |
| TC-011 | 30 | 25 | Accept booking |
| TC-012 | 30 | 49 | Accept booking |
| TC-013 | 30 | 50 | Accept booking |
| TC-014 | 30 | 51 | Error: invalid `Number of Students` |
| TC-015 | 31 | 0 | Error: invalid `Number of Students` |
| TC-016 | 31 | 1 | Accept booking |
| TC-017 | 31 | 2 | Accept booking |
| TC-018 | 31 | 25 | Accept booking |
| TC-019 | 31 | 49 | Accept booking |
| TC-020 | 31 | 50 | Accept booking |
| TC-021 | 31 | 51 | Error: invalid `Number of Students` |
| TC-022 | 90 | 0 | Error: invalid `Number of Students` |
| TC-023 | 90 | 1 | Accept booking |
| TC-024 | 90 | 2 | Accept booking |
| TC-025 | 90 | 25 | Accept booking |
| TC-026 | 90 | 49 | Accept booking |
| TC-027 | 90 | 50 | Accept booking |
| TC-028 | 90 | 51 | Error: invalid `Number of Students` |
| TC-029 | 179 | 0 | Error: invalid `Number of Students` |
| TC-030 | 179 | 1 | Accept booking |
| TC-031 | 179 | 2 | Accept booking |
| TC-032 | 179 | 25 | Accept booking |
| TC-033 | 179 | 49 | Accept booking |
| TC-034 | 179 | 50 | Accept booking |
| TC-035 | 179 | 51 | Error: invalid `Number of Students` |
| TC-036 | 180 | 0 | Error: invalid `Number of Students` |
| TC-037 | 180 | 1 | Accept booking |
| TC-038 | 180 | 2 | Accept booking |
| TC-039 | 180 | 25 | Accept booking |
| TC-040 | 180 | 49 | Accept booking |
| TC-041 | 180 | 50 | Accept booking |
| TC-042 | 180 | 51 | Error: invalid `Number of Students` |
| TC-043 | 181 | 0 | Error: invalid `Duration` and `Number of Students` |
| TC-044 | 181 | 1 | Error: invalid `Duration` |
| TC-045 | 181 | 2 | Error: invalid `Duration` |
| TC-046 | 181 | 25 | Error: invalid `Duration` |
| TC-047 | 181 | 49 | Error: invalid `Duration` |
| TC-048 | 181 | 50 | Error: invalid `Duration` |
| TC-049 | 181 | 51 | Error: invalid `Duration` and `Number of Students` |

Với giả định hai trường dữ liệu được kiểm tra độc lập và mục tiêu chủ yếu là phát hiện lỗi validation tại các giá trị biên, Robust BVA là lựa chọn hiệu quả về số lượng test case và phạm vi kiểm thử. Tuy nhiên, kỹ thuật này không bảo đảm phát hiện các lỗi phát sinh từ tương tác giữa nhiều đầu vào.

Nếu chỉ dùng Normal BVA, ta không kiểm tra dữ liệu ngoài biên như 29, 181, 0, 51, nên chưa đủ tốt cho validation. Nếu dùng Worst-case BVA, ta có 25 test case, nhưng vẫn không kiểm tra invalid. Nếu dùng Robust Worst-case BVA, ta có 49 test case. Độ phủ cao nhất, nhưng khá tốn công và nhiều trường hợp có thể dư thừa nếu `Duration` và Students được validate độc lập.

Vì vậy, với giả định hai trường được validation độc lập, Robust BVA là lựa chọn cân bằng nhất: chỉ cần 13 test case nhưng vẫn kiểm tra được cả biên hợp lệ và biên không hợp lệ. Đây là kỹ thuật vừa đủ mạnh để bắt lỗi validation ở biên, vừa không làm số lượng test case tăng quá nhiều. Nếu hai trường có ràng buộc tương tác, cần bổ sung các tổ hợp liên quan hoặc dùng Worst-case/Robust Worst-case.

#### Seminar Registration System

Hệ thống đăng ký hội thảo học thuật của một trường đại học cho phép người dùng nhập các thông tin sau:

| Data field | Description | Valid range |
| --- | --- | --- |
| `Age` | Tuổi của người tham gia | 18 <= `Age` <= 65 |
| `Experience` | Số năm kinh nghiệm nghiên cứu | 0 <= `Experience` <= 40 |
| `Registration Days Before Event` | Số ngày người dùng đăng ký trước ngày diễn ra hội thảo | 1 <= `Registration Days Before Event` <= 180 |
| `Number of Workshops` | Số lượng workshop người dùng muốn tham dự | 1 <= `Number of Workshops` <= 10 |

Hệ thống áp dụng các quy tắc validation sau:
- Nếu `Age` nhỏ hơn 18 hoặc lớn hơn 65, việc đăng ký phải bị từ chối và hiển thị thông báo lỗi.
- Nếu `Experience` nhỏ hơn 0 hoặc lớn hơn 40, việc đăng ký phải bị từ chối và hiển thị thông báo lỗi.
- Nếu `Registration Days Before Event` nhỏ hơn 1 hoặc lớn hơn 180, việc đăng ký phải bị từ chối và hiển thị thông báo lỗi.
- Nếu `Number of Workshops` nhỏ hơn 1 hoặc lớn hơn 10, việc đăng ký phải bị từ chối và hiển thị thông báo lỗi.
- Việc đăng ký chỉ được chấp nhận khi tất cả các trường dữ liệu đều nằm trong phạm vi hợp lệ của chúng.

Giả định các giá trị nominal như sau:
- `Age` = 30
- `Experience` = 10
- `Registration Days Before Event` = 90
- `Number of Workshops` = 5

Sử dụng Boundary Value Analysis (BVA), hãy thiết kế các tập test case cho hệ thống trên bằng cách áp dụng lần lượt bốn phương pháp sau: Normal BVA, Robust BVA, Worst-case BVA, và Robust Worst-case BVA. Đối với mỗi phương pháp:
- Giải thích cách tính số lượng test case được tạo ra.
- Xác định các giá trị kiểm thử được chọn cho mỗi biến.
- Trình bày các test case dưới dạng bảng.
- Đối với Worst-case BVA và Robust Worst-case BVA, chỉ trình bày một vài test case đại diện.

---

Để thiết kế các tập test case BVA, trước ta cần xác định các phạm vi hợp lệ, các giá trị nominal, và các giá trị biên cho từng biến đầu vào. Có 4 biến đầu vào:

| Variable | Valid range | Nominal value |
| --- | --- | --- |
| `Age` | 18 -> 65 | 30 |
| `Experience` | 0 -> 40 | 10 |
| `Registration Days Before Event` | 1 -> 180 | 90 |
| `Number of Workshops` | 1 -> 10 | 5 |

Hệ thống chỉ chấp nhận đăng ký khi tất cả các biến đều hợp lệ. Nếu một hoặc nhiều biến không hợp lệ, hệ thống sẽ hiển thị lỗi tương ứng.

Đối với Normal BVA, ta kiểm tra các giá trị biên hợp lệ và các giá trị hợp lệ cận biên. Chỉ có một biến được thay đổi tại một thời điểm trong khi các biến khác giữ nguyên ở giá trị nominal.

Đối với mỗi biến, ta chọn 5 giá trị:

| Variable | Normal BVA values |
| --- | --- |
| `Age` | 18, 19, 30, 64, 65 |
| `Experience` | 0, 1, 10, 39, 40 |
| `Registration Days Before Event` | 1, 2, 90, 179, 180 |
| `Number of Workshops` | 1, 2, 5, 9, 10 |

Số lượng test case là:

$$
4n + 1 = 4 \times 4 + 1 = 17\ \text{test cases}
$$

Thiết kế test case:

| Test case | `Age` | `Experience` | `Registration Days Before Event` | Workshops | Expected result |
| --- | --- | --- | --- | --- | --- |
| TC-001 | 30 | 10 | 90 | 5 | Accept registration |
| TC-002 | 18 | 10 | 90 | 5 | Accept registration |
| TC-003 | 19 | 10 | 90 | 5 | Accept registration |
| TC-004 | 64 | 10 | 90 | 5 | Accept registration |
| TC-005 | 65 | 10 | 90 | 5 | Accept registration |
| TC-006 | 30 | 0 | 90 | 5 | Accept registration |
| TC-007 | 30 | 1 | 90 | 5 | Accept registration |
| TC-008 | 30 | 39 | 90 | 5 | Accept registration |
| TC-009 | 30 | 40 | 90 | 5 | Accept registration |
| TC-010 | 30 | 10 | 1 | 5 | Accept registration |
| TC-011 | 30 | 10 | 2 | 5 | Accept registration |
| TC-012 | 30 | 10 | 179 | 5 | Accept registration |
| TC-013 | 30 | 10 | 180 | 5 | Accept registration |
| TC-014 | 30 | 10 | 90 | 1 | Accept registration |
| TC-015 | 30 | 10 | 90 | 2 | Accept registration |
| TC-016 | 30 | 10 | 90 | 9 | Accept registration |
| TC-017 | 30 | 10 | 90 | 10 | Accept registration |

Đối với Robust BVA, ta kiểm tra cả giá trị hợp lệ và giá trị không hợp lệ ngay bên ngoài các đường biên. Chỉ có một biến được thay đổi tại một thời điểm trong khi các biến khác giữ nguyên ở giá trị nominal.

Đối với mỗi biến, ta chọn 7 giá trị:

| Variable | Robust BVA values |
| --- | --- |
| `Age` | 17, 18, 19, 30, 64, 65, 66 |
| `Experience` | -1, 0, 1, 10, 39, 40, 41 |
| `Registration Days Before Event` | 0, 1, 2, 90, 179, 180, 181 |
| `Number of Workshops` | 0, 1, 2, 5, 9, 10, 11 |

Số lượng test case là:

$$
6n + 1 = 6 \times 4 + 1 = 25\ \text{test cases}
$$

Thiết kế test case:

| Test case | `Age` | `Experience` | `Registration Days Before Event` | Workshops | Expected result |
| --- | --- | --- | --- | --- | --- |
| TC-001 | 30 | 10 | 90 | 5 | Accept registration |
| TC-002 | 17 | 10 | 90 | 5 | Error: invalid `Age` |
| TC-003 | 18 | 10 | 90 | 5 | Accept registration |
| TC-004 | 19 | 10 | 90 | 5 | Accept registration |
| TC-005 | 64 | 10 | 90 | 5 | Accept registration |
| TC-006 | 65 | 10 | 90 | 5 | Accept registration |
| TC-007 | 66 | 10 | 90 | 5 | Error: invalid `Age` |
| TC-008 | 30 | -1 | 90 | 5 | Error: invalid `Experience` |
| TC-009 | 30 | 0 | 90 | 5 | Accept registration |
| TC-010 | 30 | 1 | 90 | 5 | Accept registration |
| TC-011 | 30 | 39 | 90 | 5 | Accept registration |
| TC-012 | 30 | 40 | 90 | 5 | Accept registration |
| TC-013 | 30 | 41 | 90 | 5 | Error: invalid `Experience` |
| TC-014 | 30 | 10 | 0 | 5 | Error: invalid `Registration Days Before Event` |
| TC-015 | 30 | 10 | 1 | 5 | Accept registration |
| TC-016 | 30 | 10 | 2 | 5 | Accept registration |
| TC-017 | 30 | 10 | 179 | 5 | Accept registration |
| TC-018 | 30 | 10 | 180 | 5 | Accept registration |
| TC-019 | 30 | 10 | 181 | 5 | Error: invalid `Registration Days Before Event` |
| TC-020 | 30 | 10 | 90 | 0 | Error: invalid `Number of Workshops` |
| TC-021 | 30 | 10 | 90 | 1 | Accept registration |
| TC-022 | 30 | 10 | 90 | 2 | Accept registration |
| TC-023 | 30 | 10 | 90 | 9 | Accept registration |
| TC-024 | 30 | 10 | 90 | 10 | Accept registration |
| TC-025 | 30 | 10 | 90 | 11 | Error: invalid `Number of Workshops` |

Đối với Worst-case BVA, ta sử dụng các giá trị biên hợp lệ tương tự như Normal BVA, nhưng kiểm thử tất cả các kết hợp giữa các biến bằng cách lấy tích Cartesian của các giá trị biên hợp lệ.

Đối với mỗi biến, ta chọn 5 giá trị:

| Variable | Worst-case BVA values |
| --- | --- |
| `Age` | 18, 19, 30, 64, 65 |
| `Experience` | 0, 1, 10, 39, 40 |
| `Registration Days Before Event` | 1, 2, 90, 179, 180 |
| `Number of Workshops` | 1, 2, 5, 9, 10 |

Số lượng test case là:

$$
5^n = 5^4 = 625\ \text{test cases}
$$

Thiết kế test case:

| Test case | `Age` | `Experience` | `Registration Days Before Event` | Workshops | Expected result |
| --- | --- | --- | --- | --- | --- |
| TC-001 | 18 | 0 | 1 | 1 | Accept registration |
| TC-002 | 19 | 0 | 1 | 1 | Accept registration |
| TC-003 | 30 | 0 | 1 | 1 | Accept registration |
| TC-004 | 64 | 0 | 1 | 1 | Accept registration |
| TC-005 | 65 | 0 | 1 | 1 | Accept registration |
| ... | ... | ... | ... | ... | ... |
| TC-625 | 65 | 40 | 180 | 10 | Accept registration |

Đối với Robust Worst-case BVA, ta sử dụng cả giá trị hợp lệ và không hợp lệ gần các đường biên, đồng thời kiểm thử tất cả các kết hợp giữa các biến.

Đối với mỗi biến, ta chọn 7 giá trị:

| Variable | Robust Worst-case BVA values |
| --- | --- |
| `Age` | 17, 18, 19, 30, 64, 65, 66 |
| `Experience` | -1, 0, 1, 10, 39, 40, 41 |
| `Registration Days Before Event` | 0, 1, 2, 90, 179, 180, 181 |
| `Number of Workshops` | 0, 1, 2, 5, 9, 10, 11 |

Số lượng test case là:

$$
7^n = 7^4 = 2401\ \text{test cases}
$$

Thiết kế test case:

| Test case | `Age` | `Experience` | `Registration Days Before Event` | Workshops | Expected result |
| --- | --- | --- | --- | --- | --- |
| TC-001 | 17 | 0 | 1 | 1 | Error: invalid `Age` |
| TC-002 | 18 | 0 | 1 | 1 | Accept registration |
| TC-003 | 19 | 0 | 1 | 1 | Accept registration |
| TC-004 | 30 | 0 | 1 | 1 | Accept registration |
| TC-005 | 64 | 0 | 1 | 1 | Accept registration |
| TC-006 | 65 | 0 | 1 | 1 | Accept registration |
| TC-007 | 66 | 0 | 1 | 1 | Error: invalid `Age` |
| ... | ... | ... | ... | ... | ... |
| TC-2401 | 66 | 41 | 181 | 11 | Error: invalid `Age`, `Experience`, `Registration Days Before Event`, `Number of Workshops` |

### Equivalence Partitioning

#### Movie Ticket Booking

Một hệ thống đặt vé xem phim cho phép khách hàng đặt vé bằng cách nhập hai thông tin:

| Data field | Description | Valid range |
| --- | --- | --- |
| `Age` | Tuổi của khách hàng | 6 -> 80 |
| `Seat type` | Loại ghế được chọn bởi khách hàng | S, P |

Hệ thống phải kiểm tra tính hợp lệ của dữ liệu đầu vào theo các quy tắc sau:

**Nhóm tuổi:**
- Khách hàng từ 6 đến 12 tuổi được xếp vào nhóm Child.
- Khách hàng từ 13 đến 59 tuổi được xếp vào nhóm Adult.
- Khách hàng từ 60 đến 80 tuổi được xếp vào nhóm Senior.
- Bất kỳ độ tuổi nào nhỏ hơn 6 hoặc lớn hơn 80 đều không hợp lệ.

**Loại ghế:**
- Ghế Standard được nhập là S.
- Ghế Premium được nhập là P.
- Nếu không có loại ghế nào được chọn, hệ thống phải hiển thị thông báo lỗi.
- Nếu người dùng nhập bất kỳ giá trị nào khác ngoài S hoặc P, hệ thống phải hiển thị thông báo lỗi.

Yêu cầu đặt vé chỉ được chấp nhận khi cả `Age` và `Seat type` đều hợp lệ.

Sử dụng Equivalence Class Partitioning (ECP), hãy thiết kế các tập test case cho hệ thống trên bằng cách áp dụng lần lượt bốn kỹ thuật sau: Weak Normal ECP, Strong Normal ECP, Weak Robust ECP, và Strong Robust ECP. Đối với mỗi kỹ thuật:
- Giải thích cách xác định số lượng test case được tạo ra.
- Xác định các tương đương (equivalence classes) được sử dụng cho mỗi đầu vào.
- Trình bày các test case dưới dạng bảng.
- Đối với Strong Robust ECP, chỉ trình bày một vài test case đại diện.

---

Để thiết kế các tập test case ECP, trước tiên ta cần xác định các equivalence classes cho từng biến đầu vào. Hệ thống chỉ chấp nhận đặt vé khi cả hai đầu vào đều thuộc về các equivalence classes hợp lệ:

| Variable | Equivalence class | Value | Type |
| --- | --- | --- | --- |
| `Age group` | EC1 | 6-12 | Valid: Child |
| `Age group` | EC2 | 13-59 | Valid: Adult |
| `Age group` | EC3 | 60-80 | Valid: Senior |
| `Age group` | EC4 | < 6 | Invalid |
| `Age group` | EC5 | > 80 | Invalid |
| `Seat type` | EC6 | S | Valid: Standard |
| `Seat type` | EC7 | P | Valid: Premium |
| `Seat type` | EC8 | Blank | Invalid |
| `Seat type` | EC9 | Any value other than S, P or Blank | Invalid |

Giả định `Age` là trường bắt buộc và chỉ nhận số nguyên. Nếu giao diện cho phép nhập Blank, ký tự hoặc số thập phân thì cần bổ sung các lớp không hợp lệ tương ứng.

Đối với Weak Normal ECP, ta chọn một đại diện từ mỗi lớp hợp lệ và đảm bảo mọi lớp hợp lệ đều xuất hiện ít nhất một lần: EC1, EC2, EC3, EC6, EC7.

Thiết kế test case:

| Test case | `Age` | `Seat type` | Covered classes | Expected result |
| --- | --- | --- | --- | --- |
| TC-001 | 8 | S | EC1, EC6 | Accept booking: Child, Standard |
| TC-002 | 25 | P | EC2, EC7 | Accept booking: Adult, Premium |
| TC-003 | 65 | S | EC3, EC6 | Accept booking: Senior, Standard |

Weak Normal ECP chỉ yêu cầu 3 test cases trong trường hợp này.

Đối với Weak Robust ECP, ta cần chọn cả lớp hợp lệ và không hợp lệ, nhưng vẫn chỉ yêu cầu mỗi lớp xuất hiện ít nhất một lần.

Thiết kế test case:

| Test case | `Age` | `Seat type` | Covered classes | Expected result |
| --- | --- | --- | --- | --- |
| TC-001 | 8 | S | EC1, EC6 | Accept booking: Child, Standard |
| TC-002 | 25 | P | EC2, EC7 | Accept booking: Adult, Premium |
| TC-003 | 65 | S | EC3, EC6 | Accept booking: Senior, Standard |
| TC-004 | 5 | S | EC4, EC6 | Error: invalid `Age` |
| TC-005 | 81 | P | EC5, EC7 | Error: invalid `Age` |
| TC-006 | 25 | Blank | EC2, EC8 | Error: missing `Seat type` |
| TC-007 | 25 | X | EC2, EC9 | Error: invalid `Seat type` |

Weak Robust ECP yêu cầu 7 test cases trong trường hợp này, ta chỉ cần mỗi lớp xuất hiện ít nhất một lần, không cần kết hợp mọi invalid age với mọi invalid seat.

Đối với Strong Normal ECP, ta kết hợp tất cả các lớp hợp lệ trên tất cả các đầu vào sao cho mỗi lớp hợp lệ được ghép cặp với mọi lớp hợp lệ khác.

Có 3 lớp age hợp lệ và 2 lớp seat hợp lệ, do đó số lượng test case là:

$$
3 \times 2 = 6\ \text{test cases}
$$

Thiết kế test case:

| Test case | `Age group` | `Seat type` | Expected result |
| --- | --- | --- | --- |
| TC-001 | 8 | S | Valid: Child, Standard |
| TC-002 | 8 | P | Valid: Child, Premium |
| TC-003 | 25 | S | Valid: Adult, Standard |
| TC-004 | 25 | P | Valid: Adult, Premium |
| TC-005 | 65 | S | Valid: Senior, Standard |
| TC-006 | 65 | P | Valid: Senior, Premium |

Đối với Strong Robust ECP, ta kết hợp tất cả các lớp hợp lệ và không hợp lệ trên tất cả các đầu vào, điều này tạo ra tập hợp lớn nhất.

Có 5 lớp age và 4 lớp seat, do đó số lượng test case là:

$$
5 \times 4 = 20\ \text{test cases}
$$

Thiết kế test case:

| Test case | `Age group` | `Seat type` | Expected result |
| --- | --- | --- | --- |
| TC-001 | 8 | S | Valid: Child, Standard |
| TC-002 | 8 | P | Valid: Child, Premium |
| TC-003 | 8 | Blank | Invalid: Child, Missing seat type |
| TC-004 | 8 | X | Invalid: Child, Invalid seat type |
| TC-005 | 25 | S | Valid: Adult, Standard |
| TC-006 | 25 | P | Valid: Adult, Premium |
| TC-007 | 25 | Blank | Invalid: Adult, Missing seat type |
| TC-008 | 25 | X | Invalid: Adult, Invalid seat type |
| TC-009 | 65 | S | Valid: Senior, Standard |
| TC-010 | 65 | P | Valid: Senior, Premium |
| TC-011 | 65 | Blank | Invalid: Senior, Missing seat type |
| TC-012 | 65 | X | Invalid: Senior, Invalid seat type |
| TC-013 | 5 | S | Invalid: Under 6, Standard |
| TC-014 | 5 | P | Invalid: Under 6, Premium |
| TC-015 | 5 | Blank | Invalid: Under 6, Missing seat type |
| TC-016 | 5 | X | Invalid: Under 6, Invalid seat type |
| TC-017 | 81 | S | Invalid: Over 80, Standard |
| TC-018 | 81 | P | Invalid: Over 80, Premium |
| TC-019 | 81 | Blank | Invalid: Over 80, Missing seat type |
| TC-020 | 81 | X | Invalid: Over 80, Invalid seat type |

Với tình huống bài tập đặt vé xem phim ở trên, kỹ thuật tối ưu nhất thường là Weak Robust ECP. Lý do là bài có cả dữ liệu hợp lệ và không hợp lệ: tuổi < 6, tuổi > 80, không chọn seat, chọn sai seat. Vì vậy nếu chỉ dùng Normal ECP thì chưa đủ tốt, vì nó bỏ qua các trường hợp lỗi. Tuy nhiên nếu dùng Strong Robust ECP thì quá nhiều test case: 20 test cases. Cách này phủ rất kỹ nhưng không tối ưu về thời gian, nhất là khi đây chỉ là bài toán có logic nhập liệu đơn giản.

#### Smart Locker System

Một hệ thống tủ gửi đồ tự động thông minh trong trường đại học cho phép sinh viên đặt tủ bằng cách nhập hai thông tin sau:

| Data field | Description | Valid range |
| --- | --- | --- |
| `Duration` | Thời gian gửi đồ (tính bằng phút) | 1 ≤ `Duration` ≤ 120 |
| `Locker size` | Loại tủ được chọn bởi người dùng | S, L, X |

Hệ thống kiểm tra tính hợp lệ và xử lý tính phí theo các quy tắc:
- Thời gian gửi đồ (`Duration`): chỉ nhận số nguyên tính bằng phút.
  - Từ 1 đến dưới 30 phút: Miễn phí (0 USD).
  - Từ 30 đến 120 phút: Phí cơ bản 1 USD.
  - Nhỏ hơn 1 phút hoặc lớn hơn 120 phút: Không hợp lệ.
- Loại tủ (`Locker size`):
  - Tủ nhỏ (S): Phụ phí +0 USD.
  - Tủ lớn (L): Phụ phí +1 USD.
  - Tủ cực lớn (X): Phụ phí +1.5 USD.

Nếu không chọn kích thước tủ hoặc nhập giá trị khác ngoài S, L, X: Không hợp lệ. Yêu cầu đặt tủ chỉ thành công khi cả `Duration` và `Locker size` đều hợp lệ. Khi vi phạm bất kỳ điều kiện nào, hệ thống hiển thị trạng thái lỗi và phát ra tiếng bíp.

Sử dụng kỹ thuật Equivalence Partitioning (ECP), hãy thiết kế các tập test case bằng cách áp dụng lần lượt bốn phương pháp: Weak Normal ECP, Strong Normal ECP, Weak Robust ECP, và Strong Robust ECP. Đối với mỗi kỹ thuật:
- Giải thích cách xác định số lượng test case.
- Xác định các tương đương (equivalence classes) cho từng đầu vào.
- Trình bày các test case dưới dạng bảng (đối với Strong Robust ECP, chỉ trình bày một vài test case đại diện).

---

Để thiết kế các tập test case ECP, trước tiên ta cần xác định các equivalence classes cho từng biến đầu vào. Hệ thống chỉ chấp nhận yêu cầu đặt tủ khi cả hai đầu vào đều thuộc về các equivalence classes hợp lệ:

| Variable | Equivalence class | Value | Type |
| --- | --- | --- | --- |
| `Duration` | EC1 | 1-29 | Valid: Free |
| `Duration` | EC2 | 30-120 | Valid: Charged |
| `Duration` | EC3 | < 1 | Invalid |
| `Duration` | EC4 | > 120 | Invalid |
| `Locker size` | EC5 | S | Valid: Small |
| `Locker size` | EC6 | L | Valid: Large |
| `Locker size` | EC7 | X | Valid: Extra Large |
| `Locker size` | EC8 | Blank | Invalid: Missing |
| `Locker size` | EC9 | Any value other than S, L, X or Blank | Invalid: Other character |

Đối với Weak Normal ECP, ta chọn một đại diện từ mỗi lớp hợp lệ và đảm bảo mọi lớp hợp lệ đều xuất hiện ít nhất một lần: EC1, EC2, EC5, EC6, EC7.

Số lượng test case: Do biến `Locker size` có số lớp hợp lệ lớn nhất (3 lớp), số lượng test case tối thiểu là 3.

| Test case | `Duration` | `Locker size` | Covered classes | Expected Result |
| --- | --- | --- | --- | --- |
| TC-001 | 15 | S | EC1, EC5 | Success: Fee = 0 USD |
| TC-002 | 45 | L | EC2, EC6 | Success: Fee = 2 USD (1 + 1) |
| TC-003 | 60 | X | EC2, EC7 | Success: Fee = 2.5 USD (1 + 1.5) |

Đối với Weak Robust ECP, ta cần đảm bảo mọi lớp (cả hợp lệ lẫn không hợp lệ) xuất hiện ít nhất một lần. Áp dụng giả định lỗi đơn (Single Fault Assumption), mỗi test case không hợp lệ chỉ chứa đúng 1 giá trị không hợp lệ.

Số lượng test case: 3 (Normal) + 2 (Invalid `Duration`) + 2 (`Invalid Size`) = 7 test cases

| Test case | `Duration` | `Locker size` | Covered classes | Expected Result |
| --- | --- | --- | --- | --- |
| TC-001 | 15 | S | EC1, EC5 | Success: Fee = 0 USD |
| TC-002 | 45 | L | EC2, EC6 | Success: Fee = 2 USD (1 + 1) |
| TC-003 | 60 | X | EC2, EC7 | Success: Fee = 2.5 USD (1 + 1.5) |
| TC-004 | 0 | S | EC3, EC5 | Invalid: `Duration` < 1, Beep |
| TC-005 | 150 | L | EC4, EC6 | Invalid: `Duration` > 120, Beep |
| TC-006 | 45 | Blank | EC2, EC8 | Invalid: Missing locker size, Beep |
| TC-007 | 45 | K | EC2, EC9 | Invalid: Invalid locker size, Beep |

Đối với Strong Normal ECP, tất cả các lớp hợp lệ của biến này được kết hợp với tất cả các lớp hợp lệ của biến kia.

Có 2 lớp `Duration` hợp lệ và 3 lớp `Locker size` hợp lệ, do đó số lượng test case là:

$$
2 \times 3 = 6\ \text{test cases}
$$

| Test case | `Duration` | `Locker size` | Expected Result |
| --- | --- | --- | --- |
| TC-001 | 15 | S | Success: Fee = 0 USD |
| TC-002 | 15 | L | Success: Fee = 1 USD (0 + 1) |
| TC-003 | 15 | X | Success: Fee = 1.5 USD (0 + 1.5) |
| TC-004 | 45 | S | Success: Fee = 1 USD (1 + 0) |
| TC-005 | 45 | L | Success: Fee = 2 USD (1 + 1) |
| TC-006 | 45 | X | Success: Fee = 2.5 USD (1 + 1.5) |

Giá trị `Duration = 120` vẫn thuộc EC2 và phải được chấp nhận với phí cơ bản 1 USD; `Duration = 121` thuộc EC4 và phải bị từ chối. Đây là hai giá trị nên được kiểm tra thêm bằng BVA để xác nhận biên trên.

Đối với Strong Robust ECP, ta kết hợp tất cả các lớp hợp lệ và không hợp lệ của mọi đầu vào.

Có 4 lớp `Duration` và 5 lớp `Locker size`, do đó số lượng test case là:

$$
4 \times 5 = 20\ \text{test cases}
$$

| Test case | `Duration` | `Locker size` | Expected Result |
| --- | --- | --- | --- |
| TC-001 | 15 | S | Success: Fee = 0 USD |
| TC-002 | 45 | L | Success: Fee = 2 USD (1 + 1) |
| TC-003 | 0 | S | Invalid: `Duration` < 1, Beep |
| TC-004 | 45 | Blank | Invalid: Missing locker size, Beep |
| TC-005 | 0 | Blank | Invalid: `Duration` < 1 & Missing size, Beep |
| TC-006 | 150 | K | Invalid: `Duration` > 120 & Invalid size, Beep |
| ... | ... | ... | ... |

Đối với bài toán Smart Locker System, kỹ thuật Weak Robust ECP phù hợp để kiểm tra các lớp đầu vào hợp lệ và không hợp lệ với số lượng test case nhỏ. Tuy nhiên, do phí gửi đồ phụ thuộc đồng thời vào Duration và Locker size, nên kết hợp Strong Normal ECP để kiểm tra đầy đủ 6 tổ hợp tính phí, đồng thời bổ sung các test case không hợp lệ từ Weak Robust ECP.

#### Smart Loan System

Một ứng dụng ngân hàng số cho phép khách hàng đăng ký khoản vay tín chấp trực tuyến. Hệ thống yêu cầu người dùng nhập 3 thông tin đầu vào chính để duyệt tự động:

| Data field | Description | Valid range |
| --- | --- | --- |
| `Credit Score` | Điểm tín dụng của khách hàng | 300 ≤ `Credit Score` ≤ 850 |
| `Monthly Income` | Thu nhập hàng tháng (đơn vị: triệu VNĐ) | 10 ≤ `Monthly Income` ≤ 200 |
| `Employment Type` | Form hợp đồng lao động | Permanent (P), Contract (C), Freelance (F) |

Quy tắc xử lý và phê duyệt của hệ thống như sau:

1. Điều kiện về Điểm tín dụng (`Credit Score`):
- Từ 300 đến 599: Năng lực tín dụng yếu (Weak).
- Từ 600 đến 749: Năng lực tín dụng tốt (Good).
- Từ 750 đến 850: Năng lực tín dụng xuất sắc (Excellent).
- Nhỏ hơn 300 hoặc lớn hơn 850: Dữ liệu không hợp lệ.

2. Điều kiện về Thu nhập (`Monthly Income`):
- Từ 10 đến dưới 30 triệu: Thu nhập trung bình (Tier 1).
- Từ 30 đến 200 triệu: Thu nhập cao (Tier 2).
- Nhỏ hơn 10 triệu hoặc lớn hơn 200 triệu: Dữ liệu không hợp lệ.

3. Điều kiện về Loại hình lao động (`Employment Type`):
- P (Permanent - Dài hạn): Hợp lệ.
- C (Contract - Hợp đồng): Hợp lệ.
- F (Freelance - Tự do): Hệ thống từ chối cho vay trực tuyến (Không hỗ trợ duyệt tự động, yêu cầu làm việc trực tiếp tại quầy).
- Nếu để trống (Blank) hoặc nhập ký tự khác: Dữ liệu không hợp lệ.

4. Ràng buộc kết hợp (Logic phê duyệt khoản vay):
- Hồ sơ Duyệt thành công (Approved) khi cả 3 trường đều đúng định dạng, `Employment Type` là P hoặc C, đồng thời không rơi vào trường hợp (`Credit Score` thuộc nhóm Weak VÀ `Monthly Income` thuộc nhóm Tier 1).
- Hồ sơ bị từ chối theo quy tắc nghiệp vụ nếu `Employment Type` là F, hoặc nếu Credit Score thuộc nhóm Weak và Monthly Income thuộc Tier 1, mặc dù cả hai giá trị đầu vào đều hợp lệ.
- Hệ thống hiển thị Thông báo lỗi (Error) nếu có bất kỳ trường nào có dữ liệu không hợp lệ (out of range/invalid character/blank).

---

Để thiết kế các tập test case ECP, trước tiên ta cần xác định các equivalence classes cho từng biến đầu vào bằng cách xây dựng bảng Phân tích các Lớp Tương Đương (Equivalence Classes):

| Variable | Equivalence class | Value | Type |
| --- | --- | --- | --- |
| `Credit Score` | EC1 | 300 ≤ `Credit Score` ≤ 599 | Valid: Weak |
| `Credit Score` | EC2 | 600 ≤ `Credit Score` ≤ 749 | Valid: Good |
| `Credit Score` | EC3 | 750 ≤ `Credit Score` ≤ 850 | Valid: Excellent |
| `Credit Score` | EC4 | `Credit Score` < 300 | Invalid |
| `Credit Score` | EC5 | `Credit Score` > 850 | Invalid |
| `Monthly Income` | EC6 | 10 ≤ `Monthly Income` < 30 | Valid: Tier 1 |
| `Monthly Income` | EC7 | 30 ≤ `Monthly Income` ≤ 200 | Valid: Tier 2 |
| `Monthly Income` | EC8 | `Monthly Income` < 10 | Invalid |
| `Monthly Income` | EC9 | `Monthly Income` > 200 | Invalid |
| `Employment Type` | EC10 | P | Valid: Permanent |
| `Employment Type` | EC11 | C | Valid: Contract |
| `Employment Type` | EC12 | F | Valid: Freelance (Logic Reject) |
| `Employment Type` | EC13 | Blank | Invalid: Missing |
| `Employment Type` | EC14 | Any value other than P, C, F or Blank | Invalid: Other character |

Đối với Weak Normal ECP, ta chọn một đại diện từ mỗi lớp hợp lệ và đảm bảo mọi lớp hợp lệ đều xuất hiện ít nhất một lần: EC1 –> EC3, EC6 –> EC7, EC10 –> EC12. Biến `Credit Score` và `Employment Type` có số lớp hợp lệ lớn nhất (3 lớp), nên số lượng test case tối thiểu là 3.

| Test case | `Credit Score` | `Monthly Income` | `Employment Type` | Covered classes | Expected result |
| --- | --- | --- | --- | --- | --- |
| TC-001 | 500 | 20 | P | EC1, EC6, EC10 | Rejected: Weak + Tier 1 |
| TC-002 | 680 | 50 | C | EC2, EC7, EC11 | Approved |
| TC-003 | 800 | 50 | F | EC3, EC7, EC12 | Rejected: Freelance |

Đối với Weak Robust ECP, ta cần bao phủ tất cả các lớp (cả hợp lệ lẫn không hợp lệ) ít nhất một lần, tuân thủ nguyên tắc Single Fault Assumption (mỗi test case không hợp lệ chỉ vi phạm đúng 1 biến). Số lượng test case là:

$$
3_{\text{Base Normal}} + 2_{\text{Invalid Credit}} + 2_{\text{Invalid Income}} + 2_{\text{Invalid Employment}} = 9\ \text{test cases}
$$

| Test case | `Credit Score` | `Monthly Income` | `Employment Type` | Covered classes | Expected result |
| --- | --- | --- | --- | --- | --- |
| TC-001 | 500 | 20 | P | EC1, EC6, EC10 | Rejected: Weak + Tier 1 |
| TC-002 | 680 | 50 | C | EC2, EC7, EC11 | Approved |
| TC-003 | 800 | 50 | F | EC3, EC7, EC12 | Rejected: Freelance |
| TC-004 | 200 | 50 | P | EC4, EC7, EC10 | Error: `Credit Score` < 300 |
| TC-005 | 900 | 50 | C | EC5, EC7, EC11 | Error: `Credit Score` > 850 |
| TC-006 | 680 | 5 | P | EC2, EC8, EC10 | Error: Income < 10 |
| TC-007 | 680 | 250 | C | EC2, EC9, EC11 | Error: Income > 200 |
| TC-008 | 680 | 50 | Blank | EC2, EC7, EC13 | Error: Missing employment type |
| TC-009 | 680 | 50 | K | EC2, EC7, EC14 | Error: Invalid employment type |

Đối với Strong Normal ECP, ta kết hợp tất cả các lớp hợp lệ của 3 biến được tổ hợp đầy đủ với nhau. Số lượng test case là:

$$
3_{\text{`Credit Score`}} \times 2_{\text{Income}} \times 3_{\text{Employment}} = 18\ \text{test cases}
$$

| Test case | `Credit Score` | `Monthly Income` | `Employment Type` | Expected result |
| --- | --- | --- | --- | --- |
| TC-001 | 500 | 20 | P | Rejected: Weak + Tier 1 |
| TC-002 | 500 | 20 | C | Rejected: Weak + Tier 1 |
| TC-003 | 500 | 20 | F | Rejected: Freelance & Weak + Tier 1 |
| TC-004 | 500 | 50 | P | Approved |
| TC-005 | 500 | 50 | C | Approved |
| TC-006 | 500 | 50 | F | Rejected: Freelance |
| TC-007 | 680 | 20 | P | Approved |
| TC-008 | 680 | 20 | C | Approved |
| TC-009 | 680 | 20 | F | Rejected: Freelance |
| TC-010 | 680 | 50 | P | Approved |
| TC-011 | 680 | 50 | C | Approved |
| TC-012 | 680 | 50 | F | Rejected: Freelance |
| TC-013 | 800 | 20 | P | Approved |
| TC-014 | 800 | 20 | C | Approved |
| TC-015 | 800 | 20 | F | Rejected: Freelance |
| TC-016 | 800 | 50 | P | Approved |
| TC-017 | 800 | 50 | C | Approved |
| TC-018 | 800 | 50 | F | Rejected: Freelance |

Đối với Strong Robust ECP, ta kết hợp tất cả các lớp hợp lệ và không hợp lệ của 3 biến được tổ hợp đầy đủ với nhau. Số lượng test case:

$$
5_{\text{`Credit Score`}} \times 4_{\text{Income}} \times 5_{\text{Employment}} = 100\ \text{test cases}
$$

| Test case | `Credit Score` | `Monthly Income` | `Employment Type` | Expected result |
| --- | --- | --- | --- | --- |
| TC-001 | 680 | 50 | P | Approved |
| TC-002 | 800 | 50 | F | Rejected: Freelance |
| TC-003 | 500 | 20 | C | Rejected: Weak + Tier 1 |
| TC-004 | 200 | 50 | P | Error: `Credit Score` < 300 |
| TC-005 | 680 | 5 | Blank | Error: Income < 10 & Missing employment type |
| TC-006 | 200 | 250 | K | Error: Credit < 300, Income > 200 & Invalid employment type |
| ... | ... | ... | ... | ... |

Trong bài này, `Employment Type = F` là dữ liệu đầu vào hợp lệ về định dạng nhưng dẫn đến kết quả nghiệp vụ `Rejected`; cần phân biệt trường hợp này với dữ liệu không hợp lệ dẫn đến `Error`.

Đối với hệ thống này, một lựa chọn thực tế là dùng Weak Robust ECP để kiểm tra validation, sau đó bổ sung các test có chủ đích cho tương tác nghiệp vụ: Weak + Tier 1, Weak + Tier 2, Good + Tier 1 và các trường hợp `Employment Type = F`. Strong Normal ECP vẫn hợp lệ và cho độ phủ đầy đủ 18 tổ hợp, nhưng có thể dư nếu mục tiêu chỉ là kiểm tra ràng buộc kết hợp đã nêu. Bộ Weak Normal hiện tại bắt được trường hợp Weak + Tier 1 do cách ghép đại diện đã chọn, nhưng bản thân kỹ thuật Weak Normal không bảo đảm bao phủ mọi tương tác giữa các lớp.

Với các test Strong Robust chứa nhiều đầu vào không hợp lệ, đề bài chưa quy định hệ thống hiển thị lỗi đầu tiên hay tất cả lỗi. Các expected result liệt kê nhiều lỗi ở trên dựa trên giả định hệ thống hiển thị đồng thời tất cả lỗi; nếu hệ thống dùng cơ chế first-error thì phải điều chỉnh oracle theo thứ tự ưu tiên thực tế.

### Decision Table Testing

#### Online Library Borrowing Rules

Một thư viện trực tuyến cho phép người dùng mượn sách chỉ khi đáp ứng tất cả các điều kiện sau:
- Người dùng có tài khoản hoạt động (active account).
- Người dùng không có sách quá hạn (overdue books).
- Người dùng chưa vượt quá giới hạn mượn sách cho phép.
- Giả định rằng mỗi yêu cầu chỉ mượn thêm một cuốn sách.

Các quy tắc bổ sung:
- Thành viên VIP có thể mượn tối đa 10 cuốn sách.
- Thành viên Non-VIP có thể mượn tối đa 5 cuốn sách.

Sử dụng Decision Table Testing, hãy xây dựng một Decision Table cho các quy tắc trên và thiết kế các test case tương ứng.
- Xác định các conditions và actions chính.
- Trình bày một decision table rút gọn (reduced decision table).
- Rút ra các test case từ decision table.
- Giải thích xem bài toán có chứa quy tắc vô lý/bất khả thi (impossible rule) nào không.

---

Trước tiên, ta cần xác định các business conditions:
- C1: Tài khoản có đang hoạt động không?
- C2: Người dùng có sách quá hạn không?
- C3: Người dùng có phải là thành viên VIP không?
- C4: Người dùng đã đạt đến hoặc vượt quá giới hạn mượn sách chưa?

Với các actions là:
- A1: Cho phép mượn
- A2: Từ chối mượn
- A3: Hiển thị lý do từ chối

Các quy tắc chính là:
- Nếu C1 = False, từ chối mượn.
- Nếu C2 = True, từ chối mượn.
- Nếu C4 = True, từ chối mượn.
- Chỉ khi C1 = True, C2 = False, và C4 = False, hệ thống mới cho phép mượn.
- C3 được dùng để xác định giới hạn là 5 hay 10, nhưng quyết định mượn sách cuối cùng đã được xác định bởi C4.

Từ các quy tắc trên, ta lập bảng Decision Table rút gọn. Bảng này giả định hệ thống chỉ trả về một lý do từ chối theo thứ tự ưu tiên: tài khoản không hoạt động -> có sách quá hạn -> đã đạt giới hạn. Nếu hệ thống phải hiển thị đồng thời mọi lý do, cần tách thêm các tổ hợp lỗi thay vì dùng dấu -:

| Rule | R1 | R2 | R3 | R4 |
| --- | --- | --- | --- | --- |
| C1. Account active? | F | T | T | T |
| C2. Overdue books? | - | T | F | F |
| C4. Borrowing limit reached or exceeded? | - | - | T | F |
| A1. Allow borrowing | F | F | F | T |
| A2. Reject borrowing | T | T | T | F |
| A3. Rejection reason | Account inactive | Overdue books exist | Borrowing limit exceeded | - |

Bảng rút gọn này có bốn quy tắc cốt lõi:
- R1: Từ chối vì tài khoản không hoạt động.
- R2: Từ chối vì người dùng có sách quá hạn.
- R3: Từ chối vì đã đạt hoặc vượt quá giới hạn mượn sách.
- R4: Cho phép mượn.

Thiết kế bảng test case:

| Test case | Account active | Overdue books | Member type | Current borrowed books | Limit | Expected result |
| --- | --- | --- | --- | --- | --- | --- |
| TC-001 | False | False | Non-VIP | 0 | 5 | Reject, show “account inactive” |
| TC-002 | True | True | Non-VIP | 2 | 5 | Reject, show “overdue books exist” |
| TC-003 | True | False | Non-VIP | 5 | 5 | Reject, show “borrowing limit exceeded” |
| TC-004 | True | False | VIP | 9 | 10 | Allow borrowing |

Bốn test case trên là đủ để bao phủ bốn quy tắc rút gọn.

Bởi vì C3 ảnh hưởng đến cách đánh giá C4, bộ test case thực tế cũng nên xác minh hai giới hạn mượn sách khác nhau:

| Test case | Account active | Overdue books | Member type | Current borrowed books | Limit | Expected result |
| --- | --- | --- | --- | --- | --- | --- |
| TC-005 | True | False | Non-VIP | 4 | 5 | Allow borrowing |
| TC-006 | True | False | Non-VIP | 5 | 5 | Reject because the limit has been reached |
| TC-007 | True | False | VIP | 9 | 10 | Allow borrowing |
| TC-008 | True | False | VIP | 10 | 10 | Reject because the limit has been reached |

Như vậy, Reduced Decision Table chỉ cần 4 test case cốt lõi, nhưng một bộ test case thực tế đầy đủ hơn nên chứa 8 test case để xác minh chính xác cả hai chính sách giới hạn.

Một Impossible rule xuất hiện khi hai hoặc nhiều điều kiện không thể cùng đúng tại một thời điểm do ràng buộc nghiệp vụ. Ví dụ: C1: Người đó là sinh viên. C2: Người đó là giảng viên. Nếu quy tắc nghiệp vụ nói rằng một người không thể vừa là sinh viên vừa là giảng viên cùng một lúc, thì kết hợp C1 = True và C2 = True sẽ là một impossible rule.

Bảng rút gọn trên không chứa impossible rule vì C4 được coi là điều kiện dẫn xuất đã tính sẵn và mọi giá trị True/False của nó đều có thể xảy ra với cả VIP và Non-VIP khi số sách hiện tại thay đổi. Tuy nhiên, C4 không hoàn toàn độc lập: nó được tính từ loại thành viên, số sách đang mượn và giới hạn tương ứng. Nếu một decision table chi tiết đồng thời chứa `Member type`, `Current borrowed books`, `Limit` và `Exceeded limit?`, các tổ hợp không nhất quán như Non-VIP nhưng `Limit = 10` sẽ là impossible rule và phải được loại bỏ.

### Use Case Testing

#### Hotel Guest Check-in

Cho bảng sau về một quy trình check-in khách tại khách sạn. Hãy vẽ sơ đồ Activity Diagram, sau đó thiết kế các Test Scenario và Test Case để kiểm tra quy trình này.

| Mục | Nội dung |
| --- | --- |
| Use Case name | Check in guest at the hotel |
| Assumption | Receptionist has logged in and is at the check-in page. |
| Basic flow | 1. Receptionist chooses a room type from the list to search.<br>2. System shows the list of available rooms of that room type.<br>3. Receptionist chooses a room from the list of available rooms.<br>4. System shows the detail of the selected room, and the check-in date is the current date.<br>5. Receptionist enters the information of the guest and the expected check-out date and confirms the check-in.<br>6. System checks the information and records the information. |
| Alternative flow | **Change room:** Before entering guest information in Step 5, receptionist may choose to change the room:<br>- 5A.1. Receptionist chooses another room from the list of other available rooms.<br>Continue at step 4 of the basic flow.<br><br>**Upgrade room:** Before selecting a room in Step 3, receptionist may choose to view available rooms of higher room types:<br>- 3B.1. Receptionist chooses the upgrade button.<br>- 3B.2. System shows the list of available rooms of higher room types, ordered by room type categories.<br>Continue at step 3 of the basic flow.<br><br>**Check-in by reservation:** At Step 1 of the basic flow, when there is possibly a reservation:<br>- 1A.1. Receptionist enters the guest name to search for the reservation.<br>- 1A.2. System shows the page of matched reservations.<br>- 1A.3. Receptionist chooses the correct reservation.<br>- 1A.4. System shows the list of other available rooms of the room type of the booking.<br>Continue at step 3 of the basic flow. |
| Exception | **No reservation:** After searching reservation using guest name in Step 1A.1, if no reservation is found:<br>- 1A.2.B.1. System shows the page of no reservations.<br>Continue at step 1 of the basic flow.<br><br>**Mis-configure required information:** At Step 6 of the basic flow, when there are violations of required guest information or when the expected check-out date is before the check-in date, the system shows the message: "[data item] misconfigured, please check" and does not continue.<br>The required guest information includes: first name, last name, date of birth, gender, and ID number. |

Activity diagram của quy trình check-in khách tại khách sạn được trình bày trong hình sau:

![](diagrams/V0S2AU6.png)

- Với Alternative flow Change room, xảy ra ngay trước bước 5 để khách hàng có thể chọn lại phòng khác, sau đó nối vào flow bước 4 để hệ thống hiển thị lại thông tin chi tiết về phòng đó.
- Với Alternative flow Upgrade room, tùy theo ngữ cảnh thực tế mà nối flow vào. Ví dụ, sau bước 3B2, nếu nối flow vào sau bước 2: việc upgrade có thể diễn ra nhiều lần. Nếu nối flow vào trước bước 3, việc upgrade chỉ diễn ra một lần như trong sơ đồ đang vẽ.
- Với Alternative flow Check-in by reservation, xảy ra trước bước 1 khi khách hàng đã có đặt phòng trước. 1A4 cần được nối flow vào sau bước 2, và ngay trước Alternative flow 3B1, để khách hàng có thể thực hiện upgrade. Nếu 1A4 được nối flow vào sau Alternative flow 3B1, khách hàng không thể upgrade.
- Với Exception No reservation, xảy ra ngày sau 1A1, sau đó 1A2B1 cần được nối flow vào Alternative node trước bước 1 để có thể thực hiện từ bước 1, hoặc có thể đi vào flow 1A1 để kiểm tra reservation.
- Với Exception Mis-configure required information, cần thực hiện trước bước 6. Exception này không được thực thi theo như mô tả "does not continue", do đó nó cần đi đến điểm kết thúc.

Dựa trên Activity Diagram và Use Case Specification, ta thiết kế 6 Test Scenario cơ bản nhằm bao phủ Basic Flow, các Alternative Flow và các Exception Flow. Mỗi luồng được kiểm thử ít nhất một lần. Bộ scenario này hướng đến bao phủ các nhánh nghiệp vụ chính (Branch Coverage), không nhằm liệt kê toàn bộ đường đi khả thi (All-Paths Coverage), vì các Alternative Flow và Exception Flow có thể kết hợp với nhau hoặc được thực hiện lặp lại. Các test scenarios được trình bày trong bảng sau:

| Test scenario ID | Mô tả | Flow |
| --- | --- | --- |
| TS-001 | Happy Path: Check-in trực tiếp thành công | 1 → 2 → 3 → 4 → 5 → 6 |
| TS-002 | Check-in by reservation thành công | 1A1 → 1A2 → 1A3 → 1A4 → 3 → 4 → 5 → 6 |
| TS-003 | Không tìm thấy reservation, sau đó check-in trực tiếp | 1A1 → 1A2B1 → 1 → 2 → 3 → 4 → 5 → 6 |
| TS-004 | Upgrade room trước khi chọn phòng | 1 → 2 → 3B1 → 3B2 → 3 → 4 → 5 → 6 |
| TS-005 | Change room trước khi nhập thông tin check-in | 1 → 2 → 3 → 4 → 5A1 → 4 → 5 → 6 |
| TS-006 | Dữ liệu check-in không hợp lệ | 1 → 2 → 3 → 4 → 5 → ERR |

Để thiết kế Test Case, ta sử dụng bộ dữ liệu mẫu sau:

| Data Field             | Test Data        |
| ---------------------- | ---------------- |
| Receptionist Account   | `receptionist01` |
| Room Type              | Standard         |
| Available Room         | 101, 102         |
| Upgrade Room Type      | Deluxe           |
| Upgrade Available Room | 201              |
| Guest First Name       | An               |
| Guest Last Name        | Nguyen           |
| Date of Birth          | 10/02/1995       |
| Gender                 | Male             |
| ID Number              | ID001            |
| Reservation ID         | RES001           |
| Reservation Guest Name | An Nguyen        |
| Reservation Room Type  | Deluxe           |
| Check-in Date          | 04/06/2026       |
| Valid Check-out Date   | 05/06/2026       |

Giả định kiểm thử: Ngày hiện tại của hệ thống được cố định là 04/06/2026 trong môi trường test. Các phòng 101, 102 và 201 đều còn trống. Reservation `RES001` tồn tại và thuộc về khách An Nguyen. Các test case được thực thi độc lập, với trạng thái phòng và reservation được khôi phục trước mỗi lần chạy để tránh trường hợp test case trước làm ảnh hưởng đến test case sau.

Use Case Testing: Nhóm này kiểm tra các luồng Basic Flow, Alternative Flow và Exception Flow liên quan đến tìm kiếm reservation, upgrade room và change room.

| Test Case ID | Test Scenario | Test Case Description                                            | Preconditions                                                                                                                  | Test Data                                                                                                            | Test Steps                                                                                                                                                                                                                                | Expected Result                                                                                                                                                                                                                                                                       |
| ------------ | ------------- | ---------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------ | -------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| TC-001       | TS-001        | Check-in trực tiếp thành công (Basic Flow)                       | Receptionist đã đăng nhập và đang ở Check-in Page. Phòng Standard 101 còn trống.                                               | Room Type: Standard; Room: 101; Guest: An Nguyen; DOB: 10/02/1995; Gender: Male; ID: ID001; Check-out: 05/06/2026    | 1. Chọn Room Type = Standard. 2. Chọn phòng 101 trong danh sách. 3. Kiểm tra thông tin phòng. 4. Nhập đầy đủ Guest Information và Check-out Date. 5. Nhấn Confirm Check-in.                                                               | 1. Hệ thống hiển thị danh sách phòng Standard còn trống. 2. Hiển thị đúng thông tin phòng 101. 3. Check-in Date mặc định là 04/06/2026. 4. Thông tin hợp lệ được chấp nhận. 5. Hệ thống ghi nhận check-in thành công cho khách An Nguyen tại phòng 101.                               |
| TC-002       | TS-002        | Check-in thành công bằng reservation có sẵn                      | Receptionist đã đăng nhập. Reservation RES001 tồn tại. Phòng Deluxe 201 còn trống.                                             | Guest Search: An Nguyen; Reservation: RES001; Room Type: Deluxe; Room: 201; Check-out: 05/06/2026                    | 1. Chọn tìm kiếm reservation. 2. Nhập tên An Nguyen. 3. Chọn reservation RES001. 4. Chọn phòng Deluxe 201. 5. Nhập đầy đủ thông tin khách và ngày check-out. 6. Nhấn Confirm Check-in.                                                    | 1. Hiển thị các reservation khớp với tên khách. 2. Reservation RES001 được tìm thấy. 3. Hiển thị danh sách phòng Deluxe còn trống. 4. Hiển thị đúng thông tin phòng 201. 5. Check-in được ghi nhận thành công cho khách An Nguyen tại phòng 201.                                      |
| TC-003       | TS-003        | Không tìm thấy reservation, sau đó check-in trực tiếp thành công | Receptionist đã đăng nhập. Không tồn tại reservation cho tên No Match. Phòng Standard 101 còn trống.                           | Guest Search: No Match; Room Type: Standard; Room: 101; Guest: An Nguyen; Check-out: 05/06/2026                      | 1. Chọn tìm kiếm reservation. 2. Nhập No Match. 3. Thực hiện tìm kiếm. 4. Quay về bước chọn Room Type. 5. Chọn Standard và phòng 101. 6. Nhập đầy đủ thông tin khách. 7. Nhấn Confirm Check-in.                                           | 1. Hệ thống hiển thị trang không tìm thấy reservation. 2. Cho phép quay lại bước chọn Room Type. 3. Hiển thị danh sách phòng Standard còn trống. 4. Hệ thống ghi nhận check-in thành công tại phòng 101.                                                                              |
| TC-004       | TS-004        | Upgrade room trước khi chọn phòng                                | Receptionist đã đăng nhập. Có phòng Standard và Deluxe còn trống. Deluxe là loại phòng cao hơn Standard theo dữ liệu kiểm thử. | Original Room Type: Standard; Upgrade Room Type: Deluxe; Selected Room: 201; Guest: An Nguyen; Check-out: 05/06/2026 | 1. Chọn Room Type = Standard. 2. Tại danh sách phòng, chọn Upgrade Room. 3. Kiểm tra danh sách các loại phòng cao hơn. 4. Chọn phòng Deluxe 201. 5. Nhập đầy đủ thông tin khách và ngày check-out. 6. Nhấn Confirm Check-in.              | 1. Hệ thống hiển thị danh sách phòng thuộc các loại cao hơn Standard và còn trống. 2. Danh sách được sắp xếp theo Room Type Category. 3. Phòng Deluxe 201 có thể được chọn. 4. Hệ thống hiển thị đúng thông tin phòng 201. 5. Check-in được ghi nhận thành công tại phòng Deluxe 201. |
| TC-005       | TS-005        | Change room trước khi nhập thông tin khách                       | Receptionist đã đăng nhập. Phòng Standard 101 và 102 còn trống.                                                                | Original Room: 101; New Room: 102; Room Type: Standard; Guest: An Nguyen; Check-out: 05/06/2026                      | 1. Chọn Room Type = Standard. 2. Chọn phòng 101. 3. Tại trang thông tin phòng, chọn Change Room. 4. Chọn phòng Standard 102. 5. Kiểm tra thông tin phòng mới. 6. Nhập đầy đủ thông tin khách và ngày check-out. 7. Nhấn Confirm Check-in. | 1. Hệ thống hiển thị danh sách các phòng khác còn trống. 2. Cho phép chọn phòng 102. 3. Hiển thị thông tin chi tiết của phòng 102 thay cho phòng 101. 4. Check-in Date là 04/06/2026. 5. Check-in được ghi nhận thành công cho phòng 102, không phải phòng 101.                       |

Equivalence Partitioning: Nhóm này bao phủ TS-006, theo Use Case Specification, năm trường thông tin bắt buộc là First Name, Last Name, Date of Birth, Gender và ID Number. Với mỗi test case, chỉ một trường được để trống, tất cả trường còn lại đều hợp lệ. Cách thiết kế này giúp xác định rõ lỗi validation tương ứng.

| Test Case ID | Test Scenario | Test Case Description                       | Preconditions                                                                                | Test Data                                                                                             | Test Steps                                                                                                                           | Expected Result                                                                               |
| ------------ | ------------- | ------------------------------------------- | -------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------ | --------------------------------------------------------------------------------------------- |
| TC-006       | TS-006        | Kiểm tra validation khi thiếu First Name    | Receptionist đã đăng nhập. Phòng Standard 101 còn trống. Đang ở bước nhập Guest Information. | First Name: Blank; Last Name: Nguyen; DOB: 10/02/1995; Gender: Male; ID: ID001; Check-out: 05/06/2026 | 1. Để trống First Name. 2. Nhập đầy đủ các trường còn lại. 3. Nhấn Confirm Check-in.                                                 | 1. Hiển thị `First Name misconfigured, please check`. 2. Hệ thống không ghi nhận check-in.    |
| TC-007       | TS-006        | Kiểm tra validation khi thiếu Last Name     | Receptionist đã đăng nhập. Phòng Standard 101 còn trống. Đang ở bước nhập Guest Information. | First Name: An; Last Name: Blank; DOB: 10/02/1995; Gender: Male; ID: ID001; Check-out: 05/06/2026     | 1. Nhập First Name = An. 2. Để trống Last Name. 3. Nhập đầy đủ các trường còn lại. 4. Nhấn Confirm Check-in.                         | 1. Hiển thị `Last Name misconfigured, please check`. 2. Hệ thống không ghi nhận check-in.     |
| TC-008       | TS-006        | Kiểm tra validation khi thiếu Date of Birth | Receptionist đã đăng nhập. Phòng Standard 101 còn trống. Đang ở bước nhập Guest Information. | First Name: An; Last Name: Nguyen; DOB: Blank; Gender: Male; ID: ID001; Check-out: 05/06/2026         | 1. Nhập First Name và Last Name hợp lệ. 2. Để trống Date of Birth. 3. Nhập đầy đủ các trường còn lại. 4. Nhấn Confirm Check-in.      | 1. Hiển thị `Date of Birth misconfigured, please check`. 2. Hệ thống không ghi nhận check-in. |
| TC-009       | TS-006        | Kiểm tra validation khi thiếu Gender        | Receptionist đã đăng nhập. Phòng Standard 101 còn trống. Đang ở bước nhập Guest Information. | First Name: An; Last Name: Nguyen; DOB: 10/02/1995; Gender: Blank; ID: ID001; Check-out: 05/06/2026   | 1. Nhập First Name, Last Name và DOB hợp lệ. 2. Không chọn Gender. 3. Nhập các trường còn lại. 4. Nhấn Confirm Check-in.             | 1. Hiển thị `Gender misconfigured, please check`. 2. Hệ thống không ghi nhận check-in.        |
| TC-010       | TS-006        | Kiểm tra validation khi thiếu ID Number     | Receptionist đã đăng nhập. Phòng Standard 101 còn trống. Đang ở bước nhập Guest Information. | First Name: An; Last Name: Nguyen; DOB: 10/02/1995; Gender: Male; ID: Blank; Check-out: 05/06/2026    | 1. Nhập đầy đủ First Name, Last Name, DOB và Gender. 2. Để trống ID Number. 3. Nhập Check-out Date hợp lệ. 4. Nhấn Confirm Check-in. | 1. Hiển thị `ID Number misconfigured, please check`. 2. Hệ thống không ghi nhận check-in.     |

Các trường hợp có dữ liệu hợp lệ đã được kiểm thử trong TC-001 đến TC-005. Vì vậy, không cần tạo thêm một test case ECP chỉ để kiểm tra tất cả trường hợp lệ.

Boundary Value Analysis: Theo Use Case Specification, Expected Check-out Date không được trước Check-in Date.

| Test Case ID | Test Scenario | Test Case Description                                | Preconditions                                                                                      | Test Data                                                                                               | Test Steps                                                                                                                                                                | Expected Result                                                                                                                                          |
| ------------ | ------------- | ---------------------------------------------------- | -------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------- |
| TC-011       | TS-006        | Kiểm tra Check-out Date trước Check-in Date một ngày | Receptionist đã đăng nhập. Phòng Standard 101 còn trống. Check-in Date của hệ thống là 04/06/2026. | Check-in: 04/06/2026; Check-out: 03/06/2026; Guest: An Nguyen; DOB: 10/02/1995; Gender: Male; ID: ID001 | 1. Chọn phòng Standard 101. 2. Kiểm tra Check-in Date = 04/06/2026. 3. Nhập đầy đủ thông tin khách hợp lệ. 4. Nhập Check-out Date = 03/06/2026. 5. Nhấn Confirm Check-in. | 1. Hệ thống phát hiện Check-out Date trước Check-in Date. 2. Hiển thị `Expected Check-out Date misconfigured, please check`. 3. Không ghi nhận check-in. |
| TC-012       | TS-001        | Kiểm tra Check-out Date bằng Check-in Date           | Receptionist đã đăng nhập. Phòng Standard 101 còn trống. Check-in Date của hệ thống là 04/06/2026. | Check-in: 04/06/2026; Check-out: 04/06/2026; Guest: An Nguyen; DOB: 10/02/1995; Gender: Male; ID: ID001 | 1. Chọn phòng Standard 101. 2. Kiểm tra Check-in Date = 04/06/2026. 3. Nhập đầy đủ thông tin khách hợp lệ. 4. Nhập Check-out Date = 04/06/2026. 5. Nhấn Confirm Check-in. | 1. Check-out Date được chấp nhận theo đặc tả hiện tại. 2. Không hiển thị lỗi ngày check-out. 3. Hệ thống ghi nhận check-in thành công.                   |
| TC-013       | TS-001        | Kiểm tra Check-out Date sau Check-in Date một ngày   | Receptionist đã đăng nhập. Phòng Standard 101 còn trống. Check-in Date của hệ thống là 04/06/2026. | Check-in: 04/06/2026; Check-out: 05/06/2026; Guest: An Nguyen; DOB: 10/02/1995; Gender: Male; ID: ID001 | 1. Chọn phòng Standard 101. 2. Kiểm tra Check-in Date = 04/06/2026. 3. Nhập đầy đủ thông tin khách hợp lệ. 4. Nhập Check-out Date = 05/06/2026. 5. Nhấn Confirm Check-in. | 1. Check-out Date được chấp nhận. 2. Không hiển thị lỗi validation. 3. Hệ thống ghi nhận check-in thành công cho phòng 101.                              |

Lưu ý: TC-012 chấp nhận ngày check-out bằng ngày check-in vì đặc tả chỉ cấm ngày check-out trước ngày check-in. Đây là kết quả theo yêu cầu đã cho, không khẳng định rằng mọi khách sạn đều cho phép lưu trú không qua đêm.

Decision Table Testing không cần thiết phải áp dụng vì logic kiểm tra dữ liệu tương đối đơn giản, các điều kiện validation độc lập và những trường hợp quan trọng đã được bao phủ bằng Equivalence Partitioning (ECP) và Boundary Value Analysis (BVA). Decision Table Testing đặc biệt hữu ích khi kết quả của hệ thống phụ thuộc vào sự kết hợp của nhiều điều kiện. Nếu chỉ kiểm thử từng điều kiện độc lập, ta có thể bỏ sót lỗi trong logic kết hợp. Đây là trường hợp Decision Table phát huy tác dụng.

Bảng Test Coverage Matrix:

| Requirement/Flow                      | Test Case ID | Technique        |
| ------------------------------------- | ------------ | ---------------- |
| Basic Flow — Direct Check-in          | TC-001       | Use Case Testing |
| Alternative — Check-in by Reservation | TC-002       | Use Case Testing |
| Exception — No Reservation            | TC-003       | Use Case Testing |
| Alternative — Upgrade Room            | TC-004       | Use Case Testing |
| Alternative — Change Room             | TC-005       | Use Case Testing |
| Required Field — First Name           | TC-006       | ECP              |
| Required Field — Last Name            | TC-007       | ECP              |
| Required Field — Date of Birth        | TC-008       | ECP              |
| Required Field — Gender               | TC-009       | ECP              |
| Required Field — ID Number            | TC-010       | ECP              |
| Check-out Date below boundary         | TC-011       | BVA              |
| Check-out Date at boundary            | TC-012       | BVA              |
| Check-out Date above boundary         | TC-013       | BVA              |

### State Transition Testing

#### E-commerce Order Management System

**Project Overview**

- Project Name: E-Commerce Order Management System (OMS)
- Module: Order Lifecycle Management
- Testing Technique: State Transition Testing
- Business Context: Một công ty thương mại điện tử đang phát triển hệ thống quản lý đơn hàng. Sau khi khách hàng đặt hàng thành công, đơn hàng sẽ trải qua nhiều trạng thái tùy thuộc vào quá trình thanh toán, xử lý tại kho, vận chuyển và giao hàng. Hệ thống cho phép khách hàng hủy đơn trong một số giai đoạn nhất định. Ngoài ra, nếu đơn hàng đã thanh toán nhưng bị hủy, hệ thống phải thực hiện hoàn tiền.

**Software Requirements Specification (SRS)**

*BR-01. Order Creation*

- Khi khách hàng đặt hàng thành công, hệ thống tạo một đơn hàng có trạng thái ban đầu là `PENDING_PAYMENT`.
- Mỗi đơn hàng có một mã `Order ID` duy nhất.

*BR-02. Payment Processing*

- Khi đơn hàng ở trạng thái `PENDING_PAYMENT`:
  - Nếu thanh toán thành công, đơn hàng chuyển sang `PAID`.
  - Nếu thanh toán thất bại, đơn hàng vẫn ở `PENDING_PAYMENT` để khách hàng thử lại.
  - Nếu không thanh toán trong vòng 30 phút kể từ khi tạo đơn, đơn hàng tự động chuyển sang `CANCELLED`.
- Khi đơn hàng đã `PAID`, hệ thống không được ghi nhận thêm một lần thanh toán thành công cho cùng đơn hàng.

*BR-03. Order Processing*

- Khi đơn hàng ở trạng thái `PAID`, nhân viên kho có thể xác nhận bắt đầu xử lý đơn hàng.
- Đơn hàng chuyển sang `PROCESSING`.
- Sau khi đóng gói hoàn tất, đơn hàng chuyển sang `READY_TO_SHIP`.

*BR-04. Shipping*

- Khi đơn hàng ở trạng thái `READY_TO_SHIP`, nhân viên vận chuyển có thể xác nhận bàn giao đơn hàng.
- Đơn hàng chuyển sang `SHIPPED`.
- Khi giao hàng thành công, đơn hàng chuyển sang `DELIVERED`.

*BR-05. Order Cancellation*

- Khách hàng được phép hủy đơn khi đơn hàng đang ở một trong các trạng thái: `PENDING_PAYMENT`, `PAID`, `PROCESSING`.
- Quy tắc xử lý:
  - Nếu đơn hàng chưa thanh toán (`PENDING_PAYMENT`), hủy đơn sẽ chuyển trực tiếp sang `CANCELLED`.
  - Nếu đơn hàng đã thanh toán (`PAID` hoặc `PROCESSING`), hủy đơn sẽ chuyển sang `REFUND_PENDING` để chờ hoàn tiền.
  - Nếu hoàn tiền thành công, đơn hàng chuyển sang `REFUNDED`.
  - Nếu hoàn tiền thất bại, đơn hàng vẫn ở `REFUND_PENDING` để hệ thống thử lại.
- Khách hàng không được phép hủy đơn khi trạng thái là `READY_TO_SHIP`, `SHIPPED`, `DELIVERED`, `CANCELLED`, `REFUND_PENDING` hoặc `REFUNDED`.

*BR-06. Invalid State Transition*

- Nếu người dùng hoặc hệ thống gửi một yêu cầu chuyển trạng thái không hợp lệ:
  - Hệ thống phải từ chối yêu cầu.
  - Trạng thái đơn hàng phải giữ nguyên.
  - Không được tạo ra tác động phụ không hợp lệ, chẳng hạn ghi nhận thêm thanh toán, tạo yêu cầu hoàn tiền hoặc bàn giao hàng.
  - API trả về HTTP `409 Conflict` với thông báo `Invalid order state transition`.
- Quy định này áp dụng cho các yêu cầu thay đổi trạng thái không hợp lệ; không áp dụng cho thanh toán thất bại hoặc hoàn tiền thất bại đã được định nghĩa là những kết quả nghiệp vụ hợp lệ.

*BR-07. Terminal States*

- Các trạng thái sau được xem là trạng thái kết thúc: `CANCELLED`, `DELIVERED`, `REFUNDED`.
- Một khi đơn hàng đã ở trạng thái kết thúc, không được chuyển sang bất kỳ trạng thái nào khác.

*BR-08. Operational Assumptions*

- Để bài tập có thể kiểm thử một cách xác định, dự án thống nhất thêm các giả định:
  - Các sự kiện được xử lý tuần tự theo thời điểm hệ thống chấp nhận.
  - Payment Success và Refund Success chỉ được xử lý khi đơn hàng đang ở trạng thái cho phép tương ứng.
  - Các thao tác không hợp lệ không làm thay đổi dữ liệu nghiệp vụ.
  - Việc thanh toán, hoàn tiền và vận chuyển được mô phỏng bằng các dịch vụ giả lập (mock services) trong môi trường test.
  - Mỗi test case có thể bắt đầu từ một đơn hàng được chuẩn bị sẵn ở trạng thái cần kiểm tra.

Hãy thiết kể bảng test case đầy đủ, và xác định ít nhất năm lỗi có thể xảy ra nếu lập trình viên triển khai sai logic trạng thái.

---

State Transition Testing là một kỹ thuật Black Box Testing dựa trên mô hình, dùng để kiểm tra hành vi của hệ thống khi nó chuyển từ trạng thái này sang trạng thái khác dưới tác động của các sự kiện.

Ví dụ: `PENDING_PAYMENT + Payment Success → PAID`. Trong đó:

- Current State: `PENDING_PAYMENT`
- Event: `Payment Success`
- Next State: `PAID`

Một chuyển đổi không hợp lệ có thể là: `DELIVERED + Cancel Order → Rejected`. Trong trường hợp này, hệ thống không được chuyển sang `CANCELLED`.

Sự phân biệt giữa các khái niệm State, Event, Transition và Guard được trình bày trong bảng sau:

| Thuật ngữ  | Ý nghĩa                                           | Ví dụ                   |
| ---------- | ------------------------------------------------- | ----------------------- |
| State      | Trạng thái hiện tại của đối tượng                 | `PAID`                  |
| Event      | Sự kiện tác động lên đối tượng                    | `Cancel Order`          |
| Transition | Chuyển đổi từ trạng thái này sang trạng thái khác | `PAID → REFUND_PENDING` |
| Guard      | Điều kiện cần thỏa mãn để chuyển đổi              | Order đang ở `PAID`     |
| Action     | Hành động thực hiện khi xử lý sự kiện             | Tạo yêu cầu hoàn tiền   |

> Một Event không nhất thiết phải làm thay đổi State.

Ví dụ: `PENDING_PAYMENT + Payment Failed → PENDING_PAYMENT`

Đây là một chuyển đổi tự quay lại trạng thái cũ (*self-transition*), nhưng hệ thống vẫn phải xử lý kết quả thanh toán thất bại.

Tương tự: `REFUND_PENDING + Refund Failed → REFUND_PENDING`

Đây là hành vi hợp lệ theo yêu cầu, không phải Invalid Transition.

Các mức độ bao phủ được trình bày trong bảng sau:

| Coverage                     | Ý nghĩa                                                            |
| ---------------------------- | ------------------------------------------------------------------ |
| State Coverage               | Mỗi trạng thái được đi qua ít nhất một lần                         |
| Valid Transition Coverage    | Mỗi chuyển đổi hợp lệ được thực hiện ít nhất một lần               |
| Invalid Transition Coverage  | Các chuyển đổi không hợp lệ được kiểm tra theo phạm vi xác định    |
| Transition Pair Coverage     | Mỗi cặp chuyển đổi hợp lệ liên tiếp được thực hiện ít nhất một lần |
| Transition Sequence Coverage | Kiểm tra các chuỗi chuyển đổi có độ dài được xác định              |

State Coverage yếu hơn Transition Coverage: đi qua tất cả trạng thái không đồng nghĩa đã kiểm thử tất cả cách chuyển đến hoặc rời khỏi từng trạng thái.

Từ tài liệu SRS, ta xác định được 9 trạng thái trong bảng sau:

| State ID | State Name      | Description                | Type         |
| -------- | --------------- | -------------------------- | ------------ |
| S1       | PENDING_PAYMENT | Chờ thanh toán             | Non-terminal |
| S2       | PAID            | Đã thanh toán              | Non-terminal |
| S3       | PROCESSING      | Đang xử lý tại kho         | Non-terminal |
| S4       | READY_TO_SHIP   | Đã đóng gói, sẵn sàng giao | Non-terminal |
| S5       | SHIPPED         | Đã bàn giao vận chuyển     | Non-terminal |
| S6       | DELIVERED       | Đã giao hàng thành công    | Terminal     |
| S7       | CANCELLED       | Đã hủy khi chưa thanh toán | Terminal     |
| S8       | REFUND_PENDING  | Đang chờ hoàn tiền         | Non-terminal |
| S9       | REFUNDED        | Đã hoàn tiền thành công    | Terminal     |

Danh sách sự kiện được trình bày trong bảng sau:

| Event ID | Event               |
| -------- | ------------------- |
| E1       | Payment Success     |
| E2       | Payment Failed      |
| E3       | Payment Timeout     |
| E4       | Start Processing    |
| E5       | Finish Packing      |
| E6       | Handover to Carrier |
| E7       | Delivery Success    |
| E8       | Cancel Order        |
| E9       | Refund Success      |
| E10      | Refund Failed       |

Bảng State Transition Table được trình bày như sau:

| Transition ID | Current State   | Event               | Next State      | Expected Action                 |
| ------------- | --------------- | ------------------- | --------------- | ------------------------------- |
| T01           | PENDING_PAYMENT | Payment Success     | PAID            | Ghi nhận thanh toán             |
| T02           | PENDING_PAYMENT | Payment Failed      | PENDING_PAYMENT | Thông báo thất bại, cho thử lại |
| T03           | PENDING_PAYMENT | Payment Timeout     | CANCELLED       | Hủy đơn khi đủ 30 phút          |
| T04           | PENDING_PAYMENT | Cancel Order        | CANCELLED       | Hủy đơn, không hoàn tiền        |
| T05           | PAID            | Start Processing    | PROCESSING      | Bắt đầu xử lý tại kho           |
| T06           | PAID            | Cancel Order        | REFUND_PENDING  | Tạo yêu cầu hoàn tiền           |
| T07           | PROCESSING      | Finish Packing      | READY_TO_SHIP   | Xác nhận đóng gói               |
| T08           | PROCESSING      | Cancel Order        | REFUND_PENDING  | Tạo yêu cầu hoàn tiền           |
| T09           | READY_TO_SHIP   | Handover to Carrier | SHIPPED         | Ghi nhận bàn giao               |
| T10           | SHIPPED         | Delivery Success    | DELIVERED       | Xác nhận giao thành công        |
| T11           | REFUND_PENDING  | Refund Success      | REFUNDED        | Ghi nhận hoàn tiền              |
| T12           | REFUND_PENDING  | Refund Failed       | REFUND_PENDING  | Ghi nhận thất bại, chờ thử lại  |

Ta có 12 valid transitions. Trong đó, T02 và T12 là các self-transitions.

Bảng Invalid Transition Table được trình bày như sau:

| Invalid ID | Current State   | Event               | Expected Result             |
| ---------- | --------------- | ------------------- | --------------------------- |
| IT01       | PAID            | Payment Success     | Reject, giữ PAID            |
| IT02       | PROCESSING      | Payment Success     | Reject, giữ PROCESSING      |
| IT03       | READY_TO_SHIP   | Cancel Order        | Reject, giữ READY_TO_SHIP   |
| IT04       | SHIPPED         | Cancel Order        | Reject, giữ SHIPPED         |
| IT05       | DELIVERED       | Cancel Order        | Reject, giữ DELIVERED       |
| IT06       | CANCELLED       | Payment Success     | Reject, giữ CANCELLED       |
| IT07       | REFUNDED        | Refund Success      | Reject, giữ REFUNDED        |
| IT08       | PENDING_PAYMENT | Start Processing    | Reject, giữ PENDING_PAYMENT |
| IT09       | PAID            | Handover to Carrier | Reject, giữ PAID            |
| IT10       | SHIPPED         | Refund Success      | Reject, giữ SHIPPED         |

Ta không cần liệt kê mọi cặp State–Event không hợp lệ ngay lập tức. Trước tiên, chọn các trường hợp có rủi ro nghiệp vụ cao. Mỗi trường hợp phải trả về HTTP `409 Conflict`, thông báo `Invalid order state transition` và không phát sinh tác động phụ không hợp lệ.

Tập đường đi sau có thể bao phủ toàn bộ 12 chuyển đổi theo All Valid Transitions Coverage:

| Path | Transition Sequence               |
| ---- | --------------------------------- |
| P1   | T02 → T01 → T05 → T07 → T09 → T10 |
| P2   | T03                               |
| P3   | T04                               |
| P4   | T01 → T06 → T12 → T11             |
| P5   | T01 → T05 → T08 → T11             |

Transition Pair Coverage kiểm tra các cặp chuyển đổi hợp lệ có thể diễn ra liên tiếp. Để không bỏ sót, ta có thể lập bảng các cặp chuyển đổi dựa trên trạng thái đích của chuyển đổi thứ nhất và trạng thái nguồn của chuyển đổi thứ hai:

| First Transition | Possible Next Transitions |
| ---------------- | ------------------------- |
| T01              | T05, T06                  |
| T02              | T01, T02, T03, T04        |
| T03              | Không có                  |
| T04              | Không có                  |
| T05              | T07, T08                  |
| T06              | T11, T12                  |
| T07              | T09                       |
| T08              | T11, T12                  |
| T09              | T10                       |
| T10              | Không có                  |
| T11              | Không có                  |
| T12              | T11, T12                  |

Vậy có **16 cặp chuyển đổi hợp lệ** theo mô hình này. Một bộ test đạt 100% Valid Transition Coverage chưa chắc đạt 100% Transition Pair Coverage. Ví dụ, T01 và T06 có thể đều được thực hiện, nhưng cặp `T01 → T06` chưa chắc đã xuất hiện trong một chuỗi kiểm thử.

Để test case dễ thực thi, ta sử dụng các dữ liệu mẫu:

| Field                  | Test Data           |
| ---------------------- | ------------------- |
| Customer ID            | CUST001             |
| Order ID               | ORD1001 đến ORD1030 |
| Order Amount           | 1,500,000 VND       |
| Payment Method         | Bank Transfer       |
| Payment Transaction ID | PAY001              |
| Refund Transaction ID  | REF001              |
| Carrier                | GHN                 |
| Warehouse Staff        | WH001               |
| Shipping Staff         | SH001               |

Valid Transition Test Cases:

| TC ID     | Description             | Preconditions                            | Test Data                       | Test Steps                                                                      | Expected Result                                                                   |
| --------- | ----------------------- | ---------------------------------------- | ------------------------------- | ------------------------------------------------------------------------------- | --------------------------------------------------------------------------------- |
| TC-ST-001 | Thanh toán thành công   | Order ở PENDING_PAYMENT                  | ORD1001; PAY001; 1,500,000 VND  | 1. Mở ORD1001. 2. Giả lập Payment Success. 3. Kiểm tra trạng thái và giao dịch. | Order chuyển PAID; thanh toán được ghi nhận một lần                               |
| TC-ST-002 | Thanh toán thất bại     | Order ở PENDING_PAYMENT                  | ORD1002; Payment Failed         | 1. Mở ORD1002. 2. Giả lập Payment Failed. 3. Kiểm tra trạng thái.               | Order vẫn PENDING_PAYMENT; cho phép thử lại; không ghi nhận thanh toán thành công |
| TC-ST-003 | Hết hạn thanh toán      | Order ở PENDING_PAYMENT; chưa thanh toán | ORD1003; elapsed time = 30 phút | 1. Tạo đơn. 2. Giả lập thời gian đạt mốc 30 phút. 3. Chạy xử lý timeout.        | Order chuyển CANCELLED; không tạo yêu cầu hoàn tiền                               |
| TC-ST-004 | Hủy đơn chưa thanh toán | Order ở PENDING_PAYMENT                  | ORD1004; Cancel Order           | 1. Mở ORD1004. 2. Chọn Cancel Order. 3. Xác nhận hủy.                           | Order chuyển CANCELLED; không tạo yêu cầu hoàn tiền                               |
| TC-ST-005 | Bắt đầu xử lý đơn       | Order ở PAID                             | ORD1005; WH001                  | 1. Mở ORD1005. 2. Chọn Start Processing.                                        | Order chuyển PROCESSING                                                           |
| TC-ST-006 | Hủy đơn đã thanh toán   | Order ở PAID                             | ORD1006; Cancel Order           | 1. Mở ORD1006. 2. Chọn Cancel Order. 3. Xác nhận.                               | Order chuyển REFUND_PENDING; tạo yêu cầu hoàn tiền                                |
| TC-ST-007 | Hoàn tất đóng gói       | Order ở PROCESSING                       | ORD1007; WH001                  | 1. Mở ORD1007. 2. Chọn Finish Packing.                                          | Order chuyển READY_TO_SHIP                                                        |
| TC-ST-008 | Hủy đơn đang xử lý      | Order ở PROCESSING                       | ORD1008; Cancel Order           | 1. Mở ORD1008. 2. Chọn Cancel Order.                                            | Order chuyển REFUND_PENDING; tạo yêu cầu hoàn tiền                                |
| TC-ST-009 | Bàn giao vận chuyển     | Order ở READY_TO_SHIP                    | ORD1009; Carrier = GHN          | 1. Mở ORD1009. 2. Chọn Handover to Carrier.                                     | Order chuyển SHIPPED; ghi nhận bàn giao                                           |
| TC-ST-010 | Giao hàng thành công    | Order ở SHIPPED                          | ORD1010; Delivery Success       | 1. Mở ORD1010. 2. Giả lập Delivery Success.                                     | Order chuyển DELIVERED                                                            |
| TC-ST-011 | Hoàn tiền thành công    | Order ở REFUND_PENDING                   | ORD1011; REF001                 | 1. Mở ORD1011. 2. Giả lập Refund Success.                                       | Order chuyển REFUNDED; ghi nhận hoàn tiền                                         |
| TC-ST-012 | Hoàn tiền thất bại      | Order ở REFUND_PENDING                   | ORD1012; Refund Failed          | 1. Mở ORD1012. 2. Giả lập Refund Failed.                                        | Order vẫn REFUND_PENDING; ghi nhận thất bại; có thể thử lại                       |

Invalid Transition Test Cases:

| TC ID     | Description                        | Preconditions           | Test Data                    | Test Steps                                                                     | Expected Result                                                      |
| --------- | ---------------------------------- | ----------------------- | ---------------------------- | ------------------------------------------------------------------------------ | -------------------------------------------------------------------- |
| TC-ST-013 | Thanh toán lại đơn đã PAID         | Order ở PAID            | ORD1013; Payment Success     | 1. Gửi Payment Success lần nữa. 2. Kiểm tra response, trạng thái và giao dịch. | HTTP 409; trạng thái PAID giữ nguyên; không ghi nhận thêm thanh toán |
| TC-ST-014 | Thanh toán khi đơn đang PROCESSING | Order ở PROCESSING      | ORD1014; Payment Success     | 1. Gửi Payment Success. 2. Kiểm tra response và dữ liệu.                       | HTTP 409; giữ PROCESSING; không ghi nhận thêm thanh toán             |
| TC-ST-015 | Hủy đơn đã READY_TO_SHIP           | Order ở READY_TO_SHIP   | ORD1015; Cancel Order        | 1. Gửi Cancel Order. 2. Kiểm tra response.                                     | HTTP 409; giữ READY_TO_SHIP; không tạo refund                        |
| TC-ST-016 | Hủy đơn đã SHIPPED                 | Order ở SHIPPED         | ORD1016; Cancel Order        | 1. Gửi Cancel Order. 2. Kiểm tra response.                                     | HTTP 409; giữ SHIPPED; không tạo refund                              |
| TC-ST-017 | Hủy đơn đã DELIVERED               | Order ở DELIVERED       | ORD1017; Cancel Order        | 1. Gửi Cancel Order. 2. Kiểm tra response.                                     | HTTP 409; giữ DELIVERED                                              |
| TC-ST-018 | Thanh toán đơn đã CANCELLED        | Order ở CANCELLED       | ORD1018; Payment Success     | 1. Gửi Payment Success. 2. Kiểm tra response và dữ liệu.                       | HTTP 409; giữ CANCELLED; không ghi nhận thanh toán                   |
| TC-ST-019 | Hoàn tiền lại đơn đã REFUNDED      | Order ở REFUNDED        | ORD1019; Refund Success      | 1. Gửi Refund Success lần nữa. 2. Kiểm tra response và giao dịch.              | HTTP 409; giữ REFUNDED; không ghi nhận thêm hoàn tiền                |
| TC-ST-020 | Xử lý đơn chưa thanh toán          | Order ở PENDING_PAYMENT | ORD1020; Start Processing    | 1. Gửi Start Processing. 2. Kiểm tra response.                                 | HTTP 409; giữ PENDING_PAYMENT                                        |
| TC-ST-021 | Bàn giao đơn chưa xử lý            | Order ở PAID            | ORD1021; Handover to Carrier | 1. Gửi Handover to Carrier. 2. Kiểm tra response.                              | HTTP 409; giữ PAID; không ghi nhận bàn giao                          |
| TC-ST-022 | Hoàn tiền đơn đang vận chuyển      | Order ở SHIPPED         | ORD1022; Refund Success      | 1. Gửi Refund Success. 2. Kiểm tra response.                                   | HTTP 409; giữ SHIPPED; không ghi nhận hoàn tiền                      |

Các test case đơn lẻ phía trên chủ yếu kiểm tra một chuyển đổi tại một thời điểm. Để kiểm tra hành vi xuyên suốt, ta cần thêm các test cases kiểm tra chuỗi chuyển đổi:

| TC ID     | Description                                   | Preconditions               | Test Steps                                                                        | Expected Result                                                                  |
| --------- | --------------------------------------------- | --------------------------- | --------------------------------------------------------------------------------- | -------------------------------------------------------------------------------- |
| TC-ST-023 | Hoàn tất toàn bộ vòng đời đơn hàng            | Order mới ở PENDING_PAYMENT | Payment Success → Start Processing → Finish Packing → Handover → Delivery Success | Trạng thái lần lượt: PAID → PROCESSING → READY_TO_SHIP → SHIPPED → DELIVERED     |
| TC-ST-024 | Thanh toán thất bại rồi thanh toán thành công | Order ở PENDING_PAYMENT     | Payment Failed → Payment Success                                                  | Trạng thái: PENDING_PAYMENT → PAID; chỉ ghi nhận thanh toán thành công một lần   |
| TC-ST-025 | Hủy đơn đang xử lý và hoàn tiền               | Order ở PENDING_PAYMENT     | Payment Success → Start Processing → Cancel Order → Refund Success                | Trạng thái: PAID → PROCESSING → REFUND_PENDING → REFUNDED                        |
| TC-ST-026 | Hoàn tiền thất bại rồi thử lại thành công     | Order ở REFUND_PENDING      | Refund Failed → Refund Success                                                    | Trạng thái: REFUND_PENDING → REFUNDED; chỉ ghi nhận một lần hoàn tiền thành công |

Bốn test case này giúp kiểm tra những chuỗi nghiệp vụ quan trọng. Tuy nhiên, chúng **chưa bảo đảm 100% Transition Pair Coverage** vì chưa bao phủ toàn bộ 16 cặp đã liệt kê. Muốn đạt 100%, cần đối chiếu từng cặp với các chuỗi thực thi và bổ sung các chuỗi còn thiếu.

Phân tích các lỗi tiềm ẩn: Dưới đây là những lỗi thường gặp khi triển khai hệ thống quản lý trạng thái:

| Defect ID | Potential Defect                                                 | Hậu quả                                     |
| --------- | ---------------------------------------------------------------- | ------------------------------------------- |
| BUG-01    | Đơn đã PAID vẫn cho phép Payment Success lần nữa                 | Nguy cơ ghi nhận thanh toán trùng           |
| BUG-02    | Đơn SHIPPED vẫn cho phép Cancel Order                            | Hủy đơn khi hàng đã vận chuyển              |
| BUG-03    | Đơn PAID bị hủy trực tiếp sang CANCELLED                         | Bỏ qua quy trình hoàn tiền                  |
| BUG-04    | Refund Failed làm đơn chuyển REFUNDED                            | Hiển thị đã hoàn tiền dù giao dịch thất bại |
| BUG-05    | Payment Timeout vẫn hủy đơn đã PAID                              | Mất tính nhất quán trạng thái               |
| BUG-06    | Đơn DELIVERED vẫn có thể chuyển trạng thái                       | Vi phạm Terminal State                      |
| BUG-07    | Đơn PENDING_PAYMENT được chuyển thẳng sang SHIPPED               | Bỏ qua thanh toán và xử lý kho              |
| BUG-08    | Hai yêu cầu Cancel Order tạo hai refund requests                 | Nguy cơ hoàn tiền trùng                     |
| BUG-09    | Payment Success đến trễ sau khi đơn CANCELLED vẫn được chấp nhận | Đơn đã hủy nhưng phát sinh thanh toán       |
| BUG-10    | API trả 409 nhưng vẫn cập nhật dữ liệu                           | Trạng thái và phản hồi API không nhất quán  |

Trong thực tế, BUG-08 và BUG-09 đặc biệt đáng quan tâm vì chúng liên quan đến xử lý bất đồng bộ và các yêu cầu đến gần như đồng thời.

---

## Experience-based Techniques

### Error Guessing

**Error Guessing (Đoán lỗi)** là kỹ thuật thiết kế kiểm thử dựa trên kinh nghiệm, trong đó kiểm thử viên sử dụng kiến thức, trực giác và kinh nghiệm tích lũy của bản thân để **dự đoán các sai lầm (Errors)** mà lập trình viên có thể mắc phải, các **khiếm khuyết (Defects)** có thể tồn tại trong mã nguồn và các **sự cố (Failures)** có thể xảy ra khi vận hành, từ đó thiết kế các kịch bản kiểm thử nhằm phơi bày chúng.

1. **Nguồn tri thức làm cơ sở cho Error Guessing:**

- Hiểu biết về cách ứng dụng hoạt động trong quá khứ: Những khu vực chức năng thường xuyên phát sinh lỗi ở các phiên bản trước.
- Hiểu biết về các loại sai lầm lập trình viên thường mắc phải: Ví dụ như quên xử lý giá trị rỗng (Null/Empty), lỗi chia cho số `0`, lỗi tràn bộ nhớ, quên kiểm tra ký tự đặc biệt, lỗi múi giờ/năm nhuận, hoặc không xử lý tình huống người dùng bấm nút liên tục nhiều lần.
- Kinh nghiệm từ các hệ thống tương tự: Những lỗi kinh điển thường gặp trên các ứng dụng web, di động hoặc hệ thống thanh toán có kiến trúc tương đồng.

2. **Phương pháp tiếp cận có cấu trúc — Fault Attacks (Tấn công lỗi):** Để Error Guessing không chỉ dừng lại ở cảm tính rời rạc, ISTQB đề xuất kỹ thuật **Fault Attacks**: kiểm thử viên xây dựng sẵn một danh sách các lỗi, khiếm khuyết và sự cố tiềm ẩn (Fault/Error List) dựa trên kinh nghiệm, dữ liệu lỗi quá khứ và tri thức chung về phần mềm, sau đó thiết kế có hệ thống các bài kiểm thử để "tấn công" trực tiếp vào từng mục trong danh sách đó.

3. **Vai trò và giới hạn của Error Guessing:**

- Vai trò bổ trợ: Error Guessing rất hiệu quả trong việc tìm ra các lỗi tinh vi, các tình huống sử dụng bất thường mà các kỹ thuật có hệ thống (như Phân vùng tương đương, Phân tích giá trị biên) có thể bỏ sót.
- Giới hạn: Hiệu quả phụ thuộc rất lớn vào trình độ và kinh nghiệm của người kiểm thử; không thể đo lường độ bao phủ một cách khách quan như các kỹ thuật hộp đen/hộp trắng. Do đó, Error Guessing luôn được **dùng để bổ trợ, không dùng để thay thế hoàn toàn** các kỹ thuật kiểm thử có hệ thống.
:::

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
