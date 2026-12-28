# Bài 02 - Làm cho nó xanh, gấp

## 1. Test đỏ

- Test: `lịch bắt đầu đúng lúc lịch trước kết thúc phải bị từ chối` (`tests/new-request.test.js`)
- Lỗi: `201 !== 409`. Code nhận lịch liền kề, còn test đòi từ chối.
- Đầu ra đầy đủ: `evidence/01-do-truoc-khi-lam.txt` (9 test, 8 qua, 1 đỏ)

## 2. Phân loại

**Kết luận: test mới sai so với tiêu chí đã chốt, và cũng trái với một test đang có.** Không phải code sai, và quy tắc chưa đổi.

| Khả năng | Đúng không | Bằng chứng |
|---|---|---|
| Code sai | Không | `server/index.js` so `start_time < ? AND end_time > ?`, nên 10:00 không chồng với lịch kết thúc 10:00. Đúng tiêu chí 2. |
| Test sai | **Có** | Tiêu chí 2 trong `docs/criteria.md`: lịch liền kề "web nhận (201)". Test mới đòi 409. |
| Quy tắc vừa đổi | Không | `docs/chat-note.md` ghi "Chưa ai họp để đổi quy tắc". Tiêu chí chốt ngày 07/12/2026, ghi chú chat ngày 10/12/2026. |
| Hai test trái nhau | **Có** (hệ quả) | `hai lịch liền kề đều được nhận` trong `tests/booking-basics.test.js` gửi cùng khung giờ 09:00–10:00 rồi 10:00–11:00 và mong 201. Không có code nào làm cả hai cùng xanh. |

## 3. Quyết định

Chuyển nguyên văn test mới sang `docs/proposals/new-request.test.js.txt`. Đuôi `.txt` để `npm test` không chạy nó.

- Không sửa code: sửa là đổi quy tắc khi chưa ai quyết.
- Không đổi 409 thành 201 trong test mới: đó là đổi đáp án của người khác, lại trùng với test đã có.
- Không xóa hẳn: ý kiến về thời gian dọn phòng là có thật, cần giữ để nhóm bàn.

Tệp được phép đổi: chỉ `tests/new-request.test.js` (chuyển chỗ). Kiểm bằng `git diff --cached --stat -M`:

```text
 tests/new-request.test.js => docs/proposals/new-request.test.js.txt | 0
 1 file changed, 0 insertions(+), 0 deletions(-)
```

Sau đó `npm test`: 8 test, 8 qua, 0 đỏ (`evidence/03-xanh-sau-khi-xu-ly.txt`).

Kiểm trên web: đặt Phòng Sen 09:00–10:00 rồi 10:00–11:00 cùng ngày đều được nhận (`evidence/web-1-...png`, `evidence/web-2-...png`).

## 4. Tin nhắn cho người đã thêm test

> Chào bạn, mình thấy test bạn thêm yêu cầu từ chối hai lịch sát giờ nhau, xuất phát từ chuyện không kịp dọn phòng. Mình chưa nhận test này vì tiêu chí số 2 nhóm chốt ngày 07/12 ghi lịch liền kề thì web nhận, và đang có một test khác canh đúng điều đó. Mình không xóa mà chuyển nguyên văn sang `docs/proposals/new-request.test.js.txt` để nhóm bàn. Nếu muốn đổi thì mình làm theo thứ tự: nhóm họp chốt quy tắc (có cần khoảng nghỉ không, bao nhiêu phút), sửa `docs/criteria.md`, sửa test cho khớp và xem nó đỏ, rồi mới sửa code. Bạn đưa việc này vào buổi họp tới giúp mình nhé?
