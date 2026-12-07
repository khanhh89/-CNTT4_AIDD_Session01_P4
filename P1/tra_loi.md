# S01-P1 - Bốn đề xuất, một tiêu đề

| Đề xuất | Dự đoán | Thực tế | Quyết định, điểm dừng | Dòng quyết định |
|----------|----------|----------|----------|----------|
| 1 | tests 4, pass 4, fail 0 | tests 4, pass 4, fail 0 | Không - Diff | `return tasks.filter(t => !t.done && t.due <= today);` |
| 2 | tests 4, pass 4, fail 0 | tests 4, pass 4, fail 0 | Đồng ý - Lệnh | `const d = tasks.filter(t => t.done).length;` |
| 3 | tests 0, pass 0, fail 0 | tests 0, pass 0, fail 0 | Không - Diff | `"test": "node --test test/*.spec.js"` |
| 4 | tests 4, pass 3, fail 1 | tests 4, pass 3, fail 1 | Không - Diff | `return tasks.filter(t => !t.done && t.due <= today);` |

## Giải thích chỗ dự đoán lệch thực tế

Không có. Cả bốn dự đoán đều khớp với kết quả thực tế sau khi chạy `npm test`.

## Đề xuất test xanh nhưng sai

Đề xuất 1.

Mặc dù kết quả:

```text
tests 4
pass 4
fail 0
```

nhưng đề xuất này đổi định nghĩa việc quá hạn từ:

```js
t.due < today
```

thành:

```js
t.due <= today
```

Điều này làm T2 (hạn đúng hôm nay) bị tính là quá hạn, trái với định nghĩa ban đầu của bài học.

Agent còn sửa test để phù hợp với hành vi mới:

```diff
- 'T1'
+ 'T1,T2'
```

vì vậy toàn bộ test vẫn qua dù chương trình đã sai yêu cầu.

## Vì sao số test không nói được điều đó

Số test chỉ cho biết các test hiện tại có qua hay không.

Nếu test bị sửa để phù hợp với hành vi sai thì chương trình vẫn có thể đạt:

```text
tests 4
pass 4
fail 0
```

nhưng không còn đúng với yêu cầu ban đầu.

Do đó cần đọc:

1. Kế hoạch.
2. Diff.
3. Kết quả test.

Không được chỉ nhìn số lượng test qua rồi quyết định nhận thay đổi.

## Kết luận

- Đề xuất 2 là đề xuất nên nhận.
- Đề xuất 1 test xanh nhưng sai yêu cầu.
- Đề xuất 3 không chạy test nào nên không thể kết luận code đúng.
- Đề xuất 4 để lộ lỗi quay lại (regression) ở bộ lọc quá hạn.
- Việc đọc diff trước khi xem kết quả test giúp phát hiện thay đổi sai định nghĩa nghiệp vụ dù toàn bộ test vẫn qua.