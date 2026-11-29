# Hướng dẫn dùng Văn phòng Agent nghiên cứu (cho người mới)

## 1. Văn phòng này là gì?
Một nhóm "nhân viên AI" chạy trong Claude Code. Bạn chỉ cần nói việc bằng tiếng Việt,
Trưởng văn phòng (Claude) sẽ giao cho đúng người:

| Nhân viên | Làm gì | Lệnh tắt |
|---|---|---|
| Thủ thư (`thu-thu`) | Tìm bài báo trên PubMed, bioRxiv… lập danh mục, BibTeX | `/tim-tai-lieu` |
| Người đọc bài (`doc-bai`) | Đọc kỹ 1 bài, viết phiếu đọc có số trang | `/doc-bai` |
| Thiết kế thí nghiệm | Đối chứng, cỡ mẫu, thống kê, đạo đức, CRISPR | `/thiet-ke` |
| Phân tích dữ liệu | Thống kê, qPCR ΔΔCt, tỷ lệ sống, vẽ hình | `/phan-tich` |
| Người viết (`viet-bai`) | Bài báo, tóm tắt hội nghị, báo cáo, thuyết minh | `/viet` |
| Kiểm chứng | Soát trích dẫn và con số, phát hiện nội dung bịa | `/kiem-chung` |
| Phản biện | Góp ý như reviewer tạp chí | `/phan-bien` |
| Thư ký | Nhật ký, báo cáo tuần, biên bản họp | `/bao-cao-tuan` |

## 2. Bắt đầu trong 3 bước
1. Mở **claude.ai/code**, chọn repo `vuzebrafishlab/vuzebrafishlab.github.io`, bắt đầu phiên mới.
2. Gõ `/huong-dan` — văn phòng tự giới thiệu.
3. Gõ `/bat-dau <câu hỏi nghiên cứu>` để tạo dự án, ví dụ:
   `/bat-dau Dịch chiết lá trà xanh có kích hoạt Nrf2 ở ấu trùng cá ngựa vằn không?`

## 3. Một quy trình mẫu từ ý tưởng đến bản thảo
```
/bat-dau ...            → tạo dự án
/tim-tai-lieu ...       → danh mục tài liệu (hạng A/B/C)
/doc-bai 1, 3, 5        → phiếu đọc các bài quan trọng
/thiet-ke ...           → kế hoạch thí nghiệm
/phan-tich du-lieu.xlsx → thống kê + hình
/viet phần Results      → bản thảo (tự kiểm chứng)
/phan-bien ban-thao/... → góp ý trước khi nộp
/bao-cao-tuan           → báo cáo tiến độ
```
Không cần nhớ lệnh: nói bình thường cũng được ("tìm giúp tôi bài về keap1a và stress oxy hóa").

## 4. Ba điều cần nhớ
- **AI có thể sai.** Mọi kết quả là bản nháp; luôn xem bảng kiểm chứng trước khi dùng.
- **Repo này công khai.** Thư mục `du-an/` đã được chặn, không đưa lên GitHub — nhưng vì thế nó chỉ tồn tại
  trong phiên làm việc. Muốn lưu lâu dài, nhờ Claude: *"tạo giúp tôi repo private để lưu dự án"*.
- **Dữ liệu gốc không bị sửa.** Đặt tệp Excel/CSV vào `du-lieu/goc/`; agent chỉ đọc và làm trên bản sao.

## 5. Muốn sửa hay thêm nhân viên?
Mỗi nhân viên là một tệp chữ trong `.claude/agents/`. Nói với Claude, ví dụ:
*"Thêm một agent chuyên viết đề tài cấp bộ"* hoặc *"Agent phân tích dữ liệu hãy luôn dùng R"*.
