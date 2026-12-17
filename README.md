# SOFTWARE TESTING

# Software Testing Fundamentals

## Basic Concepts of Software Testing

### Definition of Software Testing and the Importance of Testing

#### Quan niệm sai lầm về phạm vi của Kiểm thử phần mềm

Trong một dự án xây dựng ứng dụng đặt xe công nghệ, đội ngũ phát triển (Developer) đang trong giai đoạn viết tài liệu đặc tả yêu cầu (SRS) và thiết kế giao diện (UI/UX). Bạn là một Kiểm thử viên (Tester) mới gia nhập dự án. Quản lý dự án (PM) nói với bạn rằng: "Hiện tại lập trình viên chưa viết xong dòng code nào cả, bạn cứ nghỉ ngơi hoặc đọc tài liệu cho biết, tháng sau có bản dựng (Build) rồi mới bắt đầu công việc kiểm thử."

Yêu cầu:

1. Dựa trên định nghĩa toàn diện về Kiểm thử phần mềm, phát biểu của Quản lý dự án đang bỏ sót mảng hoạt động nào của kiểm thử?
2. Nếu bạn đồng ý với đề xuất của Quản lý dự án và chỉ bắt đầu làm việc khi đã có phần mềm chạy được, những rủi ro gì có thể xảy ra cho dự án? Hãy liệt kê ít nhất 3 hoạt động cụ thể bạn có thể thực hiện ngay tại thời điểm hiện tại để đóng góp vào chất lượng sản phẩm.

---

Theo định nghĩa chuẩn quốc tế (ISTQB Foundation Level), kiểm thử phần mềm không đơn thuần là việc "chạy thử phần mềm để tìm lỗi". Đó là một quy trình gồm nhiều hoạt động (lập kế hoạch, phân tích, thiết kế, thực thi, báo cáo) bao gồm cả kiểm thử tĩnh (Static Testing - xem xét tài liệu, mã nguồn mà không chạy chương trình) và kiểm thử động (Dynamic Testing - thực thi phần mềm trên môi trường máy tính), nhằm mục đích xác minh (Verification - làm đúng theo đặc tả kỹ thuật) và thẩm định (Validation - đáp ứng đúng nhu cầu thực tế của người dùng), đồng thời cung cấp thông tin về chất lượng sản phẩm cho các bên liên quan. Hơn nữa, theo nguyên lý kiểm thử số 3 (Early Testing - Kiểm thử sớm), các hoạt động kiểm thử nên được bắt đầu càng sớm càng tốt trong vòng đời phát triển phần mềm để tối ưu hóa thời gian và chi phí.

1. Phát biểu của Quản lý dự án (PM) đang đánh đồng kiểm thử phần mềm chỉ là Kiểm thử động (Dynamic Testing) — tức là việc thực thi mã nguồn trên máy tính để tìm lỗi — mà hoàn toàn bỏ sót mảng Kiểm thử tĩnh (Static Testing) cũng như các hoạt động chuẩn bị kiểm thử ở giai đoạn đầu của vòng đời phát triển phần mềm (SDLC).
2. Các rủi ro nếu bắt đầu muộn chờ đến khi có bản dựng (Build):
- Các lỗ hổng về mặt logic nghiệp vụ hoặc sự mâu thuẫn trong tài liệu đặc tả (SRS) không được phát hiện sớm, dẫn đến việc lập trình viên viết code sai ngay từ đầu.
- Chi phí sửa lỗi tăng cao gấp nhiều lần do phải sửa lại cả tài liệu, thiết kế lẫn mã nguồn.
- Trễ tiến độ dự án vì đội ngũ kiểm thử không có đủ thời gian tìm hiểu nghiệp vụ và chuẩn bị kịch bản kiểm thử trước khi nhận bản dựng.

3 hoạt động cụ thể Tester cần thực hiện ngay tại thời điểm hiện tại:

- Thực hiện Kiểm thử tĩnh (Review tài liệu): Đọc và phân tích tài liệu đặc tả yêu cầu (SRS) và bản thiết kế giao diện (UI/UX) để phát hiện các điểm mơ hồ, thiếu sót, mâu thuẫn hoặc không khả thi (ví dụ: quy trình đặt xe thiếu bước xử lý khi tài xế hủy chuyến giữa chừng).
- Lập kế hoạch kiểm thử (Test Planning): Phối hợp với PM để xác định phạm vi kiểm thử, ước lượng thời gian, nguồn lực, môi trường kiểm thử và các rủi ro tiềm ẩn của dự án.
- Phân tích và Thiết kế kiểm thử (Test Analysis & Design): Xác định các điều kiện kiểm thử (Test Conditions), viết trước các kịch bản kiểm thử (Test Cases) và chuẩn bị dữ liệu kiểm thử (Test Data) dựa trên tài liệu yêu cầu đã được phê duyệt.

#### Phân biệt Verification (Xác minh) và Validation (Thẩm định) trong định nghĩa kiểm thử

Một khách hàng đặt hàng công ty bạn xây dựng tính năng "Chuyển tiền nhanh" trên ứng dụng ngân hàng số.

- Tài liệu đặc tả yêu cầu (SRS) ghi rõ: "Người dùng nhập số tài khoản nhận, nhập số tiền, bấm Xác nhận. Hệ thống thực hiện trừ tiền tài khoản gửi và cộng tiền tài khoản nhận ngay lập tức."
- Lập trình viên đã lập trình chính xác 100% theo tài liệu SRS này: hệ thống chạy mượt mà, không phát sinh lỗi kỹ thuật, giao dịch hoàn tất trong 1 giây.
- Tuy nhiên, khi đưa sản phẩm cho khách hàng nghiệm thu, khách hàng từ chối nhận sản phẩm vì hệ thống không có bước nhập mã xác thực (OTP) hoặc sinh trắc học trước khi trừ tiền, gây mất an toàn tài chính nghiêm trọng cho người dùng cuối.

Yêu cầu:

1. Xét theo định nghĩa của Kiểm thử phần mềm, sản phẩm trên đã đạt tiêu chuẩn về mặt Verification hay Validation? Giải thích rõ lý do.
2. Qua tình huống này, bạn rút ra kết luận gì về vai trò của kiểm thử phần mềm đối với việc đảm bảo sự thành công của một sản phẩm?

---

1. Sản phẩm trên đã đạt tiêu chuẩn về mặt Verification (Xác minh), nhưng thất bại hoàn toàn về mặt Validation (Thẩm định). Định nghĩa kiểm thử phần mềm nhấn mạnh hai mục tiêu cốt lõi song hành:
- Verification (Xác minh - "Are we building the product right?"): Là quá trình đánh giá xem hệ thống có tuân thủ đúng các yêu cầu kỹ thuật và tài liệu đặc tả đã đề ra ở giai đoạn trước hay không. Trong tình huống này, lập trình viên đã làm đúng 100% những gì được viết trong tài liệu SRS, hệ thống không có lỗi kỹ thuật, do đó Verification đạt yêu cầu.
- Validation (Thẩm định - "Are we building the right product?"): Là quá trình đánh giá xem hệ thống thực tế có đáp ứng được nhu cầu, mong đợi và giải quyết được bài toán thực tiễn của người dùng cuối hay không. Một ứng dụng ngân hàng thiếu bước xác thực bảo mật (OTP/sinh trắc học) là không an toàn và không thể đưa vào sử dụng thực tế, do đó Validation thất bại.

2. Kiểm thử phần mềm không chỉ là công cụ kiểm tra sự tuân thủ máy móc theo văn bản, mà còn đóng vai trò như một bộ lọc chất lượng mang tính phản biện nghiệp vụ. Kiểm thử viên phải đứng ở góc độ của người dùng cuối và bối cảnh vận hành thực tế để đặt câu hỏi về tính hợp lý và an toàn của sản phẩm, ngay cả khi tài liệu đặc tả có sự thiếu sót. Một sản phẩm chỉ thực sự có chất lượng khi thỏa mãn đồng thời cả Verification và Validation.

#### Phân tích hệ quả kinh tế và danh tiếng từ lỗi phần mềm

Giả sử bạn đang làm việc cho một sàn thương mại điện tử lớn chuẩn bị bước vào chiến dịch siêu giảm giá lớn nhất năm. Nhóm phát triển vừa hoàn thiện tính năng "Áp dụng mã giảm giá tự động" vào sát giờ mở bán. Do áp lực tiến độ, nhóm quyết định bỏ qua giai đoạn kiểm thử tích hợp (Integration Testing) và kiểm thử hiệu năng (Performance Testing). Khi chiến dịch bắt đầu, hai sự cố xảy ra đồng thời:

- Sự cố A: Hệ thống cho phép người dùng áp dụng chồng chéo nhiều mã giảm giá 50% trên cùng một đơn hàng, dẫn đến giá trị đơn hàng về 0 đồng. Trong 30 phút đầu tiên, có 5.000 đơn hàng 0 đồng được đặt thành công.
- Sự cố B: Lượng truy cập tăng đột biến làm sập cổng thanh toán, khiến khách hàng bị trừ tiền trong tài khoản ngân hàng nhưng trạng thái đơn hàng trên sàn vẫn báo "Chưa thanh toán".

Yêu cầu: Hãy phân tích tầm quan trọng của kiểm thử phần mềm thông qua việc đánh giá 4 khía cạnh thiệt hại mà doanh nghiệp phải gánh chịu từ hai sự cố trên:
1. Thiệt hại trực tiếp về mặt tài chính.
2. Thiệt hại về uy tín thương hiệu và lòng tin của khách hàng.
3. Chi phí khắc phục sự cố (so sánh chi phí sửa lỗi lúc này với chi phí nếu phát hiện lỗi ở giai đoạn kiểm thử trước khi phát hành).
4. Rủi ro về mặt pháp lý và tuân thủ quy định (nếu có).

---

Trong kỹ thuật phần mềm, tầm quan trọng của kiểm thử được chứng minh qua việc ngăn ngừa các lỗi nghiêm trọng lọt ra môi trường vận hành thực tế (Production). Khi phần mềm được sử dụng trong các hoạt động kinh doanh cốt lõi, một khiếm khuyết nhỏ cũng có thể dẫn đến thiệt hại tài chính khổng lồ, sụp đổ uy tín thương hiệu, mất thị phần và vi phạm pháp luật. Đồng thời, theo mô hình kinh tế học trong kiểm thử, chi phí sửa lỗi tăng theo cấp số nhân qua từng giai đoạn của dự án (chi phí sửa lỗi sau khi phát hành có thể cao gấp 10 đến 100 lần so với khi phát hiện ở giai đoạn kiểm thử).

Phân tích 4 khía cạnh thiệt hại của doanh nghiệp:

1. Thiệt hại trực tiếp về mặt tài chính:
- Doanh nghiệp mất trắng doanh thu và chịu lỗ vốn trực tiếp trên 5.000 đơn hàng giá trị 0 đồng (nếu buộc phải giao hàng để giữ uy tín) hoặc tốn chi phí vận hành khổng lồ để rà soát và hủy đơn thủ công.
- Mất trắng cơ hội bán hàng (doanh thu kỳ vọng) trong suốt thời gian cổng thanh toán bị sập ngay tại khung giờ vàng của chiến dịch lớn nhất năm.
2. Thiệt hại về uy tín thương hiệu và lòng tin của khách hàng:
- Khách hàng bị trừ tiền ngân hàng nhưng đơn hàng báo chưa thanh toán sẽ rơi vào trạng thái hoang mang, bức xúc và mất niềm tin nghiêm trọng vào tính an toàn, minh bạch của sàn thương mại điện tử.
- Khách hàng rời bỏ nền tảng để chuyển sang đối thủ cạnh tranh, kéo theo làn sóng đánh giá tiêu cực trên mạng xã hội, làm giảm giá trị thương hiệu mà doanh nghiệp đã tốn nhiều ngân sách tiếp thị để xây dựng.
3. Chi phí khắc phục sự cố:
- Thay vì chỉ tốn một khoản chi phí nhỏ cho nhân sự kiểm thử chạy kiểm tra tích hợp và giả lập tải trước ngày mở bán, doanh nghiệp giờ đây phải huy động toàn bộ đội ngũ kỹ thuật trực chiến khẩn cấp (OT) để vá lỗi nóng (Hotfix) dưới áp lực cực lớn.
- Phát sinh thêm chi phí khổng lồ cho bộ phận Chăm sóc khách hàng (CSKH) để giải quyết hàng nghìn khiếu nại, đối soát giao dịch thủ công với các ngân hàng liên kết và hoàn tiền cho khách hàng.
4. Rủi ro về mặt pháp lý và tuân thủ quy định:
- Nếu doanh nghiệp tự ý hủy 5.000 đơn hàng 0 đồng đã xác nhận thành công với khách hàng, doanh nghiệp có thể bị khởi kiện hoặc bị cơ quan quản lý thị trường xử phạt vì vi phạm Luật Bảo vệ quyền lợi người tiêu dùng (hành vi đơn phương hủy bỏ giao dịch đã xác lập).
- Việc giữ tiền của khách hàng do lỗi cổng thanh toán nếu chậm trễ hoàn trả có thể vi phạm các quy định của Ngân hàng Nhà nước về trung gian thanh toán.

#### Ra quyết định dựa trên thông tin chất lượng (Đánh giá mức độ sẵn sàng phát hành)

Bạn là Tester duy nhất phụ trách kiểm thử một ứng dụng Quản lý đơn thuốc và nhắc lịch uống thuốc dành cho bệnh nhân cao tuổi. Trước ngày dự kiến phát hành (Release) 1 ngày, bạn tổng hợp được danh sách các lỗi (Bugs) còn tồn đọng như sau:

- Lỗi 1: Màu sắc của nút "Lưu thông tin" hơi lệch tông xanh so với bản thiết kế gốc của đội ngũ UI/UX.
- Lỗi 2: Khi người dùng thiết lập lịch uống thuốc vào lúc 12:00 trưa, hệ thống tự động lưu thành 12:00 đêm (00:00) do lỗi định dạng AM/PM.
- Lỗi 3: Phần giới thiệu "Về chúng tôi" bị sai lỗi chính tả ở một từ tiếng Việt.
- Lỗi 4: Ứng dụng bị văng (Crash) đột ngột khi người dùng cố gắng thêm từ loại thuốc thứ 5 trở đi vào danh sách quản lý hàng ngày.

Yêu cầu:

1. Dựa trên vai trò của kiểm thử là "cung cấp thông tin khách quan về mức độ chất lượng và rủi ro để hỗ trợ việc ra quyết định", bạn sẽ đưa ra khuyến nghị gì cho Quản lý dự án về việc Có nên phát hành sản phẩm vào ngày mai hay không?
2. Hãy phân loại mức độ nghiêm trọng của 4 lỗi trên và giải thích tại sao việc kiểm thử kỹ lưỡng lại mang tính chất đặc biệt quan trọng đối với các phần mềm thuộc lĩnh vực y tế/chăm sóc sức khỏe như ứng dụng này.

---

Theo định nghĩa của ISTQB, một trong những mục tiêu quan trọng của kiểm thử là cung cấp thông tin khách quan, chính xác về mức độ chất lượng hiện tại và các rủi ro còn tồn đọng của đối tượng kiểm thử, giúp các bên liên quan (Stakeholders/PM) đưa ra quyết định sáng suốt (ví dụ: quyết định có cho phép phát hành sản phẩm hay không). Kiểm thử viên không phải là người tự ý cấm phát hành, nhưng có trách nhiệm phân tích rõ hậu quả của các lỗi chưa được sửa để bảo vệ dự án khỏi thảm họa vận hành.

1. Khuyến nghị gửi Quản lý dự án: Khuyến nghị dứt khoát là KHÔNG NÊN PHÁT HÀNH (NO-GO) sản phẩm vào ngày mai. Cần trì hoãn ngày phát hành để đội ngũ phát triển khắc phục triệt để các lỗi nghiêm trọng và kiểm thử lại (Regression Testing).
2. Phân loại mức độ nghiêm trọng (Severity) và giải thích tầm quan trọng trong lĩnh vực y tế:
- Phân loại mức độ nghiêm trọng của 4 lỗi:
  - Lỗi 2 (Sai định dạng giờ 12:00 trưa thành 00:00 đêm): Mức độ Nghiêm trọng cao nhất (Critical/Blocker). Lỗi làm sai lệch hoàn toàn chức năng cốt lõi của ứng dụng.
  - Lỗi 4 (Ứng dụng bị Crash khi thêm từ loại thuốc thứ 5): Mức độ Nghiêm trọng (Major/High). Người cao tuổi thường mắc nhiều bệnh nền và phải uống trên 5 loại thuốc mỗi ngày; lỗi này khiến ứng dụng sụp đổ hoàn toàn và không thể sử dụng được với nhóm đối tượng mục tiêu.
  - Lỗi 1 (Lệch tông màu nút bấm) & Lỗi 3 (Sai chính tả ở trang Giới thiệu): Mức độ Nhỏ/Thẩm mỹ (Minor/Trivial). Không làm gián đoạn chức năng chính và không gây rủi ro vận hành ngay lập tức (có thể chấp nhận phát hành nếu không còn lỗi nào khác, sau đó cập nhật ở phiên bản vá lỗi tiếp theo).
- Tầm quan trọng đặc biệt trong lĩnh vực y tế/chăm sóc sức khỏe: Trong các hệ thống phần mềm y tế (Safety-critical systems), lỗi phần mềm không chỉ dừng lại ở thiệt hại tiền bạc mà ảnh hưởng trực tiếp đến sức khỏe và tính mạng con người. Cụ thể, Lỗi 2 khiến bệnh nhân cao tuổi uống thuốc sai thời điểm (uống thuốc ban ngày vào nửa đêm, hoặc bỏ lỡ liều thuốc buổi trưa), có thể dẫn đến ngộ độc thuốc, sốc phản vệ, tụt huyết áp hoặc biến chứng nguy hiểm đến tính mạng. Do đó, tiêu chuẩn chất lượng và sự nghiêm ngặt của kiểm thử trong lĩnh vực y tế luôn phải được đặt ở mức cao nhất.

#### Vai trò của đội ngũ Kiểm thử viên (Tester) độc lập

Nhiều lập trình viên có quan điểm rằng: "Nếu tôi viết code cẩn thận và tự kiểm tra (Unit Test) kỹ lưỡng thì không cần đến đội ngũ Kiểm thử viên (Tester) độc lập nữa." Hãy viết một đoạn lập luận ngắn gọn, thuyết phục (khoảng 150 - 200 từ) để phản biện lại quan điểm này.

---

Lập luận phản biện dựa trên Tâm lý học trong kiểm thử (Psychology of Testing) và tính chất Kiểm thử độc lập (Independence of Testing) trong Chương 1 của giáo trình ISTQB. Con người có xu hướng mắc phải thiên kiến xác nhận (Confirmation Bias) — tức là khó có thể tự nhìn ra sai sót trong chính sản phẩm do mình tạo ra. Ngoài ra, tư duy của lập trình viên là tư duy xây dựng (tập trung vào việc làm cho code chạy được), trong khi tư duy của kiểm thử viên là tư duy phản biện (tập trung vào việc tìm ra các kịch bản ngoại lệ làm hệ thống sụp đổ).

Việc lập trình viên cẩn thận và thực hiện Unit Test kỹ lưỡng là điều vô cùng đáng quý, giúp đảm bảo chất lượng mã nguồn ngay từ cấp độ thành phần. Tuy nhiên, điều đó không thể thay thế hoàn toàn vai trò của đội ngũ Kiểm thử viên (Tester) độc lập. Về mặt tâm lý học, con người luôn tồn tại "thiên kiến xác nhận" — khi tự kiểm tra mã nguồn của chính mình, lập trình viên thường có xu hướng kiểm thử theo đúng những luồng logic mà họ đã lập trình, dẫn đến việc vô tình bỏ qua các trường hợp ngoại lệ hoặc các lỗ hổng phát sinh từ sự hiểu sai yêu cầu nghiệp vụ ban đầu. Hơn nữa, Unit Test chỉ kiểm tra từng hàm hoặc từng mô-đun riêng lẻ một cách cô lập, trong khi phần lớn các lỗi nghiêm trọng lại xuất hiện khi các mô-đun tích hợp với nhau hoặc dưới góc nhìn trải nghiệm tổng thể của người dùng cuối. Sự tham gia của Kiểm thử viên độc lập với góc nhìn khách quan, tư duy phản biện và không bị chi phối bởi giả định của người viết code chính là chốt chặn an toàn cần thiết để đảm bảo sản phẩm thực sự hoàn thiện trước khi đến tay khách hàng.

### Error, Defect (Bug), and Failure

#### Phân tách chuỗi nhân quả từ tình huống thực tế

Bối cảnh 1 (Lĩnh vực Thương mại điện tử): Trong quá trình lập trình chức năng tính phí vận chuyển cho một ứng dụng giao hàng, lập trình viên A làm việc liên tục đến 2 giờ sáng nên bị mất tập trung. Theo tài liệu đặc tả yêu cầu: "Miễn phí vận chuyển cho các đơn hàng có tổng giá trị từ 500.000 VNĐ trở lên (tức là $\ge 500.000$)". Tuy nhiên, lập trình viên A đã gõ nhầm toán tử so sánh trong câu lệnh điều kiện thành `if (orderTotal > 500000)` thay vì `if (orderTotal >= 500000)`. Một tuần sau, khách hàng B đặt một đơn hàng có giá trị đúng bằng 500.000 VNĐ. Khi chuyển sang bước thanh toán, màn hình hiển thị phí vận chuyển là 30.000 VNĐ thay vì 0 VNĐ như chính sách đã công bố.

Bối cảnh 2 (Lĩnh vực Ngân hàng/Tài chính): Khi viết tài liệu đặc tả yêu cầu (SRS) cho tính năng gửi tiết kiệm trực tuyến, Chuyên viên phân tích nghiệp vụ (BA) hiểu nhầm quy định của Ngân hàng Nhà nước nên đã viết rằng: "Lãi suất tiền gửi kỳ hạn 1 tháng là 45%/năm" (thay vì con số thực tế là 4.5%/năm). Lập trình viên đọc tài liệu SRS và viết công thức tính lãi suất chính xác theo con số 45% trong tài liệu. Khi ứng dụng được đưa lên môi trường kiểm thử (Staging), Kiểm thử viên thực hiện giao dịch gửi 100 triệu đồng kỳ hạn 1 tháng và thấy hệ thống tính tiền lãi lên tới 3.750.000 VNĐ/tháng.

Yêu cầu: Với mỗi bối cảnh trên, bạn hãy xác định và chỉ rõ đâu là Error, đâu là Defect (Bug) và đâu là Failure.

---

::: info INFO
Error/Mistake (Sai sót của con người): Là hành động sai lầm của con người (lập trình viên, chuyên viên phân tích nghiệp vụ BA, người thiết kế...) tạo ra một kết quả không chính xác. Nguyên nhân có thể do thiếu kinh nghiệm, áp lực tiến độ, mệt mỏi, giao tiếp hiểu lầm hoặc kiến thức nghiệp vụ chưa vững.

Defect/Bug/Fault (Khiếm khuyết trong sản phẩm): Là hệ quả trực tiếp từ Error của con người, tồn tại dưới dạng một đoạn mã nguồn sai, một cấu hình sai hoặc một dòng mô tả sai nằm bên trong các sản phẩm công việc (tài liệu đặc tả SRS, bản thiết kế, mã nguồn...). Khi phần mềm chưa chạy, Defect nằm im ở trạng thái tĩnh.

Failure (Sự cố vận hành): Là biểu hiện sai lệch của phần mềm so với kết quả mong đợi khi chương trình được thực thi (chạy) và kích hoạt trúng vào vị trí có chứa Defect. (Lưu ý: Không phải mọi Defect đều dẫn đến Failure, và một Failure cũng có thể xuất phát từ yếu tố môi trường như bức xạ, từ trường, hỏng phần cứng chứ không nhất thiết do Defect trong code).
:::

Bối cảnh 1 (Lĩnh vực Thương mại điện tử):

- Error (Sai sót của con người): Hành động mất tập trung do làm việc khuya của lập trình viên A dẫn đến việc nhầm lẫn giữa khái niệm "từ 500.000 VNĐ trở lên" ($\ge$) với "lớn hơn 500.000 VNĐ" ($>$) trong quá trình viết mã nguồn.
- Defect/Bug (Khiếm khuyết trong sản phẩm): Dòng mã nguồn sai lệch nằm trong tệp xử lý tính phí vận chuyển: `if (orderTotal > 500000)`. Khi phần mềm chưa được chạy, dòng mã này tồn tại ở trạng thái tĩnh như một lỗi tiềm ẩn bên trong mã nguồn
- Failure (Sự cố vận hành): Hiện tượng thực tế xảy ra khi khách hàng B chạy ứng dụng, đặt đơn hàng đúng bằng 500.000 VNĐ và màn hình thanh toán hiển thị sai phí vận chuyển là 30.000 VNĐ thay vì kết quả mong đợi là 0 VNĐ.

Đây là chuỗi nhân quả kinh điển nhất trong kỹ thuật phần mềm: Error $\rightarrow$ Defect $\rightarrow$ Failure. Lưu ý rằng khi khách hàng khác đặt đơn hàng 600.000 VNĐ hoặc 200.000 VNĐ, phần mềm vẫn hiển thị đúng phí vận chuyển mặc dù Defect vẫn nằm trong mã nguồn. Failure chỉ xuất hiện khi dữ liệu đầu vào (giá trị biên 500.000 VNĐ) kích hoạt đúng vào điều kiện bị sai lệch.

Bối cảnh 2 (Lĩnh vực Ngân hàng/Tài chính):

- Error (Sai sót của con người): Sự hiểu nhầm quy định nghiệp vụ của Chuyên viên phân tích nghiệp vụ (BA) khi đọc thông tin lãi suất (nhầm lẫn giữa 4.5% và 45%). (Lưu ý: Trong tình huống này, lập trình viên KHÔNG mắc Error vì họ đã làm đúng theo tài liệu được giao).
- Defect/Bug (Khiếm khuyết trong sản phẩm):
  - Defect gốc (tại giai đoạn phân tích): Dòng mô tả sai "Lãi suất tiền gửi kỳ hạn 1 tháng là 45%/năm" nằm trong tài liệu đặc tả yêu cầu (SRS).
  - Defect kế thừa (tại giai đoạn lập trình): Công thức tính lãi suất interest = principal * 0.45 / 12 nằm trong mã nguồn của lập trình viên (được tạo ra do sao chép sai sót từ tài liệu SRS).
- Failure (Sự cố vận hành): Khi kiểm thử viên thực thi giao dịch gửi 100 triệu đồng trên môi trường Staging, hệ thống hiển thị số tiền lãi sai lệch là 3.750.000 VNĐ (thay vì kết quả đúng theo nghiệp vụ ngân hàng là 375.000 VNĐ).

Defect không chỉ tồn tại trong mã nguồn (Code), mà tồn tại trong mọi sản phẩm công việc (Work Products) của quy trình phát triển phần mềm — bao gồm tài liệu đặc tả yêu cầu (SRS), tài liệu thiết kế (Design), kịch bản kiểm thử (Test Cases) và hướng dẫn sử dụng. Việc thực hiện Kiểm thử tĩnh (Static Testing - rà soát tài liệu SRS) ngay từ đầu sẽ giúp phát hiện Defect này trước khi nó lây lan sang mã nguồn.

#### Truy vết ngược từ hiện tượng

Bối cảnh: Trong quá trình kiểm thử ứng dụng đặt vé máy bay, bạn phát hiện một hiện tượng bất thường trên giao diện: Khi người dùng chọn ngày đi là 20/11/2026 và bấm nút "Tìm chuyến bay", hệ thống hiển thị thông báo lỗi màu đỏ: "Ngày khởi hành không hợp lệ, vui lòng chọn ngày trong tương lai", mặc dù ngày hiện tại của hệ thống mới là 10/11/2026.

Yêu cầu: Hiện tượng thông báo lỗi sai trên màn hình thuộc khái niệm nào trong ba khái niệm (Error, Defect, Failure)? Hãy đóng vai trò là người phân tích kỹ thuật, giả định và liệt kê ít nhất 2 chuỗi nguyên nhân (Error $\rightarrow$ Defect) khác nhau có thể đã dẫn đến hiện tượng trên (ví dụ: một chuỗi bắt nguồn từ lỗi của Lập trình viên viết code, và một chuỗi bắt nguồn từ lỗi của Quản trị viên hệ thống hoặc BA).

---

Hiện tượng màn hình hiển thị thông báo lỗi màu đỏ "Ngày khởi hành không hợp lệ, vui lòng chọn ngày trong tương lai" khi người dùng nhập ngày hợp lệ (20/11/2026 so với ngày hiện tại 10/11/2026) chính là một Failure (Sự cố vận hành). Đây là hành vi sai lệch quan sát được bên ngoài khi phần mềm đang được thực thi.

Truy vết 2 chuỗi nguyên nhân (Error $\rightarrow$ Defect) có thể dẫn đến Failure trên:

1. Chuỗi nguyên nhân 1 (Xuất phát từ Lập trình viên - Lỗi logic mã nguồn):
- Error: Lập trình viên viết nhầm chiều của toán tử so sánh ngày tháng hoặc nhầm lẫn định dạng ngày/tháng (so sánh chuỗi ký tự theo chuẩn Mỹ MM/DD/YYYY thay vì chuẩn Việt Nam DD/MM/YYYY).
- Defect: Trong hàm kiểm tra tính hợp lệ của ngày (Validation function), tồn tại đoạn mã sai: `if (departureDate > currentDate) { showError(); }` (nhầm dấu nhỏ hơn thành dấu lớn hơn).
- Failure: Khi hệ thống chạy, ngày 20/11/2026 lớn hơn 10/11/2026 nên điều kiện sai bị kích hoạt và hiển thị thông báo lỗi.

2. Chuỗi nguyên nhân 2 (Xuất phát từ Quản trị viên hệ thống - Lỗi cấu hình môi trường):
- Error: Quản trị viên hệ thống (System Admin) thiết lập sai đồng hồ thời gian hoặc múi giờ trên máy chủ (Server) của môi trường kiểm thử/vận hành (ví dụ: chỉnh nhầm năm của máy chủ thành năm 2027).
- Defect: Tham số cấu hình thời gian hệ thống (System Clock) trên máy chủ bị lưu sai giá trị là 10/11/2027. (Trong trường hợp này, mã nguồn của lập trình viên hoàn toàn chính xác).
- Failure: Khi ứng dụng chạy, nó lấy ngày 20/11/2026 của người dùng so sánh với ngày 10/11/2027 của máy chủ, thấy nhỏ hơn nên báo lỗi ngày trong quá khứ.

#### Phân tích các tình huống biên và ngoại lệ đặc biệt

1. Tình huống 1: Một lập trình viên viết một hàm xử lý ngoại lệ (Exception Handling) để dự phòng trường hợp máy chủ cơ sở dữ liệu bị ngắt kết nối đột ngột. Trong hàm này, lập trình viên đã viết sai cú pháp câu lệnh ghi nhật ký lỗi (Log), khiến chương trình sẽ bị sập (Crash) nếu hàm này được gọi. Tuy nhiên, suốt 3 năm vận hành, máy chủ cơ sở dữ liệu hoạt động hoàn hảo và chưa bao giờ bị ngắt kết nối nên hàm này chưa từng được thực thi lần nào. Trong phần mềm này có tồn tại Defect không? Có xảy ra Failure nào liên quan đến đoạn code trên không? Giải thích tại sao.
2. Tình huống 2: Một ứng dụng dự báo thời tiết hoạt động hoàn toàn chính xác trên mọi thiết bị. Mã nguồn không có bất kỳ khiếm khuyết nào, tài liệu đặc tả cũng hoàn toàn chuẩn xác. Tuy nhiên, vào lúc 14:00 chiều, một sự cố đứt cáp quang biển kết hợp với mất điện tại trung tâm dữ liệu khiến ứng dụng trên điện thoại người dùng xoay vòng liên tục và báo "Không thể tải dữ liệu thời tiết". Hiện tượng ứng dụng không tải được dữ liệu trên màn hình người dùng có được coi là một Failure hay không? Nó có bắt nguồn từ một Defect trong phần mềm hay không?
3. Tình huống 3: Trong quá trình tự kiểm thử cục bộ (Unit Test) trên máy cá nhân trước khi nộp code lên hệ thống chung, lập trình viên phát hiện mình viết sai công thức tính thuế VAT (viết nhầm 8% thành 10%). Lập trình viên lập tức sửa lại thành 8% trước khi đóng gói sản phẩm bàn giao cho đội ngũ Kiểm thử (Tester). Sai sót viết nhầm 8% thành 10% lúc đầu của lập trình viên được gọi là gì? Việc lập trình viên tự sửa ngay tại chỗ có ý nghĩa như thế nào đối với chi phí chất lượng phần mềm?

---

1. Trong phần mềm này CÓ tồn tại Defect, nhưng CHƯA từng xảy ra Failure liên quan đến đoạn code đó. Câu lệnh ghi nhật ký lỗi bị sai cú pháp là một Defect có thật đang nằm trong mã nguồn (do Error của lập trình viên khi gõ phím). Tuy nhiên Failure chỉ xảy ra khi phần mềm được thực thi và luồng chạy đi qua đúng vị trí chứa Defect. Vì điều kiện kích hoạt hàm xử lý ngoại lệ (máy chủ cơ sở dữ liệu ngắt kết nối) chưa bao giờ xảy ra trong 3 năm, đoạn mã lỗi chưa từng được CPU thực thi nên chưa biểu hiện thành Failure. Đây cũng là cơ sở cho Nguyên lý kiểm thử số 7 (Absence-of-errors fallacy - Ngụy biện về việc không có lỗi): Việc phần mềm chạy mượt mà và không biểu hiện lỗi trong quá trình vận hành không đồng nghĩa với việc mã nguồn bên trong nó sạch bóng hoàn toàn các khiếm khuyết.
2. Hiện tượng ứng dụng không tải được dữ liệu trên màn hình người dùng ĐƯỢC COI là một Failure (dưới góc nhìn trải nghiệm dịch vụ của người dùng cuối), nhưng nó KHÔNG bắt nguồn từ một Defect trong mã nguồn hay tài liệu của phần mềm đó. Không phải mọi Failure đều do Defect trong phần mềm gây ra. Các yếu tố tác động từ môi trường bên ngoài — chẳng hạn như sự cố hạ tầng mạng (đứt cáp quang), mất điện trung tâm dữ liệu, hỏng hóc phần cứng vật lý, bức xạ điện từ hoặc lỗi từ hệ thống bên thứ ba — cũng có thể làm phần mềm ngừng hoạt động hoặc trả về kết quả sai lệch so với mong đợi của người dùng, tạo ra một Failure về mặt vận hành.
3. Sai sót viết nhầm 8% thành 10% lúc đầu của lập trình viên vẫn được gọi là một Error (và đoạn mã sai lúc chưa sửa là một Defect tồn tại tạm thời trong quá trình phát triển). Việc lập trình viên tự phát hiện và sửa lỗi ngay trong giai đoạn viết code/kiểm thử đơn vị (Unit Test) có ý nghĩa cực kỳ lớn trong việc tối ưu hóa chi phí phát triển phần mềm. Theo quy luật kinh tế học trong kiểm thử (tương ứng với nguyên lý Early Testing - Kiểm thử sớm), chi phí để sửa một lỗi ngay tại thời điểm lập trình viên vừa gõ xong code gần như bằng 0 (chỉ mất vài giây sửa lại số 10 thành số 8). Nếu lỗi này lọt qua giai đoạn kiểm thử tích hợp, kiểm thử hệ thống và đến tay khách hàng mới phát hiện ra, chi phí để lập báo cáo lỗi, họp phân tích, sửa code, kiểm thử lại toàn bộ hệ thống (Regression Testing), phát hành bản vá và bồi thường chênh lệch thuế cho khách hàng sẽ tăng lên gấp hàng chục, thậm chí hàng trăm lần.

#### Điền khuyết thuật ngữ vào báo cáo chất lượng

Bạn hãy chọn một trong các từ khóa: [Error], [Defect], [Failure] để điền vào các chỗ trống (1) đến (6) trong đoạn văn bản mô tả quy trình phát sinh lỗi dưới đây sao cho chính xác nhất về mặt học thuật:

"Trong một dự án phần mềm, áp lực về mặt thời gian thường khiến đội ngũ phát triển dễ mắc phải các (1) trong quá trình suy nghĩ và thao tác. Khi một lập trình viên hoặc chuyên viên phân tích nghiệp vụ mắc (2), họ sẽ vô tình tạo ra một hoặc nhiều (3) nằm ẩn bên trong mã nguồn hoặc tài liệu đặc tả. Những (4) này có thể nằm im lìm trong suốt một thời gian dài mà không ai hay biết. Chỉ đến khi phần mềm được thực thi và người dùng vô tình kích hoạt đúng vào luồng xử lý chứa (5) đó, hệ thống mới biểu hiện ra hành vi sai lệch so với mong đợi — lúc này, một (6) đã chính thức xảy ra."

---

Thứ tự các thuật ngữ chính xác cần điền vào đoạn văn là:

1. Error (hoặc Errors)
2. Error
3. Defect (hoặc Defects)
4. Defect (hoặc Defects)
5. Defect
6. Failure

::: info INFO
Con người làm ra $\rightarrow$ Error (Mistake).

Tài liệu/Mã nguồn chứa $\rightarrow$ Defect (Bug/Fault).

Phần mềm khi chạy bộc lộ ra $\rightarrow$ Failure.
:::

### Quality Assurance and Quality Control

#### Phân loại hoạt động thực tế trong doanh nghiệp phần mềm

Trong một công ty phát triển phần mềm quy mô lớn, bộ phận chất lượng và kỹ thuật đang triển khai đồng thời 8 hoạt động sau đây trong quý này:

1. Xây dựng và ban hành bộ quy chuẩn viết mã nguồn (Coding Conventions) và quy trình rà soát mã nguồn (Code Review Process) bắt buộc cho toàn bộ lập trình viên.
2. Viết các kịch bản kiểm thử (Test Cases) và thực thi kiểm thử chức năng thanh toán trên môi trường Staging để tìm lỗi.
3. Tổ chức cuộc họp phân tích nguyên nhân gốc rễ (Root Cause Analysis - RCA) sau một sự cố nghiêm trọng trên môi trường thực tế, từ đó cập nhật thêm bước kiểm tra bảo mật vào quy trình phát triển chuẩn của công ty.
4. Thực hiện đánh giá nội bộ (Internal Audit) định kỳ để kiểm tra xem các nhóm dự án có đang tuân thủ đúng quy trình phát triển phần mềm theo chuẩn ISO 9001 hay không.
5. Rà soát tài liệu đặc tả yêu cầu (SRS) của một tính năng mới để phát hiện các điểm mâu thuẫn nghiệp vụ trước khi lập trình viên bắt đầu viết code.
6. Sử dụng công cụ tự động hóa (Selenium/Playwright) để chạy bộ kiểm thử hồi quy (Regression Test Suite) trước mỗi lần phát hành phiên bản mới.
7. Thiết lập hệ thống đo lường các chỉ số chất lượng dự án (Quality Metrics) và tổ chức đào tạo nâng cao năng lực quy trình cho các Quản lý dự án (PM) và Trưởng nhóm kỹ thuật.
8. Kiểm tra đối chiếu giao diện thực tế của ứng dụng sau khi lập trình xong với bản thiết kế gốc (Figma) của đội ngũ UI/UX để ghi nhận các sai lệch hiển thị.

Yêu cầu: Hãy phân loại 8 hoạt động trên vào đúng nhóm tương ứng (QA, QC, hoặc Testing) và giải thích ngắn gọn cơ sở phân loại cho từng hoạt động dựa trên tính chất (tập trung vào quy trình hay sản phẩm; phòng ngừa hay phát hiện).

---

::: info INFO
Mối quan hệ giữa các khái niệm này mang tính chất bao hàm từ rộng đến hẹp: Quality Management $\supset$ QA $\supset$ QC $\supset$ Testing.

- QA (Đảm bảo chất lượng): Hướng tới quy trình (Process-oriented), mang tính phòng ngừa (Preventive), nhằm tạo ra niềm tin rằng sản phẩm sẽ đạt chất lượng thông qua việc tuân thủ quy trình chuẩn.
- QC (Kiểm soát chất lượng): Hướng tới sản phẩm (Product-oriented), mang tính phát hiện và khắc phục (Detective / Corrective), bao gồm các hoạt động kiểm tra, đánh giá sản phẩm công việc (work products) để tìm khiếm khuyết.
- Testing (Kiểm thử phần mềm): Là một hoạt động kỹ thuật cốt lõi nằm bên trong QC, bao gồm cả kiểm thử tĩnh (rà soát tài liệu/mã nguồn) và kiểm thử động (chạy phần mềm) để phát hiện lỗi và đánh giá chất lượng sản phẩm.
:::

Bảng tổng hợp và giải thích chi tiết 8 hoạt động:

| STT | Hoạt động thực tế | Phân loại | Cơ sở phân tích lý thuyết |
| --- | --- | --- | --- |
| **1** | Xây dựng bộ quy chuẩn viết code (Coding Conventions) và quy trình Code Review bắt buộc. | **QA** | Tập trung thiết lập **quy trình và tiêu chuẩn làm việc** cho lập trình viên nhằm **phòng ngừa** lỗi phát sinh ngay từ giai đoạn viết mã. |
| **2** | Viết Test Cases và thực thi kiểm thử chức năng thanh toán trên môi trường Staging. | **Testing** *(thuộc QC)* | Đây là hoạt động **Kiểm thử động (Dynamic Testing)** tác động trực tiếp lên **sản phẩm** phần mềm để **phát hiện** khiếm khuyết trước khi phát hành. |
| **3** | Họp phân tích nguyên nhân gốc rễ (RCA) sau sự cố và cập nhật thêm bước kiểm tra bảo mật vào quy trình chung. | **QA** | Mục tiêu cuối cùng của RCA không phải là sửa một lỗi đơn lẻ, mà là **cải tiến quy trình (Process Improvement)** để **ngăn ngừa** sự cố tương tự lặp lại trong tương lai. |
| **4** | Đánh giá nội bộ (Internal Audit) xem các dự án có tuân thủ quy trình chuẩn ISO 9001 hay không. | **QA** | Hoạt động giám sát sự tuân thủ **quy trình** ở cấp độ tổ chức, đảm bảo mọi dự án đều vận hành đúng hệ thống quản lý chất lượng đã ban hành. |
| **5** | Rà soát tài liệu đặc tả yêu cầu (SRS) để tìm điểm mâu thuẫn trước khi lập trình viên viết code. | **Testing** *(thuộc QC)* | Đây là hoạt động **Kiểm thử tĩnh (Static Testing)** đánh giá trực tiếp một **sản phẩm công việc (tài liệu SRS)** để **phát hiện** lỗi sớm (Defects) trước khi chúng lây lan sang mã nguồn. |
| **6** | Chạy bộ kiểm thử hồi quy tự động (Regression Test Suite) trước mỗi lần phát hành. | **Testing** *(thuộc QC)* | Hành động thực thi phần mềm trên môi trường máy tính nhằm **xác minh** sản phẩm không phát sinh lỗi mới sau khi thay đổi mã nguồn. |
| **7** | Thiết lập hệ thống đo lường chỉ số chất lượng (Quality Metrics) và đào tạo quy trình cho PM/Tech Lead. | **QA** | Tập trung nâng cao năng lực hệ thống, chuẩn hóa phương pháp quản lý và thiết lập thước đo **quy trình** cho toàn bộ tổ chức. |
| **8** | Đối chiếu giao diện thực tế sau khi lập trình với bản thiết kế Figma để ghi nhận sai lệch hiển thị. | **Testing** *(thuộc QC)* | Hoạt động kiểm tra **sản phẩm** đầu ra so với tiêu chuẩn thiết kế ban đầu nhằm **phát hiện** các sai lệch (Defects) về mặt giao diện. |

#### Phân tích tình huống khủng hoảng chất lượng tại dự án

Bối cảnh: Công ty công nghệ X chuyên gia công phần mềm cho thị trường nước ngoài. Trong 6 tháng gần đây, một dự án lớn của công ty liên tục rơi vào tình trạng báo động:

- Dự án có đội ngũ 10 Kiểm thử viên (Testers) làm việc rất chăm chỉ, mỗi tuần phát hiện và báo cáo hàng trăm lỗi (Bugs).
- Tuy nhiên, số lượng lỗi lặp đi lặp lại không hề giảm. Lập trình viên thường xuyên hiểu sai yêu cầu từ khách hàng do tài liệu đặc tả không có mẫu chuẩn, mỗi người viết một kiểu.
- Khi lập trình viên sửa một lỗi cũ, họ lại vô tình làm hỏng các tính năng khác vì không có quy trình kiểm soát phiên bản mã nguồn (Git Flow) chặt chẽ và không có quy định bắt buộc về việc tự kiểm thử đơn vị (Unit Test) trước khi bàn giao.
- Giám đốc công ty cho rằng: "Chất lượng dự án kém là do đội ngũ Tester chưa đủ giỏi, cần tuyển thêm 5 Tester nữa để bắt hết lỗi."

Yêu cầu:

1. Dựa trên kiến thức phân biệt QA và QC / Testing, bạn hãy đánh giá nhận định của Giám đốc công ty X là đúng hay sai? Tại sao?
2. Dự án trên đang thiếu hụt trầm trọng mảng hoạt động nào? Nếu chỉ tuyển thêm Tester (tăng cường Testing/QC) mà không cải thiện mảng còn thiếu, hậu quả gì sẽ tiếp tục xảy ra?
3. Hãy đề xuất ít nhất 3 giải pháp mang tính chất QA cụ thể để giải quyết tận gốc tình trạng khủng hoảng chất lượng của dự án này.

---

1. Nhận định của Giám đốc công ty X là SAI về mặt bản chất quản lý chất lượng. Giám đốc đang mắc phải sai lầm phổ biến là đồng nhất chất lượng phần mềm với hoạt động Testing/QC (cho rằng chất lượng do Tester tạo ra bằng cách bắt lỗi). Theo nguyên lý của kỹ thuật phần mềm hiện đại, chất lượng phải được xây dựng vào bên trong sản phẩm ngay từ đầu thông qua quy trình chuẩn (QA), chứ không thể chỉ dựa vào việc kiểm tra ở khâu cuối cùng. Đội ngũ 10 Tester đã làm tốt nhiệm vụ phát hiện lỗi, nhưng họ chỉ đang giải quyết phần ngọn (phát hiện Defect sau khi đã xảy ra) chứ không thể ngăn cản lập trình viên và BA tiếp tục tạo ra lỗi mới ở phần gốc.
2. Dự án đang thiếu hụt hoàn toàn hệ thống Quality Assurance (QA - Đảm bảo chất lượng). Biểu hiện rõ nét qua việc thiếu quy chuẩn viết tài liệu yêu cầu, thiếu quy trình quản lý mã nguồn (Git Flow) và thiếu quy định kiểm soát chất lượng mã nguồn đầu vào (Unit Test). Hậu quả nếu chỉ tuyển thêm 5 Tester:
- Tăng chi phí chất lượng (Cost of Quality) một cách lãng phí: Công ty tốn thêm ngân sách trả lương cho 15 Tester nhưng số lượng lỗi phát sinh mới mỗi tuần vẫn không giảm.
- Tạo ra nút thắt cổ chai và xung đột nội bộ: Số lượng báo cáo lỗi tăng vọt khiến lập trình viên quá tải trong việc sửa lỗi (Bug Fixing), làm chậm tiến độ phát triển tính năng mới và gây căng thẳng giữa đội ngũ phát triển và đội ngũ kiểm thử.
- Suy giảm chất lượng sản phẩm tổng thể: Do thiếu kiểm soát phiên bản và thiếu Unit Test, việc sửa lỗi cũ liên tục đẻ ra lỗi mới (hiệu ứng hồi quy dây chuyền), khiến phần mềm ngày càng mất ổn định dù có bao nhiêu Tester tham gia kiểm tra.
3. Đề xuất 3 giải pháp mang tính chất QA để giải quyết tận gốc vấn đề:
- Chuẩn hóa quy trình phân tích nghiệp vụ (Requirement Management Process): Ban hành biểu mẫu tài liệu đặc tả yêu cầu (SRS Template) thống nhất trên toàn dự án; thiết lập quy trình rà soát và phê duyệt tài liệu bắt buộc (Requirement Review & Sign-off) có sự tham gia của BA, Tech Lead và Test Lead trước khi chuyển sang giai đoạn lập trình.
- Thiết lập quy trình quản lý mã nguồn và tích hợp chặt chẽ (Source Code Control/Git Flow): Xây dựng quy tắc phân nhánh mã nguồn chuẩn mực, yêu cầu mọi thay đổi mã nguồn đều phải thông qua quy trình kiểm tra chéo (Peer Code Review) và được phê duyệt bởi Trưởng nhóm kỹ thuật trước khi hợp nhất (Merge) vào nhánh chính của dự án.
- Ban hành tiêu chuẩn chất lượng đầu vào (Definition of Ready/Entry Criteria): Quy định bắt buộc lập trình viên phải viết và chạy thành công bộ kiểm thử đơn vị (Unit Test) với tỷ lệ bao phủ mã nguồn tối thiểu (ví dụ: đạt từ 70% trở lên) và không còn lỗi biên dịch trước khi bàn giao bản dựng (Build) sang cho đội ngũ Kiểm thử.

#### So sánh chiến lược xử lý lỗi giữa hai nhóm phát triển

Hai nhóm phát triển phần mềm (Nhóm Alpha và Nhóm Beta) cùng gặp phải một vấn đề chung: Trong các phiên bản phát hành gần đây, ứng dụng thường xuyên mắc các lỗi liên quan đến tràn bộ nhớ (Memory Leak) và lỗ hổng bảo mật SQL Injection.

- Cách giải quyết của Nhóm Alpha: Trưởng nhóm yêu cầu đội ngũ kiểm thử viết thêm 50 kịch bản kiểm thử bảo mật và hiệu năng, đồng thời mua thêm công cụ quét lỗ hổng tự động để chạy kiểm tra kỹ lưỡng sản phẩm trước mỗi đợt phát hành.
- Cách giải quyết của Nhóm Beta: Ngoài việc bổ sung các kịch bản kiểm thử bảo mật và hiệu năng như Nhóm Alpha, Trưởng nhóm Beta còn yêu cầu tổ chức khóa đào tạo bắt buộc cho toàn bộ lập trình viên về kỹ thuật lập trình an toàn (Secure Coding), bổ sung quy định kiểm tra chéo mã nguồn (Peer Code Review) tập trung vào quản lý bộ nhớ, và tích hợp công cụ phân tích mã tĩnh (Static Code Analysis) vào quy trình xây dựng phần mềm tự động (CI/CD) để chặn ngay các đoạn mã không an toàn trước khi hợp nhất.

Yêu cầu:

1. Hãy phân tích xem Nhóm Alpha đang áp dụng phương pháp tiếp cận nào (QA, QC hay Testing), và Nhóm Beta đang kết hợp những phương pháp nào?
2. So sánh hiệu quả dài hạn và chi phí chất lượng (Cost of Quality) giữa chiến lược của Nhóm Alpha và Nhóm Beta.

---

1. Phân tích phương pháp tiếp cận của hai nhóm:

- Nhóm Alpha: Đang áp dụng thuần túy phương pháp tiếp cận của QC và Testing. Mọi nỗ lực của Nhóm Alpha (viết thêm 50 Test Cases, mua công cụ quét lỗ hổng trước khi phát hành) đều tập trung vào sản phẩm sau khi đã viết xong mã nguồn và mang tính chất phát hiện lỗi (Detective). Họ hoàn toàn không tác động vào nguyên nhân gốc rễ khiến lập trình viên viết ra mã nguồn kém an toàn.
- Nhóm Beta: Đang kết hợp hài hòa giữa QA (Phòng ngừa) và QC/Testing (Phát hiện). Các hoạt động đào tạo lập trình an toàn (Secure Coding), quy định kiểm tra chéo mã nguồn (Peer Code Review) và thiết lập cổng kiểm soát chất lượng tự động trong quy trình CI/CD chính là các hoạt động QA mang tính phòng ngừa lỗi ngay từ quy trình sản xuất. Việc bổ sung các kịch bản kiểm thử bảo mật và hiệu năng trước phát hành đóng vai trò là chốt chặn QC/Testing thứ hai để rà soát lại thành phẩm cuối cùng.

2. Trong quản lý chất lượng phần mềm, tổng chi phí chất lượng bao gồm: Chi phí phòng ngừa (Prevention Costs), Chi phí đánh giá/kiểm tra (Appraisal Costs) và Chi phí khắc phục sự cố (Failure Costs).

Về hiệu quả dài hạn:

- Nhóm Alpha: Hiệu quả thấp trong dài hạn. Lập trình viên vẫn giữ nguyên thói quen viết code cũ nên lỗi Memory Leak và SQL Injection sẽ tiếp tục tái diễn ở mọi tính năng mới. Nhóm Alpha rơi vào vòng lặp tốn kém: Viết code lỗi $\rightarrow$ Tester tìm lỗi $\rightarrow$ Lập trình viên sửa lỗi $\rightarrow$ Tester kiểm thử lại.
- Nhóm Beta: Hiệu quả bền vững và tăng trưởng theo thời gian. Nhờ được đào tạo và kiểm soát ngay từ lúc viết code, năng lực của lập trình viên được nâng cao, giúp số lượng lỗi phát sinh giảm dần theo từng phiên bản.

Về Chi phí chất lượng (Cost of Quality):

- Nhóm Alpha: Chi phí đánh giá (Appraisal Costs) và chi phí khắc phục lỗi nội bộ (Internal Failure Costs) tăng vọt theo cấp số nhân vì lỗi chỉ được phát hiện ở giai đoạn cuối (giai đoạn kiểm thử hệ thống), tiêu tốn nhiều giờ công để báo cáo, phân tích, sửa mã nguồn và chạy lại toàn bộ kiểm thử hồi quy.
- Nhóm Beta: Ban đầu có phát sinh một khoản Chi phí phòng ngừa (Prevention Costs) cho việc đào tạo và thiết lập hệ thống CI/CD. Tuy nhiên, chi phí này giúp triệt tiêu phần lớn lỗi ngay tại thời điểm viết code (nơi chi phí sửa lỗi gần như bằng 0), từ đó làm giảm mạnh tổng chi phí chất lượng của toàn dự án.

## Seven Testing Principles

### Seven Testing Principles

#### Nền tảng Quản lý Bệnh viện và Kê đơn Thông minh MedCore HIS

Bạn là Kiểm thử viên cao cấp (Senior QA Engineer) tham gia dự án triển khai *MedCore HIS* — hệ thống quản lý bệnh viện tổng thể, hồ sơ bệnh án điện tử (EMR) và kê đơn thuốc thông minh cho một mạng lưới gồm 5 bệnh viện đa khoa lớn.

Kiến trúc của MedCore HIS gồm 10 module vận hành, trong đó nổi bật 5 phân hệ tiêu biểu sau:

1. Phân hệ Khám bệnh và Kê đơn thuốc điện tử (e-Prescribing): Cho phép bác sĩ tại phòng khám và khoa cấp cứu lập đơn thuốc trực tiếp trên máy tính hoặc máy tính bảng tại buồng bệnh.
2. Động cơ Cảnh báo Tương tác thuốc và Chống chỉ định (Drug Interaction Engine): Tự động đối chiếu các thuốc trong đơn với hồ sơ dị ứng, tuổi, cân nặng, chỉ số chức năng gan/thận và tình trạng thai kỳ của bệnh nhân để phát cảnh báo an toàn trước khi bác sĩ ký duyệt đơn.
3. Phân hệ Thanh toán Viện phí và Giám định Bảo hiểm Y tế (Billing & BHYT Claim): Tự động tính mức đồng chi trả, trần thanh toán và xuất dữ liệu giám định theo các thông tư quy định hiện hành của Bảo hiểm Y tế.
4. Phân hệ Kết nối Thiết bị Xét nghiệm tự động (LIS Integration): Đồng bộ kết quả phân tích sinh hóa, huyết học từ các máy xét nghiệm chuyên dụng vào hồ sơ bệnh án theo thời gian thực.
5. Cổng thông tin Bệnh viện và Cẩm nang Sức khỏe cộng đồng (Public Hospital Portal): Trang web công khai đăng tải bài viết kiến thức y khoa, tin tức sự kiện, lịch khám tổng quát tham khảo và sơ đồ hướng dẫn đường đi trong bệnh viện.

Trong quá trình nâng cấp hệ thống lên phiên bản `v2.5` để chuẩn bị đưa vào vận hành đồng loạt (Go-Live) trên toàn bộ 5 bệnh viện, 7 tình huống thực tế sau đây đã liên tiếp diễn ra:

- Tình huống A: Sau khi đội QA hoàn tất thực thi 600 kịch bản kiểm thử chức năng cho Phân hệ Khám bệnh và Kê đơn thuốc với tỷ lệ đạt (Pass) 100%, Quản lý dự án (PM) đề xuất hủy bỏ giai đoạn chạy thử nghiệm thí điểm (Pilot Rollout) tại 1 bệnh viện và cho phép triển khai đồng loạt ngay lập tức trên cả 5 bệnh viện. PM lập luận rằng tỷ lệ Pass 100% trên 600 kịch bản đã chứng minh phân hệ hoàn toàn sạch lỗi và tuyệt đối an toàn.
- Tình huống B: Lo ngại rủi ro y khoa, Giám đốc Chuyên môn của mạng lưới bệnh viện gửi văn bản yêu cầu đội QA trước khi nghiệm thu phải kiểm thử đầy đủ mọi tổ hợp có thể xảy ra của Động cơ Cảnh báo Tương tác thuốc — bao gồm danh mục 2.000 hoạt chất thuốc, đơn thuốc phối hợp từ 2 đến 8 loại thuốc, kết hợp với 5 nhóm độ tuổi, 4 mức suy giảm chức năng gan/thận, 3 trạng thái thai kỳ/cho con bú và lịch sử dị ứng.
- Tình huống C: Khi cần cập nhật Thông tư mới về mức trần đồng chi trả vào Phân hệ Thanh toán và Giám định BHYT, Trưởng nhóm kỹ thuật (Tech Lead) đề nghị không mời QA tham gia rà soát tài liệu đặc tả yêu cầu (SRS) và thiết kế cơ sở dữ liệu ngay từ đầu để đội QA tập trung làm việc khác; thay vào đó cứ để đội phát triển lập trình xong trong 6 tuần rồi bàn giao QA kiểm thử một lượt. Đến tuần thứ 7 (chỉ còn 1 tuần trước hạn triển khai), QA phát hiện kiến trúc bảng dữ liệu bị thiết kế sai quy tắc tách tỷ lệ chi trả cho thuốc ngoài danh mục, buộc dự án phải sửa lại toàn bộ từ tầng cơ sở dữ liệu, API cho đến giao diện và trễ hạn 3 tuần.
- Tình huống D: Báo cáo tổng hợp lỗi qua 3 phiên bản trước (`v2.2`, `v2.3`, `v2.4`) của MedCore HIS chỉ ra rằng 82% tổng số khiếm khuyết mức độ Nghiêm trọng (Critical và High) đều tập trung tại đúng 2 phân hệ là Thanh toán & Giám định BHYT và Kết nối Thiết bị Xét nghiệm (trong tổng số 10 module của toàn hệ thống). Tuy vậy, khi lập kế hoạch kiểm thử cho phiên bản `v2.5`, người điều phối dự án vẫn yêu cầu chia đều quỹ thời gian của 4 kiểm thử viên cho cả 10 module (mỗi module 10% nguồn lực) để đảm bảo mọi phân hệ được đối xử đồng đều.
- Tình huống E: Từ phiên bản `v2.0` đến `v2.4`, đội QA duy trì việc chạy lại chính xác bộ 350 kịch bản kiểm thử hồi quy tự động đã được thiết kế từ giai đoạn đầu dự án mà không chỉnh sửa hay bổ sung kịch bản mới. Trong 3 chu kỳ phát hành gần nhất, bộ kiểm thử này luôn đạt kết quả Pass 100% và không phát hiện thêm bất kỳ lỗi nào; tuy nhiên, các bệnh viện liên tục gửi báo cáo sự cố thực tế phát sinh khi bác sĩ áp dụng các phác đồ phối hợp thuốc thế hệ mới hoặc khi thao tác kê đơn trên máy tính bảng tại buồng bệnh.
- Tình huống F: Để thống nhất tiêu chuẩn chất lượng chung cho dự án, một quản lý mới đề xuất áp dụng quy trình kiểm thử chặt chẽ giống hệt nhau (bao gồm quy trình Inspection chính thức cho mọi tài liệu, yêu cầu độ bao phủ nhánh mã nguồn cao, kiểm thử tải và xác minh đa lớp) cho cả Động cơ Cảnh báo Tương tác thuốc lẫn Cổng thông tin Bệnh viện và Cẩm nang Sức khỏe cộng đồng.
- Tình huống G: Phiên bản nâng cấp của Động cơ Cảnh báo Tương tác thuốc vượt qua toàn bộ các bài kiểm thử theo tài liệu đặc tả yêu cầu mà không còn bất kỳ lỗi kỹ thuật nào (đúng 100% logic phần mềm). Tuy nhiên, khi đưa vào dùng thử tại Khoa Cấp cứu, đội ngũ bác sĩ phản ứng gay gắt và từ chối sử dụng, đòi quay lại viết đơn giấy. Nguyên nhân là mỗi khi bác sĩ kê một đơn gồm 5 loại thuốc, hệ thống bật liên tiếp 6 cửa sổ cảnh báo (bao gồm cả các tương tác mức độ rất nhẹ không ảnh hưởng lâm sàng), bắt buộc bác sĩ phải gõ lý do giải trình và bấm xác nhận 4 bước cho từng cảnh báo, gây chậm trễ nghiêm trọng quy trình cấp cứu bệnh nhân.

**Nhiệm vụ 1: Nhận diện và ánh xạ Bảy nguyên lý kiểm thử (Mapping & Diagnosis)**

Dựa trên 7 tình huống thực tế (A, B, C, D, E, F, G) trong dự án MedCore HIS, hãy lập một bảng ánh xạ xác định:

- Mỗi tình huống đang minh họa trực tiếp hoặc vi phạm nguyên lý nào trong Seven Testing Principles của ISTQB.
- Phân tích ngắn gọn dấu hiệu cốt lõi trong từng tình huống cho thấy sự liên hệ với nguyên lý tương ứng.

**Nhiệm vụ 2: Lập luận phản biện chuyên môn cho các quyết định quản lý (Tình huống A, C và G)**

Với vai trò là Senior QA Engineer, hãy xây dựng lập luận chuyên môn rõ ràng, khách quan để trao đổi với các bên liên quan trong 3 tình huống sau:

1. Với PM ở Tình huống A: Giải thích tại sao kết quả Pass 100% trên 600 kịch bản không đồng nghĩa với việc hệ thống sạch lỗi tuyệt đối, và đề xuất biện pháp giảm thiểu rủi ro trước khi triển khai toàn mạng lưới 5 bệnh viện.
2. Với Tech Lead ở Tình huống C: Phân tích cơ chế khuếch đại chi phí khi bỏ qua kiểm thử sớm và đề xuất 3 hoạt động kiểm thử cụ thể mà QA nên tham gia ngay từ giai đoạn yêu cầu và thiết kế cho các đợt cập nhật thông tư BHYT về sau.
3. Với Product Owner và nhóm dự án ở Tình huống G: Phân tích sự khác biệt giữa việc phần mềm không có lỗi kỹ thuật (Verification) với việc phần mềm đáp ứng nhu cầu vận hành thực tế (Validation), đồng thời đề xuất hướng cải thiện thiết kế cảnh báo tương tác thuốc để giải quyết bài toán của Khoa Cấp cứu.

**Nhiệm vụ 3: Đề xuất giải pháp kỹ thuật và phân bổ nguồn lực (Tình huống B, D và E)**

1. Giải quyết yêu cầu của Giám đốc Chuyên môn ở Tình huống B: Chứng minh ngắn gọn sự bùng nổ tổ hợp khiến kiểm thử vét cạn bất khả thi, sau đó đề xuất một chiến lược thiết kế kiểm thử thực tế (sử dụng phân tích rủi ro và các kỹ thuật kiểm thử hộp đen đã học như Phân vùng tương đương, Phân tích giá trị biên, Bảng quyết định hoặc kiểm thử theo cặp) để đạt độ tin cậy cao trong nguồn lực cho phép.
2. Điều chỉnh phân bổ nguồn lực ở Tình huống D: Đề xuất phương án tái phân bổ 4 kiểm thử viên và quỹ thời gian dựa trên dữ liệu lịch sử mật độ lỗi, đồng thời nêu rõ lưu ý cần tránh để không bỏ quên hoàn toàn 8 module còn lại.
3. Khắc phục tình trạng bộ kiểm thử ở Tình huống E: Đề xuất 3 hành động cụ thể để làm mới bộ kiểm thử hồi quy và kết hợp thêm phương pháp kiểm thử phù hợp nhằm bắt được các lỗi từ phác đồ thuốc mới và thao tác trên máy tính bảng.

**Nhiệm vụ 4: Thiết kế chiến lược kiểm thử phân tầng theo ngữ cảnh (Tình huống F)**

Hãy lập bảng so sánh chiến lược kiểm thử phù hợp cho hai phân hệ có ngữ cảnh khác biệt rõ rệt trong MedCore HIS là Động cơ Cảnh báo Tương tác thuốc và Cổng thông tin Bệnh viện & Cẩm nang Sức khỏe cộng đồng theo 4 khía cạnh:

- Kỹ thuật kiểm thử tĩnh (Review tài liệu).
- Độ sâu thiết kế kiểm thử động và mức độ bao phủ yêu cầu.
- Các loại hình kiểm thử phi chức năng ưu tiên (bảo mật, hiệu năng, khả năng sử dụng, tương thích).
- Tiêu chí kết thúc kiểm thử (Exit Criteria) và mức độ chấp nhận lỗi tồn đọng khi phát hành.

---

::: info INFO
Có bảy nguyên lý kiểm thử cơ bản đóng vai trò kim chỉ nam chung cho mọi hoạt động đảm bảo chất lượng phần mềm, bất kể mô hình phát triển hay loại hình dự án:

1. **Testing shows the presence, not the absence of defects** (Kiểm thử chỉ ra sự hiện diện của khiếm khuyết, không chứng minh được sự vắng mặt của chúng): Kiểm thử có thể phát hiện lỗi đang tồn tại trong phần mềm, từ đó làm giảm xác suất còn sót lại các lỗi chưa được tìm thấy. Tuy nhiên, ngay cả khi không tìm thấy bất kỳ lỗi nào sau khi thực thi kiểm thử, điều đó vẫn không phải là bằng chứng chứng minh phần mềm hoàn toàn sạch lỗi (100% không có khiếm khuyết).

2. **Exhaustive testing is impossible** (Kiểm thử vét cạn là bất khả thi): Việc kiểm thử tất cả các tổ hợp đầu vào và điều kiện tiên quyết là không thể thực hiện trong thực tế (ngoại trừ những trường hợp cực kỳ đơn giản). Thay vì cố gắng kiểm thử mọi thứ, kiểm thử viên phải sử dụng các kỹ thuật thiết kế kiểm thử, phân tích rủi ro (Risk Analysis) và sắp xếp ưu tiên để tập trung nỗ lực vào những khu vực trọng yếu nhất.

3. **Early testing saves time and money** (Kiểm thử sớm giúp tiết kiệm thời gian và chi phí): Những khiếm khuyết được phát hiện và khắc phục sớm ngay từ giai đoạn phân tích yêu cầu hoặc thiết kế (thông qua Static Testing như rà soát tài liệu) sẽ có chi phí xử lý thấp hơn rất nhiều so với khi để lỗi lây lan sang giai đoạn lập trình, kiểm thử hệ thống hoặc vận hành thực tế. Do đó, các hoạt động kiểm thử (cả tĩnh và động) cần bắt đầu sớm nhất có thể trong vòng đời phát triển phần mềm (tư duy Shift-left).

4. **Defects cluster together** (Các khiếm khuyết có xu hướng tập trung thành cụm): Trong thực tế dự án, một số lượng nhỏ các module hoặc thành phần phần mềm thường chứa phần lớn các khiếm khuyết được phát hiện trước và sau phát hành (tương ứng với nguyên lý Pareto 80/20). Các cụm lỗi dự đoán được và cụm lỗi thực tế quan sát từ lịch sử là đầu vào quan trọng cho phân tích rủi ro nhằm tập trung nguồn lực kiểm thử đúng trọng tâm.

5. **Tests wear out** (Các bài kiểm thử bị hao mòn — Beware of the pesticide paradox/Nghịch lý thuốc trừ sâu): Nếu các bài kiểm thử giống hệt nhau được lặp đi lặp lại nhiều lần, theo thời gian chúng sẽ dần mất đi hiệu quả trong việc phát hiện các khiếm khuyết mới. Để khắc phục hiện tượng này, bộ kịch bản kiểm thử và dữ liệu kiểm thử cần được rà soát, chỉnh sửa thường xuyên, đồng thời viết mới kịch bản để bao phủ các phần mềm vừa thay đổi hoặc các hướng tiếp cận chưa từng khai thác.

6. **Testing is context dependent** (Kiểm thử phụ thuộc vào ngữ cảnh): Không tồn tại một phương pháp hay mức độ kiểm thử duy nhất áp dụng đồng loạt cho mọi phần mềm. Cách thức tổ chức kiểm thử phải được điều chỉnh tùy theo ngữ cảnh cụ thể: mức độ an toàn của lĩnh vực (y tế, hàng không khác với trang tin tức), rủi ro kinh doanh, yêu cầu pháp lý, công nghệ và mô hình phát triển (Agile khác với Waterfall).

7. **Absence-of-defects fallacy** (Ngụy biện về việc không có khiếm khuyết — còn gọi là Absence-of-errors is a fallacy): Quan niệm cho rằng chỉ cần tìm và sửa hết lỗi kỹ thuật là hệ thống chắc chắn thành công là một ngụy biện. Việc xác minh (Verification) hệ thống vận hành không lỗi theo đặc tả sẽ trở nên vô nghĩa nếu hệ thống không đáp ứng nhu cầu thực tế của người dùng, khó sử dụng trong bối cảnh vận hành hoặc không mang lại giá trị kinh doanh (Validation).
:::

**Nhiệm vụ 1: Nhận diện và ánh xạ Bảy nguyên lý kiểm thử (Mapping & Diagnosis)**

Dựa trên cơ sở lý thuyết của giáo trình ISTQB Foundation Level, 7 tình huống thực tế trong dự án MedCore HIS ánh xạ trực tiếp tới từng nguyên lý trong Seven Testing Principles như bảng dưới đây:

| Tình huống | Nguyên lý kiểm thử tương ứng (ISTQB) | Dấu hiệu nhận diện cốt lõi trong bối cảnh MedCore HIS |
| --- | --- | --- |
| Tình huống A | Nguyên lý 1: Testing shows the presence, not the absence of defects (Kiểm thử chỉ ra sự hiện diện của khiếm khuyết, không chứng minh được sự vắng mặt của chúng) | Quản lý dự án kết luận sai lầm rằng tỷ lệ đạt 100% trên 600 kịch bản đồng nghĩa với việc phân hệ hoàn toàn sạch lỗi và tuyệt đối an toàn, từ đó muốn bỏ qua giai đoạn chạy thí điểm tại 1 bệnh viện. |
| Tình huống B | Nguyên lý 2: Exhaustive testing is impossible (Kiểm thử vét cạn là bất khả thi) | Giám đốc Chuyên môn yêu cầu kiểm thử toàn bộ mọi tổ hợp giữa 2.000 hoạt chất thuốc (từ 2 đến 8 thuốc một đơn) kết hợp với độ tuổi, chức năng gan/thận, thai kỳ và dị ứng — tạo ra số lượng tổ hợp khổng lồ không thể thực thi trong thực tế. |
| Tình huống C | Nguyên lý 3: Early testing saves time and money (Kiểm thử sớm giúp tiết kiệm thời gian và chi phí) | Dự án bỏ qua hoạt động kiểm thử tĩnh (rà soát tài liệu SRS và thiết kế cơ sở dữ liệu) ở đầu chu kỳ; hậu quả là lỗi thiết kế bảng dữ liệu BHYT chỉ bị phát hiện ở tuần thứ 7 khi đã lập trình xong, buộc sửa lại từ tầng cơ sở dữ liệu đến giao diện và gây trễ hạn 3 tuần. |
| Tình huống D | Nguyên lý 4: Defects cluster together (Các khiếm khuyết có xu hướng tập trung thành cụm) | Dữ liệu lịch sử qua 3 phiên bản cho thấy 82% lỗi mức độ Nghiêm trọng và Cao tập trung tại đúng 2 trong 10 module (Thanh toán BHYT và Kết nối Thiết bị Xét nghiệm), nhưng kế hoạch lại chia đều 10% nguồn lực cho mỗi module một cách máy móc. |
| Tình huống E | Nguyên lý 5: Tests wear out (Các bài kiểm thử bị hao mòn — trước đây gọi là Nghịch lý thuốc trừ sâu) | Đội QA chạy lặp lại nguyên vẹn bộ 350 kịch bản cũ qua nhiều phiên bản mà không rà soát hay bổ sung, dẫn đến bộ kiểm thử luôn đạt 100% nhưng không còn phát hiện được lỗi mới từ phác đồ phối hợp thuốc thế hệ mới và giao diện máy tính bảng. |
| Tình huống F | Nguyên lý 6: Testing is context dependent (Kiểm thử phụ thuộc vào ngữ cảnh) | Đề xuất áp dụng một quy trình kiểm thử nghiêm ngặt giống hệt nhau cho hai phân hệ có mức độ rủi ro và mục đích hoàn toàn khác biệt: hệ thống an toàn y khoa (Cảnh báo tương tác thuốc) và trang tin tức công khai (Cổng thông tin bệnh viện). |
| Tình huống G | Nguyên lý 7: Absence-of-defects fallacy (Ngụy biện về việc không có khiếm khuyết) | Động cơ Cảnh báo Tương tác thuốc vượt qua 100% kịch bản kiểm thử theo tài liệu đặc tả và không còn lỗi kỹ thuật, nhưng lại thất bại hoàn toàn trong vận hành thực tế vì gây quá tải cảnh báo và làm chậm quy trình cấp cứu của bác sĩ. |

**Nhiệm vụ 2: Lập luận phản biện chuyên môn cho các quyết định quản lý (Tình huống A, C và G)**

1. Lập luận trao đổi với Quản lý dự án (Tình huống A)

- Cơ sở chuyên môn: Kết quả đạt 100% trên 600 kịch bản chỉ chứng minh rằng hệ thống không phát sinh lỗi trong đúng 600 điều kiện đầu vào, dữ liệu mẫu và môi trường kiểm thử đã được chuẩn bị. Kết quả này giúp giảm xác suất rủi ro nhưng hoàn toàn không phải bằng chứng khẳng định phần mềm có 0 khiếm khuyết. Khi đưa vào vận hành thực tế tại 5 bệnh viện đa khoa lớn, hệ thống sẽ đối mặt với hàng nghìn tình huống chưa nằm trong 600 kịch bản như dữ liệu bệnh án lịch sử bị dị dạng, tải truy cập đồng thời giờ cao điểm buổi sáng, hoặc thói quen nhập liệu đặc thù của từng khoa phòng.
- Biện pháp giảm thiểu rủi ro đề xuất:
  - Giữ nguyên giai đoạn triển khai thí điểm (Pilot Rollout) tại 1 bệnh viện đại diện (hoặc triển khai trước tại một số khoa ít nhạy cảm hơn khoa Cấp cứu) trong thời gian từ 1 đến 2 tuần để thu thập dữ liệu vận hành thực tế.
  - Tổ chức nghiệm thu người dùng thực tế (UAT) với sự tham gia trực tiếp của bác sĩ, dược sĩ và điều dưỡng trước khi chốt triển khai đồng loạt.
  - Thiết lập cơ chế giám sát lỗi theo thời gian thực (logging, cảnh báo sự cố máy chủ) và chuẩn bị sẵn kế hoạch dự phòng hoặc quay lui phiên bản (Rollback Plan) trong trường hợp phát sinh sự cố nghiêm trọng ảnh hưởng đến công tác khám chữa bệnh.

2. Lập luận trao đổi với Trưởng nhóm kỹ thuật (Tình huống C)

- Phân tích cơ chế khuếch đại chi phí: Theo quy luật lan truyền khiếm khuyết (Defect Propagation) trong vòng đời phát triển phần mềm, một hiểu nhầm hoặc thiếu sót ở tầng tài liệu yêu cầu và thiết kế cơ sở dữ liệu nếu không bị chặn lại sớm sẽ lan sang mã nguồn tầng xử lý nghiệp vụ, các giao diện lập trình API, giao diện người dùng và kịch bản kiểm thử. Nếu lỗi tách tỷ lệ chi trả thuốc ngoài danh mục được phát hiện ngay tuần đầu tiên qua hoạt động rà soát tài liệu, chi phí xử lý chỉ là vài giờ chỉnh sửa văn bản và sơ đồ bảng dữ liệu. Khi để sang tuần thứ 7 mới phát hiện bằng kiểm thử động, đội ngũ phải gánh chịu chi phí gấp nhiều lần để viết lại mã nguồn, chuyển đổi dữ liệu (data migration), kiểm thử lại toàn bộ luồng và chịu thiệt hại do chậm tiến độ 3 tuần.
- Ba hoạt động kiểm thử sớm (Shift-left) QA cần tham gia cho các đợt cập nhật thông tư BHYT về sau:
  - Tham gia rà soát tài liệu yêu cầu (SRS) và đối chiếu trực tiếp với văn bản thông tư BHYT gốc thông qua kỹ thuật Inspection hoặc Walkthrough nhằm phát hiện sớm các điểm mơ hồ, thiếu ngoại lệ (như thuốc ngoài danh mục, mức trần đồng chi trả, tuyến chuyển viện).
  - Tham gia Technical Review đối với tài liệu thiết kế cơ sở dữ liệu (Database Schema) và thiết kế API cùng Tech Lead để xác minh cấu trúc lưu trữ có hỗ trợ đầy đủ quy tắc tính toán, tách tỷ lệ chi trả và truy vết xuất hồ sơ giám định hay không.
  - Thực hiện phân tích và thiết kế điều kiện kiểm thử sớm (xây dựng bảng quyết định tính toán BHYT và tiêu chí chấp nhận) ngay trong giai đoạn phân tích yêu cầu, sau đó gửi lại cho BA và lập trình viên cùng đối chiếu để đồng bộ hóa cách hiểu trước khi viết dòng mã đầu tiên.

3. Lập luận trao đổi với Product Owner và nhóm dự án (Tình huống G)

- Phân biệt Verification và Validation:
  - Verification (Xác minh — "Xây dựng sản phẩm đúng cách") trả lời câu hỏi phần mềm có tuân thủ chính xác tài liệu đặc tả yêu cầu hay không. Trong Tình huống G, đội phát triển và QA đã hoàn thành tốt bước Verification vì toàn bộ logic cảnh báo hoạt động đúng 100% đặc tả và không có lỗi kỹ thuật.
  - Validation (Xác nhận — "Xây dựng đúng sản phẩm cần thiết") trả lời câu hỏi phần mềm có thực sự giải quyết bài toán của người dùng cuối trong bối cảnh vận hành thực tế hay không. Hệ thống đã thất bại ở khâu Validation vì tài liệu đặc tả chưa tính đến áp lực thời gian sinh tử tại Khoa Cấp cứu, gây ra hiện tượng quá tải cảnh báo (Alert Fatigue) khiến bác sĩ từ chối sử dụng.

- Đề xuất cải thiện thiết kế cảnh báo cho Khoa Cấp cứu:
  - Phân tầng mức độ nghiêm trọng lâm sàng của cảnh báo: chỉ bật cửa sổ chặn bắt buộc nhập lý do (Hard-stop) đối với các tương tác chống chỉ định tuyệt đối hoặc đe dọa tính mạng; chuyển các tương tác mức độ nhẹ hoặc ít ý nghĩa lâm sàng sang dạng hiển thị thông tin thụ động trên giao diện (nhãn màu hoặc bảng bên cạnh) không làm gián đoạn thao tác.
  - Gom nhóm cảnh báo trên cùng một màn hình tổng hợp trước bước ký duyệt đơn thay vì bật liên tiếp 6 cửa sổ rời rạc, đồng thời cung cấp danh sách lý do vượt cảnh báo chọn nhanh (Preset Reasons) thay vì bắt buộc bác sĩ gõ tay từng mục.
  - Đưa bác sĩ lâm sàng (đặc biệt là bác sĩ Khoa Cấp cứu) tham gia sớm vào giai đoạn rà soát bản mẫu giao diện (Prototype Review) và thực hiện Usability Testing (Kiểm thử khả năng sử dụng) trước khi đóng băng thiết kế.

**Nhiệm vụ 3: Đề xuất giải pháp kỹ thuật và phân bổ nguồn lực**

1. Giải quyết yêu cầu của Giám đốc Chuyên môn (Tình huống B)

Chỉ tính riêng việc chọn ngẫu nhiên 2 hoạt chất từ danh mục 2.000 hoạt chất thuốc, số lượng cặp thuốc đã là:

$$C(2000, 2) = \frac{2000 \times 1999}{2} = 1.999.000 \text{ cặp}$$

Khi mở rộng cho đơn thuốc phối hợp từ 2 đến 8 loại thuốc, tổng số tổ hợp thuốc là:

$$\sum_{k=2}^{8} \binom{2000}{k} \approx 6,3 \times 10^{21} \text{ tổ hợp thuốc}$$

Nếu nhân tiếp với 5 nhóm độ tuổi, 4 mức chức năng gan/thận, 3 trạng thái thai kỳ/cho con bú ($5 \times 4 \times 3 = 60$ tổ hợp bệnh nhân) cùng các trạng thái lịch sử dị ứng, tổng số trường hợp kiểm thử sẽ vượt xa khả năng thực thi của bất kỳ đội ngũ hay hệ thống máy tính nào trong toàn bộ lịch sử dự án. Do đó, kiểm thử vét cạn là hoàn toàn bất khả thi về mặt toán học lẫn chi phí.

Chiến lược thiết kế kiểm thử thực tế có độ tin cậy cao:

- Kiểm thử dựa trên rủi ro (Risk-based Testing): Phối hợp cùng Hội đồng Dược lâm sàng phân loại và ưu tiên kiểm thử tuyệt đối nhóm thuốc có nguy cơ cao (High-Alert Medications như thuốc chống đông, insulin, thuốc tim mạch, kháng sinh đặc trị), các cặp tương tác chống chỉ định nghiêm trọng và các phác đồ kê đơn có tần suất sử dụng cao nhất tại bệnh viện.
- Áp dụng kỹ thuật Equivalence Partitioning (Phân vùng tương đương) kết hợp Boundary Value Analysis (Phân tích giá trị biên): Thay vì thử từng hoạt chất rời rạc, gom các thuốc có cùng nhóm dược lý và cơ chế tương tác thành các lớp tương đương để chọn đại diện; kiểm tra kỹ các mốc giá trị biên của độ tuổi (sơ sinh, trẻ em, người cao tuổi), ngưỡng chỉ số chức năng thận (eGFR) và ngưỡng men gan.
- Áp dụng Decision Table Testing (Bảng quyết định) và Pairwise Testing (Kiểm thử theo cặp): Dùng bảng quyết định để mô hình hóa rõ ràng các quy tắc chống chỉ định kết hợp giữa nhóm thuốc và trạng thái bệnh nhân (thai kỳ, suy gan/thận, dị ứng); dùng kỹ thuật tổ hợp theo cặp để giảm số ca kiểm thử đa biến mà vẫn bắt được phần lớn lỗi tương tác cặp.
- Kết hợp kiểm thử tự động theo hướng dữ liệu (Data-driven Automated Testing): Xây dựng kịch bản gọi API tự động đối chiếu hàng chục nghìn bộ dữ liệu đơn thuốc chuẩn hóa với cơ sở dữ liệu tương tác thuốc y khoa đã được thẩm định (như bộ chuẩn Dược thư Quốc gia hoặc cơ sở dữ liệu dược lâm sàng) nhằm mở rộng phạm vi kiểm tra nhanh chóng và chính xác.

2. Điều chỉnh phân bổ nguồn lực theo mật độ lỗi (Tình huống D)

- Phương án tái phân bổ 4 kiểm thử viên và quỹ thời gian dựa trên dữ liệu lịch sử (82% lỗi nghiêm trọng nằm ở 2 module):
  - Phân bổ khoảng 55% đến 60% tổng nguồn lực (tương đương 2 đến 3 kiểm thử viên chính) tập trung chuyên sâu vào 2 module trọng điểm chứa cụm lỗi là Thanh toán & Giám định BHYT và Kết nối Thiết bị Xét nghiệm để thiết kế kịch bản sâu, kiểm tra tích hợp dữ liệu, các ca ngoại lệ và kiểm thử hồi quy kỹ lưỡng.
  - Phân bổ khoảng 25% đến 30% nguồn lực (tương đương 1 kiểm thử viên chính cùng sự hỗ trợ chéo) cho các module có rủi ro an toàn y khoa cao và có thay đổi nghiệp vụ trong phiên bản `v2.5` (như Khám bệnh & Kê đơn, Cảnh báo Tương tác thuốc).
  - Dành khoảng 10% đến 15% nguồn lực còn lại để duy trì độ bao phủ nền tảng cho các module ít thay đổi và ít rủi ro hơn.

- Lưu ý quan trọng để không bỏ quên 8 module còn lại:
  - Mật độ cụm lỗi mang tính động và có thể dịch chuyển giữa các phiên bản khi mã nguồn thay đổi hoặc khi một tính năng mới được bổ sung vào module trước đây vốn ổn định. Do đó, tuyệt đối không dồn 100% nguồn lực vào 2 module cũ mà bỏ trống hoàn toàn 8 module còn lại. Đội ngũ vẫn cần duy trì tối thiểu bộ Smoke Testing và Targeted Regression Testing (ưu tiên chạy tự động hóa nếu có) trên cả 10 module, đồng thời kết hợp dữ liệu lịch sử lỗi với phân tích rủi ro của các thay đổi mới trong bản `v2.5`.

3. Ba hành động khắc phục hiện tượng bộ kiểm thử bị hao mòn (Tình huống E)

- Rà soát, thanh lọc và tái thiết kế bộ 350 kịch bản hồi quy định kỳ: Đánh giá lại toàn bộ bộ kịch bản hiện có sau mỗi chu kỳ phát hành; loại bỏ hoặc gộp gọn các kịch bản lỗi thời không còn phản ánh nghiệp vụ mới; thay đổi định kỳ bộ dữ liệu kiểm thử (từ các đơn thuốc đơn giản cũ sang dữ liệu phác đồ đa thuốc thế hệ mới, liều lượng phức tạp và hồ sơ bệnh nhân đa bệnh lý).
- Bổ sung kịch bản kiểm thử mới bám sát thay đổi công nghệ và môi trường sử dụng thực tế: Viết mới các kịch bản chức năng, tương thích và kiểm thử hồi quy chuyên biệt cho môi trường máy tính bảng tại buồng bệnh (xoay màn hình ngang/dọc, thao tác cảm ứng, mất kết nối Wi-Fi khi di chuyển giữa các phòng bệnh, phiên đăng nhập kéo dài) cũng như toàn bộ quy tắc của các phác đồ phối hợp thuốc mới cập nhật.
- Kết hợp bổ trợ bằng các kỹ thuật dựa trên kinh nghiệm (Experience-based Techniques): Bên cạnh bộ kiểm thử tự động có kịch bản cố định, phân bổ thời lượng cố định cho Exploratory Testing (tổ chức theo phiên SBTM với các Test Charter nhắm vào trải nghiệm bác sĩ trên máy tính bảng và các tình huống kê đơn bất thường) và Error Guessing dựa trên dữ liệu sự cố thực tế mà các bệnh viện vừa phản ánh, sau đó chuyển hóa các lỗi mới phát hiện thành kịch bản hồi quy mới để cập nhật ngược lại vào bộ tự động hóa.

**Nhiệm vụ 4: Thiết kế chiến lược kiểm thử phân tầng theo ngữ cảnh (Tình huống F)**

Việc áp dụng cùng một quy trình nặng nề cho cả hai phân hệ sẽ gây lãng phí lớn nguồn lực ở Cổng thông tin bệnh viện mà không tạo thêm giá trị tương xứng, hoặc ngược lại nếu hạ tiêu chuẩn chung sẽ gây nguy hiểm tính mạng bệnh nhân ở Động cơ Cảnh báo Tương tác thuốc. Chiến lược kiểm thử cần được phân tầng rõ ràng theo đúng ngữ cảnh như sau:

| Khía cạnh chiến lược | Động cơ Cảnh báo Tương tác thuốc (Hệ thống an toàn y khoa — Rủi ro rất cao) | Cổng thông tin Bệnh viện & Cẩm nang Sức khỏe (Hệ thống thông tin công khai — Rủi ro thấp đến trung bình) |
| --- | --- | --- |
| 1. Kỹ thuật kiểm thử tĩnh (Review tài liệu) | Áp dụng quy trình Inspection chính thức và chặt chẽ nhất: có Moderator độc lập, Scribe, sử dụng checklist chuyên biệt, có sự tham gia thẩm định chéo của bác sĩ/dược sĩ lâm sàng, BA, lập trình viên và QA; tuân thủ Entry/Exit Criteria và theo dõi số liệu lỗi. | Áp dụng Informal Review hoặc Walkthrough gọn nhẹ giữa BA/Content Manager, thiết kế giao diện và QA để kiểm tra nhanh cấu trúc trang, độ rõ ràng của yêu cầu hiển thị và tính nhất quán nội dung. |
| 2. Độ sâu thiết kế kiểm thử động và mức độ bao phủ | Thiết kế kịch bản hộp đen chuyên sâu (Phân vùng tương đương, Giá trị biên, Bảng quyết định, Chuyển đổi trạng thái) kết hợp kiểm thử hộp trắng (White-box Testing) yêu cầu độ bao phủ cấu trúc cao (Branch/Decision Coverage hoặc MC/DC cho các điều kiện chống chỉ định phức tạp); triển khai kiểm thử tự động API/Data-driven trên quy mô lớn và kiểm thử tích hợp chặt chẽ với hồ sơ bệnh án điện tử. | Chủ yếu áp dụng kiểm thử hộp đen cơ bản (Phân vùng tương đương cho ô tìm kiếm/bộ lọc), Checklist-based Testing và Exploratory Testing cho luồng đọc bài viết, xem lịch khám, sơ đồ bệnh viện; không cần yêu cầu độ bao phủ nhánh mã nguồn phức tạp. |
| 3. Các loại hình kiểm thử phi chức năng ưu tiên | Ưu tiên hàng đầu: Độ tin cậy và tính chính xác (Reliability/Accuracy), Hiệu năng và độ trễ thấp (Performance) khi kê đơn giờ cao điểm, Bảo mật dữ liệu y tế (Security/Privacy) bảo vệ hồ sơ bệnh nhân, và Khả năng sử dụng lâm sàng (Usability) nhằm tránh gây quá tải cảnh báo cho bác sĩ. | Ưu tiên hàng đầu: Tương thích đa trình duyệt và đa thiết bị (Compatibility & Responsive UI) trên điện thoại và máy tính, Khả năng tiếp cận và dễ đọc (Usability/Accessibility) cho người dân mọi lứa tuổi, Bảo mật web cơ bản (chống tấn công XSS, chống chỉnh sửa nội dung trái phép) và kiểm thử tải cơ bản khi có tin tức thu hút lượng truy cập đột biến. |
| 4. Tiêu chí kết thúc (Exit Criteria) và mức chấp nhận lỗi | Tiêu chuẩn cực kỳ nghiêm ngặt: 0 lỗi mức Critical và High, tuyệt đối không chấp nhận bất kỳ lỗi nào ảnh hưởng đến độ chính xác cảnh báo an toàn thuốc hay dữ liệu bệnh nhân; đạt 100% kịch bản ưu tiên cao và bắt buộc có biên bản nghiệm thu UAT chính thức từ đại diện chuyên môn y khoa trước khi phát hành. | Tiêu chuẩn linh hoạt hơn: 0 lỗi mức Critical/Blocker (như sập trang, lỗi hỏng đường dẫn chính, hiển thị sai lịch khám nghiêm trọng); có thể chấp nhận phát hành kèm một số lỗi giao diện rất nhỏ hoặc lỗi chính tả mức Low/Cosmetic (ghi nhận vào backlog để xử lý ở bản cập nhật kế tiếp) với sự xác nhận nhanh từ Product Owner hoặc bộ phận truyền thông. |

## Software Development Life Cycle (SDLC)

### Stages in the SDLC

#### Nền tảng Quản lý Mạng lưới Trạm Sạc Xe Điện Thông minh VoltGrid

Bạn đảm nhiệm vai trò Kỹ sư Đảm bảo Chất lượng (QA Engineer) đồng hành xuyên suốt vòng đời phát triển dự án *VoltGrid* — một hệ sinh thái quản lý mạng lưới 500 trạm sạc xe điện công cộng và thanh toán năng lượng theo thời gian thực.

Kiến trúc nghiệp vụ tổng thể của VoltGrid kết nối bốn thành phần chính:

1. Ứng dụng di động dành cho tài xế xe điện (tìm trạm gần nhất, xem trạng thái trụ trống/đang sạc, quét mã QR khởi động sạc, theo dõi công suất nạp theo thời gian thực và thanh toán tự động).
2. Hệ thống trụ sạc vật lý ngoài thực địa giao tiếp hai chiều với máy chủ trung tâm thông qua giao thức chuẩn ngành OCPP (Open Charge Point Protocol).
3. Hệ thống lõi quản lý phiên sạc và tính cước năng lượng (hỗ trợ giá điện biến động theo khung giờ cao điểm/thấp điểm, tính phí phạt chiếm chỗ sau khi sạc đầy và xuất hóa đơn điện tử).
4. Cổng quản trị vận hành trạm (giám sát lỗi phần cứng từ xa, khởi động lại trụ sạc, đối soát doanh thu với các cổng thanh toán và quản lý gói thành viên).

Dự án được triển khai trong thời hạn 9 tháng và trải qua bảy mốc thực tế tương ứng với toàn bộ vòng đời phát triển phần mềm:

- Mốc sự kiện 1: Ban lãnh đạo đặt mục tiêu phủ sóng 500 trạm sạc sử dụng phần cứng từ ba nhà sản xuất trụ sạc khác nhau (một hãng dùng giao thức OCPP 1.6 cũ, hai hãng dùng OCPP 2.0.1 mới). Nhóm cốt lõi (PM, Kiến trúc sư, BA, Test Lead) ngồi lại đánh giá năng lực hạ tầng điện lưới, tính khả thi kỹ thuật khi tích hợp hai phiên bản OCPP, quy định pháp lý về kiểm định đồng hồ đo điện năng thương mại, dự toán ngân sách mua thiết bị giả lập trụ sạc cho đội kiểm thử và chốt kế hoạch mốc tiến độ 9 tháng.
- Mốc sự kiện 2: BA làm việc với bộ phận Kinh doanh, Đội kỹ thuật trạm và Đối tác thanh toán để xây dựng tài liệu đặc tả yêu cầu (SRS) cho phiên bản 1.0. Trong lúc rà soát tài liệu, đội QA phát hiện hai vấn đề lớn: thứ nhất, mục chính sách giá ghi "tính phí chiếm chỗ 2.000 VNĐ mỗi phút ngay khi xe đạt 100% pin" nhưng mục trải nghiệm khách hàng lại ghi "miễn phí 10 phút đầu để tài xế di chuyển ra xe"; thứ hai, tài liệu hoàn toàn bỏ trống quy tắc xử lý phiên sạc và chốt tiền nếu trụ sạc đột ngột mất sóng 4G giữa chừng trong 15 phút rồi kết nối lại.
- Mốc sự kiện 3: Sau khi chốt yêu cầu, đội ngũ kỹ thuật lập hai bộ tài liệu thiết kế. Bộ tài liệu thứ nhất mô tả kiến trúc phân tán gồm các dịch vụ độc lập (Quản lý Trụ sạc, Tính cước Thời gian thực, Thanh toán, Thông báo), sử dụng hàng đợi tin nhắn (Message Broker) để xử lý dữ liệu đo điện liên tục và cơ sở dữ liệu chuỗi thời gian (Time-series Database). Bộ tài liệu thứ hai đặc tả chi tiết cấu trúc các bảng dữ liệu phiên sạc, sơ đồ chuyển đổi 6 trạng thái của đầu sạc (Available, Preparing, Charging, SuspendedEV, Finishing, Faulted), định dạng gói tin API và công thức làm tròn điện năng tiêu thụ đến hai chữ số thập phân (kWh).
- Mốc sự kiện 4: Trong 14 tuần tiếp theo, các lập trình viên hiện thực hóa ứng dụng Android/iOS, các dịch vụ máy chủ và mô-đun kết nối OCPP. Mã nguồn được kiểm tra tự động bằng công cụ phân tích tĩnh (SonarQube), rà soát chéo giữa các lập trình viên trước khi hợp nhất nhánh, và bổ sung bộ Unit Test kiểm tra các hàm tính cước giao giữa khung giờ thấp điểm và giờ cao điểm. Song song đó, đội QA cấu hình môi trường Staging kết nối với phần mềm giả lập trụ sạc OCPP và 2 trụ sạc vật lý đặt tại bãi thử nghiệm của công ty.
- Mốc sự kiện 5: Khi các mô-đun được ghép nối hoàn chỉnh trên môi trường Staging, đội QA thực hiện kiểm thử tích hợp API và giao thức OCPP, kiểm thử toàn luồng nghiệp vụ đầu-cuối (quét QR bắt đầu sạc, rút súng sạc giữa chừng, trừ tiền thẻ/ví, phát hành hóa đơn), kiểm thử hiệu năng bằng cách mô phỏng 5.000 xe sạc đồng thời vào khung giờ 18:00 - 20:00, kiểm thử bảo mật (ngăn chặn giả mạo gói tin báo sai số kWh), và phối hợp cùng nhân viên vận hành trạm thực hiện UAT trên xe điện thật. Trong giai đoạn này phát hiện lỗi làm tròn tiền cước lệch 500 VNĐ ở mốc giao giờ; sau khi sửa, QA thực hiện kiểm thử lại và kiểm thử hồi quy toàn bộ luồng tính tiền.
- Mốc sự kiện 6: Toàn bộ tiêu chí kết thúc kiểm thử đã đạt chuẩn, phiên bản `v1.0` sẵn sàng đưa ra thực tế. Tuy nhiên, Giám đốc Kỹ thuật lo ngại rằng nếu kích hoạt phần mềm mới đồng loạt cho toàn bộ 500 trạm sạc trên toàn quốc trong một đêm, chỉ một lỗi ẩn nhỏ liên quan đến đường truyền viễn thông thực địa cũng có thể khiến hàng nghìn tài xế bị kẹt xe không rút được súng sạc. Do đó, nhóm triển khai phải xây dựng kế hoạch phát hành theo từng đợt (thí điểm trước tại 20 trạm nội thành có kỹ thuật viên túc trực), thiết lập kịch bản kiểm tra ngay sau khi lên Production và phương án quay lui khẩn cấp.
- Mốc sự kiện 7: Sau 2 tháng hệ thống VoltGrid đi vào hoạt động ổn định trên cả 500 trạm, trung tâm điều hành ghi nhận bốn đầu việc phát sinh cần xử lý trong các chu kỳ bảo trì tiếp theo:
  - Đầu việc 7A: Trên thực tế, khi một trạm sạc bị sụt nguồn điện lưới trong 3 giây rồi có điện lại, phần mềm bị kẹt vĩnh viễn ở trạng thái `Charging`, khiến tài xế không thể kết thúc phiên sạc trên ứng dụng và bị tính tiền kéo dài sai thực tế. Đội ngũ phải gấp rút vá lỗi này.
  - Đầu việc 7B: Cơ quan quản lý ban hành quy chuẩn định dạng tệp hóa đơn điện tử mới bắt buộc áp dụng từ quý sau, đồng thời một hãng xe điện mới gia nhập thị trường yêu cầu điều chỉnh tham số bắt tay giao tiếp OCPP để sạc nhanh tương thích.
  - Đầu việc 7C: Dựa trên khảo sát 10.000 tài xế, bộ phận sản phẩm đề xuất bổ sung thêm tính năng "Đặt lịch giữ trụ sạc trước 15 phút" và hiển thị sơ đồ tiện ích xung quanh trạm sạc (quán cà phê, nhà vệ sinh) trên bản đồ ứng dụng.
  - Đầu việc 7D: Hệ thống hiện tại vẫn chạy tốt với 500 trạm, nhưng dự kiến năm tới mạng lưới sẽ tăng lên 2.000 trạm. Đội kỹ thuật phát hiện cấu trúc chỉ mục cơ sở dữ liệu lưu lịch sử phiên sạc và đoạn mã xử lý đồng bộ cước cũ khá rối, có nguy cơ gây nghẽn cổ chai khi dữ liệu tăng gấp bốn lần, nên lập kế hoạch tái cấu trúc mã nguồn và tối ưu truy vấn cơ sở dữ liệu ngay từ bây giờ.

**Nhiệm vụ 1: Ánh xạ toàn diện bảy giai đoạn SDLC, sản phẩm đầu ra và chuỗi phụ thuộc**

1. Hãy lập một bảng ánh xạ chi tiết từ Mốc sự kiện 1 đến Mốc sự kiện 7 của dự án VoltGrid vào đúng bảy giai đoạn chuẩn của SDLC. Với mỗi giai đoạn, nêu rõ: tên giai đoạn, các vai trò chính tham gia và các sản phẩm đầu ra (Deliverables/Artifacts) cốt lõi tạo ra trong bối cảnh VoltGrid.
2. Phân tích ngắn gọn sự phụ thuộc dây chuyền đầu vào - đầu ra giữa giai đoạn Mốc sự kiện 2, Mốc sự kiện 3 và Mốc sự kiện 5: nếu sai sót về quy tắc mất sóng 4G ở Mốc 2 không được phát hiện sớm, nó sẽ gây tác động cụ thể ra sao đến sản phẩm đầu ra của Mốc 3 và quá trình thực thi tại Mốc 5?

**Nhiệm vụ 2: Phân tích vai trò của Kiểm thử viên xuyên suốt SDLC (Tư duy kiểm thử sớm)**

Hãy phân tích chi tiết những công việc giá trị cụ thể mà QA/Tester phải thực hiện tại bốn giai đoạn trước đó (Mốc 1, Mốc 2, Mốc 3 và Mốc 4), đồng thời chỉ rõ mỗi hoạt động đó giúp ngăn chặn loại rủi ro nào cho hệ thống trạm sạc xe điện.

**Nhiệm vụ 3: Xử lý bài toán Thiết kế (HLD/LLD), Kiểm thử đa tầng và Chiến lược Triển khai**

1. Từ Mốc sự kiện 3, hãy phân biệt rõ bộ tài liệu thứ nhất và bộ tài liệu thứ hai tương ứng với HLD hay LLD, và giải thích cách một Kiểm thử viên khai thác từng bộ tài liệu này để thiết kế các loại bài kiểm thử khác nhau ở Mốc 5.
2. Tại Mốc sự kiện 5, hãy phân loại các hoạt động kiểm thử đã nêu trong đề bài vào đúng nhóm Cấp độ kiểm thử (Test Levels) và Loại hình kiểm thử chức năng/phi chức năng (Functional/Non-functional Testing).
3. Tại Mốc sự kiện 6, hãy thiết kế một quy trình triển khai an toàn cho mạng lưới 500 trạm sạc VoltGrid bao gồm: lý do lựa chọn chiến lược triển khai theo đợt (Phased/Canary Rollout) thay vì triển khai đồng loạt (Big Bang), 4 hạng mục cần có trong bộ kiểm tra nhanh sau triển khai (Production Smoke Test) trên 20 trạm thí điểm, và điều kiện kích hoạt kế hoạch quay lui (Rollback Plan).

**Nhiệm vụ 4: Phân loại bốn hoạt động Bảo trì và thiết kế chiến lược kiểm thử bảo trì (Maintenance Testing)**

1. Hãy phân loại bốn đầu việc phát sinh ở Mốc sự kiện 7 (`7A`, `7B`, `7C`, `7D`) vào đúng bốn loại hình bảo trì chuẩn trong kỹ thuật phần mềm (Corrective, Adaptive, Perfective và Preventive Maintenance), kèm giải thích ngắn gọn căn cứ phân loại.
2. Theo chuẩn ISTQB Foundation Level về Maintenance Testing, hãy đề xuất chiến lược kiểm thử tương ứng (phạm vi phân tích tác động Impact Analysis, mức độ Regression Testing và các loại hình kiểm thử trọng tâm) cho hai trường hợp có tính chất khác biệt nhất là Đầu việc 7A và Đầu việc 7D.

---

::: info INFO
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
:::

**Nhiệm vụ 1: Ánh xạ toàn diện bảy giai đoạn SDLC, sản phẩm đầu ra và chuỗi phụ thuộc**

1. Bảng ánh xạ bảy mốc sự kiện của dự án VoltGrid vào bảy giai đoạn SDLC

| Mốc sự kiện | Giai đoạn SDLC tương ứng | Vai trò chính tham gia | Sản phẩm đầu ra (Deliverables / Artifacts) cốt lõi tại VoltGrid |
| --- | --- | --- | --- |
| Mốc 1 | 1. Lập kế hoạch và Nghiên cứu khả thi (Planning & Feasibility Study) | Quản lý dự án (PM), Kiến trúc sư hệ thống, BA, Test Lead, Ban lãnh đạo | Báo cáo đánh giá tính khả thi (tích hợp OCPP 1.6 và 2.0.1, hạ tầng điện, pháp lý kiểm định đồng hồ điện); Kế hoạch Quản lý Dự án 9 tháng; Bảng dự toán ngân sách (gồm kinh phí mua bộ giả lập trụ sạc); Danh mục rủi ro cấp dự án. |
| Mốc 2 | 2. Thu thập và Phân tích yêu cầu (Requirement Gathering & Analysis) | BA, Product Owner, Bộ phận Kinh doanh, Kỹ thuật trạm, Đối tác thanh toán, QA | Tài liệu đặc tả yêu cầu phần mềm (SRS) bản 1.0 đã được phê duyệt (chốt chính sách giá điện, phí chiếm chỗ, xử lý mất sóng); Tài liệu yêu cầu nghiệp vụ (BRD); Danh sách câu hỏi làm rõ và biên bản rà soát yêu cầu; Kế hoạch kiểm thử tổng thể (Test Plan). |
| Mốc 3 | 3. Thiết kế hệ thống (System Design) | Kiến trúc sư hệ thống, Tech Lead, Kỹ sư cơ sở dữ liệu, Thiết kế UI/UX, QA | Tài liệu Thiết kế kiến trúc mức cao (HLD — kiến trúc microservices, Message Broker, Time-series Database); Tài liệu Thiết kế chi tiết mức thấp (LLD — cấu trúc bảng phiên sạc, sơ đồ 6 trạng thái đầu sạc, đặc tả API, công thức làm tròn kWh); Bộ điều kiện và kịch bản kiểm thử sơ bộ. |
| Mốc 4 | 4. Phát triển và Lập trình (Implementation / Coding) | Lập trình viên (Mobile, Backend, IoT/OCPP), Tech Lead, QA, DevOps | Mã nguồn ứng dụng Android/iOS, các dịch vụ máy chủ và mô-đun giao tiếp OCPP; Báo cáo phân tích tĩnh (SonarQube) và biên bản Code Review; Bộ mã nguồn Unit Test cho hàm tính cước; Môi trường Staging đã ghép nối phần mềm giả lập OCPP và 2 trụ sạc vật lý. |
| Mốc 5 | 5. Kiểm thử phần mềm (Testing) | QA Engineer, Test Lead, Kỹ sư hiệu năng/bảo mật, Nhân viên vận hành trạm (UAT), Lập trình viên | Kết quả thực thi kiểm thử (Integration, System, Performance, Security, UAT); Hệ thống báo cáo lỗi (Defect Reports — như lỗi lệch 500 VNĐ); Kết quả kiểm thử lại và kiểm thử hồi quy; Báo cáo tổng kết kiểm thử (Test Summary Report) và biên bản xác nhận đạt tiêu chí kết thúc (Exit Criteria). |
| Mốc 6 | 6. Triển khai (Deployment / Release) | DevOps, Giám đốc Kỹ thuật, Đội vận hành trạm thực địa, QA, PM | Gói cài đặt bản phát hành `v1.0`; Kế hoạch triển khai theo từng đợt (thí điểm 20 trạm nội thành); Kế hoạch quay lui khẩn cấp (Rollback Plan); Kết quả kiểm tra xác minh nhanh trên môi trường thực tế (Production Smoke Test); Tài liệu hướng dẫn vận hành. |
| Mốc 7 | 7. Vận hành và Bảo trì (Operations & Maintenance) | Đội vận hành trung tâm, Bộ phận hỗ trợ khách hàng, Lập trình viên, QA, Product Owner | Hệ thống giám sát và nhật ký vận hành 500 trạm; Các bản vá lỗi khẩn cấp (Hotfix); Các phiên bản cập nhật tương thích pháp lý/hãng xe mới; Các bản nâng cấp tính năng mới; Tài liệu và mã nguồn sau tái cấu trúc (Refactoring) kèm kết quả kiểm thử bảo trì (Maintenance Testing). |

2. Phân tích chuỗi phụ thuộc đầu vào - đầu ra giữa Mốc 2, Mốc 3 và Mốc 5

Trong vòng đời phần mềm, đầu ra của giai đoạn trước đóng vai trò là đầu vào trực tiếp và là chuẩn mực thiết kế cho giai đoạn kế tiếp. Nếu thiếu sót về quy tắc xử lý mất sóng 4G kéo dài 15 phút ở Mốc 2 không được phát hiện và bổ sung ngay từ đầu, khiếm khuyết này sẽ lan truyền theo hiệu ứng dây chuyền (Defect Propagation):

- Tác động đến sản phẩm đầu ra của Mốc 3 (Thiết kế hệ thống): Do tài liệu SRS không đề cập kịch bản mất kết nối mạng giữa phiên sạc, kiến trúc sư và lập trình viên khi xây dựng HLD và LLD sẽ mặc định thiết kế theo luồng kết nối thông suốt liên tục. Hệ quả là bản thiết kế cơ sở dữ liệu thiếu cột đánh dấu trạng thái đồng bộ lại (reconciliation), sơ đồ 6 trạng thái đầu sạc thiếu nhánh chuyển tiếp khi mất tín hiệu (offline buffering), và đặc tả API thiếu cơ chế gửi bù dữ liệu đồng hồ điện năng (Meter Values) sau khi trụ sạc kết nối lại.
- Tác động đến quá trình thực thi tại Mốc 5 (Kiểm thử phần mềm):
  - Thứ nhất, đội QA bị thiếu cơ sở kiểm thử (Test Basis) để xác định kết quả kỳ vọng đúng đắn cho tình huống rớt mạng: không thể kết luận hệ thống nên ngắt điện ngay, cho sạc tiếp rồi thu bù tiền sau, hay miễn phí khoảng mất sóng.
  - Thứ hai, nếu trong quá trình kiểm thử động (chẳng hạn qua kiểm thử thăm dò trên 2 trụ sạc thật) QA mới phát hiện ra trụ sạc bị treo hoặc tính sai tiền khi mất 4G, việc sửa chữa lúc này không chỉ là chỉnh vài dòng mã mà buộc phải quay ngược lại Mốc 2 để họp chốt nghiệp vụ, sửa lại sơ đồ trạng thái và cơ sở dữ liệu ở Mốc 3, lập trình lại ở Mốc 4 rồi kiểm thử hồi quy lại từ đầu. Chi phí nhân lực và độ trễ tiến độ sẽ tăng lên gấp nhiều lần so với việc xử lý ngay trên bản thảo SRS.

**Nhiệm vụ 2: Phân tích vai trò của Kiểm thử viên xuyên suốt SDLC (Tư duy kiểm thử sớm)**

Theo tư duy Shift-left Testing (dịch chuyển hoạt động kiểm thử về sớm trong vòng đời dự án), QA không chờ đến khi có phần mềm hoàn chỉnh ở Mốc 5 mới bắt đầu làm việc, mà đóng góp trực tiếp vào việc phòng ngừa lỗi ngay từ bốn giai đoạn đầu tiên:

Tại Mốc 1 (Lập kế hoạch và Nghiên cứu khả thi):
- Hoạt động cụ thể của QA: Tham gia ước lượng khối lượng công việc kiểm thử, đánh giá rủi ro chất lượng cấp chiến lược (đặc biệt là tính phức tạp khi hỗ trợ đồng thời 3 hãng phần cứng dùng hai chuẩn OCPP 1.6 và OCPP 2.0.1), đề xuất ngân sách trang bị phần mềm giả lập trụ sạc OCPP, thiết bị đo kiểm và bố trí 2 trụ sạc vật lý làm phòng thí nghiệm kiểm thử.
- Rủi ro được ngăn chặn: Ngăn chặn tình trạng thiếu hụt ngân sách thiết bị, thiếu môi trường thử nghiệm sát thực tế hoặc lịch trình kiểm thử bị ép quá ngắn khi dự án bước vào giai đoạn thực thi.

Tại Mốc 2 (Thu thập và Phân tích yêu cầu):
- Hoạt động cụ thể của QA: Thực hiện Static Testing (rà soát tài liệu SRS) để đánh giá tính đầy đủ, tính nhất quán và khả năng kiểm thử được (Testability); chủ động phát hiện và đặt câu hỏi Q&A với BA để chốt dứt điểm mâu thuẫn về phí chiếm chỗ (tính ngay lập tức so với miễn phí 10 phút đầu) và lấp khoảng trống quy tắc mất sóng 4G 15 phút; xây dựng Kế hoạch kiểm thử (Test Plan) và thiết lập Ma trận truy vết yêu cầu (RTM) ban đầu.
- Rủi ro được ngăn chặn: Ngăn chặn lập trình viên xây dựng sai quy tắc tài chính/nghiệp vụ, tránh tranh cãi khiếu nại với tài xế về phí chiếm chỗ và loại bỏ các yêu cầu mơ hồ không thể kiểm chứng.

Tại Mốc 3 (Thiết kế hệ thống):
- Hoạt động cụ thể của QA: Tham gia Technical Review đối với bộ tài liệu HLD và LLD; rà soát sơ đồ chuyển đổi 6 trạng thái của đầu sạc để tìm các nhánh chuyển đổi bị bỏ quên (ví dụ từ `Charging` sang `Faulted` đột ngột); kiểm tra tính chặt chẽ của công thức làm tròn điện năng tiêu thụ đến hai chữ số thập phân và cấu trúc hàng đợi tin nhắn (Message Broker); đồng thời bắt đầu thiết kế bộ điều kiện kiểm thử và kịch bản kiểm thử tích hợp/hệ thống dựa trên đặc tả API và lược đồ cơ sở dữ liệu.
- Rủi ro được ngăn chặn: Ngăn chặn sớm các lỗi sai lệch tiền cước do làm tròn số, lỗi tắc nghẽn kiến trúc khi tải cao và lỗi sót trạng thái phần cứng ngay trước khi viết dòng mã đầu tiên.

Tại Mốc 4 (Phát triển và Lập trình):
- Hoạt động cụ thể của QA: Hoàn thiện chi tiết bộ Test Cases và chuẩn bị bộ dữ liệu kiểm thử phong phú (biểu giá giờ cao điểm/thấp điểm, thẻ ngân hàng thử nghiệm hợp lệ và bị từ chối, tài khoản thành viên); phối hợp với đội kỹ thuật cấu hình hoàn chỉnh môi trường Staging kết nối bộ giả lập OCPP và 2 trụ sạc vật lý; trao đổi với lập trình viên về các điểm biên cần bổ sung vào Unit Test và chạy kiểm thử khói (Smoke Testing) sớm ngay khi từng mô-đun hoàn thiện.
- Rủi ro được ngăn chặn: Tránh tình trạng bước sang Mốc 5 nhưng môi trường Staging chưa sẵn sàng gây tắc nghẽn (Blocked), đồng thời phát hiện sớm các lỗi giao tiếp phần cứng OCPP ngay trong giai đoạn phát triển.

**Nhiệm vụ 3: Xử lý bài toán Thiết kế (HLD/LLD), Kiểm thử đa tầng và Chiến lược Triển khai**

1. Phân biệt HLD và LLD ở Mốc 3 và cách QA khai thác làm cơ sở kiểm thử ở Mốc 5

Bộ tài liệu thứ nhất — Thiết kế kiến trúc mức cao (HLD - High-Level Design):

- Đặc điểm nhận diện: Mô tả bức tranh kiến trúc tổng thể ở tầm hệ thống, bao gồm sự phân tách thành các dịch vụ độc lập (Quản lý Trụ sạc, Tính cước Thời gian thực, Thanh toán, Thông báo), cơ chế kết nối qua hàng đợi tin nhắn (Message Broker) và nền tảng cơ sở dữ liệu chuỗi thời gian (Time-series Database).
- Cách QA khai thác ở Mốc 5: Dùng làm cơ sở để thiết kế Kiểm thử tích hợp cấp hệ thống (kiểm tra luồng truyền tải dữ liệu xuyên suốt giữa các dịch vụ, cơ chế xử lý thử lại khi Message Broker tạm gián đoạn) và Kiểm thử phi chức năng (lập kịch bản kiểm thử tải 5.000 xe sạc đồng thời để đo sức chịu tải của Message Broker và Time-series Database; kiểm thử bảo mật trên các đường truyền giao tiếp giữa các dịch vụ).

Bộ tài liệu thứ hai — Thiết kế chi tiết mức thấp (LLD - Low-Level Design):

- Đặc điểm nhận diện: Đi sâu vào cấu trúc kỹ thuật chi tiết bên trong từng thành phần, bao gồm cấu trúc các bảng cơ sở dữ liệu phiên sạc, sơ đồ chuyển đổi 6 trạng thái của đầu sạc (`Available`, `Preparing`, `Charging`, `SuspendedEV`, `Finishing`, `Faulted`), định dạng chi tiết từng trường trong gói tin API và công thức làm tròn điện năng đến hai chữ số thập phân.
- Cách QA khai thác ở Mốc 5: Dùng làm cơ sở để thiết kế Kiểm thử chuyển đổi trạng thái (State Transition Testing) bao phủ cả các bước chuyển trạng thái hợp lệ và không hợp lệ giữa 6 trạng thái đầu sạc; thiết kế Kiểm thử API kiểm tra định dạng trường dữ liệu và mã lỗi trả về; áp dụng Phân tích giá trị biên cho công thức làm tròn kWh; và thực hiện Grey-box Testing bằng cách truy vấn trực tiếp bảng dữ liệu phiên sạc để đối chiếu tính nhất quán sau mỗi giao dịch.

2. Phân loại các hoạt động kiểm thử ở Mốc 5 theo Cấp độ và Loại hình kiểm thử

| Hoạt động kiểm thử tại Mốc 5 | Cấp độ kiểm thử (Test Level) | Loại hình kiểm thử (Test Type) |
| --- | --- | --- |
| Kiểm thử tích hợp API và giao thức giao tiếp hai chiều OCPP giữa trụ sạc với máy chủ | Integration Testing (Kiểm thử tích hợp) | Functional Testing (Chức năng — kiểm tra giao diện và trao đổi dữ liệu giữa các thành phần) |
| Kiểm thử toàn luồng nghiệp vụ đầu-cuối (quét QR, sạc, rút súng giữa chừng, trừ tiền, xuất hóa đơn) | System Testing (Kiểm thử hệ thống) | Functional Testing (Chức năng — kiểm tra hành vi nghiệp vụ toàn hệ thống) |
| Mô phỏng 5.000 xe sạc đồng thời vào khung giờ cao điểm 18:00 - 20:00 | System Testing (Kiểm thử hệ thống) | Non-functional Testing — Cụ thể là Performance / Load Testing (Kiểm thử hiệu năng / chịu tải) |
| Kiểm tra cơ chế ngăn chặn giả mạo gói tin báo sai số kWh tiêu thụ | System Testing / Integration Testing | Non-functional Testing — Cụ thể là Security Testing (Kiểm thử bảo mật) |
| Nhân viên vận hành trạm chạy thử nghiệm trực tiếp trên xe điện thật | Acceptance Testing — Cụ thể là UAT (Kiểm thử chấp nhận người dùng) | Functional Testing (kết hợp xác nhận tính sẵn sàng vận hành thực tế — Validation) |
| Kiểm tra lại lỗi làm tròn lệch 500 VNĐ ở mốc giao giờ sau khi lập trình viên sửa | System Testing (hoặc cấp độ nơi lỗi phát sinh) | Confirmation Testing / Re-testing (Kiểm thử liên quan đến thay đổi) |
| Chạy kiểm tra toàn bộ luồng tính tiền sau khi vá lỗi làm tròn 500 VNĐ | System Testing | Regression Testing (Kiểm thử hồi quy — Kiểm thử liên quan đến thay đổi) |

3. Quy trình triển khai an toàn cho mạng lưới 500 trạm sạc ở Mốc 6

Lý do lựa chọn chiến lược triển khai theo từng đợt (Phased/Canary Rollout) thay vì triển khai đồng loạt (Big Bang):
- Hệ thống VoltGrid kết nối phần mềm với hạ tầng vật lý phức tạp ngoài thực địa (ba nhà sản xuất trụ sạc khác nhau, điều kiện sóng viễn thông 4G và độ ổn định điện lưới khác nhau ở từng khu vực). Môi trường Staging với bộ giả lập và 2 trụ sạc mẫu không thể tái hiện 100% mọi biến động thực địa.
- Nếu triển khai đồng loạt cho toàn bộ 500 trạm trong một đêm, chỉ một lỗi cấu hình đường truyền hoặc lỗi khóa chốt súng sạc sẽ ngay lập tức gây tê liệt toàn mạng lưới, làm hàng nghìn tài xế bị kẹt xe và khủng hoảng uy tín doanh nghiệp. Ngược lại, triển khai thí điểm trước tại 20 trạm nội thành có kỹ thuật viên túc trực giúp khoanh vùng phạm vi rủi ro (giảm thiểu tác động diện rộng), dễ dàng thu thập dữ liệu vận hành thực tế để tinh chỉnh trước khi mở rộng dần sang các cụm 100 trạm và toàn bộ 500 trạm.

Bốn hạng mục trọng yếu trong bộ Production Smoke Test trên 20 trạm thí điểm:
- Kiểm tra đồng bộ trạng thái trụ sạc và kết nối OCPP trực tiếp: Xác nhận cả trụ sạc chuẩn OCPP 1.6 và OCPP 2.0.1 tại 20 trạm đều duy trì kết nối ổn định với máy chủ Production và hiển thị đúng trạng thái `Available` trên bản đồ ứng dụng tài xế.
- Thực hiện một phiên sạc thật ngắn trên xe điện: Quét mã QR trên trụ để khởi động sạc, quan sát chỉ số công suất và kWh cập nhật theo thời gian thực trên ứng dụng, bấm dừng sạc và xác nhận súng sạc mở khóa vật lý an toàn.
- Xác minh luồng thanh toán thật và hóa đơn điện tử: Kiểm tra trừ tiền chính xác qua cổng thanh toán thực tế với đúng đơn giá khung giờ hiện hành, ghi nhận lịch sử phiên sạc và phát hành hóa đơn điện tử hợp lệ.
- Kiểm tra khả năng giám sát và điều khiển khẩn cấp từ Cổng quản trị: Xác nhận nhân viên trung tâm điều hành theo dõi được thông số phiên sạc và thực hiện thành công lệnh dừng sạc khẩn cấp hoặc khởi động lại trụ từ xa.

Điều kiện kích hoạt kế hoạch quay lui (Rollback Plan):
- Phát sinh sự cố an toàn phần cứng hoặc vận hành nghiêm trọng: tỷ lệ phiên sạc bị kẹt chốt súng không mở khóa được hoặc lỗi mất điều khiển trụ sạc vượt ngưỡng an toàn (hoặc có bất kỳ ca kẹt xe hàng loạt nào không thể khắc phục từ xa).
- Lỗi giao tiếp diện rộng: quá 5% số trụ thí điểm (hoặc toàn bộ nhóm trụ thuộc một hãng sản xuất cụ thể) mất kết nối OCPP không tự phục hồi được với máy chủ trung tâm.
- Lỗi nghiêm trọng về tài chính và thanh toán: hệ thống tính sai cước điện năng hàng loạt, trừ tiền trùng lặp hoặc tỷ lệ giao dịch thanh toán thất bại tăng đột biến so với mức bình thường.

**Nhiệm vụ 4: Phân loại bốn hoạt động Bảo trì và thiết kế chiến lược kiểm thử bảo trì (Maintenance Testing)**

1. Phân loại bốn đầu việc ở Mốc 7 theo chuẩn kỹ thuật phần mềm

| Đầu việc | Loại hình bảo trì tương ứng | Căn cứ phân loại |
| --- | --- | --- |
| Đầu việc 7A (Sửa gấp lỗi sụt điện 3 giây làm phần mềm kẹt trạng thái `Charging` và tính tiền sai) | Corrective Maintenance (Bảo trì khắc phục) | Nhằm khắc phục một khiếm khuyết vận hành thực tế (lỗi sản phẩm) được phát hiện sau khi hệ thống đã đi vào hoạt động trên môi trường Production. |
| Đầu việc 7B (Cập nhật định dạng hóa đơn điện tử theo quy chuẩn pháp lý mới và tham số OCPP cho hãng xe điện mới) | Adaptive Maintenance (Bảo trì thích nghi) | Phần mềm cũ không bị lỗi chức năng nội tại, nhưng cần điều chỉnh để thích ứng với những thay đổi từ môi trường bên ngoài (quy định pháp luật mới và đối tác phần cứng/hệ sinh thái mới). |
| Đầu việc 7C (Bổ sung tính năng đặt lịch giữ trụ trước 15 phút và bản đồ tiện ích xung quanh theo khảo sát tài xế) | Perfective Maintenance (Bảo trì hoàn thiện) | Nhằm mở rộng chức năng mới, cải tiến trải nghiệm người dùng và gia tăng giá trị kinh doanh dựa trên phản hồi từ thực tế sử dụng. |
| Đầu việc 7D (Tái cấu trúc mã đồng bộ cước cũ và tối ưu chỉ mục cơ sở dữ liệu trước khi tăng lên 2.000 trạm) | Preventive Maintenance (Bảo trì phòng ngừa) | Chủ động cải thiện cấu trúc kỹ thuật bên trong (tối ưu hiệu năng và khả năng bảo trì) khi chưa xảy ra sự cố, nhằm ngăn ngừa nguy cơ nghẽn cổ chai trong tương lai khi quy mô tăng gấp bốn lần. |

2. Chiến lược Maintenance Testing cho Đầu việc 7A và Đầu việc 7D

Theo giáo trình ISTQB Foundation Level, hai trụ cột của Maintenance Testing là: (1) kiểm thử phần thay đổi mới/vừa sửa và (2) thực hiện Phân tích tác động (Impact Analysis) để quyết định phạm vi Regression Testing lên phần còn lại của hệ thống. Do Đầu việc 7A và Đầu việc 7D có bản chất khác hẳn nhau, chiến lược kiểm thử cũng phải thiết kế tương ứng:

Chiến lược kiểm thử cho Đầu việc 7A (Corrective Maintenance — Bản vá khẩn cấp)

- Phân tích tác động (Impact Analysis): Tập trung phạm vi hẹp và sâu vào mô-đun quản lý trạng thái đầu sạc (`Charging`, `Faulted`, `SuspendedEV`, `Finishing`), cơ chế kiểm tra nhịp kết nối (Heartbeat/Timeout) của giao thức OCPP 1.6 và 2.0.1, và bộ đếm thời gian kết thúc phiên sạc của dịch vụ Tính cước.
- Kiểm thử trọng tâm:
- Thực hiện Confirmation Testing (Re-testing): tái hiện chính xác tình huống sụt nguồn điện lưới 3 giây rồi có điện lại trên cả trụ sạc giả lập và trụ sạc vật lý thật, xác minh phần mềm nhận diện đúng sự cố mất nguồn, chuyển trạng thái an toàn (không kẹt `Charging`), cho phép tài xế kết thúc phiên trên ứng dụng và chốt tiền đúng đến thời điểm mất điện.
- Thực hiện Sanity Testing xung quanh các biến thể ngoại lệ lân cận: thử sụt nguồn trong khoảng thời gian ngắn hơn hoặc dài hơn (1 giây, 10 giây, 5 phút), sụt nguồn ở các trạng thái khác như đang `Preparing` hoặc `Finishing`, và xác minh hành vi đồng bộ với cả hai chuẩn OCPP.
- Phạm vi Regression Testing: Thực hiện Targeted Regression Testing (hồi quy có mục tiêu) tập trung vào các luồng khởi động sạc, sạc bình thường đến 100%, rút súng sạc chủ động, tính phí chiếm chỗ và trừ tiền thanh toán, nhằm đảm bảo bản vá khẩn cấp không làm gián đoạn nhầm các phiên sạc đang hoạt động ổn định khi mạng chỉ dao động nhẹ.

Chiến lược kiểm thử cho Đầu việc 7D (Preventive Maintenance — Tái cấu trúc mã và tối ưu cơ sở dữ liệu)

- Phân tích tác động (Impact Analysis): Phạm vi tác động rất rộng trên toàn tầng lưu trữ dữ liệu và tầng đồng bộ cước — ảnh hưởng trực tiếp đến dịch vụ Tính cước Thời gian thực, Lịch sử phiên sạc trên ứng dụng tài xế, Cổng quản trị đối soát doanh thu và hệ thống báo cáo thống kê.
- Kiểm thử trọng tâm:
- Ưu tiên hàng đầu Non-functional Testing (Performance, Load và Stress Testing): xây dựng kịch bản mô phỏng quy mô mục tiêu 2.000 trạm sạc (gấp 4 lần tải hiện tại) kèm khối lượng bản ghi lịch sử cơ sở dữ liệu cực lớn để đo thời gian phản hồi truy vấn, mức tiêu thụ tài nguyên máy chủ và tốc độ ghi dữ liệu (đặc biệt lưu ý việc thêm chỉ mục cơ sở dữ liệu có thể giúp tăng tốc độ đọc nhưng lại làm chậm thao tác ghi đồng thời).
- Kiểm tra tính toàn vẹn dữ liệu (Data Integrity & Migration Testing): xác minh quá trình đánh lại chỉ mục cơ sở dữ liệu không làm mất mát, sai lệch hay khóa cứng bảng dữ liệu lịch sử phiên sạc đang lưu trữ.
- Phạm vi Regression Testing: Vì nguyên tắc cốt lõi của tái cấu trúc mã nguồn (Refactoring) là thay đổi cấu trúc bên trong nhưng phải giữ nguyên 100% hành vi nghiệp vụ bên ngoài, đội ngũ bắt buộc phải triển khai Full Regression Testing (hoặc hồi quy diện rộng trên toàn bộ các phân hệ liên quan đến phiên sạc, tính cước và đối soát), ưu tiên kết hợp tối đa bộ kiểm thử hồi quy tự động (API và UI) để phát hiện sớm mọi sai lệch âm thầm về công thức tính tiền hay đồng bộ dữ liệu trước khi triển khai chính thức.

### Common Software Development Models

#### Nhận diện mô hình phát triển phần mềm qua bối cảnh dự án thực tế

Bốn dự án phần mềm dưới đây đang áp dụng bốn mô hình phát triển khác nhau:

- **Dự án A:** Xây dựng phần mềm điều khiển hệ thống phanh điện tử cho dòng ô tô mới. Toàn bộ đặc tả kỹ thuật, tiêu chuẩn an toàn ngành ô tô và kiến trúc hệ thống đã được chuẩn hóa chặt chẽ ngay từ đầu. Đội ngũ thiết kế sơ đồ tương ứng trực tiếp từng tầng đặc tả yêu cầu hệ thống với **Acceptance Testing**, thiết kế kiến trúc với **System Testing**, thiết kế chi tiết thành phần với **Integration/Component Testing** và mã nguồn với **Unit Testing**.
- **Dự án B:** Phát triển ứng dụng đặt lịch khám nha khoa cho một chuỗi phòng khám mới mở. Chủ phòng khám chưa hình dung hết mọi luồng đặt lịch, nhắc hẹn và quản lý hồ sơ bệnh án ngay từ đầu nên mong muốn đội ngũ chia dự án thành từng chu kỳ ngắn (`2` tuần/Sprint), mỗi chu kỳ bàn giao một phần chức năng hoàn chỉnh có thể dùng thử được, cập nhật **Product Backlog** theo phản hồi thực tế và tổ chức họp **Sprint Review** cũng như **Sprint Retrospective** cuối mỗi chu kỳ.
- **Dự án C:** Xây dựng hệ thống quản lý hồ sơ lưu trữ hành chính theo quy định pháp luật cố định suốt nhiều năm, có bộ tài liệu yêu cầu chi tiết được phê duyệt ngay từ đầu và ít khả năng thay đổi. Dự án đi lần lượt từng bước khép kín từ thu thập yêu cầu, thiết kế, lập trình, kiểm thử rồi mới triển khai; giai đoạn kiểm thử chỉ bắt đầu tập trung sau khi toàn bộ mã nguồn của các giai đoạn trước đã hoàn tất.
- **Dự án D:** Phát triển một phần mềm tính toán lộ trình logistics và quản lý kho. Nhóm dự án chọn cách xây dựng qua nhiều vòng lặp (Iterations): vòng lặp `1` làm bản lõi cơ bản nhất để chạy thử luồng chính, vòng lặp `2` mở rộng thêm quy tắc tính toán và xử lý dữ liệu, vòng lặp `3` hoàn thiện sâu hơn dựa trên kết quả kiểm thử và đánh giá của các vòng trước đó.

Yêu cầu:

1. Hãy xác định mỗi dự án (**A**, **B**, **C**, **D**) đang áp dụng mô hình nào trong bốn mô hình: **Waterfall**, **V-Model**, **Iterative** và **Agile/Scrum**.
2. Nêu rõ dấu hiệu nhận biết đặc trưng trong từng bối cảnh giúp bạn đưa ra kết luận đó.

---

::: info INFO
Mô hình phát triển phần mềm (**Software Development Lifecycle Model**) xác định cách thức các hoạt động phân tích, thiết kế, xây dựng, kiểm thử và triển khai được tổ chức và liên kết với nhau xuyên suốt vòng đời dự án. Mỗi mô hình có đặc trưng riêng về luồng tiến độ, cách xử lý thay đổi yêu cầu và thời điểm thực hiện kiểm thử:

1. **Waterfall (Mô hình thác nước):**

- **Đặc trưng:** Các giai đoạn (Phân tích yêu cầu $\rightarrow$ Thiết kế $\rightarrow$ Lập trình $\rightarrow$ Kiểm thử $\rightarrow$ Triển khai $\rightarrow$ Bảo trì) diễn ra **tuần tự theo từng bậc**, giai đoạn sau chỉ bắt đầu khi giai đoạn trước đã hoàn tất và chốt sản phẩm đầu ra.
- **Phù hợp & Hạn chế:** Phù hợp khi yêu cầu rất rõ ràng, ít thay đổi ngay từ đầu; kém linh hoạt khi yêu cầu thay đổi giữa chừng và hoạt động kiểm thử thường bị dồn về cuối chu kỳ phát triển.

2. **V-Model (Mô hình chữ V):**

- **Đặc trưng:** Là sự phát triển có cấu trúc từ mô hình tuần tự, trong đó nhánh bên trái thể hiện các giai đoạn phát triển (Phân tích yêu cầu $\rightarrow$ Thiết kế hệ thống $\rightarrow$ Thiết kế kiến trúc/chi tiết $\rightarrow$ Lập trình) và nhánh bên phải thể hiện các cấp độ kiểm thử tương ứng theo chiều đi lên (**Unit Testing $\leftrightarrow$ Component/Integration Testing $\leftrightarrow$ System Testing $\leftrightarrow$ Acceptance Testing**).
- **Điểm mạnh cốt lõi:** Nhấn mạnh sự tương ứng trực tiếp giữa từng giai đoạn phát triển và cấp độ kiểm thử tương ứng, giúp định hướng thiết kế kiểm thử sớm dựa trên từng tầng tài liệu đặc tả/thiết kế.

3. **Iterative (Mô hình lặp):**

- **Đặc trưng:** Hệ thống được xây dựng và hoàn thiện qua nhiều **vòng lặp (iterations)** liên tiếp. Mỗi vòng lặp phát triển một phần tính năng hoặc hoàn thiện dần qua từng phiên bản, sau mỗi vòng lặp đều có đánh giá/kiểm thử và phản hồi để định hướng vòng lặp kế tiếp.
- **Điểm mạnh cốt lõi:** Cho phép phát hiện rủi ro sớm qua từng vòng lặp, dễ tiếp thu phản hồi dần dần và giảm áp lực dồn toàn bộ khối lượng vào một lần bàn giao duy nhất ở cuối dự án.

4. **Agile/Scrum (Mô hình linh hoạt/Khung làm việc Scrum):**

- **Đặc trưng:** Phát triển gia tăng và lặp lại theo từng chu kỳ ngắn cố định gọi là **Sprint** (thường từ `1` đến `4` tuần), ưu tiên giao phần mềm hoạt động được sớm và thường xuyên, thích ứng linh hoạt với sự thay đổi của yêu cầu/thị trường, đề cao sự cộng tác liên chức năng (**Cross-functional Team**) và phản hồi liên tục.
- **Trong Scrum:** Có các vai trò cốt lõi (**Product Owner — PO**, **Scrum Master — SM**, **Developers** — bao gồm cả thành viên làm phát triển và kiểm thử), các sự kiện (**Sprint Planning**, **Daily Scrum**, **Sprint Review**, **Sprint Retrospective**) và các hiện vật (**Product Backlog**, **Sprint Backlog**, **Increment**). Trong Sprint, hoạt động kiểm thử diễn ra liên tục song song với việc phát triển để từng **Increment** đạt tiêu chuẩn chất lượng (**Definition of Done — DoD**).
:::

1. Mỗi mô hình vòng đời phát triển phần mềm (**SDLC Model**) có cấu trúc tổ chức giai đoạn và cách thức triển khai kiểm thử riêng biệt:

- **Dự án A** (Phần mềm điều khiển hệ thống phanh điện tử ô tô — đối xứng trực tiếp từng tầng đặc tả yêu cầu với Acceptance Testing, thiết kế kiến trúc với System Testing, thiết kế chi tiết thành phần với Integration/Component Testing và mã nguồn với Unit Testing): Áp dụng **V-Model (Mô hình chữ V)**.
- **Dự án B** (Ứng dụng đặt lịch khám nha khoa — chia thành chu kỳ ngắn `2` tuần/Sprint, mỗi chu kỳ bàn giao phần chức năng dùng thử được, cập nhật Product Backlog theo phản hồi và họp Sprint Review, Sprint Retrospective): Áp dụng **Agile/Scrum**.
- **Dự án C** (Hệ thống quản lý hồ sơ lưu trữ hành chính theo quy định cố định — đi lần lượt từng bước khép kín từ yêu cầu, thiết kế, lập trình rồi mới tập trung kiểm thử sau khi toàn bộ mã nguồn hoàn tất): Áp dụng **Waterfall (Mô hình thác nước)**.
- **Dự án D** (Phần mềm tính toán lộ trình logistics và quản lý kho — xây dựng qua nhiều vòng lặp liên tiếp, mở rộng và hoàn thiện dần qua từng phiên bản dựa trên kết quả kiểm thử và đánh giá các vòng trước): Áp dụng **Iterative (Mô hình lặp)**.

2. Dấu hiệu nhận biết đặc trưng trong từng bối cảnh

- **V-Model (Dự án A):** Điểm nhận diện cốt lõi là **sự tương ứng đối xứng một-một (1-1)** giữa các hoạt động phát triển ở nhánh bên trái và các cấp độ kiểm thử ở nhánh bên phải, thường được ưu tiên trong các hệ thống yêu cầu độ an toàn và tuân thủ nghiêm ngặt (như công nghiệp ô tô, y tế, hàng không).
- **Agile/Scrum (Dự án B):** Dấu hiệu đặc trưng là sự xuất hiện của các **Sprint ngắn cố định (`2` tuần)**, các hiện vật đặc thù (**Product Backlog**), các sự kiện kiểm tra và thích nghi (**Sprint Review**, **Sprint Retrospective**) cùng khả năng đón nhận thay đổi yêu cầu liên tục từ khách hàng.
- **Waterfall (Dự án C):** Dấu hiệu nhận biết là **tính tuần tự khép kín** giữa các giai đoạn (giai đoạn sau chỉ bắt đầu khi giai đoạn trước hoàn tất) và hoạt động kiểm thử động tập trung ở giai đoạn cuối sau khi lập trình xong toàn bộ.
- **Iterative (Dự án D):** Dấu hiệu nhận diện là việc **chia nhỏ quá trình phát triển thành nhiều vòng lặp (Iterations)** nối tiếp nhau; mỗi vòng lặp đều bao gồm thiết kế, lập trình, kiểm thử và đánh giá để tinh chỉnh, mở rộng dần sản phẩm qua từng phiên bản.

#### Phân tích sự tương ứng giữa giai đoạn phát triển và cấp độ kiểm thử trong V-Model

Một dự án xây dựng phần mềm điều khiển hệ thống kiểm soát ra vào tự động bằng thẻ từ và nhận diện khuôn mặt tại các tòa nhà văn phòng đang áp dụng **V-Model**.

- Ở nhánh bên trái của mô hình chữ V, nhóm dự án thực hiện lần lượt: **Phân tích yêu cầu hệ thống (System Requirements Analysis)** $\rightarrow$ **Thiết kế kiến trúc hệ thống (System Architectural Design)** $\rightarrow$ **Thiết kế chi tiết thành phần (Component/Module Design)** $\rightarrow$ **Lập trình (Coding)**.
- Ở nhánh bên phải, nhóm dự án triển khai các cấp độ kiểm thử tương ứng: **Unit/Component Testing**, **Integration Testing**, **System Testing** và **Acceptance Testing**.

Yêu cầu:

1. Hãy ghép nối từng giai đoạn ở nhánh bên trái của **V-Model** với **cấp độ kiểm thử tương ứng** ở nhánh bên phải và giải thích tại sao sự ghép nối này lại mang tính chất đối xứng theo đặc tả/thiết kế.
2. Nếu dự án làm qua loa bước **Thiết kế chi tiết thành phần** ở nhánh bên trái, cấp độ kiểm thử nào ở nhánh bên phải sẽ gặp khó khăn lớn nhất trong việc xác định căn cứ kiểm thử và thiết kế kịch bản? Giải thích lý do.

---

1. Mô hình chữ V (**V-Model**) thể hiện nguyên lý **Kiểm thử sớm (Early Testing)**: mỗi giai đoạn ở nhánh bên trái tạo ra cơ sở kiểm thử (**Test Basis**) trực tiếp cho cấp độ kiểm thử tương ứng ở nhánh bên phải:

| Giai đoạn phát triển (Nhánh bên trái) | Cấp độ kiểm thử tương ứng (Nhánh bên phải) | Giải thích sự tương ứng và cơ sở kiểm thử (Test Basis) |
| --- | --- | --- |
| **1. Phân tích yêu cầu hệ thống** *(System Requirements Analysis)* | **Acceptance Testing** *(Kiểm thử chấp nhận)* | Dựa trên tài liệu đặc tả yêu cầu nghiệp vụ/người dùng và tiêu chí chấp nhận để xác minh hệ thống đáp ứng đúng nhu cầu vận hành thực tế của tòa nhà và người dùng cuối. |
| **2. Thiết kế kiến trúc hệ thống** *(System Architectural Design/HLD)* | **System Testing** *(Kiểm thử hệ thống)* | Dựa trên kiến trúc tổng thể hệ thống, đặc tả yêu cầu hệ thống (SRS) và yêu cầu phi chức năng để kiểm tra toàn bộ hệ thống kiểm soát ra vào đầu-cuối (kết nối đầu đọc thẻ, camera nhận diện, máy chủ). |
| **3. Thiết kế chi tiết thành phần** *(Component/Module Design/LLD)* | **Integration Testing** *(Kiểm thử tích hợp — Component Integration)* | Dựa trên thiết kế giao diện giữa các mô-đun, cấu trúc dữ liệu trao đổi và giao thức giao tiếp để kiểm tra sự tương tác giữa mô-đun đọc thẻ từ, mô-đun nhận diện khuôn mặt và cơ sở dữ liệu phân quyền. |
| **4. Lập trình** *(Coding/Implementation)* | **Unit/Component Testing** *(Kiểm thử đơn vị thành phần)* | Dựa trên mã nguồn và đặc tả chi tiết từng hàm/lớp để kiểm tra logic nội tại của từng đơn vị mã nguồn riêng lẻ trước khi ghép nối. |

*(Lưu ý: Tùy theo cách phân tầng chi tiết của từng tài liệu V-Model, **Thiết kế chi tiết thành phần** cũng là cơ sở trực tiếp cho **Unit/Component Testing**, trong khi **Thiết kế kiến trúc/giao diện mô-đun** là cơ sở cho **Integration Testing**).*

2. Nếu dự án làm qua loa bước **Thiết kế chi tiết thành phần** (và thiết kế giao diện chi tiết giữa các thành phần) ở nhánh bên trái, thì ở nhánh bên phải:

* **Unit/Component Testing** và **Integration Testing** sẽ gặp khó khăn lớn nhất trong việc xác định căn cứ kiểm thử (**Test Basis**) và thiết kế kịch bản.
* **Lý do:** Khi thiếu tài liệu thiết kế chi tiết quy định rõ đầu vào, đầu ra, kiểu dữ liệu, điều kiện biên, mã lỗi trả về và giao thức trao đổi giữa các mô-đun, người viết kiểm thử không có chuẩn đối chiếu khách quan để biết hành vi như thế nào là đúng hay sai. Lập trình viên và kiểm thử viên buộc phải tự suy đoán logic, dẫn đến nguy cơ bỏ sót các trường hợp ngoại lệ hoặc viết kịch bản kiểm thử lệch nhau giữa các thành phần.

#### Vận dụng tư duy Agile/Scrum vào quy trình kiểm thử trong từng Sprint

Bạn là thành viên tham gia kiểm thử trong một nhóm **Scrum** (`Sprint` kéo dài `2` tuần) phát triển ứng dụng quản lý chi tiêu nhóm cho bạn bè và gia đình.

- Trong **Sprint Planning**, nhóm thống nhất đưa vào **Sprint Backlog** hạng mục (**User Story**): *"Người dùng có thể tạo nhóm chi tiêu, thêm thành viên qua email, ghi nhận khoản chi chia đều hoặc chia theo tỷ lệ phần trăm và xem số dư nợ/phải thu của từng người."*
- Nhóm đã thống nhất **Definition of Done (DoD)** cho mỗi User Story gồm: mã nguồn được kiểm tra chéo (Code Review), có Unit Test đạt chuẩn, đã kiểm thử chức năng và các điều kiện biên/ngoại lệ trên môi trường test, không còn lỗi mức độ cao/trung bình chưa xử lý và đã cập nhật tài liệu cần thiết.
- Đến ngày thứ `8` của Sprint (còn `2` ngày nữa là kết thúc Sprint), lập trình viên mới bàn giao tính năng "Chia theo tỷ lệ phần trăm" nhưng vẫn còn lỗi làm tròn số khi tổng tỷ lệ phần trăm không bằng `100%`.

Yêu cầu:

1. Dựa trên **Definition of Done (DoD)** của nhóm, User Story này có được coi là **Done** để đưa vào **Increment** bàn giao tại **Sprint Review** cuối Sprint hay không? Vì sao?
2. Trong bối cảnh **Agile/Scrum**, hãy nêu vai trò của các sự kiện như **Daily Scrum** và **Sprint Retrospective** đối với việc phối hợp kiểm thử và cải tiến chất lượng qua các Sprint.

---

1. Đánh giá trạng thái của User Story theo Definition of Done (DoD)

Dựa trên **Definition of Done (DoD)** mà nhóm Scrum đã thống nhất, User Story này **KHÔNG được coi là Done** và **không đủ điều kiện đưa vào Increment** để bàn giao tại **Sprint Review** cuối Sprint.

- Trong **Scrum**, **Definition of Done (DoD)** là cam kết chất lượng chính thức và minh bạch đối với **Increment** (phần tăng trưởng sản phẩm). Một hạng mục trong **Sprint Backlog** chỉ được coi là hoàn thành (Done) khi thỏa mãn đầy đủ mọi tiêu chí trong DoD.
- Trong tình huống này, chức năng "Chia theo tỷ lệ phần trăm" mới bàn giao vào ngày thứ `8`, chưa hoàn tất kiểm thử đầy đủ các điều kiện biên/ngoại lệ và vẫn đang tồn tại lỗi nghiệp vụ tính toán (làm tròn số khi tổng tỷ lệ phần trăm khác `100%`). Do đó, hạng mục này vi phạm trực tiếp tiêu chí *"đã kiểm thử chức năng và các điều kiện biên/ngoại lệ, không còn lỗi mức độ cao/trung bình chưa xử lý"* trong DoD.
- Nếu chưa kịp sửa và kiểm thử lại hoàn chỉnh trước khi kết thúc Sprint, nhóm cần minh bạch trạng thái với **Product Owner (PO)** để đưa phần việc chưa hoàn thành quay lại **Product Backlog** và xem xét ưu tiên lại cho Sprint tiếp theo, tuyệt đối không hạ thấp tiêu chuẩn chất lượng của DoD.

2. Vai trò của Daily Scrum và Sprint Retrospective đối với kiểm thử và chất lượng

**Daily Scrum (Họp đứng hằng ngày — tối đa 15 phút):**

- Giúp đồng bộ tiến độ kiểm thử và phát triển theo từng ngày trong Sprint, phát hiện sớm các điểm nghẽn (**impediments**) như chậm bàn giao tính năng để kiểm thử (như việc dồn sang ngày thứ `8` của Sprint), thiếu môi trường test hoặc cần làm rõ tiêu chí chấp nhận (**Acceptance Criteria**) với PO ngay lập tức.
- Tạo sự phối hợp chặt chẽ giữa thành viên lập trình và thành viên kiểm thử để chia nhỏ công việc, bàn giao kiểm thử cuốn chiếu từng phần thay vì dồn ứ vào hai ngày cuối Sprint.

**Sprint Retrospective (Họp cải tiến cuối Sprint):**

- Là dịp để cả nhóm cùng nhìn lại quy trình làm việc, sự phối hợp giữa phát triển và kiểm thử, công cụ và chất lượng trong Sprint vừa qua.
- Từ sự cố bàn giao muộn vào ngày thứ `8` và lỗi làm tròn tỷ lệ phần trăm, nhóm có thể thống nhất các hành động cải tiến cụ thể cho Sprint sau (ví dụ: quy định chia nhỏ User Story hơn, bàn giao kiểm thử sớm từ giữa Sprint, bổ sung kiểm thử tự động cho các công thức chia tiền và rà soát kỹ điều kiện biên ngay từ buổi làm rõ yêu cầu).

#### Lựa chọn và so sánh mô hình phát triển theo đặc điểm thay đổi yêu cầu và rủi ro

Bạn là người tư vấn quy trình cho hai dự án phần mềm có đặc thù trái ngược nhau:

- **Dự án 1:** Phát triển một nền tảng mạng xã hội/ứng dụng đặt dịch vụ tại nhà cho thị trường tiêu dùng mới, nơi hành vi người dùng và các tính năng ưu tiên có thể thay đổi liên tục sau từng đợt ra mắt và phản hồi thị trường.
- **Dự án 2:** Xây dựng phần mềm quản lý hồ sơ đấu thầu và tính toán chi phí xây dựng hạ tầng theo bộ quy định pháp luật và định mức kỹ thuật cố định, được quy định rõ ràng từ đầu trong hợp đồng dự án.

Yêu cầu:

1. Hãy lập bảng so sánh giữa **Waterfall** và **Agile/Scrum** theo **4 tiêu chí**: (a) Khả năng thích ứng khi yêu cầu thay đổi, (b) Chu kỳ bàn giao sản phẩm có thể sử dụng được, (c) Cách thức lập kế hoạch và kiểm thử, (d) Mức độ phù hợp với **Dự án 1** và **Dự án 2**.
2. Dựa trên bảng so sánh, hãy tư vấn mô hình phù hợp nhất cho từng dự án (`Dự án 1` và `Dự án 2`) và giải thích lý do.

---

1. Bảng so sánh giữa Waterfall và Agile/Scrum

| Tiêu chí so sánh | Waterfall (Mô hình thác nước) | Agile/Scrum (Mô hình linh hoạt) |
| --- | --- | --- |
| **(a) Khả năng thích ứng khi yêu cầu thay đổi** | **Thấp/Kém linh hoạt.** Yêu cầu được chốt cố định ở giai đoạn đầu; việc thay đổi yêu cầu ở các giai đoạn sau thường đòi hỏi quy trình phê duyệt phức tạp, tốn kém chi phí và dễ làm trễ toàn bộ kế hoạch. | **Rất cao.** Chào đón sự thay đổi yêu cầu ngay cả ở giai đoạn muộn thông qua việc cập nhật và sắp xếp lại độ ưu tiên trong **Product Backlog** trước mỗi Sprint. |
| **(b) Chu kỳ bàn giao sản phẩm sử dụng được** | **Bàn giao một lần duy nhất ở cuối dự án** sau khi toàn bộ các giai đoạn phân tích, thiết kế, lập trình và kiểm thử hoàn tất. | **Bàn giao liên tục và gia tăng theo từng chu kỳ ngắn (Sprint từ `1 - 4` tuần)**; sau mỗi Sprint đều có một **Increment** hoạt động được và đạt chuẩn chất lượng. |
| **(c) Cách thức lập kế hoạch và kiểm thử** | Lập kế hoạch tổng thể chi tiết ngay từ đầu; kiểm thử động chủ yếu thực hiện ở một giai đoạn riêng biệt sau khi lập trình xong toàn bộ hệ thống. | Lập kế hoạch thích ứng theo từng Sprint; kiểm thử diễn ra liên tục và song song với lập trình trong mọi Sprint, kết hợp chặt chẽ kiểm thử hồi quy tự động và phối hợp liên chức năng. |
| **(d) Mức độ phù hợp với Dự án 1 và Dự án 2** | Phù hợp với **Dự án 2** (yêu cầu pháp lý và định mức kỹ thuật cố định, ít biến động). | Phù hợp với **Dự án 1** (thị trường tiêu dùng mới, hành vi người dùng và tính năng ưu tiên biến động liên tục). |

2. Tư vấn mô hình phù hợp nhất cho từng dự án

**Đối với Dự án 1 (Nền tảng mạng xã hội/ứng dụng đặt dịch vụ tại nhà cho thị trường tiêu dùng mới):**

* **Mô hình tư vấn:** **Agile/Scrum**.
* **Lý do:** Thị trường tiêu dùng mới có mức độ bất định cao, nhu cầu người dùng thay đổi nhanh sau mỗi lần trải nghiệm thực tế. Agile/Scrum cho phép đội ngũ tung ra phiên bản sản phẩm khả dụng tối thiểu (**MVP**) sớm qua các Sprint ngắn, thu thập phản hồi thực tế từ người dùng tại **Sprint Review** và liên tục điều chỉnh tính năng ưu tiên ở Sprint kế tiếp mà không bị trói buộc bởi một bản kế hoạch cứng nhắc từ đầu.


**Đối với Dự án 2 (Phần mềm quản lý hồ sơ đấu thầu và tính toán chi phí xây dựng hạ tầng theo quy định pháp luật cố định):**

- **Mô hình tư vấn:** **Waterfall** *(hoặc **V-Model** để tăng cường tính đối xứng kiểm thử theo từng tầng đặc tả)*.
- **Lý do:** Toàn bộ quy tắc nghiệp vụ, công thức tính toán định mức và quy định pháp lý đã được xác định rõ ràng, ổn định ngay trong hợp đồng từ đầu dự án và ít có khả năng thay đổi giữa chừng. Việc áp dụng quy trình tuần tự có cấu trúc rõ ràng giúp lập kế hoạch nguồn lực chính xác, dễ kiểm soát hồ sơ nghiệm thu theo từng mốc hợp đồng và đảm bảo tính tuân thủ cao.

## Software Testing Life Cycle (STLC)

### Standard Stages of a Testing Process

#### Nhận diện giai đoạn STLC và Sản phẩm đầu ra (Deliverables)

Trong một dự án xây dựng hệ thống **Quản lý đặt lịch và thanh toán học phí cho trung tâm ngoại ngữ**, đội ngũ kiểm thử đang triển khai các hoạt động sau đây:

- **Hoạt động 1:** Chuyên viên kiểm thử đọc tài liệu đặc tả yêu cầu tính năng "Giảm học phí khi đăng ký sớm trước ngày khai giảng 15 ngày và đóng theo khóa 3 tháng", nhận thấy tài liệu chưa nêu rõ cách xử lý khi học viên chuyển sang lớp khác sau khi đã đóng tiền, nên ghi nhận câu hỏi gửi BA và lập bảng ước lượng thời gian, nhân sự, tiêu chí ra quyết định phát hành cho toàn bộ đợt kiểm thử.
- **Hoạt động 2:** Kiểm thử viên xây dựng danh sách các điều kiện kiểm thử (như ngày đăng ký trước mốc 15 ngày, đúng mốc 15 ngày, sau mốc 15 ngày; gói 1 tháng vs. 3 tháng; học viên cũ vs. học viên mới), sau đó viết chi tiết từng bộ dữ liệu đầu vào, các bước thực hiện và kết quả kỳ vọng cho từng kịch bản.
- **Hoạt động 3:** Sau khi kết thúc đợt kiểm thử phiên bản `v1.0`, nhóm kiểm thử đối chiếu kết quả thực tế với tiêu chí kết thúc đã thống nhất, lập báo cáo tổng kết chất lượng gửi Quản lý dự án (PM) và Product Owner (PO), lưu trữ bộ kịch bản kiểm thử, dữ liệu mẫu và báo cáo lỗi vào kho tài liệu chung, đồng thời họp rút kinh nghiệm về việc dữ liệu test bị trùng lặp ở chu kỳ này.
- **Hoạt động 4:** Kỹ sư kiểm thử phối hợp với đội hạ tầng cài đặt bản dựng phần mềm lên máy chủ kiểm thử, nạp bộ dữ liệu học viên và khóa học mẫu, cấu hình tài khoản người dùng thử và kiểm tra kết nối tới cổng thanh toán thử nghiệm (Sandbox) trước khi chính thức chạy hàng loạt kịch bản.
- **Hoạt động 5:** Kiểm thử viên chạy các kịch bản tính học phí và thanh toán trên môi trường test, phát hiện khi áp dụng đồng thời ưu đãi học viên cũ và ưu đãi đăng ký sớm thì hệ thống giảm trừ hai lần vượt mức trần quy định; kiểm thử viên ghi nhận báo cáo lỗi, theo dõi lập trình viên sửa lỗi và chạy lại kịch bản sau khi có bản vá.

Yêu cầu:

1. Hãy sắp xếp 5 hoạt động trên (từ `1` đến `5`) theo đúng trình tự chuẩn của một chu kỳ **STLC**.
2. Nêu rõ tên gọi **Giai đoạn STLC** và các **Sản phẩm đầu ra (Deliverables)** tiêu biểu tương ứng với từng hoạt động.

---

::: info INFO
**STLC (Software Testing Life Cycle — Vòng đời kiểm thử phần mềm)** là chuỗi các giai đoạn có cấu trúc được thực hiện một cách có hệ thống nhằm đánh giá chất lượng sản phẩm phần mềm, phát hiện khiếm khuyết và cung cấp thông tin hỗ trợ ra quyết định. Tùy theo giáo trình hoặc khung quy trình doanh nghiệp, **STLC** thường được chia thành các giai đoạn chuẩn sau:

1. **Phân tích yêu cầu và Lập kế hoạch kiểm thử (Requirement Analysis & Test Planning):**

- Đọc và phân tích tài liệu đặc tả yêu cầu (**SRS**, **BRD**, **User Stories**...) để xác định phạm vi kiểm thử, đánh giá khả năng kiểm thử được (**Testability**), nhận diện rủi ro chất lượng sớm và đặt câu hỏi làm rõ các điểm mơ hồ.
- Xây dựng **Kế hoạch kiểm thử (Test Plan)**: xác định mục tiêu, phạm vi (trong phạm vi/ngoài phạm vi), chiến lược/cách tiếp cận, phân công nhân sự, lịch trình, tiêu chí bắt đầu (**Entry Criteria**) và tiêu chí kết thúc (**Exit Criteria**).

2. **Phân tích và Thiết kế kiểm thử (Test Analysis & Test Design):**

- **Test Analysis:** Phân tích cơ sở kiểm thử (**Test Basis**) để xác định **những gì cần kiểm thử** — tức là các điều kiện kiểm thử (**Test Conditions**) và xếp hạng ưu tiên theo rủi ro.
- **Test Design:** Chuyển hóa các điều kiện kiểm thử thành **kịch bản kiểm thử chi tiết (Test Cases/Test Scripts)**, xác định **dữ liệu kiểm thử (Test Data)** và thiết kế cấu trúc **môi trường/hạ tầng kiểm thử** cần thiết (bao gồm cả việc thiết lập **Ma trận truy vết yêu cầu — RTM — Requirements Traceability Matrix**).

3. **Thiết lập môi trường kiểm thử (Test Environment Setup):**

- Chuẩn bị, cài đặt và cấu hình phần cứng, phần mềm, hệ điều hành, cơ sở dữ liệu, biến cấu hình, dữ liệu mẫu và các công cụ/dịch vụ giả lập (như **Mock/Stub/Virtualization** nếu cần) để tạo môi trường kiểm thử ổn định.
- Thực hiện kiểm tra tính sẵn sàng của môi trường (**Environment Readiness Check**/**Smoke Check** hạ tầng) trước khi thực thi hàng loạt.

4. **Thực thi kiểm thử (Test Execution):**

- Chạy các **Test Cases/Test Scripts** theo kế hoạch và mức độ ưu tiên; ghi nhận kết quả thực tế (**Actual Results**) và đối chiếu với kết quả kỳ vọng (**Expected Results**).
- Khi có sai lệch, lập **Báo cáo lỗi (Defect/Bug Report)** kèm thông tin tái hiện, dữ liệu, nhật ký/ảnh chụp màn hình; sau khi lập trình viên sửa lỗi, thực hiện **Kiểm thử lại (Confirmation Testing/Re-testing)** và **Kiểm thử hồi quy (Regression Testing)**, đồng thời cập nhật trạng thái trên **RTM**.

5. **Đóng kiểm thử (Test Closure):**

- Đánh giá mức độ hoàn thành so với các tiêu chí kết thúc (**Exit Criteria**) đã đặt ra; lập **Báo cáo tổng kết kiểm thử (Test Summary Report)** gửi các bên liên quan.
- Lưu trữ và bàn giao các tài sản kiểm thử (**Testware** — Test Plan, Test Cases, Test Data, Logs, Defect Reports) cho các chu kỳ sau hoặc giai đoạn bảo trì; tổng kết số liệu đo lường (**Metrics**) và bài học kinh nghiệm (**Lessons Learned**) để cải tiến quy trình.
:::

1. Sắp xếp 5 hoạt động theo đúng trình tự chuẩn của một chu kỳ STLC

**Hoạt động 1 $\rightarrow$ Hoạt động 2 $\rightarrow$ Hoạt động 4 $\rightarrow$ Hoạt động 5 $\rightarrow$ Hoạt động 3**.

2. Tên gọi giai đoạn STLC và Sản phẩm đầu ra (Deliverables) tương ứng

| Thứ tự | Hoạt động | Giai đoạn STLC | Sản phẩm đầu ra (Deliverables) tiêu biểu |
| --- | --- | --- | --- |
| **1** | **Hoạt động 1** (Đọc tài liệu đặc tả ưu đãi học phí, ghi câu hỏi làm rõ cho BA, ước lượng nguồn lực và tiêu chí ra quyết định phát hành) | **Phân tích yêu cầu và Lập kế hoạch kiểm thử** *(Requirement Analysis & Test Planning)* | - **Kế hoạch kiểm thử (Test Plan)** (phạm vi, lịch trình, nguồn lực, Entry/Exit Criteria)<br>- Danh sách câu hỏi làm rõ yêu cầu/đánh giá tính kiểm thử được (**Testability Review**)<br>- Đánh giá rủi ro chất lượng ban đầu |
| **2** | **Hoạt động 2** (Liệt kê các điều kiện kiểm thử về ngày đăng ký, gói khóa học, loại học viên; viết chi tiết dữ liệu, bước chạy và kết quả kỳ vọng) | **Phân tích và Thiết kế kiểm thử** *(Test Analysis & Test Design)* | - Danh sách **Điều kiện kiểm thử (Test Conditions)**<br>- Bộ **Kịch bản kiểm thử chi tiết (Test Cases/Test Scripts)** và **Dữ liệu kiểm thử (Test Data)**<br>- **Ma trận truy vết yêu cầu (RTM)** (nếu có lập) |
| **3** | **Hoạt động 4** (Cài bản dựng lên máy chủ test, nạp dữ liệu học viên/khóa học mẫu, cấu hình tài khoản thử và kiểm tra kết nối cổng thanh toán Sandbox) | **Thiết lập môi trường kiểm thử** *(Test Environment Setup)* | - **Môi trường kiểm thử (Test Environment)** đã cấu hình hoàn chỉnh và sẵn sàng<br>- Dữ liệu kiểm thử mẫu đã được nạp<br>- Biên bản / danh sách kiểm tra tính sẵn sàng của môi trường (**Environment Readiness Check**) |
| **4** | **Hoạt động 5** (Chạy các kịch bản tính học phí và thanh toán, phát hiện lỗi giảm trừ trùng vượt mức trần, ghi báo cáo lỗi, theo dõi sửa và chạy lại) | **Thực thi kiểm thử** *(Test Execution)* | - Kết quả thực thi kiểm thử (**Test Execution Results / Logs**)<br>- **Báo cáo lỗi (Defect / Bug Reports)**<br>- Kết quả **Kiểm thử lại (Confirmation Testing)** và **Kiểm thử hồi quy (Regression Testing)**<br>- Cập nhật trạng thái trên **RTM** |
| **5** | **Hoạt động 3** (Đối chiếu kết quả với tiêu chí kết thúc, lập báo cáo tổng kết chất lượng, lưu trữ tài sản kiểm thử và họp rút kinh nghiệm) | **Đóng kiểm thử** *(Test Closure)* | - **Báo cáo tổng kết kiểm thử (Test Summary Report)**<br>- Kho lưu trữ / bàn giao tài sản kiểm thử (**Testware**)<br>- Biên bản đánh giá **Exit Criteria** và bài học kinh nghiệm (**Lessons Learned**) |

#### Phân tích sự liên kết từ Test Basis đến Test Conditions và Test Cases

Một ứng dụng **Thuê xe máy tự lái theo ngày** có quy định nghiệp vụ như sau:

- Khách hàng phải từ `21` tuổi trở lên và có giấy phép lái xe hợp lệ.
- Giá thuê cơ bản là `150.000 VNĐ/ngày`; nếu thuê từ `7` ngày liên tục trở lên, áp dụng mức ưu đãi `120.000 VNĐ/ngày` cho toàn bộ số ngày thuê.
- Tiền đặt cọc xe là `2.000.000 VNĐ` (hoặc miễn đặt cọc nếu khách hàng đã hoàn tất xác thực định danh nâng cao và có lịch sử thuê xe hoàn hảo trên `3` lần).

Một kiểm thử viên mới vào dự án viết thẳng các câu Test Case rời rạc theo cảm tính mà không phân tích điều kiện kiểm thử trước, dẫn đến tình trạng bỏ sót các trường hợp kết hợp giữa tuổi/giấy phép lái xe với điều kiện miễn đặt cọc và mốc thuê `7` ngày.

Yêu cầu:

1. Xác định **Tài liệu căn cứ kiểm thử (Test Basis)** của quy tắc nghiệp vụ trên, sau đó liệt kê các **Điều kiện kiểm thử (Test Conditions)** cốt lõi cần có trước khi viết Test Case chi tiết.
2. Từ các điều kiện kiểm thử đã liệt kê, hãy viết **3 kịch bản kiểm thử chi tiết (Test Cases)** (nêu rõ *ID/Tên kịch bản*, *Điều kiện tiên quyết & Dữ liệu đầu vào*, *Các bước thực hiện*, *Kết quả kỳ vọng*) bao phủ các nhánh nghiệp vụ và giá trị biên quan trọng.
3. Giải thích tại sao việc tách bạch bước xác định **Test Conditions** trước khi viết **Test Cases** chi tiết lại giúp tránh bỏ sót trường hợp và dễ bảo trì tài liệu kiểm thử khi quy tắc nghiệp vụ thay đổi.

---

1. Tài liệu căn cứ kiểm thử (Test Basis) và các Điều kiện kiểm thử (Test Conditions) cốt lõi

**Tài liệu căn cứ kiểm thử (Test Basis):** Tài liệu đặc tả yêu cầu phần mềm (**SRS**), tài liệu quy tắc nghiệp vụ (**Business Rules**), đặc tả luồng thuê xe và chính sách giá/đặt cọc của ứng dụng thuê xe máy tự lái.

**Các điều kiện kiểm thử (Test Conditions) cốt lõi:**

- *Điều kiện về độ tuổi người thuê:* Dưới `21` tuổi (không đủ điều kiện), đúng `21` tuổi (giá trị biên hợp lệ), trên `21` tuổi.
- *Điều kiện về giấy phép lái xe:* Có giấy phép lái xe hợp lệ, không có hoặc giấy phép lái xe không hợp lệ/hết hạn.
- *Điều kiện về thời gian thuê (mốc `7` ngày liên tục):* Thuê dưới `7` ngày (ví dụ `1` ngày, `6` ngày — áp dụng giá `150.000 VNĐ/ngày`), thuê đúng `7` ngày (giá trị biên — áp dụng ưu đãi `120.000 VNĐ/ngày`), thuê trên `7` ngày (ví dụ `8` ngày — áp dụng `120.000 VNĐ/ngày`).
- *Điều kiện về tiền đặt cọc (`2.000.000 VNĐ` vs. miễn đặt cọc):* Đã xác thực định danh nâng cao + số lần thuê hoàn hảo lớn hơn `3` (ví dụ `4` lần) $\rightarrow$ được miễn đặt cọc; đạt ngưỡng biên `3` lần hoặc chưa xác thực định danh nâng cao $\rightarrow$ vẫn phải đặt cọc `2.000.000 VNĐ`.
- *Điều kiện về tính đúng đắn phép tính tổng tiền:* Tổng tiền thuê theo số ngày và đơn giá áp dụng đúng cho toàn bộ số ngày thuê (kết hợp với tiền cọc nếu có).

2. Ba kịch bản kiểm thử chi tiết (Test Cases) tiêu biểu

**Kịch bản TC-01 (Đủ điều kiện thuê, biên `7` ngày ưu đãi và được miễn đặt cọc):**

- *Điều kiện tiên quyết & Dữ liệu đầu vào:* Khách hàng `25` tuổi, có giấy phép lái xe hợp lệ, đã hoàn tất xác thực định danh nâng cao và có `4` lần thuê xe hoàn hảo trước đó; chọn thuê xe liên tục trong `7` ngày (đơn giá chuẩn `150.000 VNĐ/ngày`, mức ưu đãi từ `7` ngày trở lên là `120.000 VNĐ/ngày`).
- *Các bước thực hiện:* Đăng nhập tài khoản khách hàng; chọn xe và nhập thời gian thuê là `7` ngày liên tục; kiểm tra thông tin điều kiện thuê, tiền thuê và tiền đặt cọc trên màn hình xác nhận đơn thuê.
- *Kết quả kỳ vọng:* Hệ thống cho phép đặt thuê, áp dụng đơn giá `120.000 VNĐ/ngày` cho cả `7` ngày (tổng tiền thuê là `840.000 VNĐ`) và hiển thị mức đặt cọc là `0 VNĐ` (được miễn đặt cọc).

**Kịch bản TC-02 (Biên `6` ngày chưa hưởng ưu đãi và chưa đủ điều kiện miễn đặt cọc):**

- *Điều kiện tiên quyết & Dữ liệu đầu vào:* Khách hàng `21` tuổi (biên tuổi hợp lệ), có giấy phép lái xe hợp lệ, đã xác thực định danh nâng cao nhưng mới có `3` lần thuê xe hoàn hảo (chưa vượt quá `3` lần); chọn thuê xe liên tục trong `6` ngày.
- *Các bước thực hiện:* Đăng nhập tài khoản khách hàng; chọn xe và thiết lập thời gian thuê `6` ngày liên tục; kiểm tra đơn giá ngày, tổng tiền thuê và số tiền đặt cọc.
- *Kết quả kỳ vọng:* Hệ thống cho phép đặt thuê, áp dụng đơn giá cơ bản `150.000 VNĐ/ngày` cho cả `6` ngày (tổng tiền thuê là `900.000 VNĐ`) và yêu cầu tiền đặt cọc là `2.000.000 VNĐ` do số lần thuê hoàn hảo chưa vượt quá `3` lần.

**Kịch bản TC-03 (Luồng từ chối do không đáp ứng điều kiện độ tuổi hoặc giấy phép lái xe):**

- *Điều kiện tiên quyết & Dữ liệu đầu vào:* Khách hàng `20` tuổi (nhỏ hơn `21` tuổi) hoặc khách hàng đủ `21` tuổi nhưng chưa có/không hợp lệ giấy phép lái xe.
- *Các bước thực hiện:* Đăng nhập tài khoản khách hàng; chọn xe, nhập thời gian thuê và thực hiện bước kiểm tra điều kiện / xác nhận đặt thuê.
- *Kết quả kỳ vọng:* Hệ thống từ chối cho phép hoàn tất đặt thuê xe tự lái và hiển thị thông báo lý do rõ ràng (chưa đủ `21` tuổi hoặc thiếu giấy phép lái xe hợp lệ).

3. Lý do tách bạch bước xác định Test Conditions trước khi viết Test Cases chi tiết

- **Tránh bỏ sót trường hợp và trùng lặp rời rạc:** Liệt kê đầy đủ các **Test Conditions** (và sự kết hợp của chúng) giúp người kiểm thử nhìn thấy bức tranh bao phủ tổng thể trước khi sa đà vào viết từng bước thao tác cụ thể, từ đó phát hiện sớm các tổ hợp điều kiện như tuổi/giấy phép lái xe đi kèm mốc `7` ngày hay ngưỡng `3` lần thuê.
- **Dễ bảo trì khi yêu cầu thay đổi:** Khi quy tắc nghiệp vụ thay đổi (ví dụ: hạ độ tuổi từ `21` xuống `20` hoặc đổi ngưỡng miễn cọc từ `3` lần sang `5` lần), việc đã có danh sách **Test Conditions** và ánh xạ rõ ràng tới **Test Cases** giúp xác định nhanh các kịch bản chịu ảnh hưởng để cập nhật chính xác mà không phải rà soát lại toàn bộ tài liệu từ đầu.

#### Xử lý sự cố ở giai đoạn Thiết lập môi trường (Test Environment Setup) và Thực thi (Test Execution)

Trong một dự án phát triển hệ thống **Đặt lịch hẹn làm hồ sơ căn cước/dịch vụ hành chính**, lịch trình dự kiến dành `5` ngày cho giai đoạn **Test Execution**. Tuy nhiên:

- Sang ngày thứ `1` của Test Execution, khi mở môi trường kiểm thử, Tester phát hiện dịch vụ gửi mã OTP xác thực qua tin nhắn chưa được cấu hình trên môi trường test, tài khoản quản trị viên bị khóa do cấu hình sai chính sách mật khẩu, và dữ liệu quận/huyện/phường xã còn thiếu các đơn vị hành chính mới cập nhật.
- Đến ngày thứ `3`, một số kịch bản kiểm thử bị chuyển sang trạng thái **Blocked** (bị chặn chưa thể chạy) vì phụ thuộc vào luồng OTP, trong khi các luồng khác bắt đầu ghi nhận lỗi **Failed** và được lập trình viên sửa dần.

Yêu cầu:

1. Phân tích những thiếu sót ở giai đoạn **Test Environment Setup** đã gây ảnh hưởng trực tiếp như thế nào đến giai đoạn **Test Execution** và tiến độ `5` ngày của dự án.
2. Trong giai đoạn **Test Execution**, bạn sẽ phân loại và xử lý các kịch bản theo trạng thái **Passed**, **Failed**, **Blocked** và hoạt động **Confirmation Testing/Regression Testing** như thế nào để báo cáo tiến độ minh bạch cho Trưởng nhóm kiểm thử (Test Lead) và PM?

---

1. **Test Environment Setup** là nền tảng để **Test Execution** diễn ra trơn tru. Việc dịch vụ gửi mã OTP chưa cấu hình, tài khoản quản trị bị khóa do chính sách mật khẩu sai và dữ liệu hành chính (quận/huyện/phường xã) thiếu cập nhật mới đã tác động trực tiếp đến giai đoạn thực thi như sau:

* **Làm phát sinh hàng loạt kịch bản ở trạng thái `Blocked` ngay từ những ngày đầu:** Các luồng phụ thuộc vào xác thực OTP hoặc dữ liệu địa giới hành chính mới không thể thực hiện trọn vẹn, khiến tiến độ thực thi thực tế bị đình trệ dù kịch bản đã được thiết kế sẵn.
* **Tiêu tốn thời gian điều tra lỗi môi trường và làm lệch bức tranh chất lượng ban đầu:** Tester mất thời gian xác minh xem lỗi xuất phát từ mã nguồn ứng dụng hay từ cấu hình/dữ liệu môi trường chưa sẵn sàng, làm giảm số lượng kịch bản có thể chạy hoàn chỉnh trong quỹ thời gian `5` ngày.
* **Đẩy áp lực sửa lỗi và kiểm thử lại (Re-testing/Regression) dồn về cuối đợt:** Khi môi trường được sửa muộn, các luồng bị chặn mới bắt đầu được chạy và phát hiện lỗi muộn hơn, làm thu hẹp khoảng thời gian kiểm thử lại và kiểm thử hồi quy trước khi chốt kết quả.

2. Phân loại, xử lý trạng thái và báo cáo minh bạch trong Test Execution

Trong giai đoạn **Test Execution**, cần phân loại rõ trạng thái và xử lý nhất quán từng nhóm:

* **Passed:** Kịch bản chạy hoàn chỉnh trên môi trường hợp lệ, kết quả thực tế khớp với kết quả kỳ vọng; ghi nhận kết quả và cập nhật độ bao phủ.
* **Failed:** Kết quả thực tế sai lệch so với kết quả kỳ vọng (do khiếm khuyết phần mềm); lập **Defect Report** đầy đủ (môi trường, bước tái hiện, dữ liệu đầu vào, kết quả thực tế vs. kỳ vọng, log/ảnh chụp màn hình), gắn mức độ nghiêm trọng/ưu tiên và chuyển cho đội phát triển xử lý.
* **Blocked:** Kịch bản không thể thực thi do vướng mắc phụ thuộc bên ngoài hoặc môi trường/dữ liệu chưa sẵn sàng (như thiếu cấu hình OTP hoặc dữ liệu địa chính mới); ghi nhận rõ nguyên nhân chặn, gắn người/bộ phận phụ trách xử lý và tách bạch khỏi số lượng `Failed` để không làm sai lệch đánh giá lỗi phần mềm.
* **Confirmation Testing (Re-testing) & Regression Testing:** Khi lập trình viên thông báo đã sửa xong lỗi của các kịch bản `Failed`, thực hiện **Confirmation Testing** để xác minh lỗi đó đã hết; đồng thời thực hiện **Regression Testing** trên các chức năng liên quan/hiện có để đảm bảo bản sửa không gây lỗi mới.

Khi báo cáo cho **Test Lead** và **PM**, cần trình bày tách bạch: tổng số Test Case, số lượng đã thực thi (`Passed` + `Failed`), số lượng chưa thể chạy do `Blocked` (kèm nguyên nhân môi trường/phụ thuộc cụ thể), số lượng lỗi mở theo mức độ nghiêm trọng và tỷ lệ hoàn thành **Confirmation/Regression Testing**, giúp Test Lead và PM có bức tranh trung thực để điều phối xử lý điểm nghẽn và đánh giá rủi ro tiến độ.

#### Đánh giá tầm quan trọng của giai đoạn Đóng kiểm thử (Test Closure)

Một dự án xây dựng phần mềm **Quản lý bán hàng cho chuỗi cửa hàng thời trang** vừa hoàn thành giai đoạn thực thi kiểm thử và bàn giao bản phát hành đầu tiên. Một số thành viên trong nhóm nói rằng: *"Đã chạy xong Test Case và sửa lỗi rồi thì coi như xong việc, không cần làm bước Test Closure, tổng kết số liệu hay lưu trữ tài liệu kiểm thử làm gì cho mất công."*

Yêu cầu:

1. Hãy phân tích **3 rủi ro hoặc thiệt hại thực tế** mà dự án/nhóm kiểm thử có thể gặp phải ở các phiên bản cập nhật sau hoặc khi bàn giao bảo trì nếu bỏ qua giai đoạn **Test Closure**.
2. Nêu **4 nội dung cốt lõi** cần có trong **Báo cáo tổng kết kiểm thử (Test Summary Report)** ở cuối chu kỳ kiểm thử để giúp các bên liên quan đánh giá chất lượng và quyết định phù hợp.

---

1. Ba rủi ro hoặc thiệt hại thực tế nếu bỏ qua giai đoạn Test Closure

- **Mất mát hoặc phân mảnh tài sản kiểm thử (Testware) cho các đợt cập nhật và bảo trì sau:** Nếu không lưu trữ, sắp xếp và bàn giao có hệ thống bộ Test Case, Test Data, môi trường/cấu hình và lịch sử lỗi/kết quả kiểm thử, các chu kỳ nâng cấp hoặc bảo trì về sau sẽ phải làm lại từ đầu, gây tốn kém nguồn lực và dễ bỏ sót các luồng nghiệp vụ đặc thù của chuỗi cửa hàng thời trang.
- **Thiếu căn cứ đánh giá chất lượng minh bạch khi ra quyết định phát hành hoặc nghiệm thu:** Không đối chiếu đầy đủ các kết quả với **Exit Criteria** và không tổng hợp báo cáo tổng kết khiến PM, PO và các bên liên quan thiếu bức tranh toàn cảnh về các lỗi còn tồn đọng, rủi ro chưa xử lý hoặc phạm vi chưa kịp kiểm thử trước khi bàn giao.
- **Lặp lại sai lầm cũ trong quy trình và dữ liệu/môi trường ở các chu kỳ tiếp theo:** Nếu không tổng kết số liệu đo lường (**Metrics**) và tổ chức rút kinh nghiệm (**Lessons Learned**), các điểm nghẽn về chuẩn bị dữ liệu, phối hợp sửa lỗi hoặc phân bổ thời gian kiểm thử sẽ tiếp tục tái diễn ở những phiên bản kế tiếp.

2. Bốn nội dung cốt lõi cần có trong Báo cáo tổng kết kiểm thử (Test Summary Report)

- **Phạm vi kiểm thử, môi trường và mức độ hoàn thành theo kế hoạch:** Nêu rõ phiên bản được kiểm thử, phạm vi đã thực hiện/chưa thực hiện, tình trạng môi trường kiểm thử và sự đối chiếu với các tiêu chí kết thúc (**Exit Criteria**).
- **Thống kê kết quả thực thi kiểm thử:** Tổng hợp số lượng/tỷ lệ Test Case theo trạng thái (`Passed`, `Failed`, `Blocked`, chưa chạy) theo từng nhóm chức năng hoặc mức độ ưu tiên.
- **Tình hình khiếm khuyết (Defects) và đánh giá rủi ro chất lượng còn tồn đọng:** Thống kê số lượng lỗi đã phát hiện, đã sửa/xác minh lại và đặc biệt là danh sách các lỗi còn mở (**Open Defects**) kèm phân tích mức độ nghiêm trọng, tác động nghiệp vụ và phương án xử lý/giảm thiểu rủi ro.
- **Khuyến nghị ra quyết định và bài học kinh nghiệm:** Đưa ra đánh giá khách quan về mức độ sẵn sàng của sản phẩm/phiên bản để hỗ trợ ra quyết định phát hành/nghiệm thu, kèm các ghi nhận rút kinh nghiệm cho các chu kỳ kiểm thử tiếp theo.

# Testing Levels and Testing Types

## Testing Levels

### Unit Testing

#### Phân tích logic hàm, giá trị biên và sử dụng Mock/Stub trong Unit Test

Trong một ứng dụng thương mại điện tử, lập trình viên viết hàm tính tổng tiền đơn hàng sau chiết khấu theo hạng thẻ thành viên như sau:

- Khách hàng hạng **Thường (Standard)**: Giảm `0%` nếu đơn hàng dưới `1.000.000 VNĐ`, giảm `5%` nếu đơn hàng từ `1.000.000 VNĐ` trở lên.
- Khách hàng hạng **Vàng (Gold)**: Giảm `10%` cho mọi đơn hàng.
- Khách hàng hạng **Bạch kim (Platinum)**: Giảm `15%` cho mọi đơn hàng, đồng thời cộng thêm `50.000 VNĐ` phí giao hàng ưu tiên nếu đơn hàng dưới `500.000 VNĐ` (miễn phí giao hàng nếu từ `500.000 VNĐ` trở lên).
- Ngoài ra, hàm này cần gọi tới một dịch vụ bên ngoài (`ExchangeRateService.getCurrentRate()`) để quy đổi tiền tệ nếu khách hàng chọn thanh toán bằng USD.

Yêu cầu:

1. Với vai trò là người rà soát kế hoạch kiểm thử đơn vị, bạn hãy liệt kê **ít nhất 6 kịch bản kiểm thử đơn vị (Unit Test Cases)** quan trọng cần có để bao phủ các nhánh điều kiện và giá trị biên của quy tắc chiết khấu/phí giao hàng trên.
2. Tại sao khi viết Unit Test cho hàm tính tiền này, lập trình viên thường dùng **Mock Object** cho `ExchangeRateService` thay vì gọi trực tiếp đến dịch vụ quy đổi tỷ giá thật trên mạng internet? Hãy giải thích lợi ích của việc cô lập sự phụ thuộc này.

---

::: info INFO
**Unit Testing (Kiểm thử đơn vị/Component Testing)** là cấp độ kiểm thử đầu tiên trong vòng đời kiểm thử động (Dynamic Testing), tập trung đánh giá các thành phần nhỏ nhất có thể kiểm thử độc lập được của hệ thống.

1. **Đối tượng kiểm thử (Test Basis & Test Objects):**
* **Đối tượng:** Các mô-đun, hàm (functions/methods), lớp (classes), thủ tục (procedures) hoặc các thành phần độc lập nhỏ nhất trong mã nguồn.
* **Tài liệu căn cứ:** Tài liệu thiết kế chi tiết (**LLD - Low-Level Design**), mô hình dữ liệu, đặc tả thành phần.

2. **Người thực hiện và Môi trường (Who & Environment):**
* Thường do chính **Lập trình viên (Developer)** viết và thực hiện trực tiếp trên mã nguồn của mình, sử dụng các khung kiểm thử đơn vị (**Unit Testing Frameworks** như JUnit, NUnit, PyTest, Jest...) và các kỹ thuật giả lập sự phụ thuộc (**Mocking/Stubbing**).
* Môi trường kiểm thử thường tách biệt với môi trường tích hợp chung, cô lập thành phần đang kiểm thử khỏi các thành phần phụ thuộc bên ngoài (cơ sở dữ liệu thật, API thanh toán thật, dịch vụ bên thứ ba...).

3. **Mục đích chính:**
* Phát hiện sớm các khiếm khuyết (Defects) về logic tính toán, xử lý điều kiện rẽ nhánh, giá trị biên và luồng điều khiển ngay tại cấp độ mã nguồn trước khi ghép nối các thành phần với nhau.
* Tạo nền tảng mã nguồn ổn định để chuyển sang các cấp độ kiểm thử cao hơn (**Integration Testing** và **System Testing**).

4. **Giới hạn của Unit Testing:**
* Unit Testing kiểm tra từng thành phần riêng lẻ nên **không thể phát hiện** các lỗi phát sinh do sự tương tác/giao tiếp sai lệch giữa nhiều mô-đun khi ghép nối (đó là nhiệm vụ của Integration Testing) hoặc các lỗi về luồng nghiệp vụ đầu-cuối, hiệu năng toàn hệ thống hay trải nghiệm người dùng (System Testing / Acceptance Testing).
:::

Khi thiết kế **Unit Testing (Component Testing)** cho một hàm/thành phần có nhiều nhánh rẽ và giá trị biên, lập trình viên cần bao phủ đầy đủ các phân vùng tương đương (Equivalence Partitioning), giá trị biên (Boundary Value Analysis) và các nhánh logic điều kiện (Branch/Condition Coverage).

Với quy tắc tính tiền của hàm, ta cần tối thiểu 6 kịch bản tiêu biểu sau:

1. **Kịch bản 1 (Hạng Standard — Giá trị biên dưới mức giảm giá):** Đơn hàng `999.999 VNĐ` (hoặc `500.000 VNĐ`). Kết quả mong đợi: giảm `0%`, tổng tiền giữ nguyên giá trị đơn hàng.
2. **Kịch bản 2 (Hạng Standard — Đúng giá trị biên và trên mức giảm giá):** Đơn hàng đúng `1.000.000 VNĐ` (và thử thêm `1.500.000 VNĐ`). Kết quả mong đợi: giảm `5%` trên tổng giá trị đơn hàng.
3. **Kịch bản 3 (Hạng Gold — Mức chiết khấu cố định):** Đơn hàng bất kỳ (ví dụ `400.000 VNĐ` hoặc `2.000.000 VNĐ`). Kết quả mong đợi: giảm đúng `10%` bất kể giá trị đơn hàng lớn hay nhỏ.
4. **Kịch bản 4 (Hạng Platinum — Dưới mốc miễn phí giao hàng):** Đơn hàng `499.999 VNĐ`. Kết quả mong đợi: giảm `15%` trên giá trị đơn hàng, sau đó cộng thêm `50.000 VNĐ` phí giao hàng ưu tiên.
5. **Kịch bản 5 (Hạng Platinum — Đúng giá trị biên miễn phí giao hàng):** Đơn hàng đúng `500.000 VNĐ` (hoặc `1.200.000 VNĐ`). Kết quả mong đợi: giảm `15%` trên giá trị đơn hàng và phí giao hàng là `0 VNĐ`.
6. **Kịch bản 6 (Giá trị ngoại lệ/dữ liệu biên bất thường):** Đơn hàng bằng `0 VNĐ` hoặc giá trị âm (`-100.000 VNĐ`), hoặc hạng thẻ không hợp lệ/rỗng (`null`). Kết quả mong đợi: hàm xử lý an toàn (ném ngoại lệ hợp lệ hoặc trả về thông báo lỗi/giá trị an toàn theo đặc tả thiết kế chi tiết LLD).

#### Nhận diện ranh giới giữa Unit Testing, Integration Testing và System Testing

Một hệ thống đặt lịch khám bệnh trực tuyến có luồng hoạt động gồm 4 bước:

1. Người dùng chọn chuyên khoa, bác sĩ và khung giờ khám (`DoctorScheduleService`).
2. Hệ thống kiểm tra xem khung giờ đó còn trống hay đã có người đặt (`AppointmentRepository` truy vấn cơ sở dữ liệu).
3. Hệ thống tạo phiếu hẹn và gửi mã xác nhận qua SMS (`SmsGatewayClient` gọi API nhà mạng).
4. Người dùng nhận được tin nhắn SMS trên điện thoại và xem được lịch hẹn trên trang "Lịch khám của tôi" của ứng dụng di động.

Trong giai đoạn phát triển, lập trình viên A đã viết đầy đủ các bài Unit Test cho hàm kiểm tra khung giờ trống trong `DoctorScheduleService` và tất cả đều đạt kết quả **Pass (100% thành công)**. Tuy nhiên, khi đưa lên môi trường tích hợp và kiểm thử hệ thống, lại xảy ra 3 vấn đề sau:

- **Vấn đề 1:** Hàm kiểm tra khung giờ trống của lập trình viên A giả định ngày giờ lưu trong cơ sở dữ liệu dùng múi giờ `UTC+0`, trong khi thực tế bảng dữ liệu của `AppointmentRepository` lại lưu theo múi giờ địa phương `UTC+7`, khiến lịch khám bị lệch 7 tiếng khi ghép nối hai thành phần.
- **Vấn đề 2:** Khi tổng đài nhà mạng SMS bảo trì và trả về mã lỗi `503 Service Unavailable`, hệ thống vẫn lưu phiếu hẹn trạng thái "Đã xác nhận" nhưng không có cơ chế thử lại (Retry) hay thông báo cảnh báo cho bệnh nhân.
- **Vấn đề 3:** Lập trình viên A viết thiếu các bài Unit Test cho trường hợp người dùng nhập ký tự đặc biệt vào ô "Ghi chú triệu chứng" trên giao diện, khiến ứng dụng bị lỗi khi gửi biểu mẫu.

**Yêu cầu:**

1. Phân tích tại sao **Vấn đề 1** và **Vấn đề 2** đã vượt qua được vòng Unit Test của lập trình viên A mà không bị phát hiện sớm? Điều này phản ánh đặc điểm gì của Unit Testing trong hệ thống các cấp độ kiểm thử?
2. **Vấn đề 3** cho thấy lập trình viên A đã bỏ sót điểm nào ngay trong chính phạm vi Unit Testing của mình?

---

1. Lý do Vấn đề 1 và Vấn đề 2 vượt qua Unit Test và đặc điểm phản ánh của Unit Testing

* **Vấn đề 1 (Lệch múi giờ `UTC+0` và `UTC+7` giữa `DoctorScheduleService` và `AppointmentRepository`):** Khi viết Unit Test cho `DoctorScheduleService`, `AppointmentRepository` thường được giả lập (Mock/Stub) theo kỳ vọng của lập trình viên A (`UTC+0`). Vì vậy, hai thành phần chưa thực sự giao tiếp dữ liệu thật với nhau ở tầng Unit Test. Lỗi chỉ bộc lộ khi ghép nối các thành phần ở **Integration Testing (Kiểm thử tích hợp)** — cấp độ kiểm thử tập trung phát hiện các khiếm khuyết trong giao diện (interfaces) và sự tương tác giữa các mô-đun hoặc dịch vụ.
* **Vấn đề 2 (Tổng đài SMS trả về mã `503` nhưng không có cơ chế Retry/cảnh báo khi tạo phiếu hẹn):** Ở Unit Test của từng hàm riêng lẻ, luồng gọi API SMS có thể chỉ được kiểm thử ở trạng thái giả lập thành công hoặc lỗi đơn lẻ của riêng hàm gửi tin, chưa đánh giá đầy đủ sự phối hợp liên hoàn giữa bước lưu phiếu hẹn, bước gọi cổng SMS và bước phản hồi trạng thái cho người dùng cuối khi dịch vụ bên ngoài gặp sự cố (thuộc phạm vi của **Integration Testing** và **System Testing**).

**Đặc điểm cốt lõi của Unit Testing được phản ánh qua hai vấn đề này:**
Unit Testing kiểm tra từng đơn vị mã nguồn trong trạng thái cô lập nên **không thể thay thế cho Integration Testing hay System Testing**. Unit Test đạt 100% Pass chỉ cho thấy logic nội tại của từng thành phần đơn lẻ khớp với giả định của người viết test, chứ chưa chứng minh được hệ thống hoạt động đúng khi các mô-đun ghép nối hoặc vận hành đầu-cuối.

2. Điểm bỏ sót của lập trình viên A ngay trong phạm vi Unit Testing (Vấn đề 3)

Ngay trong phạm vi **Unit Testing**, lập trình viên A đã mắc thiếu sót ở khâu **thiết kế kịch bản kiểm thử cho dữ liệu biên và dữ liệu không hợp lệ/đặc biệt (Negative & Boundary/Special Input Testing)** cho hàm/bộ quy tắc kiểm tra dữ liệu đầu vào (Input Validation) của trường "Ghi chú triệu chứng". Cụ thể, lập trình viên chỉ kiểm thử các chuỗi ký tự bình thường mà bỏ qua các ký tự đặc biệt, chuỗi quá dài hoặc dữ liệu có thể gây lỗi xử lý chuỗi/mã hóa, dẫn đến khiếm khuyết logic xử lý đầu vào lọt qua tầng Unit Test.

#### Đánh giá thực trạng chất lượng và vai trò của Tester đối với Unit Testing

Trong một dự án phát triển phần mềm quản lý kho hàng, Trưởng nhóm phát triển báo cáo với Quản lý dự án (PM) rằng: *"Đội ngũ lập trình viên đã hoàn thành 100% Unit Test với tỷ lệ bao phủ mã nguồn (Code Coverage) đạt 95% và tất cả đều Pass. Do đó, chất lượng phần mềm ở tầng mã nguồn đã hoàn hảo, giai đoạn kiểm thử tiếp theo sẽ rất nhàn hạ và ít lỗi."*

Khi bắt đầu kiểm thử ở cấp độ cao hơn, Tester phát hiện:

- Nhiều bài Unit Test chỉ kiểm tra các trường hợp dữ liệu hợp lệ thông thường (Happy Path) mà bỏ qua hoàn toàn các trường hợp ngoại lệ, giá trị rỗng (`null`), chia cho `0` hoặc tràn số.
- Một số bài Unit Test không có câu lệnh kiểm chứng kết quả rõ ràng (thiếu Assertion) — chỉ chạy hàm mà không đối chiếu kết quả thực tế với kết quả kỳ vọng.
- Yêu cầu nghiệp vụ về cách tính "Giá vốn bình quân gia quyền" khi nhập kho nhiều lô hàng có giá khác nhau đã được khách hàng cập nhật thay đổi từ tuần trước, nhưng lập trình viên chưa cập nhật lại cả mã nguồn lẫn Unit Test cho đúng nghiệp vụ mới.

Yêu cầu:

1. Hãy phân tích tại sao chỉ số **Code Coverage 95% và 100% Unit Test Pass** chưa đủ để khẳng định chất lượng mã nguồn đã hoàn hảo (liên hệ với chất lượng của bản thân bộ Unit Test và tính cập nhật theo tài liệu yêu cầu).
2. Là một Kiểm thử viên (Tester), bạn có thể phối hợp hoặc đóng góp gì (dù Unit Testing do Developer thực hiện) để giúp dự án nâng cao hiệu quả của bước kiểm thử đơn vị và giảm thiểu rủi ro cho các giai đoạn sau?

---

1. Lý do Code Coverage 95% và 100% Unit Test Pass chưa đủ khẳng định mã nguồn hoàn hảo

* **Code Coverage (độ bao phủ mã nguồn) chỉ đo lường phần code đã được chạy qua, không đo lường chất lượng phép kiểm chứng (Assertion):** Một câu lệnh hoặc nhánh code có thể được chạy qua (đạt độ bao phủ) nhưng nếu bài Unit Test thiếu câu lệnh `assert` đối chiếu kết quả thực tế với kết quả kỳ vọng, hoặc chỉ kiểm tra **Happy Path** (luồng dữ liệu chuẩn) mà bỏ qua giá trị biên, `null`, chia cho `0` hay lỗi ngoại lệ, thì khiếm khuyết vẫn tồn tại bên trong.
* **100% Unit Test Pass không đồng nghĩa với 0 Defect (liên hệ Nguyên lý 1 & Nguyên lý 7):** Unit Test chỉ kiểm chứng xem mã nguồn có khớp với kỳ vọng được viết trong chính bài Unit Test đó hay không. Nếu bài Unit Test viết sai kỳ vọng hoặc **lỗi thời so với yêu cầu nghiệp vụ đã thay đổi** (như quy tắc tính "Giá vốn bình quân gia quyền" đã cập nhật từ tuần trước nhưng cả code lẫn Unit Test chưa sửa), thì Unit Test vẫn Pass trong khi sản phẩm đã sai nghiệp vụ (thất bại về mặt **Validation**).
* **Chưa bao quát tương tác liên mô-đun và hành vi toàn hệ thống:** Unit Test không kiểm tra lỗi tích hợp giữa các thành phần hay các yêu cầu phi chức năng tổng thể.

2. Cách Tester phối hợp và đóng góp để nâng cao hiệu quả Unit Testing

Dù **Unit Testing** thường do Developer thực hiện, Kiểm thử viên (Tester) vẫn có thể đóng góp giá trị lớn thông qua sự phối hợp sớm và minh bạch:

* **Rà soát các điều kiện biên và trường hợp ngoại lệ về mặt nghiệp vụ:** Trao đổi với Developer ngay từ giai đoạn phân tích/thiết kế để chỉ ra các tình huống nghiệp vụ phức tạp hoặc giá trị biên dễ sai sót (ví dụ: nhập kho nhiều lô lệch giá, hàng trả lại, làm tròn số) giúp Developer bổ sung ca Unit Test sát thực tế hơn.
* **Thống nhất tiêu chí chất lượng trước khi bàn giao bản dựng (Entry Criteria/Definition of Done):** Phối hợp với Tech Lead và PM thống nhất quy tắc cơ bản (ví dụ: các bài Unit Test phải có kiểm chứng kết quả rõ ràng, cập nhật theo thay đổi yêu cầu và chạy đạt trước khi chuyển sang kiểm thử tích hợp/hệ thống).
* **Chia sẻ báo cáo lỗi ở các cấp độ sau để cải tiến Unit Test:** Khi phát hiện các lỗi nghiệp vụ hoặc lỗi xử lý dữ liệu đầu vào ở cấp độ cao hơn, phản hồi rõ nguyên nhân để Developer bổ sung thêm Unit Test ngăn chặn lỗi tái diễn ở các lần sửa code sau.

#### Phân biệt Unit Testing với các cấp độ kiểm thử khác qua tình huống thực hành

Bạn được yêu cầu thiết kế một kế hoạch kiểm thử tổng quát cho chức năng **"Đăng nhập và khóa tài khoản sau 5 lần nhập sai mật khẩu"** của một ứng dụng ngân hàng. Hãy phân biệt cách tiếp cận kiểm thử chức năng này ở **Unit Testing** so với các cấp độ kiểm thử tiếp theo (**Integration Testing** và **System Testing**).

Yêu cầu: Trình bày bảng so sánh hoặc phân tích rõ 3 khía cạnh sau cho chức năng trên:

1. **Unit Testing:** Kiểm tra thành phần cụ thể nào, giả lập yếu tố gì, tập trung vào điều kiện nào?
2. **Integration Testing:** Kiểm tra sự phối hợp giữa những thành phần/dịch vụ nào?
3. **System Testing:** Kiểm tra trải nghiệm/luồng vận hành tổng thể nào trên toàn bộ hệ thống?

---

Để làm rõ ranh giới giữa các cấp độ kiểm thử theo giáo trình **ISTQB Foundation Level** cho chức năng **"Đăng nhập và khóa tài khoản sau 5 lần nhập sai mật khẩu"** của ứng dụng ngân hàng, ta đối chiếu qua 3 cấp độ sau:

| Khía cạnh | Unit Testing (Kiểm thử đơn vị) | Integration Testing (Kiểm thử tích hợp) | System Testing (Kiểm thử hệ thống) |
| --- | --- | --- | --- |
| **1. Phạm vi, thành phần & yếu tố giả lập** | - Tập trung vào **từng hàm/lớp/thành phần riêng lẻ** (ví dụ: hàm kiểm tra khớp mật khẩu, hàm tăng bộ đếm số lần nhập sai, hàm cập nhật trạng thái khóa).<br>- **Giả lập (Mock/Stub)** cơ sở dữ liệu, dịch vụ gửi thông báo hoặc dịch vụ xác thực bên ngoài để cô lập thành phần. | - Tập trung vào **sự phối hợp giữa các mô-đun/thành phần/dịch vụ** (ví dụ: mô-đun xác thực đăng nhập kết nối với cơ sở dữ liệu người dùng để lưu số lần sai và cập nhật cờ `is_locked`, gọi dịch vụ ghi nhật ký bảo mật hoặc dịch vụ thông báo).<br>- Kiểm tra tính đúng đắn của dữ liệu truyền qua giao diện giữa các thành phần. | - Kiểm tra **toàn bộ hệ thống phần mềm hoàn chỉnh** (ứng dụng ngân hàng đầu-cuối) trong môi trường mô phỏng sát với thực tế nhất có thể.<br>- Đánh giá cả chức năng lẫn phi chức năng (như bảo mật chống dò mật khẩu/brute-force, thời gian phản hồi, tính ổn định). |
| **2. Trọng tâm kiểm thử** | - Logic rẽ nhánh và điều kiện biên của bộ đếm: nhập sai lần 1, 2, 3, 4 (chưa khóa), lần thứ 5 (kích hoạt trạng thái khóa), nhập đúng mật khẩu ở lần thứ 3 (đặt lại bộ đếm về 0), dữ liệu rỗng/định dạng bất thường ở từng hàm. | - Dữ liệu đếm số lần sai có được ghi và đọc nhất quán giữa các tầng/mô-đun hay không.<br>- Khi đạt mốc 5 lần sai, trạng thái khóa có được đồng bộ chính xác sang các thành phần khác (như chặn các phiên đăng nhập đồng thời) hay không. | - Trải nghiệm người dùng đầu-cuối: người dùng mở app/web, nhập sai mật khẩu 5 lần liên tiếp, nhận thông báo khóa tài khoản rõ ràng, thử đăng nhập lại khi đang bị khóa và thực hiện luồng mở khóa/khôi phục theo quy trình chuẩn. |
| **3. Người thực hiện điển hình** | Thường do **Developer** thực hiện (sử dụng Unit Test framework). | Có thể do **Developer** hoặc **Tester** (đặc biệt ở kiểm thử tích hợp hệ thống/API/dịch vụ) thực hiện. | Thường do **Tester** độc lập thực hiện dựa trên đặc tả yêu cầu hệ thống. |

### Integration Testing

#### Thiết kế giả lập Stub và Driver trong kiến trúc phân tầng

Một hệ thống đặt phòng khách sạn trực tuyến được thiết kế theo kiến trúc phân tầng gồm 4 mô-đun chính theo thứ tự từ trên xuống dưới như sau:

* **Tầng 1 (Mô-đun A — Giao diện & Điều phối đặt phòng):** Tiếp nhận yêu cầu đặt phòng từ người dùng và hiển thị kết quả xác nhận.
* **Tầng 2 (Mô-đun B — Xử lý nghiệp vụ đặt phòng):** Kiểm tra điều kiện khuyến mãi, tính tổng tiền phòng và điều phối giữ phòng.
* **Tầng 3 (Mô-đun C — Quản lý tồn kho phòng):** Truy vấn số lượng phòng trống theo ngày trong cơ sở dữ liệu.
* **Tầng 4 (Mô-đun D — Cổng kết nối thanh toán):** Gửi yêu cầu trừ tiền tới ngân hàng và nhận mã giao dịch.

Hiện tại, tiến độ lập trình của các thành viên trong nhóm không đồng đều: **Mô-đun A** và **Mô-đun B** đã lập trình xong, trong khi **Mô-đun C** và **Mô-đun D** mới đang bắt đầu viết code (chưa có sản phẩm chạy được).

Yêu cầu:

1. Nếu Trưởng nhóm kiểm thử quyết định bắt đầu kiểm thử tích hợp ngay lập tức thay vì chờ đợi, nhóm nên áp dụng chiến lược tích hợp nào (**Top-down**, **Bottom-up** hay **Big Bang**)?
2. Để thực hiện kiểm thử tích hợp giữa **Mô-đun A** và **Mô-đun B** ngay lúc này, nhóm kỹ thuật cần tạo ra **Stub** hay **Driver**? Hãy mô tả cụ thể hành vi giả lập cần có của thành phần này đối với **Mô-đun C** và **Mô-đun D**.
3. Giả sử ở một dự án khác có tình huống ngược lại: **Mô-đun C** và **Mô-đun D** đã viết xong hoàn toàn, còn **Mô-đun A** và **Mô-đun B** chưa lập trình xong. Lúc này nhóm cần áp dụng chiến lược nào và phải viết **Stub** hay **Driver**? Mô tả nhiệm vụ của thành phần giả lập đó.

---

::: info INFO
**Integration Testing (Kiểm thử tích hợp)** là cấp độ kiểm thử diễn ra sau khi từng thành phần đơn lẻ đã vượt qua kiểm thử đơn vị (Unit Testing).

**Mục tiêu cốt lõi:**

- Tập trung phát hiện các khiếm khuyết (Defects) trong **giao diện (interfaces)** và **sự tương tác/giao tiếp dữ liệu (interactions)** giữa các thành phần đã được tích hợp (Component Integration Testing) hoặc giữa các hệ thống/dịch vụ khác nhau (System Integration Testing — như tích hợp qua API, Microservices, cổng thanh toán bên thứ ba).
- Kiểm thử tích hợp **không** kiểm tra lại chi tiết logic nội bộ của từng hàm đơn lẻ (việc này thuộc về Unit Testing), mà tập trung vào việc dữ liệu truyền từ mô-đun này sang mô-đun khác có đúng định dạng, đúng kiểu dữ liệu, đúng thứ tự gọi hàm và xử lý đúng các mã lỗi trả về hay không.

**Bốn phương pháp tích hợp cơ bản (Integration Strategies):**

1. **Big Bang (Tích hợp một lần/Bùng nổ lớn):** Chờ tất cả các mô-đun hoàn thành lập trình xong mới ghép nối toàn bộ lại cùng một lúc để kiểm thử.

- *Ưu điểm:* Không cần tốn công viết các mô-đun giả lập (Stubs và Drivers); phù hợp với hệ thống rất nhỏ.
- *Nhược điểm:* Khó khoanh vùng và xác định nguyên nhân gốc rễ khi phát sinh lỗi; phải chờ đợi lâu mới bắt đầu kiểm thử được; các mô-đun quan trọng không được ưu tiên kiểm thử sớm.

2. **Top-down (Tích hợp từ trên xuống):** Bắt đầu tích hợp và kiểm thử từ các mô-đun điều khiển cấp cao (giao diện người dùng, luồng điều phối chính) xuống dần các mô-đun xử lý nghiệp vụ và truy xuất dữ liệu cấp thấp bên dưới.

- *Công cụ hỗ trợ:* Sử dụng **Stubs (Cuống giả)** để mô phỏng tạm thời các mô-đun cấp dưới chưa được lập trình xong (trả về dữ liệu cố định cho mô-đun cấp trên).
- *Ưu điểm:* Kiểm thử sớm được các luồng điều khiển chính và giao diện người dùng (dễ trình diễn nguyên mẫu sớm cho khách hàng).
- *Nhược điểm:* Các mô-đun xử lý logic cốt lõi và cơ sở dữ liệu ở tầng dưới bị kiểm thử muộn; tốn chi phí viết nhiều Stub.

3. **Bottom-up (Tích hợp từ dưới lên):** Bắt đầu tích hợp và kiểm thử từ các mô-đun nền tảng cấp thấp (thao tác cơ sở dữ liệu, thư viện tính toán lõi, tiện ích hệ thống) đi lên dần các mô-đun điều phối cấp cao.

- *Công cụ hỗ trợ:* Sử dụng **Drivers (Trình điều khiển giả)** để đóng vai trò gọi hàm và truyền dữ liệu đầu vào cho các mô-đun cấp dưới khi mô-đun cấp trên chưa hoàn thiện.
- *Ưu điểm:* Các mô-đun xử lý dữ liệu quan trọng ở tầng thấp được kiểm thử sớm và kỹ lưỡng; dễ khoanh vùng lỗi ở tầng nền tảng.
- *Nhược điểm:* Giao diện người dùng và luồng điều phối tổng thể chỉ nhìn thấy ở giai đoạn cuối cùng; tốn chi phí viết nhiều Driver.

4. **Sandwich/Hybrid (Tích hợp kết hợp):** Kết hợp đồng thời cả hai hướng Top-down (từ tầng giao diện đi xuống) và Bottom-up (từ tầng cơ sở dữ liệu đi lên) để gặp nhau ở tầng xử lý nghiệp vụ trung gian, giúp rút ngắn thời gian chờ đợi.
:::

1. Chiến lược tích hợp phù hợp khi Mô-đun A và B đã xong, còn C và D chưa xong

Nhóm nên áp dụng chiến lược tích hợp **Top-down (Tích hợp từ trên xuống)**.

* **Cơ sở lý thuyết:** Theo giáo trình ISTQB, **Top-down Integration** bắt đầu kiểm thử từ các mô-đun điều khiển cấp cao (như tầng giao diện và điều phối nghiệp vụ ở trên cùng) rồi mở rộng dần xuống các mô-đun cấp thấp bên dưới. Vì **Mô-đun A** (tầng 1) và **Mô-đun B** (tầng 2) đã hoàn thiện trong khi tầng 3 và tầng 4 chưa xong, việc đi từ trên xuống giúp tận dụng ngay phần mã nguồn đã có để kiểm thử sớm luồng tiếp nhận và xử lý nghiệp vụ đặt phòng.

2. Loại thành phần giả lập cần dùng và hành vi mô phỏng cho Mô-đun C và D

Để kiểm thử sự phối hợp giữa **Mô-đun A** và **Mô-đun B** ngay lúc này, nhóm kỹ thuật cần tạo ra các **Stubs (Cuống giả)** cho **Mô-đun C** và **Mô-đun D**.

* **Lý thuyết dẫn chứng:** **Stub** là một thành phần giả lập hoặc chương trình khung tạm thời thay thế cho một mô-đun **cấp dưới** chưa được xây dựng xong, có nhiệm vụ tiếp nhận lời gọi từ mô-đun cấp trên (như Mô-đun B gọi tới Mô-đun C hoặc D) và trả về các giá trị giả định phù hợp để luồng xử lý cấp trên tiếp tục chạy.
* **Hành vi giả lập cụ thể cần có:**
* Đối với **Stub thay cho Mô-đun C (Quản lý tồn kho phòng):** Khi Mô-đun B gọi hàm kiểm tra số lượng phòng trống theo ngày, Stub trả về các bộ dữ liệu giả định theo từng kịch bản kiểm thử — ví dụ: trả về `availableRooms = 5` (còn phòng) để kiểm thử luồng đặt phòng thành công, hoặc trả về `availableRooms = 0` (hết phòng) để kiểm thử luồng báo hết phòng trên giao diện của Mô-đun A.
* Đối với **Stub thay cho Mô-đun D (Cổng kết nối thanh toán):** Khi Mô-đun B gửi yêu cầu thanh toán, Stub giả lập phản hồi thành công kèm mã giao dịch mẫu (ví dụ `status = "SUCCESS", transactionId = "TXN_MOCK_001"`) hoặc giả lập phản hồi thất bại/hết thời gian chờ (`status = "TIMEOUT"`) để kiểm tra cách Mô-đun B và A xử lý kết quả thanh toán.

3. Chiến lược và thành phần giả lập khi Mô-đun C và D đã xong, còn A và B chưa xong

Trong trường hợp đảo ngược này (**Mô-đun C** và **Mô-đun D** ở tầng dưới đã hoàn thiện, còn **Mô-đun A** và **Mô-đun B** ở tầng trên chưa xong), nhóm cần áp dụng chiến lược **Bottom-up (Tích hợp từ dưới lên)** và sử dụng **Drivers (Trình điều khiển giả)**.

* **Lý thuyết dẫn chứng:** **Bottom-up Integration** bắt đầu tích hợp và kiểm thử từ các thành phần nền tảng ở tầng thấp đi lên các tầng cao hơn. **Driver** là một mô-đun giả lập đóng vai trò như một thành phần **cấp trên** tạm thời, có nhiệm vụ khởi tạo dữ liệu đầu vào, gọi hàm của mô-đun cấp dưới đang được kiểm thử (Mô-đun C hoặc D) và ghi nhận/hiển thị kết quả trả về.
* **Nhiệm vụ cụ thể của Driver:** Driver sẽ trực tiếp gọi các hàm truy vấn tồn kho của **Mô-đun C** (truyền vào mã khách sạn, ngày nhận/trả phòng) và gọi các hàm xử lý thanh toán của **Mô-đun D** (truyền vào số tiền, thông tin thẻ/giao dịch) theo các bộ dữ liệu kiểm thử đã thiết kế, sau đó đối chiếu giá trị trả về từ C và D với kết quả kỳ vọng mà không cần chờ Mô-đun A và B hoàn thiện.

#### Phân tích rủi ro của chiến lược Big Bang trong dự án thực tế

Một công ty phát triển phần mềm gồm 6 lập trình viên cùng xây dựng một hệ thống **Quản lý chuỗi cung ứng và giao nhận hàng hóa** gồm 12 mô-đun chức năng khác nhau (Quản lý đơn hàng, Định tuyến xe tải, Quản lý kho bãi, Tính cước vận chuyển, Theo dõi GPS, Xuất hóa đơn điện tử...).

- Trong suốt 2 tháng đầu, mỗi lập trình viên làm việc độc lập trên từng mô-đun được phân công và chỉ chạy kiểm thử đơn vị (Unit Test) cục bộ trên máy cá nhân.
- Đến tuần cuối cùng trước ngày bàn giao cho khách hàng, Trưởng nhóm kỹ thuật quyết định áp dụng chiến lược **Big Bang Integration**: ghép toàn bộ 12 mô-đun lại với nhau trong một buổi chiều và bàn giao cho đội ngũ Kiểm thử viên (Tester) kiểm tra tổng thể.
- Ngay khi chạy thử luồng tạo đơn hàng và điều phối xe tải, hệ thống liên tục báo lỗi treo ứng dụng và sai lệch số liệu cước phí. Tuy nhiên, đội ngũ phát triển mất tới 4 ngày họp mà vẫn chưa xác định được lỗi nằm ở mô-đun nào, dẫn đến dự án trễ hạn bàn giao nghiêm trọng.

Yêu cầu:

1. Dựa trên lý thuyết về các chiến lược kiểm thử tích hợp, hãy giải thích **3 nguyên nhân cốt lõi** khiến chiến lược **Big Bang** thất bại trong dự án này.
2. Nếu được quay lại đầu dự án, bạn sẽ đề xuất chiến lược tích hợp nào thay thế (**Incremental Integration** — tích hợp gia tăng theo hướng Top-down, Bottom-up hoặc Hybrid) và giải thích tại sao cách tiếp cận đó giúp khắc phục triệt để các nhược điểm trên?

---

1. Chiến lược **Big Bang Integration** ghép toàn bộ các mô-đun lại cùng một lúc sau khi đã hoàn thiện lập trình. Trong dự án chuỗi cung ứng gồm 12 mô-đun này, thất bại xuất phát từ 3 nguyên nhân đặc trưng:

- **Khó cô lập và truy vết nguyên nhân gốc rễ khi phát sinh lỗi:** Khi ghép đồng thời cả 12 mô-đun (từ quản lý đơn hàng, định tuyến xe tải, kho bãi đến tính cước và xuất hóa đơn), một lỗi hiển thị sai số liệu cước phí hoặc treo hệ thống có thể bắt nguồn từ sự sai lệch cấu trúc dữ liệu ở bất kỳ điểm giao tiếp nào giữa các mô-đun. Việc thiếu các bước tích hợp trung gian khiến đội ngũ tốn nhiều ngày dò tìm giữa một mạng lưới tương tác phức tạp.
- **Độ trễ lớn trong việc phát hiện lỗi giao diện và hiệu ứng dồn ứ cuối dự án:** Các lỗi giao tiếp giữa các mô-đun bị dồn tích suốt 2 tháng chỉ chạy Unit Test cục bộ, đến tuần cuối cùng mới bùng phát đồng loạt. Khi phát hiện nhiều lỗi nghiêm trọng sát hạn bàn giao, nhóm không còn đủ quỹ thời gian để vừa sửa lỗi tích hợp vừa thực hiện kiểm thử hồi quy đầy đủ (Regression Testing), dẫn đến trễ tiến độ.
- **Không ưu tiên kiểm thử sớm các mô-đun trọng yếu:** Các mô-đun xương sống như quản lý đơn hàng, tính cước vận chuyển và điều phối xe tải không được kiểm thử tích hợp sớm theo mức độ rủi ro mà bị ghép chung trong một lần duy nhất, khiến toàn bộ luồng nghiệp vụ chính bị tắc nghẽn ngay từ lần chạy đầu tiên.

2. Nếu được lựa chọn lại từ đầu cho một hệ thống 12 mô-đun có nhiều luồng nghiệp vụ liên kết, giải pháp tối ưu là áp dụng **Kiểm thử tích hợp gia tăng (Incremental Integration Testing)** — cụ thể là kết hợp linh hoạt theo hướng **Sandwich/Hybrid** (tích hợp từ tầng giao diện/luồng nghiệp vụ chính đi xuống kết hợp tích hợp các mô-đun dữ liệu/tính toán nền tảng từ dưới lên).

- **Khoanh vùng lỗi nhanh và chính xác:** Mỗi lần chỉ thêm một hoặc một nhóm nhỏ mô-đun đã được kiểm chứng vào phần hệ thống đã ổn định trước đó. Nếu phát sinh lỗi, phạm vi nghi ngờ thu hẹp ngay vào các giao diện mới ghép nối.
- **Phát hiện lỗi sớm và đều đặn theo tiến độ:** Kiểm thử tích hợp diễn ra từng phần song song với quá trình hoàn thiện mô-đun thay vì dồn hết vào tuần cuối, giúp giảm áp lực sửa lỗi sát hạn chót và tăng độ ổn định của bản dựng qua từng bước.
- **Kiểm soát rủi ro hiệu quả:** Các mô-đun có mức độ phụ thuộc cao hoặc rủi ro lớn (như tính cước vận chuyển, quản lý đơn hàng) được tích hợp và kiểm thử sớm hơn.

#### Nhận diện lỗi tích hợp (Integration Defects) và phân biệt với lỗi đơn vị (Unit Defects)

Trong một ứng dụng ví điện tử có tính năng **"Chuyển tiền bằng mã QR"**, hệ thống bao gồm sự phối hợp của 3 thành phần:

- **Thành phần 1 (`QRScannerModule`):** Đọc hình ảnh mã QR từ camera và giải mã thành chuỗi dữ liệu JSON chứa thông tin tài khoản nhận.
- **Thành phần 2 (`TransferValidationService`):** Nhận chuỗi dữ liệu từ `QRScannerModule`, kiểm tra định dạng số tài khoản, hạn mức giao dịch và số dư ví.
- **Thành phần 3 (`CoreLedgerAPI`):** Dịch vụ hạch toán lõi nhận lệnh chuyển tiền và thực hiện trừ/cộng số dư trong cơ sở dữ liệu.

Khi triển khai kiểm thử, nhóm dự án ghi nhận 4 lỗi sau:

- **Lỗi 1:** Khi quét mã QR, `QRScannerModule` xuất ra trường số tiền dưới dạng chuỗi văn bản có dấu phẩy ngăn cách hàng nghìn (ví dụ: `"500,000"`), trong khi `TransferValidationService` lại mong đợi nhận đầu vào là kiểu số thực (`500000.0`), dẫn đến lỗi ép kiểu dữ liệu (`NumberFormatException`) khi hai thành phần truyền dữ liệu cho nhau.
- **Lỗi 2:** Bên trong hàm tính phí giao dịch của riêng `TransferValidationService`, lập trình viên viết sai công thức tính thuế VAT (nhân `0.1` thay vì `0.08`) khi truyền tham số nội bộ.
- **Lỗi 3:** Khi `TransferValidationService` gửi yêu cầu sang `CoreLedgerAPI` nhưng kết nối mạng bị ngắt quãng trong 5 giây, `TransferValidationService` tự động gửi lại yêu cầu lần thứ 2 mà không kèm mã định danh giao dịch duy nhất (`Idempotency Key`), khiến `CoreLedgerAPI` trừ tiền của người dùng 2 lần liên tiếp.
- **Lỗi 4:** `QRScannerModule` không thể nhận diện được mã QR khi hình ảnh bị xoay nghiêng 45 độ, dù việc xử lý ảnh diễn ra hoàn toàn nội bộ bên trong mô-đun này trước khi gửi dữ liệu đi.

Yêu cầu:

1. Hãy phân loại 4 lỗi trên: Lỗi nào thuộc phạm vi **Integration Defects (Lỗi tích hợp)** và lỗi nào thuộc phạm vi **Unit/Component Defects (Lỗi đơn vị thành phần)**? Giải thích rõ cơ sở phân loại.
2. Đối với hai lỗi tích hợp mà bạn đã xác định, hãy chỉ ra loại hình kiểm thử tích hợp tương ứng (**Component Integration Testing** hay **System Integration Testing**) nếu biết rằng `QRScannerModule` và `TransferValidationService` nằm trong cùng một ứng dụng di động, còn `CoreLedgerAPI` là một hệ thống dịch vụ độc lập trên máy chủ ngân hàng lõi.

---

1. **Integration Defects** là các khiếm khuyết liên quan đến giao diện, truyền nhận dữ liệu, định dạng/kiểu dữ liệu hoặc cơ chế phối hợp giữa các thành phần/hệ thống khi tương tác với nhau; còn **Unit/Component Defects** là các khiếm khuyết nằm trong logic nội tại của một thành phần độc lập.

* **Lỗi 1 (`"500,000"` dạng chuỗi gặp `NumberFormatException` khi truyền sang `TransferValidationService` mong đợi số thực):** Thuộc **Integration Defect (Lỗi tích hợp)**. Nguyên nhân nằm ở sự bất tương thích về định dạng và kiểu dữ liệu tại giao diện trao đổi thông tin giữa hai thành phần `QRScannerModule` và `TransferValidationService`.
* **Lỗi 2 (Sai công thức tính thuế VAT nhân `0.1` thay vì `0.08` bên trong hàm tính phí của `TransferValidationService`):** Thuộc **Unit/Component Defect (Lỗi đơn vị thành phần)**. Đây là lỗi sai logic tính toán nội bộ trong một hàm/thành phần riêng lẻ, không phát sinh từ việc ghép nối hay giao tiếp giữa các mô-đun.
* **Lỗi 3 (`TransferValidationService` gửi lại yêu cầu lần 2 thiếu `Idempotency Key` khi mạng ngắt quãng 5 giây khiến `CoreLedgerAPI` trừ tiền 2 lần):** Thuộc **Integration Defect (Lỗi tích hợp)**. Lỗi thể hiện rõ qua cơ chế giao tiếp, xử lý lỗi mạng/gửi lại và tính nhất quán trạng thái giao dịch giữa hai thành phần/dịch vụ khi tương tác với nhau.
* **Lỗi 4 (`QRScannerModule` không nhận diện được mã QR xoay nghiêng 45 độ do thuật toán xử lý ảnh nội bộ):** Thuộc **Unit/Component Defect (Lỗi đơn vị thành phần)**. Đây là hạn chế/khiếm khuyết trong logic xử lý ảnh nội bộ của riêng thành phần `QRScannerModule` trước khi truyền kết quả sang thành phần khác.

2. Phân loại loại hình kiểm thử tích hợp cho hai lỗi tích hợp

* **Lỗi 1 (giữa `QRScannerModule` và `TransferValidationService` cùng nằm trong một ứng dụng di động):** Thuộc **Component Integration Testing (Kiểm thử tích hợp thành phần)**, vì kiểm tra sự tương tác và truyền dữ liệu giữa các thành phần/mô-đun nằm bên trong cùng một ứng dụng phần mềm.
* **Lỗi 3 (giữa `TransferValidationService` trong ứng dụng di động và `CoreLedgerAPI` là dịch vụ độc lập trên máy chủ ngân hàng lõi):** Thuộc **System Integration Testing (Kiểm thử tích hợp hệ thống)**, vì kiểm tra sự tương tác, truyền thông điệp và đồng bộ trạng thái giữa các hệ thống/dịch vụ riêng biệt qua giao diện/API bên ngoài.

#### Lựa chọn chiến lược tích hợp tối ưu cho các dự án đặc thù

Bạn là Test Lead cần tư vấn chiến lược kiểm thử tích hợp (chọn một trong các phương pháp: **Top-down**, **Bottom-up**, **Big Bang**, hoặc **Sandwich/Hybrid**) cho 3 dự án dưới đây:

- **Dự án 1:** Xây dựng một ứng dụng di động thương mại điện tử mới cho một startup đang cần bản mẫu chạy được phần giao diện và luồng duyệt sản phẩm hoàn chỉnh trong 2 tuần tới để trình diễn (Demo) cho các nhà đầu tư gọi vốn, trong khi hệ thống thanh toán và quản lý kho phía dưới chưa hoàn thiện.
- **Dự án 2:** Xây dựng một nền tảng xử lý dữ liệu lớn (Big Data Engine) và hệ thống tính toán rủi ro tín dụng lõi cho ngân hàng. Trọng tâm của dự án là độ chính xác tuyệt đối của các thư viện thuật toán toán học và tốc độ truy xuất cơ sở dữ liệu ở tầng dưới; phần giao diện quản trị bên trên rất đơn giản và sẽ được làm sau cùng.
- **Dự án 3:** Xây dựng một công cụ tiện ích nhỏ chuyển đổi định dạng tệp tin văn bản gồm vỏn vẹn 3 mô-đun đơn giản do một lập trình viên viết xong toàn bộ trong 3 ngày.

Yêu cầu: Với mỗi dự án trên, hãy chọn **chiến lược kiểm thử tích hợp phù hợp nhất** và giải thích ngắn gọn lý do lựa chọn dựa trên đặc điểm kỹ thuật và mục tiêu kinh doanh của từng dự án.

---

Dựa trên đặc điểm kiến trúc, quy mô và mục tiêu của từng dự án theo **Nguyên lý 6 (Kiểm thử phụ thuộc vào ngữ cảnh)** và các chiến lược kiểm thử tích hợp:

1. **Dự án 1 (Ứng dụng di động thương mại điện tử cần bản Demo giao diện và luồng duyệt sản phẩm trong 2 tuần, tầng thanh toán/kho chưa xong):**

- **Chiến lược phù hợp nhất:** **Top-down Integration (Tích hợp từ trên xuống)**.
- **Lý do lựa chọn:** Tầng giao diện và luồng điều hướng phía trên đã sẵn sàng và là trọng tâm cần trình diễn cho nhà đầu tư trong 2 tuần tới, trong khi các dịch vụ thanh toán và quản lý kho ở tầng dưới chưa hoàn thiện. Chiến lược Top-down cho phép ghép nối các mô-đun cấp trên sớm và dùng **Stub** giả lập cho tầng thanh toán/tồn kho để chạy được luồng Demo hoàn chỉnh đúng tiến độ.

2. **Dự án 2 (Nền tảng Big Data Engine và tính toán rủi ro tín dụng lõi ngân hàng, ưu tiên độ chính xác thuật toán và truy xuất dữ liệu tầng dưới, giao diện làm sau):**

- **Chiến lược phù hợp nhất:** **Bottom-up Integration (Tích hợp từ dưới lên)**.
- **Lý do lựa chọn:** Các mô-đun nền tảng ở tầng dưới (xử lý dữ liệu lớn, truy xuất cơ sở dữ liệu, thuật toán tính điểm rủi ro tín dụng) đóng vai trò quyết định độ chính xác và hiệu năng cốt lõi của hệ thống, đồng thời phần giao diện trên cùng chưa được ưu tiên xây dựng. Chiến lược Bottom-up giúp kiểm thử tích hợp sớm và kỹ lưỡng các thành phần nền tảng này bằng **Driver** trước khi ghép lên các tầng điều phối cao hơn.

3. **Dự án 3 (Công cụ tiện ích nhỏ chuyển đổi định dạng tệp văn bản gồm 3 mô-đun đơn giản, viết xong toàn bộ trong 3 ngày):**

- **Chiến lược phù hợp nhất:** **Big Bang Integration (Tích hợp một lần)**.
- **Lý do lựa chọn:** Quy mô hệ thống rất nhỏ (chỉ 3 mô-đun đơn giản), cấu trúc giao diện ít phức tạp và thời gian hoàn thiện ngắn (3 ngày). Trong ngữ cảnh này, chi phí viết Stub hoặc Driver cho từng bước nhỏ sẽ tốn kém hơn lợi ích mang lại, nên việc ghép nối trực tiếp sau khi hoàn thiện cả 3 mô-đun là hợp lý, miễn là đã thực hiện kiểm thử đơn vị cẩn thận cho từng mô-đun trước đó.

### System Testing

#### Thiết kế kịch bản kiểm thử hệ thống đầu-cuối (End-to-End Functional System Testing)

Bạn phụ trách kiểm thử hệ thống cho một nền tảng **Đặt vé xe khách liên tỉnh trực tuyến**. Một luồng nghiệp vụ cốt lõi được mô tả trong tài liệu đặc tả yêu cầu như sau:

- Hành khách tìm chuyến xe theo điểm đi, điểm đến và ngày khởi hành; hệ thống hiển thị danh sách chuyến xe còn ghế trống và giá vé theo từng hạng ghế (Ghế ngồi thường, Giường nằm tiêu chuẩn, Phòng VIP).
- Hành khách chọn tối đa `4 ghế` trên một đơn đặt vé, nhập thông tin hành khách (họ tên, số điện thoại, điểm đón/trả) và áp dụng mã giảm giá (nếu có).
- Hệ thống giữ chỗ tạm thời trong `10 phút` để hành khách thanh toán qua ví điện tử hoặc thẻ ngân hàng.
- Nếu thanh toán thành công trong `10 phút`: ghế được chuyển sang trạng thái "Đã bán", xuất vé điện tử có mã QR và gửi thông báo xác nhận.
- Nếu hết `10 phút` mà chưa thanh toán (hoặc thanh toán thất bại): hệ thống tự động hủy giữ chỗ, trả lại ghế trống cho người khác đặt và không xuất vé.

Yêu cầu:

1. Hãy thiết kế **ít nhất 5 kịch bản kiểm thử hệ thống (System Test Cases)** bao quát cả luồng thành công lẫn các luồng ngoại lệ/điều kiện biên của quy trình trên (mỗi kịch bản cần nêu rõ: *Mục tiêu kiểm thử*, *Điều kiện tiên quyết/Dữ liệu đầu vào*, *Các bước thực hiện chính* và *Kết quả mong đợi ở cấp độ toàn hệ thống*).
2. Nêu rõ điểm khác biệt giữa việc kiểm thử luồng này ở **System Testing** so với việc kiểm thử từng thành phần riêng lẻ ở **Unit Testing** và kiểm thử ghép nối cặp mô-đun ở **Integration Testing**.

---

::: info INFO
**System Testing (Kiểm thử hệ thống)** là cấp độ kiểm thử đánh giá **toàn bộ hệ thống phần mềm hoặc sản phẩm hoàn chỉnh** trong một môi trường tương đương hoặc mô phỏng sát nhất với môi trường vận hành thực tế (Production).

**Đối tượng kiểm thử và Tài liệu căn cứ (Test Objects & Test Basis):**

- **Đối tượng kiểm thử:** Toàn bộ hệ thống phần mềm tích hợp hoàn chỉnh (bao gồm giao diện người dùng, luồng xử lý nghiệp vụ đầu-cuối, cơ sở dữ liệu, cấu hình hệ thống và các tích hợp liên quan).
- **Tài liệu căn cứ:** Tài liệu đặc tả yêu cầu hệ thống/yêu cầu phần mềm (**SRS**), tài liệu thiết kế kiến trúc cấp cao (**HLD**), đặc tả trường hợp sử dụng (**Use Cases**/**User Stories**), tài liệu yêu cầu phi chức năng (hiệu năng, bảo mật, khả năng tương thích...) và tài liệu hướng dẫn người dùng/vận hành.

**Mục tiêu cốt lõi của System Testing:**

- Đánh giá xem hệ thống có đáp ứng đầy đủ các **yêu cầu chức năng (Functional Requirements)** và **yêu cầu phi chức năng (Non-functional Requirements)** đã đề ra hay không.
- Kiểm tra các luồng nghiệp vụ trọn vẹn từ đầu đến cuối (**End-to-End Flows**) dưới góc nhìn của hệ thống tổng thể, bao gồm cả xử lý ngoại lệ, thông báo lỗi, phân quyền và tính toàn vẹn dữ liệu.
- Cung cấp thông tin khách quan về mức độ sẵn sàng và rủi ro chất lượng của toàn bộ hệ thống trước khi chuyển sang kiểm thử chấp nhận (**Acceptance Testing**) hoặc phát hành.

**Môi trường và Người thực hiện:**

- Thường do đội ngũ **Kiểm thử viên (Tester) độc lập** thực hiện nhằm đảm bảo tính khách quan, tránh thiên kiến từ phía người viết mã nguồn.
- Môi trường kiểm thử hệ thống (**System Test Environment/Staging**) cần được cấu hình và dữ liệu hóa càng giống môi trường vận hành thực tế càng tốt.
:::

1. Các kịch bản kiểm thử hệ thống (System Test Cases) tiêu biểu

**System Testing** kiểm tra toàn bộ hệ thống phần mềm tích hợp hoàn chỉnh dựa trên tài liệu đặc tả yêu cầu hệ thống (**SRS**/**Use Cases**), bao quát cả luồng xử lý chuẩn (Happy Path), các giá trị biên và các luồng ngoại lệ/xử lý lỗi trên toàn bộ luồng nghiệp vụ đầu-cuối (**End-to-End**).

Với luồng đặt vé xe khách liên tỉnh trên, ta thiết kế 5 kịch bản kiểm thử hệ thống như sau:

**Kịch bản 1 (Luồng đặt và thanh toán thành công trong thời hạn giữ chỗ):**

* *Mục tiêu kiểm thử:* Xác minh toàn bộ luồng đặt vé thành công, xuất vé điện tử và cập nhật trạng thái ghế trên hệ thống khi thanh toán hoàn tất trong vòng `10 phút`.
* *Điều kiện tiên quyết/Dữ liệu đầu vào:* Chuyến xe còn ít nhất `4` ghế trống trên cùng hạng ghế (ví dụ: Giường nằm tiêu chuẩn), mã giảm giá hợp lệ, tài khoản ví điện tử/thẻ ngân hàng đủ số dư.
* *Các bước thực hiện chính:* Tìm chuyến xe theo điểm đi, điểm đến, ngày khởi hành; chọn `2` ghế; nhập đầy đủ thông tin hành khách và điểm đón/trả; áp dụng mã giảm giá; xác nhận đặt chỗ và hoàn tất thanh toán ở phút thứ `3` (nhỏ hơn `10 phút`).
* *Kết quả mong đợi ở cấp độ toàn hệ thống:* Đơn hàng chuyển sang trạng thái "Đã thanh toán/Thành công", `2` ghế chuyển sang trạng thái "Đã bán" trên sơ đồ xe cho mọi người dùng khác, hệ thống sinh vé điện tử kèm mã QR hợp lệ và gửi thông báo xác nhận tới hành khách.

**Kịch bản 2 (Giá trị biên số lượng ghế — Đặt tối đa `4` ghế và vượt quá giới hạn `5` ghế):**

* *Mục tiêu kiểm thử:* Kiểm tra quy tắc giới hạn số lượng ghế tối đa (`4` ghế/đơn) ở giá trị biên hợp lệ (`4`) và giá trị biên không hợp lệ (`5`).
* *Điều kiện tiên quyết/Dữ liệu đầu vào:* Chuyến xe còn tối thiểu `6` ghế trống.
* *Các bước thực hiện chính:* Thử chọn `5` ghế trên cùng một đơn đặt vé; sau đó bỏ chọn bớt để giữ lại đúng `4` ghế và tiếp tục điền thông tin đặt vé.
* *Kết quả mong đợi ở cấp độ toàn hệ thống:* Khi chọn ghế thứ `5`, hệ thống chặn thao tác và hiển thị thông báo cảnh báo rõ ràng về giới hạn tối đa `4` ghế mỗi đơn; khi giữ đúng `4` ghế, hệ thống cho phép tiếp tục luồng giữ chỗ và thanh toán bình thường.

**Kịch bản 3 (Luồng ngoại lệ — Hết thời gian giữ chỗ `10 phút` chưa thanh toán):**

* *Mục tiêu kiểm thử:* Xác minh cơ chế tự động hủy giữ chỗ và nhả ghế trống khi quá thời hạn `10 phút` mà giao dịch thanh toán chưa hoàn tất.
* *Điều kiện tiên quyết/Dữ liệu đầu vào:* Chuyến xe có ghế đang ở trạng thái "Đang giữ chỗ tạm thời" cho một phiên đặt vé.
* *Các bước thực hiện chính:* Thực hiện đặt giữ `2` ghế, chuyển sang màn hình thanh toán nhưng không thực hiện thanh toán và chờ vượt qua mốc `10 phút` (ví dụ `10 phút 05 giây`), sau đó thử thanh toán trễ hoặc kiểm tra trạng thái ghế từ một phiên người dùng khác.
* *Kết quả mong đợi ở cấp độ toàn hệ thống:* Sau khi hết `10 phút`, hệ thống tự động hủy giữ chỗ, chuyển `2` ghế trở lại trạng thái "Còn trống" để hành khách khác có thể đặt, không xuất vé điện tử và từ chối/xử lý an toàn nếu phiên cũ cố tình thanh toán trễ.

**Kịch bản 4 (Luồng ngoại lệ — Thanh toán thất bại do hết số dư hoặc hủy giao dịch tại cổng thanh toán):**

* *Mục tiêu kiểm thử:* Đảm bảo khi thanh toán thất bại, hệ thống không xuất vé sai và giải phóng ghế giữ chỗ đúng quy định.
* *Điều kiện tiên quyết/Dữ liệu đầu vào:* Đơn vé đang ở trạng thái chờ thanh toán; phương thức thanh toán được chọn sẽ trả về trạng thái thất bại (ví dụ: không đủ số dư hoặc người dùng bấm hủy thanh toán).
* *Các bước thực hiện chính:* Chọn ghế, nhập thông tin, chuyển sang cổng thanh toán và thực hiện thao tác gây thất bại/hủy giao dịch; kiểm tra lại lịch sử vé và sơ đồ ghế của chuyến xe.
* *Kết quả mong đợi ở cấp độ toàn hệ thống:* Đơn vé hiển thị trạng thái "Thanh toán thất bại/Đã hủy", không phát sinh vé điện tử có mã QR, số tiền không bị trừ sai và ghế được trả về trạng thái khả dụng theo đúng quy tắc của hệ thống.

**Kịch bản 5 (Luồng nghiệp vụ — Áp dụng mã giảm giá không hợp lệ hoặc hết hạn):**

* *Mục tiêu kiểm thử:* Xác minh tính chính xác của việc kiểm tra điều kiện mã giảm giá và tính toán tổng tiền trước khi thanh toán.
* *Điều kiện tiên quyết/Dữ liệu đầu vào:* Mã giảm giá đã hết hạn sử dụng hoặc không áp dụng cho tuyến đường/hạng ghế đã chọn; đơn đặt vé có tổng giá trị ban đầu xác định.
* *Các bước thực hiện chính:* Chọn ghế, nhập mã giảm giá không hợp lệ và bấm áp dụng; kiểm tra giá hiển thị trước khi xác nhận thanh toán.
* *Kết quả mong đợi ở cấp độ toàn hệ thống:* Hệ thống từ chối áp dụng mã, hiển thị thông báo lý do rõ ràng và giữ nguyên mức giá gốc chính xác để hành khách quyết định tiếp tục hay hủy.

2. Điểm khác biệt giữa System Testing, Unit Testing và Integration Testing trên cùng luồng này

- **Unit Testing:** Chỉ kiểm tra các thành phần/hàm đơn lẻ tách biệt khỏi hệ thống tổng thể (ví dụ: hàm tính tổng tiền vé theo hạng ghế và số lượng ghế, hoặc hàm kiểm tra điều kiện đếm ngược `10 phút`).
- **Integration Testing:** Chỉ tập trung vào giao diện và sự phối hợp giữa các mô-đun/dịch vụ cụ thể (ví dụ: mô-đun giữ chỗ giao tiếp với cơ sở dữ liệu để khóa ghế, hoặc mô-đun đặt vé gọi API cổng thanh toán và nhận mã phản hồi).
- **System Testing:** Kiểm tra **toàn bộ hệ thống hoàn chỉnh** theo luồng nghiệp vụ đầu-cuối từ góc độ người dùng/hệ thống tổng thể — đảm bảo tất cả các bước từ tìm kiếm, chọn ghế, áp mã, giữ chỗ, thanh toán, nhả ghế khi hết hạn cho tới xuất vé QR và gửi thông báo đều vận hành nhất quán, đúng đặc tả hệ thống trong môi trường mô phỏng thực tế.

#### Phân tích yêu cầu phi chức năng trong System Testing

Một hệ thống **Thi trắc nghiệm trực tuyến toàn quốc** dành cho `50.000 thí sinh` cùng tham gia làm bài trong khung giờ từ `08:00` đến `09:30` sáng. Tài liệu đặc tả yêu cầu hệ thống (SRS) quy định một số tiêu chí chất lượng quan trọng sau:

- Thời gian tải trang danh sách câu hỏi và chuyển câu hỏi không vượt quá `2 giây` khi có tối đa `20.000 người dùng đồng thời` (Concurrent Users).
- Thí sinh chỉ có thể xem và làm bài thi của chính mình; không thể truy cập trực tiếp vào đường dẫn (URL) kết quả hoặc đề thi của thí sinh khác bằng cách thay đổi tham số ID trên thanh địa chỉ.
- Giao diện hiển thị rõ ràng, dễ đọc trên cả máy tính để bàn và điện thoại di động phổ biến, tự động lưu đáp án tạm thời mỗi `15 giây` và không mất bài làm khi mạng internet của thí sinh chập chờn rồi khôi phục lại.

Yêu cầu:

1. Dựa trên phạm vi của **System Testing**, hãy xác định **4 loại kiểm thử phi chức năng (Non-functional Testing)** trọng tâm cần thực hiện cho các yêu cầu trên (ví dụ: hiệu năng, bảo mật, khả năng sử dụng, khả năng tương thích, độ tin cậy...).
2. Với từng loại kiểm thử đã xác định, hãy đề xuất **1 tình huống kiểm thử cụ thể** gắn với bối cảnh hệ thống thi trắc nghiệm trực tuyến trên.

---

1. **System Testing** không chỉ kiểm tra chức năng làm gì (**Functional Testing**) mà còn đánh giá hệ thống hoạt động tốt như thế nào (**Non-functional Testing**). Từ các yêu cầu của hệ thống thi trắc nghiệm trực tuyến cho `50.000 thí sinh` (`20.000` người dùng đồng thời), ta xác định 4 loại kiểm thử phi chức năng trọng tâm sau:

- **Kiểm thử hiệu năng (Performance Testing — cụ thể là Load Testing/Stress Testing):** Đánh giá tốc độ phản hồi, thông lượng và độ ổn định của hệ thống dưới mức tải mục tiêu (`20.000` người dùng đồng thời) và tải đỉnh (`50.000` thí sinh truy cập tập trung quanh mốc `08:00`).
- **Kiểm thử bảo mật (Security Testing):** Đánh giá khả năng kiểm soát truy cập, chống gian lận và bảo vệ dữ liệu bài thi/kết quả của từng thí sinh trước các hành vi truy cập trái phép.
- **Kiểm thử khả năng tương thích (Compatibility Testing):** Đảm bảo hệ thống hiển thị và hoạt động đúng trên đa dạng trình duyệt, hệ điều hành và thiết bị (máy tính để bàn, điện thoại di động).
- **Kiểm thử độ tin cậy/Khả năng phục hồi (Reliability/Recoverability Testing):** Đánh giá khả năng duy trì dữ liệu và phục hồi trạng thái làm bài an toàn khi đường truyền mạng của người dùng bị gián đoạn rồi kết nối lại.

2. Tình huống kiểm thử cụ thể cho từng loại kiểm thử

- **Kiểm thử hiệu năng (Performance Testing):** Giả lập đồng thời `20.000` thí sinh thực hiện thao tác tải trang danh sách câu hỏi và chuyển đổi câu hỏi liên tục trong khung giờ cao điểm, đo thời gian phản hồi trung bình và phân vị cao (như P95/P99) để xác minh có đáp ứng ngưỡng không quá `2 giây` hay không.
- **Kiểm thử bảo mật (Security Testing):** Đăng nhập bằng tài khoản của Thí sinh A, sau đó cố tình sửa tham số `candidateId` hoặc `examId` trực tiếp trên thanh địa chỉ URL (hoặc yêu cầu gửi lên máy chủ) sang ID của Thí sinh B để xem đề thi hoặc kết quả của Thí sinh B; kết quả mong đợi là hệ thống từ chối truy cập (trả về lỗi phân quyền `403 Forbidden` hoặc chuyển hướng an toàn) và không làm lộ dữ liệu.
- **Kiểm thử khả năng tương thích (Compatibility Testing):** Mở giao diện làm bài trắc nghiệm trên các tổ hợp trình duyệt và thiết bị phổ biến (ví dụ: Chrome/Safari trên điện thoại iOS/Android màn hình nhỏ và Chrome/Edge trên máy tính), kiểm tra bố cục câu hỏi, nút chọn đáp án và nút nộp bài không bị che khuất, vỡ giao diện hoặc lệch vị trí bấm.
- **Kiểm thử độ tin cậy/Khả năng phục hồi (Reliability/Recoverability Testing):** Thí sinh đã chọn đáp án cho các câu hỏi và hệ thống đã tự động lưu tạm mỗi `15 giây`; sau đó ngắt kết nối mạng của thiết bị trong khoảng `30 - 45 giây` khi thí sinh tiếp tục chọn thêm đáp án, rồi bật lại mạng và kiểm tra xem các đáp án đã lưu trước đó và thao tác sau khi có mạng có được bảo toàn và đồng bộ đúng lên máy chủ hay không.

#### Đánh giá môi trường kiểm thử và sự sai lệch với môi trường vận hành thực tế

Một dự án xây dựng phần mềm **Quản lý hóa đơn bán lẻ** cho chuỗi siêu thị có `120 cửa hàng`. Trong suốt giai đoạn **System Testing**, đội ngũ Tester thực hiện kiểm thử trên một môi trường có cấu hình như sau:

- Máy chủ ứng dụng và cơ sở dữ liệu chỉ có cấu hình bằng `1/4` so với máy chủ vận hành thực tế (Production).
- Cơ sở dữ liệu trên môi trường kiểm thử chỉ có khoảng `500 bản ghi hóa đơn mẫu`, trong khi thực tế mỗi ngày toàn chuỗi phát sinh khoảng `250.000 hóa đơn` và tích lũy hàng chục triệu bản ghi sau một năm.
- Một số quy tắc phân quyền người dùng (ví dụ: thu ngân cửa hàng không được phép tự ý hủy hóa đơn đã xuất sau khi chốt ca) chưa được cấu hình giống như tài liệu đặc tả vận hành thực tế.

Khi đưa phần mềm lên môi trường thực tế, hệ thống chạy chậm nghiêm trọng khi xuất báo cáo doanh thu cuối tháng và phát sinh lỗi phân quyền ở cấp cửa hàng, dù trước đó đội ngũ Tester đã kiểm thử rất kỹ trên môi trường nội bộ.

Yêu cầu:

1. Phân tích nguyên nhân dẫn đến việc các vấn đề trên không bộc lộ đầy đủ trong giai đoạn **System Testing** tại môi trường nội bộ.
2. Dựa trên yêu cầu về môi trường của **System Testing**, bạn hãy đề xuất **3 biện pháp khắc phục** để nâng cao độ tin cậy của môi trường kiểm thử hệ thống trong các dự án tiếp theo.

---

1. **System Testing** cần được thực hiện trên một môi trường tương đương hoặc mô phỏng sát nhất với môi trường vận hành thực tế (**Production**). Trong tình huống này, các sự cố lọt qua System Testing là do sự sai lệch nghiêm trọng giữa môi trường kiểm thử và môi trường thực tế ở 3 điểm:

- **Quy mô hạ tầng và khối lượng dữ liệu quá nhỏ so với thực tế:** Máy chủ chỉ có cấu hình `1/4` Production và cơ sở dữ liệu chỉ có `500` bản ghi hóa đơn mẫu, trong khi thực tế có `120` cửa hàng, phát sinh `250.000` hóa đơn/ngày và hàng chục triệu bản ghi tích lũy. Với khối lượng dữ liệu nhỏ, các câu lệnh truy vấn báo cáo doanh thu cuối tháng chưa tối ưu (thiếu chỉ mục, quét toàn bảng, tính toán nặng) vẫn chạy nhanh nên không bộc lộ điểm nghẽn hiệu năng.
- **Cấu hình nghiệp vụ và phân quyền không phản ánh đúng quy trình vận hành:** Các quy tắc phân quyền đặc thù (như thu ngân cửa hàng không được tự ý hủy hóa đơn đã xuất sau khi chốt ca) chưa được cấu hình đúng theo đặc tả vận hành thực tế, khiến các kịch bản kiểm thử phân quyền trên môi trường test không phản ánh đúng rủi ro khi đưa vào vận hành.

2. Ba biện pháp khắc phục để nâng cao độ tin cậy của môi trường kiểm thử hệ thống

- **Xây dựng dữ liệu kiểm thử có quy mô và tính đại diện cao (Realistic Test Data Volume & Distribution):** Tạo bộ dữ liệu giả lập có khối lượng lớn và phân bố sát với thực tế (hàng triệu bản ghi hóa đơn trải dài theo thời gian và nhiều cửa hàng), đồng thời tuân thủ quy định bảo mật dữ liệu (ẩn/mã hóa thông tin nhạy cảm) để kiểm thử hiệu năng và truy vấn báo cáo chính xác.
- **Chuẩn hóa cấu hình môi trường và quản lý cấu hình có kiểm soát (Environment & Configuration Management):** Đồng bộ các tham số cấu hình nghiệp vụ, phân quyền vai trò và biến môi trường giữa môi trường kiểm thử hệ thống và môi trường Production thông qua quy trình quản lý cấu hình chuẩn, tránh tình trạng mỗi môi trường thiết lập một kiểu.
- **Thực hiện kiểm thử hiệu năng và chịu tải trên hạ tầng tương xứng hoặc có quy đổi chuẩn xác:** Bố trí môi trường kiểm thử hiệu năng có kiến trúc và năng lực tính toán phù hợp (kết hợp mô hình hóa/nội suy tải chuẩn) trước khi phát hành để phát hiện sớm các điểm nghẽn cơ sở dữ liệu và báo cáo trước khi vận hành thực tế.

#### Xử lý tài liệu đặc tả mơ hồ và xung đột trong System Testing

Khi thực hiện **System Testing** cho tính năng **"Hoàn tiền đơn hàng khi khách hàng hủy chuyến"** của một ứng dụng gọi xe, bạn đối chiếu kịch bản của mình với tài liệu đặc tả yêu cầu (SRS) và phát hiện hai điểm bất thường sau:

- **Điểm 1:** Tài liệu SRS ghi rằng: *"Nếu tài xế hủy chuyến sau khi đã nhận cuốc quá 3 phút, khách hàng được bồi thường mã giảm giá 20.000 VNĐ"*, nhưng không quy định rõ mốc thời gian `3 phút` được tính từ thời điểm tài xế bấm "Nhận chuyến" hay từ thời điểm tài xế bắt đầu di chuyển tới điểm đón, cũng không nêu cách xử lý khi khách hàng hủy trước rồi tài xế mới bấm hủy sau đó `10 giây`.
- **Điểm 2:** Ở mục tính phí hoàn tiền cho các chuyến xe có áp dụng voucher đồng tài trợ của đối tác, nội dung trong SRS mâu thuẫn với biên bản họp thống nhất nghiệp vụ gần nhất giữa Product Owner (PO) và đối tác.

Yêu cầu:

1. Nếu bạn vội vàng tự suy đoán quy tắc và viết Test Case theo ý hiểu cá nhân mà không làm rõ, rủi ro gì sẽ xảy ra trong giai đoạn **System Testing** và **Acceptance Testing**?
2. Trình bày **quy trình xử lý chuyên nghiệp** mà một Tester nên thực hiện khi gặp tình huống này trước khi tiếp tục thực thi các kịch bản kiểm thử liên quan.

---

1. Rủi ro nếu tự suy đoán quy tắc và viết Test Case theo ý hiểu cá nhân

Nếu Tester tự suy đoán logic theo cảm tính cá nhân mà không làm rõ với các bên liên quan, dự án sẽ đối mặt với các rủi ro sau:

- **Viết sai kịch bản kiểm thử và đánh giá sai chất lượng sản phẩm:** Kịch bản kiểm thử có thể đánh dấu **Pass** cho một hành vi thực tế đang sai nghiệp vụ, hoặc báo **Fail** (lỗi giả) cho một hành vi đúng theo kỳ vọng của PO/đối tác, làm sai lệch thông tin chất lượng mà **System Testing** cung cấp.
- **Lãng phí công sức thiết kế và sửa đổi Test Case:** Khi quy tắc chính thức được xác nhận muộn, toàn bộ các Test Case, dữ liệu kiểm thử và báo cáo liên quan được viết theo suy đoán cá nhân có thể phải sửa lại hoặc hủy bỏ.
- **Rủi ro phát sinh sự cố nghiêm trọng ở Acceptance Testing và Production:** Các biên bản họp thống nhất nghiệp vụ với đối tác thường phản ánh cam kết thương mại và điều khoản hợp đồng. Nếu hệ thống xử lý sai tình huống tranh chấp hủy chuyến (khách hủy trước rồi tài xế hủy sau `10 giây`) hoặc tính sai tiền hoàn với voucher đồng tài trợ, sản phẩm sẽ bị từ chối ở **Acceptance Testing** hoặc gây tranh chấp tài chính, khiếu nại từ khách hàng và đối tác khi vận hành.

2. Quy trình xử lý chuyên nghiệp của Tester trước khi thực thi kiểm thử liên quan

- **Tạm dừng thực thi các kịch bản phụ thuộc trực tiếp vào điểm mơ hồ/xung đột:** Đánh dấu trạng thái các Test Case liên quan là *Blocked* (bị chặn do thiếu rõ ràng về đặc tả) thay vì đoán mò kết quả kỳ vọng.
- **Ghi nhận đầy đủ câu hỏi làm rõ (Clarification/Defect against Requirement) kèm bằng chứng dẫn chiếu:** Trích dẫn chính xác đoạn văn bản trong tài liệu **SRS**, đính kèm thông tin từ biên bản họp giữa **PO** và đối tác, liệt kê rõ các trường hợp biên cụ thể (mốc tính thời gian `3 phút`, tình huống hủy chồng chéo trong `10 giây`, quy tắc phân bổ chi phí voucher đồng tài trợ).
- **Chủ động trao đổi và xin xác nhận chính thức từ PO / BA (và tham vấn Tech Lead nếu liên quan kỹ thuật):** Gửi câu hỏi qua kênh làm việc chuẩn của dự án, đề xuất các phương án xử lý rõ ràng để PO/BA dễ dàng lựa chọn và xác nhận dứt khoát.
- **Cập nhật tài liệu căn cứ/Test Case và thông báo cho nhóm sau khi có quyết định:** Khi nhận được câu trả lời chính thức (và tài liệu SRS/biên bản được cập nhật), chỉnh sửa lại Test Case và dữ liệu kiểm thử cho khớp với quy tắc thống nhất rồi mới tiến hành thực thi và báo cáo kết quả.

### Acceptance Testing

#### Phân biệt UAT, Alpha Testing và Beta Testing qua bối cảnh triển khai thực tế

Một công ty công nghệ đang phát triển hai dòng sản phẩm khác nhau trong cùng năm:

- **Sản phẩm X:** Phần mềm **Quản lý kế toán, hóa đơn và kê khai thuế nội bộ** được thiết kế riêng theo hợp đồng đặt hàng cho một tập đoàn bán lẻ lớn. Trước khi bàn giao chính thức, các kế toán trưởng, nhân viên kế toán và chuyên viên kiểm toán nội bộ của tập đoàn trực tiếp thao tác trên hệ thống thử nghiệm với bộ dữ liệu nghiệp vụ thực tế của tập đoàn để kiểm tra tính đúng đắn của sổ sách, bút toán và báo cáo thuế.
- **Sản phẩm Y:** Ứng dụng di động **Chỉnh sửa ảnh và tạo bộ lọc màu bằng AI** hướng tới hàng triệu người dùng cá nhân trên kho ứng dụng. Trước khi mở bán tính năng AI mới rộng rãi:
  - Ở giai đoạn 1, nhóm mời `30` người dùng thân thiết và nhân sự các phòng ban khác trong công ty đến phòng lab của công ty để trải nghiệm trực tiếp dưới sự quan sát và ghi nhận phản hồi của đội dự án.
  - Ở giai đoạn 2, công ty phát hành bản **Beta** giới hạn cho `5.000` người dùng đăng ký sớm trên iOS và Android để họ tự cài đặt, sử dụng trên điện thoại cá nhân của mình trong `3` tuần và gửi báo cáo lỗi/phản hồi về tốc độ xử lý, sự cố crash trên từng dòng máy.

Yêu cầu:

1. Xác định chính xác từng hoạt động kiểm thử ở **Sản phẩm X**, **Sản phẩm Y (giai đoạn 1)** và **Sản phẩm Y (giai đoạn 2)** thuộc loại hình nào (**UAT**, **Alpha Testing** hay **Beta Testing**).
2. Giải thích sự khác biệt cốt lõi về **địa điểm/môi trường thực hiện**, **đối tượng tham gia** và **mục tiêu chính** giữa **Alpha Testing** và **Beta Testing** dựa trên Sản phẩm Y.

---

::: info INFO
**Acceptance Testing (Kiểm thử chấp nhận)** là cấp độ kiểm thử thường do khách hàng, người dùng cuối hoặc các bên liên quan có thẩm quyền thực hiện (hoặc phối hợp thực hiện) nhằm xây dựng sự tin tưởng rằng hệ thống đáp ứng nhu cầu nghiệp vụ, sẵn sàng đưa vào vận hành và tuân thủ các điều kiện chấp nhận đã đề ra.

1. **User Acceptance Testing (UAT - Kiểm thử chấp nhận người dùng):**

- Tập trung xác minh tính phù hợp của hệ thống với các quy trình nghiệp vụ, tác vụ thực tế và kỳ vọng của người dùng/khách hàng trong bối cảnh vận hành thực tế (thường thực hiện sau khi **System Testing** hoàn tất hoặc song song ở giai đoạn cuối).
- Có thể bao gồm cả **Operational Acceptance Testing (Kiểm thử chấp nhận vận hành)** (sao lưu/phục hồi, bảo trì, phân quyền vận hành, giám sát hệ thống) và **Contract/Regulatory Acceptance Testing** (tuân thủ hợp đồng, pháp luật, tiêu chuẩn ngành).

2. **Alpha Testing và Beta Testing (Thường gặp ở phần mềm thương mại/sản phẩm đại chúng/COTS):**

- **Alpha Testing (Kiểm thử Alpha):** Được thực hiện tại cơ sở/môi trường của tổ chức phát triển (hoặc một môi trường kiểm soát nội bộ do đội ngũ phát triển quản lý) bởi nhóm người dùng tiềm năng, đại diện khách hàng hoặc đội ngũ kiểm thử/đại diện độc lập với nhóm lập trình, nhằm phát hiện lỗi trước khi mở rộng cho người dùng bên ngoài.
- **Beta Testing (Kiểm thử Beta):** Được thực hiện bởi người dùng tiềm năng hoặc khách hàng thực tế **tại môi trường/điều kiện sử dụng thực tế của chính họ (ngoài tổ chức phát triển)**, sau khi bản phát hành Beta được cung cấp. Mục tiêu là thu thập phản hồi về trải nghiệm thực tế, khả năng tương thích đa dạng thiết bị/môi trường và các khiếm khuyết phát sinh trong điều kiện sử dụng thực của người dùng cuối.
:::

1. Phân loại chính xác các hoạt động kiểm thử trong tình huống

**Acceptance Testing** là cấp độ kiểm thử nhằm xác minh mức độ sẵn sàng của hệ thống và sự đáp ứng nhu cầu/tiêu chí chấp nhận của người dùng hoặc khách hàng trước khi đưa vào vận hành. Tùy vào mô hình sản phẩm và bối cảnh triển khai, hoạt động này thể hiện qua các hình thức sau:

* **Sản phẩm X (Kế toán trưởng, nhân viên kế toán và kiểm toán nội bộ của tập đoàn thao tác trên hệ thống thử nghiệm với dữ liệu nghiệp vụ thực tế trước khi bàn giao):** Là **User Acceptance Testing (UAT — Kiểm thử chấp nhận người dùng)** (kết hợp yếu tố kiểm tra tính tuân thủ quy trình/kiểm toán nghiệp vụ của khách hàng đặt hàng).
* **Sản phẩm Y — Giai đoạn 1 (`30` người dùng thân thiết và nhân sự phòng ban khác trong công ty trải nghiệm tại phòng lab dưới sự quan sát của đội dự án):** Là **Alpha Testing (Kiểm thử Alpha)**.
* **Sản phẩm Y — Giai đoạn 2 (`5.000` người dùng đăng ký sớm tự cài đặt và sử dụng trên điện thoại cá nhân trong `3` tuần rồi gửi phản hồi/báo cáo lỗi):** Là **Beta Testing (Kiểm thử Beta)**.

2. Sự khác biệt cốt lõi giữa Alpha Testing và Beta Testing (dựa trên Sản phẩm Y)

| Tiêu chí so sánh | Alpha Testing (Giai đoạn 1 của Sản phẩm Y) | Beta Testing (Giai đoạn 2 của Sản phẩm Y) |
| --- | --- | --- |
| **Địa điểm / Môi trường thực hiện** | Thực hiện **tại môi trường/cơ sở của tổ chức phát triển** (phòng lab nội bộ, môi trường do đội dự án kiểm soát hoặc quan sát trực tiếp). | Thực hiện **ngoài tổ chức phát triển**, ngay trên **môi trường và điều kiện sử dụng thực tế của chính người dùng** (`5.000` thiết bị iOS/Android cá nhân, mạng và ngữ cảnh đời sống thật). |
| **Đối tượng tham gia** | Nhóm người dùng tiềm năng/nhân sự nội bộ được mời tham gia có kiểm soát, thường có sự đồng hành hoặc quan sát trực tiếp của nhóm phát triển/kiểm thử. | Nhóm người dùng tiềm năng/khách hàng thực tế bên ngoài đăng ký trải nghiệm bản Beta, tự thao tác độc lập trong môi trường thực của họ. |
| **Mục tiêu chính** | Phát hiện sớm các lỗi rõ ràng, lỗi thao tác hoặc bất cập cơ bản trước khi mở rộng cho người dùng bên ngoài; quan sát trực tiếp cách người dùng tương tác lần đầu. | Đánh giá tính phù hợp trong điều kiện vận hành đa dạng ngoài thực tế, phát hiện các lỗi phụ thuộc thiết bị/môi trường/tác vụ thực tế và thu thập phản hồi trước khi phát hành đại trà. |

#### Thiết kế kịch bản UAT dựa trên quy trình nghiệp vụ và tiêu chí chấp nhận

Một doanh nghiệp xuất nhập khẩu đặt làm hệ thống Quản lý đơn đặt hàng mua nguyên liệu (Purchase Order - PO). Một quy trình nghiệp vụ cốt lõi trong UAT được mô tả như sau:

- Nhân viên mua hàng tạo đơn PO cho nhà cung cấp với danh sách nguyên liệu, số lượng và đơn giá.
- Nếu tổng giá trị đơn PO nhỏ hơn hoặc bằng `100.000.000 VNĐ`, hệ thống chuyển thẳng sang trạng thái "Chờ gửi nhà cung cấp" sau khi Trưởng phòng Mua hàng phê duyệt.
- Nếu tổng giá trị đơn PO lớn hơn `100.000.000 VNĐ`, hệ thống bắt buộc phải qua hai cấp phê duyệt: Trưởng phòng Mua hàng duyệt trước, sau đó Giám đốc Tài chính (CFO) duyệt tiếp thì đơn PO mới chuyển sang trạng thái "Chờ gửi nhà cung cấp".
- Nếu bất kỳ cấp phê duyệt nào từ chối, hệ thống phải ghi nhận lý do từ chối, chuyển trạng thái "Bị từ chối" và thông báo lại cho nhân viên mua hàng chỉnh sửa.

Yêu cầu:

1. Hãy thiết kế 4 kịch bản kiểm thử chấp nhận người dùng (UAT Test Cases) tập trung vào góc độ nghiệp vụ và phân quyền phê duyệt của người dùng cuối (mỗi kịch bản cần nêu rõ: *Vai trò người dùng thực hiện*, *Tình huống nghiệp vụ*, *Thao tác chính* và *Kết quả mong đợi theo tiêu chí chấp nhận*).
2. Nêu rõ điểm khác biệt về mục tiêu và góc nhìn kiểm tra khi người dùng thực hiện UAT cho quy trình này so với khi Tester thực hiện System Testing ở giai đoạn trước đó.

---

1. Kịch bản **UAT** bám sát **quy trình nghiệp vụ thực tế (Business Processes / Workflows)**, **vai trò người dùng** và **tiêu chí chấp nhận (Acceptance Criteria)** của khách hàng hơn là đi sâu vào từng chi tiết kỹ thuật tầng mã nguồn. Với quy trình phê duyệt đơn đặt hàng mua nguyên liệu (PO), ta thiết kế 4 kịch bản UAT sau:

**Kịch bản UAT 1 (Đơn PO nhỏ hơn hoặc bằng `100.000.000 VNĐ` — Chỉ cần 1 cấp phê duyệt):**

- *Vai trò người dùng thực hiện:* Nhân viên mua hàng (người tạo đơn) và Trưởng phòng Mua hàng (người phê duyệt).
- *Tình huống nghiệp vụ:* Mua nguyên liệu có tổng giá trị đơn PO là `85.000.000 VNĐ` (nhỏ hơn mốc `100.000.000 VNĐ`) và giá trị biên `100.000.000 VNĐ` (bằng mốc `100.000.000 VNĐ`).
- *Thao tác chính:* Nhân viên mua hàng tạo đơn PO với tổng giá trị hợp lệ và gửi duyệt; Trưởng phòng Mua hàng kiểm tra thông tin và bấm "Phê duyệt".
- *Kết quả mong đợi theo tiêu chí chấp nhận:* Sau khi Trưởng phòng Mua hàng phê duyệt, đơn PO chuyển ngay sang trạng thái "Chờ gửi nhà cung cấp" mà không yêu cầu bước duyệt tiếp theo của CFO; thông tin phê duyệt được lưu đúng lịch sử.

**Kịch bản UAT 2 (Đơn PO lớn hơn `100.000.000 VNĐ` — Bắt buộc 2 cấp phê duyệt theo đúng thứ tự):**

- *Vai trò người dùng thực hiện:* Nhân viên mua hàng, Trưởng phòng Mua hàng và Giám đốc Tài chính (CFO).
- *Tình huống nghiệp vụ:* Đơn PO có tổng giá trị `100.000.001 VNĐ` (hoặc `250.000.000 VNĐ`), vượt ngưỡng phê duyệt 1 cấp.
- *Thao tác chính:* Nhân viên mua hàng tạo và gửi đơn PO; Trưởng phòng Mua hàng bấm "Phê duyệt"; sau đó CFO đăng nhập, rà soát và bấm "Phê duyệt".
- *Kết quả mong đợi theo tiêu chí chấp nhận:* Sau khi Trưởng phòng Mua hàng duyệt, đơn PO chưa chuyển sang "Chờ gửi nhà cung cấp" mà chờ bước duyệt của CFO; chỉ sau khi CFO phê duyệt thành công, trạng thái đơn mới chuyển sang "Chờ gửi nhà cung cấp".

**Kịch bản UAT 3 (Trưởng phòng Mua hàng từ chối phê duyệt):**

- *Vai trò người dùng thực hiện:* Trưởng phòng Mua hàng và Nhân viên mua hàng.
- *Tình huống nghiệp vụ:* Đơn PO có giá trị hoặc danh mục nguyên liệu chưa hợp lý cần từ chối để chỉnh sửa.
- *Thao tác chính:* Trưởng phòng Mua hàng chọn "Từ chối", nhập lý do từ chối cụ thể và xác nhận; Nhân viên mua hàng kiểm tra trạng thái đơn và nội dung phản hồi.
- *Kết quả mong đợi theo tiêu chí chấp nhận:* Hệ thống lưu lý do từ chối, chuyển trạng thái đơn PO sang "Bị từ chối", gửi thông báo cho Nhân viên mua hàng và cho phép chỉnh sửa lại đơn theo nghiệp vụ.

**Kịch bản UAT 4 (CFO từ chối đơn PO sau khi Trưởng phòng Mua hàng đã duyệt):**

- *Vai trò người dùng thực hiện:* Giám đốc Tài chính (CFO) và Nhân viên mua hàng.
- *Tình huống nghiệp vụ:* Đơn PO có giá trị lớn hơn `100.000.000 VNĐ` đã được Trưởng phòng Mua hàng duyệt nhưng không đạt điều kiện tài chính theo đánh giá của CFO.
- *Thao tác chính:* CFO mở đơn PO đang chờ duyệt, chọn "Từ chối", nhập lý do từ chối và xác nhận.
- *Kết quả mong đợi theo tiêu chí chấp nhận:* Hệ thống chuyển trạng thái đơn PO sang "Bị từ chối", ghi nhận rõ lý do từ chối của CFO và thông báo lại cho Nhân viên mua hàng để xử lý tiếp.

2. Điểm khác biệt về mục tiêu và góc nhìn giữa UAT và System Testing

- **System Testing:** Do đội ngũ kiểm thử thực hiện dựa trên tài liệu đặc tả yêu cầu hệ thống (SRS) và các kịch bản kỹ thuật/chức năng/phi chức năng để xác minh hệ thống vận hành đúng toàn diện và phát hiện các khiếm khuyết còn tồn đọng.
- **UAT:** Do người dùng/khách hàng thực hiện dưới **góc nhìn vận hành doanh nghiệp và sự phù hợp với nhu cầu thực tế**, nhằm trả lời câu hỏi: *"Quy trình phê duyệt này có sát với cách làm việc, phân quyền và nhu cầu kinh doanh thực tế của tổ chức hay không, và người dùng đã đủ tin tưởng để nghiệm thu đưa vào sử dụng chưa?"*

#### Phân tích phản hồi từ Beta Testing và quyết định trước khi phát hành chính thức (GA)

Sau `3` tuần chạy Beta Testing cho ứng dụng quản lý chi tiêu cá nhân trên nền tảng di động, nhóm dự án thu thập được hàng loạt báo cáo từ người dùng Beta:

- Phản hồi 1: Trên một số dòng điện thoại Android đời cũ có dung lượng RAM thấp (`2GB`), khi người dùng mở màn hình thống kê biểu đồ chi tiêu của cả năm (`12` tháng), ứng dụng bị thoát đột ngột (Crash).
- Phản hồi 2: Nhiều người dùng nhận xét rằng nút "Thêm giao dịch nhanh" đặt ở góc trên cùng bên trái khá khó bấm khi cầm điện thoại bằng một tay, đề xuất đưa xuống vị trí dễ thao tác hơn ở thanh điều hướng dưới cùng.
- Phản hồi 3: Một số người dùng nhập số tiền giao dịch có chứa dấu phẩy (ví dụ `1,500` thay vì `1500`) và thấy ứng dụng báo lỗi định dạng không rõ ràng, chưa gợi ý cách nhập chuẩn.

Yêu cầu:

1. Dựa trên bản chất của Beta Testing, tại sao những vấn đề như tương thích thiết bị cũ với dữ liệu lớn hoặc thói quen thao tác một tay trên điện thoại thực tế của người dùng lại thường bộc lộ rõ nét ở giai đoạn Beta hơn so với kiểm thử nội bộ?
2. Với vai trò là người phối hợp đánh giá chất lượng trước khi phát hành chính thức (General Availability - GA), bạn hãy đề xuất cách phân loại và ưu tiên xử lý cho 3 nhóm phản hồi trên (nhóm nào cần sửa bắt buộc trước khi phát hành rộng rãi, nhóm nào có thể cân nhắc đưa vào lộ trình phiên bản nâng cấp tiếp theo kèm lý do).

---

1. Theo bản chất của Beta Testing , người dùng tham gia trải nghiệm trên **môi trường và thiết bị thực tế của họ** với **khối lượng dữ liệu, thói quen thao tác và ngữ cảnh sống thật** mà môi trường thử nghiệm nội bộ khó tái tạo đầy đủ:

- **Sự đa dạng về phần cứng và dữ liệu thực tế (Phản hồi 1):** Môi trường kiểm thử nội bộ thường dùng một số dòng thiết bị chuẩn hoặc dữ liệu thử nghiệm nhỏ; khi `5.000` người dùng sử dụng trên nhiều dòng máy cũ (RAM `2GB`) với dữ liệu chi tiêu tích lũy đủ `12` tháng, áp lực bộ nhớ khi vẽ biểu đồ mới bộc lộ rõ thành lỗi Crash.
- **Thói quen cầm nắm và thao tác thực tế ngoài đời sống (Phản hồi 2):** Việc cầm điện thoại bằng một tay khi di chuyển hoặc thao tác nhanh là thói quen sử dụng đời thường của người dùng cuối, giúp phát hiện các điểm đặt nút bấm chưa thuận tiện về mặt công thái học/trải nghiệm.
- **Cách nhập liệu tự nhiên của người dùng (Phản hồi 3):** Người dùng thực tế thường gõ dấu phẩy ngăn cách hàng nghìn theo thói quen viết số, khiến các lỗi thông báo định dạng chưa thân thiện dễ lộ diện khi tiếp xúc với số đông.

2. Phân loại và ưu tiên xử lý 3 nhóm phản hồi trước khi phát hành GA

Dựa trên mức độ ảnh hưởng đến tính ổn định, khả năng hoàn thành tác vụ cốt lõi và trải nghiệm trước khi phát hành đại trà (**General Availability - GA**), ta phân loại như sau:

- **Phản hồi 1 (Crash trên thiết bị RAM `2GB` khi xem biểu đồ `12` tháng) — Ưu tiên CAO NHẤT (Sửa bắt buộc trước GA):** Lỗi gây sập ứng dụng (Crash) làm gián đoạn hoàn toàn chức năng xem báo cáo/thống kê và ảnh hưởng trực tiếp đến nhóm người dùng sử dụng thiết bị cấu hình phổ thông/đời cũ. Cần tối ưu bộ nhớ khi tải/vẽ biểu đồ và kiểm thử lại trước khi mở bán rộng rãi.
- **Phản hồi 3 (Lỗi định dạng khi nhập dấu phẩy `1,500` và thông báo lỗi chưa rõ ràng) — Ưu tiên CAO/NÊN SỬA TRƯỚC GA (hoặc xử lý chấp nhận đầu vào linh hoạt + hướng dẫn rõ):** Nhập số tiền là thao tác cốt lõi hằng ngày của ứng dụng quản lý chi tiêu. Nếu người dùng bị chặn hoặc nhận thông báo khó hiểu vì gõ dấu phẩy theo thói quen, họ dễ bỏ dở thao tác. Việc hỗ trợ chuẩn hóa định dạng số hoặc hiển thị thông báo hướng dẫn rõ ràng giúp giảm ma sát ngay từ ngày đầu ra mắt.
- **Phản hồi 2 (Đề xuất chuyển nút "Thêm giao dịch nhanh" xuống thanh điều hướng dưới cùng) — Ưu tiên CẢI TIẾN/CÂN NHẮC ĐƯA VÀO LỘ TRÌNH PHIÊN BẢN TIẾP THEO:** Đây là đề xuất tối ưu hóa trải nghiệm thao tác một tay (cải tiến UX), không làm hỏng chức năng hiện có và không gây lỗi vận hành. Nếu thời điểm GA đã cận kề và việc đổi bố cục điều hướng có thể làm thay đổi thói quen hoặc kéo theo kiểm thử lại nhiều màn hình, nhóm có thể ghi nhận đưa vào phiên bản cập nhật kế tiếp (trừ khi đánh giá mức độ bất tiện là rất lớn và đủ nguồn lực xử lý an toàn trước GA).

#### Nhận diện rủi ro và nguyên tắc tổ chức Acceptance Testing hiệu quả

Trong một dự án triển khai phần mềm **Quản lý hồ sơ nhân sự và chấm công** cho một công ty có `800` nhân viên, đội ngũ phát triển vừa hoàn tất **System Testing** và bàn giao hệ thống sang giai đoạn **UAT**. Tuy nhiên, quá trình UAT gặp phải 3 trở ngại sau:

- **Trở ngại 1:** Các anh/chị nhân sự và quản lý bộ phận được cử làm người dùng UAT đang bận xử lý công việc nghiệp vụ hằng ngày nên không có thời gian rõ ràng và không có danh sách kịch bản/tiêu chí chấp nhận cụ thể để đối chiếu.
- **Trở ngại 2:** Môi trường UAT thiếu dữ liệu mẫu phản ánh các tình huống thực tế (như nhân viên làm thêm giờ ca đêm, nghỉ thai sản, điều chuyển phòng ban giữa kỳ, đi công tác) và chưa có quy trình rõ ràng về cách ghi nhận/phân loại lỗi phát sinh trong UAT.
- **Trở ngại 3:** Một số thành viên trong nhóm dự án cho rằng *"Vì System Testing đã tìm và sửa lỗi rất kỹ rồi nên UAT chỉ cần chạy cho có thủ tục ký biên bản nghiệm thu là xong."*

Yêu cầu:

1. Hãy phân tích tại sao quan điểm ở **Trở ngại 3** là thiếu sót nếu bỏ qua giá trị thực chất của **Acceptance Testing** (liên hệ với mục tiêu xác nhận sự phù hợp nghiệp vụ, tính sẵn sàng vận hành và trách nhiệm của các bên liên quan).
2. Dựa trên **Trở ngại 1** và **Trở ngại 2**, hãy đề xuất **3 giải pháp thực tế** để tổ chức giai đoạn **UAT** bài bản, hiệu quả và có cơ sở ra quyết định nghiệm thu rõ ràng.

---

1. Quan điểm *"System Testing đã kỹ rồi nên UAT chỉ cần chạy cho có thủ tục ký nghiệm thu"* là thiếu sót vì bỏ qua bản chất riêng có của **Acceptance Testing**:

- **Không thay thế được việc xác nhận sự phù hợp nghiệp vụ thực tế (Validation):** System Testing kiểm tra hệ thống dựa trên đặc tả kỹ thuật/yêu cầu hệ thống, nhưng đặc tả đôi khi vẫn có thể chưa phản ánh hết các biến thể nghiệp vụ thực tế của doanh nghiệp (`800` nhân viên, nhiều chế độ làm việc/nghỉ phép). Chỉ người dùng nghiệp vụ mới xác nhận được hệ thống có đáp ứng đúng nhu cầu công việc thực tế hay không.
- **Bỏ qua khía cạnh sẵn sàng vận hành và chấp nhận rủi ro của bên sử dụng:** Acceptance Testing giúp xây dựng sự tin tưởng của khách hàng/người dùng đối với sản phẩm trước khi bàn giao chính thức, đồng thời làm rõ trách nhiệm nghiệm thu giữa bên phát triển và bên sử dụng. Làm qua loa cho có thủ tục dễ dẫn đến việc phát sinh tranh chấp hoặc khủng hoảng ngay khi chuyển sang vận hành chính thức.

2. Ba giải pháp thực tế để tổ chức giai đoạn UAT bài bản và hiệu quả

- **Lập kế hoạch UAT rõ ràng, phân bổ thời gian bảo vệ cho người dùng và xây dựng bộ kịch bản/tiêu chí chấp nhận (Acceptance Criteria):** Phối hợp với quản lý phía khách hàng/nhân sự để chốt lịch tham gia UAT cụ thể (có sự phân công/nhường việc tạm thời hợp lý cho đại diện người dùng), đồng thời chuẩn bị sẵn danh sách kịch bản nghiệp vụ trọng yếu và tiêu chí chấp nhận rõ ràng để người dùng dễ thực hiện và đối chiếu.
- **Chuẩn bị môi trường UAT có bộ dữ liệu nghiệp vụ thực tế đa dạng và thiết lập quy trình ghi nhận/phân loại lỗi UAT:** Dựng dữ liệu mẫu bao phủ đầy đủ các tình huống đặc thù (tăng ca đêm, nghỉ thai sản, điều chuyển phòng ban, đi công tác) trên môi trường UAT; đồng thời quy định rõ cách ghi nhận lỗi UAT, phân biệt giữa lỗi hệ thống (Defect) và yêu cầu thay đổi/bổ sung nghiệp vụ mới (Change Request) để xử lý minh bạch.
- **Tổ chức hướng dẫn, đồng hành hỗ trợ trong suốt quá trình UAT và thống nhất tiêu chí hoàn tất/nghiệm thu (UAT Exit Criteria):** Tổ chức buổi hướng dẫn ngắn gọn trước khi bắt đầu UAT, bố trí người hỗ trợ kỹ thuật/nghiệp vụ phản hồi nhanh khi người dùng gặp vướng mắc, và thống nhất rõ điều kiện nào thì được ký biên bản nghiệm thu (ví dụ: hoàn tất `100%` kịch bản nghiệp vụ trọng yếu, không còn lỗi nghiêm trọng/chặn luồng nghiệp vụ chưa được xử lý).

## Testing Types

### Functional Testing: Smoke Testing, Sanity Testing, Regression Testing, Re-testing

#### Nền tảng Đặt vé Máy bay & Quản lý Hội viên

Bạn là Kiểm thử viên chính (QA Engineer) phụ trách chất lượng cho *SkyConnect* — hệ thống đặt vé máy bay trực tuyến và quản lý khách hàng thân thiết (gồm Website, Ứng dụng di động, kết nối với Lõi đặt chỗ và tính giá — Core Pricing Engine, Cổng thanh toán và Dịch vụ Hội viên).

**Kiến trúc nghiệp vụ của 5 Module**

Module 1 — Tìm kiếm chuyến bay và Tính giá động (Search & Pricing): Tìm chuyến bay một chiều/khứ hồi, áp dụng thuế/phí sân bay qua Thư viện Tính Thuế Phí Dùng Chung (Shared Tax & Fee Engine), phân loại hành khách (Người lớn, Trẻ em, Em bé dưới 2 tuổi).
Module 2 — Đặt chỗ và Dịch vụ bổ trợ (Booking & Ancillaries): Nhập thông tin hành khách, chọn ghế ngồi có trả phí, mua thêm hành lý ký gửi theo hạng vé (Phổ thông, Thương gia).
Module 3 — Thanh toán và Xuất vé điện tử (Payment & E-Ticketing): Thanh toán qua Thẻ quốc tế/Nội địa, Ví điện tử, sinh mã đặt chỗ (PNR) và gửi vé điện tử qua email.
Module 4 — Quản lý đặt chỗ: Đổi chuyến và Hoàn vé (Manage Booking): Tra cứu theo mã PNR, tính phí đổi chuyến/chênh lệch giá vé, xử lý hoàn tiền hoặc hoàn điểm về tài khoản.
Module 5 — Chương trình Hội viên (Loyalty & Miles): Đăng nhập tài khoản hội viên, cộng dặm bay sau chuyến đi, tra cứu lịch sử dặm và sử dụng dặm bay.

**Diễn biến thực tế của đợt phát hành phiên bản `v4.2.0` và bản vá `v4.2.1`**

Đội ngũ dự án đang triển khai phiên bản `v4.2.0` để bổ sung tính năng lớn: "Thanh toán kết hợp Dặm thưởng và Tiền mặt (Cash & Miles)", đồng thời cập nhật Thư viện Tính Thuế Phí Dùng Chung (`Shared Tax & Fee Engine`) theo biểu phí sân bay mới của Cục Hàng không. Diễn biến qua 4 mốc bản dựng diễn ra như sau:

Mốc 1 — Bàn giao bản dựng `Build 4.2.0-rc1` (Thứ Hai, 09:00):

- Đội phát triển triển khai `Build 4.2.0-rc1` lên môi trường Staging. Ngay khi kiểm tra sơ bộ hệ thống trong 20 phút đầu, bạn ghi nhận kết quả: trang chủ tải bình thường, đăng nhập tài khoản hội viên thành công, tìm kiếm chuyến bay trả về danh sách chuyến bay và giá vé hợp lệ; tuy nhiên ở bước bấm nút "Tiếp tục sang Thanh toán" trên mọi loại vé (kể cả vé thường không dùng Cash & Miles), hệ thống trả về lỗi máy chủ `500 Internal Server Error` và không thể tạo mã đặt chỗ PNR.

Mốc 2 — Bàn giao `Build 4.2.0-rc2` và phát hiện lỗi chi tiết, sau đó nhận `Build 4.2.0-rc3` (Thứ Tư, 14:00):

- Sau khi đội phát triển sửa lỗi chặn thanh toán ở `rc1` và bàn giao `Build 4.2.0-rc2`, nhóm QA thực hiện kiểm thử chi tiết trong 2 ngày và phát hiện 3 lỗi nghiêm trọng:
  - `BUG-SC-01` (Module 4 & 5): Khi hành khách thực hiện đổi sang chuyến bay mới có giá cao hơn đối với một vé đã mua bằng *Cash & Miles*, hệ thống trừ trùng số dặm thưởng đã dùng ở lần đặt ban đầu.
  - `BUG-SC-02` (Module 3 & 5): Khi hành khách dùng *Cash & Miles* (trừ `5.000 dặm` + trả tiền qua thẻ ngân hàng) nhưng giao dịch thẻ ngân hàng bị từ chối/thất bại, hệ thống không hoàn lại `5.000 dặm` vào tài khoản hội viên.
  - `BUG-SC-03` (Module 2): Hành khách đặt vé Hạng Thương gia (vốn đã bao gồm miễn phí `30 kg` hành lý ký gửi) khi mua thêm gói `10 kg` phụ trội bị hệ thống tính tiền cho toàn bộ `40 kg`.
- Đến chiều Thứ Tư, đội phát triển bàn giao `Build 4.2.0-rc3` kèm ghi chú phát hành (Release Notes): *"Đã sửa xong `BUG-SC-01`, `BUG-SC-02`, `BUG-SC-03`; đồng thời tinh chỉnh nhẹ bộ lọc sắp xếp chuyến bay theo giờ khởi hành ở Module 1."* Thời gian còn lại trước hạn chốt kiểm thử cuối tuần là `1,5 ngày`.

Mốc 3 — Chuẩn bị chốt chất lượng phát hành `v4.2.0` (Thứ Năm):

- Sau khi xác minh các bản sửa lỗi trên `Build 4.2.0-rc3`, Quản lý dự án (PM) yêu cầu nhóm QA thực hiện rà soát hồi quy để đảm bảo toàn bộ đợt nâng cấp `v4.2.0` (bao gồm cả tính năng *Cash & Miles* và việc cập nhật Thư viện Tính Thuế Phí Dùng Chung) không gây ra lỗi dây chuyền trên các luồng kinh doanh đang chạy ổn định của SkyConnect.

Mốc 4 — Sự cố khẩn cấp trên môi trường thực tế và bản vá `Hotfix 4.2.1` (Thứ Bảy, 10:00):

- Một ngày sau khi `v4.2.0` lên Production, tổng đài báo cáo sự cố khẩn cấp: trên các chuyến bay có hành khách là Em bé dưới 2 tuổi (Infant) đi cùng người lớn, hệ thống vô tình tính thêm khoản phí chọn ghế ngồi của người lớn cho cả Em bé (theo quy định, Em bé ngồi cùng người lớn nên phí chọn ghế bằng `0 VNĐ`). Đội phát triển lập tức khoanh vùng lỗi do một điều kiện rẽ nhánh sai trong hàm kiểm tra phân loại hành khách ở Module 2, tạo bản vá `Hotfix 4.2.1` và yêu cầu QA kiểm thử, xác nhận chất lượng trong khung thời gian giới hạn tối đa `2 giờ` để triển khai gấp lên Production.

**Nhiệm vụ 1: Thiết kế Smoke Testing và ra quyết định Go/No-Go cho `Build 4.2.0-rc1`**

- Hãy xây dựng một bộ kịch bản Smoke Testing tiêu chuẩn gồm 6 hạng mục kiểm tra cốt lõi phủ rộng qua các Module chính của *SkyConnect* để thẩm định chất lượng ban đầu của mọi bản dựng mới.
- Dựa trên kết quả thực tế xảy ra ở Mốc 1 (`Build 4.2.0-rc1` gặp lỗi `500 Internal Server Error` ở bước chuyển sang thanh toán), bạn sẽ ra quyết định Chấp nhận (Accept) hay Từ chối (Reject) bản dựng này? Trình bày lý do và các hành động cần làm tiếp theo của Kiểm thử viên theo đúng quy trình.

**Nhiệm vụ 2: Triển khai Re-testing (Confirmation Testing) và Sanity Testing trên `Build 4.2.0-rc3`**

- Hãy lập kế hoạch thực thi Re-testing (Confirmation Testing) chi tiết cho cả 3 lỗi `BUG-SC-01`, `BUG-SC-02` và `BUG-SC-03` trên `Build 4.2.0-rc3` (nêu rõ dữ liệu/trạng thái đầu vào, thao tác kiểm chứng lại và tiêu chí để chuyển trạng thái lỗi sang Closed/Verified).
- Cũng trên `Build 4.2.0-rc3`, hãy xác định phạm vi thực hiện Sanity Testing (cần kiểm tra nhanh và sâu những luồng nghiệp vụ hợp lý nào xung quanh các điểm vừa thay đổi ở Module 1, 2, 3, 4, 5).
- Chỉ rõ sự khác biệt thực tế giữa Re-testing và Sanity Testing ngay trong bối cảnh xử lý `Build 4.2.0-rc3` để tránh nhầm lẫn hai khái niệm này.

**Nhiệm vụ 3: Phân tích tác động (Impact Analysis) và Chiến lược Regression Testing trước khi phát hành `v4.2.0`**

- Dựa trên hai thay đổi lớn của phiên bản `v4.2.0` (tính năng *Cash & Miles* và nâng cấp Thư viện Tính Thuế Phí Dùng Chung), hãy thực hiện Phân tích tác động (Impact Analysis) lên cả 5 Module của SkyConnect (chỉ rõ Module nào chịu ảnh hưởng trực tiếp, Module nào chịu ảnh hưởng gián tiếp và rủi ro lỗi dây chuyền tương ứng).
- Dựa trên phân tích tác động đó, hãy phân nhóm chiến lược Regression Testing theo 3 mức ưu tiên (`P1 - Nghiêm trọng`, `P2 - Cao`, `P3 - Trung bình`) và giải thích trong bối cảnh chỉ còn `1,5 ngày`, đội ngũ nên chọn Partial/Targeted Regression hay Full Regression, đồng thời nêu cách kết hợp giữa Automated Regression và Manual Regression (nếu hệ thống có sẵn một phần kiểm thử tự động).

**Nhiệm vụ 4: Phối hợp cả 4 phương pháp kiểm thử trong tình huống khẩn cấp `Hotfix 4.2.1` (quỹ thời gian `2 giờ`)**

- Hãy thiết kế một lộ trình kiểm thử từng bước trong `2 giờ` cho bản vá `Hotfix 4.2.1` (sửa lỗi tính phí chọn ghế cho Em bé dưới 2 tuổi ở Module 2), trong đó chỉ rõ thứ tự áp dụng và phạm vi cụ thể của từng phương pháp: Smoke Testing, Re-testing, Sanity Testing và Targeted Regression Testing.
- Phân tích ngắn gọn rủi ro thực tế sẽ xảy ra nếu trong tình huống gấp rút này, Kiểm thử viên chỉ thực hiện Re-testing (chỉ kiểm tra lại đúng trường hợp Em bé phí chọn ghế bằng `0 VNĐ`) mà bỏ qua Sanity Testing và Targeted Regression Testing cho các nhóm hành khách khác (Người lớn, Trẻ em từ 2 đến dưới 12 tuổi).

---

::: info INFO
1. **Smoke Testing (Kiểm thử khói/Build Verification Testing — BVT):**

- Bản chất: Tập hợp các bài kiểm thử cốt lõi được thực thi ngay khi nhận một bản dựng mới nhằm xác minh nhanh xem các chức năng xương sống quan trọng nhất của hệ thống có hoạt động ổn định hay không trước khi tiến hành kiểm thử chuyên sâu.
- Đặc trưng phạm vi: Rộng nhưng nông (Wide and Shallow) — đi qua hầu hết các Module chính ở luồng cơ bản (Happy Path) để ra quyết định Chấp nhận bản dựng (Accept Build) hay Từ chối bản dựng (Reject Build).

2. **Re-testing (Kiểm thử lại — Confirmation Testing):**

- Bản chất: Thực thi lại chính xác các kịch bản kiểm thử đã từng thất bại (Failed) trước đó (với cùng dữ liệu, điều kiện và các bước tái hiện lỗi) sau khi lập trình viên thông báo đã sửa lỗi (Bug Fix).
- Mục tiêu duy nhất: Xác nhận chắc chắn rằng khiếm khuyết cụ thể đó đã được khắc phục triệt để và sự cố cũ không còn tái diễn.

3. **Sanity Testing (Kiểm thử hợp lý/Kiểm thử sơ bộ chuyên sâu):**

- Bản chất: Một nhánh kiểm thử nhanh mang tính chọn lọc, thường thực hiện khi nhận bản dựng có các thay đổi nhỏ, bản vá lỗi hoặc tinh chỉnh ở một vài Module cụ thể.
- Đặc trưng phạm vi: Hẹp nhưng sâu (Narrow and Deep) — tập trung kiểm tra tính hợp lý và luồng nghiệp vụ xung quanh khu vực vừa thay đổi để đảm bảo bản sửa lỗi/tính năng nhỏ hoạt động đúng logic trước khi quyết định đổ nguồn lực chạy bộ kiểm thử hồi quy lớn.

4. **Regression Testing (Kiểm thử hồi quy):**

- Bản chất: Thực thi lại các kịch bản kiểm thử đã từng đạt (Passed) trên các phần chức năng không bị sửa đổi của hệ thống sau khi có thay đổi mã nguồn (thêm tính năng mới, sửa lỗi, nâng cấp thư viện dùng chung hoặc thay đổi môi trường).
- Mục tiêu: Đảm bảo các thay đổi mới không vô tình gây ra lỗi dây chuyền (Side Effects) hoặc làm hỏng các tính năng đang hoạt động ổn định trước đó. Tùy vào kết quả Phân tích tác động (Impact Analysis) và rủi ro, đội ngũ sẽ chọn Kiểm thử hồi quy một phần có mục tiêu (Partial/Targeted Regression) hoặc Kiểm thử hồi quy toàn phần (Full Regression).

Bảng đối chiếu nhanh bốn phương pháp kiểm thử chức năng

| Tiêu chí | Smoke Testing | Re-testing (Confirmation Testing) | Sanity Testing | Regression Testing |
| --- | --- | --- | --- | --- |
| Mục tiêu cốt lõi | Xác minh độ ổn định cơ bản của bản dựng mới (Go / No-Go). | Xác nhận lỗi cụ thể đã được sửa xong. | Kiểm tra nhanh tính hợp lý tại khu vực có thay đổi nhỏ/bản vá. | Đảm bảo thay đổi mới không làm hỏng các tính năng cũ. |
| Phạm vi kiểm thử | Rộng nhưng nông (luồng chính toàn hệ thống). | Rất hẹp (chỉ các Test Case từng Failed của lỗi đó). | Hẹp nhưng sâu (tập trung vào Module vừa sửa/thay đổi). | Trung bình đến rất rộng (các Module bị ảnh hưởng hoặc toàn hệ thống). |
| Thời điểm thực hiện | Ngay khi nhận bản dựng mới đầu chu kỳ hoặc bản dựng lớn. | Ngay sau khi Dev chuyển trạng thái lỗi sang "Đã sửa / Ready for Test". | Sau khi nhận bản dựng vá lỗi/chỉnh sửa nhỏ ở giai đoạn ổn định. | Sau khi thêm tính năng, sửa lỗi hoặc thay đổi hạ tầng/thư viện lõi. |
| Mức độ tài liệu hóa | Thường được kịch bản hóa cố định và ưu tiên tự động hóa. | Bám sát kịch bản lỗi và bước tái hiện trong Bug Report. | Thường linh hoạt, nhẹ thủ tục, ít kịch bản hóa cố định. | Được thiết kế bài bản trong bộ Regression Suite, cập nhật liên tục. |
:::

**Nhiệm vụ 1: Thiết kế Smoke Testing và ra quyết định Go/No-Go cho `Build 4.2.0-rc1`**

Theo nguyên tắc **rộng nhưng nông (Wide and Shallow)**, bộ Smoke Testing cần bao phủ nhanh luồng xương sống (Happy Path) qua toàn bộ 5 Module chính để thẩm định sức khỏe tổng thể của mọi bản dựng mới trước khi đưa vào kiểm thử chuyên sâu:

| Mã kịch bản | Module bao phủ | Hạng mục kiểm tra cốt lõi (Happy Path) | Kết quả kỳ vọng cơ bản |
| --- | --- | --- | --- |
| SM-01 | Module 5 *(Loyalty & Miles)* | Truy cập trang chủ và đăng nhập bằng một tài khoản hội viên hợp lệ; mở trang thông tin cá nhân và số dư dặm thưởng. | Hệ thống tải trang ổn định, đăng nhập thành công và hiển thị đúng thông tin hồ sơ cùng số dư dặm hiện có. |
| SM-02 | Module 1 *(Search & Pricing)* | Tìm kiếm chuyến bay một chiều cho `1` Người lớn trên một chặng bay phổ biến (ví dụ: TP.HCM đến Hà Nội). | Trả về danh sách chuyến bay kèm giá vé đã tính toán qua Thư viện Tính Thuế Phí Dùng Chung mà không gặp lỗi máy chủ hay trắng trang. |
| SM-03 | Module 2 *(Booking & Ancillaries)* | Chọn một chuyến bay từ kết quả tìm kiếm, nhập thông tin hành khách hợp lệ, chọn một dịch vụ bổ trợ cơ bản (chọn ghế hoặc mua thêm hành lý) và chuyển sang bước tiếp theo. | Dữ liệu hành khách và dịch vụ bổ trợ được lưu giữ chính xác, tổng tiền tạm tính cập nhật đúng và cho phép chuyển sang trang thanh toán. |
| SM-04 | Module 3 *(Payment & E-Ticketing — Luồng truyền thống)* | Thực hiện thanh toán đơn đặt chỗ ở SM-03 bằng phương thức phổ biến (Thẻ ngân hàng hoặc Ví điện tử thử nghiệm). | Giao dịch thanh toán thành công, hệ thống sinh mã đặt chỗ (PNR) hợp lệ và ghi nhận trạng thái xuất vé điện tử. |
| SM-05 | Module 3 & 5 *(Tính năng mới cốt lõi của `v4.2.0`)* | Thực hiện một luồng đặt vé cơ bản sử dụng phương thức Thanh toán kết hợp Dặm thưởng và Tiền mặt (Cash & Miles). | Hệ thống tính toán đúng tỷ lệ quy đổi dặm và tiền mặt, trừ dặm hợp lệ và hoàn tất xuất mã PNR. |
| SM-06 | Module 4 *(Manage Booking)* | Sử dụng mã PNR vừa tạo ở SM-04 để tra cứu trong mục Quản lý đặt chỗ. | Hiển thị đầy đủ hành trình, thông tin hành khách và các tùy chọn thao tác cốt lõi (Đổi chuyến, Hoàn vé) ở trạng thái khả dụng. |

Quyết định Go/No-Go cho `Build 4.2.0-rc1` và các hành động tiếp theo:

- Quyết định: Từ chối bản dựng (Reject Build / No-Go).
- Cơ sở lý do:
  - Mục tiêu duy nhất của Smoke Testing là xác minh bản dựng đủ độ ổn định tối thiểu để tiến hành các hoạt động kiểm thử chi tiết tốn nhiều nguồn lực.
  - Lỗi máy chủ `500 Internal Server Error` tại bước bấm "Tiếp tục sang Thanh toán" xảy ra trên mọi loại vé (kể cả luồng thanh toán truyền thống không dùng *Cash & Miles*), làm tê liệt hoàn toàn luồng nghiệp vụ trọng tâm của hệ thống đặt vé máy bay (không thể thanh toán, không sinh được mã PNR, từ đó kéo theo hàng loạt kịch bản ở Module 3, 4 và 5 rơi vào trạng thái bị chặn — Blocked). Việc giữ lại bản dựng này để kiểm thử sâu sẽ gây lãng phí lớn thời gian của toàn đội ngũ QA.

Các hành động chuẩn theo quy trình của Kiểm thử viên:

- Thu thập đầy đủ bằng chứng kỹ thuật: Ghi lại thời điểm phát sinh lỗi, thông tin đầu vào (chặng bay, loại vé, tài khoản), ảnh chụp màn hình và toàn bộ nhật ký phản hồi API (Request/Response trả mã `500`, thông báo lỗi từ Console/Network tab) để rút ngắn thời gian điều tra cho lập trình viên.
- Lập báo cáo lỗi chặn (Blocker/Critical Defect) và thông báo ngay lập tức: Tạo phiếu lỗi gắn mức độ nghiêm trọng cao nhất trên hệ thống quản lý lỗi, đồng thời thông báo trực tiếp cho Đội phát triển (Dev), Tech Lead và Quản lý dự án (PM) về quyết định Từ chối `Build 4.2.0-rc1`.
- Tạm dừng kiểm thử chức năng chi tiết trên `rc1`: Không tiến hành chạy bộ Test Case chi tiết trên bản dựng lỗi; chuyển sang rà soát dữ liệu kiểm thử hoặc chờ đội phát triển khắc phục sự cố và triển khai bản dựng mới (`Build 4.2.0-rc2`).
- Thực thi lại toàn bộ bộ Smoke Testing trên `Build 4.2.0-rc2`: Khi nhận bản dựng thay thế, cần chạy lại trọn vẹn 6 hạng mục Smoke Testing để đảm bảo bản sửa lỗi thanh toán không làm gãy các luồng xương sống khác trước khi chấp nhận bản dựng (Accept Build).

**Nhiệm vụ 2: Triển khai Re-testing (Confirmation Testing) và Sanity Testing trên `Build 4.2.0-rc3`**

Nguyên tắc của Re-testing là **chạy lại đúng kịch bản đã từng thất bại** (Failed) với cùng dữ liệu, trạng thái và các bước tái hiện trong phiếu báo cáo lỗi, sau đó đối chiếu kết quả trên cả tầng giao diện lẫn dữ liệu lưu trữ:

| Mã lỗi | Dữ liệu và Trạng thái đầu vào | Thao tác kiểm chứng lại (Re-testing Steps) | Kết quả kỳ vọng & Tiêu chí đóng lỗi (Closed/Verified) |
| --- | --- | --- | --- |
| `BUG-SC-01` *(Module 4 & 5)* | Tài khoản hội viên có lịch sử đặt thành công một vé máy bay bằng *Cash & Miles* (ví dụ: đã trừ `5.000 dặm` + `1.500.000 VNĐ`, số dư dặm còn lại là `10.000 dặm`, có mã PNR hợp lệ). | 1. Tra cứu mã PNR trong Quản lý đặt chỗ.<br>2. Chọn chức năng Đổi chuyến sang một chuyến bay mới có giá vé cao hơn (ví dụ chênh lệch `500.000 VNĐ`).<br>3. Hoàn tất thanh toán phần chênh lệch/phí đổi chuyến và kiểm tra lại số dư dặm thưởng. | Hệ thống cập nhật hành trình mới thành công, chỉ thu đúng khoản chênh lệch giá và phí đổi theo quy định, không trừ lặp lại `5.000 dặm` ban đầu (số dư dặm giữ nguyên `10.000 dặm` nếu trả chênh lệch bằng tiền mặt). Cả màn hình hiển thị lẫn lịch sử giao dịch dặm trong cơ sở dữ liệu đều khớp hoàn toàn. |
| `BUG-SC-02` *(Module 3 & 5)* | Tài khoản hội viên có số dư dặm ban đầu chính xác là `10.000 dặm`; thẻ ngân hàng thử nghiệm được cấu hình ở trạng thái bị từ chối giao dịch (không đủ số dư hoặc sai xác thực OTP). | 1. Chọn chuyến bay và chuyển sang bước thanh toán.<br>2. Chọn thanh toán *Cash & Miles* (nhập `5.000 dặm` + phần còn lại thanh toán qua thẻ ngân hàng thử nghiệm).<br>3. Xác nhận thanh toán để kích hoạt tình huống cổng thanh toán trả về trạng thái thất bại/từ chối. | Giao dịch báo thất bại, không phát sinh mã PNR hiệu lực; khoản `5.000 dặm` bị tạm giữ (hoặc đã trừ tạm) được hoàn trả ngay lập tức vào tài khoản hội viên (số dư quay về đúng `10.000 dặm`) kèm bản ghi lịch sử hoàn dặm rõ ràng trong Module 5. |
| `BUG-SC-03` *(Module 2)* | Hành trình bất kỳ với lựa chọn vé Hạng Thương gia (theo chính sách đã bao gồm sẵn `30 kg` hành lý ký gửi miễn cước). | 1. Chọn vé Hạng Thương gia và nhập thông tin hành khách.<br>2. Tại bước Dịch vụ bổ trợ, chọn mua thêm gói `10 kg` hành lý ký gửi phụ trội.<br>3. Kiểm tra chi tiết bảng kê phí hành lý và tổng số tiền cần thanh toán ở bước xác nhận. | Hệ thống hiển thị rõ `30 kg` tiêu chuẩn (`0 VNĐ`) và chỉ tính tiền cho phần phụ trội `10 kg` (tuyệt đối không nhân đơn giá cho tổng `40 kg`). Tổng tiền thanh toán cuối cùng khớp chính xác. |

*(Tiêu chí đóng lỗi chung: Cả 3 kịch bản phải đạt Pass nhất quán trên môi trường `Build 4.2.0-rc3`, không phát sinh lỗi phụ trên log API, và bằng chứng xác minh được đính kèm đầy đủ vào từng phiếu lỗi trước khi chuyển trạng thái sang Closed/Verified).*

Phạm vi thực hiện Sanity Testing: Vì `Build 4.2.0-rc3` là bản dựng vá 3 lỗi nghiệp vụ và có thêm một tinh chỉnh nhỏ ở bộ lọc sắp xếp chuyến bay, bạn cần áp dụng Sanity Testing theo nguyên tắc **hẹp nhưng sâu (Narrow and Deep)** tập trung vào 4 khu vực vừa có tác động mã nguồn:

Khu vực Module 1 (xung quanh tinh chỉnh bộ lọc sắp xếp theo giờ khởi hành):

- Kiểm tra sắp xếp tăng dần (sớm nhất đến muộn nhất) và giảm dần (muộn nhất đến sớm nhất) theo giờ khởi hành; chú ý các chuyến bay giao giữa hai ngày (như `23:50` và `00:15` ngày kế tiếp).
- Kết hợp sắp xếp theo giờ khởi hành với các bộ lọc khác (lọc theo hãng bay, khoảng giá, bay thẳng/có điểm dừng) và kiểm tra cho cả chặng đi lẫn chặng về của vé khứ hồi.

Khu vực Module 2 (xung quanh bản sửa `BUG-SC-03` về hành lý Hạng Thương gia):

- Kiểm tra hành vi mua thêm hành lý ký gửi của các hạng vé khác (Hạng Phổ thông tiết kiệm không có hành lý miễn cước, Hạng Phổ thông tiêu chuẩn có `20 kg` miễn cước) để bảo đảm logic tính phí phụ trội không bị sai lệch theo.
- Thử các thao tác sâu hơn như tăng/giảm gói hành lý (`10 kg` lên `20 kg`), bỏ chọn gói hành lý vừa mua hoặc đặt nhiều hành khách khác hạng/cùng hạng trong một đơn.

Khu vực Module 3 & 5 (xung quanh bản sửa `BUG-SC-02` về hoàn dặm khi thanh toán lỗi):

- Mở rộng kiểm tra các tình huống thất bại khác ngoài thẻ ngân hàng bị từ chối: người dùng tự bấm "Hủy giao dịch" tại cổng Ví điện tử, hoặc để phiên thanh toán hết thời gian chờ (Timeout) xem hệ thống có tự động giải phóng `5.000 dặm` nhất quán không.
- Xác minh nhanh trường hợp thanh toán *Cash & Miles* thành công vẫn trừ đúng `5.000 dặm` (tránh lỗi lập trình viên vô tình làm hệ thống luôn hoàn dặm ngay cả khi giao dịch thành công).

Khu vực Module 4 & 5 (xung quanh bản sửa `BUG-SC-01` về đổi chuyến vé *Cash & Miles*):

- Kiểm tra các nhánh nghiệp vụ lân cận: đổi vé *Cash & Miles* sang chuyến bay cùng mức giá, đổi sang chuyến bay giá thấp hơn, và thực hiện Hoàn/Hủy toàn bộ vé *Cash & Miles* để kiểm tra tính hợp lý của quy tắc cộng/trừ/hoàn dặm.

Phân biệt thực tế giữa Re-testing và Sanity Testing ngay trên `Build 4.2.0-rc3`:

- Re-testing mang tính **xác nhận đích danh**: chỉ lặp lại chính xác các kịch bản đã từng `Failed` (`BUG-SC-01`, `BUG-SC-02`, `BUG-SC-03`) với đúng điều kiện lỗi ban đầu để trả lời câu hỏi *"Ba lỗi đã báo cáo có thực sự được sửa xong chưa?"*. Ví dụ, Re-testing cho `BUG-SC-01` chỉ kiểm tra lại đúng tình huống đổi sang chuyến bay giá cao hơn không bị trừ trùng dặm.
- Sanity Testing mang tính **đánh giá tính hợp lý có chọn lọc ở vùng thay đổi**: không chỉ chạy lại lỗi cũ mà mở rộng chiều sâu xung quanh các khu vực vừa sửa mã nguồn và khu vực mới tinh chỉnh (bộ lọc giờ khởi hành ở Module 1, các nhánh thanh toán Timeout, đổi chuyến giá thấp hơn, hạng vé Phổ thông) để trả lời câu hỏi *"Các thay đổi nhỏ và bản vá trong `Build 4.2.0-rc3` có vận hành hợp lý, nhất quán và đủ tin cậy để tiến hành đợt kiểm thử hồi quy lớn hay không?"*.

**Nhiệm vụ 3: Phân tích tác động (Impact Analysis) và Chiến lược Regression Testing trước khi phát hành `v4.2.0`**

Phân tích tác động (Impact Analysis) lên cả 5 Module của *SkyConnect*: Phiên bản `v4.2.0` chứa hai thay đổi cốt lõi có độ lan tỏa rất cao: tính năng mới Cash & Miles và nâng cấp Thư viện Tính Thuế Phí Dùng Chung (`Shared Tax & Fee Engine`) (kèm theo các bản sửa lỗi ở `rc3`). Tác động cụ thể lên 5 Module như sau:

| Module | Mức độ & Tính chất tác động | Phân tích rủi ro lỗi dây chuyền (Side Effects) |
| --- | --- | --- |
| Module 1 *(Search & Pricing)* | Ảnh hưởng trực tiếp — Rất cao | Gọi trực tiếp `Shared Tax & Fee Engine` để hiển thị giá vé tổng và chi tiết thuế/phí sân bay cho từng nhóm hành khách (Người lớn, Trẻ em, Em bé) trên chặng nội địa/quốc tế. Ngoài ra còn chịu tác động trực tiếp từ tinh chỉnh bộ lọc sắp xếp theo giờ khởi hành ở `rc3`. |
| Module 2 *(Booking & Ancillaries)* | Ảnh hưởng trực tiếp và gián tiếp — Cao | Chịu tác động trực tiếp từ bản sửa `BUG-SC-03` (logic cộng dồn hành lý miễn cước và phụ trội theo hạng vé) và gián tiếp từ `Shared Tax & Fee Engine` trong trường hợp thuế VAT/phí áp dụng lên dịch vụ bổ trợ (ghế ngồi, hành lý) hoặc tổng giá tạm tính của đơn hàng bị thay đổi. |
| Module 3 *(Payment & E-Ticketing)* | Ảnh hưởng trực tiếp — Rất cao | Chịu tác động kép: luồng *Cash & Miles* thay đổi trực tiếp logic giao tiếp với cổng thanh toán (tách phần tiền mặt và phần dặm thưởng), đồng thời `Shared Tax & Fee Engine` quyết định số tiền cuối cùng gửi sang ngân hàng và bảng kê chi tiết thuế trên vé điện tử/hóa đơn. Rủi ro lớn là làm hỏng luồng thanh toán thuần tiền mặt đang ổn định hoặc lệch tổng tiền giữa cổng thanh toán và vé xuất ra. |
| Module 4 *(Manage Booking)* | Ảnh hưởng trực tiếp — Rất cao | Khi đổi chuyến hoặc hoàn vé, hệ thống phải gọi lại `Shared Tax & Fee Engine` để tính lại chênh lệch thuế phí sân bay hoặc phần thuế được hoàn; đồng thời phải xử lý đồng thời cả hai loại vé (vé mua thuần tiền mặt cũ và vé mua bằng *Cash & Miles*) sau bản sửa `BUG-SC-01`. |
| Module 5 *(Loyalty & Miles)* | Ảnh hưởng trực tiếp — Rất cao | Tương tác liên tục với Module 3 và 4 trong việc tạm giữ dặm, trừ dặm, hoàn dặm khi giao dịch lỗi hoặc hoàn vé (`BUG-SC-02`). Rủi ro dây chuyền nằm ở tính toàn vẹn số dư dặm, lịch sử giao dịch dặm và quy tắc cộng dặm sau chuyến bay (tách bạch vé tiền mặt thông thường với vé dùng *Cash & Miles*). |

Chiến lược Regression Testing theo 3 mức ưu tiên và Phương án triển khai trong `1.5 ngày`:

Phân nhóm ưu tiên Regression Testing theo rủi ro (Risk-based Prioritization):

- Mức `P1 - Nghiêm trọng` (Bắt buộc thực thi 100% trước khi phát hành):
  - Tính toán giá vé và biểu thuế/phí sân bay mới qua `Shared Tax & Fee Engine` cho đầy đủ phân loại hành khách (Người lớn, Trẻ em, Em bé), vé một chiều và khứ hồi.
  - Toàn bộ luồng thanh toán cốt lõi: thanh toán thuần tiền mặt (Thẻ quốc tế, Thẻ nội địa, Ví điện tử) và thanh toán *Cash & Miles* (thành công, bị từ chối, hết phiên), xác minh tạo mã PNR và xuất vé điện tử khớp tiền/khớp thuế.
  - Nghiệp vụ Đổi chuyến và Hoàn vé trên Module 4 đối với cả vé đặt trước `v4.2.0` (thuần tiền mặt) lẫn vé đặt bằng *Cash & Miles*, đối chiếu số dư dặm và tiền hoàn.
  - Tính phí hành lý ký gửi cho các hạng vé (Phổ thông và Thương gia).

- Mức `P2 - Cao` (Thực thi ngay sau khi hoàn tất P1):
  - Các dịch vụ bổ trợ còn lại (chọn ghế ngồi trả phí theo hạng vé, kết hợp nhiều hành khách trong một đơn).
  - Bộ lọc và sắp xếp chuyến bay trên Module 1 (trọng tâm vào giờ khởi hành kết hợp bộ lọc giá, hãng bay).
  - Quy trình tích lũy dặm sau chuyến đi, tra cứu lịch sử biến động dặm ở Module 5 và nội dung email gửi vé điện tử/hóa đơn chi tiết thuế phí.
  - Kiểm thử tương thích luồng chính trên cả Website và Ứng dụng di động (Android, iOS).

- Mức `P3 - Trung bình` (Chỉ thực thi nếu còn dư thời gian hoặc đưa vào bộ tự động chạy nền):
  - Các chức năng độc lập ít chịu ảnh hưởng từ thay đổi lần này như cập nhật thông tin hồ sơ cá nhân hội viên (đổi ảnh đại diện, địa chỉ liên hệ), trang tin tức/khuyến mãi tĩnh, các bộ lọc phụ ít sử dụng hoặc kiểm tra giao diện chi tiết trên các dòng thiết bị cũ ít người dùng.

Lựa chọn phạm vi hồi quy và Kết hợp Automated — Manual Regression:

- Lựa chọn phạm vi: Với quỹ thời gian chỉ còn `1.5 ngày`, đội ngũ QA cần chọn Targeted/Partial Regression Testing dựa trên rủi ro (Risk-based Targeted Regression) thay vì cố gắng chạy Full Regression thủ công toàn bộ hệ thống. Dù `Shared Tax & Fee Engine` có ảnh hưởng rộng đến cả 5 Module (khiến tập hợp `P1` và `P2` chiếm tỷ trọng lớn), việc loại bỏ có chủ đích các vùng độc lập ở mức `P3` giúp tập trung toàn lực bảo vệ các luồng doanh thu và dữ liệu tài chính sống còn.
- Kết hợp Automated Regression và Manual Regression:
  - Automated Regression (Ưu tiên chạy ngay lập tức): Kích hoạt bộ kiểm thử tự động API cho Core Pricing Engine/Shared Tax & Fee Engine (kiểm tra hàng loạt tổ hợp chặng bay, loại hành khách và biểu thuế mới trong vài phút), kết hợp chạy bộ kiểm thử UI tự động cho các luồng đặt vé, thanh toán truyền thống và kiểm tra hồi quy lặp đi lặp lại thuộc nhóm `P1` và `P2`.
  - Manual Regression (Tập trung nhân lực QA vào điểm rủi ro cao và khó tự động hóa): Kiểm thử thủ công đầu-cuối (End-to-End) trên cổng thanh toán Sandbox thực tế cho cả luồng tiền mặt lẫn *Cash & Miles*, xác minh chi tiết hiển thị trên email vé điện tử và ứng dụng di động thật, kiểm tra sâu các luồng Đổi/Hoàn vé phức tạp và rà soát các điểm mới sửa từ `rc3`.

**Nhiệm vụ 4: Phối hợp cả 4 phương pháp kiểm thử trong tình huống khẩn cấp `Hotfix 4.2.1` (quỹ thời gian `2 giờ`)**

Lộ trình kiểm thử từng bước trong `2 giờ` cho bản vá `Hotfix 4.2.1`:

Bản vá `Hotfix 4.2.1` sửa một điều kiện rẽ nhánh trong hàm kiểm tra phân loại hành khách ở Module 2 để khắc phục lỗi tính phí chọn ghế cho Em bé dưới 2 tuổi (Infant). Để vừa đảm bảo tốc độ xử lý khẩn cấp trong `120 phút`, vừa ngăn chặn nguy cơ phát sinh lỗi mới trên Production, Kiểm thử viên triển khai tuần tự 4 phương pháp theo bảng tiến độ sau:

| Khung thời gian | Giai đoạn/Phương pháp | Mục tiêu và Phạm vi thực hiện cụ thể |
| --- | --- | --- |
| Phút `00` đến `20` *(`20 phút`)* | Bước 1: Smoke Testing | Ngay khi `Hotfix 4.2.1` được triển khai lên môi trường Staging/Pre-Production, chạy nhanh bộ Smoke cốt lõi (đăng nhập, tìm chuyến bay, đặt vé 1 Người lớn, sang bước thanh toán, tạo PNR) — ưu tiên chạy song song bộ tự động nếu có. Mục tiêu đảm bảo bản dựng vá lỗi biên dịch ổn định và không làm sập hệ thống. |
| Phút `20` đến `40` *(`20 phút`)* | Bước 2: Re-testing (Confirmation Testing) | Tái hiện chính xác kịch bản gây sự cố từ báo cáo của tổng đài trên cả Website và Ứng dụng di động: tạo đơn đặt chỗ gồm `1` Người lớn + `1` Em bé dưới 2 tuổi, thực hiện chọn ghế ngồi có trả phí cho Người lớn tại Module 2. Xác minh phí chọn ghế của Em bé bằng đúng `0 VNĐ`, chỉ tính phí chọn ghế của Người lớn và tổng tiền thanh toán cuối cùng khớp chính xác. |
| Phút `40` đến `70` *(`30 phút`)* | Bước 3: Sanity Testing | Kiểm tra nhanh nhưng sâu tính hợp lý ngay xung quanh luồng Em bé và chọn ghế ở Module 2: đặt đơn có `2` Người lớn + `2` Em bé; thực hiện thay đổi sang loại ghế có mức phí khác (ghế tiêu chuẩn sang ghế hàng đầu), hủy chọn ghế rồi chọn lại; kiểm tra đặt vé khứ hồi có chọn ghế ở cả hai chiều đi và về; xác minh quy tắc an toàn hàng không (chặn chọn ghế hàng thoát hiểm cho người lớn đi kèm em bé nếu hệ thống có quy định). |
| Phút `70` đến `110` *(`40 phút`)* | Bước 4: Targeted Regression Testing | Tập trung kiểm thử hồi quy có mục tiêu vào các khu vực dùng chung hàm kiểm tra phân loại hành khách ở Module 2 và các luồng kế tiếp:<br>1. Kiểm tra tính phí chọn ghế cho nhóm Trẻ em (từ `2` đến dưới `12` tuổi) và Người lớn (đảm bảo hai nhóm này vẫn bị tính phí chọn ghế đầy đủ, không bị miễn phí nhầm).<br>2. Kiểm tra đơn hàng tổ hợp đầy đủ `1` Người lớn + `1` Trẻ em + `1` Em bé có chọn đồng thời ghế ngồi trả phí và hành lý ký gửi.<br>3. Kiểm tra hoàn tất thanh toán (cả tiền mặt thường và *Cash & Miles*), sinh mã PNR và đối chiếu bảng kê chi tiết giá/thuế phí trên vé điện tử. |
| Phút `110` đến `120` *(`10 phút`)* | Bước 5: Tổng hợp & Xác nhận phát hành (Sign-off) | Rà soát toàn bộ kết quả thực thi và log hệ thống; xác nhận không phát sinh lỗi mới; gửi báo cáo xác nhận chất lượng cho PM/DevOps để triển khai `Hotfix 4.2.1` lên Production (sau đó thực hiện thêm một lượt kiểm tra xác minh nhanh trên Production). |

Rủi ro thực tế nếu chỉ thực hiện Re-testing mà bỏ qua Sanity Testing và Targeted Regression Testing: Trong các đợt vá lỗi khẩn cấp (Hotfix), việc chỉ chạy đúng một kịch bản **Re-testing** (thấy phí chọn ghế của Em bé về `0 VNĐ` rồi ký duyệt phát hành ngay) tiềm ẩn hai nhóm rủi ro rất nghiêm trọng:

- Rủi ro từ việc bỏ qua Targeted Regression Testing (Lỗi dây chuyền sang nhóm hành khách và dịch vụ khác): Bản vá can thiệp trực tiếp vào điều kiện rẽ nhánh trong hàm kiểm tra phân loại hành khách dùng chung ở Module 2. Nếu lập trình viên viết nhầm ngưỡng tuổi hoặc nhầm mã loại hành khách (ví dụ gộp chung hành khách phụ thuộc gồm cả Trẻ em và Em bé vào nhánh miễn phí), hệ thống có thể vô tình đặt phí chọn ghế bằng `0 VNĐ` cho cả Trẻ em từ `2` đến dưới `12` tuổi (gây thất thoát doanh thu nghiêm trọng) hoặc làm sai lệch điều kiện tính hành lý ký gửi/thuế phí của Người lớn và Trẻ em vốn đang chạy ổn định trước đó.
- Rủi ro từ việc bỏ qua Sanity Testing (Sửa lỗi chưa triệt để trên các biến thể lân cận): Bản vá có thể chỉ giải quyết đúng trường hợp đơn giản nhất (`1` Người lớn + `1` Em bé, bay một chiều) nhưng vẫn phát sinh lỗi ở các tình huống vận hành rất phổ biến như vé khứ hồi (chỉ miễn phí chọn ghế chặng đi nhưng chặng về vẫn thu phí Em bé), đơn hàng có nhiều Em bé, hoặc khi hành khách đổi/hủy ghế trước lúc thanh toán làm tổng tiền tính sai. Nếu không phát hiện kịp thời trước khi đẩy lên Production, bản vá sẽ gây ra khủng hoảng lỗi chồng lỗi và buộc phải triển khai tiếp nhiều đợt Hotfix khẩn cấp khác.

### Non-Functional Testing: Performance Testing, Usability Testing, Security Testing, Compatibility Testing

#### Phân loại kiểm thử phi chức năng và chọn kỹ thuật hiệu năng chuyên biệt

Bạn là Kiểm thử viên tham gia dự án xây dựng **Cổng đăng ký tín chỉ và tra cứu điểm thi trực tuyến** cho một trường đại học có `35.000` sinh viên. Trong quá trình rà soát tài liệu đặc tả yêu cầu phi chức năng, bạn ghi nhận 6 yêu cầu kỹ thuật sau:

1. Vào đúng `08:00` sáng ngày mở cổng đăng ký môn học, hệ thống có thể tiếp nhận lượng truy cập tăng vọt từ `200` lên `15.000` sinh viên đăng nhập và gửi yêu cầu chọn lớp chỉ trong vòng `30 giây` mà không làm sập máy chủ.
2. Hệ thống phải vận hành liên tục suốt `72 giờ` mở cổng đăng ký với mức tải trung bình `3.000` sinh viên truy cập đồng thời mà bộ nhớ RAM của máy chủ không bị tràn dần theo thời gian.
3. Sinh viên khi đăng nhập bằng tài khoản của mình không thể sử dụng công cụ chỉnh sửa gói tin (như Postman hoặc Burp Suite) để thay đổi tham số `student_id` nhằm xem bảng điểm hoặc hủy học phần của sinh viên khác.
4. Giao diện đăng ký tín chỉ phải hiển thị đầy đủ các cột thông tin môn học, nút "Đăng ký" không bị che khuất hoặc vỡ bố cục khi mở trên trình duyệt Chrome, Safari, Edge và trên cả màn hình điện thoại di động lẫn máy tính bảng.
5. Quy trình tìm kiếm môn học, lọc theo lịch học và xác nhận đăng ký cần trực quan để một sinh viên năm nhất chưa từng sử dụng hệ thống có thể tự hoàn thành việc đăng ký trong vòng dưới `3 phút` mà không cần đọc tài liệu hướng dẫn dài dòng.
6. Đội ngũ kỹ thuật muốn biết ngưỡng chịu đựng tối đa của máy chủ là bao nhiêu người dùng đồng thời trước khi hệ thống ngừng phản hồi hoàn toàn, và kiểm tra xem sau khi giảm lượng truy cập về mức bình thường thì hệ thống có tự phục hồi được hay không.

Yêu cầu:

1. Hãy phân loại từng yêu cầu trên (từ `1` đến `6`) vào đúng loại hình **Non-Functional Testing** tương ứng (**Performance Testing**, **Usability Testing**, **Security Testing**, **Compatibility Testing**).
2. Riêng với các yêu cầu thuộc nhóm **Performance Testing**, hãy chỉ rõ tên gọi phân loại chi tiết hơn (**Load Testing**, **Stress Testing**, **Spike Testing**, hay **Endurance/Soak Testing**) và giải thích lý do.

::: info INFO
Nếu **Functional Testing** kiểm tra *"Hệ thống làm được gì?"* (What the system does), thì **Non-Functional Testing** đánh giá *"Hệ thống hoạt động tốt như thế nào?"* (How well the system behaves). Hoạt động này có thể được thực hiện ở mọi cấp độ kiểm thử (từ Unit, Integration, System đến Acceptance Testing).

1. **Performance Testing (Kiểm thử hiệu năng):** Đánh giá tốc độ phản hồi (Response Time), khả năng xử lý đồng thời (Concurrency), thông lượng (Throughput) và độ ổn định tài nguyên (CPU, RAM, băng thông) của hệ thống dưới các mức tải khác nhau. Các dạng phổ biến thường gặp trong thực tế bao gồm:

- **Load Testing (Kiểm thử tải):** Đo lường hiệu năng ở mức tải dự kiến hoặc tải cao điểm bình thường.
- **Stress Testing (Kiểm thử chịu tải cực hạn):** Đẩy hệ thống vượt quá giới hạn thiết kế để tìm điểm gãy (Breaking Point) và quan sát cách hệ thống phục hồi.
- **Spike Testing (Kiểm thử tải đột biến):** Tăng/giảm đột ngột lượng người dùng truy cập trong thời gian cực ngắn (ví dụ: săn mã giảm giá giờ vàng).
- **Endurance / Soak Testing (Kiểm thử sức bền):** Duy trì mức tải ổn định trong thời gian dài (nhiều giờ hoặc nhiều ngày) để phát hiện lỗi rò rỉ bộ nhớ (Memory Leak) hoặc suy giảm hiệu năng theo thời gian.

2. **Usability Testing (Kiểm thử tính khả dụng/Trải nghiệm người dùng):** Đánh giá mức độ dễ hiểu, dễ học, dễ sử dụng và sự hài lòng của người dùng thực tế khi tương tác với sản phẩm trong một ngữ cảnh sử dụng cụ thể (bao gồm cả tính tiếp cận — Accessibility cho người khuyết tật hoặc người cao tuổi).

3. **Security Testing (Kiểm thử bảo mật):** Đánh giá khả năng bảo vệ dữ liệu và duy trì chức năng của hệ thống trước các truy cập trái phép, tấn công mạng hoặc rò rỉ thông tin nhạy cảm — xoay quanh các thuộc tính cốt lõi như **Tính bảo mật (Confidentiality)**, **Tính toàn vẹn (Integrity)**, **Xác thực (Authentication)** và **Phân quyền (Authorization)**.

4. **Compatibility Testing (Kiểm thử tính tương thích):** Đánh giá khả năng phần mềm hoạt động ổn định, hiển thị đúng và trao đổi dữ liệu chính xác trên nhiều môi trường khác nhau: đa trình duyệt (Cross-browser), đa hệ điều hành (OS), đa kích thước màn hình/độ phân giải, đa cấu hình phần cứng hoặc khả năng tương thích ngược/xuôi giữa các phiên bản.
:::

1. Kiểm thử phi chức năng đánh giá các đặc tính vận hành của hệ thống ("hệ thống hoạt động tốt như thế nào") thay vì chỉ kiểm tra tính năng nghiệp vụ đơn thuần. Bảng dưới đây phân loại chi tiết từng yêu cầu:

| STT | Yêu cầu kỹ thuật | Loại hình Non-Functional Testing | Cơ sở phân tích lý thuyết |
| --- | --- | --- | --- |
| **1** | Lưu lượng truy cập tăng vọt từ `200` lên `15.000` sinh viên trong `30 giây` lúc `08:00` sáng mà không sập máy chủ. | **Performance Testing** *(Kiểm thử hiệu năng)* | Đánh giá khả năng xử lý và độ ổn định của hệ thống khi chịu sự biến động tải đột ngột về lượng người dùng đồng thời. |
| **2** | Vận hành liên tục suốt `72 giờ` với mức tải `3.000` người dùng đồng thời mà RAM không tràn dần. | **Performance Testing** *(Kiểm thử hiệu năng)* | Đánh giá độ bền bỉ, tính ổn định tài nguyên (bộ nhớ RAM, CPU) của hệ thống trong khoảng thời gian vận hành kéo dài. |
| **3** | Sinh viên không thể sửa tham số `student_id` qua Postman/Burp Suite để xem điểm hoặc hủy học phần của người khác. | **Security Testing** *(Kiểm thử bảo mật)* | Kiểm tra cơ chế **Phân quyền (Authorization)** và kiểm soát truy cập (chống lỗ hổng IDOR — truy cập đối tượng trực tiếp không an toàn). |
| **4** | Giao diện hiển thị đầy đủ các cột, nút "Đăng ký" không bị che khuất trên Chrome, Safari, Edge, điện thoại và máy tính bảng. | **Compatibility Testing** *(Kiểm thử tính tương thích)* | Đánh giá khả năng hiển thị và vận hành nhất quán của phần mềm trên đa dạng trình duyệt (Cross-browser) và kích thước màn hình thiết bị. |
| **5** | Sinh viên năm nhất chưa từng sử dụng có thể tự đăng ký xong trong dưới `3 phút` mà không cần đọc tài liệu hướng dẫn dài. | **Usability Testing** *(Kiểm thử tính khả dụng)* | Đánh giá mức độ dễ học (Learnability), tính trực quan, hiệu quả thao tác và sự hài lòng của người dùng thực tế khi tương tác. |
| **6** | Xác định ngưỡng chịu đựng tối đa của máy chủ trước khi ngừng phản hồi và kiểm tra khả năng tự phục hồi khi giảm tải. | **Performance Testing** *(Kiểm thử hiệu năng)* | Đánh giá giới hạn chịu tải cực đại (Breaking Point) và khả năng phục hồi trạng thái bình thường của hệ thống sau quá tải. |

2. Phân loại chi tiết các kỹ thuật Performance Testing ở Yêu cầu 1, 2 và 6

- **Yêu cầu 1 $\rightarrow$ Spike Testing (Kiểm thử tải đột biến):** Lưu lượng truy cập tăng dựng đứng từ `200` lên `15.000` người dùng chỉ trong `30 giây` (đúng thời điểm mở cổng `08:00` sáng). Spike Testing tập trung kiểm tra xem hệ thống có bị sập khi tải tăng hoặc giảm đột ngột trong thời gian cực ngắn hay không.
- **Yêu cầu 2 $\rightarrow$ Endurance Testing/Soak Testing (Kiểm thử sức bền):** Hệ thống phải duy trì mức tải ổn định (`3.000` người dùng đồng thời) trong thời gian rất dài (`72 giờ` liên tục). Loại kiểm thử này chuyên dùng để phát hiện các khiếm khuyết tích lũy theo thời gian như rò rỉ bộ nhớ (Memory Leak), đầy tệp nhật ký (Log) hoặc cạn kiệt kết nối cơ sở dữ liệu.
- **Yêu cầu 6 $\rightarrow$ Stress Testing (Kiểm thử chịu tải cực hạn):** Mục tiêu là đẩy tải vượt qua ngưỡng vận hành bình thường để tìm ra điểm gãy (Breaking Point — số lượng người dùng tối đa khiến hệ thống ngừng phản hồi) và quan sát xem hệ thống có sập an toàn (Graceful Degradation) cũng như tự phục hồi được khi tải hạ xuống hay không.

#### Phân tích sự cố thực tế do bỏ sót kiểm thử phi chức năng

Một công ty công nghệ tài chính (Fintech) vừa ra mắt ứng dụng **Chuyển tiền và thanh toán hóa đơn trên thiết bị di động**. Ở giai đoạn kiểm thử chức năng (Functional Testing), toàn bộ các tính năng đều hoạt động đúng 100% theo kịch bản trên thiết bị mẫu của nhóm phát triển. Tuy nhiên, ngay tuần đầu tiên phát hành ra thị trường, ứng dụng gặp phải 4 sự cố nghiêm trọng sau:

- **Sự cố A:** Khi người dùng thực hiện chuyển tiền thông qua mạng Wi-Fi công cộng không mã hóa, kẻ tấn công có thể chặn bắt gói tin truyền giữa ứng dụng và máy chủ để đọc được số tài khoản và mã phiên đăng nhập do dữ liệu chưa được mã hóa đầu-cuối (HTTPS/TLS).
- **Sự cố B:** Trên các dòng điện thoại iPhone có thiết kế phần khuyết màn hình (Dynamic Island/Tai thỏ) hoặc người dùng bật chế độ phóng to cỡ chữ hệ thống dành cho người mắt kém, nút "Xác nhận chuyển tiền" bị đẩy trôi xuống dưới mép màn hình và không thể bấm được.
- **Sự cố C:** Trong màn hình "Lịch sử giao dịch", hệ thống hiển thị danh sách hàng trăm giao dịch bằng các mã trạng thái kỹ thuật khó hiểu như `ERR_TXN_04` hay `PENDING_SETTLE`, đồng thời đặt nút "Hủy giao dịch" ngay sát cạnh nút "Xác nhận" với cùng màu sắc, khiến rất nhiều người dùng bấm nhầm và gọi điện khiếu nại tổng đài.
- **Sự cố D:** Thời gian phản hồi khi quét mã QR thanh toán mất trung bình `12 giây` (so với kỳ vọng dưới `2 giây`) vào khung giờ nghỉ trưa từ `11:30` đến `13:00` khi lượng nhân viên văn phòng thanh toán bữa trưa tăng cao.

Yêu cầu:

1. Xác định mỗi sự cố trên (từ A đến D) thuộc về thiếu sót của loại hình **Non-Functional Testing** nào.
2. Qua 4 sự cố này, hãy phân tích ngắn gọn tại sao một sản phẩm đạt **100% yêu cầu chức năng (Functional)** vẫn có thể thất bại nặng nề trên thị trường nếu đội ngũ dự án xem nhẹ kiểm thử phi chức năng.

---

1. Xác định loại hình Non-Functional Testing tương ứng với 4 sự cố

- **Sự cố A** (Dữ liệu chuyển tiền truyền qua Wi-Fi công cộng không được mã hóa HTTPS/TLS, kẻ tấn công có thể chặn bắt số tài khoản và mã phiên): Thuộc thiếu sót của **Security Testing (Kiểm thử bảo mật)** — cụ thể là vi phạm thuộc tính **Tính bảo mật của dữ liệu trên đường truyền (Data Confidentiality in Transit)**.
- **Sự cố B** (Nút "Xác nhận chuyển tiền" bị đẩy trôi xuống mép màn hình không bấm được trên iPhone có tai thỏ/Dynamic Island hoặc khi bật phóng to cỡ chữ cho người mắt kém): Thuộc thiếu sót của **Compatibility Testing (Kiểm thử tính tương thích thiết bị/hiển thị)** kết hợp với **Usability/Accessibility Testing (Kiểm thử tính khả dụng và khả năng tiếp cận cho người khuyết tật/mắt kém)**.
- **Sự cố C** (Hiển thị mã lỗi kỹ thuật khó hiểu như `ERR_TXN_04` và đặt nút "Hủy giao dịch" sát cạnh nút "Xác nhận" cùng màu sắc gây bấm nhầm): Thuộc thiếu sót của **Usability Testing (Kiểm thử tính khả dụng/Trải nghiệm người dùng)** — vi phạm nguyên tắc thiết kế giao diện thân thiện, ngôn ngữ dễ hiểu với người dùng cuối và phòng ngừa sai sót thao tác (User Error Protection).
- **Sự cố D** (Thời gian phản hồi quét mã QR mất `12 giây` thay vì dưới `2 giây` vào giờ cao điểm nghỉ trưa): Thuộc thiếu sót của **Performance Testing (Kiểm thử hiệu năng — cụ thể là Load Testing)** — hệ thống không đáp ứng được yêu cầu về thời gian phản hồi (Response Time) dưới mức tải cao điểm thực tế.

2. Lý do sản phẩm đạt 100% yêu cầu chức năng vẫn thất bại trên thị trường

Liên hệ trực tiếp với **Nguyên lý 7: Ngụy biện về việc không có lỗi — Absence-of-errors is a fallacy**, việc phần mềm thực hiện đúng logic chức năng ("làm được gì") mới chỉ đáp ứng một nửa bức tranh chất lượng. Trong môi trường vận hành thực tế:

- Nếu thiếu **Security Testing**, sản phẩm gây mất an toàn tài chính và rò rỉ dữ liệu, dẫn đến khủng hoảng niềm tin và vi phạm quy định pháp lý.
- Nếu thiếu **Performance Testing**, sản phẩm trở nên tê liệt đúng vào khung giờ vàng có nhiều khách hàng sử dụng nhất, làm gián đoạn giao dịch kinh doanh.
- Nếu thiếu **Compatibility Testing** và **Usability Testing**, người dùng không thể thao tác được trên chính chiếc điện thoại của họ hoặc liên tục bấm nhầm, dẫn đến tỷ lệ rời bỏ ứng dụng ngay sau vài lần sử dụng đầu tiên.

Do đó, **Functional Testing** và **Non-Functional Testing** là hai trụ cột bắt buộc phải song hành để tạo nên một sản phẩm thực sự có giá trị sử dụng.

#### Thiết kế các tình huống kiểm thử phi chức năng cho ứng dụng thương mại điện tử

Bạn được giao lập danh sách kiểm tra nhanh (Checklist) cho mảng **Non-Functional Testing** của tính năng **"Giỏ hàng và Thanh toán trực tuyến"** trên một trang web thương mại điện tử.

Yêu cầu: Hãy đề xuất **2 tình huống kiểm thử cụ thể** cho mỗi loại hình dưới đây (tổng cộng `8` tình huống), nêu rõ *mục tiêu kiểm tra* và *kết quả kỳ vọng*:

- **Security Testing (Kiểm thử bảo mật):** Tập trung vào tính toàn vẹn dữ liệu giá tiền/số lượng và bảo vệ thông tin thanh toán.
- **Usability Testing (Kiểm thử tính khả dụng):** Tập trung vào sự rõ ràng của thông báo lỗi nhập liệu và luồng thao tác thanh toán.
- **Compatibility Testing (Kiểm thử tính tương thích):** Tập trung vào sự khác biệt giữa các trình duyệt, hệ điều hành hoặc kích thước màn hình.
- **Performance Testing (Kiểm thử hiệu năng):** Tập trung vào tốc độ xử lý giỏ hàng và chịu tải trong đợt khuyến mãi.

---

Dưới đây là 8 tình huống kiểm thử phi chức năng cụ thể cho tính năng **"Giỏ hàng và Thanh toán trực tuyến"**:

1. Security Testing (Kiểm thử bảo mật)

**Tình huống 1.1 (Chống giả mạo giá tiền và số lượng khi gửi yêu cầu thanh toán):**

- *Mục tiêu kiểm tra:* Đảm bảo máy chủ không tin tưởng dữ liệu giá tiền từ trình duyệt người dùng gửi lên (kiểm tra tính toàn vẹn dữ liệu).
- *Thao tác và Kết quả kỳ vọng:* Sử dụng công cụ chặn bắt gói tin (như Burp Suite/DevTools) để sửa giá sản phẩm trong giỏ hàng từ `500.000 VNĐ` thành `1.000 VNĐ` hoặc sửa số lượng thành số âm (`-2`) trước khi gửi yêu cầu thanh toán; hệ thống phải từ chối giao dịch, báo lỗi bất thường và tính toán giá dựa trên dữ liệu gốc tại cơ sở dữ liệu máy chủ.

**Tình huống 1.2 (Bảo vệ thông tin thẻ thanh toán và dữ liệu nhạy cảm):**

- *Mục tiêu kiểm tra:* Đảm bảo thông tin thẻ tín dụng/thanh toán không bị lưu trữ dưới dạng văn bản thuần (Plaintext) trên trình duyệt hoặc lộ trong nhật ký hệ thống (Logs).
- *Thao tác và Kết quả kỳ vọng:* Thực hiện thanh toán bằng thẻ, sau đó kiểm tra Local Storage, Session Storage, Cookies của trình duyệt và tệp log máy chủ; số thẻ đầy đủ và mã bảo mật CVV không được lưu trữ công khai (số thẻ hiển thị phải được che mờ dạng `**** **** **** 1234`) và toàn bộ kết nối phải mã hóa qua HTTPS/TLS.

2. Usability Testing (Kiểm thử tính khả dụng)

**Tình huống 2.1 (Tính rõ ràng và hữu ích của thông báo lỗi nhập liệu thanh toán):**

- *Mục tiêu kiểm tra:* Đánh giá xem thông báo lỗi có giúp người dùng hiểu rõ nguyên nhân và cách khắc phục ngay lập tức hay không.
- *Thao tác và Kết quả kỳ vọng:* Người dùng nhập thiếu số điện thoại nhận hàng hoặc nhập sai định dạng ngày hết hạn thẻ khi thanh toán; hệ thống tự động cuộn tới đúng ô nhập liệu bị lỗi, làm nổi bật viền ô đó và hiển thị thông báo tiếng Việt rõ ràng hướng dẫn cách nhập đúng (thay vì báo lỗi chung chung như "Dữ liệu không hợp lệ").

**Tình huống 2.2 (Luồng thao tác thanh toán trực quan và khả năng chỉnh sửa giỏ hàng thuận tiện):**

- *Mục tiêu kiểm tra:* Đánh giá mức độ dễ sử dụng và sự minh bạch thông tin trong quá trình chốt đơn.
- *Thao tác và Kết quả kỳ vọng:* Người dùng thêm 3 sản phẩm vào giỏ, tăng/giảm số lượng, áp mã giảm giá và tiến hành thanh toán; mọi thay đổi về tổng tiền, phí vận chuyển và mức giảm giá đều cập nhật tức thì, rõ ràng trên cùng tầm mắt và người dùng có thể quay lại chỉnh sửa địa chỉ mà không bị mất dữ liệu giỏ hàng đã chọn.

3. Compatibility Testing (Kiểm thử tính tương thích)

**Tình huống 3.1 (Tương thích đa trình duyệt trên máy tính — Cross-browser):**

- *Mục tiêu kiểm tra:* Đảm bảo luồng giỏ hàng và cửa sổ cổng thanh toán hoạt động ổn định trên các trình duyệt phổ biến.
- *Thao tác và Kết quả kỳ vọng:* Thực hiện toàn bộ quy trình thêm sản phẩm vào giỏ, cập nhật số lượng và mở cổng thanh toán trên Google Chrome, Mozilla Firefox, Microsoft Edge và Apple Safari; giao diện không bị vỡ khung, các nút bấm phản hồi chính xác và cửa sổ thanh toán không bị trình duyệt chặn nhầm.

**Tình huống 3.2 (Tương thích đa thiết bị di động và độ phân giải màn hình — Responsive):**

- *Mục tiêu kiểm tra:* Đảm bảo hiển thị và thao tác chạm mượt mà trên màn hình nhỏ.
- *Thao tác và Kết quả kỳ vọng:* Mở trang giỏ hàng và thanh toán trên điện thoại iOS (Safari) và Android (Chrome) ở cả chế độ màn hình dọc và ngang; bảng danh sách sản phẩm tự động co giãn hợp lý, nút "Đặt hàng" luôn dễ bấm và bàn phím ảo không che khuất ô nhập thông tin thanh toán.

4. Performance Testing (Kiểm thử hiệu năng)

**Tình huống 4.1 (Tốc độ phản hồi khi cập nhật giỏ hàng và tính phí vận chuyển):**

- *Mục tiêu kiểm tra:* Đo lường thời gian phản hồi (Response Time) của các thao tác tương tác thường xuyên trong giỏ hàng.
- *Thao tác và Kết quả kỳ vọng:* Thực hiện thay đổi số lượng sản phẩm, chọn/bỏ chọn mã giảm giá và thay đổi địa chỉ giao hàng để tính lại phí vận chuyển; hệ thống phản hồi và cập nhật tổng tiền trong thời gian tiêu chuẩn (thường dưới `1 - 2 giây`) mà không gây giật lag giao diện.

**Tình huống 4.2 (Khả năng chịu tải đồng thời trong khung giờ khuyến mãi — Load/Spike Testing):**

- *Mục tiêu kiểm tra:* Đảm bảo dịch vụ giỏ hàng và thanh toán không bị treo hoặc nghẽn cổ chai khi có lượng lớn khách hàng chốt đơn cùng lúc.
- *Thao tác và Kết quả kỳ vọng:* Sử dụng công cụ kiểm thử hiệu năng (như JMeter hoặc k6) giả lập `5.000` người dùng đồng thời thực hiện thao tác thêm hàng vào giỏ và gửi yêu cầu tạo đơn thanh toán trong `15 phút`; tỷ lệ giao dịch lỗi (Error Rate) duy trì dưới ngưỡng cho phép (ví dụ dưới `0.5%`), không xảy ra tình trạng khóa chết cơ sở dữ liệu (Deadlock) hay trừ sai tồn kho.

#### Phân biệt ranh giới giữa Functional Testing và Non-Functional Testing

Trong một buổi họp lập kế hoạch kiểm thử cho hệ thống **Đặt vé máy bay trực tuyến**, các thành viên trong nhóm đưa ra 4 nhận định sau:

- **Nhận định 1:** *"Kiểm tra xem người dùng nhập đúng thông tin thẻ tín dụng thì có đặt được vé thành công hay không là Performance Testing vì nó liên quan đến tốc độ giao dịch."*
- **Nhận định 2:** *"Kiểm tra xem thông báo lỗi khi nhập sai mật khẩu có hiển thị đúng nội dung 'Sai mật khẩu' hay không là Functional Testing; còn kiểm tra xem hệ thống có khóa tạm thời tài khoản và chặn tấn công dò mật khẩu tự động (Brute-force) sau nhiều lần thử liên tiếp hay không là Security Testing."*
- **Nhận định 3:** *"Usability Testing chỉ là việc kiểm tra xem màu sắc nút bấm có đẹp giống bản thiết kế Figma hay không."*
- **Nhận định 4:** *"Non-Functional Testing chỉ cần thực hiện ở cuối dự án trong giai đoạn System Testing, không bao giờ thực hiện ở các cấp độ sớm hơn."*

Yêu cầu: Đánh giá từng nhận định trên là **Đúng** hay **Sai** theo chuẩn lý thuyết **ISTQB Foundation Level** và giải thích ngắn gọn cơ sở lập luận cho từng câu.

---

1. **Nhận định 1: SAI.** Việc kiểm tra xem người dùng nhập đúng thông tin thẻ tín dụng thì có đặt được vé thành công hay không là kiểm tra tính đúng đắn của nghiệp vụ ("hệ thống làm được gì"), do đó thuộc về **Functional Testing (Kiểm thử chức năng)**. Nó chỉ trở thành **Performance Testing** khi ta đo lường *tốc độ* xử lý giao dịch đó mất bao nhiêu giây hoặc hệ thống xử lý được bao nhiêu giao dịch thẻ tín dụng cùng lúc.

2. **Nhận định 2: ĐÚNG.** Thông báo hiển thị đúng nội dung quy định khi nhập sai mật khẩu là một yêu cầu hành vi chức năng cụ thể (**Functional Testing**). Trong khi đó, cơ chế khóa tạm thời tài khoản và chống tấn công dò mật khẩu tự động (Brute-force) nhằm bảo vệ hệ thống trước hành vi xâm nhập trái phép là yêu cầu thuộc phạm vi **Security Testing (Kiểm thử bảo mật)**. *(Lưu ý mở rộng: Một số tính năng bảo mật cụ thể như chức năng khóa tài khoản sau N lần nhập sai cũng có thể được kiểm tra thông qua các ca kiểm thử chức năng bảo mật).*

3. **Nhận định 3: SAI.** Kiểm tra màu sắc, kích thước nút bấm có khớp với bản thiết kế Figma hay không chỉ là kiểm tra giao diện đồ họa (**UI Testing**). **Usability Testing** có phạm vi rộng và sâu hơn nhiều: nó đánh giá mức độ dễ hiểu, dễ học, luồng thao tác thuận tiện, khả năng phòng ngừa sai sót cho người dùng và sự hài lòng thực tế khi sử dụng sản phẩm (một giao diện có màu sắc giống hệt Figma nhưng bố trí nút bấm rối rắm, khó dùng vẫn thất bại về Usability).

4. **Nhận định 4: SAI.** **Non-Functional Testing** có thể và nên được thực hiện ở **mọi cấp độ kiểm thử** (từ Unit, Integration, System cho đến Acceptance Testing) tùy thuộc vào tính chất yêu cầu. Ví dụ: ở **Unit Testing**, lập trình viên đã có thể đo tốc độ thực thi của một hàm thuật toán lõi hoặc kiểm tra rò rỉ bộ nhớ; ở **Integration Testing**, có thể kiểm tra tốc độ phản hồi của từng API và cơ chế xác thực giữa các dịch vụ trước khi chờ tới **System Testing**.

## Kiểm thử tĩnh và Kiểm thử động

### Kỹ thuật Review tài liệu (Walkthrough, Technical Review, Inspection)

#### Phân biệt Walkthrough, Technical Review và Inspection qua bối cảnh thực tế

Trong một dự án phát triển nền tảng ví điện tử và thanh toán hóa đơn, đội ngũ dự án tổ chức ba buổi rà soát tài liệu dưới đây:

- **Buổi rà soát 1:** Chuyên viên phân tích nghiệp vụ (BA) vừa soạn xong bản nháp đầu tiên của tài liệu mô tả luồng "Liên kết tài khoản ngân hàng". BA mời một lập trình viên, một kiểm thử viên và một nhân viên hỗ trợ nghiệp vụ tham gia một buổi trao đổi kéo dài `45` phút. BA trực tiếp trình bày từng màn hình và từng bước thao tác theo tài liệu để mọi người cùng nắm rõ luồng nghiệp vụ, đặt câu hỏi làm rõ các chỗ còn mơ hồ và góp ý sớm cho bản nháp.
- **Buổi rà soát 2:** Đội ngũ kiến trúc sư và lập trình viên cấp cao cùng kiểm thử viên thực hiện đánh giá tài liệu "Thiết kế kiến trúc hệ thống và mô hình cơ sở dữ liệu ví điện tử" trước khi lập trình hàng loạt. Trước buổi họp, từng người đọc kỹ tài liệu theo phân công, đối chiếu với chuẩn kiến trúc an toàn thông tin của công ty và ghi chú các điểm bất cập về hiệu năng, phân tách dịch vụ và ràng buộc khóa ngoại. Trong buổi họp có người điều phối và người ghi chép biên bản, tập trung thảo luận các khiếm khuyết kỹ thuật và tính khả thi của thiết kế.
- **Buổi rà soát 3:** Đối với tài liệu "Đặc tả quy tắc đối soát và hoàn tiền giao dịch lỗi" (một tài liệu có rủi ro tài chính cao và liên quan đến tuân thủ quy định thanh toán), dự án áp dụng quy trình rà soát chính thức với mức độ nghiêm ngặt cao. Tài liệu chỉ được đưa vào Review khi đạt điều kiện đầu vào (Entry Criteria). Mỗi reviewer được giao một góc nhìn/checklist riêng, thực hiện rà soát cá nhân độc lập trước cuộc họp và ghi nhận số lượng lỗi theo từng mức độ nghiêm trọng. Buổi họp có người điều phối (Moderator) và người ghi chép (Scribe) riêng, chỉ tập trung ghi nhận khiếm khuyết dựa trên tiêu chí/checklist mà không bàn cách sửa code tại chỗ, sau đó đối chiếu tiêu chí hoàn tất (Exit Criteria) và thống kê số liệu lỗi để phục vụ cải tiến quy trình.

Yêu cầu:

1. Xác định **Buổi rà soát 1**, **Buổi rà soát 2** và **Buổi rà soát 3** tương ứng với kỹ thuật nào trong ba kỹ thuật: **Walkthrough**, **Technical Review** và **Inspection**.
2. Dựa trên ba bối cảnh trên, hãy chỉ ra sự khác biệt cốt lõi về **mức độ trang trọng (formality)**, **vai trò người dẫn dắt/điều phối** và **mục tiêu chính** của từng kỹ thuật.

---

::: info INFO
**Static Testing (Kiểm thử tĩnh)** là hình thức đánh giá các sản phẩm công việc (work products — như tài liệu đặc tả yêu cầu SRS, bản thiết kế kiến trúc/giao diện, mã nguồn, kịch bản kiểm thử...) **mà không cần thực thi mã chương trình**. Trong đó, **Review (Rà soát/Đánh giá)** là một trong hai nhóm chính của Static Testing (bên cạnh Phân tích tĩnh — Static Analysis).

Một quy trình Review tiêu chuẩn thường gồm các bước: **Lập kế hoạch (Planning) $\rightarrow$ Khởi động Review (Initiate Review) $\rightarrow$ Đánh giá cá nhân (Individual Review) $\rightarrow$ Phân tích vấn đề và ra quyết định (Issue Analysis & Decision-making) $\rightarrow$ Sửa chữa và báo cáo (Fixing & Reporting)**. Tùy theo mục tiêu, mức độ trang trọng (formality) và người tham gia, ISTQB phân biệt 3 loại hình Review chính sau:

1. **Walkthrough (Duyệt/Hướng dẫn qua tài liệu):**

- **Mục đích chính:** Tác giả (hoặc người trình bày) dẫn dắt người tham gia đi qua tài liệu/sản phẩm công việc để tạo sự hiểu biết chung, thu thập phản hồi ban đầu, giải đáp thắc mắc và phát hiện các điểm chưa rõ hoặc sai sót sơ bộ.
- **Đặc trưng:** Mức độ trang trọng thấp đến trung bình; **tác giả thường là người chủ trì/dẫn dắt chính**; có thể có hoặc không có người ghi chép (scribe) riêng biệt tùy bối cảnh.

2. **Technical Review (Rà soát kỹ thuật):**

- **Mục đích chính:** Đánh giá xem tài liệu kỹ thuật hoặc thiết kế (như kiến trúc hệ thống, thiết kế cơ sở dữ liệu, thiết kế giao diện kỹ thuật, đặc tả kỹ thuật) có **phù hợp với mục tiêu kỹ thuật, tiêu chuẩn kiến trúc, tính khả thi và sự nhất quán nội bộ** hay không, đồng thời phát hiện các khiếm khuyết kỹ thuật sớm.
- **Đặc trưng:** Mức độ trang trọng trung bình; có sự tham gia của các chuyên gia/đồng nghiệp có năng lực kỹ thuật liên quan (như kiến trúc sư hệ thống, lập trình viên cấp cao, kiểm thử viên); thường có **người điều phối/chủ trì riêng (moderator/facilitator)** (không nhất thiết là tác giả) và **người ghi chép (scribe)**; có bước chuẩn bị/đánh giá cá nhân trước buổi họp.

3. **Inspection (Thanh tra/Kiểm tra chính thức):**

- **Mục đích chính:** Là hình thức Review có **mức độ trang trọng cao nhất** và có cấu trúc chặt chẽ nhất nhằm phát hiện tối đa khiếm khuyết dựa trên các quy tắc, tiêu chí và **danh sách kiểm tra (checklists)** đã được định nghĩa rõ, đồng thời thu thập dữ liệu đo lường (metrics — như số lượng lỗi tìm được theo từng loại, thời gian rà soát) để cải tiến quy trình.
- **Đặc trưng:** Tuân thủ quy trình nghiêm ngặt; có các vai trò phân định rõ ràng (**Author — Tác giả**, **Moderator/Facilitator — Người điều phối**, **Reviewers — Người rà soát**, **Scribe/Recorder — Người ghi chép**, và có thể có **Inspection Leader/Management**); **bắt buộc có giai đoạn đánh giá cá nhân kỹ lưỡng trước buổi họp** sử dụng checklist; có **tiêu chí đầu vào (Entry Criteria)** và **tiêu chí thoát/hoàn tất (Exit Criteria)** rõ ràng; không dùng buổi họp Inspection để tranh luận cách sửa lỗi (việc sửa lỗi diễn ra sau đó).
:::

1. Các loại hình Review được phân biệt dựa trên mục đích, mức độ trang trọng (formality) và vai trò điều phối:

- **Buổi rà soát 1** (BA trình bày bản nháp đầu tiên của luồng "Liên kết tài khoản ngân hàng" trong 45 phút để mọi người nắm rõ luồng nghiệp vụ, đặt câu hỏi và góp ý sớm): Tương ứng với **Walkthrough (Duyệt / Hướng dẫn qua tài liệu)**.
- **Buổi rà soát 2** (Kiến trúc sư, lập trình viên cấp cao và kiểm thử viên chuẩn bị trước theo phân công, đối chiếu tài liệu "Thiết kế kiến trúc hệ thống và mô hình cơ sở dữ liệu" với chuẩn kiến trúc, có người điều phối và thư ký riêng để thảo luận khiếm khuyết kỹ thuật và tính khả thi): Tương ứng với **Technical Review (Rà soát kỹ thuật)**.
- **Buổi rà soát 3** (Áp dụng quy trình nghiêm ngặt cao nhất cho tài liệu rủi ro tài chính cao "Đặc tả quy tắc đối soát và hoàn tiền", có Entry/Exit Criteria, sử dụng checklist theo từng góc nhìn, có Moderator và Scribe riêng, không bàn cách sửa tại chỗ và thu thập metrics cải tiến quy trình): Tương ứng với **Inspection (Thanh tra/Kiểm tra chính thức)**.

2. Bảng so sánh sự khác biệt cốt lõi giữa ba kỹ thuật Review

| Tiêu chí so sánh | Walkthrough (Buổi 1) | Technical Review (Buổi 2) | Inspection (Buổi 3) |
| --- | --- | --- | --- |
| **Mức độ trang trọng (Formality)** | **Thấp đến trung bình.** Linh hoạt, ít thủ tục hành chính; không bắt buộc có tiêu chí đầu vào/đầu ra nghiêm ngặt hay thống kê số liệu. | **Trung bình.** Có cấu trúc rõ ràng, có bước chuẩn bị/đánh giá cá nhân trước buổi họp và ghi nhận biên bản vấn đề. | **Cao nhất (Trang trọng và chặt chẽ nhất).** Tuân thủ quy trình chuẩn mực từng bước, có Entry Criteria, Exit Criteria, quy tắc/checklist rõ ràng và thu thập số liệu đo lường (metrics). |
| **Vai trò người dẫn dắt/điều phối** | **Tác giả (Author)** trực tiếp chủ trì, dẫn dắt người tham gia đi qua từng phần của tài liệu và giải thích nội dung. | Thường có **Người điều phối (Moderator/Facilitator)** riêng biệt (không phải tác giả) điều hành thảo luận, đi kèm người ghi chép (Scribe). | **Bắt buộc có Moderator (Người điều phối) độc lập** (đã qua đào tạo/có năng lực điều hành) và **Scribe (Người ghi chép)** riêng biệt với tác giả. |
| **Mục tiêu chính** | Tạo sự hiểu biết chung về tài liệu/sản phẩm, thu thập phản hồi ban đầu, làm rõ điểm mơ hồ và phát hiện sai sót sơ bộ. | Đánh giá tính đúng đắn, tính khả thi, sự tuân thủ chuẩn kỹ thuật/kiến trúc và phát hiện các khiếm khuyết kỹ thuật trong thiết kế/đặc tả. | Phát hiện tối đa khiếm khuyết dựa trên quy tắc/checklist, ngăn ngừa lỗi tương tự lặp lại và thu thập dữ liệu đo lường để cải tiến quy trình. |

#### Nhận diện vai trò tham gia và quy tắc vận hành của Inspection

Một công ty phát triển phần mềm quản lý chuỗi nhà hàng lần đầu tiên áp dụng kỹ thuật **Inspection** cho tài liệu "Đặc tả tính toán chi phí nguyên vật liệu và định mức hao hụt". Trong buổi họp Review, một số thành viên có những hành vi sau:

- **Hành vi 1:** Tác giả tài liệu (BA) tự đứng ra điều phối toàn bộ cuộc họp, vừa đọc tài liệu vừa tự bảo vệ quan điểm của mình mỗi khi người khác chỉ ra điểm mâu thuẫn, đồng thời tự ghi chép sơ sài.
- **Hành vi 2:** Một reviewer không đọc tài liệu trước ở nhà mà mở tài liệu ra xem lần đầu ngay trong buổi họp, sau đó dành `30` phút tranh luận chi tiết về việc nên viết lại đoạn mã SQL hay sửa thuật toán theo cách nào cho đẹp nhất.
- **Hành vi 3:** Một reviewer khác sử dụng **Checklist** rà soát tài liệu đặc tả (kiểm tra tính đầy đủ, tính nhất quán, tính mơ hồ, khả năng kiểm thử được của từng yêu cầu) và ghi nhận rõ từng khiếm khuyết vào bảng theo dõi để chuyển cho tác giả xử lý sau cuộc họp.

Yêu cầu:

1. Hãy chỉ ra **Hành vi 1** và **Hành vi 2** đang vi phạm những nguyên tắc/vai trò nào của **Inspection** theo chuẩn ISTQB, và giải thích tại sao các hành vi đó làm giảm hiệu quả của buổi Inspection.
2. Nêu rõ nhiệm vụ của các vai trò cốt lõi trong một buổi **Inspection** chuẩn (**Author**, **Moderator/Facilitator**, **Reviewer**, **Scribe/Recorder**) và lý do tại sao buổi Inspection không nên biến thành buổi tranh luận giải pháp sửa lỗi chi tiết.

---

1. Theo chuẩn quy trình **Inspection**, hai hành vi đầu tiên đã vi phạm nghiêm trọng các nguyên tắc vận hành cốt lõi:

**Phân tích Hành vi 1 (Tác giả tự điều phối cuộc họp, vừa bảo vệ quan điểm vừa ghi chép sơ sài):**

- *Vi phạm nguyên tắc tách bạch vai trò (Role Separation):* Trong Inspection, tác giả (**Author**) tuyệt đối **không** được kiêm nhiệm vai trò người điều phối (**Moderator**) hay người ghi chép (**Scribe**).
- *Tác hại đối với hiệu quả Review:* Khi tác giả tự điều phối và có tâm lý phòng thủ/bảo vệ sản phẩm của mình, các thành viên khác sẽ e ngại không dám chỉ ra lỗi thẳng thắn, đồng thời cuộc họp dễ biến thành cuộc tranh cãi cá nhân. Việc vừa dẫn dắt vừa tự ghi chép sơ sài cũng làm bỏ sót nhiều khiếm khuyết đã được phát hiện.


**Phân tích Hành vi 2 (Reviewer không chuẩn bị trước ở nhà và dành 30 phút tranh luận cách viết code/sửa thuật toán trong buổi họp):**

- *Vi phạm giai đoạn Đánh giá cá nhân (Individual Review/Preparation):* Inspection yêu cầu mọi Reviewer phải đọc kỹ tài liệu và đối chiếu với checklist **trước** khi cuộc họp diễn ra. Việc mở tài liệu xem lần đầu tại cuộc họp làm lãng phí thời gian chung của cả nhóm và làm giảm sâu số lượng lỗi tìm được.
- *Vi phạm mục tiêu của buổi họp Inspection (Defect Detection vs. Defect Resolution):* Buổi họp Inspection chỉ tập trung vào việc **phát hiện, xác nhận và ghi nhận khiếm khuyết (Defects)** chứ không dùng để thiết kế lại giải pháp hay tranh luận cách sửa chi tiết. Dành 30 phút bàn cách viết mã SQL làm lệch trọng tâm cuộc họp, gây cháy giáo án và không rà soát hết phần tài liệu còn lại.

2. Nhiệm vụ các vai trò cốt lõi và lý do không tranh luận giải pháp sửa lỗi tại buổi họp

**Nhiệm vụ của 4 vai trò cốt lõi trong Inspection:**

- **Author (Tác giả):** Là người tạo ra sản phẩm công việc đang được rà soát (tài liệu đặc tả, thiết kế, mã nguồn); có nhiệm vụ giải thích ngắn gọn các điểm chưa rõ khi được hỏi và **tiếp nhận danh sách lỗi để chỉnh sửa sau buổi họp**.
- **Moderator/Facilitator (Người điều phối):** Là người chịu trách nhiệm lập kế hoạch buổi Inspection, kiểm tra điều kiện đầu vào (Entry Criteria), điều hành cuộc họp đúng trọng tâm và tiến độ, giữ thái độ trung lập và kiểm tra điều kiện hoàn tất (Exit Criteria) sau khi tác giả sửa lỗi.
- **Reviewer (Người rà soát):** Là các chuyên gia nghiệp vụ hoặc kỹ thuật (BA, Dev, Tester...) có nhiệm vụ đọc tài liệu trước cuộc họp, đối chiếu với quy tắc/checklist theo góc nhìn được phân công để tìm ra các điểm bất thường, mâu thuẫn hoặc khiếm khuyết.
- **Scribe/Recorder (Người ghi chép):** Là người ghi lại đầy đủ, chính xác mọi khiếm khuyết được thống nhất trong buổi họp (vị trí lỗi, mô tả lỗi, mức độ nghiêm trọng) và các quyết định liên quan vào biên bản/hệ thống theo dõi.

**Lý do buổi Inspection không nên biến thành buổi tranh luận cách sửa lỗi chi tiết:** Việc tìm giải pháp kỹ thuật tối ưu đòi hỏi thời gian nghiên cứu sâu và thường chỉ cần sự tham gia của tác giả cùng một vài chuyên gia kỹ thuật liên quan. Nếu đưa ra bàn luận giữa đông đủ thành viên trong cuộc họp Inspection sẽ làm tiêu tốn nguồn lực nhân sự chung, kéo dài thời gian họp quá giới hạn tập trung (thường một phiên Inspection hiệu quả chỉ nên kéo dài tối đa khoảng 1,5 đến 2 giờ) và làm giảm năng suất phát hiện lỗi trên toàn bộ tài liệu.

#### Lựa chọn kỹ thuật Review phù hợp theo ngữ cảnh và mức độ rủi ro

Bạn là Trưởng nhóm Kiểm thử (Test Lead) tham gia tư vấn cách thức Review cho 4 tài liệu/sản phẩm công việc trong một dự án xây dựng hệ thống **Quản lý bán vé sự kiện và hòa nhạc trực tuyến**:

- **Tài liệu 1:** Bản nháp sơ bộ ý tưởng luồng "Đặt vé theo sơ đồ chỗ ngồi" do BA vừa phác thảo để đồng bộ nhận thức ban đầu giữa BA, Dev và Tester trước khi viết chi tiết.
- **Tài liệu 2:** Tài liệu "Thiết kế giao diện lập trình ứng dụng (API Specification) và cấu trúc hàng đợi xử lý đơn hàng" cần đánh giá tính đúng đắn về mặt kỹ thuật, khả năng mở rộng và tính nhất quán giữa các mô-đun.
- **Tài liệu 3:** Tài liệu "Đặc tả thuật toán phân bổ ghế ngồi ưu tiên và xử lý hoàn tiền tự động khi hủy sự kiện" — khu vực có rủi ro tài chính và khiếu nại cao, cần kiểm tra chặt chẽ theo checklist, đo lường lỗi để rút kinh nghiệm quy trình và đảm bảo chất lượng trước khi chuyển giao.
- **Tài liệu 4:** Danh sách các kịch bản kiểm thử (Test Cases) do một kiểm thử viên mới viết cho tính năng "Áp dụng mã giảm giá", cần rà soát nhanh để đảm bảo hiểu đúng yêu cầu và không bỏ sót trường hợp cơ bản.

Yêu cầu: Với từng tài liệu/sản phẩm công việc trên (từ `1` đến `4`), hãy đề xuất kỹ thuật Review phù hợp nhất (**Walkthrough**, **Technical Review** hay **Inspection**) và giải thích lý do lựa chọn dựa trên mục tiêu, đối tượng tham gia và mức độ rủi ro của từng tài liệu.

---

Dựa trên nguyên tắc **kiểm thử phụ thuộc vào ngữ cảnh (Context-dependent)** và mức độ rủi ro của từng sản phẩm công việc theo giáo trình **ISTQB Foundation Level**:

**Tài liệu 1 (Bản nháp sơ bộ ý tưởng luồng "Đặt vé theo sơ đồ chỗ ngồi" cần đồng bộ nhận thức ban đầu):**

- **Kỹ thuật đề xuất:** **Walkthrough**.
- **Lý do lựa chọn:** Tài liệu mới chỉ ở dạng bản nháp ý tưởng ban đầu, mục tiêu chính là để tác giả (BA) trình bày tổng quan cho Dev và Tester cùng hiểu luồng nghiệp vụ, đặt câu hỏi làm rõ và góp ý sớm trước khi viết đặc tả chi tiết. Mức độ trang trọng thấp của Walkthrough giúp trao đổi nhanh, cởi mở và không tốn chi phí thủ tục không cần thiết ở giai đoạn phác thảo.

**Tài liệu 2 (Tài liệu "Thiết kế giao diện lập trình ứng dụng API Specification và cấu trúc hàng đợi xử lý đơn hàng"):**

- **Kỹ thuật đề xuất:** **Technical Review**.
- **Lý do lựa chọn:** Đây là tài liệu kiến trúc và thiết kế kỹ thuật chuyên sâu, đòi hỏi sự thẩm định của các đồng nghiệp có chuyên môn kỹ thuật (Tech Lead, Backend Dev, QA Automation/Performance) về tính đúng đắn kỹ thuật, chuẩn giao tiếp API, khả năng chịu tải hàng đợi và tính nhất quán giữa các mô-đun trước khi lập trình. Technical Review với sự chuẩn bị trước và điều phối thảo luận kỹ thuật là lựa chọn sát hợp nhất.

**Tài liệu 3 (Tài liệu "Đặc tả thuật toán phân bổ ghế ngồi ưu tiên và xử lý hoàn tiền tự động khi hủy sự kiện" — rủi ro tài chính và khiếu nại cao):**

- **Kỹ thuật đề xuất:** **Inspection**.
- **Lý do lựa chọn:** Đây là khu vực nghiệp vụ phức tạp, có tác động trực tiếp đến tài chính và quyền lợi khách hàng (rủi ro cao nếu sai sót). Do đó cần áp dụng hình thức Review trang trọng và chặt chẽ nhất là Inspection — sử dụng checklist chuyên biệt để rà soát mọi trường hợp biên của thuật toán hoàn tiền/phân bổ ghế, có Moderator độc lập kiểm soát chất lượng và thu thập số liệu lỗi (metrics) để đảm bảo tài liệu đạt chuẩn hoàn chỉnh trước khi chuyển sang giai đoạn lập trình.

**Tài liệu 4 (Danh sách Test Cases do kiểm thử viên mới viết cho tính năng "Áp dụng mã giảm giá"):**

- **Kỹ thuật đề xuất:** **Walkthrough** *(hoặc rà soát đồng cấp dạng Informal Review/Peer Walkthrough)*.
- **Lý do lựa chọn:** Mục tiêu chính là hỗ trợ, hướng dẫn kiểm thử viên mới kiểm tra lại mức độ hiểu đúng yêu cầu và độ bao phủ các trường hợp cơ bản. Việc kiểm thử viên mới trực tiếp trình bày các kịch bản đã viết để Test Lead hoặc thành viên nhiều kinh nghiệm hơn góp ý nhanh giúp vừa phát hiện thiếu sót kịp thời, vừa đào tạo nâng cao năng lực cho nhân sự mới một cách hiệu quả.

#### Lợi ích của Review tài liệu (Static Testing) và các yếu tố giúp Review thành công

Trong một dự án phần mềm, một số thành viên cho rằng việc tổ chức các buổi Review tài liệu tốn nhiều thời gian họp hành, chuẩn bị checklist và đọc tài liệu trước nên thà bỏ qua Review và đợi đến khi có bản phần mềm chạy được (Dynamic Testing) rồi mới kiểm thử trực tiếp trên giao diện.

Yêu cầu:

1. Hãy phân tích tại sao việc bỏ qua Review tài liệu và chờ đến khi chạy phần mềm mới kiểm thử lại khiến dự án tốn kém thời gian và chi phí hơn (liên hệ với bản chất của **Static Testing**, nguyên lý **Early Testing** và chi phí sửa lỗi qua các giai đoạn).
2. Đề xuất **3 yếu tố then chốt** giúp một buổi Review tài liệu trong dự án đạt hiệu quả cao, tránh hình thức hoặc sa đà lan man.

---

1. Quan điểm *"bỏ qua Review tài liệu để tiết kiệm thời gian và chờ chạy phần mềm rồi mới kiểm thử"* là một sai lầm phổ biến:

- **Sự lây lan của khiếm khuyết (Defect Propagation):** Một điểm mơ hồ, thiếu sót hoặc mâu thuẫn trong tài liệu đặc tả yêu cầu (SRS) nếu không được phát hiện ở giai đoạn **Static Testing (Review)** sẽ di truyền sang giai đoạn thiết kế, lập trình và viết kịch bản kiểm thử. Lúc này, một lỗi nhỏ trên văn bản biến thành hàng trăm dòng mã nguồn sai và nhiều ca kiểm thử sai lệch.
- **Chi phí sửa lỗi tăng theo cấp số nhân (liên hệ Nguyên lý 3 — Early Testing):** Sửa một câu mô tả sai trong tài liệu đặc tả trước khi viết code chỉ mất vài phút chỉnh sửa văn bản với chi phí rất thấp. Ngược lại, nếu để đến giai đoạn **Dynamic Testing** (khi phần mềm đã lập trình xong) mới phát hiện ra rằng toàn bộ luồng nghiệp vụ hoặc cấu trúc dữ liệu bị xây dựng sai do hiểu nhầm yêu cầu ban đầu, đội ngũ dự án phải tốn chi phí gấp hàng chục lần để cập nhật lại tài liệu, viết lại mã nguồn, chỉnh sửa cơ sở dữ liệu và thực hiện kiểm thử hồi quy toàn bộ hệ thống.
- **Phát hiện những loại lỗi mà Dynamic Testing khó tìm thấy:** Review tài liệu phát hiện trực tiếp các lỗi về tính nhất quán, tính đầy đủ, sự tuân thủ tiêu chuẩn hoặc các yêu cầu bị bỏ quên hoàn toàn trong đặc tả — những thứ mà việc chạy phần mềm theo kịch bản có sẵn rất dễ bỏ qua.

2. Ba yếu tố then chốt giúp một buổi Review tài liệu đạt hiệu quả cao

- **Mục tiêu rõ ràng, phạm vi vừa phải và có sự chuẩn bị cá nhân kỹ lưỡng trước cuộc họp:** Mỗi phiên Review chỉ nên giới hạn khối lượng tài liệu ở mức vừa đủ để người rà soát duy trì sự tập trung; đồng thời mọi thành viên tham gia phải dành thời gian đọc kỹ tài liệu và ghi chú sẵn các vấn đề trước khi bước vào buổi họp chung.
- **Sử dụng Danh sách kiểm tra (Checklists) phù hợp và phân công góc nhìn rà soát rõ ràng:** Cung cấp checklist tập trung vào các rủi ro trọng yếu (tính đầy đủ, tính nhất quán, điều kiện biên, xử lý ngoại lệ...) và phân công từng Reviewer chịu trách nhiệm rà soát theo vai trò chuyên môn riêng (ví dụ: BA rà soát logic nghiệp vụ, Dev rà soát tính khả thi kỹ thuật, Tester rà soát khả năng kiểm thử được) để tránh bỏ sót lỗi.
- **Xây dựng văn hóa làm việc mang tính xây dựng, khách quan và tách bạch vai trò điều phối:** Nhấn mạnh nguyên tắc *"đánh giá sản phẩm công việc chứ không phê phán cá nhân tác giả"*, có người điều phối giữ nhịp cuộc họp tập trung vào việc phát hiện và ghi nhận khiếm khuyết thay vì sa đà tranh cãi giải pháp sửa lỗi tại chỗ.

### White-box Testing, Black-box Testing và Grey-box Testing

#### Phân biệt Black-box, White-box và Grey-box qua cách tiếp cận kiểm thử

Trong một dự án phát triển hệ thống **Quản lý đơn hàng và xuất hóa đơn điện tử**, ba thành viên cùng kiểm thử tính năng **"Tính chiết khấu theo tổng giá trị đơn hàng và số lượng sản phẩm"** theo ba cách khác nhau:

- **Cách tiếp cận 1:** Bạn chỉ đọc tài liệu đặc tả nghiệp vụ (SRS) và thao tác trực tiếp trên màn hình tạo đơn hàng của ứng dụng web. Bạn nhập các mức tổng tiền và số lượng khác nhau (ví dụ: đơn dưới `500.000 VNĐ`, đúng `500.000 VNĐ`, trên `500.000 VNĐ`, số lượng `0`, `1`, `10`) và đối chiếu kết quả hiển thị trên giao diện với bảng quy tắc chiết khấu trong tài liệu mà không mở mã nguồn hay cơ sở dữ liệu.
- **Cách tiếp cận 2:** Lập trình viên mở trực tiếp hàm `calculateDiscount(orderAmount, itemCount)` trong mã nguồn, phân tích từng câu lệnh `if - else`, các toán tử logic `&&` / `||` và các nhánh rẽ bên trong hàm, sau đó viết bộ Unit Test sao cho mọi câu lệnh và mọi nhánh điều kiện (`True` và `False` của từng nhánh) đều được chạy qua ít nhất một lần.
- **Cách tiếp cận 3:** Bạn thiết kế kịch bản kiểm thử cho luồng tạo đơn hàng và xuất hóa đơn dựa trên đặc tả nghiệp vụ (góc nhìn Black-box), nhưng đồng thời có nắm rõ kiến trúc hệ thống gồm hàng đợi xử lý bất đồng bộ (`Message Queue`) và cấu trúc bảng `invoices` trong cơ sở dữ liệu. Sau khi bấm tạo đơn trên giao diện, bạn truy vấn trực tiếp bảng dữ liệu và xem log xử lý hàng đợi để kiểm tra xem trạng thái hóa đơn nháp/chính thức và mã số thuế được ghi nhận đúng hay chưa, cũng như chủ động tạo dữ liệu khớp với cấu trúc bảng để kiểm tra các nhánh xử lý đặc biệt.

Yêu cầu:

1. Xác định **Cách tiếp cận 1**, **Cách tiếp cận 2** và **Cách tiếp cận 3** tương ứng với **Black-box Testing**, **White-box Testing** hay **Grey-box Testing**.
2. Giải thích rõ điểm khác biệt cốt lõi về **nguồn thông tin đầu vào (thông tin nội bộ vs. đặc tả bên ngoài)** và **cách kiểm chứng kết quả** giữa ba cách tiếp cận trên.

---

::: info INFO
Trong kiểm thử động (**Dynamic Testing** — thực thi chương trình để đánh giá hành vi và chất lượng), các kỹ thuật và cách tiếp cận kiểm thử thường được phân loại theo mức độ hiểu biết hoặc tiếp cận của người kiểm thử đối với cấu trúc bên trong của đối tượng kiểm thử (**Test Object**):

1. **Black-box Testing (Kiểm thử hộp đen):**

- **Bản chất:** Dựa trên đặc tả bên ngoài của hệ thống (tài liệu yêu cầu SRS, User Stories, quy tắc nghiệp vụ, giao diện/đầu vào - đầu ra) mà **không cần biết hoặc không phụ thuộc vào cấu trúc mã nguồn bên trong**.
- **Trọng tâm:** Đánh giá xem hệ thống có đáp ứng đúng các yêu cầu chức năng và phi chức năng theo đặc tả hay không (tập trung vào đầu vào, đầu ra, điều kiện biên, phân vùng tương đương, bảng quyết định, chuyển đổi trạng thái).

2. **White-box Testing (Kiểm thử hộp trắng/Glass-box/Structural Testing):**

- **Bản chất:** Dựa trên **cấu trúc nội tại, mã nguồn, luồng điều khiển (Control Flow) hoặc luồng dữ liệu (Data Flow)** của phần mềm.
- **Trọng tâm:** Đo lường và nâng cao độ bao phủ cấu trúc (**Structural Coverage** — như độ bao phủ câu lệnh Statement Coverage, độ bao phủ nhánh/quyết định Decision/Branch Coverage, đường đi độc lập), kiểm tra các nhánh rẽ ẩn, điều kiện logic phức tạp hoặc các đoạn mã khó kích hoạt qua giao diện thông thường.

3. **Grey-box Testing (Kiểm thử hộp xám):**

- **Bản chất:** Kết hợp giữa **Black-box Testing** và **White-box Testing**. Người kiểm thử không nhất thiết đọc toàn bộ mã nguồn như lập trình viên, nhưng **có kiến thức một phần về cấu trúc bên trong, kiến trúc hệ thống, cơ sở dữ liệu, API hoặc luồng xử lý** để thiết kế các kịch bản kiểm thử hộp đen thông minh, chính xác và có độ bao phủ rủi ro cao hơn.
- **Ví dụ điển hình:** Kiểm thử API hoặc luồng thanh toán có truy vấn kiểm tra bảng dữ liệu trong cơ sở dữ liệu, đọc nhật ký hệ thống (Logs) hoặc nắm rõ cấu trúc trạng thái/hàng đợi xử lý để tạo dữ liệu kiểm thử trúng vào các nhánh xử lý quan trọng.

*Lưu ý: **Static Testing** là kiểm thử không chạy mã nguồn — như Review tài liệu hoặc phân tích tĩnh — trong khi **Black-box**, **White-box** và **Grey-box** đều là các cách tiếp cận áp dụng trong **Dynamic Testing** khi thực thi chương trình.*
:::

1. Việc phân loại này dựa vào mức độ sử dụng thông tin về cấu trúc bên trong của đối tượng kiểm thử trong quá trình kiểm thử động (**Dynamic Testing**):

* **Cách tiếp cận 1** (Chỉ đọc tài liệu đặc tả nghiệp vụ SRS, thao tác trên màn hình tạo đơn hàng và đối chiếu kết quả hiển thị trên giao diện mà không mở mã nguồn hay cơ sở dữ liệu): Thuộc **Black-box Testing (Kiểm thử hộp đen)**.
* **Cách tiếp cận 2** (Mở trực tiếp hàm `calculateDiscount(orderAmount, itemCount)` trong mã nguồn, phân tích từng câu lệnh `if - else`, toán tử logic `&&` / `||` và viết Unit Test để bao phủ câu lệnh và nhánh điều kiện): Thuộc **White-box Testing (Kiểm thử hộp trắng / Structural Testing)**.
* **Cách tiếp cận 3** (Thiết kế kịch bản dựa trên đặc tả nghiệp vụ nhưng có nắm rõ kiến trúc hàng đợi bất đồng bộ `Message Queue`, cấu trúc bảng `invoices` trong cơ sở dữ liệu và truy vấn bảng/xem log để kiểm chứng trạng thái hóa đơn và tạo dữ liệu khớp cấu trúc): Thuộc **Grey-box Testing (Kiểm thử hộp xám)**.

2. Điểm khác biệt cốt lõi về nguồn thông tin đầu vào và cách kiểm chứng kết quả

| Tiêu chí so sánh | Black-box Testing (Hộp đen) | White-box Testing (Hộp trắng) | Grey-box Testing (Hộp xám) |
| --- | --- | --- | --- |
| **Nguồn thông tin đầu vào** | Dựa trên **đặc tả bên ngoài** của hệ thống (tài liệu yêu cầu SRS, quy tắc nghiệp vụ, giao diện/đầu vào - đầu ra); không dựa vào mã nguồn bên trong. | Dựa trên **cấu trúc bên trong** (mã nguồn, luồng điều khiển, luồng dữ liệu, điều kiện rẽ nhánh của chương trình). | Kết hợp **đặc tả bên ngoài** (yêu cầu nghiệp vụ, luồng người dùng/API) với **hiểu biết một phần về cấu trúc nội tại** (lược đồ CSDL, kiến trúc dịch vụ/hàng đợi, trạng thái dữ liệu, log). |
| **Cách kiểm chứng kết quả** | Đối chiếu **đầu ra quan sát được ở tầng giao diện/đặc tả** (ví dụ: số tiền chiết khấu hiển thị trên màn hình) với kết quả kỳ vọng theo tài liệu yêu cầu. | Đo lường **độ bao phủ cấu trúc** (Statement Coverage, Decision/Branch Coverage...) và đối chiếu giá trị trả về của hàm/đơn vị mã nguồn. | Kiểm chứng cả hành vi đầu ra lẫn **trạng thái nội tại/dữ liệu lưu trữ** (như bản ghi trong bảng `invoices`, trạng thái xử lý trên `Message Queue` hoặc nhật ký hệ thống). |

#### Phân tích tình huống mã nguồn có nhánh điều kiện ẩn (White-box vs. Black-box)

Một hệ thống **Tính phí giao hàng nội thành** có đoạn mã xử lý logic như sau:

```text
Nếu (khoảng cách <= 5 km):
    phí_ship = 15000
Ngược lại nếu (khoảng cách <= 10 km):
    phí_ship = 25000
Ngược lại:
    phí_ship = 40000

Nếu (trời mưa lớn VÀ đơn hàng < 200000):
    phí_ship = phí_ship + 10000

```

Giả sử trong tài liệu đặc tả nghiệp vụ ban đầu, phần phụ thu trời mưa chỉ ghi chung chung là *"Có thể phụ thu khi thời tiết xấu"*, nhưng trong mã nguồn đã cài đặt cụ thể điều kiện `trời mưa lớn VÀ đơn hàng < 200000`. Một kiểm thử viên chỉ kiểm thử hộp đen theo các mốc khoảng cách (`3 km`, `7 km`, `12 km`) với trạng thái "trời không mưa" thì không bao giờ kích hoạt được nhánh cộng thêm `10.000 VNĐ` phí mưa lớn.

Yêu cầu:

1. Dựa trên đoạn logic trên, nếu áp dụng tiếp cận **White-box Testing** ở mức độ **bao phủ nhánh/quyết định (Branch/Decision Coverage)**, bạn cần thiết kế tối thiểu những trường hợp kiểm thử nào để đảm bảo các nhánh chính và nhánh phụ thu mưa đều được kích hoạt?
2. Tại sao việc kết hợp tư duy **White-box/Grey-box** (hiểu cấu trúc điều kiện/luồng xử lý) với **Black-box** lại giúp giảm rủi ro bỏ sót các nhánh logic phức tạp so với chỉ kiểm thử hộp đen thuần túy?

---

1. Các trường hợp kiểm thử tối thiểu theo tiếp cận White-box (Branch/Decision Coverage)

Để đạt **bao phủ nhánh/quyết định (Branch/Decision Coverage)** cho đoạn logic tính phí giao hàng trên, mỗi điều kiện quyết định (`if` / `else if` / `else` và điều kiện phụ thu mưa) cần được kích hoạt cả hai kết quả **Đúng (`True`)** và **Sai (`False`)** (tức là mọi nhánh thực thi đều đi qua ít nhất một lần):

1. **Nhánh khoảng cách `<= 5 km` (`True`) và KHÔNG kích hoạt nhánh phụ thu mưa (`False`):** Ví dụ `khoảng cách = 3 km`, `trời mưa lớn = Không` (hoặc `Có` nhưng `đơn hàng = 250.000 VNĐ`, tức không nhỏ hơn `200.000 VNĐ`). Kết quả: `phí_ship = 15.000 VNĐ`.
2. **Nhánh khoảng cách `<= 5 km` (`True`) và CÓ kích hoạt nhánh phụ thu mưa (`True`):** Ví dụ `khoảng cách = 4 km`, `trời mưa lớn = Có`, `đơn hàng = 150.000 VNĐ` (nhỏ hơn `200.000 VNĐ`). Kết quả: `phí_ship = 15.000 + 10.000 = 25.000 VNĐ`.
3. **Nhánh `Ngược lại nếu (khoảng cách <= 10 km)` (`True`, sau khi nhánh `<= 5 km` là `False`) và KHÔNG phụ thu mưa (`False`):** Ví dụ `khoảng cách = 7 km`, `trời mưa lớn = Không`. Kết quả: `phí_ship = 25.000 VNĐ`.
4. **Nhánh `Ngược lại nếu (khoảng cách <= 10 km)` (`True`) và CÓ phụ thu mưa (`True`):** Ví dụ `khoảng cách = 8 km`, `trời mưa lớn = Có`, `đơn hàng = 120.000 VNĐ`. Kết quả: `phí_ship = 25.000 + 10.000 = 35.000 VNĐ`.
5. **Nhánh `Ngược lại` (`khoảng cách > 10 km`) và KHÔNG phụ thu mưa (`False`):** Ví dụ `khoảng cách = 12 km`, `trời mưa lớn = Không`. Kết quả: `phí_ship = 40.000 VNĐ`.
6. **Nhánh `Ngược lại` (`khoảng cách > 10 km`) và CÓ phụ thu mưa (`True`):** Ví dụ `khoảng cách = 15 km`, `trời mưa lớn = Có`, `đơn hàng = 180.000 VNĐ`. Kết quả: `phí_ship = 40.000 + 10.000 = 50.000 VNĐ`.

*(Lưu ý: Nếu yêu cầu mức độ bao phủ điều kiện phức tạp hơn như Condition/MC/DC cho biểu thức `trời mưa lớn VÀ đơn hàng < 200.000`, cần bổ sung thêm các trường hợp tách riêng từng vế điều kiện `True`/`False`).*

2. Lý do kết hợp White-box/Grey-box với Black-box giảm rủi ro bỏ sót nhánh logic

Khi chỉ kiểm thử **Black-box** dựa trên tài liệu đặc tả mơ hồ (*"Có thể phụ thu khi thời tiết xấu"*), kiểm thử viên không biết chính xác ngưỡng điều kiện (`trời mưa lớn` kết hợp `đơn hàng < 200.000`) và dễ bỏ qua việc tổ hợp trạng thái thời tiết với giá trị đơn hàng ở các mốc khoảng cách. Khi có tư duy **White-box** hoặc **Grey-box** (nắm được cấu trúc rẽ nhánh và điều kiện logic bên trong), người kiểm thử nhìn thấy rõ các nhánh điều kiện ẩn hoặc điều kiện ghép (`&&` / `||`) trong mã nguồn/luồng xử lý, từ đó thiết kế bộ dữ liệu **Black-box** có chủ đích để kích hoạt đủ các nhánh đó và phát hiện sớm lỗi logic hoặc sự sai lệch giữa mã nguồn và tài liệu đặc tả.

#### Vận dụng Grey-box Testing trong kiểm thử tích hợp API và cơ sở dữ liệu

Bạn đang kiểm thử tính năng **"Nạp tiền vào ví điện tử qua cổng thanh toán"** gồm các bước: ứng dụng gửi yêu cầu nạp tiền tới máy chủ API (`POST /api/v1/wallet/topup`), máy chủ gọi cổng thanh toán, nhận kết quả và cập nhật số dư ví của người dùng trong cơ sở dữ liệu.

* Khi kiểm thử thuần túy từ giao diện ứng dụng, bạn thấy đôi khi sau khi nạp tiền thành công, số dư trên màn hình chính chưa đổi ngay nếu người dùng chưa kéo làm mới màn hình, hoặc hệ thống ghi nhận giao dịch thành công nhưng số dư ví bị cộng thiếu do lỗi làm tròn ở bước lưu cơ sở dữ liệu.
* Nhờ có kiến thức **Grey-box**, bạn biết tên bảng lưu giao dịch (`wallet_transactions`), bảng lưu số dư (`wallets`) và các trạng thái giao dịch (`PENDING`, `SUCCESS`, `FAILED`).

Yêu cầu:

1. Hãy đề xuất **3 kịch bản kiểm thử theo hướng Grey-box Testing** cho luồng nạp tiền này (kết hợp thao tác/yêu cầu nghiệp vụ với việc kiểm tra trạng thái dữ liệu ở tầng cơ sở dữ liệu hoặc luồng xử lý trung gian).
2. Nêu rõ lợi ích thực tế của cách làm **Grey-box** trong tình huống này so với việc chỉ quan sát mỗi giao diện người dùng (UI).

---

1. Ba kịch bản kiểm thử theo hướng Grey-box Testing cho luồng nạp tiền ví điện tử

**Kiểm tra tính chính xác của số dư và lịch sử giao dịch trong cơ sở dữ liệu sau khi nạp tiền (tránh nhầm lẫn do giao diện chưa làm mới):**

* *Thao tác và cách kiểm chứng Grey-box:* Thực hiện nạp `100.000 VNĐ` qua luồng `POST /api/v1/wallet/topup` với cổng thanh toán trả về thành công; sau đó truy vấn trực tiếp bảng `wallet_transactions` (kiểm tra bản ghi giao dịch mới có trạng thái `SUCCESS` và số tiền đúng `100.000 VNĐ` không) và bảng `wallets` (kiểm tra số dư trong CSDL đã tăng chính xác `100.000 VNĐ` chưa, kể cả khi màn hình UI chưa kịp cập nhật).

**Kiểm tra tính nhất quán trạng thái khi giao dịch gặp lỗi hoặc đang chờ xử lý (`PENDING` / `FAILED`):**

* *Thao tác và cách kiểm chứng Grey-box:* Giả lập tình huống cổng thanh toán trả về lỗi hoặc phản hồi chậm khi nạp tiền; sau đó kiểm tra trạng thái bản ghi trong bảng `wallet_transactions` (xác nhận lưu đúng `FAILED` hoặc `PENDING` theo quy tắc chứ không lưu nhầm `SUCCESS`) và đối chiếu số dư trong bảng `wallets` để đảm bảo không cộng tiền sai khi giao dịch thất bại.

**Kiểm tra lỗi làm tròn số/độ chính xác thập phân khi nạp các mệnh giá lẻ hoặc quy đổi:**

* *Thao tác và cách kiểm chứng Grey-box:* Thực hiện giao dịch nạp tiền có số tiền lẻ hoặc phí/chiết khấu tạo ra số thập phân; sau đó kiểm tra giá trị lưu thực tế trong cột số dư của bảng `wallets` trong cơ sở dữ liệu để phát hiện lỗi cắt cụt/làm tròn sai kiểu dữ liệu lưu trữ mà mắt thường trên giao diện có thể khó nhận ra ngay.

2. Lợi ích thực tế của Grey-box so với việc chỉ quan sát giao diện người dùng (UI)

- **Phân biệt đúng bản chất lỗi hiển thị (UI) và lỗi dữ liệu/nghiệp vụ (Backend/DB):** Nếu số dư trên màn hình chưa đổi vì UI chưa làm mới nhưng dữ liệu trong bảng `wallets` đã đúng, cách làm Grey-box giúp khoanh vùng ngay lỗi nằm ở tầng giao diện chứ không phải lỗi cộng tiền sai trong cơ sở dữ liệu; ngược lại, nếu UI hiển thị đúng do cache tạm nhưng trong `wallets` bị cộng sai thì phát hiện kịp thời nguy cơ sai lệch dữ liệu tài chính.
- **Thiết kế dữ liệu kiểm thử sát cấu trúc hệ thống hơn:** Nắm được cấu trúc bảng và trạng thái nội bộ giúp kiểm thử viên tạo các tình huống kiểm thử biên và ngoại lệ chính xác, rút ngắn thời gian điều tra khi xảy ra sự cố.

#### Lựa chọn phương pháp tiếp cận phù hợp theo vai trò và mục tiêu kiểm thử

Trong một dự án phần mềm, có 4 tình huống kiểm thử dưới đây:

- Lập trình viên viết các bài kiểm thử tự động ở cấp độ hàm/lớp để đạt độ bao phủ câu lệnh (Statement Coverage) và nhánh (Decision Coverage) cao nhất trước khi bàn giao mã nguồn.
- Đội ngũ kiểm thử đối chiếu toàn bộ màn hình chức năng, quy tắc nghiệp vụ và điều kiện biên của hệ thống đặt lịch hẹn với tài liệu yêu cầu của khách hàng — những người kiểm thử này không đọc mã nguồn hệ thống.
- Kỹ sư kiểm thử API/hệ thống sử dụng kiến thức về lược đồ cơ sở dữ liệu (Database Schema), cấu trúc mã lỗi API và luồng xử lý bất đồng bộ để thiết kế các ca kiểm thử dữ liệu và kiểm chứng kết quả lưu trữ sau khi gọi API.
- Một nhóm rà soát thủ công tài liệu đặc tả yêu cầu (SRS) và sơ đồ thiết kế kiến trúc trên giấy trước khi bắt đầu lập trình để tìm điểm mâu thuẫn.

Yêu cầu:

1. Hãy phân loại từng tình huống trên (`1`, `2`, `3`, `4`) vào đúng nhóm tương ứng (**White-box Testing**, **Black-box Testing**, **Grey-box Testing**, hoặc **Static Testing — không phải Dynamic Testing hộp đen/trắng/xám**).
2. Tóm tắt ngắn gọn một câu nhận diện nhanh cho từng khái niệm (**Black-box**, **White-box**, **Grey-box**) để bạn dễ áp dụng khi ôn tập hoặc phỏng vấn.

---

1. Phân loại 4 tình huống

- **Tình huống 1** (Lập trình viên viết kiểm thử tự động ở cấp độ hàm/lớp để đạt Statement Coverage và Decision Coverage trước khi bàn giao mã nguồn): Thuộc **White-box Testing** (thực hiện trong Dynamic Testing ở cấp độ Unit/Component Testing).
- **Tình huống 2** (Kiểm thử viên đối chiếu màn hình chức năng, quy tắc nghiệp vụ và điều kiện biên của hệ thống đặt lịch hẹn với tài liệu yêu cầu mà không đọc mã nguồn): Thuộc **Black-box Testing** (thực hiện trong Dynamic Testing).
- **Tình huống 3** (Kỹ sư kiểm thử API/hệ thống dùng kiến thức về Database Schema, mã lỗi API và luồng xử lý bất đồng bộ để thiết kế test và kiểm chứng kết quả lưu trữ sau khi gọi API): Thuộc **Grey-box Testing** (thực hiện trong Dynamic Testing).
- **Tình huống 4** (Nhóm rà soát thủ công tài liệu đặc tả yêu cầu SRS và sơ đồ thiết kế kiến trúc trên giấy trước khi lập trình): Thuộc **Static Testing — cụ thể là Review tài liệu** *(không phải Dynamic Testing hộp đen, hộp trắng hay hộp xám, vì không thực thi mã chương trình)*.

2. Một câu nhận diện nhanh cho từng khái niệm

- **Black-box Testing:** Kiểm thử dựa trên **đặc tả đầu vào - đầu ra và yêu cầu bên ngoài** mà không cần nhìn vào cấu trúc mã nguồn bên trong.
- **White-box Testing:** Kiểm thử dựa trên **cấu trúc mã nguồn, luồng điều khiển và nhánh rẽ bên trong** để đo và nâng cao độ bao phủ cấu trúc.
- **Grey-box Testing:** Kiểm thử kết hợp **góc nhìn đặc tả/nghiệp vụ bên ngoài với hiểu biết một phần về cấu trúc nội tại (CSDL, API, kiến trúc, log)** để thiết kế và kiểm chứng test hiệu quả hơn.

# Test Design Techniques

## Requirement Analysis

### Cách đọc hiểu tài liệu SRS (Software Requirement Specification), User Story và Acceptance Criteria

#### Rà soát tài liệu SRS để phát hiện điểm mơ hồ, mâu thuẫn và thiếu sót (Testability Review)

Bạn nhận được một đoạn trích từ tài liệu **SRS** của tính năng **"Đổi điểm tích lũy thành phiếu giảm giá (Voucher)"** trên ứng dụng bán lẻ như sau:

- **REQ-01:** Khách hàng thành viên có thể dùng điểm tích lũy để đổi lấy Voucher giảm giá trên ứng dụng một cách nhanh chóng và tiện lợi.
- **REQ-02:** Tỷ lệ quy đổi chuẩn là `1.000 điểm = 10.000 VNĐ`. Mỗi lần đổi tối thiểu `5.000 điểm` và tối đa `50.000 điểm`.
- **REQ-03:** Voucher sau khi đổi có thời hạn sử dụng trong `30 ngày` và chỉ áp dụng cho đơn hàng có giá trị lớn hơn mệnh giá Voucher.
- **REQ-04:** Khách hàng hạng VIP được ưu đãi đổi tối đa `100.000 điểm` mỗi lần và điểm đã đổi không bao giờ bị hoàn lại trong mọi trường hợp.
- **REQ-05:** Nếu đơn hàng sử dụng Voucher bị hủy do lỗi hệ thống của cửa hàng, toàn bộ điểm dùng để đổi Voucher đó sẽ được hoàn trả lại vào tài khoản của khách hàng trong vòng `24 giờ`.

Yêu cầu:

1. Với tư duy của một Kiểm thử viên trong giai đoạn **Requirement Analysis**, hãy chỉ ra **ít nhất 4 điểm bất thường** (bao gồm điểm mơ hồ/không đo lường được, điểm mâu thuẫn giữa các yêu cầu và các tình huống biên/ngoại lệ bị bỏ sót) trong đoạn trích SRS trên.
2. Hãy viết **4 câu hỏi làm rõ (Clarification Questions)** cụ thể, súc tích và mang tính xây dựng để gửi cho Chuyên viên phân tích nghiệp vụ (BA) trước khi bạn bắt tay vào thiết kế Test Cases.

---

::: info INFO
Trong giai đoạn **Requirement Analysis (Phân tích yêu cầu)**, nhiệm vụ của kiểm thử viên không chỉ là đọc thuộc lòng tài liệu mà phải **đánh giá tính kiểm thử được (Testability)**, phát hiện sớm các khiếm khuyết trên văn bản (điểm mơ hồ, mâu thuẫn, thiếu sót) và trích xuất các **Điều kiện kiểm thử (Test Conditions)** chính xác.

1. **Tài liệu SRS (Software Requirement Specification — Đặc tả yêu cầu phần mềm):**

- Thường dùng trong các dự án theo mô hình truyền thống hoặc hệ thống nghiệp vụ phức tạp; mô tả chi tiết các **yêu cầu chức năng (Functional Requirements)**, **yêu cầu phi chức năng (Non-functional Requirements)**, luồng dữ liệu, quy tắc nghiệp vụ (**Business Rules**), giao diện và ràng buộc hệ thống.
- **Cách đọc hiểu hiệu quả cho Tester:** Tách bạch từng yêu cầu theo cấu trúc **Đầu vào (Inputs) $\rightarrow$ Điều kiện/Quy tắc xử lý (Business Logic/Rules) $\rightarrow$ Đầu ra (Outputs) $\rightarrow$ Ngoại lệ & Xử lý lỗi (Exceptions)**. Đồng thời kiểm tra 5 tiêu chí chất lượng yêu cầu: *Rõ ràng (Unambiguous), Đầy đủ (Complete), Nhất quán (Consistent), Có thể kiểm chứng được (Verifiable/Testable) và Khả thi (Feasible)*.

2. **User Story (Câu chuyện người dùng — Phổ biến trong Agile/Scrum):**

- Mô tả ngắn gọn giá trị nghiệp vụ dưới góc nhìn người dùng theo cấu trúc chuẩn:
> **As a** `[Vai trò người dùng — Who]`, **I want to** `[Hành động / Chức năng — What]`, **so that** `[Mục tiêu / Giá trị mang lại — Why]`.
- Một User Story tốt thường được đánh giá theo bộ tiêu chí **INVEST** (*Independent — Độc lập, Negotiable — Có thể thương lượng, Valuable — Có giá trị, Estimable — Có thể ước lượng, Small — Đủ nhỏ, Testable — Có thể kiểm thử được*).

3. **Acceptance Criteria (AC — Tiêu chí chấp nhận):**

- Là tập hợp các điều kiện cụ thể mà phần mềm phải thỏa mãn để **Product Owner (PO)** hoặc khách hàng chấp nhận User Story đó là hoàn thành (**Done**). AC đóng vai trò là ranh giới phạm vi và là căn cứ trực tiếp để viết **Test Conditions** và **Test Cases**.
- Hai cách viết AC phổ biến nhất trong thực tế:
  - **Dạng gạch đầu dòng theo quy tắc (Rule-oriented/Checklist):** Liệt kê trực tiếp các điều kiện nghiệp vụ và hành vi mong đợi.
  - **Dạng kịch bản hành vi (Scenario-oriented — Gherkin):** Sử dụng cấu trúc **Given** *(Ngữ cảnh / Điều kiện tiên quyết)* $\rightarrow$ **When** *(Hành động kích hoạt)* $\rightarrow$ **Then** *(Kết quả kỳ vọng quan sát được)*.
:::

1. Các điểm bất thường trong đoạn trích SRS

Một tài liệu yêu cầu tốt phải rõ ràng, nhất quán, đầy đủ và có thể kiểm chứng được. Trong đoạn trích SRS trên có 5 điểm bất thường tiêu biểu:

- **Mơ hồ, không định lượng được (Unverifiable/Ambiguous) tại `REQ-01`:** Cụm từ *"một cách nhanh chóng và tiện lợi"* mang tính cảm tính, không có ngưỡng đo lường cụ thể (ví dụ: thời gian phản hồi tối đa bao nhiêu giây, số bước thao tác tối đa là bao nhiêu), khiến kiểm thử viên không có tiêu chí khách quan để kết luận Đạt hay Không đạt.
- **Mâu thuẫn trực tiếp giữa `REQ-04` và `REQ-05`:** Ở `REQ-04`, hệ thống quy định *"điểm đã đổi không bao giờ bị hoàn lại trong mọi trường hợp"*, nhưng ở `REQ-05` lại quy định *"Nếu đơn hàng sử dụng Voucher bị hủy do lỗi hệ thống của cửa hàng, toàn bộ điểm dùng để đổi Voucher đó sẽ được hoàn trả lại vào tài khoản của khách hàng trong vòng `24 giờ`"*. Hai quy định này đối nghịch nhau về mặt logic nghiệp vụ.
- **Thiếu quy tắc làm tròn/bội số điểm quy đổi tại `REQ-02`:** `REQ-02` nêu tỷ lệ `1.000 điểm = 10.000 VNĐ`, tối thiểu `5.000 điểm` và tối đa `50.000 điểm`, nhưng không nói rõ khách hàng có bắt buộc phải đổi theo bội số của `1.000 điểm` hay không (ví dụ: nhập `5.500 điểm` thì xử lý thế nào).
- **Thiếu điều kiện biên và xử lý hoàn tiền/mệnh giá tại `REQ-03`:** `REQ-03` quy định đơn hàng phải có giá trị *"lớn hơn mệnh giá Voucher"*, nhưng không nêu trường hợp bằng mệnh giá Voucher (`=`) và không quy định xử lý khi giá trị đơn hàng sau khi áp dụng Voucher nhỏ hơn mệnh giá Voucher (ví dụ: đơn hàng hủy một phần sản phẩm sau khi đặt, hoặc Voucher không được thối lại tiền thừa).
- **Thiếu các tình huống ngoại lệ/biên phổ biến:** Chưa nêu rõ cách xử lý khi số dư điểm của khách hàng nhỏ hơn `5.000 điểm`, khi Voucher hết hạn `30 ngày` hoặc đã sử dụng rồi bị hủy đơn do lỗi từ phía khách hàng, cũng như cách tính mốc `24 giờ` hoàn điểm (tính từ thời điểm ghi nhận lỗi hủy đơn hay từ thời điểm đơn bị hủy).

2. Bốn câu hỏi làm rõ (Clarification Questions) gửi BA

- **Về mâu thuẫn `REQ-04` và `REQ-05`:** Trường hợp đơn hàng áp dụng Voucher bị hủy do lỗi hệ thống của cửa hàng sẽ ưu tiên áp dụng quy tắc hoàn điểm trong `24 giờ` theo `REQ-05` hay áp dụng quy tắc không hoàn điểm theo `REQ-04`? Nếu hoàn điểm thì có áp dụng cho cả khách hàng hạng VIP không?
- **Về bội số điểm và bước nhảy tại `REQ-02`:** Người dùng có bắt buộc chỉ được nhập số điểm là bội số của `1.000 điểm` (từ `5.000` đến `50.000` điểm, hoặc `100.000` điểm với hạng VIP) hay được nhập số lẻ khác? Nếu nhập sai bội số thì hệ thống thông báo thế nào?
- **Về điều kiện giá trị đơn hàng tại `REQ-03`:** Cụm từ *"giá trị lớn hơn mệnh giá Voucher"* áp dụng cho tổng giá trị đơn hàng trước phí vận chuyển hay sau khi trừ khuyến mãi khác, và nếu đơn hàng có giá trị bằng đúng mệnh giá Voucher thì có được áp dụng không?
- **Về tiêu chí định lượng cho `REQ-01`:** Có ngưỡng thời gian phản hồi tối đa hoặc giới hạn số thao tác nào được quy định cho luồng đổi điểm lấy Voucher để làm cơ sở đánh giá yêu cầu này hay không?

#### Bóc tách User Story và Acceptance Criteria (dạng Given - When - Then) thành Test Conditions

Trong một dự án **Agile/Scrum** xây dựng nền tảng **Đặt lịch học gia sư trực tuyến**, bạn nhận được **User Story** và bộ **Acceptance Criteria (AC)** sau từ Product Owner:

**User Story US-14:**

> **As a** Học viên đã đăng ký tài khoản,
> **I want to** hủy lịch học đã đặt trước giờ học diễn ra,
> **so that** tôi có thể chủ động sắp xếp thời gian khi có việc bận đột xuất và được bảo toàn học phí theo quy định.

**Acceptance Criteria (AC):**

- **AC-01 (Hủy sớm trước `24 giờ`):**
  - **Given** học viên có một buổi học ở trạng thái "Đã xác nhận" và thời điểm hủy cách giờ bắt đầu học lớn hơn hoặc bằng `24 giờ`,
  - **When** học viên chọn "Hủy lịch học" và xác nhận lý do hủy,
  - **Then** hệ thống chuyển trạng thái buổi học sang "Đã hủy", hoàn `100%` số buổi học về gói học của học viên và gửi thông báo cho gia sư.

- **AC-02 (Hủy muộn trong vòng dưới `24 giờ` nhưng trên `2 giờ`):**
  - **Given** học viên có một buổi học ở trạng thái "Đã xác nhận" và thời gian còn lại trước giờ học nhỏ hơn `24 giờ` nhưng lớn hơn hoặc bằng `2 giờ`,
  - **When** học viên chọn "Hủy lịch học" và xác nhận lý do hủy,
  - **Then** hệ thống hiển thị cảnh báo phí hủy `50%` trước khi xác nhận; nếu học viên đồng ý, hệ thống chuyển trạng thái sang "Đã hủy", chỉ hoàn `50%` giá trị buổi học vào ví tín dụng nội bộ và gửi thông báo cho gia sư.

- **AC-03 (Sát giờ học dưới `2 giờ` hoặc buổi học đã bắt đầu):**
  - **Given** thời gian còn lại trước giờ bắt đầu học nhỏ hơn `2 giờ` (hoặc buổi học đang diễn ra/đã hoàn tất),
  - **When** học viên truy cập chi tiết buổi học,
  - **Then** nút "Hủy lịch học" bị vô hiệu hóa (hoặc ẩn đi) và hệ thống không cho phép hủy tự động trên ứng dụng.

Yêu cầu:

1. Hãy phân tích cấu trúc **Who — What — Why** của `US-14` và giải thích giá trị của phần **Why (so that...)** đối với người kiểm thử.
2. Từ 3 tiêu chí **Given - When - Then** trên, hãy trích xuất danh sách đầy đủ các **Điều kiện kiểm thử (Test Conditions)** (bao gồm các trạng thái buổi học, các mốc giá trị biên thời gian `24 giờ` và `2 giờ`, luồng xác nhận/từ chối cảnh báo và dữ liệu hoàn trả).
3. Chỉ ra **2 tình huống ngoại lệ/biên mở rộng** mà bộ AC trên chưa đề cập rõ nhưng Tester nên trao đổi thêm với PO trong buổi **Backlog Refinement/Sprint Planning**.

---

1. Phân tích cấu trúc Who — What — Why của `US-14` và giá trị của phần Why

- **Who (As a):** Học viên đã đăng ký tài khoản.
- **What (I want to):** Hủy lịch học đã đặt trước giờ học diễn ra.
- **Why (so that):** Chủ động sắp xếp thời gian khi có việc bận đột xuất và được bảo toàn học phí theo quy định.

Giá trị của phần `Why (so that...)` đối với người kiểm thử:** Phần `Why` giúp kiểm thử viên hiểu **mục đích kinh doanh và giá trị cốt lõi** đứng sau yêu cầu. Nhờ đó, Tester không chỉ kiểm tra đúng/sai bề mặt nút bấm mà còn đánh giá được xem hành vi hệ thống có thực sự bảo vệ quyền lợi hợp lý của học viên và tuân thủ đúng chính sách hoàn học phí/ví tín dụng hay không, từ đó phát hiện các lỗi đi ngược lại mục tiêu nghiệp vụ dù bề ngoài có vẻ hoạt động.

2. Danh sách các Điều kiện kiểm thử (Test Conditions) trích xuất từ `AC-01` đến `AC-03`

- **Trạng thái ban đầu của buổi học:** Buổi học đang ở trạng thái "Đã xác nhận" so với các trạng thái khác (đang diễn ra, đã hoàn tất, đã hủy trước đó).

- **Mốc thời gian hủy so với giờ bắt đầu học (bao gồm các giá trị biên):**
  - Hủy sớm: thời gian còn lại lớn hơn hoặc bằng `24 giờ` (cần kiểm tra cả giá trị biên đúng `24 giờ`, lớn hơn `24 giờ`).
  - Hủy muộn hợp lệ cho phép hủy có phí: thời gian còn lại nhỏ hơn `24 giờ` nhưng lớn hơn hoặc bằng `2 giờ` (cần kiểm tra giá trị biên ngay dưới `24 giờ`, giá trị biên đúng `2 giờ`, và khoảng giữa như `10 giờ`).
  - Quá sát giờ hoặc đã học: thời gian còn lại nhỏ hơn `2 giờ` (ví dụ `1 giờ 59 phút`, `30 phút`), buổi học đang diễn ra hoặc đã kết thúc.

- **Quy trình xác nhận hủy và xử lý cảnh báo phí hủy `50%`:**
  - Hiển thị cảnh báo mất `50%` giá trị buổi học trước khi chốt hủy ở khung dưới `24 giờ` đến `2 giờ`.
  - Học viên đồng ý xác nhận hủy vs. học viên bấm quay lại/không đồng ý hủy (đơn phải giữ nguyên trạng thái "Đã xác nhận").

4. **Cập nhật trạng thái, hoàn trả quyền lợi và thông báo:**

- Chuyển trạng thái buổi học thành "Đã hủy".
- Hủy sớm ($\ge 24\text{h}$): hoàn `100%` số buổi học về gói học.
- Hủy muộn ($2\text{h} \le \Delta t < 24\text{h}$): hoàn `50%` giá trị buổi học vào ví tín dụng nội bộ (không cộng trả nhầm thành số buổi học trong gói).
- Gửi thông báo cho gia sư ở các trường hợp hủy thành công theo quy định.
- Sát giờ ($< 2\text{h}$) hoặc đã diễn ra/hoàn tất: vô hiệu hóa hoặc ẩn nút "Hủy lịch học", chặn hủy tự động trên ứng dụng.

3. Hai tình huống ngoại lệ/biên mở rộng nên trao đổi thêm với PO

- **Trường hợp hủy khi đồng hồ đếm ngược tiến sát mốc `24 giờ` hoặc `2 giờ` trong lúc học viên đang mở màn hình xác nhận:** Ví dụ học viên mở hộp thoại xác nhận lúc còn `24 giờ 01 phút` nhưng bấm xác nhận sau `2 phút` (lúc chỉ còn `23 giờ 59 phút`) — hệ thống sẽ tính theo thời điểm bấm nút xác nhận cuối cùng hay thời điểm mở màn hình?
- **Cách tính giá trị hoàn `50%` vào ví tín dụng nội bộ khi buổi học thuộc gói ưu đãi/combo:** Ví dụ gói học mua theo combo giảm giá hoặc có áp dụng mã khuyến mãi thì `50%` giá trị buổi học được tính trên đơn giá gốc của buổi học, đơn giá thực trả chia bình quân theo gói, hay giá trị quy đổi quy định riêng?

#### Chuyển hóa đoạn mô tả nghiệp vụ thô thành User Story và Acceptance Criteria chuẩn

Trong một buổi trao đổi nhanh, khách hàng (chủ chuỗi phòng tập Gym & Yoga) mô tả yêu cầu mới như sau:

> *"Tôi muốn hội viên khi đi tập có thể tự đặt trước chỗ cho các lớp Yoga nhóm trên app điện thoại để khỏi bị hết thảm tập. Mỗi lớp chỉ nhận tối đa `20` người. Hội viên chỉ đặt được các lớp diễn ra trong vòng `7` ngày tới và mỗi hội viên không được đặt trùng 2 lớp cùng khung giờ. Nếu lớp đã đủ `20` người thì họ có thể bấm vào danh sách chờ (Waitlist), khi có người hủy thì hệ thống tự đẩy người đầu tiên trong danh sách chờ vào lớp chính thức."*

Yêu cầu:

1. Hãy viết lại yêu cầu trên thành một **User Story** chuẩn theo mẫu **As a... I want to... so that...**.
2. Viết bộ **Acceptance Criteria (AC)** hoàn chỉnh gồm **ít nhất 4 tiêu chí** (kết hợp dạng quy tắc rõ ràng hoặc dạng **Given - When - Then**) bao phủ: đặt chỗ thành công, giới hạn `20` học viên và danh sách chờ (Waitlist), giới hạn khung `7` ngày và quy tắc chống đặt trùng khung giờ.

---

1. Viết lại thành User Story chuẩn

> **As a** Hội viên phòng tập Gym & Yoga,
> **I want to** tự đặt chỗ trước cho các lớp Yoga nhóm trên ứng dụng điện thoại (hoặc vào danh sách chờ khi lớp đã đủ chỗ),
> **so that** tôi chủ động giữ được thảm tập cho khung giờ mong muốn trong vòng `7` ngày tới mà không bị trùng lịch hay mất công khi lớp đã kín chỗ.

2. Bộ Acceptance Criteria (AC) hoàn chỉnh

**AC-01 (Đặt chỗ thành công khi lớp còn chỗ trống và hợp lệ điều kiện):**
- **Given** hội viên đăng nhập trên ứng dụng, chọn lớp Yoga nhóm diễn ra trong vòng `7` ngày tới (từ thời điểm hiện tại đến hết ngày thứ `7`), lớp hiện có dưới `20` hội viên đã đặt chỗ và hội viên chưa có lịch đặt nào trùng khung giờ với lớp này,
- **When** hội viên xác nhận đặt chỗ,
- **Then** hệ thống ghi nhận đặt chỗ thành công, tăng số lượng người đã đặt của lớp thêm `1` và hiển thị lớp trong danh sách lịch tập đã đặt của hội viên.

**AC-02 (Giới hạn tối đa `20` người và tham gia danh sách chờ — Waitlist):**
- **Given** lớp Yoga nhóm đã đạt đủ `20/20` hội viên đặt chỗ (và hội viên không vi phạm giới hạn `7` ngày hay trùng khung giờ),
- **When** hội viên truy cập lớp và chọn tham gia danh sách chờ (**Waitlist**),
- **Then** hệ thống đưa hội viên vào cuối danh sách chờ của lớp, hiển thị vị trí chờ hiện tại và thông báo rõ trạng thái đang chờ chỗ.

**AC-03 (Tự động chuyển người đầu danh sách chờ thành đặt chỗ chính thức khi có người hủy):**
- **Given** lớp Yoga nhóm đang đủ `20` chỗ và có ít nhất một hội viên đang nằm trong **Waitlist**,
- **When** một hội viên đã có chỗ chính thức hủy đặt chỗ của lớp đó,
- **Then** hệ thống tự động chuyển hội viên đứng đầu danh sách chờ sang trạng thái "Đã đặt chỗ chính thức", cập nhật danh sách chờ cho các hội viên còn lại và gửi thông báo xác nhận cho người được chuyển vào lớp.

**AC-04 (Chặn đặt lớp ngoài phạm vi `7` ngày hoặc trùng khung giờ):**
- **Given** hội viên chọn lớp Yoga nhóm diễn ra sau mốc `7` ngày tới (ví dụ ngày thứ `8`) hoặc lớp có khung giờ giao nhau/trùng với một lớp khác mà hội viên đã đặt chỗ,
- **When** hội viên thực hiện thao tác đặt chỗ,
- **Then** hệ thống từ chối đặt chỗ và hiển thị thông báo rõ ràng về lý do (chỉ được đặt trước trong vòng `7` ngày tới hoặc đã có lịch trùng khung giờ).

#### Thiết lập Ma trận truy vết yêu cầu (RTM — Requirements Traceability Matrix)

Trong giai đoạn phân tích và thiết kế kiểm thử cho tính năng **"Đăng nhập và quản lý phiên làm việc"**, bạn có 3 mã yêu cầu từ tài liệu SRS:

- `REQ-AUTH-01`: Đăng nhập hợp lệ bằng Email và Mật khẩu đúng.
- `REQ-AUTH-02`: Khóa tạm thời tài khoản `15 phút` sau `5` lần nhập sai mật khẩu liên tiếp.
- `REQ-AUTH-03`: Tự động đăng xuất phiên làm việc sau `30 phút` người dùng không có thao tác tương tác nào trên hệ thống.

Bạn đã thiết kế 5 kịch bản kiểm thử (`TC-01` đến `TC-05`):

- `TC-01`: Đăng nhập thành công với Email và Mật khẩu hợp lệ.
- `TC-02`: Đăng nhập thất bại khi nhập sai mật khẩu `1` lần (tài khoản chưa bị khóa).
- `TC-03`: Nhập sai mật khẩu đúng `5` lần liên tiếp $\rightarrow$ tài khoản bị khóa `15 phút`; thử đăng nhập lại ngay trong phút thứ `5` vẫn bị chặn.
- `TC-04`: Tài khoản bị khóa `15 phút`, chờ qua phút thứ `16` và nhập đúng mật khẩu $\rightarrow$ đăng nhập thành công.
- `TC-05`: Đăng nhập thành công bằng nút "Đăng nhập với Google".

Yêu cầu:

1. Hãy lập bảng **Ma trận truy vết yêu cầu (RTM)** ánh xạ giữa các mã yêu cầu (`REQ-AUTH-01`, `REQ-AUTH-02`, `REQ-AUTH-03`) và các kịch bản kiểm thử (`TC-01` đến `TC-05`).
2. Dựa vào bảng RTM vừa lập, hãy chỉ ra **2 vấn đề về độ bao phủ phạm vi kiểm thử** đang tồn tại (yêu cầu nào chưa có Test Case bao phủ và Test Case nào đang nằm ngoài phạm vi yêu cầu đã nêu).

---

1. Bảng Ma trận truy vết yêu cầu (RTM)

| Mã Yêu cầu (Requirement ID) | Mô tả yêu cầu tóm tắt | Test Cases ánh xạ tới (`TC-01` $\rightarrow$ `TC-05`) | Trạng thái bao phủ |
| --- | --- | --- | --- |
| `REQ-AUTH-01` | Đăng nhập hợp lệ bằng Email và Mật khẩu đúng | `TC-01` (và có liên quan bước đầu tới `TC-02`, `TC-03`, `TC-04`) | **Đã có bao phủ** |
| `REQ-AUTH-02` | Khóa tạm thời `15 phút` sau `5` lần nhập sai mật khẩu liên tiếp | `TC-02`, `TC-03`, `TC-04` | **Đã có bao phủ** |
| `REQ-AUTH-03` | Tự động đăng xuất sau `30 phút` không có thao tác tương tác | *(Không có Test Case nào)* | **Chưa được bao phủ (Gap)** |
| *(Ngoài danh sách REQ nêu trên)* | Đăng nhập bằng nút "Đăng nhập với Google" | `TC-05` | **Nằm ngoài phạm vi REQ đã cho** |

2. Hai vấn đề về độ bao phủ phạm vi kiểm thử từ bảng RTM

- **Yêu cầu `REQ-AUTH-03` chưa có Test Case nào bao phủ:** Tính năng tự động đăng xuất phiên làm việc sau `30 phút` không tương tác chưa có kịch bản kiểm thử nào kiểm tra (cả trường hợp chưa đủ `30 phút` vẫn giữ phiên lẫn trường hợp đủ/quá `30 phút` bị đăng xuất tự động), dẫn đến nguy cơ bỏ sót lỗi bảo mật/phiên làm việc khi phát hành. Cần bổ sung Test Case cho `REQ-AUTH-03`.
- **Kịch bản `TC-05` ("Đăng nhập với Google") đang nằm ngoài phạm vi yêu cầu đã nêu:** Không có mã yêu cầu nào trong nhóm `REQ-AUTH-01` đến `REQ-AUTH-03` đặc tả tính năng đăng nhập bằng Google. Cần kiểm tra lại với BA/PO xem đây là yêu cầu mới bị thiếu trong tài liệu SRS/RTM (cần bổ sung mã yêu cầu vào đặc tả trước khi kiểm thử) hay là tính năng nằm ngoài phạm vi đợt này (cần loại bỏ/hoãn khỏi phạm vi kiểm thử hiện tại để tránh kiểm thử lan man).

### Kỹ năng đặt câu hỏi làm rõ yêu cầu (Q&A) với Business Analyst (BA) và Product Owner (PO)

#### Chuyển hóa câu hỏi mơ hồ, thiếu căn cứ thành câu hỏi Q&A chuyên nghiệp

Khi rà soát đặc tả tính năng **"Đặt lịch hẹn khám bệnh tại phòng khám"** và User Story **"Thanh toán hóa đơn khám bằng thẻ bảo hiểm/chuyển khoản"**, một kiểm thử viên mới viết các câu hỏi sau để gửi trao đổi:

- *Câu hỏi thô 1:* "Lịch hẹn này xử lý thế nào?"
- *Câu hỏi thô 2:* "Nếu người dùng nhập sai thì hệ thống có báo lỗi không?"
- *Câu hỏi thô 3:* "Khi thanh toán bằng chuyển khoản ngân hàng mà khách chuyển dư hoặc thiếu tiền thì tính sao?"
- *Câu hỏi thô 4:* "Tại sao tài liệu chỗ này viết một kiểu, chỗ kia viết một kiểu?"

Yêu cầu:

1. Chỉ ra nhược điểm của từng câu hỏi thô trên khi gửi cho **BA** hoặc **PO** (tính chung chung, thiếu đối tượng/ngữ cảnh cụ thể, thiếu phương án hoặc mang tính chất phán đoán/chất vấn).
2. Viết lại cả **4 câu hỏi** theo phong cách chuyên nghiệp của một Kiểm thử viên: rõ ngữ cảnh/mã mục tham chiếu, nêu cụ thể tình huống hoặc điều kiện biên/ngoại lệ, và có kèm gợi ý phương án xử lý để BA/PO dễ chốt đáp án.

---

::: info INFO
Trong giai đoạn phân tích yêu cầu và tinh chỉnh backlog (**Backlog Refinement**), kiểm thử viên đóng vai trò như một **"gương soi logic và rủi ro"** cho tài liệu đặc tả hoặc User Story trước khi bước vào thiết kế kịch bản kiểm thử và lập trình.

1. **Nguyên tắc đặt câu hỏi hiệu quả với BA/PO:**

- **Cụ thể và có dẫn chiếu:** Chỉ rõ tên yêu cầu, mã User Story, mục tài liệu hoặc đoạn mô tả đang có điểm mơ hồ/mâu thuẫn/thiếu sót — không hỏi chung chung kiểu *"Tính năng này hoạt động sao?"* khi chưa đọc tài liệu.
- **Tập trung vào điều kiện biên, ngoại lệ và xử lý lỗi:** Tài liệu thường mô tả tốt luồng thành công cơ bản nhưng dễ bỏ sót giá trị biên (Boundary Values), thao tác hủy/quay lại giữa chừng, trùng lặp dữ liệu, đồng bộ trạng thái và thông báo lỗi.
- **Đề xuất phương án (Option-oriented) khi có thể:** Thay vì chỉ nêu câu hỏi trống, nên đưa ra các phương án logic có thể xảy ra (ví dụ: Phương án A vs. Phương án B) để BA/PO chốt quyết định nhanh, chính xác và giảm số vòng trao đổi qua lại.
- **Tách bạch giữa làm rõ nghiệp vụ và thay đổi phạm vi:** Phân biệt rõ câu hỏi nhằm làm rõ yêu cầu vốn mơ hồ với đề xuất bổ sung tính năng mới nằm ngoài phạm vi hiện tại.


2. **Phân biệt đối tượng trao đổi (BA vs. PO):**

- **Product Owner (PO):** Nắm giữ **giá trị kinh doanh, mức độ ưu tiên sản phẩm, mục tiêu người dùng và tiêu chí chấp nhận nghiệp vụ** (đặc biệt trong Agile/Scrum).
- **Business Analyst (BA):** Nắm giữ **chi tiết quy trình nghiệp vụ, luồng xử lý, quy tắc tính toán, phân quyền, trạng thái dữ liệu và tài liệu đặc tả yêu cầu**. *(Tùy cấu trúc dự án, hai vai trò này có thể tách biệt hoặc giao thoa).*
:::

1. Phân tích nhược điểm của từng câu hỏi thô

- **Câu hỏi thô 1 ("Lịch hẹn này xử lý thế nào?"):** Quá chung chung, thiếu ngữ cảnh, thiếu mã mục tham chiếu và thiếu hành động/trạng thái cụ thể. Người nhận không biết bạn đang hỏi về luồng tạo lịch, đổi lịch, hủy lịch, nhắc lịch hay xử lý trùng giờ của bác sĩ/phòng khám, dẫn đến câu trả lời lan man hoặc thiếu trọng tâm.
- **Câu hỏi thô 2 ("Nếu người dùng nhập sai thì hệ thống có báo lỗi không?"):** Thiếu cụ thể hóa trường dữ liệu nhập sai, loại lỗi nhập sai (để trống, sai định dạng, vượt quá giới hạn ký tự/ngày giờ...) và kỳ vọng về hành vi xử lý (chặn lưu, giữ nguyên dữ liệu đã nhập, hiển thị thông báo ở vị trí nào và nội dung ra sao).
- **Câu hỏi thô 3 ("Khi thanh toán bằng chuyển khoản ngân hàng mà khách chuyển dư hoặc thiếu tiền thì tính sao?"):** Dù đã chạm đúng tình huống ngoại lệ nghiệp vụ thú vị, câu hỏi vẫn hơi mở và chưa gợi ý các phương án xử lý cụ thể (như giữ trạng thái chờ đối soát/chờ thanh toán đủ, hoàn phần chênh lệch, ghi nhận công nợ hay tự động hủy đơn), khiến BA/PO mất thêm thời gian phác thảo hướng giải quyết.
- **Câu hỏi thô 4 ("Tại sao tài liệu chỗ này viết một kiểu, chỗ kia viết một kiểu?"):** Mang sắc thái chất vấn/phán đoán cảm tính hơn là trao đổi mang tính xây dựng, đồng thời không chỉ rõ mục/trang/điều khoản nào đang mâu thuẫn nhau để đối chiếu nhanh.

2. Viết lại 4 câu hỏi theo phong cách Q&A chuyên nghiệp của Kiểm thử viên

- **Chuyển hóa từ Câu hỏi thô 1 (Về luồng xử lý lịch hẹn):**

> *"Trong đặc tả Đặt lịch hẹn khám bệnh (mục xử lý khung giờ khám), khi 2 bệnh nhân cùng chọn xác nhận một khung giờ còn đúng `1` chỗ trống gần như cùng lúc, hệ thống sẽ xử lý thế nào: (A) Khóa giữ chỗ tạm thời trong vài phút cho người thao tác trước và báo hết chỗ cho người sau, hay (B) Cho phép cả hai cùng đặt và xử lý phân bổ/điều chỉnh sau?"*

- **Chuyển hóa từ Câu hỏi thô 2 (Về xử lý lỗi nhập liệu):**

> *"Ở màn hình Tạo lịch hẹn và Thanh toán (các trường bắt buộc như Ngày khám, Số điện thoại, Số tiền chuyển khoản), khi người dùng nhập sai định dạng hoặc để trống, hệ thống cần đáp ứng các quy tắc nào: (A) Chặn gửi biểu mẫu ngay tại trường lỗi, hiển thị thông báo lỗi rõ nguyên nhân và giữ nguyên các trường hợp lệ đã nhập, hay (B) Có yêu cầu riêng về hiển thị thông báo tổng hợp ở đầu trang / mã lỗi cụ thể cho từng trường không?"*

- **Chuyển hóa từ Câu hỏi thô 3 (Về chuyển khoản thừa/thiếu tiền):**

> *"Trong User Story Thanh toán hóa đơn bằng chuyển khoản, nếu số tiền thực nhận từ giao dịch chuyển khoản khác với số tiền trên hóa đơn, quy tắc xử lý dự kiến là gì: (A) Chuyển dư thì ghi nhận vào số dư/ví hoàn trả của khách và chuyển thiếu thì giữ trạng thái 'Thanh toán chưa đủ/Chờ bổ sung', hay (B) Tự động từ chối/hoàn giao dịch lệch số tiền và yêu cầu chuyển lại đúng số tiền?"*

- **Chuyển hóa từ Câu hỏi thô 4 (Về điểm mâu thuẫn trong tài liệu):**

> *"Khi rà soát tài liệu, mình thấy [Mục/Mã yêu cầu X] quy định [Nội dung A], trong khi [Mục/Mã yêu cầu Y] lại quy định [Nội dung B]. Để đảm bảo viết Test Case chính xác, nhờ BA xác nhận quy tắc nào đang là chuẩn áp dụng cuối cùng (hoặc có điều kiện phân tách theo từng loại giao dịch nào không) để cập nhật thống nhất tài liệu?"*

#### Khai thác các tình huống biên và ngoại lệ từ một đặc tả tính năng thực tế

Bạn đang phân tích đặc tả của tính năng **"Đăng ký gói hội viên tập gym/bơi lội và tạm dừng gói tập"** với nội dung tóm tắt như sau:

- Hội viên có thể mua gói `1` tháng, `3` tháng hoặc `6` tháng; gói có hiệu lực ngay khi thanh toán thành công (hoặc từ ngày kích hoạt do hội viên chọn trong vòng `14` ngày kể từ ngày mua).
- Trong thời gian còn hiệu lực, hội viên được phép yêu cầu **tạm dừng gói tập tối đa `2` lần**, mỗi lần tối thiểu `7` ngày và tối đa `30` ngày.
- Khi hết thời gian tạm dừng, gói tập tự động hoạt động trở lại và ngày hết hạn gói được cộng dồn thêm đúng số ngày đã tạm dừng.

Yêu cầu:

1. Hãy lập danh sách **5 câu hỏi Q&A** gửi **BA/PO** nhằm làm rõ các tình huống biên, quy tắc tính toán ngày tháng và luồng xử lý ngoại lệ chưa được nêu rõ trong đoạn đặc tả trên.
2. Với mỗi câu hỏi, ghi rõ **loại tình huống đang khai thác** (ví dụ: giá trị biên ngày/số lần, tính toán thời gian/cộng dồn, xử lý xung đột/hủy giữa chừng, thông báo/phân quyền...).

---

**Câu hỏi 1 — Giá trị biên ngày chọn kích hoạt và số ngày tạm dừng:**

> *"Với quy định chọn ngày kích hoạt trong vòng `14` ngày kể từ ngày mua và mỗi lần tạm dừng từ `7` đến `30` ngày: ngày mua được tính là ngày thứ `0` hay ngày thứ `1` khi đếm mốc `14` ngày, và các giá trị biên như chọn kích hoạt đúng ngày thứ `14`, tạm dừng đúng `7` ngày hoặc đúng `30` ngày có được tính trọn vẹn theo lịch dương không?"*

- **Loại tình huống đang khai thác:** Giá trị biên (Boundary Values) về số ngày chọn kích hoạt và khoảng thời gian tạm dừng.


**Câu hỏi 2 — Giới hạn số lần tạm dừng (`2` lần) và giá trị biên số lần:**

> *"Quy định cho phép tạm dừng tối đa `2` lần trong thời gian hiệu lực: nếu hội viên hủy yêu cầu tạm dừng khi yêu cầu đó chưa bắt đầu (hoặc yêu cầu tạm dừng bị từ chối/lỗi), lần đó có bị tính vào hạn mức `2` lần không? Ngoài ra, với lần tạm dừng thứ `2`, hội viên vẫn được chọn tối đa `30` ngày hay bị giới hạn bởi phần thời gian còn lại của gói tập?"*

- **Loại tình huống đang khai thác:** Giá trị biên số lần tạm dừng, vòng đời trạng thái yêu cầu và ràng buộc nghiệp vụ với thời hạn gói.

**Câu hỏi 3 — Tính toán cộng dồn ngày hết hạn khi có nhiều lần tạm dừng hoặc gia hạn:**

> *"Khi gói tập được tạm dừng và tự động hoạt động trở lại, ngày hết hạn mới được tính bằng cách cộng dồn số ngày tạm dừng thực tế vào ngày hết hạn hiện tại hay cộng vào ngày kết thúc trước đó? Nếu trong thời gian gói đang tạm dừng, hội viên mua thêm gói mới hoặc gia hạn thì ngày bắt đầu/hết hạn của các gói được tính thứ tự ra sao?"*

- **Loại tình huống đang khai thác:** Tính toán thời gian, cộng dồn ngày hết hạn và tương tác giữa các trạng thái gói tập.

**Câu hỏi 4 — Xử lý xung đột lịch/sử dụng dịch vụ trong giai đoạn tạm dừng hoặc yêu cầu trễ:**

> *"Nếu hội viên gửi yêu cầu tạm dừng áp dụng từ hôm nay nhưng hôm nay hội viên đã check-in vào tập (hoặc đã đặt lịch lớp học trong khoảng thời gian dự kiến tạm dừng), hệ thống sẽ xử lý thế nào: chặn yêu cầu tạm dừng, tự động hủy lịch tập đã đặt, hay chỉ cho phép tạm dừng tính từ ngày mai?"*

- **Loại tình huống đang khai thác:** Xử lý xung đột nghiệp vụ, đồng bộ trạng thái và điều kiện tiên quyết theo thời điểm.

**Câu hỏi 5 — Thông báo, phân quyền và thay đổi/hủy yêu cầu tạm dừng:**

> *"Khi gói tập tự động kích hoạt lại sau thời gian tạm dừng (hoặc sắp hết hạn tạm dừng trước `1 - 2` ngày), hệ thống có gửi thông báo nhắc nhở cho hội viên không? Đồng thời, hội viên có được tự hủy hoặc rút ngắn thời gian của một đợt tạm dừng đã được duyệt hay cần nhân viên quầy/quản trị viên can thiệp?"*

- **Loại tình huống đang khai thác:** Thông báo người dùng, phân quyền thao tác và thay đổi trạng thái sau khi đã phê duyệt/thiết lập.

#### Xác định đúng người cần hỏi (BA hay PO) và thứ tự ưu tiên câu hỏi

Trong một dự án phát triển nền tảng **Bán khóa học trực tuyến**, bạn phát hiện **4 vấn đề cần làm rõ** trước khi bắt đầu thiết kế bộ kịch bản kiểm thử chi tiết:

- **Vấn đề 1:** Tài liệu đặc tả chi tiết luồng cấp chứng chỉ hoàn thành khóa học chưa quy định rõ thứ tự kiểm tra điều kiện (tỉ lệ hoàn thành bài giảng, điểm bài kiểm tra cuối khóa, trạng thái thanh toán học phí) và cách xử lý khi học viên hoàn thành điều kiện nhưng họ tên trên hồ sơ chưa được xác thực.
- **Vấn đề 2:** Trong buổi họp rà soát backlog, hai hạng mục "Tải video bài giảng xem ngoại tuyến trên app" và "Xuất hóa đơn VAT tự động cho doanh nghiệp" đều có độ ưu tiên cao, nhưng chưa rõ hạng mục nào mang lại giá trị kinh doanh cấp thiết hơn cho đợt ra mắt sắp tới và tiêu chí chấp nhận cụ thể cho từng hạng mục là gì.
- **Vấn đề 3:** Đặc tả quy tắc tính doanh thu chia sẻ cho giảng viên nêu công thức chung nhưng chưa chỉ rõ cách xử lý khi học viên được hoàn tiền trong vòng `7` ngày đầu sau khi mua khóa học (có trừ lại phần doanh thu đã ghi nhận tạm tính cho giảng viên hay không, và mốc thời gian `7` ngày tính theo giờ hệ thống nào).
- **Vấn đề 4:** Đối với luồng áp dụng mã ưu đãi cho sinh viên, bạn thấy một kịch bản nhỏ về việc đổi giao diện trang chủ theo mùa lễ hội chưa rõ có thuộc phạm vi của đợt phát triển này hay nên hoãn sang đợt sau.

Yêu cầu:

1. Với từng vấn đề (`1` đến `4`), hãy xác định nên ưu tiên trao đổi với **BA**, **PO** (hoặc phối hợp cả hai) và giải thích lý do dựa trên vai trò của từng bên.
2. Sắp xếp thứ tự ưu tiên xử lý các vấn đề trên (từ ưu tiên cao nhất đến thấp hơn) trước khi bắt tay vào viết Test Case và nêu lý do sắp xếp.

1. Phân định đối tượng trao đổi (BA / PO) cho từng vấn đề

**Vấn đề 1 (Thứ tự kiểm tra điều kiện cấp chứng chỉ và xử lý khi tên hồ sơ chưa xác thực):**

- **Đối tượng ưu tiên:** **BA** *(kết hợp xác nhận thêm với PO nếu liên quan đến chính sách cấp chứng chỉ kinh doanh)*.
- **Lý do:** Đây là chi tiết quy tắc nghiệp vụ, thứ tự kiểm tra điều kiện và xử lý trạng thái hồ sơ trong luồng cấp chứng chỉ — thuộc phạm vi phân tích chi tiết của BA.


**Vấn đề 2 (Độ ưu tiên giữa tải video ngoại tuyến và xuất hóa đơn VAT tự động; tiêu chí chấp nhận của từng hạng mục):**

- **Đối tượng ưu tiên:** **PO** *(phối hợp cùng BA để chi tiết hóa tiêu chí sau khi PO chốt ưu tiên)*.
- **Lý do:** PO là người chịu trách nhiệm tối đa hóa giá trị sản phẩm, sắp xếp độ ưu tiên trên Product Backlog và xác định tiêu chí chấp nhận (Acceptance Criteria) theo mục tiêu kinh doanh.

**Vấn đề 3 (Xử lý hoàn tiền trong `7` ngày có trừ doanh thu chia sẻ của giảng viên hay không, và mốc giờ hệ thống tính `7` ngày):**

- **Đối tượng ưu tiên:** **BA và PO** *(trong đó PO chốt chính sách tài chính/chia sẻ doanh thu và hoàn tiền, còn BA làm rõ quy tắc tính toán, múi giờ hệ thống và luồng đối soát chi tiết)*.
- **Lý do:** Liên quan đồng thời đến chính sách chia sẻ doanh thu/hoàn tiền của sản phẩm (PO) và quy tắc tính toán, mốc thời gian/múi giờ hệ thống (BA).

**Vấn đề 4 (Đổi giao diện trang chủ theo mùa lễ hội có thuộc phạm vi đợt này hay hoãn sang đợt sau):**

- **Đối tượng ưu tiên:** **PO** *(có thể tham khảo thêm PM/Tech Lead nếu liên quan đến kế hoạch phát hành/tiến độ)*.
- **Lý do:** Quyết định phạm vi (Scope) và mức độ ưu tiên đưa vào đợt phát hành nào thuộc thẩm quyền định hướng sản phẩm của PO.

2. Thứ tự ưu tiên xử lý câu hỏi (từ cao nhất đến thấp hơn) và lý do

- **Ưu tiên 1 — Vấn đề 2 (Chốt độ ưu tiên hạng mục và Acceptance Criteria):** Cần làm rõ ngay từ đầu để biết chính xác hạng mục nào được ưu tiên thực hiện/kiểm thử trước và có tiêu chí chấp nhận làm chuẩn đối chiếu.
- **Ưu tiên 2 — Vấn đề 4 (Xác định phạm vi đợt phát hành — Scope):** Giúp khoanh vùng rõ ràng những gì thuộc phạm vi đợt này và những gì nằm ngoài phạm vi, tránh viết Test Case lãng phí cho hạng mục bị hoãn.
- **Ưu tiên 3 — Vấn đề 3 (Quy tắc tính doanh thu hoàn tiền và mốc thời gian `7` ngày):** Là quy tắc tài chính/tính toán cốt lõi có nhiều giá trị biên và tác động lớn đến tính đúng đắn dữ liệu, cần chốt sớm trước khi thiết kế kịch bản kiểm thử chi tiết.
- **Ưu tiên 4 — Vấn đề 1 (Thứ tự điều kiện và tên chưa xác thực khi cấp chứng chỉ):** Là luồng điều kiện/ngoại lệ của một chức năng cụ thể; nên làm rõ trước khi thực thi các kịch bản kiểm thử cấp chứng chỉ để tránh viết sai điều kiện kiểm tra.

#### Xử lý khi nhận được câu trả lời mâu thuẫn hoặc chưa dứt khoát từ BA/PO

Bạn gửi câu hỏi làm rõ về một quy tắc nghiệp vụ quan trọng của tính năng **"Rút tiền từ ví người bán trên sàn thương mại điện tử"** (cụ thể là quy tắc xử lý khi tài khoản ngân hàng nhận tiền của người bán bị ngân hàng báo lỗi trả về sau khi hệ thống đã trừ tiền trên ví).

- Trong tin nhắn trao đổi nhanh, người trả lời chỉ viết: *"Cứ để như bình thường, chắc bên ngân hàng tự xử lý thôi."*
- Một lúc sau, trong một cuộc trao đổi khác, lại có ý kiến cho rằng nên cộng trả lại tiền ngay vào ví, trong khi một ý kiến khác lại lo ngại việc cộng trả tự động có thể gây cộng trùng nếu giao dịch thực chất đã hoàn tất.

Yêu cầu:

1. Tại sao câu trả lời kiểu *"cứ để như bình thường"* hoặc các ý kiến trái chiều chưa chốt lại không thể dùng làm căn cứ viết **Test Case** và đánh giá **Pass/Fail** đáng tin cậy?
2. Hãy trình bày **4 bước hành động tiếp theo** của một Kiểm thử viên chuyên nghiệp để chốt được quy tắc rõ ràng, có căn cứ lưu vết và tránh hiểu lầm về sau.

---

1. Lý do không thể dùng câu trả lời mơ hồ hoặc ý kiến trái chiều làm căn cứ Test Case và đánh giá Pass/Fail

- **Thiếu tính khách quan và không thể kiểm chứng (Unverifiable):** Câu trả lời *"cứ để như bình thường, chắc bên ngân hàng tự xử lý thôi"* không mô tả rõ hành vi hệ thống mong đợi (số dư ví hiển thị thế nào, trạng thái giao dịch ra sao, có thông báo hay không, có cơ chế đối soát không). Nếu không có kết quả kỳ vọng rõ ràng, kiểm thử viên không thể xác định chính xác một kết quả thực tế là **Pass** hay **Fail**.
- **Dễ dẫn đến lỗi tài chính nghiêm trọng và tranh cãi nghiệm thu:** Trong tính năng rút tiền từ ví người bán, việc xử lý sai khi ngân hàng báo lỗi trả về (ví dụ: cộng tiền trùng hoặc không hoàn tiền khi giao dịch thất bại) gây ảnh hưởng trực tiếp tới tiền bạc và uy tín sàn thương mại điện tử. Các ý kiến trái chiều chưa được thống nhất nếu đem ra viết Test Case sẽ khiến kịch bản kiểm thử mâu thuẫn với quyết định nghiệm thu cuối cùng.

2. Bốn bước hành động tiếp theo của Kiểm thử viên chuyên nghiệp

- **Tạm dừng chốt kịch bản/đánh dấu trạng thái phù hợp cho các trường hợp phụ thuộc:** Không đoán mò quy tắc khi viết Test Case hoặc đánh giá kết quả cho tình huống lỗi trả về từ ngân hàng; ghi chú rõ điểm đang chờ chốt quy tắc.
- **Tổng hợp ngắn gọn các phương án và rủi ro từ các ý kiến trái chiều:** Tóm tắt rõ ràng những phương án đang được nhắc tới (ví dụ: cộng trả ngay vào ví kèm khóa chống cộng trùng vs. giữ trạng thái chờ đối soát thủ công/tự động) và chỉ ra rủi ro của từng phương án (như nguy cơ cộng trùng nếu giao dịch đã hoàn tất hoặc kẹt tiền nếu chậm hoàn trả).
- **Đề nghị một phiên trao đổi/chốt quyết định trực tiếp giữa BA, PO và các bên liên quan (như Tech Lead/bộ phận tài chính - đối soát):** Tránh kéo dài qua nhiều tin nhắn rời rạc gây loãng thông tin; đưa các bên có thẩm quyền vào cùng một điểm trao đổi để thống nhất một phương án duy nhất.
- **Ghi nhận biên bản chốt quyết định và cập nhật vào tài liệu đặc tả/Acceptance Criteria:** Sau khi BA/PO chốt phương án cuối cùng, ghi lại rõ ràng trong kênh làm việc chính thức hoặc tài liệu đặc tả/AC, thông báo cho nhóm và chỉ khi có quy tắc thống nhất mới tiến hành hoàn thiện Test Case và thực thi kiểm thử.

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

#### Phân tích và tính toán số lượng Test Case theo 4 biến thể ECP

Một hệ thống **Tính phí gửi bưu kiện nội địa** nhận đầu vào là **2 tham số chính**:

**Tham số 1 — Khối lượng gói hàng ($W$, đơn vị kg):**

- Hợp lệ gồm 2 phân vùng theo bậc cước:
  - $W_1$: Từ `0.1` đến `2.0` kg (gói nhẹ — giá đại diện: `1.0` kg).
  - $W_2$: Lớn hơn `2.0` đến `10.0` kg (gói tiêu chuẩn — giá đại diện: `5.0` kg).

- Không hợp lệ gồm 2 phân vùng:
  - $W_{inv1}$: Nhỏ hơn hoặc bằng `0` kg (giá trị đại diện: `0` kg).
  - $W_{inv2}$: Lớn hơn `10.0` kg (giá trị đại diện: `12.0` kg).

**Tham số 2 — Khu vực giao hàng ($Z$):**

- Hợp lệ gồm 3 phân vùng:

  - $Z_1$: Nội thành (giá trị đại diện: `"Nội thành"`).
  - $Z_2$: Ngoại thành (giá trị đại diện: `"Ngoại thành"`).
  - $Z_3$: Liên tỉnh (giá trị đại diện: `"Liên tỉnh"`).

- Không hợp lệ gồm 1 phân vùng:

  - $Z_{inv1}$: Khu vực không hỗ trợ / bỏ trống (giá trị đại diện: `"Hải đảo ngoài vùng phủ"`).

Yêu cầu:

1. Tính **số lượng Test Case** cần thiết cho bài toán trên khi áp dụng lần lượt 4 biến thể: **Weak Normal ECP**, **Strong Normal ECP**, **Weak Robust ECP**, **Strong Robust ECP**
2. Liệt kê chi tiết danh sách các Test Case (cặp giá trị $(W, Z)$) cho biến thể **Weak Normal ECP** và **Weak Robust ECP**.

---

::: info INFO
Trong thực tế kiểm thử hộp đen, một chức năng hiếm khi chỉ có một biến đầu vào duy nhất. Khi có từ **2 biến đầu vào trở lên**, kỹ thuật **Equivalence Class Partitioning (ECP)** được mở rộng thành **4 biến thể (Variants)** kinh điển, chia thành hai nhóm chính dựa trên việc xét hành vi hợp lệ hay không hợp lệ:

1. **Weak Normal Equivalence Class Testing (Phân vùng tương đương Chuẩn Yếu):**

- **Mục đích:** Chỉ kiểm thử các **phân vùng hợp lệ (Valid Equivalence Classes)** của các biến.
- **Cách thực hiện:** Chọn mỗi phân vùng hợp lệ của mỗi biến **ít nhất một lần** bằng cách ghép ngang các giá trị hợp lệ lại với nhau.
- **Số lượng Test Case tối thiểu:** Bằng số phân vùng hợp lệ của biến có **nhiều phân vùng hợp lệ nhất** ($\max(V_1, V_2, \dots, V_n)$).

2. **Strong Normal Equivalence Class Testing (Phân vùng tương đương Chuẩn Mạnh):**

- **Mục đích:** Kiểm thử **tất cả các tổ hợp (tích Đề-các — Cartesian Product)** của các **phân vùng hợp lệ** giữa các biến đầu vào, nhằm phát hiện lỗi tương tác giữa các điều kiện hợp lệ khác nhau.
- **Số lượng Test Case:** Bằng tích số lượng phân vùng hợp lệ của tất cả các biến ($V_1 \times V_2 \times \dots \times V_n$).

3. **Weak Robust Equivalence Class Testing (Phân vùng tương đương Vững Mạnh Yếu):**

- **Mục đích:** Mở rộng từ **Weak Normal** bằng cách bổ sung kiểm thử các **phân vùng không hợp lệ (Invalid Equivalence Classes)** theo quy tắc **mỗi Test Case chỉ chứa đúng 1 giá trị không hợp lệ** (các biến còn lại đều giữ ở giá trị hợp lệ) để tránh hiện tượng che lấp lỗi (defect masking).
- **Số lượng Test Case:** Bằng số lượng Test Case của **Weak Normal** cộng với tổng số phân vùng không hợp lệ của tất cả các biến ($\max(V_i) + \sum I_i$).

4. **Strong Robust Equivalence Class Testing (Phân vùng tương đương Vững Mạnh Mạnh):**

- **Mục đích:** Kiểm thử **tất cả các tổ hợp** của cả phân vùng hợp lệ lẫn phân vùng không hợp lệ trên tất cả các biến.
- **Số lượng Test Case:** Bằng tích tổng số phân vùng (cả hợp lệ và không hợp lệ) của tất cả các biến ($\prod (V_i + I_i)$). Thường tốn kém rất nhiều công sức nên chỉ áp dụng cho các hệ thống có yêu cầu an toàn hoặc rủi ro cực kỳ cao.
:::

1. Từ dữ kiện đề bài, ta xác định số lượng phân vùng của từng tham số như sau:

**Tham số 1 — Khối lượng gói hàng ($W$):**

- Số phân vùng hợp lệ: $V_1 = 2$ ($W_1$: `[0.1, 2.0]` kg; $W_2$: `(2.0, 10.0]` kg).
- Số phân vùng không hợp lệ: $I_1 = 2$ ($W_{inv1}$: `<= 0` kg; $W_{inv2}$: `> 10.0` kg).

**Tham số 2 — Khu vực giao hàng ($Z$):**

- Số phân vùng hợp lệ: $V_2 = 3$ ($Z_1$: Nội thành; $Z_2$: Ngoại thành; $Z_3$: Liên tỉnh).
- Số phân vùng không hợp lệ: $I_2 = 1$ ($Z_{inv1}$: Khu vực không hỗ trợ).

Áp dụng công thức tính toán cho từng biến thể:

- **Weak Normal ECP (Phân vùng tương đương Chuẩn Yếu):** $\max(V_1, V_2) = \max(2, 3) = 3$ Test Cases.

- **Strong Normal ECP (Phân vùng tương đương Chuẩn Mạnh):** $V_1 \times V_2 = 2 \times 3 = 6$ Test Cases.

- **Weak Robust ECP (Phân vùng tương đương Vững Mạnh Yếu):** $\max(V_1, V_2) + (I_1 + I_2) = 3 + (2 + 1) = 6$ Test Cases.

- **Strong Robust ECP (Phân vùng tương đương Vững Mạnh Mạnh):** $(V_1 + I_1) \times (V_2 + I_2) = (2 + 2) \times (3 + 1) = 4 \times 4 = 16$ Test Cases.

2. Danh sách chi tiết Test Case cho Weak Normal ECP và Weak Robust ECP

**Danh sách 3 Test Case cho Weak Normal ECP** (đảm bảo mọi phân vùng hợp lệ $W_1, W_2$ và $Z_1, Z_2, Z_3$ đều xuất hiện ít nhất 1 lần):

- `TC-WN-01`: $(W_1, Z_1) \rightarrow$ Khối lượng `1.0` kg, Khu vực `"Nội thành"` (Cả hai đều hợp lệ).
- `TC-WN-02`: $(W_2, Z_2) \rightarrow$ Khối lượng `5.0` kg, Khu vực `"Ngoại thành"` (Cả hai đều hợp lệ).
- `TC-WN-03`: $(W_1, Z_3) \rightarrow$ Khối lượng `1.0` kg, Khu vực `"Liên tỉnh"` (Cả hai đều hợp lệ; dùng lại $W_1$ hoặc $W_2$ để ghép với phân vùng hợp lệ thứ 3 của $Z$).

**Danh sách 6 Test Case cho Weak Robust ECP** (bao gồm 3 Test Case hợp lệ từ Weak Normal và 3 Test Case không hợp lệ độc lập — mỗi Test Case chỉ chứa đúng 1 giá trị không hợp lệ):

- `TC-WR-01`: $(1.0\text{ kg}, \text{"Nội thành"})$ — Hợp lệ (`Weak Normal`).
- `TC-WR-02`: $(5.0\text{ kg}, \text{"Ngoại thành"})$ — Hợp lệ (`Weak Normal`).
- `TC-WR-03`: $(1.0\text{ kg}, \text{"Liên tỉnh"})$ — Hợp lệ (`Weak Normal`).
- `TC-WR-04`: $(0\text{ kg}, \text{"Nội thành"})$ — Kiểm tra phân vùng không hợp lệ $W_{inv1}$ (`<= 0` kg), giữ $Z$ hợp lệ.
- `TC-WR-05`: $(12.0\text{ kg}, \text{"Nội thành"})$ — Kiểm tra phân vùng không hợp lệ $W_{inv2}$ (`> 10.0` kg), giữ $Z$ hợp lệ.
- `TC-WR-06`: $(1.0\text{ kg}, \text{"Hải đảo ngoài vùng phủ"})$ — Kiểm tra phân vùng không hợp lệ $Z_{inv1}$, giữ $W$ hợp lệ.

#### Vận dụng Strong Normal ECP để phát hiện lỗi tương tác giữa các điều kiện hợp lệ

Một nền tảng **Đặt vé xem phim trực tuyến** có tính năng áp dụng ưu đãi dựa trên **2 biến đầu vào hợp lệ**:

**Biến 1 — Hạng thành viên ($M$):**

- $M_1$: Thành viên Thường (`Standard`)
- $M_2$: Thành viên Bạc (`Silver`)
- $M_3$: Thành viên Vàng (`Gold`)

**Biến 2 — Khung giờ chiếu ($T$):**

- $T_1$: Suất chiếu sớm trước `17:00` (`Matinee`)
- $T_2$: Suất chiếu tối từ `17:00` trở đi (`Evening`)

Giả sử trong mã nguồn hệ thống có một lỗi logic chỉ xảy ra khi **Thành viên Vàng (`Gold`) đặt vé vào Suất chiếu sớm (`Matinee`)** — hệ thống cộng dồn hai mức giảm giá vượt quá mức sàn quy định. Nếu một kiểm thử viên chỉ áp dụng **Weak Normal ECP**, họ chỉ thiết kế 3 kịch bản: `(Standard, Matinee)`, `(Silver, Evening)` và `(Gold, Evening)`.

Yêu cầu:

1. Giải thích tại sao bộ kịch bản theo **Weak Normal ECP** trên lại bỏ sót lỗi của cặp `(Gold, Matinee)` dù vẫn đảm bảo mỗi phân vùng hợp lệ của $M$ và $T$ đều xuất hiện ít nhất một lần.
2. Hãy thiết kế đầy đủ bộ kịch bản theo biến thể **Strong Normal ECP** cho bài toán trên và chỉ ra tổng số Test Case thu được.

---

1. Lý do bộ kịch bản theo Weak Normal ECP bỏ sót lỗi của cặp `(Gold, Matinee)`

- **Bản chất của Weak Normal ECP:** Kỹ thuật này chỉ yêu cầu mỗi phân vùng hợp lệ của từng biến độc lập xuất hiện **ít nhất một lần** trong bộ kiểm thử (ví dụ: `Gold` đã xuất hiện trong `(Gold, Evening)` và `Matinee` đã xuất hiện trong `(Standard, Matinee)`).
- **Hạn chế khi có tương tác logic giữa các biến:** Khi hai biến đầu vào **Hạng thành viên ($M$)** và **Khung giờ chiếu ($T$)** có sự giao thoa trong công thức tính ưu đãi (như cộng dồn giảm giá), lỗi có thể chỉ phát sinh tại một **tổ hợp cụ thể** giữa hai điều kiện hợp lệ. Vì Weak Normal không kiểm thử tất cả các cặp kết hợp, tổ hợp `(Gold, Matinee)` bị bỏ qua và lỗi cộng dồn vượt mức sàn không bị phát hiện.

2. Bộ kịch bản đầy đủ theo biến thể Strong Normal ECP

Với biến $M$ có `3` phân vùng hợp lệ (`Standard`, `Silver`, `Gold`) và biến $T$ có `2` phân vùng hợp lệ (`Matinee`, `Evening`), biến thể **Strong Normal ECP** sinh ra tích Đề-các gồm:

$$\text{Tổng số Test Case} = 3 \times 2 = 6\text{ Test Cases}$$

Danh sách chi tiết 6 kịch bản kiểm thử:

- `TC-SN-01`: Hạng thành viên = `Standard`, Khung giờ = `Matinee` (Suất chiếu sớm trước `17:00`).
- `TC-SN-02`: Hạng thành viên = `Standard`, Khung giờ = `Evening` (Suất chiếu tối từ `17:00` trở đi).
- `TC-SN-03`: Hạng thành viên = `Silver`, Khung giờ = `Matinee` (Suất chiếu sớm trước `17:00`).
- `TC-SN-04`: Hạng thành viên = `Silver`, Khung giờ = `Evening` (Suất chiếu tối từ `17:00` trở đi).
- `TC-SN-05`: Hạng thành viên = `Gold`, Khung giờ = `Matinee` (Suất chiếu sớm trước `17:00`) — *Kịch bản trực tiếp phát hiện lỗi cộng dồn ưu đãi vượt mức sàn*.
- `TC-SN-06`: Hạng thành viên = `Gold`, Khung giờ = `Evening` (Suất chiếu tối từ `17:00` trở đi).

#### Lựa chọn biến thể ECP phù hợp theo bối cảnh rủi ro và nguồn lực dự án

Bạn là Trưởng nhóm Kiểm thử (Test Lead) cần chọn biến thể **ECP** tối ưu cho 3 bài toán thực tế dưới đây:

- **Tình huống A:** Kiểm thử một biểu mẫu đăng ký nhận bản tin khuyến mãi qua email gồm 4 trường độc lập (Họ tên, Email, Số điện thoại, Thành phố), trong đó các trường hợp lệ không có công thức tính toán phụ thuộc chéo với nhau, nhưng cần kiểm tra chặt chẽ các thông báo lỗi khi từng trường bị nhập sai định dạng hoặc bỏ trống, đồng thời tránh tình trạng một lỗi ở trường đầu che lấp lỗi của trường sau.
- **Tình huống B:** Kiểm thử mô-đun tính lãi suất tiết kiệm ngân hàng dựa trên 3 yếu tố kết hợp chặt chẽ với nhau: **Kỳ hạn gửi** (`1 tháng`, `6 tháng`, `12 tháng`), **Hình thức nhận lãi** (`Đầu kỳ`, `Hàng tháng`, `Cuối kỳ`) và **Phân khúc khách hàng** (`Cá nhân`, `Doanh nghiệp`). Mọi tổ hợp hợp lệ của 3 yếu tố này đều tạo ra một mức lãi suất riêng trong bảng biểu lãi suất của ngân hàng.
- **Tình huống C:** Kiểm thử bộ điều khiển kích hoạt túi khí và cảnh báo an toàn trên thiết bị y tế/ô tô dựa trên 2 cảm biến đầu vào (mỗi cảm biến có 2 vùng trạng thái hợp lệ và 2 vùng trạng thái tín hiệu lỗi/nhiễu), nơi sự kết hợp đồng thời giữa tín hiệu lỗi của cảm biến này với trạng thái hợp lệ hoặc lỗi của cảm biến kia có thể gây ra rủi ro an toàn nghiêm trọng.

Yêu cầu:

Với từng tình huống (**A**, **B**, **C**), hãy xác định biến thể **ECP** phù hợp nhất (**Weak Normal**, **Strong Normal**, **Weak Robust**, hoặc **Strong Robust**) và giải thích ngắn gọn lý do lựa chọn.

---

**Tình huống A (Biểu mẫu đăng ký nhận bản tin gồm 4 trường độc lập, cần kiểm tra kỹ thông báo lỗi từng trường và tránh che lấp lỗi):**

- **Biến thể phù hợp nhất:** **Weak Robust ECP**.
- **Lý do lựa chọn:** Các trường hợp lệ không có công thức phụ thuộc chéo phức tạp nên chỉ cần nhóm hợp lệ cơ bản theo **Weak Normal** là đủ; đồng thời yêu cầu kiểm tra chặt chẽ các trường hợp nhập sai định dạng/bỏ trống của từng trường mà không để lỗi trường này che lấp lỗi trường kia (**Single Fault Assumption** — mỗi kịch bản chỉ đưa 1 phân vùng không hợp lệ).

**Tình huống B (Mô-đun tính lãi suất tiết kiệm ngân hàng phụ thuộc chặt chẽ vào 3 yếu tố hợp lệ: Kỳ hạn, Hình thức nhận lãi, Phân khúc khách hàng):**

- **Biến thể phù hợp nhất:** **Strong Normal ECP** *(có thể mở rộng thêm các ca biên/không hợp lệ cơ bản cho số tiền gửi nếu cần)*.
- **Lý do lựa chọn:** Mọi tổ hợp hợp lệ giữa 3 yếu tố ($3 \times 3 \times 2 = 18$ tổ hợp) đều tạo ra một mức lãi suất riêng trong bảng biểu lãi suất của ngân hàng. Nếu chỉ dùng Weak Normal (chỉ `3` ca), ta sẽ bỏ sót `15` tổ hợp mức lãi suất khác. Do đó, **Strong Normal ECP** là lựa chọn chuẩn xác để đảm bảo bao phủ toàn bộ các tổ hợp quy tắc nghiệp vụ hợp lệ.

**Tình huống C (Bộ điều khiển kích hoạt túi khí và cảnh báo an toàn trên thiết bị y tế/ô tô với 2 cảm biến đầu vào):**

- **Biến thể phù hợp nhất:** **Strong Robust ECP**.
- **Lý do lựa chọn:** Đây là hệ thống yêu cầu độ an toàn cực kỳ cao (Safety-critical System), đồng thời số lượng biến và phân vùng nhỏ ($(2+2) \times (2+2) = 16$ tổ hợp). Việc kết hợp đồng thời trạng thái lỗi của cảm biến này với trạng thái hợp lệ hoặc lỗi của cảm biến kia có thể dẫn đến rủi ro mất an toàn nghiêm trọng, nên chi phí thực hiện toàn bộ 16 tổ hợp của **Strong Robust ECP** hoàn toàn xứng đáng và khả thi.

#### Phân tích nhược điểm của Strong Robust ECP và cách tối ưu trong thực tế

Trong một dự án phát triển cổng thanh toán doanh nghiệp có **4 tham số đầu vào**, mỗi tham số có `3` phân vùng hợp lệ và `2` phân vùng không hợp lệ (tổng cộng `5` phân vùng cho mỗi tham số). Một thành viên trong nhóm đề xuất áp dụng **Strong Robust ECP** cho toàn bộ 4 tham số này để đảm bảo "không bỏ sót bất kỳ tổ hợp nào".

Yêu cầu:

1. Hãy tính tổng số Test Case sinh ra nếu áp dụng **Strong Robust ECP** cho cả 4 tham số trên, và so sánh với số lượng Test Case nếu áp dụng **Weak Robust ECP**.
2. Nêu **2 lý do thực tế** giải thích tại sao việc áp dụng máy móc **Strong Robust ECP** cho nhiều biến thường không khả thi trong dự án phần mềm thông thường, và đề xuất hướng xử lý hợp lý hơn.

---

1. Tính toán và so sánh số lượng Test Case

Với **4 tham số đầu vào**, mỗi tham số có $V_i = 3$ phân vùng hợp lệ và $I_i = 2$ phân vùng không hợp lệ (tổng cộng $3 + 2 = 5$ phân vùng mỗi tham số):

- **Số lượng Test Case theo Strong Robust ECP:**

$$5 \times 5 \times 5 \times 5 = 5^4 = 625\text{ Test Cases}$$


- **Số lượng Test Case theo Weak Robust ECP:**

$$\max(3, 3, 3, 3) + (2 + 2 + 2 + 2) = 3 + 8 = 11\text{ Test Cases}$$

Như vậy, **Strong Robust ECP** sinh ra `625` kịch bản — gấp hơn `56` lần so với `11` kịch bản của **Weak Robust ECP**.

2. Hai lý do thực tế khiến Strong Robust ECP ít khả thi và hướng tối ưu hợp lý

- **Bùng nổ tổ hợp (Combinatorial Explosion) gây tốn kém chi phí và thời gian:** Khi số lượng biến hoặc số phân vùng tăng lên, số lượng Test Case tăng theo cấp số nhân (`625` ca chỉ cho một nhóm 4 tham số), vượt quá quỹ thời gian và ngân sách kiểm thử của đa số dự án thông thường.
- **Phần lớn tổ hợp nhiều lỗi đồng thời có giá trị thông tin thấp và dễ che lấp lỗi:** Trong `625` ca của Strong Robust ECP, có tới $625 - 81 = 544$ ca chứa từ `1` đến `4` giá trị không hợp lệ cùng lúc. Khi có `2` hoặc `3` tham số cùng không hợp lệ, hệ thống thường dừng lại ở kiểm tra hợp lệ đầu tiên, khiến nhiều kịch bản trở nên trùng lặp hành vi thực tế và không mang lại thêm thông tin lỗi mới.

**Hướng xử lý tối ưu trong thực tế dự án:**

- Áp dụng **Weak Robust ECP** làm nền tảng chuẩn để kiểm tra gọn các luồng hợp lệ và kiểm tra độc lập từng phân vùng không hợp lệ (không bị che lấp lỗi).
- Chỉ áp dụng tổ hợp kiểu **Strong Normal** (hoặc **Pairwise/All-Pairs Testing** — kiểm thử theo cặp) cho nhóm biến thực sự có tương tác nghiệp vụ chặt chẽ với nhau, và chỉ dùng **Strong Robust** cho những tổ hợp lỗi đặc biệt có rủi ro cao đã được xác định qua phân tích rủi ro (**Risk-based Testing**).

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

#### Đoán lỗi cho biểu mẫu nhập liệu và đăng ký tài khoản (Form & Input Validation)

Bạn đang kiểm thử màn hình **"Đăng ký tài khoản khách hàng mới"** của một ứng dụng ngân hàng số. Biểu mẫu gồm 4 trường thông tin cơ bản:

- **Họ và tên:** Chuỗi văn bản, bắt buộc nhập.
- **Ngày sinh:** Chọn hoặc nhập theo định dạng `DD/MM/YYYY`, yêu cầu đủ `18` tuổi trở lên.
- **Số điện thoại:** Gồm `10` chữ số, bắt đầu bằng số `0`.
- **Mật khẩu:** Từ `8` đến `20` ký tự, bao gồm chữ hoa, chữ thường, chữ số và ký tự đặc biệt.

Các kịch bản kiểm thử hộp đen cơ bản (nhập đúng định dạng, nhập thiếu độ dài, nhập tuổi nhỏ hơn `18`) đều đã đạt (**Pass**).

Vận dụng kỹ thuật **Error Guessing**, hãy dự đoán và liệt kê **ít nhất 6 tình huống dễ gây lỗi** mà lập trình viên thường bỏ sót khi xử lý 4 trường thông tin trên (ví dụ liên quan đến khoảng trắng, sao chép-dán dữ liệu, ngày tháng đặc biệt, ký tự mã hóa/tiếng Việt có dấu, hoặc hành vi nhập liệu bất thường). Với mỗi tình huống, nêu rõ *dữ liệu/thao tác thử nghiệm* và *lỗi tiềm ẩn có thể xảy ra*.

::: info INFO
**Error Guessing (Đoán lỗi)** là kỹ thuật thiết kế kiểm thử dựa trên kinh nghiệm, trong đó kiểm thử viên sử dụng kiến thức, trực giác và kinh nghiệm tích lũy của bản thân để **dự đoán các sai lầm (Errors)** mà lập trình viên có thể mắc phải, các **khiếm khuyết (Defects)** có thể tồn tại trong mã nguồn và các **sự cố (Failures)** có thể xảy ra khi vận hành, từ đó thiết kế các kịch bản kiểm thử nhằm phơi bày chúng.

1. **Nguồn tri thức làm cơ sở cho Error Guessing:**

- **Hiểu biết về cách ứng dụng hoạt động trong quá khứ:** Những khu vực chức năng thường xuyên phát sinh lỗi ở các phiên bản trước.
- **Hiểu biết về các loại sai lầm lập trình viên thường mắc phải:** Ví dụ như quên xử lý giá trị rỗng (`Null`/Empty), lỗi chia cho số `0`, lỗi tràn bộ nhớ, quên kiểm tra ký tự đặc biệt, lỗi múi giờ/năm nhuận, hoặc không xử lý tình huống người dùng bấm nút liên tục nhiều lần.
- **Kinh nghiệm từ các hệ thống tương tự:** Những lỗi kinh điển thường gặp trên các ứng dụng web, di động hoặc hệ thống thanh toán có kiến trúc tương đồng.

2. **Phương pháp tiếp cận có cấu trúc — Fault Attacks (Tấn công lỗi):** Để Error Guessing không chỉ dừng lại ở cảm tính rời rạc, ISTQB đề xuất kỹ thuật **Fault Attacks**: kiểm thử viên xây dựng sẵn một **danh sách các lỗi, khiếm khuyết và sự cố tiềm ẩn (Fault/Error List)** dựa trên kinh nghiệm, dữ liệu lỗi quá khứ và tri thức chung về phần mềm, sau đó thiết kế có hệ thống các bài kiểm thử để "tấn công" trực tiếp vào từng mục trong danh sách đó.

3. **Vai trò và giới hạn của Error Guessing:**

- **Vai trò bổ trợ:** Error Guessing rất hiệu quả trong việc tìm ra các lỗi tinh vi, các tình huống sử dụng bất thường mà các kỹ thuật có hệ thống (như Phân vùng tương đương, Phân tích giá trị biên) có thể bỏ sót.
- **Giới hạn:** Hiệu quả phụ thuộc rất lớn vào trình độ và kinh nghiệm của người kiểm thử; không thể đo lường độ bao phủ một cách khách quan như các kỹ thuật hộp đen/hộp trắng. Do đó, Error Guessing **luôn được dùng để bổ trợ, không dùng để thay thế hoàn toàn** các kỹ thuật kiểm thử có hệ thống.
:::

---

Dù các kịch bản hộp đen cơ bản đã đạt, lập trình viên thường mắc sai sót ở các tình huống xử lý chuỗi, định dạng ẩn và lịch dương. Dưới đây là **6 tình huống đoán lỗi tiêu biểu** cho 4 trường thông tin trên:

| STT | Trường thông tin | Dữ liệu / Thao tác thử nghiệm | Lỗi tiềm ẩn có thể xảy ra |
| --- | --- | --- | --- |
| **1** | **Họ và tên** | Nhập chuỗi chỉ gồm toàn khoảng trắng (`"     "`) hoặc có nhiều khoảng trắng thừa ở đầu và cuối chuỗi (`"  Nguyen Van A  "`). | Lập trình viên chỉ kiểm tra `length > 0` mà quên cắt khoảng trắng (`trim()`), dẫn đến hệ thống chấp nhận tên trống hoặc lưu dữ liệu rác vào cơ sở dữ liệu. |
| **2** | **Họ và tên** | Nhập tên tiếng Việt có dấu đầy đủ, chữ dài bất thường (`> 100` ký tự) hoặc chứa ký tự đặc biệt/mã kịch bản (`O'Connor`, `<script>alert(1)</script>`). | Lỗi phông chữ/mã hóa ký tự (Encoding UTF-8), tràn độ dài cột trong cơ sở dữ liệu (Database Truncation/Crash), hoặc lỗ hổng bảo mật **XSS/SQL Injection**. |
| **3** | **Ngày sinh** | Nhập ngày nhuận `29/02/2004` (năm nhuận hợp lệ), `29/02/2003` (năm không nhuận — không tồn tại), hoặc ngày sinh rơi vào **đúng ngày tròn 18 tuổi** hôm nay. | Lỗi tính toán năm nhuận (chấp nhận ngày `29/02` của năm không nhuận hoặc từ chối năm nhuận hợp lệ); lỗi so sánh sai dấu (`>` thay vì `>=`) khiến người vừa tròn `18` tuổi trong ngày bị từ chối. |
| **4** | **Số điện thoại** | **Sao chép và dán (Copy-Paste)** số điện thoại có định dạng sẵn từ danh bạ như `+84 912 345 678`, `0912-345-678` hoặc dán chuỗi chứa chữ cái vào ô chỉ cho phép nhập số. | Bộ lọc bàn phím (chặn gõ chữ) thường bị vô hiệu hóa khi người dùng dùng thao tác dán (Paste), khiến hệ thống chấp nhận chuỗi sai định dạng hoặc báo lỗi không rõ ràng do không tự động chuẩn hóa `+84` và khoảng trắng. |
| **5** | **Mật khẩu** | Nhập mật khẩu hợp lệ về độ dài và nhóm ký tự nhưng có chứa **khoảng trắng ở giữa** (`"Abc 123@#"`) hoặc chứa **ký tự tiếng Việt có dấu/biểu tượng cảm xúc** (`"MậtKhẩu1@"`). | Lập trình viên viết biểu thức chính quy (Regex) không lường trước khoảng trắng hoặc ký tự Unicode, dẫn đến việc lưu sai chuỗi băm (Hash) hoặc người dùng đăng ký thành công nhưng không thể đăng nhập lại được. |
| **6** | **Toàn bộ biểu mẫu** | Nhập thông tin hợp lệ cho cả 4 trường, nhưng cố tình dùng **Số điện thoại đã từng đăng ký** trước đó (hoặc số điện thoại khác chữ hoa/thường nếu có email đi kèm), sau đó bấm "Đăng ký". | Lỗi kiểm tra trùng lặp dữ liệu (Duplicate Check) không xử lý ngoại lệ ở tầng máy chủ, gây ra lỗi hệ thống chung chung (`500 Internal Server Error`) thay vì thông báo lịch sự rằng số điện thoại đã tồn tại. |

#### Đoán lỗi cho luồng nghiệp vụ thanh toán và trạng thái bất thường (Business Logic & Concurrency)

Một sàn thương mại điện tử tổ chức chương trình khuyến mãi giờ vàng (Flash Sale) cho một mẫu điện thoại chỉ có số lượng tồn kho là `5` chiếc. Quy trình mua hàng gồm: chọn sản phẩm vào giỏ $\rightarrow$ áp dụng mã giảm giá (mỗi tài khoản chỉ được dùng `1` lần) $\rightarrow$ bấm nút **"Thanh toán ngay"** để trừ tiền qua ví điện tử liên kết.

Dựa trên kinh nghiệm thực tế về các hệ thống giao dịch trực tuyến, hãy sử dụng kỹ thuật **Error Guessing** để đề xuất **5 kịch bản "tấn công" vào luồng nghiệp vụ và trạng thái hệ thống** nhằm phát hiện các lỗi nghiêm trọng (liên quan đến thao tác người dùng bất thường, xử lý đồng thời, kết nối mạng hoặc điều hướng trình duyệt). Nêu rõ *hành động kiểm thử* và *sự cố nghiêm trọng (Failure) cần phòng tránh* cho từng kịch bản.

---

Trong các hệ thống giao dịch thương mại điện tử có giới hạn tồn kho và mã giảm giá, những lỗi nghiêm trọng nhất thường không nằm ở luồng chạy đơn lẻ mà nằm ở **tính đồng thời (Concurrency)**, **trạng thái mạng** và **hành vi thao tác bất thường của người dùng**. Dưới đây là **5 kịch bản tấn công theo Error Guessing**:

**Tấn công bằng thao tác bấm nút liên tiếp (Double-click/Rapid Clicking):**

- *Hành động kiểm thử:* Tại bước xác nhận đơn hàng, người dùng bấm liên tục `3 - 5` lần thật nhanh vào nút **"Thanh toán ngay"** khi mạng hơi chậm.
- *Sự cố nghiêm trọng cần phòng tránh:* Hệ thống không vô hiệu hóa nút bấm sau lần nhấn đầu tiên và không có cơ chế chống trùng lặp giao dịch (Idempotency), dẫn đến **tạo ra nhiều đơn hàng giống hệt nhau và trừ tiền nhiều lần** trên ví điện tử của khách hàng.

**Tấn công tranh chấp tồn kho đồng thời (Race Condition/Overselling):**

- *Hành động kiểm thử:* Giả lập `10` tài khoản khác nhau cùng cho sản phẩm vào giỏ và bấm **"Thanh toán ngay"** tại cùng một mili-giây khi tồn kho chỉ còn đúng `5` chiếc.
- *Sự cố nghiêm trọng cần phòng tránh:* Hệ thống không khóa bản ghi tồn kho (Database Locking) đúng cách, dẫn đến **bán vượt số lượng tồn kho (Overselling)** — cả `10` khách đều bị trừ tiền và báo đặt hàng thành công trong khi kho chỉ có `5` chiếc (tồn kho bị âm `-5`).

**Tấn công lạm dụng mã giảm giá dùng 1 lần trên nhiều phiên (Multi-session Voucher Abuse):**

- *Hành động kiểm thử:* Đăng nhập cùng `1` tài khoản trên `2` thiết bị (hoặc `2` tab trình duyệt), cùng áp dụng mã giảm giá `1` lần duy nhất cho `2` đơn hàng khác nhau và bấm thanh toán gần như đồng thời.
- *Sự cố nghiêm trọng cần phòng tránh:* Hệ thống chỉ kiểm tra trạng thái mã giảm giá ở bước nhập mã mà không kiểm tra lại và khóa mã ở bước chốt thanh toán, khiến **1 tài khoản sử dụng trái phép mã giảm giá nhiều hơn 1 lần**, gây thất thoát tài chính.

**Tấn công ngắt kết nối mạng giữa chừng (Network Drop/Timeout Handling):**

- *Hành động kiểm thử:* Ngắt kết nối Wi-Fi/4G (hoặc bật chế độ máy bay) ngay tại khoảnh khắc ví điện tử vừa xác nhận trừ tiền xong và đang gửi tín hiệu phản hồi về sàn thương mại điện tử.
- *Sự cố nghiêm trọng cần phòng tránh:* Xảy ra trạng thái mất đồng bộ dữ liệu nghiêm trọng: **ví điện tử đã trừ tiền của khách hàng nhưng đơn hàng trên sàn không được tạo** (hoặc bị treo vĩnh viễn ở trạng thái "Chờ thanh toán") và hệ thống không có cơ chế đối soát/hoàn tiền tự động.

**Tấn công điều hướng trình duyệt (Browser Back/Refresh during Payment):**

- *Hành động kiểm thử:* Khi màn hình đang hiển thị vòng xoay "Đang xử lý thanh toán..." hoặc ngay sau khi hiện trang "Đặt hàng thành công", người dùng bấm nút **Quay lại (Back)** hoặc **Tải lại trang (Refresh/F5)**.
- *Sự cố nghiêm trọng cần phòng tránh:* Trình duyệt gửi lại biểu mẫu thanh toán cũ (Form Resubmission) làm phát sinh giao dịch trừ tiền lần hai, hoặc làm hỏng trạng thái giỏ hàng/phiên làm việc.

#### Xây dựng danh sách Tấn công lỗi (Fault Attack List) cho tính năng Tải lên tệp tin (File Upload)

Một cổng thông tin tuyển dụng trực tuyến cho phép ứng viên tải lên tệp tin **Hồ sơ năng lực (CV)** ở màn hình ứng tuyển. Tài liệu đặc tả yêu cầu chỉ ghi ngắn gọn:

> *"Hệ thống cho phép ứng viên tải lên tệp CV định dạng `.pdf` hoặc `.docx`, dung lượng tối đa là `5 MB`."*

Áp dụng phương pháp **Fault Attacks (Tấn công lỗi)** trong Error Guessing, hãy xây dựng một danh sách gồm **6 trường hợp tấn công cụ thể** vào tính năng tải lên tệp tin này (bao quát cả khía cạnh dung lượng, định dạng giả mạo, tên tệp tin, cấu trúc tệp bị hỏng và gián đoạn quá trình tải lên), kèm theo *hành vi mong đợi an toàn* của hệ thống cho từng trường hợp.

---

Áp dụng phương pháp **Fault Attacks**, ta xây dựng danh sách **6 trường hợp tấn công cụ thể** vào tính năng tải lên CV (`.pdf` hoặc `.docx`, tối đa `5 MB`):

**Tấn công tệp rỗng (`0 KB`) và tệp vượt nhẹ ngưỡng dung lượng (`5.01 MB`):**

- *Mục tiêu tấn công:* Tải lên một tệp `.pdf` hoàn toàn trống không có nội dung (`0 byte`) và một tệp có dung lượng `5.01 MB` (hoặc đúng `5.00 MB`).
- *Hành vi mong đợi an toàn:* Hệ thống từ chối tệp `0 KB` (báo lỗi tệp không có nội dung), chấp nhận tệp đúng `5.00 MB` và từ chối tệp `5.01 MB` kèm thông báo vượt quá giới hạn dung lượng cho phép.

**Tấn công giả mạo phần mở rộng tệp (Extension Spoofing/Double Extension):**

- *Mục tiêu tấn công:* Đổi tên một tệp thực thi nguy hiểm hoặc mã độc (ví dụ `virus.exe` hoặc `shell.php`) thành `cv_ung_vien.pdf`, hoặc đặt tên hai phần mở rộng như `cv.pdf.exe`/`cv.docx.js` rồi tải lên.
- *Hành vi mong đợi an toàn:* Hệ thống không chỉ kiểm tra tên đuôi tệp ở giao diện mà phải kiểm tra chữ ký nhị phân thực tế của tệp (**Magic Bytes/MIME Type**) ở tầng máy chủ, từ chối tệp giả mạo và báo định dạng tệp không hợp lệ.

**Tấn công bằng tệp bị hỏng cấu trúc hoặc có mật khẩu bảo vệ (Corrupted/Password-Protected File):**

- *Mục tiêu tấn công:* Tải lên một tệp `.pdf` bị lỗi cấu trúc (không thể mở bằng trình đọc PDF) hoặc một tệp `.pdf`/`.docx` đã bị khóa bằng mật khẩu.
- *Hành vi mong đợi an toàn:* Nếu hệ thống có tính năng xem trước (Preview) hoặc quét trích xuất nội dung CV, hệ thống phải bắt được ngoại lệ an toàn, không bị treo/sập dịch vụ (Crash) và thông báo rõ cho ứng viên tải lên tệp hợp lệ không khóa mật khẩu.

**Tấn công tên tệp tin đặc biệt (Special Characters & Path Traversal):**

- *Mục tiêu tấn công:* Tải lên tệp có tên quá dài (`> 255` ký tự), chứa tiếng Việt có dấu, nhiều khoảng trắng, ký tự đặc biệt (`CV_Nguyễn Văn A @#$%!.pdf`) hoặc chuỗi điều hướng thư mục (`../../etc/passwd.pdf`).
- *Hành vi mong đợi an toàn:* Hệ thống tự động chuẩn hóa/đổi tên tệp thành mã định danh duy nhất (như UUID) khi lưu trên máy chủ để ngăn chặn lỗi hệ thống tệp tin và lỗ hổng **Path Traversal**.

**Tấn công tải lên nhiều tệp cùng lúc hoặc kéo-thả thư mục:**

- *Mục tiêu tấn công:* Kéo-thả cùng lúc `3` tệp `.pdf` hoặc kéo một thư mục (Folder) vào vùng tải lên CV (nếu hệ thống chỉ cho phép `1` tệp CV duy nhất).
- *Hành vi mong đợi an toàn:* Hệ thống chặn thao tác tải thư mục, chỉ cho phép chọn tối đa `1` tệp tin (hoặc thay thế tệp cũ một cách rõ ràng) và hiển thị thông báo hướng dẫn phù hợp.

**Tấn công gián đoạn giữa quá trình tải lên (Upload Interruption):**

- *Mục tiêu tấn công:* Tải lên một tệp `.pdf` dung lượng gần `5 MB` qua kết nối mạng chậm; khi thanh tiến trình đạt `50%`, người dùng ngắt mạng hoặc bấm nút "Hủy"/chuyển sang trang khác.
- *Hành vi mong đợi an toàn:* Hệ thống dừng quá trình tải lên an toàn, không lưu lại tệp tin dở dang bị lỗi trên máy chủ lưu trữ (dọn dẹp tệp tạm) và cho phép người dùng tải lại từ đầu khi có mạng.

#### Phân tích vai trò bổ trợ và rủi ro khi lạm dụng Error Guessing

Trong một nhóm dự án phát triển phần mềm quản lý bảo hiểm y tế, có hai kiểm thử viên thực hiện kiểm thử cho tính năng **"Tính mức chi trả bảo hiểm theo nhóm đối tượng và hạng bệnh viện"**:

- **Kiểm thử viên A** (có 5 năm kinh nghiệm) cho rằng mình đã quá quen với hệ thống nên không phân tích phân vùng tương đương (EP) hay bảng quyết định (Decision Table), mà chỉ dùng **Error Guessing** để thử khoảng 15 tình huống khó và bất thường mà anh ấy hay gặp trước đây.
- **Kiểm thử viên B** áp dụng trước các kỹ thuật hộp đen có hệ thống (EP, BVA, Decision Table) để bao phủ toàn bộ quy tắc tính toán trong tài liệu đặc tả, sau đó dành thêm thời gian cuối cùng để áp dụng **Error Guessing** kiểm tra các tình huống ngoại lệ đặc thù.

Phân tích **2 rủi ro lớn** trong cách làm của **Kiểm thử viên A** khi chỉ dựa hoàn toàn vào **Error Guessing** mà bỏ qua các kỹ thuật kiểm thử có hệ thống. Giải thích tại sao cách làm kết hợp của **Kiểm thử viên B** lại là chuẩn mực thực hành tốt nhất theo giáo trình **ISTQB Foundation Level**.

---

Việc **Kiểm thử viên A** bỏ qua hoàn toàn các kỹ thuật kiểm thử hộp đen có hệ thống (như Phân vùng tương đương, Bảng quyết định) và chỉ dựa vào **Error Guessing** gây ra hai rủi ro nghiêm trọng:

1. **Rủi ro bỏ sót các quy tắc nghiệp vụ cốt lõi và thiếu độ bao phủ có hệ thống (Coverage Gaps):** Tính năng *"Tính mức chi trả bảo hiểm theo nhóm đối tượng và hạng bệnh viện"* có rất nhiều tổ hợp điều kiện logic chặt chẽ (ví dụ: đối tượng hộ nghèo, người có công, tuyến trung ương, tuyến huyện, trái tuyến, đúng tuyến...). Trí nhớ và trực giác con người không thể bao quát hết toàn bộ ma trận tổ hợp này. Nếu không lập **Bảng quyết định (Decision Table)** hay **Phân vùng tương đương (EP)**, kiểm thử viên rất dễ tìm ra được vài lỗi khó nhưng lại bỏ sót một lỗi tính sai tỷ lệ chi trả ở một nhóm đối tượng cơ bản.

2. **Không thể đo lường, kiểm chứng độ bao phủ và khó kế thừa (Lack of Measurability & Traceability):** **Error Guessing** không cung cấp một tiêu chuẩn đo lường độ bao phủ khách quan (không thể chứng minh với Quản lý dự án hay Khách hàng rằng *100% quy tắc trong đặc tả đã được kiểm thử*). Ngoài ra, chất lượng kiểm thử bị phụ thuộc hoàn toàn vào kinh nghiệm chủ quan của cá nhân Kiểm thử viên A; nếu anh ấy nghỉ phép hoặc chuyển dự án, người khác không thể kế thừa hay tái lập lại quy trình kiểm thử một cách nhất quán.

Lý do cách làm kết hợp của Kiểm thử viên B là chuẩn mực theo ISTQB Foundation Level: các nhóm kỹ thuật kiểm thử (**Black-box**, **White-box** và **Experience-based**) không loại trừ nhau mà có vai trò **bổ trợ lẫn nhau**:

- **Các kỹ thuật hộp đen có hệ thống (EP, BVA, Decision Table)** đóng vai trò là **khung xương nền tảng**, đảm bảo toàn bộ yêu cầu nghiệp vụ, các mốc biên và mọi tổ hợp điều kiện trong tài liệu đặc tả đều được bao phủ một cách khoa học, có thể đo lường và truy vết rõ ràng qua **RTM**.
- **Kỹ thuật dựa trên kinh nghiệm (Error Guessing)** đóng vai trò là **lớp bảo vệ nâng cao**, giúp kiểm thử viên khai thác trực giác và kinh nghiệm thực chiến để phát hiện những lỗ hổng tinh vi, những tình huống sử dụng bất thường hoặc những sai lầm lập trình mà tài liệu đặc tả thường không ghi rõ.

Sự kết hợp tuần tự của **Kiểm thử viên B** (có hệ thống trước, đoán lỗi bổ sung sau) giúp tối ưu hóa cả **độ rộng bao phủ yêu cầu** lẫn **độ sâu phát hiện khiếm khuyết**, đạt hiệu quả chất lượng cao nhất cho dự án.

### Exploratory Testing

#### Nền tảng Giao hàng Siêu tốc & Ví Tài xế FlashShip

Bạn là Kiểm thử viên tham gia dự án phát triển *FlashShip* — một ứng dụng giao hàng siêu tốc và giao đồ ăn theo thời gian thực (gồm Ứng dụng Tài xế trên Android/iOS kết nối với Hệ thống Điều phối Trung tâm và Dịch vụ Ví Tài chính).

Đội ngũ phát triển vừa hoàn thành tính năng mới: "Ghép đơn thông minh (Auto-Batching tối đa 2 đơn hàng cùng tuyến) kết hợp Kiểm soát hạn mức Ví Thu Hộ (COD Wallet Limit)" để kịp ra mắt cho chiến dịch khuyến mãi lớn vào cuối tuần.

**Cơ chế Ví Ký Quỹ và Hạn mức Thu hộ (COD):**

- Mỗi tài xế có một Ví Ký Quỹ (tiền tài xế nạp trước để bảo lãnh) và một Ví Thu Hộ COD (ghi nhận tổng số tiền mặt tài xế đang thu hộ từ khách hàng nhưng chưa nộp về công ty).
- Quy tắc an toàn tài chính: Tổng giá trị COD của tất cả các đơn hàng đang nhận xử lý cộng với số dư Ví Thu Hộ hiện tại không được vượt quá số dư Ví Ký Quỹ của tài xế.

**Cơ chế Ghép đơn tự động (Auto-Batching):**

- Khi tài xế đang giao Đơn hàng 1 (ví dụ: đã nhận đơn, giá trị COD là `600.000 VNĐ`, Ví Ký Quỹ của tài xế có `1.000.000 VNĐ`), nếu phát sinh Đơn hàng 2 nằm trên cùng trục đường di chuyển, hệ thống điều phối có thể gửi lời mời ghép đơn (tự động nhận hoặc cho tài xế `15 giây` bấm chấp nhận tùy cấu hình khu vực).
- Khi ghép đơn thành công, phí giao hàng của Đơn 2 được giảm `20%` cho khách hàng, và tài xế được cộng thêm khoản thưởng ghép đơn `10.000 VNĐ` vào Ví Thu Nhập nếu hoàn thành đúng thời gian cam kết cho cả hai đơn.

**Các biến cố thực tế phát sinh ngoài đường:**

- Tài xế di chuyển vào hầm chung cư hoặc khu vực sóng yếu (mất kết nối Internet tạm thời) đúng khoảnh khắc bấm xác nhận *"Đã thu tiền COD & Hoàn tất đơn hàng"*.
- Khi tài xế đã lấy hàng của cả Đơn 1 và Đơn 2, khách hàng đặt Đơn 2 bất ngờ bấm hủy đơn trên ứng dụng khách, hoặc yêu cầu đổi phương thức thanh toán tại cửa từ Tiền mặt (COD) sang Quét mã QR chuyển khoản.
- Tài xế gạt nút *"Tạm nghỉ nhận đơn mới"* ngay tại thời điểm hệ thống điều phối đang đẩy gói tin ghép Đơn 2 xuống thiết bị.

**Tình trạng tài liệu & Áp lực dự án:**

- Do triển khai gấp cho chiến dịch cuối tuần, tài liệu từ Product Owner chỉ là một bản mô tả ngắn gọn dài khoảng 1 trang, tập trung vào luồng ghép đơn thành công cơ bản. Các tương tác giữa ứng dụng di động (lưu trạng thái cục bộ khi mất mạng), dịch vụ điều phối đơn và dịch vụ ví tiền chưa có tài liệu đặc tả chi tiết đầy đủ. Thời gian kiểm thử còn lại trước khi phát hành chỉ là `1,5 ngày`.

1. Dựa trên bối cảnh của dự án *FlashShip*, hãy phân tích 3 lý do cốt lõi giải thích tại sao việc áp dụng **Exploratory Testing** theo mô hình **Session-Based Test Management (SBTM)** lại phù hợp và hiệu quả hơn so với việc dành toàn bộ thời gian còn lại để viết tài liệu kịch bản chi tiết truyền thống (Scripted Test Cases).

2. Hãy xây dựng 3 Test Charters hoàn chỉnh (theo cấu trúc *Explore [Khu vực/Mục tiêu] — With [Dữ liệu/Công cụ/Điều kiện] — To discover [Rủi ro/Vấn đề cần tìm]*) cho `3` phiên kiểm thử thăm dò (mỗi phiên kéo dài `90 phút`), bao phủ 3 nhóm rủi ro trọng yếu của hệ thống *FlashShip*:

- Test Charter 1: Tập trung vào sự tương tác giữa Ghép đơn tự động và Hạn mức Ví Ký Quỹ / Ví Thu Hộ COD.
- Test Charter 2: Tập trung vào Trạng thái mạng không ổn định (mất mạng/chập chờn) và gián đoạn ứng dụng di động trong quá trình giao đơn ghép.
- Test Charter 3: Tập trung vào Biến động trạng thái đơn hàng giữa chừng (khách hủy 1 trong 2 đơn, đổi phương thức thanh toán COD sang QR, tài xế bật tắt trạng thái hoạt động).

3. Chọn Test Charter 1 hoặc Test Charter 2 mà bạn vừa thiết kế ở Nhiệm vụ 2, sau đó mô phỏng quá trình tư duy khám phá thực tế của bạn bằng cách đề xuất 5 kịch bản thăm dò cụ thể. Với mỗi kịch bản, hãy trình bày rõ:

- Thiết lập dữ liệu/Trạng thái ban đầu.
- Hành động khám phá và biến cố tác động.
- Dấu hiệu bất thường hoặc lỗi nghiêm trọng cần quan sát (trên giao diện App Tài xế, thông báo đẩy và dữ liệu Ví/Đơn hàng ở máy chủ).

4. Giả sử bạn vừa hoàn thành phiên kiểm thử `90 phút` cho Test Charter 1. Hãy thiết kế một mẫu Session Sheet (Bản ghi phiên kiểm thử) hoàn chỉnh (điền đầy đủ dữ liệu giả định hợp lý cho phiên vừa chạy) gồm các phần tiêu chuẩn của SBTM:

- Thông tin chung của phiên (Tên Charter, Người kiểm thử, Thời lượng phiên, Môi trường/Phiên bản ứng dụng).
- Test Notes/Coverage: Những khu vực và luồng nghiệp vụ đã khám phá.
- Bugs/Defects Found: Tóm tắt các lỗi nghi ngờ hoặc đã tái hiện được.
- Issues/Questions: Các điểm mơ hồ về quy tắc nghiệp vụ phát hiện trong lúc thăm dò cần xác nhận lại với PO/Dev.
- Phân bổ thời gian TBS (%) (tổng cộng `100%`).

---

::: info INFO
Exploratory Testing (Kiểm thử thăm dò) là một cách tiếp cận kiểm thử trong đó kiểm thử viên thiết kế và thực thi các bài kiểm thử một cách linh hoạt, đồng thời học hỏi về hệ thống trong suốt quá trình tương tác, sử dụng thông tin thu được từ các bước kiểm thử trước để định hướng ngay lập tức cho các bước kiểm thử tiếp theo.

**Khi nào nên áp dụng Exploratory Testing:**

- Tài liệu đặc tả yêu cầu thiếu sót, lỗi thời hoặc không mô tả hết các tình huống tương tác thực tế.
- Áp lực thời gian cao, cần nhanh chóng đánh giá chất lượng và tìm ra các rủi ro nghiêm trọng nhất.
- Dùng để bổ trợ cho các kỹ thuật kiểm thử có kịch bản sẵn (Scripted Testing), đặc biệt ở các luồng nghiệp vụ phức tạp, giao diện người dùng đa trạng thái hoặc tích hợp nhiều dịch vụ.

**Quản lý kiểm thử dựa trên phiên — Session-Based Test Management (SBTM):** Để Exploratory Testing không biến thành việc bấm thử ngẫu hứng, thiếu kiểm soát và khó báo cáo, ISTQB khuyến nghị tổ chức hoạt động này theo SBTM với các thành phần cốt lõi:

- Test Charter (Hiến chương kiểm thử): Bản định hướng mục tiêu ngắn gọn cho một phiên kiểm thử, thường viết theo cấu trúc:

> Khám phá (Explore) `[Đối tượng/Khu vực chức năng]` với (With) `[Công cụ/Dữ liệu/Điều kiện môi trường]` để phát hiện (To discover) `[Rủi ro/Thông tin chất lượng/Khiếm khuyết tiềm ẩn]`.

- Time-boxing (Giới hạn thời gian phiên): Mỗi phiên kiểm thử thăm dò diễn ra liên tục trong một khung thời gian cố định (thường từ `60` đến `120` phút), không bị ngắt quãng bởi họp hành hay công việc khác.
- Session Notes & Debriefing (Ghi chép phiên và Thảo luận tổng kết): Kiểm thử viên ghi lại những gì đã khám phá, các lỗi phát hiện được, các câu hỏi nghi vấn chưa rõ quy tắc và tỷ lệ phân bổ thời gian (TBS: *Test Design & Execution*, *Bug Investigation & Reporting*, *Session Setup*), sau đó trao đổi tổng kết với Test Lead.

**Các quy tắc gợi mở (Heuristics) thường dùng khi thăm dò hệ thống phức tạp:**

- Biến đổi trạng thái (State & Lifecycle): Đang xử lý giữa chừng thì hủy, quay lại, tạm dừng, chuyển đổi vai trò hoặc nhận sự kiện bất đồng bộ từ bên ngoài.
- Gián đoạn môi trường & Hạ tầng (Interruptions & Environment): Mất mạng đột ngột, mạng chập chờn, chuyển đổi Wi-Fi sang 4G, tắt/mở GPS, ứng dụng chạy ngầm quá lâu, pin yếu.
- Tính nhất quán dữ liệu & Tiền tệ (Data & Financial Integrity): Giới hạn ngưỡng ví, làm tròn số, cộng/trừ đồng thời nhiều giao dịch, đối soát giữa ứng dụng di động và máy chủ trung tâm.
:::

1. Trong bối cảnh của dự án *FlashShip*, việc áp dụng **Exploratory Testing** theo mô hình **Session-Based Test Management (SBTM)** mang lại hiệu quả vượt trội so với việc dành toàn bộ thời gian viết kịch bản chi tiết truyền thống (**Scripted Testing**) dựa trên 3 lý do cốt lõi sau:

**Tài liệu đặc tả thiếu đầy đủ và không bao quát được tương tác liên hệ thống (Incomplete Test Basis):**

- Scripted Testing đòi hỏi một cơ sở kiểm thử (Test Basis) tương đối đầy đủ và ổn định để thiết kế chi tiết từng bước và kết quả kỳ vọng trước khi thực thi.
- Tại *FlashShip*, tài liệu từ Product Owner chỉ dài khoảng 1 trang và chủ yếu mô tả luồng ghép đơn thành công cơ bản, hoàn toàn thiếu đặc tả về cơ chế lưu trữ cục bộ (Local Cache) trên điện thoại khi mất mạng hay cách đồng bộ trạng thái giữa Ứng dụng Tài xế, Hệ thống Điều phối và Dịch vụ Ví Tài chính. Exploratory Testing cho phép kiểm thử viên vừa tương tác trực tiếp với hệ thống để học cách vận hành thực tế, vừa thiết kế và thực thi ngay các tình huống kiểm thử tiếp theo dựa trên phản hồi quan sát được.

**Áp lực thời gian phát hành gấp rút (`1,5 ngày`) đòi hỏi tối ưu tốc độ phát hiện rủi ro cao:**

- Nếu dành phần lớn trong `1,5 ngày` để viết hàng trăm Test Case chi tiết theo cách truyền thống, đội ngũ sẽ không còn đủ thời gian thực thi, điều tra lỗi và kiểm thử lại trước chiến dịch cuối tuần.
- Khi tổ chức theo SBTM với các phiên có khung thời gian cố định (Time-boxed Sessions, mỗi phiên `90 phút`), kiểm thử viên có thể đi thẳng vào các khu vực rủi ro nghiêm trọng nhất (thất thoát tiền thu hộ COD, lỗi đồng bộ khi mất mạng, xung đột hủy đơn) để phát hiện sớm những lỗi chặn phát hành (Blocker/Critical).

**Bản chất hệ thống thời gian thực, đa trạng thái và nhiều biến cố ngoại cảnh khó dự đoán hết từ trước:**

- Các sự cố giao hàng thực tế (tài xế vào hầm chung cư mất mạng ngay giây bấm hoàn tất, khách đổi từ COD sang mã QR tại cửa, hoặc tài xế gạt nút tạm nghỉ đúng lúc máy chủ đẩy đơn ghép) tạo ra những tổ hợp trạng thái bất đồng bộ và lỗi tranh chấp (**Race Conditions**) rất khó hình dung trọn vẹn trên giấy.
- **Exploratory Testing** phát huy tối đa tư duy phản xạ và các quy tắc gợi mở (Heuristics) để liên tục bẻ lái kịch bản khi phát hiện dấu hiệu bất thường. Đồng thời, khuôn khổ SBTM (có Test Charter, Session Notes và Debriefing) đảm bảo hoạt động kiểm thử vẫn có mục tiêu rõ ràng, kiểm soát được phạm vi và báo cáo minh bạch cho Quản lý dự án thay vì bấm thử ngẫu hứng (Ad-hoc Testing).

2. Mỗi phiên kiểm thử thăm dò được thiết lập thời lượng cố định là `90 phút`, bám sát cấu trúc chuẩn **Explore — With — To discover**:

**Test Charter 1: Tương tác giữa Ghép đơn tự động và Hạn mức Ví Ký Quỹ/Ví Thu Hộ COD**

- Thời lượng phiên: `90 phút` (Time-boxed).
- Khám phá (Explore): Cơ chế Ghép đơn tự động (Auto-Batching tối đa 2 đơn) kết hợp logic kiểm soát Hạn mức Ví Ký Quỹ, Ví Thu Hộ COD và Ví Thu Nhập của tài xế.
- Với (With): Các tài khoản tài xế được thiết lập số dư Ví Ký Quỹ và Ví Thu Hộ COD ở nhiều mức khác nhau (đặc biệt là các mốc sát ngưỡng hạn mức), các đơn hàng có giá trị COD đa dạng, chế độ tự động nhận đơn so với chế độ đếm ngược `15 giây`, cùng quyền quan sát dữ liệu Ví/Đơn hàng trên công cụ quản trị hoặc log API.
- Để phát hiện (To discover): Các lỗi vượt hạn mức bảo lãnh tài chính khi ghép đơn, lỗi bỏ sót số dư Ví Thu Hộ hiện hữu trong phép tính kiểm tra hạn mức, lỗi cộng sai tiền thưởng ghép đơn `10.000 VNĐ`, áp sai mức giảm `20%` phí giao hàng của Đơn 2, hoặc lỗi khóa oan hạn mức ví khi tài xế từ chối/bỏ lỡ lời mời ghép đơn.

**Test Charter 2: Mạng không ổn định và Gián đoạn ứng dụng di động khi giao đơn ghép**

- Thời lượng phiên: `90 phút` (Time-boxed).
- Khám phá (Explore): Độ ổn định dữ liệu và luồng thao tác nhận đơn ghép, lấy hàng, thu tiền COD và hoàn tất giao hàng trên Ứng dụng Tài xế (Android và iOS).
- Với (With): Các điều kiện hạ tầng gián đoạn thực tế bao gồm bật/tắt chế độ máy bay (ngắt mạng đột ngột), giả lập mạng chập chờn tốc độ chậm (Network Throttling 2G/3G yếu), chuyển đổi đột ngột từ Wi-Fi sang 4G/5G, tắt/mở GPS, đưa ứng dụng xuống chạy nền (Background) quá lâu hoặc đóng cưỡng bức ứng dụng (Force Close) giữa thao tác xác nhận.
- Để phát hiện (To discover): Các lỗi mất đồng bộ trạng thái đơn hàng giữa thiết bị di động và Hệ thống Điều phối, lỗi ghi nhận trùng lặp giao dịch COD vào Ví Thu Hộ (tạo bản ghi kép khi bấm lại lúc mạng yếu), lỗi mất trạng thái thao tác đang lưu cục bộ (Local Cache), hoặc lỗi treo giao diện không thể hoàn tất đơn khi kết nối mạng khôi phục.

**Test Charter 3: Biến động trạng thái đơn hàng giữa chừng và Xung đột điều phối**

- Thời lượng phiên: `90 phút` (Time-boxed).
- Khám phá (Explore): Quá trình xử lý thay đổi vòng đời đơn hàng và đồng bộ trạng thái giữa Ứng dụng Tài xế, Ứng dụng Khách hàng và Hệ thống Điều phối Trung tâm khi đang vận hành cụm 2 đơn ghép.
- Với (With): Các tình huống tác động bất ngờ từ nhiều phía như khách hàng hủy Đơn 1 hoặc Đơn 2 sau khi tài xế đã nhận/lấy hàng, khách yêu cầu đổi phương thức thanh toán từ Tiền mặt (COD) sang Quét mã QR chuyển khoản ngay tại cửa giao hàng, và tài xế gạt nút *"Tạm nghỉ nhận đơn mới"* đúng khoảnh khắc máy chủ gửi gói tin mời ghép Đơn 2.
- Để phát hiện (To discover): Các lỗi không giải phóng hoặc giải phóng sai hạn mức Ví Thu Hộ khi đơn bị hủy hoặc chuyển sang QR, lỗi tính sai điều kiện nhận thưởng ghép đơn `10.000 VNĐ` khi cụm ghép bị tách còn 1 đơn, lỗi xung đột trạng thái khiến hệ thống vẫn ép ghép đơn dù tài xế đã tạm nghỉ, hoặc lỗi hiển thị sai số tiền mặt cần thu trên màn hình tài xế.

3. Chọn Test Charter 1 (*Tương tác giữa Ghép đơn tự động và Hạn mức Ví Ký Quỹ/Ví Thu Hộ COD*) để mô phỏng quá trình thăm dò chuyên sâu với 5 kịch bản cụ thể dưới đây:

**Kịch bản 1: Kiểm tra phép tính cộng dồn Ví Thu Hộ hiện hữu tại ngưỡng biên Ví Ký Quỹ**

- Thiết lập dữ liệu/Trạng thái ban đầu: Tài khoản tài xế có Ví Ký Quỹ = `1.000.000 VNĐ`, Ví Thu Hộ COD hiện tại = `200.000 VNĐ` (tiền mặt đã thu từ các đơn trước nhưng chưa nộp về công ty). Tài xế đang giao Đơn 1 có giá trị COD = `600.000 VNĐ`. Như vậy tổng giá trị đang chiếm dụng hạn mức là `200.000 + 600.000 = 800.000 VNĐ`, dư địa hạn mức còn lại đúng `200.000 VNĐ`.
- Hành động khám phá và biến cố tác động: Tạo hai tình huống đẩy đơn cùng tuyến liên tiếp:
  - *Tình huống A:* Đẩy Đơn 2 có giá trị COD = `200.000 VNĐ` (tổng vừa khít `1.000.000 VNĐ`).
  - *Tình huống B:* Đẩy Đơn 2 có giá trị COD = `250.000 VNĐ` (tổng là `1.050.000 VNĐ`, vượt Ví Ký Quỹ `50.000 VNĐ`).
- Dấu hiệu bất thường hoặc lỗi nghiêm trọng cần quan sát: Kiểm tra xem lập trình viên có mắc lỗi kinh điển là chỉ tính `COD Đơn 1 + COD Đơn 2` (`600.000 + 250.000 = 850.000 VNĐ`, nhỏ hơn `1.000.000 VNĐ`) mà quên cộng số dư Ví Thu Hộ `200.000 VNĐ` hay không. Nếu Tình huống B vẫn gửi lời mời hoặc tự động ghép Đơn 2, đó là lỗi nghiêm trọng gây vượt trần bảo lãnh tài chính. Ngược lại, ở Tình huống A, kiểm tra xem phép so sánh biên (`nhỏ hơn hoặc bằng`) có bị viết nhầm thành `nhỏ hơn` khiến hệ thống từ chối sai đơn vừa khít hạn mức hay không.

**Kịch bản 2: Biến động giảm số dư Ví Ký Quỹ trong khoảng thời gian đếm ngược `15 giây`**

- Thiết lập dữ liệu/Trạng thái ban đầu: Tài xế có Ví Ký Quỹ = `1.000.000 VNĐ`, Ví Thu Hộ = `0 VNĐ`, đang giao Đơn 1 có COD = `600.000 VNĐ` (dư địa còn `400.000 VNĐ`). Khu vực áp dụng chế độ tài xế có `15 giây` bấm chấp nhận Đơn 2.
- Hành động khám phá và biến cố tác động: Hệ thống điều phối gửi lời mời ghép Đơn 2 có COD = `350.000 VNĐ`. Ngay khi đồng hồ đếm ngược `15 giây` đang chạy (chưa bấm nhận), thực hiện tác động làm giảm số dư Ví Ký Quỹ xuống còn `800.000 VNĐ` (ví dụ: hệ thống trừ tự động một khoản phí/điều chỉnh hoặc tài xế rút bớt ký quỹ trên một thiết bị khác), sau đó ở giây thứ `13`, tài xế bấm "Chấp nhận" Đơn 2.
- Dấu hiệu bất thường hoặc lỗi nghiêm trọng cần quan sát: Quan sát xem máy chủ có thực hiện kiểm tra lại hạn mức ví (Re-validation) tại thời điểm tài xế bấm "Chấp nhận" hay không, hay chỉ kiểm tra một lần duy nhất lúc đẩy lời mời. Nếu hệ thống vẫn cho nhận Đơn 2 (tổng COD `950.000 VNĐ` lớn hơn Ví Ký Quỹ mới `800.000 VNĐ`), hệ thống đang tồn tại lỗ hổng tranh chấp trạng thái tài chính (TOCTOU — Time-of-Check to Time-of-Use).

**Kịch bản 3: Ghép tiếp Đơn 3 sau khi hoàn tất giao Đơn 1 trong cụm ghép (Nghĩa vụ COD chưa giải phóng)**

- Thiết lập dữ liệu/Trạng thái ban đầu: Tài xế có Ví Ký Quỹ = `1.000.000 VNĐ`, Ví Thu Hộ = `0 VNĐ`. Tài xế đang giao cụm ghép gồm Đơn 1 (COD = `400.000 VNĐ`) và Đơn 2 (COD = `300.000 VNĐ`). Tổng chiếm dụng = `700.000 VNĐ`, dư địa còn `300.000 VNĐ`.
- Hành động khám phá và biến cố tác động:
  - Bước 1: Khi đang giữ đủ 2 đơn, thử tạo thêm một đơn mới cùng tuyến có COD = `200.000 VNĐ` để kiểm tra giới hạn tối đa `2` đơn đồng thời.
  - Bước 2: Cho tài xế bấm hoàn tất giao Đơn 1 và xác nhận đã thu `400.000 VNĐ` tiền mặt (lúc này tài xế chỉ còn đang giao 1 đơn là Đơn 2, nhưng `400.000 VNĐ` đã chuyển vào Ví Thu Hộ COD chứ tài xế chưa nộp về công ty). Ngay sau đó, hệ thống phát sinh Đơn 3 cùng tuyến với Đơn 2 có COD = `500.000 VNĐ` (lớn hơn dư địa thực tế `300.000 VNĐ`, nhưng nếu chỉ cộng Đơn 2 + Đơn 3 thì mới là `800.000 VNĐ`).
- Dấu hiệu bất thường hoặc lỗi nghiêm trọng cần quan sát:
  - Ở Bước 1: Đảm bảo hệ thống không bao giờ ghép vượt quá `2` đơn đang hoạt động cùng lúc.
  - Ở Bước 2: Kiểm tra xem khi hoàn tất Đơn 1, hệ thống có chuyển chính xác `400.000 VNĐ` từ trạng thái "COD đơn đang giao" sang "Số dư Ví Thu Hộ COD" ngay lập tức hay không. Nếu tồn tại độ trễ cập nhật hoặc hệ thống hiểu nhầm rằng hoàn tất Đơn 1 sẽ giải phóng ngay `400.000 VNĐ` hạn mức, tài xế sẽ bị ghép nhầm Đơn 3 (`500.000 VNĐ`) làm tổng rủi ro tiền mặt vọt lên `1.200.000 VNĐ`.

**Kịch bản 4: Kiểm tra điều kiện cộng thưởng ghép đơn `10.000 VNĐ` và giảm `20%` phí giao hàng khi trễ cam kết một phần**

- Thiết lập dữ liệu/Trạng thái ban đầu: Tài xế nhận thành công cụm ghép gồm Đơn 1 (phí giao hàng gốc `30.000 VNĐ`, cam kết giao lúc `12:30`) và Đơn 2 (phí giao hàng gốc `25.000 VNĐ`, sau giảm `20%` còn `20.000 VNĐ`, cam kết giao lúc `12:45`). Số dư Ví Thu Nhập ban đầu của tài xế là `100.000 VNĐ`.
- Hành động khám phá và biến cố tác động: Cho tài xế hoàn tất giao Đơn 1 đúng giờ (`12:25`), nhưng cố tình hoàn tất giao Đơn 2 trễ `1 phút` so với thời gian cam kết (`12:46`). Sau đó tiếp tục thử kịch bản đảo ngược: Đơn 1 trễ `1 phút`, Đơn 2 đúng giờ.
- Dấu hiệu bất thường hoặc lỗi nghiêm trọng cần quan sát:
  - Kiểm tra lịch sử biến động Ví Thu Nhập của tài xế trên cả App và máy chủ: vì quy tắc yêu cầu hoàn thành đúng thời gian cam kết cho cả hai đơn, tài xế không được nhận thưởng `10.000 VNĐ` trong cả hai trường hợp trên.
  - Kiểm tra xem ứng dụng có hiển thị thông báo giải thích rõ lý do không được thưởng hay không, đồng thời xác minh số tiền phí giao hàng thu của khách hàng Đơn 2 vẫn giữ nguyên mức đã giảm `20%` (`20.000 VNĐ`) chứ không bị tính ngược lại giá gốc.

**Kịch bản 5: Tranh chấp ranh giới ở giây thứ `0` của đồng hồ đếm ngược `15 giây` và thao tác bấm đúp**

- Thiết lập dữ liệu/Trạng thái ban đầu: Tài xế đang giao Đơn 1, nhận được cửa sổ bật lên (Pop-up) mời ghép Đơn 2 với đồng hồ đếm ngược `15 giây`. Số dư khả dụng trong Ví Ký Quỹ đủ để nhận Đơn 2.
- Hành động khám phá và biến cố tác động: Chờ đến đúng khoảnh khắc đồng hồ đếm ngược chuyển từ `01` sang `00` (hoặc lệch giờ nhẹ giữa đồng hồ điện thoại và máy chủ), tài xế bấm liên tiếp `2 - 3` lần vào nút "Chấp nhận".
- Dấu hiệu bất thường hoặc lỗi nghiêm trọng cần quan sát:
  - Quan sát thông báo đẩy, danh sách đơn đang giao trên App và bản ghi trạng thái đơn trên Hệ thống Điều phối: liệu Đơn 2 có rơi vào tình trạng máy chủ đã chuyển cho tài xế khác do hết giờ nhưng App tài xế này vẫn hiện thông báo thành công (hoặc ngược lại) hay không.
  - Đặc biệt kiểm tra Dịch vụ Ví: nếu hệ thống có cơ chế tạm khóa (Hold/Lock) hạn mức COD của Đơn 2 khi đẩy lời mời, hãy kiểm tra xem khoản tạm khóa đó có được giải phóng ngay lập tức khi hết `15 giây` hay bị treo vĩnh viễn làm giảm oan hạn mức nhận đơn của tài xế.

4. Mẫu Ghi chép phiên kiểm thử (Session Sheet) chuẩn SBTM. Dưới đây là bản ghi phiên kiểm thử hoàn chỉnh sau khi kết thúc phiên `90 phút` cho Test Charter 1:

**Thông tin chung của phiên (Session Header)**

| Trường thông tin | Nội dung ghi nhận |
| --- | --- |
| Mã phiên/Charter ID | `SBTM-FS-001` (Thuộc Test Charter 1: Ghép đơn tự động & Hạn mức Ví Ký Quỹ/COD) |
| Người kiểm thử (Tester) | Nguyễn Văn A (QA Engineer) |
| Thời gian thực hiện | `14:00 - 15:30` (Thời lượng chuẩn: `90 phút`, thực hiện liên tục không gián đoạn) |
| Môi trường & Phiên bản | Môi trường Staging; App Tài xế Android 14 (`v3.4.0-rc2`), App Khách hàng (`v3.4.0-rc2`), Dispatch Service (`v2.18.1`), Wallet Service (`v2.14.0`) |
| Công cụ hỗ trợ | Công cụ quản trị nội bộ (Admin Portal xem số dư Ví/Đơn hàng), Charles Proxy (quan sát API request/response) |

**Nhật ký khám phá và Phạm vi đã kiểm thử (Test Notes/Coverage):**

Đã thiết lập và kiểm thử:

- Tạo 3 tài khoản tài xế thử nghiệm với các mức Ví Ký Quỹ `1.000.000 VNĐ`, `500.000 VNĐ` và trạng thái Ví Thu Hộ có sẵn (`0 VNĐ`, `200.000 VNĐ`).
- Kiểm thử ghép đơn tự động và chế độ đếm ngược `15 giây` trên cùng tuyến đường giả lập GPS.
- Đã chạy hết các tình huống: ghép đơn tại biên hạn mức, giảm số dư ký quỹ trong khi đếm ngược `15 giây`, hoàn tất Đơn 1 COD rồi ghép tiếp Đơn 3, giao đúng/trễ cam kết một trong hai đơn, và bấm chấp nhận đúng ranh giới giây thứ `0`.

Khu vực đạt kết quả tốt:

- Cơ chế giảm `20%` phí giao hàng cho Đơn 2 hiển thị và tính toán nhất quán giữa App Khách hàng và App Tài xế.
- Hệ thống chặn chính xác không ghép Đơn 3 khi tài xế đang đồng thời giữ 2 đơn chưa giao.
- Khi tài xế giao đúng giờ cả 2 đơn ghép, Ví Thu Nhập được cộng đúng `10.000 VNĐ` và ghi nhận rõ lịch sử giao dịch.

**Danh sách lỗi phát hiện được (Bugs/Defects Found)**

`BUG-FS-101` (Mức độ nghiêm trọng: Critical — Nghiêm trọng nhất):

- *Mô tả:* Khi tính toán điều kiện ghép Đơn 2, Dịch vụ Điều phối chỉ cộng `COD Đơn 1 + COD Đơn 2` mà bỏ qua số dư Ví Thu Hộ COD hiện tại của tài xế.
- *Tái hiện:* Tài xế có Ví Ký Quỹ `1.000.000 VNĐ`, Ví Thu Hộ `200.000 VNĐ`, đang giao Đơn 1 (`600.000 VNĐ`). Hệ thống vẫn đẩy và cho phép ghép Đơn 2 (`250.000 VNĐ`), nâng tổng nghĩa vụ COD lên `1.050.000 VNĐ` (vượt Ví Ký Quỹ `50.000 VNĐ`).
- *Trạng thái:* Đã chụp log API từ Charles Proxy và ghi nhận lên hệ thống quản lý lỗi (Jira) cho đội Backend Wallet/Dispatch.

`BUG-FS-102` (Mức độ nghiêm trọng: High — Cao):

- *Mô tả:* Hệ thống vẫn cộng khoản thưởng ghép đơn `10.000 VNĐ` vào Ví Thu Nhập khi tài xế giao Đơn 1 đúng giờ nhưng giao Đơn 2 trễ `2 phút` so với thời gian cam kết (kiểm tra sơ bộ qua log cho thấy hệ thống chỉ kiểm tra thời gian hoàn tất của Đơn 1 để kích hoạt thưởng).

`BUG-FS-103` (Mức độ nghiêm trọng: Medium — Trung bình):

- *Mô tả:* Khi tài xế bấm "Chấp nhận" Đơn 2 đúng lúc đồng hồ đếm ngược chuyển về `00` (gửi yêu cầu trễ khoảng `0,5 giây` so với máy chủ), máy chủ trả mã lỗi hết hạn `409 Conflict` và điều phối đơn cho tài xế khác, nhưng trên App Tài xế lại hiển thị thông báo chung chung *"Lỗi kết nối mạng"* thay vì báo lời mời đã hết hạn, đồng thời phải khởi động lại App mới mất màn hình chờ.

4. Các vấn đề nghi vấn và Câu hỏi cần làm rõ với PO/Dev (Issues/Questions)

- Về quy tắc thưởng ghép đơn khi có đơn bị hủy ngoài ý muốn: Nếu tài xế đã lấy hàng cả 2 đơn và giao Đơn 1 đúng thời gian cam kết, nhưng Đơn 2 bị khách hàng chủ động hủy giữa chừng, tài xế có được hưởng thưởng ghép đơn `10.000 VNĐ` (hoặc hỗ trợ một phần) hay không?
- Về cơ chế tính hạn mức khi phí giao hàng cũng thu bằng tiền mặt: Quy tắc *"Tổng giá trị COD không vượt quá Ví Ký Quỹ"* chỉ tính trên tiền hàng thu hộ hay tính trên tổng tiền mặt tài xế thu của khách (Tiền hàng + Phí giao hàng)?
- Về quy tắc nối đơn sau khi giao xong 1 đơn: Khi tài xế đang giao 2 đơn ghép và hoàn tất Đơn 1 (chỉ còn Đơn 2 đang giao), nghiệp vụ có cho phép ghép liên hoàn thêm Đơn 3 (miễn còn đủ hạn mức Ví Ký Quỹ) hay giới hạn mỗi chu kỳ ghép chỉ gồm tối đa 2 đơn cố định?

5. Phân bổ thời gian phiên theo chuẩn SBTM (TBS Metrics)

| Hạng mục thời gian (TBS) | Tỷ lệ (%) | Thời lượng quy đổi | Ghi chú đánh giá cho buổi Debriefing |
| --- | --- | --- | --- |
| Session Setup *(Thiết lập tài khoản ví, đơn hàng mẫu, cấu hình Proxy)* | `10%` | `9 phút` | Môi trường Staging ổn định, chuẩn bị dữ liệu nhanh gọn. |
| Test Design & Execution *(Thiết kế tình huống trực tiếp và thực thi thăm dò)* | `60%` | `54 phút` | Thời gian khám phá cốt lõi đạt mức tốt, bao phủ đủ các biến thể hạn mức và đếm ngược. |
| Bug Investigation & Reporting *(Điều tra log API, tái hiện lỗi và ghi nhận báo cáo)* | `30%` | `27 phút` | Tỷ lệ điều tra lỗi khá cao do phát hiện 1 lỗi tài chính `Critical` (`BUG-FS-101`) và 1 lỗi tính thưởng `High` (`BUG-FS-102`) cần thu thập đầy đủ bằng chứng API. |
| Tổng cộng | `100%` | `90 phút` | Khuyến nghị: Cần tạm dừng phát hành tính năng cho đến khi sửa và kiểm thử lại lỗi `BUG-FS-101` và `BUG-FS-102`; tổ chức phiên tiếp theo cho Test Charter 2. |
