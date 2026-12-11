# Bài 3 · Thiết kế AI team

> Nộp 1 trang hoặc 1 slide gồm sơ đồ team và bảng thứ tự tuyển.

**Giai đoạn dự án:** MVP, trước thử nghiệm thật. Đã có prototype HTML A/B/C thử với 3 người (ngày 19) và lộ trình ba tầng (ngày 23). Chưa có AI chạy thật (prototype dùng kết quả dựng sẵn trong `fixture.js`) và chưa có bộ đề có đáp án.

**Kiến trúc: tập trung**, tức một nhóm chung.

- **Nhu cầu phối hợp:** file yêu cầu, bộ đề, prompt và thẻ đối chiếu phải khớp nhau. Đổi một phần thì phải đo lại cả bộ đề.
- **Lợi ích:** ba người ngồi chung nên đổi nhanh, và cả nhóm dùng một cách đo cho mọi lab.
- **Hạn chế cần quản lý:** khi mở thêm track, nhóm dễ thành nút thắt vì mỗi track có yêu cầu nộp riêng. Lúc đó chuyển sang mô hình kết hợp: phần dùng chung (bộ đề, bộ kiểm, nhật ký) gom về một nhóm nhỏ, mỗi track có một người giữ file yêu cầu và làm việc với TA của track đó.

**Loại team theo Team Topologies: Stream-aligned.** Nhóm sở hữu trọn một dòng giá trị cho một nhóm người dùng là học viên nộp bài lab qua GitHub.

- **Đầu ra team sở hữu:** chỉ số Sao Bắc Đẩu ngày 23, tức số bài lab mỗi tuần được nộp đúng tên repo và đủ file bắt buộc ngay lần nộp đầu.
- **Phạm vi trách nhiệm:** từ file yêu cầu nộp bài, qua kết luận của AI, đến lúc học viên đối chiếu xong. Việc chấm điểm nội dung bài nằm ngoài phạm vi.

## Sơ đồ và vai trò

```mermaid
flowchart LR
  subgraph T["Stream-aligned team · Nhóm Chưa Có Tên"]
    PM["Huy · PM kiêm frontend · có"]
    DATA["Linh · dữ liệu mẫu · có"]
    TEST["Tấn · kiểm thử, người dùng · có"]
    AIE["AI Engineer kiêm Evals · thiếu · Huy tạm giữ"]
    UX["UX thẻ đối chiếu · cần trong 6 tháng"]
  end
  TA["TA cố vấn nghiệp vụ · thiếu · hợp tác"]
  SEC["Phụ trách dữ liệu, bảo mật · thiếu · hợp tác"]
  IT["IT và phụ trách dữ liệu của chương trình"]
  TA -- "đúng format, xác nhận đáp án" --> DATA
  DATA -- "bộ đề có đáp án" --> AIE
  AIE -- "kết luận AI" --> PM
  PM -- "bản dùng thử" --> TEST
  TEST -- "lỗi bị lọt, ca test mới" --> DATA
  SEC -. "quy tắc đọc repo, lưu dữ liệu" .-> AIE
  SEC -- "hồ sơ luồng dữ liệu" --> IT
  classDef missing stroke-dasharray: 5 5
  class AIE,UX,TA,SEC missing
```

| Vai trò | Hiện tại: có / thiếu | Sau 6 tháng: cần có / còn thiếu | Trách nhiệm |
| --- | --- | --- | --- |
| PM kiêm frontend | Có · Huy | Cần có | Phạm vi AI, cổng Mức 0–2, chỉ số; trang kiểm và thẻ đối chiếu; A ở các việc nội bộ trong RACI |
| Dữ liệu mẫu | Có · Linh (dựng đề, rubric, bài nộp mẫu ngày 19) | Cần có | Repo mẫu, file yêu cầu dạng dữ liệu; R ở dòng soạn file yêu cầu và bộ đề |
| Kiểm thử, người dùng | Có · Tấn (kịch bản test, tổng hợp 3 phiên ngày 19) | Cần có | Thử với học viên, đo tỷ lệ bắt được file sai tên; R ở dòng theo dõi tỷ lệ TA sửa và số lần báo Đạt sai |
| AI Engineer kiêm Evals | Thiếu; **Huy tạm giữ** đến khi bổ sung, nên Huy là R và A ở dòng tạm dừng trong [RACI](02-pitch-raci.md) | Cần có người riêng | Bộ kiểm, prompt, chạy bộ đề sau mỗi lần đổi. Khi có người riêng, người này nhận R ở dòng tạm dừng, Huy giữ A |
| Cố vấn nghiệp vụ (TA) | Thiếu | Cần có | Định nghĩa "đúng format", ghi đáp án bộ đề, xác nhận cổng |
| Phụ trách dữ liệu, bảo mật | Thiếu | Cần có | Soạn hồ sơ luồng dữ liệu cho IT, quy tắc đọc repo và xử lý khóa API bị lộ |
| UX cho sản phẩm AI | Chưa cần | Cần theo đợt ở tầng Tiếp theo | Thẻ đối chiếu đạt mức học viên bắt được ít nhất 80% file sai tên |

## Thứ tự bổ sung 3 vị trí

| Thứ tự | Vị trí | Tự tuyển / thuê ngoài / hợp tác | Vì sao cần ở thứ tự này |
| ---: | --- | --- | --- |
| 1 | Cố vấn nghiệp vụ: TA từng chấm bài nộp | Hợp tác, bán thời gian | Đây là chỗ nghẽn đầu tiên: trong nhóm không ai được quyền định nghĩa "đúng format" cho từng lab. Thiếu TA thì không có đáp án để đo AI, và cổng Mức 0 không có người xác nhận |
| 2 | AI Engineer kiêm Evals | Tự tuyển | Cần ngay sau khi có đáp án: chưa có AI chạy thật, mà cổng Mức 1 đòi 0 lần báo Đạt sai trên ít nhất 300 repo. Đây là năng lực lõi nên giữ trong team; Huy đang kiêm cả PM lẫn vai này nên không kéo dài được |
| 3 | Phụ trách dữ liệu, bảo mật | Hợp tác theo đợt | Chỉ cần trước khi đọc repo của học viên ngoài nhóm (lớp thử). Repo chứa họ tên, MSSV, có thể lộ khóa API, và [Bài 1](01-stakeholder.md) xếp IT là người thận trọng có thể chặn. Thiếu hồ sơ này thì lớp thử không mở được |

UX được đẩy ra sau 6 tháng. Lỗi tin AI quá mức ở buổi thử ngày 19 nhóm xử lý trước bằng Next Change (thẻ đặt hai tên file cạnh nhau) do Huy làm, chưa cần người riêng.
