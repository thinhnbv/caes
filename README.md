# CAES - Compression and AES-128-CTR for IoT Sensor Nodes

Kiến trúc phần cứng nén dữ liệu cảm biến kết hợp AES-128-CTR nhằm giảm năng lượng truyền thông cho nút IoT trong tòa nhà xanh.

## Mục tiêu hội thảo

ATiGB 2027, 09–10/07/2027, Đà Nẵng, Việt Nam. Hạn nộp bài đầy đủ: 30/03/2027.

## Cấu trúc kho mã

| Thư mục | Mô tả |
|---------|-------|
| `docs/` | Bản đặc tả, tài liệu giao diện, ghi chú thiết kế |
| `rtl/` | Thiết kế RTL (MOD-01 … MOD-16) |
| `tb/` | Testbench, bench KAT, kịch bản stall/lỗi/nonce |
| `ref/` | Mô hình tham chiếu Python |
| `data/` | Dữ liệu gốc (không đưa tệp lớn), tệp `.mem` |
| `scripts/` | Tiền xử lý, mô phỏng, trích báo cáo Vivado, mô hình năng lượng |
| `vivado/` | Dự án Vivado, ràng buộc XDC, Tcl |
| `sw/` | Chương trình C cho ARM Cortex-A9 |
| `results/` | CSV số liệu, biểu đồ |
| `paper/` | Bản thảo, hình, trích dẫn |

## Lõi AES

Sử dụng lõi AES-128 mã nguồn mở của [secworks/avnet-aes](https://github.com/secworks/avnet-aes) (hoặc kho tương đương của secworks). Kiểm tra giấy phép trước khi tích hợp.

## Quy ước

- Nhánh `main`: ổn định.
- Nhánh `dev`: tích hợp.
- Nhánh `feature/<ma-task>`: mỗi công việc theo WBS (Mục 9 của SPEC-CAES-001).
- Mỗi commit tham chí ít nhất một mã task.

## Cách bắt đầu

1. Clone kho này.
2. Thêm lõi AES của secworks vào thư mục `rtl/aes_core/` (hoặc làm submodule tùy giấy phép).
3. Chạy mô hình tham chiếu Python trong `ref/` để sinh vector kiểm thử.
4. Thiết kế RTL theo tài liệu giao diện `docs/ICD-CAES-001.md`.
