# Bài 2 · Pitch kết luận trước và RACI

## Stakeholder chính

- Người / vai trò: **Giám đốc vận hành LogiX-VN** (chủ pilot, có quyền cho chạy và tắt).
- Mối lo chính: trợ lý làm mất tiền (hoàn trùng, báo "đã hoàn" khi sổ cái lỗi) và công ty không tiết kiệm được nếu nhân viên phải xem lại mọi đề xuất.

## Pitch của nhóm

- **Kết luận / đề xuất:** cho pilot trợ lý hoàn phí với `noi_dia` + `hang_nang`, 12 depot, 20 nhân viên dùng và 20 đối chứng; chỉ bắt đầu khi đã chặn được hoàn trùng.
- **Lý do:** trong phạm vi này chi phí ước tính thấp hơn nhân viên tự làm; có nhóm đối chứng và luật dừng; tắt được trong 30 phút để quay về cách làm cũ.
- **Bằng chứng:** 4.599 đ mỗi việc thành công, bằng 0,38× mức 12.000 đ **[simulated]** (`bang_chi_phi.md`, Lab 13). Điểm bất lợi: xem lại 100% đẩy lên 0,98×–1,03× **[simulated]**. Tuần 1 sẽ đo phút xem lại, làm lại thật rồi tính lại.
- **Việc cần quyết định:** Giám đốc vận hành chốt trước **2026-12-18**: (1) duyệt pilot có điều kiện; (2) chấp nhận chỉ đủ mẫu cho mức chênh 6 điểm; (3) đặt lại ngày bắt đầu và xác nhận `decision_date` 2027-01-05 còn khả thi.

**Phản biện có khả năng gặp:** "Trợ lý báo đã hoàn mà tiền chưa về, hoặc hoàn hai lần thì sao?"

**Câu trả lời:** thêm khoá chống trùng (`idempotency_key`), chỉ báo "đã hoàn" khi sổ cái trả `ok`, đối soát mỗi giờ. Kiểm thử đạt 0 ca hoàn trùng mới được chạy; trong pilot có 1 ca là tắt trợ lý trong 30 phút.

## RACI

R: thực hiện · A: chịu trách nhiệm cuối · C: hỏi trước · I: báo sau.

| Công việc / quyết định | R | A | C | I |
| --- | --- | --- | --- | --- |
| Làm khoá chống trùng và đối soát sổ cái | Kỹ sư trưởng agent | PM trợ lý hoàn phí | Kế toán trưởng, Bảo mật / IT | Giám đốc vận hành |
| Bật 10 event, đo phút xem lại và làm lại | Kỹ sư trưởng agent | PM trợ lý hoàn phí | Trưởng nhóm CSKH | Giám đốc vận hành |
| Chia nhóm 20 + 20 và theo dõi chỉ số | PM trợ lý hoàn phí | PM trợ lý hoàn phí | Trưởng nhóm CSKH | Nhân viên CSKH |
| Tạm dừng hệ thống | Kỹ sư trưởng agent | Giám đốc vận hành | PM trợ lý hoàn phí | Trưởng nhóm CSKH, Kế toán trưởng |
| Xin quyết định dùng chính thức | PM trợ lý hoàn phí | Giám đốc vận hành | Trưởng nhóm CSKH, Kế toán trưởng, Bảo mật / IT | Kỹ sư trưởng agent, Nhân viên CSKH |

Phân công A cho Giám đốc vận hành là quyết định thuộc quyền của người này và **cần được xác nhận**.
