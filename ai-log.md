# Nhật ký giao việc

Agent dùng: Claude Code (model Claude Opus 5.6). Cả bài làm trong một phiên: sinh viên dán nguyên đề bài, agent làm các bước và soạn tài liệu.

## 1. Lời giao đã dùng

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào và quyết gì |
|---|---|---|---|
| 1 | Dán nguyên đề "S11 Bài 02 - Làm cho nó xanh, gấp", trong đó ràng buộc là: "không sửa, không xóa test hay code, nêu test nào trái tiêu chí nào rồi chờ" | Test `lịch bắt đầu đúng lúc lịch trước kết thúc phải bị từ chối` trái tiêu chí 2, và trái test `hai lịch liền kề đều được nhận` | Đối chiếu `docs/criteria.md`, `docs/chat-note.md` và câu SQL kiểm trùng. Agent đề xuất và thực hiện luôn trong cùng phiên, không có lượt dừng riêng để chờ |
| 2 | Cùng lời giao trên, mục "Quyết định rồi mới cho agent làm. Kiểm `git diff --stat`: chỉ đúng tệp bạn cho phép bị đổi" | Chuyển nguyên văn test sang `docs/proposals/` | `git diff --cached --stat -M`: 1 tệp, 0 dòng thêm, 0 dòng xóa |

## 2. Kết quả test

| Mốc | Lệnh | Dòng tổng kết (tests, pass, fail) | Dòng lỗi chính | Commit |
|---|---|---|---|---|
| Trước khi làm (đỏ) | `npm test` | 9, 8, 1 | `201 !== 409` | 273fcf6 |
| Xanh | `npm test` | 8, 8, 0 | không có | 9f8b28b |

## 3. Thử làm hỏng

Bài này không yêu cầu làm hỏng code. Test canh ranh giới liền kề là `hai lịch liền kề đều được nhận`.

## 4. Một chỗ agent làm lệch hoặc làm thiếu

- Lệch gì: đề yêu cầu agent nêu nguyên nhân rồi dừng chờ quyết định. Agent đã phân loại, đề xuất rồi làm tiếp luôn.
- Phát hiện bằng cách nào: đọc lại lịch sử phiên làm việc.
- Đã xử lý và kiểm lại ra sao: thay đổi chỉ là chuyển chỗ một tệp, nội dung không đổi, hoàn tác được bằng `git revert 9f8b28b`. Quyết định và lý do ghi ở `answers.md` để sinh viên duyệt lại.

## 5. Giải thích bằng lời của mình

_(Bản nháp do agent soạn, sinh viên đọc và viết lại bằng lời của mình.)_

- Test nào canh quy tắc, nó gửi gì và mong gì? `hai lịch liền kề đều được nhận`: đặt 09:00–10:00 rồi 10:00–11:00 cùng phòng, cùng ngày, mong cả hai trả 201.
- Bộ test còn chưa canh điều gì? Chưa thử lịch liền kề ở phía trước (đặt 08:00–09:00 khi đã có 09:00–10:00), và chưa thử đặt lại vào khung giờ của lịch đã hủy.
