# Bài 3 · Thiết kế AI team

- **Giai đoạn dự án:** đã có prototype giả lập và test 3 người; chưa có AI chạy thật.
- **Kiến trúc: tập trung.** *Phối hợp:* yêu cầu nộp bài, bộ đáp án, AI và giao diện phải đổi cùng nhau. *Lợi ích:* ba người dùng chung một cách đo, sửa nhanh. *Hạn chế:* khi thêm track dễ nghẽn, cần mỗi track một người đầu mối.
- **Team Topologies: stream-aligned**, vì giữ trọn một dòng việc của học viên. **Mục tiêu:** *đầu ra* là bài lab được nộp đúng tên repo và đủ file ngay lần đầu; *phạm vi* từ yêu cầu của lab đến lúc học viên đối chiếu xong, không gồm chấm nội dung.

## Sơ đồ và vai trò

```mermaid
flowchart LR
    TA["Cố vấn TA · thiếu"] --> Linh["Linh: dữ liệu mẫu, đáp án · có"]
    Linh --> AI["AI Engineer · thiếu"]
    AI --> Huy["Huy: PM, giao diện · có"]
    Huy --> Tan["Tấn: kiểm thử · có"]
    Tan --> Linh
    Data["Phụ trách dữ liệu · thiếu"] -.-> AI
```

| Vai trò | Hiện tại | Sau 6 tháng | Trách nhiệm |
| --- | --- | --- | --- |
| PM kiêm giao diện (Huy) | Có | Có | Phạm vi, ưu tiên, màn hình |
| Dữ liệu mẫu (Linh) | Có | Có | Repo mẫu, đáp án, yêu cầu từng lab |
| Kiểm thử người dùng (Tấn) | Có | Có | Phiên test, số lỗi bị lọt |
| Cố vấn nghiệp vụ (TA) | Thiếu | Cần | Định nghĩa "đúng format" |
| AI Engineer kiêm đánh giá | Thiếu | Cần | Bản AI kiểm, đo trên bộ đáp án |
| Phụ trách dữ liệu / bảo mật | Thiếu | Cần | Quyền đọc repo, quy tắc lưu dữ liệu |
| Thiết kế UX | Chưa cần riêng | Cần theo đợt | Giúp người dùng nhận ra kết quả không chắc |

## Thứ tự bổ sung 3 vị trí

| Thứ tự | Vị trí | Cách bổ sung | Vì sao cần lúc này |
| ---: | --- | --- | --- |
| 1 | Cố vấn nghiệp vụ (TA) | Hợp tác bán thời gian | Chưa có người chấm xác nhận thế nào là đúng thì không lập được đáp án |
| 2 | AI Engineer kiêm đánh giá | Tự tuyển | Có đáp án rồi thì cần bản AI thật để đo |
| 3 | Phụ trách dữ liệu / bảo mật | Hợp tác theo đợt | Cần trước khi đọc repo của học viên ngoài nhóm |
