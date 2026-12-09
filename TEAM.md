# TEAM · Track 5 · Day 08

- **Tên nhóm** TenNhom
- **Lớp** L3-Track5
- **Nhóm đọc chéo ma trận nghĩa vụ của chúng tôi**

## Thành viên

Trên fork công khai, dùng tên GitHub và để trống họ tên, MSSV. Ghi phần việc ở Lab 8 và capstone vào cột Phân công.

| STT | Tên GitHub | Họ và tên | MSSV | Phân công |
|---:|---|---|---|---|
| 1 | PhiHoangNamRaymond | Phí Hoàng Nam | 2A202603435 | Chu trình 1 (Người gõ `bac-eu.csv`), Chu trình 2 (Người đọc), Chu trình 3 (Người chạy), Lab 8 (U01, U04, U09, gõ `ma-tran.csv`, `lab-8.md`), Capstone (mục Ngày 8 trong `charter-v0.md`, duyệt bảng xếp loại) |
| 2 | hoducmanhtemperature | Hồ Đức Mạnh | 2A202603609 | Chu trình 1 (Người chạy), Chu trình 2 (`so-sanh.csv`), Lab 8 (U03, U06, U08, U10, ca biên U06), Capstone (A07–A11) |
| 3 | kite1143 | Nguyễn Tuấn Kiệt | 2A202603417 | Chu trình 1 (Người đọc), Chu trình 2 (Người chạy), Chu trình 3 (Người gõ `nist.csv`), Lab 8 (U02, U05, U07, ca biên SafeScore), Capstone (A01–A06) |

## Vai trong ba chu trình và Lab 8

Vai đổi sau mỗi chu trình: **Người gõ** (sửa file CSV, JSON, Markdown), **Người đọc** (đọc to thẻ tình huống, đối chiếu tóm tắt luật, giữ giờ), **Người chạy** (chạy script, ghi kết quả vào `ngay-08/lab-8.md`).

| Phần | Người gõ | Người đọc | Người chạy |
|---|---|---|---|
| Chu trình 1 · EU AI Act | PhiHoangNamRaymond | kite1143 | hoducmanhtemperature |
| Chu trình 2 · Luật AI Việt Nam | hoducmanhtemperature | PhiHoangNamRaymond | kite1143 |
| Chu trình 3 · NIST AI RMF | kite1143 | hoducmanhtemperature | PhiHoangNamRaymond |
| Lab 8 | PhiHoangNamRaymond | kite1143 | hoducmanhtemperature |

## INDIVIDUAL

Mỗi bạn sao chép mục dưới đây và ghi một việc cụ thể mình đã làm cùng một điều mình học được.

### @PhiHoangNamRaymond

- Việc đã làm: Gõ `bac-eu.csv` ở Chu trình 1 (6 tình huống E1–E6), đọc chéo `so-sanh.csv` ở Chu trình 2 và chạy `kiem_nist.py` ở Chu trình 3; ở Lab 8 xếp 3 thẻ U01 DriverFast, U04 FaceCheck, U09 Robotaxi trong `ma-tran.csv`, viết ba câu trong `lab-8.md`, đọc cả 10 thẻ trước khi chạy `labkit`; ở capstone viết mục "Tuân thủ pháp luật về AI" trong `charter-v0.md` và duyệt `owner_tuan_thu` trong `xep-loai-rui-ro.csv` là chức danh nghiệp vụ.
- Điều học được: Cùng một hệ thống có thể xếp rất khác nhau giữa hai luật: DriverFast là rủi ro cao ở EU vì Phụ lục III điểm 4(a) nêu thẳng việc lọc hồ sơ tuyển dụng, nhưng chỉ là mức thấp ở Việt Nam vì danh mục QĐ 33/2026 không có tuyển dụng. Vai của CaseCo đổi nghĩa vụ: với FaceCheck và Robotaxi, CaseCo chỉ là bên triển khai nên không phải làm đánh giá sự phù hợp của nhà cung cấp; và FaceCheck đối chiếu 1:1 không phải nhận dạng sinh trắc từ xa nên không vào Phụ lục III điểm 1(a).

### @kite1143

- Việc đã làm: Đối chiếu 6 tình huống Chu trình 1, kiểm tra Chu trình 2, xếp 8 hoạt động vào NIST AI RMF (`nist.csv`), hoàn thiện 3 thẻ Lab 8 (`U02, U05, U07`) kèm lập luận ca biên SafeScore (`tranh-luan.md`), đọc chéo 3 thẻ của Nam, và xếp loại rủi ro Capstone `A01–A06` (`xep-loai-rui-ro.csv`).
- Điều học được: Cách phân biệt phạm vi áp dụng theo thị trường giữa EU AI Act và Luật Trí tuệ nhân tạo 134/2025/QH15, lý do cùng một hệ thống (như SafeScore hay MoodCam) có bậc rủi ro rất khác nhau giữa hai luật, và vai trò bắt buộc của chức danh nghiệp vụ làm `owner_tuan_thu`.

### @hoducmanhtemperature

- Việc đã làm: Chạy kiểm tra Chu trình 1 (`kiem_bac_eu.py`), gõ Chu trình 2 (`so-sanh.csv` cho S1–S3), rà soát Chu trình 3 (`kiem_nist.py`); ở Lab 8 hoàn thiện 4 thẻ `U03` Chatbot, `U06` Phát hiện gian lận, `U08` PayLater, `U10` Quảng cáo "tài xế ảo" trong `ma-tran.csv`, đọc chéo phần của Kiệt (`U02, U05, U07`, SafeScore), viết lập luận hai phía ca biên `U06` trong `tranh-luan.md` và chạy `kiem_ma_tran.py`; ở Capstone xếp loại rủi ro nhóm `A07–A11` (`A08, A10, A11` trong `xep-loai-rui-ro.csv`) và chạy kiểm tra `kiem_xep_loai.py` cùng `python3 -m labkit --capstone`.
- Điều học được: Thị trường triển khai và mục đích sử dụng quyết định trực tiếp bậc rủi ro và nghĩa vụ của cả hai luật: `U08` PayLater nằm ngoài phạm vi EU nhưng là rủi ro cao tại Việt Nam theo QĐ 33/2026 lĩnh vực Ngân hàng (CaseCo là `NHA_CUNG_CAP`), trong khi `U06` Phát hiện gian lận là mức thấp tại Việt Nam nhưng là ca biên rủi ro cao tại EU theo Phụ lục III điểm 4(b) nếu khóa tài khoản tài xế tự động 7 ngày; đồng thời với `U10` Quảng cáo tài xế ảo, CaseCo là `BEN_TRIEN_KHAI` chịu nghĩa vụ công bố deepfake theo Điều 50(4) và Điều 11 Luật 134/2025.
