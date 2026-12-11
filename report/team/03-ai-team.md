# Bài 3 · Thiết kế AI team

> Nộp 1 trang hoặc 1 slide gồm sơ đồ team và bảng thứ tự tuyển.

**Giai đoạn dự án:** MVP, trước thử nghiệm thật.

- Đã có:
  - Prototype HTML thử với 3 người (ngày 19).
  - Lộ trình ba tầng (ngày 23).
- Chưa có:
  - AI chạy thật. Prototype dùng một bộ kết quả AI dựng sẵn trong `fixture.js`.
  - Bộ đề.

**Kiến trúc:** tập trung, tức một nhóm chung.

- **Nhu cầu phối hợp:** file yêu cầu, bộ đề, prompt và thẻ đối chiếu phải khớp nhau. Mỗi lần đổi một phần thì phải đo lại cả bộ đề.
- **Lợi ích:** ba người ngồi chung nên đổi nhanh. Một cách đo dùng chung cho mọi lab.
- **Hạn chế cần quản lý:** khi mở thêm track, nhóm dễ thành nút thắt vì mỗi track có yêu cầu nộp riêng.
  - Lúc đó chuyển sang mô hình kết hợp.
  - Phần dùng chung (bộ đề, bộ kiểm, nhật ký) gom về một nhóm nhỏ.
  - Mỗi track có một người giữ file yêu cầu và làm việc với TA của track đó.

**Loại team theo Team Topologies:** Stream-aligned.

- **Vì sao:** nhóm sở hữu trọn một dòng giá trị cho một nhóm người dùng. Đó là học viên nộp bài lab qua GitHub.
- **Đầu ra team sở hữu:** chỉ số Sao Bắc Đẩu ngày 23, tức số bài lab mỗi tuần được nộp đúng tên repo và đủ file bắt buộc ngay lần nộp đầu.
- **Phạm vi trách nhiệm:** từ file yêu cầu nộp bài, qua kết luận của AI, đến lúc học viên đối chiếu xong.
- **Ngoài phạm vi:** việc chấm điểm nội dung bài.

## Sơ đồ và vai trò

```mermaid
flowchart LR
  subgraph T["Stream-aligned team · Nhóm Chưa Có Tên"]
    PM["PM kiêm frontend · Huy · có"]
    DATA["Dữ liệu mẫu · Linh · có"]
    TEST["Kiểm thử, người dùng · Tấn · có"]
    AIE["AI Engineer kiêm Evals · thiếu"]
    UX["UX thẻ đối chiếu · cần trong 6 tháng"]
  end
  TA["TA cố vấn nghiệp vụ · thiếu · hợp tác"]
  IT["IT và phụ trách dữ liệu"]
  GH["GitHub API chỉ đọc"]
  TA -- "tiêu chí đúng format, đáp án bộ đề" --- T
  T -- "đọc repo" --> GH
  T -- "hồ sơ luồng dữ liệu" --> IT
  classDef missing stroke-dasharray: 5 5
  class AIE,UX,TA missing
```

| Vai trò | Hiện tại: có / thiếu | Sau 6 tháng: cần có / còn thiếu | Trách nhiệm |
| --- | --- | --- | --- |
| PM kiêm frontend | Có · Huy | Cần có | Phạm vi AI, cổng, chỉ số; trang kiểm và thẻ đối chiếu; A trong RACI |
| Dữ liệu mẫu | Có · Linh (dựng đề, rubric, bài nộp mẫu ngày 19) | Cần có | Repo mẫu, file yêu cầu dạng dữ liệu |
| Kiểm thử, người dùng | Có · Tấn (kịch bản test, tổng hợp 3 phiên) | Cần có | Thử với học viên, đo tỷ lệ bắt được file sai tên |
| AI Engineer kiêm Evals | Thiếu; nhóm giao một người tạm giữ đến khi tuyển | Cần có | Bộ kiểm, prompt, chạy bộ đề sau mỗi lần đổi; R ở dòng tạm dừng |
| Cố vấn nghiệp vụ (TA) | Thiếu | Cần có | Định nghĩa "đúng format", ghi đáp án bộ đề, xác nhận cổng |
| UX cho sản phẩm AI | Chưa cần | Cần có ở tầng Tiếp theo | Thẻ đối chiếu đạt mức học viên bắt được ít nhất 80% file sai tên |

## Thứ tự bổ sung 3 vị trí

| Thứ tự | Vị trí | Tự tuyển / thuê ngoài / hợp tác | Vì sao cần lúc này |
| ---: | --- | --- | --- |
| 1 | Cố vấn nghiệp vụ: TA từng chấm bài nộp của AI20K | Hợp tác, bán thời gian | Nghẽn đầu tiên: trong nhóm không ai định nghĩa được "đúng format" cho từng lab. Thiếu TA thì AI Engineer không có đáp án để đo, và cổng Mức 0 không có người xác nhận |
| 2 | AI Engineer kiêm Evals | Tự tuyển | Cần ngay sau khi có đáp án: chưa có AI chạy thật, và cổng Mức 1 đòi không có lần báo Đạt sai nào trên ít nhất 300 repo. Đây là năng lực lõi, cần giữ trong team |
| 3 | UX designer cho sản phẩm AI | Thuê ngoài theo đợt | Ở buổi thử ngày 19, 2 trên 3 tester để lọt file sai tên. Việc chính là thiết kế thẻ đối chiếu, nên không cần người toàn thời gian. Chỉ cần khi đã có AI chạy thật để thử |
