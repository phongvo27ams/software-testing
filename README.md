# SOFTWARE TESTING

# Software Testing Fundamentals

## Basic Concepts of Software Testing

### Definition of Software Testing and the Importance of Testing

#### Quan niệm sai lầm về phạm vi của Kiểm thử phần mềm

Trong một dự án xây dựng ứng dụng đặt xe công nghệ, đội ngũ phát triển (Developer) đang trong giai đoạn viết tài liệu đặc tả yêu cầu (SRS) và thiết kế giao diện (UI/UX). Bạn là một Kiểm thử viên (Tester) mới gia nhập dự án. Quản lý dự án (PM) nói với bạn rằng: "Hiện tại lập trình viên chưa viết xong dòng code nào cả, bạn cứ nghỉ ngơi hoặc đọc tài liệu cho biết, tháng sau có bản dựng (Build) rồi mới bắt đầu công việc kiểm thử."

Yêu cầu:

1. Dựa trên định nghĩa toàn diện về Kiểm thử phần mềm, phát biểu của Quản lý dự án đang bỏ sót mảng hoạt động nào của kiểm thử?
2. Nếu bạn đồng ý với đề xuất của Quản lý dự án và chỉ bắt đầu làm việc khi đã có phần mềm chạy được, những rủi ro gì có thể xảy ra cho dự án? Hãy liệt kê ít nhất 3 hoạt động cụ thể bạn có thể thực hiện ngay tại thời điểm hiện tại để đóng góp vào chất lượng sản phẩm.

**LỜI GIẢI CHI TIẾT**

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

**LỜI GIẢI CHI TIẾT**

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

**LỜI GIẢI CHI TIẾT**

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

**LỜI GIẢI CHI TIẾT**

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

**LỜI GIẢI CHI TIẾT**

Lập luận phản biện dựa trên Tâm lý học trong kiểm thử (Psychology of Testing) và tính chất Kiểm thử độc lập (Independence of Testing) trong Chương 1 của giáo trình ISTQB. Con người có xu hướng mắc phải thiên kiến xác nhận (Confirmation Bias) — tức là khó có thể tự nhìn ra sai sót trong chính sản phẩm do mình tạo ra. Ngoài ra, tư duy của lập trình viên là tư duy xây dựng (tập trung vào việc làm cho code chạy được), trong khi tư duy của kiểm thử viên là tư duy phản biện (tập trung vào việc tìm ra các kịch bản ngoại lệ làm hệ thống sụp đổ).

Việc lập trình viên cẩn thận và thực hiện Unit Test kỹ lưỡng là điều vô cùng đáng quý, giúp đảm bảo chất lượng mã nguồn ngay từ cấp độ thành phần. Tuy nhiên, điều đó không thể thay thế hoàn toàn vai trò của đội ngũ Kiểm thử viên (Tester) độc lập. Về mặt tâm lý học, con người luôn tồn tại "thiên kiến xác nhận" — khi tự kiểm tra mã nguồn của chính mình, lập trình viên thường có xu hướng kiểm thử theo đúng những luồng logic mà họ đã lập trình, dẫn đến việc vô tình bỏ qua các trường hợp ngoại lệ hoặc các lỗ hổng phát sinh từ sự hiểu sai yêu cầu nghiệp vụ ban đầu. Hơn nữa, Unit Test chỉ kiểm tra từng hàm hoặc từng mô-đun riêng lẻ một cách cô lập, trong khi phần lớn các lỗi nghiêm trọng lại xuất hiện khi các mô-đun tích hợp với nhau hoặc dưới góc nhìn trải nghiệm tổng thể của người dùng cuối. Sự tham gia của Kiểm thử viên độc lập với góc nhìn khách quan, tư duy phản biện và không bị chi phối bởi giả định của người viết code chính là chốt chặn an toàn cần thiết để đảm bảo sản phẩm thực sự hoàn thiện trước khi đến tay khách hàng.

### Error, Defect (Bug), and Failure

#### Phân tách chuỗi nhân quả từ tình huống thực tế

Bối cảnh 1 (Lĩnh vực Thương mại điện tử): Trong quá trình lập trình chức năng tính phí vận chuyển cho một ứng dụng giao hàng, lập trình viên A làm việc liên tục đến 2 giờ sáng nên bị mất tập trung. Theo tài liệu đặc tả yêu cầu: "Miễn phí vận chuyển cho các đơn hàng có tổng giá trị từ 500.000 VNĐ trở lên (tức là $\ge 500.000$)". Tuy nhiên, lập trình viên A đã gõ nhầm toán tử so sánh trong câu lệnh điều kiện thành `if (orderTotal > 500000)` thay vì `if (orderTotal >= 500000)`. Một tuần sau, khách hàng B đặt một đơn hàng có giá trị đúng bằng 500.000 VNĐ. Khi chuyển sang bước thanh toán, màn hình hiển thị phí vận chuyển là 30.000 VNĐ thay vì 0 VNĐ như chính sách đã công bố.

Bối cảnh 2 (Lĩnh vực Ngân hàng/Tài chính): Khi viết tài liệu đặc tả yêu cầu (SRS) cho tính năng gửi tiết kiệm trực tuyến, Chuyên viên phân tích nghiệp vụ (BA) hiểu nhầm quy định của Ngân hàng Nhà nước nên đã viết rằng: "Lãi suất tiền gửi kỳ hạn 1 tháng là 45%/năm" (thay vì con số thực tế là 4.5%/năm). Lập trình viên đọc tài liệu SRS và viết công thức tính lãi suất chính xác theo con số 45% trong tài liệu. Khi ứng dụng được đưa lên môi trường kiểm thử (Staging), Kiểm thử viên thực hiện giao dịch gửi 100 triệu đồng kỳ hạn 1 tháng và thấy hệ thống tính tiền lãi lên tới 3.750.000 VNĐ/tháng.

Yêu cầu: Với mỗi bối cảnh trên, bạn hãy xác định và chỉ rõ đâu là Error, đâu là Defect (Bug) và đâu là Failure.

**LỜI GIẢI CHI TIẾT**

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

**LỜI GIẢI CHI TIẾT**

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

**LỜI GIẢI CHI TIẾT**

1. Trong phần mềm này CÓ tồn tại Defect, nhưng CHƯA từng xảy ra Failure liên quan đến đoạn code đó. Câu lệnh ghi nhật ký lỗi bị sai cú pháp là một Defect có thật đang nằm trong mã nguồn (do Error của lập trình viên khi gõ phím). Tuy nhiên Failure chỉ xảy ra khi phần mềm được thực thi và luồng chạy đi qua đúng vị trí chứa Defect. Vì điều kiện kích hoạt hàm xử lý ngoại lệ (máy chủ cơ sở dữ liệu ngắt kết nối) chưa bao giờ xảy ra trong 3 năm, đoạn mã lỗi chưa từng được CPU thực thi nên chưa biểu hiện thành Failure. Đây cũng là cơ sở cho Nguyên lý kiểm thử số 7 (Absence-of-errors fallacy - Ngụy biện về việc không có lỗi): Việc phần mềm chạy mượt mà và không biểu hiện lỗi trong quá trình vận hành không đồng nghĩa với việc mã nguồn bên trong nó sạch bóng hoàn toàn các khiếm khuyết.
2. Hiện tượng ứng dụng không tải được dữ liệu trên màn hình người dùng ĐƯỢC COI là một Failure (dưới góc nhìn trải nghiệm dịch vụ của người dùng cuối), nhưng nó KHÔNG bắt nguồn từ một Defect trong mã nguồn hay tài liệu của phần mềm đó. Không phải mọi Failure đều do Defect trong phần mềm gây ra. Các yếu tố tác động từ môi trường bên ngoài — chẳng hạn như sự cố hạ tầng mạng (đứt cáp quang), mất điện trung tâm dữ liệu, hỏng hóc phần cứng vật lý, bức xạ điện từ hoặc lỗi từ hệ thống bên thứ ba — cũng có thể làm phần mềm ngừng hoạt động hoặc trả về kết quả sai lệch so với mong đợi của người dùng, tạo ra một Failure về mặt vận hành.
3. Sai sót viết nhầm 8% thành 10% lúc đầu của lập trình viên vẫn được gọi là một Error (và đoạn mã sai lúc chưa sửa là một Defect tồn tại tạm thời trong quá trình phát triển). Việc lập trình viên tự phát hiện và sửa lỗi ngay trong giai đoạn viết code/kiểm thử đơn vị (Unit Test) có ý nghĩa cực kỳ lớn trong việc tối ưu hóa chi phí phát triển phần mềm. Theo quy luật kinh tế học trong kiểm thử (tương ứng với nguyên lý Early Testing - Kiểm thử sớm), chi phí để sửa một lỗi ngay tại thời điểm lập trình viên vừa gõ xong code gần như bằng 0 (chỉ mất vài giây sửa lại số 10 thành số 8). Nếu lỗi này lọt qua giai đoạn kiểm thử tích hợp, kiểm thử hệ thống và đến tay khách hàng mới phát hiện ra, chi phí để lập báo cáo lỗi, họp phân tích, sửa code, kiểm thử lại toàn bộ hệ thống (Regression Testing), phát hành bản vá và bồi thường chênh lệch thuế cho khách hàng sẽ tăng lên gấp hàng chục, thậm chí hàng trăm lần.

#### Điền khuyết thuật ngữ vào báo cáo chất lượng

Bạn hãy chọn một trong các từ khóa: [Error], [Defect], [Failure] để điền vào các chỗ trống (1) đến (6) trong đoạn văn bản mô tả quy trình phát sinh lỗi dưới đây sao cho chính xác nhất về mặt học thuật:

"Trong một dự án phần mềm, áp lực về mặt thời gian thường khiến đội ngũ phát triển dễ mắc phải các (1) trong quá trình suy nghĩ và thao tác. Khi một lập trình viên hoặc chuyên viên phân tích nghiệp vụ mắc (2), họ sẽ vô tình tạo ra một hoặc nhiều (3) nằm ẩn bên trong mã nguồn hoặc tài liệu đặc tả. Những (4) này có thể nằm im lìm trong suốt một thời gian dài mà không ai hay biết. Chỉ đến khi phần mềm được thực thi và người dùng vô tình kích hoạt đúng vào luồng xử lý chứa (5) đó, hệ thống mới biểu hiện ra hành vi sai lệch so với mong đợi — lúc này, một (6) đã chính thức xảy ra."

**LỜI GIẢI CHI TIẾT**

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

**LỜI GIẢI CHI TIẾT**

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

**LỜI GIẢI CHI TIẾT**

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

**LỜI GIẢI CHI TIẾT**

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

#### Nhận diện và giải mã nguyên lý từ các phát biểu trong dự án

Bối cảnh: Trong quá trình làm việc tại một công ty phần mềm, bạn thường xuyên nghe thấy các đồng nghiệp, Quản lý dự án (PM) hoặc khách hàng đưa ra những phát biểu hoặc đề xuất sau đây:

- Phát biểu A (Khách hàng): "Đội ngũ của các bạn đã kiểm thử suốt 2 tuần và báo cáo không còn lỗi nào nữa. Như vậy tôi có thể hoàn toàn yên tâm rằng phần mềm này đã sạch bóng 100% lỗi và sẽ không bao giờ gặp sự cố khi vận hành thực tế."
- Phát biểu B (Trưởng nhóm kiểm thử): "Thống kê 3 phiên bản gần đây cho thấy 80% số lượng lỗi nghiêm trọng đều nằm ở hai mô-đun 'Thanh toán trực tuyến' và 'Đồng bộ tồn kho'. Vì vậy, ở đợt kiểm thử tuần tới, chúng ta sẽ dồn phần lớn thời gian và nhân lực vào hai mô-đun này thay vì chia đều cho cả 15 mô-đun của hệ thống."
- Phát biểu C (Thực tập sinh kiểm thử): "Chức năng đăng ký tài khoản có 10 trường nhập liệu, mỗi trường chấp nhận hàng triệu tổ hợp ký tự khác nhau. Em dự định sẽ viết kịch bản kiểm thử tất cả mọi tổ hợp dữ liệu có thể nhập vào để đảm bảo không sót trường hợp nào."
- Phát biểu D (Chuyên viên kiểm thử tự động): "Bộ kịch bản kiểm thử hồi quy tự động (Automated Regression Suite) gồm 500 Test Cases của chúng ta chạy suốt 6 tháng qua đều báo xanh (Pass) và không tìm thêm được lỗi mới nào. Tuy nhiên, người dùng thực tế vẫn liên tục phàn nàn về các lỗi phát sinh ở những tính năng vừa cập nhật."
- Phát biểu E (Quản lý dự án): "Dự án xây dựng ứng dụng đặt đồ ăn nội bộ cho công ty không cần áp dụng quy trình kiểm thử khắt khe và tốn kém như dự án phần mềm điều khiển thiết bị y tế bệnh viện mà chúng ta làm tháng trước."

Yêu cầu: Với mỗi phát biểu trên (từ A đến E), hãy chỉ rõ phát biểu đó đang minh họa hoặc vi phạm nguyên lý nào trong Bảy nguyên lý cơ bản của kiểm thử.

**LỜI GIẢI CHI TIẾT**

::: info INFO
Trong hơn 50 năm phát triển của ngành kỹ thuật phần mềm, bảy nguyên lý dưới đây đã được đúc kết và trở thành kim chỉ nam cho mọi hoạt động kiểm thử:

1. Kiểm thử chỉ chứng minh sự hiện diện của lỗi, chứ không chứng minh được sự vắng mặt của lỗi (Testing shows the presence of defects, not their absence).
2. Kiểm thử vét cạn là điều không thể (Exhaustive testing is impossible).
3. Kiểm thử sớm giúp tiết kiệm thời gian và chi phí (Early testing saves time and money).
4. Sự tập trung của lỗi (Defects cluster together — tuân theo nguyên lý Pareto 80/20).
5. Nghịch lý thuốc trừ sâu/Bộ kiểm thử bị hao mòn (Beware of the pesticide paradox/Tests wear out).
6. Kiểm thử phụ thuộc vào ngữ cảnh (Testing is context dependent).
7. Ngụy biện về việc không có lỗi (Absence-of-errors is a fallacy).
:::

- Phát biểu A (Khách hàng): Đang vi phạm Nguyên lý 1. Hoạt động kiểm thử chỉ có thể chứng minh rằng phần mềm có tồn tại khiếm khuyết khi phát hiện ra lỗi, chứ không bao giờ có thể chứng minh một phần mềm là hoàn toàn sạch bóng 100% lỗi. Việc không tìm thấy lỗi sau 2 tuần chỉ có nghĩa là các kịch bản kiểm thử đã thực thi chưa kích hoạt trúng vào các lỗi tiềm ẩn còn ẩn giấu trong hệ thống, do đó đội ngũ dự án vẫn cần có kế hoạch giám sát và hỗ trợ sau khi phát hành.
- Phát biểu B (Trưởng nhóm kiểm thử): Đang minh họa trực tiếp Nguyên lý 4. Theo nguyên lý Pareto (quy luật 80/20) trong kỹ thuật phần mềm, phần lớn các khiếm khuyết thường không phân bố đồng đều mà tập trung dày đặc ở một số ít mô-đun có độ phức tạp cao, thay đổi mã nguồn thường xuyên hoặc tích hợp nhiều thành phần. Việc sử dụng dữ liệu lỗi trong quá khứ để phân bổ trọng tâm nguồn lực kiểm thử vào hai mô-đun rủi ro cao là một chiến lược quản lý kiểm thử dựa trên rủi ro (Risk-based Testing) hoàn toàn chính xác.
- Phát biểu C (Thực tập sinh kiểm thử): Đang vi phạm Nguyên lý 2. Việc kiểm thử toàn bộ mọi tổ hợp dữ liệu đầu vào và mọi điều kiện tiên quyết (kiểm thử vét cạn) là bất khả thi về mặt toán học, thời gian và ngân sách đối với hầu hết các hệ thống phần mềm thực tế. Thay vì cố gắng bao phủ mọi tổ hợp vô hạn, kiểm thử viên cần áp dụng kỹ thuật phân tích rủi ro và các kỹ thuật thiết kế kiểm thử hộp đen (như phân vùng tương đương, phân tích giá trị biên) để chọn lọc ra tập hợp dữ liệu đại diện tối ưu nhất.
- Phát biểu D (Chuyên viên kiểm thử tự động): Đang minh họa hệ quả của Nguyên lý 5. Giống như côn trùng dần kháng thuốc nếu chỉ phun lặp đi lặp lại một loại thuốc trừ sâu, một bộ kịch bản kiểm thử chạy lặp lại nhiều lần qua các phiên bản sẽ mất dần khả năng phát hiện các lỗi mới. Để khắc phục tình trạng này, đội ngũ kiểm thử cần thường xuyên rà soát, cập nhật dữ liệu kiểm thử, loại bỏ các kịch bản lỗi thời và bổ sung thêm các kịch bản mới bao phủ các tính năng vừa cập nhật.
- Phát biểu E (Quản lý dự án): Đang minh họa đúng đắn Nguyên lý 6. Hoạt động kiểm thử không áp dụng một khuôn mẫu cứng nhắc cho mọi dự án mà phải được điều chỉnh linh hoạt dựa trên lĩnh vực hoạt động, mức độ rủi ro và mục tiêu kinh doanh. Phần mềm điều khiển thiết bị y tế liên quan trực tiếp đến tính mạng con người nên đòi hỏi quy trình kiểm thử nghiêm ngặt và tuân thủ tiêu chuẩn an toàn khắt khe, trong khi ứng dụng đặt đồ ăn nội bộ có mức độ rủi ro thấp hơn nhiều nên có thể áp dụng quy trình kiểm thử tinh gọn để tối ưu chi phí.

#### Phân tích chiến lược kiểm thử tối ưu

Bối cảnh: Bạn được giao phụ trách kiểm thử chức năng "Tính điểm tín dụng và phê duyệt khoản vay tự động" của một ứng dụng tài chính. Hệ thống yêu cầu người dùng nhập vào 12 thông tin đầu vào (Độ tuổi, Thu nhập hàng tháng, Số năm công tác, Lịch sử nợ xấu, Giá trị tài sản đảm bảo, Số tiền vay, Kỳ hạn vay...).

- Bạn chỉ có 3 ngày để hoàn thành việc kiểm thử chức năng này trước khi phát hành.
- Trong quá khứ, bộ kịch bản kiểm thử cũ gồm 150 Test Cases đã được chạy lặp đi lặp lại qua 5 lần cập nhật phần mềm nhưng không còn phát hiện ra lỗi nào mới, mặc dù khách hàng vẫn báo cáo các lỗi tính toán sai lãi suất ở những gói vay mới.
- Dữ liệu lịch sử của dự án cho thấy phần lớn lỗi lập trình thường tập trung ở công thức tính lãi suất thả nổi và bước tích hợp dữ liệu từ Trung tâm Thông tin Tín dụng (CIC).

Yêu cầu:

1. Tại sao bạn không thể kiểm thử toàn bộ mọi tổ hợp dữ liệu đầu vào của 12 trường thông tin trên? Hãy nêu tên nguyên lý tương ứng và đề xuất giải pháp thay thế mang tính kỹ thuật để giải quyết bài toán này.
2. Dựa trên Nguyên lý 4 (Sự tập trung của lỗi) và Nguyên lý 5 (Nghịch lý thuốc trừ sâu), bạn hãy đề xuất 2 hành động cụ thể để cải thiện hiệu quả tìm lỗi trong 3 ngày làm việc tới.

**LỜI GIẢI CHI TIẾT**

1. Tình huống này chịu sự chi phối trực tiếp của Nguyên lý 2: Kiểm thử vét cạn là điều không thể (Exhaustive testing is impossible). Với 12 trường thông tin đầu vào (bao gồm các biến số liên tục như thu nhập, giá trị tài sản, số tiền vay...), tổng số tổ hợp dữ liệu có thể tạo ra lên tới hàng tỷ trường hợp. Với quỹ thời gian chỉ có 3 ngày làm việc, việc thực thi toàn bộ mọi tổ hợp là điều bất khả thi về mặt vật lý và kinh tế.

Thay vì kiểm thử vét cạn, kiểm thử viên phải áp dụng phương pháp Kiểm thử dựa trên rủi ro (Risk-based Testing) kết hợp với các Kỹ thuật thiết kế kiểm thử hộp đen (Black-box Test Design Techniques) để thu hẹp không gian kiểm thử mà vẫn giữ được độ bao phủ cao:

- Phân vùng tương đương (Equivalence Partitioning): Chia miền giá trị đầu vào của từng trường (ví dụ: độ tuổi, thu nhập) thành các phân vùng hợp lệ và không hợp lệ, sau đó chỉ chọn một giá trị đại diện cho mỗi vùng.
- Phân tích giá trị biên (Boundary Value Analysis): Tập trung kiểm thử tại các điểm ranh giới chuyển giao điều kiện (ví dụ: độ tuổi tối thiểu được vay là 18 tuổi thì kiểm thử các giá trị 17, 18, 19).
- Bảng quyết định (Decision Table Testing) và Kiểm thử theo cặp (Pairwise Testing): Sử dụng để kiểm tra sự kết hợp logic giữa các điều kiện phê duyệt khoản vay quan trọng mà không cần nhân chéo toàn bộ 12 trường.

2. Hai hành động cụ thể cải thiện hiệu quả tìm lỗi trong 3 ngày tới

- Vận dụng Nguyên lý 4 (Sự tập trung của lỗi — Defect clustering): Phân bổ lại tỷ trọng thời gian và nỗ lực kiểm thử theo nguyên lý Pareto 80/20. Dành khoảng 70% đến 80% quỹ thời gian (tương đương hơn 2 ngày) để kiểm thử chuyên sâu vào hai khu vực có mật độ lỗi lịch sử cao và rủi ro tài chính lớn nhất là công thức tính lãi suất thả nổi và luồng tích hợp dữ liệu từ Trung tâm Thông tin Tín dụng (CIC); phần thời gian còn lại dùng để kiểm tra lướt các trường thông tin giao diện cơ bản.
- Vận dụng Nguyên lý 5 (Bộ kiểm thử bị hao mòn — Tests wear out): Ngừng việc chạy lại một cách máy móc bộ 150 kịch bản kiểm thử cũ vốn đã mất khả năng tìm lỗi. Thay vào đó, tiến hành bảo trì bộ kiểm thử bằng cách rà soát, chỉnh sửa dữ liệu đầu vào cũ, đồng thời thiết kế mới các kịch bản kiểm thử tập trung vào các gói vay mới vừa cập nhật, các trường hợp tính toán lãi suất ở điều kiện biên và các tình huống ngoại lệ (ví dụ: hệ thống CIC phản hồi chậm hoặc trả về dữ liệu rỗng).

#### Phản biện quyết định phát hành sản phẩm

Bối cảnh: Một công ty khởi nghiệp (Startup) phát triển ứng dụng "Trợ lý học ngoại ngữ qua giọng nói".

- Để tiết kiệm chi phí, công ty không thuê Tester từ đầu mà để lập trình viên tự viết tài liệu và tự phát triển sản phẩm trong 4 tháng. Đến tuần cuối cùng trước ngày ra mắt, công ty mới thuê bạn vào kiểm thử.
- Sau 5 ngày làm việc nỗ lực, bạn phát hiện được 35 lỗi. Lập trình viên đã sửa xong toàn bộ 35 lỗi này. Khi bạn chạy lại toàn bộ kịch bản kiểm thử theo đúng tài liệu mô tả của công ty, hệ thống hoạt động trơn tru và không còn phát sinh bất kỳ lỗi nào (0 Bugs).
- Tuy nhiên, trong quá trình kiểm thử, bạn nhận thấy một vấn đề lớn: Ứng dụng yêu cầu người dùng phải bấm tới 6 bước mới có thể ghi âm một câu tiếng Anh, đồng thời chức năng nhận diện giọng nói phản hồi chậm tới 8 giây cho mỗi câu, khiến trải nghiệm học tập vô cùng ức chế và không đáp ứng được nhu cầu thực tế của người học.
- Giám đốc Startup tuyên bố: "Phần mềm đã đạt trạng thái 0 lỗi theo đúng tài liệu thiết kế. Chúng ta chắc chắn sẽ thành công rực rỡ khi ra mắt thị trường vào ngày mai."

Yêu cầu:

1. Phân tích sai lầm trong tuyên bố của Giám đốc Startup dựa trên Nguyên lý 1 và Nguyên lý 7 (Ngụy biện về việc không có lỗi).
2. Đánh giá hậu quả về mặt chi phí và thời gian mà công ty này đã phải gánh chịu do vi phạm Nguyên lý 3 (Kiểm thử sớm), đồng thời chỉ ra việc kiểm thử sớm ngay từ tháng đầu tiên có thể đã ngăn chặn vấn đề trải nghiệm người dùng trên như thế nào.

**LỜI GIẢI CHI TIẾT**

1. Tuyên bố của Giám đốc Startup mắc phải hai sai lầm nghiêm trọng về mặt nhận thức chất lượng phần mềm:

- Sai lầm thứ nhất (Vi phạm Nguyên lý 1 — Testing shows the presence of defects, not their absence): Giám đốc đang nhầm lẫn giữa việc "không tìm thấy lỗi nào trong phạm vi các kịch bản đã chạy" với việc "phần mềm hoàn toàn không tồn tại lỗi". Bộ kịch bản kiểm thử chỉ được viết dựa trên tài liệu mô tả sơ sài của lập trình viên, do đó trạng thái 0 lỗi chỉ phản ánh sự tuân thủ tài liệu (Verification) ở mức cơ bản chứ không đảm bảo phần mềm sạch bóng lỗi khi người dùng thực tế thao tác đa dạng ngoài thị trường.
- Sai lầm thứ hai (Mắc phải Nguyên lý 7 — Ngụy biện về việc không có lỗi/Absence-of-errors is a fallacy): Đây là sai lầm cốt lõi nhất trong tình huống này. Theo giáo trình ISTQB, việc tìm và sửa hết toàn bộ các lỗi kỹ thuật (Bugs) sẽ trở nên hoàn toàn vô nghĩa nếu hệ thống được xây dựng ra lại không đáp ứng được nhu cầu, kỳ vọng của người dùng cuối và không giúp họ đạt được mục tiêu kinh doanh. Một ứng dụng học ngoại ngữ qua giọng nói bắt người dùng bấm tới 6 bước để ghi âm và bắt chờ đợi 8 giây để nhận diện một câu là một sản phẩm thất bại về mặt trải nghiệm người dùng (Usability) và hiệu năng (Performance). Dù phần mềm đạt 0 lỗi kỹ thuật, người dùng vẫn sẽ gỡ bỏ ứng dụng ngay sau lần sử dụng đầu tiên.

2. Hậu quả do vi phạm Nguyên lý 3 và tác động của việc kiểm thử sớm

- Công ty Startup đã bỏ qua hoàn toàn các hoạt động kiểm thử trong suốt 4 tháng đầu tiên của vòng đời phát triển. Khi những sai lầm về thiết kế luồng thao tác (6 bước ghi âm) và kiến trúc xử lý giọng nói (trễ 8 giây) không được phát hiện ở giai đoạn phân tích thiết kế, lập trình viên đã xây dựng toàn bộ mã nguồn dựa trên nền tảng sai lệch đó. Đến tuần cuối cùng trước ngày ra mắt mới phát hiện ra vấn đề, việc sửa chữa lúc này đòi hỏi phải thiết kế lại giao diện, cấu trúc lại luồng xử lý và tối ưu hóa thuật toán lõi, khiến chi phí sửa lỗi tăng cao gấp hàng chục lần và buộc công ty phải đối mặt với lựa chọn: hoặc trì hoãn ngày ra mắt, hoặc phát hành một sản phẩm thất bại.
- Cách thức kiểm thử sớm ngăn chặn vấn đề ngay từ tháng đầu tiên: Nếu có sự tham gia của kiểm thử viên ngay từ tháng đầu tiên thông qua hoạt động Kiểm thử tĩnh (Static Testing) — cụ thể là rà soát tài liệu đặc tả yêu cầu (SRS) và bản vẽ thiết kế nguyên mẫu (Wireframe/Prototype) — kiểm thử viên đã có thể mô phỏng hành trình người dùng trên bản vẽ để chỉ ra sự bất hợp lý của quy trình 6 bước ghi âm, đồng thời đề xuất bổ sung yêu cầu phi chức năng về thời gian phản hồi tối đa (ví dụ: nhỏ hơn 2 giây) trước khi lập trình viên viết bất kỳ dòng mã nào.

#### Thiết kế chiến lược kiểm thử theo ngữ cảnh (Vận dụng Nguyên lý 6)

Bối cảnh: Bạn là Trưởng nhóm Kiểm thử (Test Lead) tại một tập đoàn công nghệ đa lĩnh vực. Trong cùng một tháng, bộ phận của bạn tiếp nhận hai dự án hoàn toàn khác biệt:

- Dự án 1: Xây dựng một trang web mini-game giải đố vui nhộn phục vụ chiến dịch tiếp thị (Marketing Campaign) kéo dài 7 ngày của một nhãn hàng nước giải khát. Mục tiêu của khách hàng là ra mắt thật nhanh để kịp sự kiện khuyến mãi cuối tuần.
- Dự án 2: Xây dựng phần mềm điều khiển hệ thống bơm truyền dịch tự động (Infusion Pump) sử dụng trong các phòng hồi sức tích cực (ICU) của bệnh viện.

Yêu cầu: Dựa trên Nguyên lý 6 (Kiểm thử phụ thuộc vào ngữ cảnh), hãy lập bảng so sánh chiến lược kiểm thử giữa Dự án 1 và Dự án 2 dựa trên 4 tiêu chí sau:

1. Mức độ ưu tiên về chất lượng so với tiến độ ra mắt (Time-to-market).
2. Mức độ nghiêm ngặt của quy trình và tài liệu kiểm thử.
3. Các loại kiểm thử trọng tâm cần thực hiện (ví dụ: giao diện, hiệu năng, độ tin cậy, an toàn, tuân thủ tiêu chuẩn...).
4. Tiêu chí chấp nhận rủi ro khi phát hành (Exit Criteria).

**LỜI GIẢI CHI TIẾT**

::: info INFO
Theo Nguyên lý 6: Kiểm thử phụ thuộc vào ngữ cảnh (Testing is context dependent), hoạt động kiểm thử được thực hiện theo những cách thức hoàn toàn khác nhau trong những bối cảnh khác nhau. Không tồn tại một quy trình kiểm thử tiêu chuẩn chung áp dụng cho mọi dự án; chiến lược kiểm thử phải được thiết kế dựa trên mức độ rủi ro của sản phẩm, lĩnh vực nghiệp vụ, mô hình phát triển phần mềm và các ràng buộc về thương mại hoặc pháp lý.
:::

Bảng so sánh chiến lược kiểm thử giữa Dự án 1 và Dự án 2:

| Tiêu chí so sánh | Dự án 1: Web Mini-game chiến dịch Marketing 7 ngày | Dự án 2: Phần mềm điều khiển bơm truyền dịch ICU |
| --- | --- | --- |
| **1. Ưu tiên Chất lượng so với Tiến độ (Time-to-market)** | **Ưu tiên tiến độ ra mắt (Time-to-market) lên hàng đầu.** Chiến dịch chỉ kéo dài 7 ngày, nếu trễ hạn ra mắt thì sản phẩm mất hoàn toàn giá trị thương mại. Có thể chấp nhận đánh đổi một phần độ hoàn hảo để kịp giờ mở chiến dịch. | **Ưu tiên chất lượng và độ an toàn tuyệt đối lên hàng đầu.** Tiến độ có thể điều chỉnh nếu hệ thống chưa đạt chuẩn an toàn, bởi bất kỳ sai sót nhỏ nào cũng đe dọa trực tiếp đến tính mạng bệnh nhân. |
| **2. Mức độ nghiêm ngặt của quy trình và tài liệu** | **Quy trình tinh gọn, linh hoạt (Agile / Exploratory).** Giảm thiểu tài liệu hành chính rườm rà; sử dụng danh sách kiểm tra ngắn gọn (Checklist) và tập trung vào kiểm thử khám phá (Exploratory Testing) để tiết kiệm thời gian. | **Quy trình cực kỳ nghiêm ngặt, chuẩn mực và có tính truy vết cao.** Mọi bước từ yêu cầu, thiết kế, kịch bản kiểm thử đến bằng chứng thực thi đều phải được văn bản hóa đầy đủ, phê duyệt nhiều cấp và tuân thủ các tiêu chuẩn y tế quốc tế (như IEC 62304). |
| **3. Các loại kiểm thử trọng tâm** | - **Kiểm thử tương thích (Compatibility):** Đảm bảo game chạy tốt trên nhiều trình duyệt và điện thoại di động phổ biến.<br>

<br>- **Kiểm thử giao diện (UI/UX):** Đảm bảo hình ảnh đẹp, bắt mắt.<br>

<br>- **Kiểm thử tải cơ bản (Load Testing):** Đảm bảo web không bị sập khi lượng người chơi tăng đột biến vào giờ vàng. | - **Kiểm thử an toàn và độ tin cậy (Safety & Reliability):** Đảm bảo liều lượng truyền dịch chính xác tuyệt đối, hệ thống hoạt động liên tục 24/7 không treo máy.<br>

<br>- **Kiểm thử xử lý ngoại lệ và cảnh báo:** Kiểm tra hệ thống báo động khi tắc ống truyền, hết thuốc hoặc mất điện.<br>

<br>- **Kiểm thử tuân thủ quy định (Compliance Testing).** |
| **4. Tiêu chí chấp nhận rủi ro khi phát hành (Exit Criteria)** | **Mức độ chấp nhận rủi ro cao.** Chặn các lỗi gây sập hệ thống (Crash) hoặc lỗi gian lận phần thưởng nghiêm trọng; cho phép phát hành ngay cả khi còn tồn đọng các lỗi nhỏ về hiển thị trên một số dòng thiết bị cũ. | **Mức độ chấp nhận rủi ro gần như bằng không (Zero-defect tolerance).** Không cho phép phát hành nếu còn tồn tại bất kỳ lỗi nào có khả năng gây sai lệch liều lượng thuốc, sai lệch thông số hiển thị hoặc làm gián đoạn cơ chế cảnh báo an toàn. |

## Software Development Life Cycle (SDLC)

### Các giai đoạn trong SDLC

#### Nhận diện giai đoạn SDLC và Sản phẩm đầu ra

Trong một dự án xây dựng Hệ thống quản lý thư viện điện tử cho trường đại học, đội ngũ dự án đang thực hiện các công việc rời rạc sau đây:

- Công việc A: Chuyên viên phân tích nghiệp vụ (BA) phỏng vấn thủ thư và sinh viên để xác định xem hệ thống cần cho phép mượn tối đa bao nhiêu cuốn sách cùng lúc, thời hạn trả sách là bao lâu và mức phạt trễ hạn được tính như thế nào, sau đó tổng hợp thành văn bản chính thức.
- Công việc B: Kiến trúc sư giải pháp (Solution Architect) vẽ sơ đồ quan hệ thực thể (ERD) cho cơ sở dữ liệu lưu trữ thông tin sách và độc giả, đồng thời chọn công nghệ máy chủ đám mây phù hợp.
- Công việc C: Sau khi hệ thống đi vào hoạt động được 2 tháng, nhà trường yêu cầu bổ sung thêm tính năng gửi thông báo nhắc hạn trả sách tự động qua ứng dụng Zalo của sinh viên, đồng thời khắc phục lỗi hiển thị chậm khi có hơn 2.000 sinh viên tra cứu cùng lúc vào mùa thi.
- Công việc D: Lập trình viên sử dụng ngôn ngữ Java và ReactJS để viết các mô-đun chức năng tra cứu sách, mượn/trả sách theo đúng bản vẽ giao diện và tài liệu thiết kế kỹ thuật.
- Công việc E: Kỹ sư vận hành (DevOps) đóng gói toàn bộ mã nguồn đã kiểm thử đạt chuẩn, cấu hình tên miền chính thức và mở quyền truy cập hệ thống cho toàn bộ giảng viên, sinh viên nhà trường sử dụng.
- Công việc F: Đội ngũ Kiểm thử viên (Testers) đối chiếu chức năng tính tiền phạt trễ hạn trên môi trường kiểm thử với quy định ban đầu của thủ thư, phát hiện công thức tính sai khi sách bị quá hạn qua ngày lễ và ghi nhận báo cáo lỗi lên hệ thống quản lý.

Yêu cầu:

1. Hãy sắp xếp 6 công việc trên (từ A đến F) theo đúng trình tự thời gian chuẩn của một chu kỳ SDLC.
2. Nêu rõ tên gọi chính xác của Giai đoạn SDLC và Sản phẩm đầu ra (Deliverable) tương ứng với từng công việc.

**LỜI GIẢI CHI TIẾT**

::: info INFO
SDLC (Software Development Life Cycle) là một quy trình có tính hệ thống và tuần tự về mặt logic (ngay cả trong các mô hình lặp như Agile, mỗi vòng lặp ngắn cũng bao hàm đầy đủ các bước này). Mỗi giai đoạn tiếp nhận đầu ra của giai đoạn trước làm đầu vào, thực hiện các hoạt động chuyển hóa chuyên biệt và tạo ra các sản phẩm công việc (Work Products/Deliverables) làm căn cứ cho giai đoạn kế tiếp và cho hoạt động kiểm thử. Một vòng đời SDLC tiêu chuẩn thường gồm 6 giai đoạn chính:

1. Phân tích yêu cầu (Requirement Analysis): Thu thập nhu cầu từ khách hàng/người dùng cuối, phân tích tính khả thi và lập Tài liệu đặc tả yêu cầu phần mềm (SRS - Software Requirement Specification).
2. Thiết kế hệ thống (System Design): Chuyển hóa các yêu cầu từ SRS thành kiến trúc kỹ thuật, thiết kế cơ sở dữ liệu, thiết kế giao diện (UI/UX) và lập Tài liệu thiết kế hệ thống (SDD/HLD/LLD).
3. Phát triển/Lập trình (Implementation/Coding): Lập trình viên viết mã nguồn (Source Code) dựa trên tài liệu thiết kế và thực hiện kiểm thử đơn vị (Unit Testing).
4. Kiểm thử (Testing): Kiểm thử viên thực thi các kịch bản kiểm thử toàn diện trên môi trường kiểm thử (Staging/QA) để phát hiện lỗi (Defects), xác minh tính đúng đắn và đảm bảo sản phẩm đáp ứng yêu cầu trước khi bàn giao.
5. Triển khai (Deployment): Đưa sản phẩm phần mềm đã đạt chuẩn lên môi trường vận hành thực tế (Production) để người dùng cuối sử dụng.
6. Bảo trì (Maintenance): Theo dõi hệ thống sau phát hành, xử lý các sự cố phát sinh trên môi trường thực tế (Hotfix), tối ưu hiệu năng và cập nhật tính năng mới theo nhu cầu thay đổi.
:::

1. Trình tự sắp xếp đúng theo dòng thời gian chuẩn của SDLC: A $\rightarrow$ B $\rightarrow$ D $\rightarrow$ F $\rightarrow$ E $\rightarrow$ C.

2. Bảng phân tích chi tiết Giai đoạn SDLC và Sản phẩm đầu ra (Deliverables):

| Thứ tự | Công việc | Giai đoạn SDLC | Sản phẩm đầu ra (Deliverables) chính thức |
| --- | --- | --- | --- |
| **1** | **Công việc A** (Phỏng vấn thủ thư/sinh viên, xác định quy định mượn trả và mức phạt) | **Giai đoạn 1: Phân tích yêu cầu** *(Requirement Analysis)* | - Tài liệu đặc tả yêu cầu phần mềm (**SRS** - Software Requirement Specification)<br>

<br>- Tài liệu yêu cầu nghiệp vụ (**BRD**)<br>

<br>- Ma trận truy vết yêu cầu (**RTM** - phiên bản khởi tạo) |
| **2** | **Công việc B** (Vẽ sơ đồ quan hệ thực thể ERD, chọn công nghệ máy chủ đám mây) | **Giai đoạn 2: Thiết kế hệ thống** *(System Design)* | - Tài liệu thiết kế kiến trúc tổng thể (**HLD** - High-Level Design)<br>

<br>- Tài liệu thiết kế chi tiết (**LLD** - Low-Level Design)<br>

<br>- Sơ đồ cơ sở dữ liệu (**ERD**) và bản vẽ giao diện (**UI/UX Wireframes**) |
| **3** | **Công việc D** (Sử dụng Java và ReactJS để lập trình các mô-đun chức năng) | **Giai đoạn 3: Phát triển / Lập trình** *(Implementation / Coding)* | - Mã nguồn phần mềm (**Source Code**)<br>

<br>- Bản dựng phần mềm (**Build / Executable Package**)<br>

<br>- Báo cáo kết quả kiểm thử đơn vị (**Unit Test Reports**) |
| **4** | **Công việc F** (Đối chiếu chức năng tính tiền phạt trên môi trường kiểm thử và báo cáo lỗi) | **Giai đoạn 4: Kiểm thử** *(Testing)* | - Kế hoạch kiểm thử (**Test Plan**)<br>

<br>- Bộ kịch bản kiểm thử (**Test Cases / Test Scripts**)<br>

<br>- Báo cáo lỗi (**Defect / Bug Reports**) và Báo cáo tổng kết kiểm thử (**Test Summary Report**) |
| **5** | **Công việc E** (Đóng gói mã nguồn đạt chuẩn, cấu hình tên miền và mở quyền sử dụng) | **Giai đoạn 5: Triển khai** *(Deployment)* | - Hệ thống phần mềm vận hành chính thức trên môi trường **Production**<br>

<br>- Tài liệu hướng dẫn sử dụng (**User Manual**) và Ghi chú phát hành (**Release Notes**) |
| **6** | **Công việc C** (Bổ sung tính năng thông báo qua Zalo và tối ưu tốc độ tra cứu sau 2 tháng vận hành) | **Giai đoạn 6: Bảo trì** *(Maintenance)* | - Các bản vá lỗi nóng (**Hotfixes / Patches**)<br>

<br>- Các phiên bản nâng cấp tính năng (**Updated Releases**) và nhật ký giám sát hệ thống |

#### Phân tích hậu quả khi đốt cháy giai đoạn trong SDLC

Một công ty nhận hợp đồng xây dựng phần mềm Quản lý chấm công và tính lương cho một doanh nghiệp sản xuất có 500 công nhân. Vì khách hàng yêu cầu phải hoàn thành gấp trong vòng 1 tháng, Quản lý dự án (PM) quyết định rút ngắn quy trình SDLC bằng cách bỏ qua giai đoạn Thiết kế hệ thống (System Design):

- Ngay sau khi trao đổi sơ bộ yêu cầu trong 2 ngày (chưa có tài liệu SRS hoàn chỉnh), PM yêu cầu 4 lập trình viên bắt tay ngay vào việc viết code.
- Mỗi lập trình viên tự thiết kế bảng cơ sở dữ liệu cho phần chức năng mình phụ trách (người lưu mã nhân viên dạng số nguyên, người lưu dạng chuỗi ký tự; người đặt tên bảng tiếng Anh, người đặt tên tiếng Việt).
- Đến tuần thứ 3, khi ghép các chức năng lại với nhau, hệ thống không thể kết nối dữ liệu giữa bộ phận "Chấm công ca đêm" và bộ phận "Tính lương tăng ca", khiến toàn bộ dữ liệu lương bị sai lệch nghiêm trọng. Đội ngũ buộc phải đập đi viết lại cấu trúc cơ sở dữ liệu từ đầu, dẫn đến trễ hạn bàn giao tới 3 tuần.

Yêu cầu:

1. Phân tích vai trò cốt lõi của giai đoạn Thiết kế hệ thống (System Design) trong SDLC mà dự án trên đã bỏ qua.
2. Tại sao việc "bắt tay vào viết code ngay lập tức" tưởng chừng giúp tiết kiệm thời gian nhưng thực tế lại làm dự án trễ tiến độ và đội chi phí? Liên hệ trực tiếp với nguyên lý kinh tế học trong kỹ thuật phần mềm mà bạn đã học ở Chương 1.

**LỜI GIẢI CHI TIẾT**

1. Trong SDLC, giai đoạn Thiết kế hệ thống đóng vai trò là bản thiết kế kiến trúc kỹ thuật (Blueprint) làm cầu nối giữa "những gì khách hàng cần" (tài liệu SRS) và "cách thức hệ thống vận hành" (mã nguồn). Việc bỏ qua giai đoạn này khiến dự án đánh mất 3 yếu tố nền tảng:

- Sự thống nhất về chuẩn dữ liệu và giao tiếp (Data & Interface Standardization): Giai đoạn thiết kế quy định cấu trúc bảng cơ sở dữ liệu dùng chung, kiểu dữ liệu (số nguyên hay chuỗi), quy tắc đặt tên và chuẩn giao tiếp API giữa các mô-đun. Khi mỗi lập trình viên tự thiết kế riêng lẻ, các thành phần không thể khớp nối với nhau khi tích hợp.
- Tính toàn vẹn về mặt kiến trúc (Architectural Integrity): Thiết kế hệ thống giúp định hình cách các luồng nghiệp vụ (như chấm công ca đêm và tính lương tăng ca) chia sẻ và xử lý dữ liệu xuyên suốt, tránh tình trạng dữ liệu bị phân mảnh hoặc mâu thuẫn.
- Khả năng mở rộng và bảo trì: Một bản thiết kế chuẩn mực giúp mã nguồn có cấu trúc rõ ràng, dễ dàng nâng cấp về sau thay vì chắp vá tạm bợ.

2. Giải thích hiện tượng trễ tiến độ và đội chi phí theo nguyên lý kinh tế học kỹ thuật phần mềm: Hiệu ứng "Nhanh trước, chậm sau" (False Economy): Việc bắt tay vào viết code ngay lập tức tạo ra cảm giác ảo về tiến độ nhanh trong 2 tuần đầu tiên. Tuy nhiên, vì không có bản thiết kế chung và không có tài liệu SRS hoàn chỉnh, lập trình viên thực chất đang viết ra những đoạn mã rời rạc, sai lệch so với cấu trúc tổng thể. Khi bước vào giai đoạn tích hợp, toàn bộ công sức lập trình trước đó trở nên vô giá trị vì phải đập đi xây lại cấu trúc cơ sở dữ liệu từ đầu.

Theo Nguyên lý 3 - Early Testing & Đường cong chi phí sửa lỗi, trong kỹ thuật phần mềm, chi phí sửa chữa một khiếm khuyết (Defect) tăng theo cấp số nhân qua từng giai đoạn của SDLC:

- Nếu phát hiện sự không đồng nhất về kiểu dữ liệu mã nhân viên ngay ở giai đoạn Thiết kế hệ thống (trên bản vẽ ERD), việc sửa chữa chỉ tốn khoảng 5 phút chỉnh sửa trên giấy hoặc công cụ vẽ sơ đồ với chi phí gần như bằng không.
- Khi để sai sót này lọt sang giai đoạn Lập trình và Tích hợp, việc sửa đổi một kiểu dữ liệu cốt lõi kéo theo việc phải sửa lại cấu trúc hàng chục bảng dữ liệu, viết lại toàn bộ câu lệnh truy vấn, sửa giao diện nhập liệu và kiểm thử lại từ đầu — làm chi phí thời gian và nhân lực tăng lên gấp hàng chục lần.

# Test Design Techniques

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

**LỜI GIẢI CHI TIẾT**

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

**LỜI GIẢI CHI TIẾT**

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

**LỜI GIẢI CHI TIẾT**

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

**LỜI GIẢI CHI TIẾT**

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

**LỜI GIẢI CHI TIẾT**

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

**LỜI GIẢI CHI TIẾT**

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

**LỜI GIẢI CHI TIẾT**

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

::: info INFO
**Ghi chú:** Trong kiểm thử hộp đen (Black Box Testing), người kiểm thử không cần biết cấu trúc mã nguồn bên trong mà tập trung vào đặc tả đầu vào và đầu ra của hệ thống.
:::

::: tip TIP
**Mẹo thực hành:** Khi thiết kế test case cho các hệ thống có nhiều điều kiện kết hợp, hãy ưu tiên sử dụng **Decision Table** để tránh bỏ sót tổ hợp logic quan trọng.
:::

::: warning WARNING
**Lưu ý:** Không nên chỉ kiểm thử các giá trị hợp lệ (happy path). Các lỗi nghiêm trọng thường xuất hiện ở giá trị biên hoặc các trạng thái chuyển đổi không hợp lệ.
:::

::: danger DANGER
**Cảnh báo nghiêm trọng:** Bỏ qua kiểm thử đồng thời (concurrency) ở các luồng thanh toán và hoàn tiền có thể dẫn đến giao dịch trùng lặp hoặc sai lệch dữ liệu tài chính.
:::

```java
import org.junit.jupiter.api.Test;
import static org.junit.jupiter.api.Assertions.*;

public class RoomBookingValidatorTest {

  // Normal Boundary Value Analysis (BVA) test cases
  @Test
  void shouldAcceptValidBoundaryValues() {
    RoomBookingValidator validator = new RoomBookingValidator();

    assertTrue(validator.isValid(30, 25));   // Duration min
    assertTrue(validator.isValid(180, 25));  // Duration max
    assertTrue(validator.isValid(90, 1));    // Students min
    assertTrue(validator.isValid(90, 50));   // Students max
  }

  @Test
  void shouldRejectOutOfRangeValues() {
    RoomBookingValidator validator = new RoomBookingValidator();

    assertFalse(validator.isValid(29, 25));  // Duration < 30
    assertFalse(validator.isValid(181, 25)); // Duration > 180
    assertFalse(validator.isValid(90, 0));   // Students < 1
    assertFalse(validator.isValid(90, 51));  // Students > 50

    // Dòng code dài để kiểm tra tự động xuống dòng (word wrap)
    String errorMessage = validator.validateWithDetailedMessage(181, 51, "Room booking request rejected because both duration (minutes) and number of students exceed the maximum allowed university policy limits.");
    assertNotNull(errorMessage, "Expected a descriptive validation error message when multiple boundary constraints are violated simultaneously.");
  }
}
```
