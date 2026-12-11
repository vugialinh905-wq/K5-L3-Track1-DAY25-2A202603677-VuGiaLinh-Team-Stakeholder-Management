# Bài 3 · Thiết kế AI team

- **Giai đoạn dự án:** chuẩn bị pilot (đã có đề xuất "Go có điều kiện", chưa dùng chính thức).
- **Kiến trúc: tập trung.** Một team AI nhỏ giữ cả agent, tích hợp và đánh giá. *Nhu cầu phối hợp:* lỗi mất tiền cần agent, sổ cái và kế toán xử lý cùng nhau. *Lợi ích:* một người chịu trách nhiệm, một chuẩn đo. *Hạn chế:* dễ xa người dùng, nên team dành lịch ngồi cùng CSKH mỗi tuần.
- **Loại team theo Team Topologies: stream-aligned**, vì team lo trọn một dòng giá trị. **Mục tiêu sở hữu:** *đầu ra* là yêu cầu hoàn phí đóng đúng trong 24 giờ, không mở lại trong 7 ngày; *phạm vi* từ lúc nhận yêu cầu đến khi sổ cái ghi đúng và tin nhắn đã gửi.

## Sơ đồ và vai trò

```mermaid
flowchart LR
    GD["Giám đốc vận hành (chủ pilot)"] --> PM["PM trợ lý hoàn phí · có"]
    PM --> KS["Kỹ sư trưởng agent · có"]
    PM --> DA["Phân tích dữ liệu và đánh giá · thiếu"]
    KS --> BE["Kỹ sư tích hợp sổ cái · thiếu"]
    PM --> TK["Kỹ sư triển khai tại CSKH · thiếu"]
    TK <--> CSKH["Trưởng nhóm và nhân viên CSKH"]
    BE <--> KT["Kế toán trưởng"]
```

| Vai trò | Hiện tại | Sau 6 tháng | Trách nhiệm |
| --- | --- | --- | --- |
| PM trợ lý hoàn phí | Có | Có | Phạm vi, chỉ số, rủi ro kinh tế |
| Kỹ sư trưởng agent | Có | Có | Agent, trace, tạm dừng khi lỗi |
| Kỹ sư tích hợp sổ cái | Thiếu | Cần | Chống trùng, đối soát, quyền ghi sổ |
| Phân tích dữ liệu và đánh giá | Thiếu | Cần | Event, bộ test, đo tác động |
| Kỹ sư triển khai tại CSKH | Thiếu | Cần | Quan sát người dùng, giảm tỉ lệ xem lại |
| Người trực vận hành | Chưa cần riêng | Cần nếu mở rộng | Theo dõi, ứng cứu sự cố |

*"Có" là vai trò đã ghi trong hồ sơ Lab 13 của dự án (tình huống mô phỏng).*

## Thứ tự bổ sung 3 vị trí

| Thứ tự | Vị trí | Cách bổ sung | Vì sao cần lúc này |
| ---: | --- | --- | --- |
| 1 | Kỹ sư tích hợp sổ cái | Hợp tác: mượn từ IT / kế toán bán thời gian | Hai lỗi mất tiền (ca 7, 20) chặn ngày bắt đầu pilot |
| 2 | Phân tích dữ liệu và đánh giá | Thuê ngoài bán thời gian | Chi phí đang dựa trên phút giả lập; cần số đo thật từ tuần 1 để quyết định |
| 3 | Kỹ sư triển khai tại CSKH | Tự tuyển | Sau khi chạy an toàn và đo được, nút thắt là giảm xem lại để còn tiết kiệm |
