# Bài 1 · Sơ đồ stakeholder và chiến lược

**Dự án:** AI kiểm repo bài lab trước khi nộp. AI chỉ ra file thiếu hoặc sai tên và đánh dấu chỗ không chắc; không sửa repo, không nộp link.

**Bối cảnh:** chạy thử ở một lớp Track 1, TA duyệt mọi kết luận trước khi học viên thấy (Mức 0).

"Đã gặp" là thái độ lấy từ phỏng vấn ngày 17 và 3 phiên thử ngày 19. Các thái độ khác là dự đoán, cần xác minh bằng một buổi gặp.

## Ma trận ảnh hưởng – quan tâm

| | Quan tâm thấp | Quan tâm cao |
| --- | --- | --- |
| **Ảnh hưởng cao** | Giữ hài lòng: Ban điều phối chương trình (ủng hộ) · Giảng viên ra đề lab (trung lập) · IT và phụ trách dữ liệu (có thể chặn) | Quản lý chặt: TA trưởng lớp thử (thận trọng) · Học viên lớp thử (ủng hộ, đã gặp) |
| **Ảnh hưởng thấp** | Theo dõi: Học viên các lớp, track khác (chưa biết; có thể dùng sau, chưa mất gì) | Thông tin đầy đủ: Các TA khác của khóa (trung lập) |

**Cách xếp:**

- **Ảnh hưởng cao** là người có quyền cho dùng hoặc chặn, nắm nguồn yêu cầu, hoặc có thể làm dự án dừng vì không dùng.
- **Quan tâm cao** là người có điểm số hoặc khối lượng việc thay đổi trực tiếp.
- **Ban điều phối** có quyền cao nhất nhưng chỉ xem kết quả, nên ở ô Giữ hài lòng.
- **TA trưởng** là người nhận khiếu nại khi AI báo Đạt sai, nên ở ô Quản lý chặt.

## Đánh giá và chiến lược

| Người / vai trò | Nhóm · thái độ | Được / mất | Mối lo | Hành động tiếp theo | Khi nào |
| --- | --- | --- | --- | --- | --- |
| TA trưởng lớp thử | Quản lý chặt · **Thận trọng 1** (dự đoán) | Được: ít đơn xin nộp lại. Mất: thêm giờ duyệt ở Mức 0, bị khiếu nại "AI bảo Đạt" | Chịu trách nhiệm khi AI báo Đạt sai; thêm việc duyệt | Mời TA định nghĩa "đúng format" cho 2 lab đầu, ghi đáp án 20 repo đầu của bộ đề, xem thẻ đối chiếu trước khi chạy. Trình pitch ở [Bài 2](02-pitch-raci.md) | Trước 18/12, hạn quyết định ở Bài 2 |
| IT và phụ trách dữ liệu | Giữ hài lòng · **Thận trọng 2**, có thể chặn (dự đoán) | Được: gần như không có. Mất: chịu trách nhiệm nếu lộ dữ liệu | Tên repo có họ tên và MSSV; repo có thể lộ khóa API | Gửi 1 trang luồng dữ liệu (chỉ đọc repo công khai, không lưu nội dung file, ghi nhật ký từng lần kiểm) và xin lịch duyệt | Trước khi mở lớp thử |
| Học viên lớp thử | Quản lý chặt · **Champion 1**, ủng hộ (đã gặp: cả 3 tester chọn phương án AI tự kiểm) | Được: khỏi tự dò (P01 mất 2–3 phút mỗi lần, P02 khoảng 2 tiếng mỗi lab), tránh 0 điểm. Mất: tin AI báo Đạt mà vẫn nộp sai | Bị 0 điểm vì sai format. Rủi ro: tin AI quá mức, vì 2 trên 3 tester để lọt file sai tên | Trong buổi hướng dẫn, cài 1 file sai tên để học viên tự thấy phải đối chiếu chỗ AI đánh dấu không chắc | Buổi đầu lớp thử |
| Ban điều phối chương trình | Giữ hài lòng · **Champion 2**, ủng hộ (dự đoán) | Được: ít đơn nộp lại, ít khiếu nại điểm. Mất: uy tín nếu học viên mất điểm vì công cụ của chương trình | Khiếu nại điểm và uy tín | Báo cáo 1 trang sau mỗi lab: số bài phải xin nộp lại, số kết luận TA phải sửa | Sau mỗi lab |
| Giảng viên ra đề lab (nguồn yêu cầu) | Giữ hài lòng · trung lập (dự đoán) | Được: ít câu hỏi "nộp thế nào". Mất: thêm việc duyệt file yêu cầu | Thêm việc; bị nói hướng dẫn lệch | Gửi file yêu cầu nộp bài nhóm soạn sẵn từ README và LMS để duyệt | Trước khi mở mỗi lab |
| Các TA khác của khóa | Thông tin đầy đủ · trung lập (dự đoán) | Được: ít bài sai format. Mất: phải giải thích kết quả AI mà mình không duyệt | Bị hỏi về kết luận của AI | Gửi tóm tắt kết quả lớp thử, hỏi một câu: kết luận nào của AI khó giải thích nhất | 2 tuần/lần |
