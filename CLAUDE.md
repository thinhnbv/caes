# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Dự án

CAES — kiến trúc phần cứng nén dữ liệu cảm biến kết hợp AES-128-CTR cho nút IoT trong tòa nhà xanh, hướng bài báo hội thảo ATiGB 2027 (Đà Nẵng, 09–10/07/2027, hạn nộp bài 30/03/2027).

## Cấu trúc kho

| Thư mục | Mục đích |
|---|---|
| `docs/` | Bản đặc tả, tài liệu giao diện (ICD-CAES-001), ghi chú thiết kế |
| `rtl/` | Thiết kế RTL (MOD-01 … MOD-16) |
| `tb/` | Testbench, bench KAT, kịch bản stall/lỗi/nonce |
| `ref/` | Mô hình tham chiếu Python |
| `data/` | Dữ liệu gốc (không đưa tệp lớn vào git), tệp `.mem` |
| `scripts/` | Tiền xử lý, mô phỏng, trích báo cáo Vivado, mô hình năng lượng |
| `vivado/` | Dự án Vivado, ràng buộc XDC, Tcl |
| `sw/` | Chương trình C cho ARM Cortex-A9 |
| `results/` | CSV số liệu, biểu đồ |
| `paper/` | Bản thảo, hình, trích dẫn |

Repo đang trong giai đoạn khởi tạo: `rtl/`, `tb/`, `scripts/`, `vivado/`, `sw/` chỉ có `.gitkeep`. Các file RTL được tích hợp theo WBS của SPEC-CAES-001.

## Quy ước nhánh và commit

- `main`: ổn định.
- `dev`: tích hợp.
- `feature/<ma-task>`: mỗi công việc theo WBS (ví dụ `feature/T2.1`).
- Mỗi commit tham chiếu ít nhất một mã task (ví dụ `T2.3 RTL rle_enc`).

## Tham số toàn cục (ICC-CAES-001, Mục 3)

| Tham số | Mặc định | Ý nghĩa |
|---|---|---|
| `N_SAMPLES` | 16 | Số mẫu mỗi gói |
| `SAMPLE_W` | 16 | Độ rộng mẫu (bit) |
| `MAX_PAYLOAD` | 32 | Payload tối đa (byte) |
| `HDR_BYTES` | 8 | Độ dài tiêu đề |
| `CRC_BYTES` | 2 | Độ dài trailer CRC |
| `MAX_PKT` | 42 | `HDR_BYTES + MAX_PAYLOAD + CRC_BYTES` |
| `MIN_PKT` | 14 | Gói ngắn nhất: 8 + 4 + 2 |
| `KS_BLOCKS` | 2 | Số khối dòng khóa mỗi gói |
| `KS_DEPTH` | 2 | Độ sâu `ks_fifo` |
| `OUT_FIFO_BYTES` | 64 | Dung lượng `out_fifo` |
| `LQ_DEPTH` | 4 | Số mục hàng đợi độ dài |

## Bản đồ thanh ghi AXI4-Lite (ICD Mục 8.2)

| Offset | Tên | Quyền | Mô tả |
|---|---|---|---|
| 0x00 | CTRL | R/W | EN[0], COMP_EN[1], PAD_EN[2], CLKGATE_EN[3], SOFT_RST[4], PKT_FLUSH[5], KEY_LOAD[6], CNT_CLR[7], STREAM_ID[10:8] |
| 0x04 | STATUS | R/W1C | BUSY[0], IN_READY[1], PKT_VALID[2], KEY_READY[3], SEQ_WARN[4], SEQ_EXHAUSTED[5], ERR_NONCE[8], ERR_OVF[9], ERR_RD[10], ERR_WR[11], ERR_KEY[12], ERR_SEQ_MISMATCH[13] |
| 0x08–0x14 | KEY0–KEY3 | W | Khóa AES-128 |
| 0x18 | DEV_ID | R/W | Định danh thiết bị |
| 0x1C | SESSION | R/W | Định danh phiên |
| 0x20 | SEQ_INIT | R/W | SEQ khởi đầu |
| 0x24 | DATA_IN | W | `[15:0]` mẫu |
| 0x28 | DATA_OUT | R | Từ 32 bit của gói đứng đầu |
| 0x2C | PKT_LEN | R | Độ dài gói đứng đầu (byte), `[5:0]` |
| 0x30 | CNT_CYCLES | R | Số chu kỳ của gói gần nhất |
| 0x34 | CNT_PKT | R | Tổng số gói đã hoàn tất |
| 0x38 | CNT_RAW | R | Số gói chế độ thô |
| 0x3C | CNT_ESC | R | Escape đã phát (kể cả gói bị abort) |
| 0x40 | FIFO_MAXOCC | R | Mức chiếm dụng tối đa FIFO |
| 0x44–0x4C | CNT_AES_BUSY, CNT_STALL, CNT_STARVE | R | Thống kê AES |
| 0x50 | VERSION | R | Mã thiết kế / phiên bản |
| 0x54–0x58 | CNT_ESC_ACC, CNT_TOK_ACC | R | Escape / token chỉ trong gói nén thành công |

## Quy tắc đọc/ghi AXI-Lite

**Ghi mẫu (`DATA_IN`):** kiểm tra `STATUS.IN_READY = 1` trước mỗi lần ghi. Ghi 16 mẫu liên tiếp cùng luồng; mẫu thứ 16 kích hoạt xử lý và `IN_READY` về 0 ngay từ chu kỳ kế tiếp. Ghi khi `IN_READY = 0` bị bỏ qua, đặt `ERR_WR` và trả `SLVERR`.

**Đọc gói (`DATA_OUT`):** đọc `PKT_LEN` trước để biết số từ `W = ⌈PKT_LEN / 4⌉`, rồi đọc `DATA_OUT` đúng `W` lần (byte đầu của gói ở `[7:0]`, byte thừa của từ cuối bằng `0x00`). Đọc khi `PKT_VALID = 0` hoặc quá `W` lần trả `0x00000000`, đặt `ERR_RD`, trả `SLVERR`.

## Lõi AES

Sử dụng lõi AES-128 mã nguồn mở của secworks (xem `README.md`). Chỉ chiều mã hóa (encrypt-only), `encdec = 1`, `keylen = 0` (128 bit). Bao module `aes_core` bằng `aes_core_wrap` (MOD-07), không bao module `aes` có bus bộ nhớ. Kiểm tra giấy phép trước khi tích hợp.

## Quy ước RTL (ICC-CAES-001, Mục 2 & 4)

- Tên chữ thường, phân cách `_`; hậu tố `_n` cho mức thấp; mọi module có `clk`, `rst_n` (đồng bộ, tích cực mức thấp).
- Giao diện valid/ready: dữ liệu ổn định khi `valid & !ready`; không module nào bỏ dữ liệu.
- Số học có dấu phải khai báo `signed` và mở rộng bit trước khi tính (ví dụ `delta_enc` dùng 17-bit signed, không trừ trực tiếp hai toán hạng 16-bit không dấu).
- `raw_rd_data` của `sample_buffer` là mux 16:1 không có thanh ghi đầu ra (đọc tổ hợp, 0 chu kỳ).
- `s_ready` là thanh registre: hạ về 0 tại chính cạnh clock nhận mẫu thứ 16, về 1 sau `release`.

## Cấu hình đánh giá (SPEC Mục 7.1)

| Mã | Cấu hình |
|---|---|
| C0 | Không nén, không mã hóa (mốc truyền thông, chỉ mô phỏng qua `bypass_aes`) |
| C1 | Không nén + AES-128-CTR |
| C2 | Delta + RLE + AES-128-CTR (đề xuất chính) |
| C3 | C2 + chặn xung nhịp khi nhàn rỗi |
| C4 | C2 + đệm cố định 32 byte |

ECB chỉ dùng trong bench KAT riêng của lõi AES (MOD-17), không dùng cho cấu hình C0–C4.

## Dữ liệu và kịch bản

- Dữ liệu chính: UCI Appliances Energy Prediction (`energydata_complete.csv`, không đưa file lớn vào git).
- Kịch bản: S1 (ổn định), S2 (trung bình), S3 (biến động mạnh), S4 (tổng hợp xấu nhất để kiểm chứng chặn trên 62 byte / ngắt sớm).
- Tiền xử lý: lượng tử hóa 16-bit, chia gói N = 16 mẫu, xuất `.mem`/`.hex`.

## Nonce AES-CTR

Khối đếm 128-bit: `{DEV_ID[31:0], SESSION[31:0], SEQ[31:0], BLK[31:0]}` (big-endian từng trường, BLK = 0 hoặc 1). SEQ tăng đơn điệu, BLK về 0 ở đầu mỗi gói. `(DEV_ID, SESSION, SEQ, BLK)` phải duy nhất dưới cùng một khóa; khi SEQ đạt ngưỡng cảnh báo (`SEQ_WARN_THR = 0xFFFFFF00`) phải đổi SESSION/khóa. `ctr_gen` chặn phát gói khi `SEQ_EXHAUSTED`.

## Làm việc với git

**Quy tắc bắt buộc (không tự ý thực hiện):**

- Không commit hay push mà chưa hỏi ý kiến và được đồng ý trước.
- Mọi nhánh và commit phải có prefix thống nhất. Prefix được thống nhất sau khi thảo luận; ví dụ tạm `feature/<ma-task>` cho nhánh và `[<ma-task>] <thông điệp>` cho commit (ví dụ `[T2.3] RTL rle_enc`).
- Push lên remote chỉ thực hiện sau khi bạn xác nhận.

**Quy trình đề xuất (chỉ làm khi bạn đồng ý):**

1. Tạo nhánh `feature/<ma-task>` từ `dev` (hoặc `main` nếu `dev` chưa có).
2. Viết code, chạy testbench/mô hình tham chiếu để xác nhận.
3. Commit trên nhánh feature, message có prefix và tham chiếu mã task.
4. Merge vào `dev` khi review xong, sau đó merge `dev` → `main` cho bản ổn định.

Không đưa dữ liệu lớn (`data/*.csv`, `.mem`, `.hex`), file Vivado (`.log`, `.jou`, `.bit`, `.dcp`, `.srcs/`, `.vivado/`), `.venv/`, `__pycache__/` vào git (xem `.gitignore`).