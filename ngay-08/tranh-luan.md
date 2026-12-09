# Lab 8, Bước 5: hai ca biên

> Mỗi ca: viết lập luận mạnh nhất cho cả hai phía trước khi kết luận. Dẫn điều luật hoặc dòng trong tóm tắt luật.
> Xóa mọi dấu … khi điền xong.

## U02 · SafeScore: có phải rủi ro cao theo EU AI Act không?

**Lập luận xếp rủi ro cao:** Theo Phụ lục III điểm 4(b) EU AI Act, hệ thống AI dùng để ra quyết định ảnh hưởng điều kiện làm việc, chấm dứt quan hệ lao động, hoặc giám sát và đánh giá hiệu suất, hành vi của người lao động là rủi ro cao. SafeScore theo dõi dữ liệu lái xe để chấm điểm an toàn, trực tiếp làm giảm thưởng và có thể dẫn tới tạm ngừng tài khoản (tương đương chấm dứt hoặc đình chỉ công việc) khi triển khai tại Ba Lan (thuộc phạm vi Điều 2). Ngoài ra, vì SafeScore lập hồ sơ (profiling) hành vi lái xe của từng tài xế, ngoại lệ tại Điều 6(3) không thể áp dụng.

**Lập luận không xếp rủi ro cao:** Phụ lục III điểm 4(b) áp dụng cho "người lao động" và quan hệ liên quan đến việc làm. Nếu tài xế hợp tác với CaseCo tại Ba Lan được phân loại pháp lý là đối tác/nhà thầu độc lập chứ không phải người lao động trong quan hệ lao động, hoặc nếu SafeScore chỉ dừng ở chỉ số an toàn giao thông tham khảo mà không tự động ra quyết định giảm thưởng/tạm ngừng tài khoản, thì hệ thống có thể lập luận là không thuộc phạm vi Phụ lục III điểm 4(b) mà chỉ ở mức rủi ro tối thiểu.

**Kết luận của nhóm:** Xếp **Rủi ro cao (`CAO`)** theo phương án thận trọng, dựa trên hai giả định: (1) luật lao động/nền tảng tại EU và Ba Lan có khả năng coi tài xế app là đối tượng được bảo vệ tương đương người lao động dưới Phụ lục III điểm 4(b); và (2) điểm SafeScore tác động trực tiếp đến thu nhập (thưởng) và quyền hoạt động (tạm ngừng tài khoản) thông qua việc lập hồ sơ cá nhân nên không hưởng ngoại lệ Điều 6(3).

**Câu hỏi cần Pháp chế trả lời:** (1) Theo pháp luật Ba Lan và EU, tài xế đối tác của CaseCo có thuộc phạm vi "người lao động / quan hệ việc làm" của Phụ lục III điểm 4(b) EU AI Act không? (2) Nếu tách SafeScore thành công cụ cảnh báo an toàn thuần túy (không gắn với giảm thưởng hay tạm ngừng tài khoản), hệ thống có thoát khỏi bậc rủi ro cao hay vẫn bị xem là giám sát hành vi?

## U06 · Phát hiện gian lận: có phải rủi ro cao theo EU AI Act không?

**Lập luận xếp rủi ro cao:** Theo Phụ lục III điểm 4(b) EU AI Act, hệ thống AI dùng để "giám sát và đánh giá hiệu suất, hành vi của người lao động" hoặc ra quyết định ảnh hưởng đến điều kiện làm việc và chấm dứt quan hệ lao động là rủi ro cao. Trong U06, mô hình không chỉ cảnh báo gian lận thanh toán mà còn tự động khóa tài khoản tài xế và tạm giữ tiền cuốc suốt 7 ngày, trực tiếp cắt nguồn thu nhập và quyền nhận việc của tài xế tại EU (thuộc phạm vi Điều 2). Ngoài ra, vì mô hình chấm điểm bất thường dựa trên hồ sơ hành vi của từng tài xế (profiling), ngoại lệ "không gây rủi ro đáng kể" tại Điều 6(3) không thể áp dụng.

**Lập luận không xếp rủi ro cao:** Phụ lục III điểm 5(b) quy định rõ ngoại lệ loại trừ các "hệ thống dùng để phát hiện gian lận tài chính" khỏi nhóm đánh giá khả năng tín dụng rủi ro cao. Nếu tại thị trường EU nơi CaseCo triển khai, tài xế đối tác được phân loại là nhà cung cấp dịch vụ độc lập (không phải "người lao động" trong phạm vi điểm 4(b)), và việc giữ tiền 7 ngày chỉ là biện pháp bảo toàn giao dịch chống gian lận tài chính chờ nhân viên xác minh, thì hệ thống không thuộc Phụ lục III và rơi vào bậc rủi ro tối thiểu (`TOI_THIEU`).

**Kết luận của nhóm:** Xếp **Rủi ro cao (`CAO`)** theo phương án thận trọng đối với thị trường EU, dựa trên hai giả định: (1) pháp luật lao động/nền tảng tại EU có thể bảo vệ tài xế app tương đương "người lao động" dưới Phụ lục III điểm 4(b); và (2) hành động tự động khóa tài khoản kèm giữ tiền 7 ngày vượt ra ngoài phạm vi phát hiện gian lận tài chính thuần túy và có yếu tố lập hồ sơ cá nhân nên không hưởng ngoại lệ Điều 6(3). Đồng thời yêu cầu chuyển cơ chế khóa cứng tự động 7 ngày sang con người xem xét trong 24 giờ trước khi triển khai tại EU.

**Câu hỏi cần Pháp chế trả lời:** (1) Theo pháp luật lao động tại thị trường EU nơi CaseCo hoạt động và Chỉ thị Lao động Nền tảng EU, tài xế ứng dụng CaseCo có thuộc đối tượng "người lao động" của Phụ lục III điểm 4(b) EU AI Act không? (2) Ngoại lệ "hệ thống phát hiện gian lận tài chính" ở Phụ lục III điểm 5(b) có miễn trừ được bậc rủi ro cao khi hệ thống đồng thời tự động khóa tài khoản làm việc và giữ tiền tài xế 7 ngày không, hay CaseCo cần tách riêng mô hình cảnh báo gian lận thanh toán khỏi quyết định khóa tài khoản do con người thực hiện?
