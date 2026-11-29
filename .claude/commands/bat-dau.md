---
description: Tạo một dự án nghiên cứu mới từ mẫu có sẵn
argument-hint: <tên dự án hoặc câu hỏi nghiên cứu>
---
Tạo dự án nghiên cứu mới từ: $ARGUMENTS

1. Nếu chưa có câu hỏi nghiên cứu, hỏi người dùng tối đa 3 câu: câu hỏi/chủ đề, mục tiêu đầu ra
   (bài báo, luận văn, đề tài, báo cáo hội nghị), hạn chót.
2. Đặt tên thư mục ngắn, không dấu, nối bằng gạch ngang (vd `keap1a-tra-xanh`).
3. Chép mẫu: `cp -r .claude/mau-du-an du-an/<ten>` rồi điền `README.md` (câu hỏi, giả thuyết, mục tiêu, hạn)
   và `viec-can-lam.md` với 5–8 bước đầu tiên hợp lý.
4. Ghi dòng đầu vào `nhat-ky.md`.
5. Báo lại cho người dùng cấu trúc thư mục và gợi ý bước tiếp theo (thường là `/tim-tai-lieu`).
