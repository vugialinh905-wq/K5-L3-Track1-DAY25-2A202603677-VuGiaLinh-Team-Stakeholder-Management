# Bài 4 · Team Health & Growth Plan (11/12/2026 → 10/01/2027)

> Nộp kế hoạch 1 trang. Mỗi người chấm 1–5; nhóm so điểm và bàn chỗ lệch lớn nhất. Điểm từng người ở [phiếu nháp](../working/04-diem-ca-nhan.md).

## Hiện trạng

| Khía cạnh | Huy | Linh | Tấn | Trung bình | Thấp – cao | Ghi chú / bằng chứng |
| --- | ---: | ---: | ---: | ---: | --- | --- |
| Chất lượng AI | 2 | 2 | 1 | 1,7 | 1–2 | Chưa có AI chạy thật: prototype ngày 19 dùng kết quả dựng sẵn, chưa có bộ đề. Ngay cả AI giả lập cũng để file sai tên lọt qua P01 và P03 |
| Tiến độ | 3 | 3 | 3 | 3 | 3–3 | Hai lab nhóm (ngày 17, 19) nộp đúng hạn, có 3 phiên test. Chưa bắt đầu việc nào của tầng Bây giờ trong lộ trình ngày 23 |
| Tinh thần team | 4 | 4 | 4 | 4 | 4–4 | Ngày 3/12 cả 3 người commit phần của mình trong ngày; nhóm dám đổi giả thuyết ngay trước buổi test |
| Tốc độ ra sản phẩm | 2 | 2 | 2 | 2 | 2–2 | Next Change chốt 3/12 (thẻ đối chiếu tên file) đến 11/12 vẫn chưa làm; repo ngày 19 không có commit sau 3/12 |

Trung bình và khoảng thấp–cao tính trên điểm của cả 3 người.

**Chỗ điểm lệch nhiều nhất và điều nhóm rút ra:**

- Lệch nhiều nhất là **chất lượng AI** (Huy 2, Linh 2, Tấn 1). Huy và Linh chấm theo prototype đã chạy được. Tấn chấm theo việc điều phối test: kết quả AI là dữ liệu dựng sẵn, nên nhóm chưa đo được chất lượng AI thật.
- Rút ra: nhóm chưa có định nghĩa chung về "AI tốt". Cần bộ đề có đáp án để chấm khía cạnh này bằng số (số lần báo Đạt sai) thay vì cảm nhận. Vì vậy việc này đứng thứ 2 trong kế hoạch bên dưới.
- Ba khía cạnh còn lại khớp nhau. Tốc độ ra sản phẩm thấp là điều cả nhóm cùng thấy, nên nhóm làm việc này trước.

## Kế hoạch 30 ngày

| 2–3 điều cần cải thiện | Việc thực hiện trong 30 ngày | Người phụ trách | Dấu hiệu hoàn thành |
| --- | --- | --- | --- |
| Quyết định đã chốt chưa thành bản dùng được (tốc độ ra sản phẩm) | Tuần 1: làm thẻ đối chiếu, tức Next Change ngày 19. Tuần 4: thử lại với 3 tester cũ, cài 1 file sai tên, giữ kịch bản và phiếu ghi như ngày 19 | Huy làm thẻ; Tấn dẫn buổi thử | Link Pages có nút "đã đối chiếu". Có số người bắt được file sai tên, so với ngày 19 (lọt ở P01 và P03) |
| Chưa đo được AI (chất lượng AI) | Tuần 1–2: gom 20 repo lab của 3 thành viên, thêm bản sao có lỗi cài sẵn; Linh và Tấn ghi đáp án độc lập rồi chốt chỗ lệch. Tuần 3: chạy bản AI kiểm đầu tiên trên 20 repo | Linh (bộ đề), Tấn (đáp án thứ hai, đếm lỗi); Huy chạy bản đầu vì đang tạm giữ vai AI Engineer | Có 20 repo có đáp án và con số báo Đạt sai đầu tiên |
| "Đúng format" chưa do người chấm định nghĩa | Tuần 2: xin 30 phút với một TA, cho xem thẻ đối chiếu và 20 repo, hỏi "Lần gần nhất bài bị trả vì sai format là vì sao?" | Huy | Có TA đồng ý xem bộ đề, hoặc biết lý do từ chối |

**Một năng lực cần nâng cho một vai trò:** PM (Huy), trục **Governance**.

- Mức hiện tại L1 (Huy tự đánh giá): Huy hiểu rủi ro nhưng chưa viết quy tắc nào.
- Mục tiêu 30 ngày là bước đầu lên L2. Việc cụ thể: viết 1 trang gồm điều kiện tạm dừng và quy tắc dữ liệu (chỉ đọc repo, không lưu nội dung file), rồi nhóm duyệt.
- Lý do: Huy là R và A ở dòng tạm dừng trong [RACI](02-pitch-raci.md) và chuẩn bị hồ sơ cho IT.

**Một vị trí cần tuyển hoặc hỗ trợ:** TA cố vấn nghiệp vụ, hợp tác bán thời gian. Đây là vị trí số 1 ở [Bài 3](03-ai-team.md), vì cả việc đo AI lẫn cổng Mức 0 đều cần đáp án của người chấm.
