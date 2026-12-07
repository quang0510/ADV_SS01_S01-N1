# Trả lời bài N1: Sắp xếp việc theo hạn, đọc kế hoạch trước

## 1. Bước nào phải chọn **No, keep planning** và vì sao?

Phải dừng lại và chọn **No, keep planning** ngay ở **Bước 1** (và yêu cầu bổ sung lại cả **Bước 2**) trước khi cho agent thực thi:

1. **Bước 1 — "Gọi `sort` trên danh sách đang có, so sánh `due` bằng chuỗi."**
   - **Làm thay đổi danh sách gốc (vi phạm yêu cầu giữ nguyên dữ liệu lịch sử):** Trong JavaScript, `Array.prototype.sort()` sắp xếp **tại chỗ** (in-place), làm thay đổi trực tiếp thứ tự phần tử của mảng đang có (`list` / `tasks`). Đề bài yêu cầu danh sách gốc phải giữ nguyên cho màn hình lịch sử, nên bắt buộc phải sao chép sang một mảng mới (ví dụ `list.slice()` hoặc `[...list]`) rồi mới sắp xếp.
   - **So sánh `due` bằng chuỗi sẽ sai hoặc gây lỗi khi `due` là `null`:** Nếu dùng `a.due.localeCompare(b.due)` sẽ ném lỗi `TypeError` khi gặp việc chưa có hạn (`due: null`). Nếu dùng toán tử so sánh `<` / `>` trực tiếp giữa chuỗi `'YYYY-MM-DD'` và `null` sẽ cho kết quả sai lệch do cơ chế ép kiểu của JavaScript. Cần xử lý tường minh trường hợp `due === null` để xếp sau mọi việc có hạn.

2. **Bước 2 — "Đưa các việc đã xong xuống cuối."**
   - Kế hoạch chỉ nêu chung chung là đưa việc đã xong xuống cuối mà không nói rõ quy tắc sắp xếp **bên trong nhóm việc đã xong**. Theo yêu cầu của chị Linh, trong nhóm đã xong cũng phải sắp xếp theo hạn (hạn sớm trước, cùng hạn giữ thứ tự cũ, `due: null` đứng sau việc có hạn).

## 2. Những trường hợp nào kế hoạch chưa nói tới?

- **Việc chưa có hạn (`due: null`):** Chưa nêu cách xếp các việc có `due: null` đứng sau mọi việc có hạn, cả ở nhóm chưa xong (như `T8`) lẫn nhóm đã xong, và giữ nguyên thứ tự cũ nếu có nhiều việc cùng `due: null`.
- **Các việc có cùng hạn (tính ổn định — stable sort):** Chưa nêu yêu cầu giữ nguyên thứ tự ban đầu của các việc có cùng `due` (ví dụ `T4` và `T6` cùng hạn `'2026-12-08'`).
- **Thứ tự trong nhóm việc đã xong (`done: true`):** Chưa nêu rõ nhóm đã xong cũng phải sắp theo hạn tăng dần (`T3` trước `T5`), cùng hạn giữ thứ tự cũ, và việc đã xong có `due: null` đứng cuối cùng.
- **Trả về mảng mới và giữ nguyên danh sách gốc:** Kế hoạch không đề cập việc tạo mảng mới để không làm biến đổi thứ tự cũng như nội dung của từng việc trong danh sách gốc.
- **Trường hợp biên:** Danh sách rỗng (`[]`) hoặc danh sách chỉ gồm toàn việc đã xong / toàn việc chưa có hạn.
