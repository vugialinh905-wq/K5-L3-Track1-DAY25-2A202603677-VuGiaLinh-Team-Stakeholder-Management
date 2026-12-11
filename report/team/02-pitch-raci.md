# Bài 2 · Pitch kết luận trước và RACI

## Stakeholder chính

- **Người / vai trò:** TA trưởng lớp thử.
- **Mối lo chính:** AI báo "Đạt" sai, học viên nộp thiếu hoặc sai tên file, và TA phải nhận khiếu nại. Duyệt hết kết luận cũng làm TA thêm việc.

## Pitch của nhóm · tối đa nửa trang

- **Kết luận / đề xuất:** thử AI kiểm repo cho 2 lab đầu của một lớp, anh/chị duyệt mọi kết luận trước khi học viên thấy. AI không sửa repo, không nộp link.
- **Lý do:** sai tên repo hoặc thiếu file có thể làm bài không được chấm và phải xin nộp lại. Mỗi kết luận đặt tên file yêu cầu cạnh tên file đang có để duyệt nhanh.
- **Bằng chứng:** phỏng vấn ngày 17, một học viên đặt sai tên repo phải xin tạo lại; một học viên khác mất khoảng 2 tiếng tự kiểm một lab. Thử ngày 19, cả 3 người chọn phương án AI tự kiểm nhưng 2/3 để lọt file sai tên cài sẵn. Mẫu nhỏ, repo giả lập. Lớp thử sẽ đo số bài phải nộp lại và tỷ lệ kết luận TA phải sửa.
- **Việc cần quyết định:** trước **18/12/2026**, TA trưởng quyết: (1) có nhận duyệt cho 2 lab không; (2) TA nào cùng ghi đáp án bộ đề; (3) danh sách file đúng của 2 lab.

**Phản biện có khả năng gặp:** "Học viên nộp sai rồi bảo tại AI báo Đạt thì ai chịu?"

**Câu trả lời:** TA đặt tiêu chí và giữ quyền duyệt; kết quả ghi rõ "AI soạn, chỉ kiểm cấu trúc, không thay việc chấm". Chỉ bớt duyệt (Mức 1) khi không có lần báo Đạt sai nào trên ít nhất 300 repo, TA phải sửa dưới 10% và TA trưởng ký. Nếu một bài bị 0 điểm vì AI báo Đạt sai, nhóm tạm dừng ngay trong ngày.

## RACI · 6 dòng

R: thực hiện · A: chịu trách nhiệm cuối · C: hỏi trước · I: báo sau.

| Công việc / quyết định | R | A | C | I |
| --- | --- | --- | --- | --- |
| Soạn file yêu cầu nộp bài cho từng lab | Linh | Huy | TA trưởng, Giảng viên ra đề | Ban điều phối |
| Xây bộ đề repo có đáp án (mục tiêu 200 repo) | Linh, Tấn | Huy | TA trưởng | Ban điều phối |
| Theo dõi tỷ lệ TA phải sửa, số lần báo Đạt sai; báo cáo sau mỗi lab | Tấn | Huy | TA trưởng | Ban điều phối |
| Tạm dừng hệ thống khi phát hiện báo Đạt sai | Huy | Huy | Không (dừng trước, báo sau) | TA trưởng, Ban điều phối, học viên lớp thử |
| Cho phép dịch vụ đọc repo, xử lý dữ liệu học viên * | Huy | IT và phụ trách dữ liệu | Ban điều phối | Linh, Tấn |
| Xin quyết định dùng chính thức cho cả khóa (Mức 2) * | Huy | Ban điều phối | TA trưởng, IT và phụ trách dữ liệu | Linh, Tấn |

- **Mức 0:** TA duyệt 100% kết luận. **Mức 1:** TA duyệt mục không chắc và lấy mẫu phần còn lại. **Mức 2:** AI trả kết quả ngay, TA xử lý ca được chuyển lên và kiểm ngẫu nhiên.
- Vai AI Engineer còn thiếu ([Bài 3](03-ai-team.md)); Huy tạm giữ đến khi bổ sung được.
- Dòng có dấu * thuộc thẩm quyền của chương trình: Huy chuẩn bị hồ sơ, stakeholder cần xác nhận mình là A.

Pitch cá nhân 3 câu: [phiếu nháp](../working/02-pitch-ca-nhan.md).
