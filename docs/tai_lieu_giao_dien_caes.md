# TÀI LIỆU GIAO DIỆN (INTERFACE SPECIFICATION)

**Đề tài:** Kiến trúc phần cứng nén dữ liệu cảm biến kết hợp AES-128-CTR cho nút IoT trong tòa nhà xanh
**Mã tài liệu:** ICD-CAES-001  |  **Phiên bản:** 1.1  |  **Ngày cập nhật:** 03/12/2026
**Task:** T1.2 – Chốt định dạng gói, nonce, bản đồ thanh ghi, quy tắc đọc DATA_OUT/PKT_LEN
**Tài liệu gốc:** SPEC-CAES-001 (áp dụng các thay đổi D-01 … D-12 ở Mục 12, tạo thành v1.3)
**Hạn chốt tài liệu:** 18/12/2026 (task T1.2). Mốc M1 của kế hoạch: 27/12/2026.

---

## 1. Mục đích và phạm vi

Tài liệu quy định giao diện giữa các module RTL (MOD-01 … MOD-16), giao diện AXI4-Lite với phần mềm ARM, định dạng gói tin, và các quy tắc kiểm chứng. Mọi module RTL, testbench và mô hình tham chiếu Python phải tuân theo tài liệu này. Khi có mâu thuẫn giữa tài liệu và mã nguồn, tài liệu là chuẩn cho đến khi được sửa đổi theo Mục 14.

Không thuộc phạm vi: giao thức vô tuyến, xác thực thông điệp, quản lý khóa ngoài thiết bị.

---

## 2. Quy ước chung

### 2.1. Xung nhịp và đặt lại

| Mục | Quy ước |
|---|---|
| Xung nhịp | Một miền xung nhịp `clk` cho datapath và AXI-Lite (`s_axi_aclk` nối với `clk`) |
| Đặt lại | `rst_n` đồng bộ, tích cực mức thấp; `SOFT_RST` (CTRL[4]) đặt lại datapath, không xóa KEY, DEV_ID, SESSION |
| Chặn xung nhịp | Chỉ áp dụng cho datapath (Mục 4.15); AXI-Lite luôn hoạt động |
| Đặt tên | Chữ thường, phân cách `_`; hậu tố `_n` cho mức thấp |

### 2.2. Giao thức valid/ready (mọi luồng nội bộ)

1. Chuyển dữ liệu xảy ra tại cạnh lên của `clk` khi `valid = 1` và `ready = 1`.
2. Khi `valid = 1` và `ready = 0`, nguồn giữ `valid` và toàn bộ dữ liệu/sideband không đổi cho đến khi có chuyển giao.
3. `valid` không phụ thuộc tổ hợp vào `ready`. `ready` được phép phụ thuộc tổ hợp vào `valid` nếu không tạo vòng tổ hợp.
4. Không module nào được bỏ dữ liệu: không nhận được thì kéo `ready = 0`.
5. `last` đánh dấu phần tử cuối của một đơn vị truyền và hợp lệ cùng `valid`.

### 2.3. Thứ tự byte

- Mọi trường nhiều byte trong gói (mẫu 16 bit, SEQ 32 bit, giá trị CRC) truyền **byte thấp trước (little-endian)**.
- Khối AES 128 bit (khối đếm, dòng khóa) đánh số byte theo quy ước NIST: byte 0 là byte đầu của chuỗi; khối đếm ghép theo thứ tự trường, big-endian trong từng trường (Mục 5.4).
- Thanh ghi AXI-Lite: byte đầu tiên của luồng gói nằm ở `[7:0]` của từ đầu tiên đọc từ DATA_OUT.

### 2.4. Sideband của luồng byte

| Tín hiệu | Rộng | Ý nghĩa |
|---|---|---|
| `data` | 8 | Dữ liệu byte |
| `valid`, `ready` | 1 | Bắt tay |
| `last` | 1 | Byte cuối của đơn vị truyền |
| `hdr` | 1 | 1 = byte tiêu đề (không mã hóa); 0 = byte payload (cần mã hóa) |

### 2.5. Quy ước viết RTL cho số học có dấu

Mọi giá trị có dấu phải khai báo `signed` tường minh và mở rộng bit trước khi tính. Cấm dùng phép trừ trực tiếp hai toán hạng không dấu độ rộng 16 bit rồi gán sang 17 bit (Mục 4.3).

---

## 3. Tham số toàn cục

| Tham số | Mặc định | Ý nghĩa |
|---|---|---|
| `N_SAMPLES` | 16 | Số mẫu mỗi gói |
| `SAMPLE_W` | 16 | Độ rộng mẫu (bit) |
| `MAX_PAYLOAD` | 32 | Payload tối đa (byte) = `N_SAMPLES × SAMPLE_W / 8` |
| `HDR_BYTES` | 8 | Độ dài tiêu đề |
| `CRC_BYTES` | 2 | Độ dài trailer CRC |
| `MAX_PKT` | 42 | `HDR_BYTES + MAX_PAYLOAD + CRC_BYTES` |
| `MIN_PKT` | 14 | Gói nén ngắn nhất: 8 + 4 + 2 |
| `KS_BLOCKS` | 2 | Số khối dòng khóa sinh trước mỗi gói = `MAX_PAYLOAD / 16` |
| `KS_DEPTH` | 2 | Độ sâu `ks_fifo` (khối 128 bit); ≥ `KS_BLOCKS` |
| `OUT_FIFO_BYTES` | 64 | Dung lượng FIFO dữ liệu của `out_fifo`; ≥ `MAX_PKT`, lũy thừa của 2 |
| `LQ_DEPTH` | 4 | Số mục của hàng đợi độ dài trong `out_fifo`; ≥ `⌊OUT_FIFO_BYTES / MIN_PKT⌋` |
| `COMPRESS_EN` | 1 | Tham số tổng hợp: 0 cho cấu hình C0/C1 (không có bộ nén) |
| `PAD_EN_DEFAULT` | 0 | Giá trị mặc định của CTRL.PAD_EN |
| `SEQ_WARN_THR` | 0xFFFFFF00 | Ngưỡng cảnh báo SEQ |
| `AES_LAT_MAX` | 16 | Độ trễ tối đa của lõi AES (chu kỳ); chốt lại sau khi đo ở T1.3 |

---

## 4. Giao diện module

Ký hiệu hướng: **I** đầu vào, **O** đầu ra. Mọi module có `clk`, `rst_n` (không lặp lại trong các bảng).

### 4.1. Top-level `top_caes`

| Cổng | Hướng | Rộng | Mô tả |
|---|---|---|---|
| `clk`, `rst_n` | I | 1 | Xung nhịp, đặt lại |
| `s_axi_*` | I/O | – | AXI4-Lite slave, 32 bit dữ liệu, 8 bit địa chỉ (Mục 8) |
| `irq_pkt_valid` | O | 1 | Ngắt mức: có gói sẵn sàng (= STATUS.PKT_VALID) |
| `uart_tx_*` (tùy chọn) | O | – | Đường ra UART thay cho AXI |

Cấu hình C0/C1 dùng cùng top với `COMPRESS_EN = 0`: `delta_enc`, `rle_enc`, `mode_sel` được loại bỏ khi tổng hợp và mọi gói dùng chế độ thô. Cấu hình C0 (không mã hóa) chỉ dùng trong mô phỏng đối chứng truyền thông bằng cổng `bypass_aes`, không có trong bản tổng hợp.

### 4.2. `sample_buffer` (MOD-01)

Nhận từng mẫu, giữ đủ `N_SAMPLES` mẫu và giữ nguyên đến khi payload của gói đã được nạp vào `pkt_buf`.

| Cổng | Hướng | Rộng | Mô tả |
|---|---|---|---|
| `s_valid`, `s_ready` | I/O | 1 | Bắt tay nhập mẫu |
| `s_data` | I | 16 | Mẫu |
| `s_stream` | I | 3 | STREAM_ID của gói (chốt tại mẫu đầu; cố định trong gói) |
| `rd_start` | I | 1 | Xung bắt đầu đọc ra cho đường nén |
| `smp_valid`, `smp_ready` | O/I | 1 | Luồng mẫu tới `delta_enc` |
| `smp_data` | O | 16 | Mẫu |
| `smp_first`, `smp_last` | O | 1 | Mẫu thứ 0 / mẫu thứ 15 |
| `raw_rd_addr` | I | 4 | Địa chỉ đọc mẫu cho đường thô |
| `raw_rd_data` | O | 16 | Mẫu tại `raw_rd_addr`; **đọc tổ hợp (0 chu kỳ)**: là hàm tổ hợp của `raw_rd_addr` và nội dung 16 thanh ghi mẫu |
| `full` | O | 1 | Xung 1 chu kỳ khi nhận mẫu thứ 16 |
| `release` | I | 1 | Giải phóng bộ đệm (sau khi payload đã vào `pkt_buf`) |
| `stream_o` | O | 3 | STREAM_ID của gói đang giữ |

Quy tắc:
- `raw_rd_data` là bộ chọn 16:1 trên 256 flip-flop, không có thanh ghi đầu ra. Bên dùng (`pkt_buf`) phải thỏa ràng buộc thời gian của đường `raw_rd_addr → raw_rd_data → thanh ghi pkt_buf`.
- **`s_ready` là thanh ghi**: được xóa về 0 tại chính cạnh clock mà mẫu thứ 16 được chấp nhận (`s_valid & s_ready` với bộ đếm bằng 15), nên ở chu kỳ kế tiếp `s_ready = 0`. Mẫu thứ 17 không bao giờ được chấp nhận trước `release`.
- `s_ready` trở lại 1 sau `release`.
- Với một bank (mặc định) thông lượng nhập bị ngắt trong thời gian xử lý gói; chấp nhận được vì tốc độ lấy mẫu cảm biến thấp hơn nhiều so với tốc độ xung nhịp.

### 4.3. `delta_enc` (MOD-02)

| Cổng | Hướng | Rộng | Mô tả |
|---|---|---|---|
| `smp_*` | I/O | – | Từ `sample_buffer` |
| `dl_valid`, `dl_ready` | O/I | 1 | Luồng tới `rle_enc` |
| `dl_first` | O | 1 | Mẫu anchor (không có delta) |
| `dl_last` | O | 1 | Mẫu cuối gói |
| `dl_sample` | O | 16 | Giá trị mẫu |
| `dl_delta` | O | 17 | `sample[i] − sample[i−1]`, bù hai, có dấu, dải −65535 … +65535 |
| `dl_esc` | O | 1 | 1 nếu `dl_delta < −127` hoặc `> +127` (kể cả −128, giá trị dành riêng) |

Quy tắc: thanh ghi mẫu trước được nạp lại tại mỗi `smp_first`; không giữ trạng thái giữa các gói (FR-02).

**Biểu thức bắt buộc** (mở rộng bit trước khi trừ):

```verilog
wire signed [16:0] dl_delta_w = $signed({1'b0, smp_data}) - $signed({1'b0, prev_sample});
wire               dl_esc_w   = (dl_delta_w < -17'sd127) || (dl_delta_w > 17'sd127);
```

Viết `smp_data - prev_sample` trực tiếp trên hai toán hạng 16 bit không dấu là sai: kết quả bị cắt về 16 bit trước khi mở rộng và mất dấu.

### 4.4. `rle_enc` (MOD-03)

| Cổng | Hướng | Rộng | Mô tả |
|---|---|---|---|
| `dl_*` | I/O | – | Từ `delta_enc` |
| `cb_valid`, `cb_ready` | O/I | 1 | Luồng byte nén tới `pkt_buf` (cổng ghi) |
| `cb_data` | O | 8 | Byte nén |
| `cb_last` | O | 1 | Byte cuối của payload nén |
| `abort` | O | 1 | Xung 1 chu kỳ: dừng nén, payload nén sẽ ≥ 32 byte |
| `done` | O | 1 | Xung 1 chu kỳ: đã phát xong `cb_last` (không `abort`) |
| `comp_len` | O | 6 | Độ dài payload nén (hợp lệ khi `done`) |
| `esc_pkt` | O | 5 | Số token escape đã phát trong gói này (hợp lệ khi `done` hoặc `abort`) |
| `tok_pkt` | O | 5 | Số token (delta và escape, không tính anchor) đã phát trong gói này |
| `stat_valid` | O | 1 | Xung 1 chu kỳ cùng lúc `done` hoặc `abort`, báo `esc_pkt`/`tok_pkt` hợp lệ |
| `esc_cnt_inc` | O | 1 | Xung mỗi token escape đã ghi (đếm cả gói bị `abort`) |

Quy tắc thuật toán (Mục 5.3):
1. Hai byte đầu là anchor (little-endian) của `dl_sample` tại `dl_first`.
2. Với mỗi mẫu không phải anchor: nếu `dl_esc = 0` và trùng `delta` đang chạy thì tăng `run`; ngược lại phát token đang chờ rồi mở token mới.
3. Khi `dl_esc = 1`: phát token đang chờ (nếu có), rồi phát token escape 4 byte.
4. **Điều kiện ngắt sớm:** trước khi ghi bất kỳ token nào, nếu `độ dài hiện tại + kích thước token ≥ 32` thì không ghi token, phát `abort` và tiêu thụ hết các mẫu còn lại của gói để bắt tay hoàn tất.
5. Kết thúc gói không `abort` thì phát token đang chờ cuối cùng; `comp_len ≤ 31`.
6. `run` tối đa 255; nếu vượt thì phát token `run = 255` và mở token mới (không xảy ra với N = 16 nhưng RTL tham số hóa phải thỏa).

**Yêu cầu thời gian cho điều kiện ngắt sớm:** không đặt bộ cộng `cur_len + token_size` trên đường tới hạn. Triển khai bằng hai cờ đăng ký:

```verilog
// cur_len cập nhật cùng nhịp ghi byte; cờ được tính ở chu kỳ trước khi cần dùng
wire room2_nxt = (cur_len_nxt <= 6'd29);  // còn đủ chỗ cho token delta 2 byte (len+2 < 32)
wire room4_nxt = (cur_len_nxt <= 6'd27);  // còn đủ chỗ cho token escape 4 byte (len+4 < 32)
// thanh ghi room2_q, room4_q dùng trực tiếp làm điều kiện ghi token
```

`abort = pending_token_need2 & ~room2_q | pending_token_need4 & ~room4_q`.

### 4.5. `mode_sel` (MOD-04)

| Cổng | Hướng | Rộng | Mô tả |
|---|---|---|---|
| `abort`, `done`, `comp_len`, `esc_pkt`, `tok_pkt`, `stat_valid` | I | – | Từ `rle_enc` |
| `comp_en` | I | 1 | CTRL.COMP_EN (nếu `COMPRESS_EN = 0` thì luôn thô) |
| `mode_valid` | O | 1 | Xung: đã quyết định chế độ |
| `mode` | O | 1 | 1 = nén, 0 = thô |
| `payload_len` | O | 6 | Độ dài payload trước đệm cố định: thô 32; nén `comp_len` |
| `cnt_pkt_inc`, `cnt_raw_inc` | O | 1 | Xung cập nhật bộ đếm gói |
| `cnt_esc_acc_add` | O | 5 | Số cộng vào `CNT_ESC_ACC` (= `esc_pkt` nếu `mode = 1`, ngược lại 0) |
| `cnt_tok_acc_add` | O | 5 | Số cộng vào `CNT_TOK_ACC` (= `tok_pkt` nếu `mode = 1`, ngược lại 0) |

Quyết định: `mode = 1` khi `comp_en = 1`, `done = 1` và `comp_len < 32`; ngược lại `mode = 0`.

### 4.6. `pkt_buf` (MOD-05)

Bộ đệm payload 32 byte, có hai nguồn ghi (đường nén theo byte, đường thô nạp từ `sample_buffer`) và một cổng đọc theo byte.

| Cổng | Hướng | Rộng | Mô tả |
|---|---|---|---|
| `cb_*` | I/O | – | Ghi byte nén từ `rle_enc` |
| `raw_load` | I | 1 | Xung bắt đầu nạp 32 byte thô từ `sample_buffer` |
| `raw_rd_addr` | O | 4 | Địa chỉ mẫu cần đọc (nối `sample_buffer.raw_rd_addr`) |
| `raw_rd_data` | I | 16 | Mẫu đọc tổ hợp (nối `sample_buffer.raw_rd_data`) |
| `raw_done` | O | 1 | Xung: đã nạp xong đường thô |
| `commit` | I | 1 | Xung từ `ctrl_fsm`: chốt `mode` và `payload_len` |
| `rd_start` | I | 1 | Xung bắt đầu đọc payload |
| `pad_en` | I | 1 | Đệm 0x00 đến 32 byte khi đọc |
| `rd_valid`, `rd_ready` | O/I | 1 | Luồng byte payload bản rõ |
| `rd_data` | O | 8 | Byte payload |
| `rd_last` | O | 1 | Byte cuối (kể cả đệm) |
| `rd_len` | O | 6 | Số byte payload sẽ phát (= `payload_len`, hoặc 32 nếu `pad_en`) |
| `busy` | O | 1 | Đang giữ một gói chưa đọc hết |

Quy tắc:
- **Thủ tục nạp thô (16 chu kỳ):** với `a = 0 … 15`, ở chu kỳ `a` đặt `raw_rd_addr = a`; cùng chu kỳ đó ghi `raw_rd_data[7:0]` vào byte `2a` và `raw_rd_data[15:8]` vào byte `2a+1`; sau mẫu 15 phát `raw_done`. Vì `raw_rd_data` là tổ hợp nên không cần chu kỳ chờ.
- Không ghi đồng thời từ hai nguồn; nếu đường nén `abort` thì nội dung đã ghi bị bỏ (đường thô nạp lại toàn bộ).
- `pkt_buf` chỉ nhận gói kế tiếp khi `busy = 0`.

### 4.7. `hdr_pad` (MOD-06)

Chuỗi hóa gói: tiêu đề 8 byte, sau đó payload bản rõ (đệm tùy chọn). Không tính CRC.

| Cổng | Hướng | Rộng | Mô tả |
|---|---|---|---|
| `start` | I | 1 | Bắt đầu phát gói |
| `mode`, `stream`, `seq`, `plen` | I | 1/3/32/6 | Trường tiêu đề; `plen` = `pkt_buf.rd_len` |
| `rd_*` | I/O | – | Nối với cổng đọc `pkt_buf` |
| `t_valid`, `t_ready` | O/I | 1 | Luồng byte ra |
| `t_data` | O | 8 | Byte |
| `t_hdr` | O | 1 | 1 với 8 byte đầu |
| `t_last` | O | 1 | Byte payload cuối |
| `t_idx` | O | 6 | Chỉ số byte payload (0…31) để `ctr_xor` chọn byte dòng khóa |

`seq` lấy từ thẻ SEQ của khối dòng khóa số 0 (Mục 4.10) để bảo đảm trùng khớp với dòng khóa.

### 4.8. `ctr_gen` (MOD-08)

| Cổng | Hướng | Rộng | Mô tả |
|---|---|---|---|
| `dev_id`, `session` | I | 32 | Từ thanh ghi |
| `seq_init` | I | 32 | Giá trị SEQ khởi đầu |
| `seq_load` | I | 1 | Xung nạp `seq_init` (khi `SOFT_RST`/`KEY_LOAD`) |
| `cb_valid`, `cb_ready` | O/I | 1 | Luồng khối đếm tới `aes_core_wrap` |
| `cb_block` | O | 128 | `{dev_id, session, seq, blk}` |
| `cb_seq` | O | 32 | SEQ của khối (thẻ) |
| `cb_blk` | O | 32 | Chỉ số khối trong gói (0 … `KS_BLOCKS`−1) |
| `seq_warn` | O | 1 | `seq ≥ SEQ_WARN_THR` |
| `seq_exhausted` | O | 1 | `seq = 0xFFFFFFFF` đã dùng; ngừng phát khối đếm |
| `err_nonce` | O | 1 | Dính: phát hiện khối đếm lặp hoặc không đơn điệu |

Quy tắc:
- Mỗi gói dùng `KS_BLOCKS` khối đếm liên tiếp `blk = 0 … KS_BLOCKS−1`; sau đó `seq` tăng 1 và `blk` về 0.
- Chỉ phát khối đếm của một gói khi `ks_fifo.space_for_pkt = 1` (tránh trạng thái nửa gói).
- Khi `seq_exhausted`, ngừng phát khối đếm; `ctrl_fsm` chặn gói mới.
- `err_nonce`: so sánh `{seq, blk}` mới với giá trị đã phát trước đó; phải lớn hơn theo thứ tự từ điển.

### 4.9. `aes_core_wrap` (MOD-07)

Bao lõi AES-128 chiều mã hóa. Giao diện phía trên cố định bất kể lõi nào được chọn; phần dưới mô tả ánh xạ cho lõi đã chọn (Mục 13, O-01).

| Cổng | Hướng | Rộng | Mô tả |
|---|---|---|---|
| `key` | I | 128 | Khóa (KEY0..3) |
| `key_load` | I | 1 | Xung nạp và mở rộng khóa |
| `key_ready` | O | 1 | Khóa đã sẵn sàng |
| `in_valid`, `in_ready` | I/O | 1 | Khối đầu vào |
| `in_block` | I | 128 | Khối đếm |
| `in_tag` | I | 64 | Thẻ `{seq, blk}`, chuyển nguyên vẹn tới đầu ra |
| `out_valid`, `out_ready` | O/I | 1 | Khối đầu ra |
| `out_block` | O | 128 | Dòng khóa |
| `out_tag` | O | 64 | Thẻ tương ứng |
| `busy` | O | 1 | Đang xử lý (cho `CNT_AES_BUSY`) |

Quy tắc chung: thứ tự khối vào = thứ tự khối ra; độ trễ không quá `AES_LAT_MAX`; `key_load` khi `busy = 1` là lỗi (STATUS.ERR_KEY).

**Ánh xạ cho lõi `secworks/aes`:** bao module `aes_core` (không bao module `aes` có bus bộ nhớ). Lõi dùng tín hiệu `init` (mở rộng khóa), `next` (xử lý một khối), `ready` (rảnh), `encdec`, `keylen`, `key`, `block`, `result`, `result_valid`.
- Tie `encdec = 1` (mã hóa) và `keylen = 0` (128 bit) để công cụ tổng hợp có thể loại nhánh giải mã; kiểm tra bằng báo cáo utilization.
- `key_load`: phát xung `init`, chờ `ready` xuống rồi lên lại; sau đó `key_ready = 1`.
- Nhận khối: khi `in_valid & in_ready` thì chốt `in_block` vào thanh ghi `block`, chốt `in_tag`, phát xung `next`; `in_ready = ready & ~holding`.
- Xuất khối: khi lõi báo kết quả hợp lệ thì chốt `result` vào thanh ghi đầu ra, đặt `out_valid = 1` kèm `out_tag`; giữ cho đến khi `out_ready`.
- Lõi xử lý một khối tại một thời điểm (không pipeline); thông lượng dòng khóa = 1 khối / độ trễ lõi. Độ trễ thực đo ở T1.3 và đặt vào `AES_LAT_MAX`.

### 4.10. `ks_fifo` (MOD-09)

| Cổng | Hướng | Rộng | Mô tả |
|---|---|---|---|
| `in_valid`, `in_ready`, `in_block`, `in_tag` | I/O | 128/64 | Từ `aes_core_wrap` |
| `out_valid`, `out_ready`, `out_block`, `out_tag` | O/I | 128/64 | Tới `ctr_xor` |
| `occ` | O | 3 | Số khối đang chứa |
| `space_for_pkt` | O | 1 | 1 nếu còn đủ `KS_BLOCKS` chỗ trống |
| `max_occ` | O | 3 | Mức chiếm dụng tối đa kể từ lần xóa bộ đếm |

Độ sâu `KS_DEPTH ≥ KS_BLOCKS`. `space_for_pkt` phải tính cả các khối còn đang ở trong `aes_core_wrap`. Tràn là lỗi nghiêm trọng (STATUS.ERR_OVF).

### 4.11. `ctr_xor` (MOD-10)

| Cổng | Hướng | Rộng | Mô tả |
|---|---|---|---|
| `t_*` | I/O | – | Luồng byte từ `hdr_pad` (có `t_hdr`, `t_idx`) |
| `ks_*` | I/O | – | Khối dòng khóa từ `ks_fifo` (khối `blk = t_idx[4]`) |
| `x_valid`, `x_ready` | O/I | 1 | Luồng byte ra |
| `x_data` | O | 8 | `t_data` (tiêu đề) hoặc `t_data ⊕ ks[t_idx[3:0]]` (payload) |
| `x_hdr`, `x_last` | O | 1 | Chuyển tiếp |
| `seq_err` | O | 1 | 1 nếu thẻ SEQ của dòng khóa khác SEQ trong tiêu đề |

Quy tắc:
- Byte payload thứ `i` dùng byte `i mod 16` của khối `⌊i/16⌋`.
- Khi nhận `t_last`, `ctr_xor` rút đủ `KS_BLOCKS` khối của gói khỏi `ks_fifo` (kể cả khối không dùng) để đồng bộ với gói kế tiếp.
- Không truyền byte payload khi khối dòng khóa chưa sẵn sàng (kéo `t_ready = 0`).

### 4.12. `crc16` (MOD-11)

Tầng nội dòng giữa `ctr_xor` và `out_fifo`.

| Cổng | Hướng | Rộng | Mô tả |
|---|---|---|---|
| `x_*` | I/O | – | Luồng byte từ `ctr_xor` |
| `o_valid`, `o_ready`, `o_data`, `o_last` | O/I | – | Luồng tới `out_fifo`; `o_last` ở byte thứ hai của trailer |

Quy tắc: CRC-16/CCITT-FALSE (đa thức 0x1021, khởi tạo 0xFFFF, không đảo bit, không XOR cuối), tính tuần tự trên **toàn bộ 8 byte tiêu đề và các byte bản mã payload** theo đúng thứ tự phát. Sau byte payload cuối, phát 2 byte trailer **thấp trước** rồi xóa thanh ghi CRC. Vector kiểm tra: CRC của chuỗi ASCII `123456789` bằng `0x29B1`.

### 4.13. `out_fifo` (MOD-12)

Gồm hai cấu trúc chạy song song: FIFO dữ liệu `OUT_FIFO_BYTES` byte và **hàng đợi độ dài** `LQ_DEPTH` mục × 6 bit.

| Cổng | Hướng | Rộng | Mô tả |
|---|---|---|---|
| `i_valid`, `i_ready`, `i_data`, `i_last` | I/O | – | Ghi từ `crc16` |
| `out_space` | O | 1 | 1 nếu còn ≥ `MAX_PKT` byte trống **và** hàng đợi độ dài chưa đầy |
| `pkt_valid` | O | 1 | Hàng đợi độ dài không rỗng (có ít nhất một gói hoàn chỉnh) |
| `pkt_len` | O | 6 | Độ dài (byte) của gói đứng đầu, lấy từ hàng đợi độ dài; 0 nếu rỗng |
| `rd_word` | I | 1 | Xung đọc một từ 32 bit (từ AXI) |
| `rd_data` | O | 32 | Từ 32 bit, byte đầu của gói ở `[7:0]`; byte vượt quá `pkt_len` trong từ cuối bằng 0x00 |
| `rd_last_word` | O | 1 | Từ vừa đọc là từ cuối của gói |
| `flush` | I | 1 | Xóa gói đứng đầu (giải phóng `pkt_len` byte và một mục hàng đợi) |
| `max_occ` | O | 7 | Mức chiếm dụng tối đa của FIFO dữ liệu (byte) |
| `ovf` | O | 1 | Dính: ghi khi đầy (FIFO dữ liệu hoặc hàng đợi độ dài) |

Quy tắc:
- **Ghi:** một bộ đếm byte đếm số byte nhận được cho gói hiện tại; khi nhận `i_last` thì đẩy giá trị đếm (6 bit, ≤ 42) vào hàng đợi độ dài và xóa bộ đếm.
- **Đọc:** `pkt_len` = mục đầu hàng đợi. Con trỏ đọc byte của FIFO dữ liệu tiến thêm **`pkt_len` byte** (không phải `4 × số từ`) khi đọc xong từ cuối; các byte đệm của từ cuối được tạo bằng mặt nạ ở đầu ra, không được lưu trong FIFO. Sau từ cuối, mục đầu hàng đợi được lấy ra, `pkt_len` chuyển sang gói tiếp theo tự động.
- `LQ_DEPTH ≥ ⌊OUT_FIFO_BYTES / MIN_PKT⌋ = 4`. Với quy tắc dành chỗ `out_space` (cần ≥ 42 byte trống trước khi bắt đầu phát một gói), số gói hoàn chỉnh cùng tồn tại trong FIFO thực tế không vượt 2; `LQ_DEPTH = 4` là biên an toàn và `ovf` phát hiện vi phạm.
- `pkt_valid` chỉ lên sau khi đã đẩy mục vào hàng đợi (tức sau byte `i_last`).

### 4.14. `ctrl_fsm` (MOD-13) – tín hiệu điều khiển

| Tín hiệu | Hướng | Mô tả |
|---|---|---|
| `full` (từ `sample_buffer`) | I | Đã đủ 16 mẫu |
| `abort`, `done`, `mode_valid`, `mode`, `payload_len` | I | Từ `rle_enc`/`mode_sel` |
| `raw_done` | I | Đường thô đã nạp |
| `ks_ready_for_pkt` | I | `ks_fifo` có đủ `KS_BLOCKS` khối của gói kế tiếp |
| `out_space` | I | `out_fifo` đủ chỗ cho một gói |
| `seq_exhausted`, `key_ready`, `en` | I | Điều kiện cho phép phát gói |
| `rd_start_sb`, `raw_load`, `commit`, `rd_start`, `hdr_start`, `release` | O | Xung điều khiển |
| `busy` | O | Gói đang trong xử lý |

Bảng trạng thái ở Mục 6.

### 4.15. `clk_gate_ctrl` (MOD-15)

| Cổng | Hướng | Rộng | Mô tả |
|---|---|---|---|
| `gate_en` | I | 1 | CTRL.CLKGATE_EN |
| `wake` | I | 1 | Có yêu cầu ghi DATA_IN hoặc ghi CTRL từ AXI |
| `busy_any` | I | 1 | OR của `busy` (FSM, AES, FIFO còn dữ liệu, `pkt_buf.busy`) |
| `clk_dp` | O | 1 | Xung nhịp cấp cho datapath |
| `gated` | O | 1 | Đang chặn |

Quy tắc:
- Chỉ chặn khi `busy_any = 0` và `wake = 0` liên tục ít nhất 4 chu kỳ; có `wake` thì mở lại. AXI-Lite giữ `WREADY`/`AWREADY` thấp tối đa 2 chu kỳ để datapath thức dậy trước khi nhận mẫu. Với `gate_en = 0`, `clk_dp = clk`.
- **Chọn cài đặt bằng macro biên dịch:**
  - `` `ifdef CAES_FPGA_XILINX ``: dùng nguyên thủy `BUFGCE` (đầu vào CE là tín hiệu đăng ký đồng bộ với `clk`); không tự chế cổng AND/OR trên đường xung nhịp.
  - `` `elsif CAES_SIM_ICG ``: mô hình hành vi chốt-và-AND (latch trong suốt khi `clk = 0`) chỉ dùng trong mô phỏng để SAIF/VCD phản ánh đúng hoạt động chuyển mạch của xung nhịp đã chặn (cho cấu hình C3).
  - Mặc định (`` `else ``): `assign clk_dp = clk;` và `gated` vẫn được tính để thu thống kê. Hành vi chức năng phải giống hệt ba cách cài đặt, vì chỉ chặn khi nhàn rỗi.
- Ràng buộc: các thanh ghi chéo giữa miền `clk` (AXI) và `clk_dp` là đồng bộ cùng nguồn; khai báo cùng một clock trong tệp ràng buộc và kiểm tra báo cáo timing để chắc chắn không có đường chéo bị bỏ qua.

---

## 5. Định dạng gói và thuật toán

### 5.1. Cấu trúc gói

```
+------------------+-----------------------------+---------+
| Tiêu đề (8 byte) | Payload mã hóa (4…32 byte)  | CRC (2) |
|  không mã hóa    |  AES-128-CTR                | trailer |
+------------------+-----------------------------+---------+
```

Độ dài gói `8 + L + 2` với `L = PAYLOAD_LEN`; `MIN_PKT = 14`, `MAX_PKT = 42`.

**Tiêu đề:**

| Byte | Bit | Trường | Mô tả |
|---|---|---|---|
| 0 | [7] | MODE | 0 = thô, 1 = nén |
| 0 | [6:4] | STREAM_ID | Mã luồng cảm biến |
| 0 | [3:0] | RSV | Đặt 0 |
| 1 | [7:0] | PAYLOAD_LEN | `L` (byte): thô 32; nén `comp_len`; đệm cố định 32 |
| 2–5 | – | SEQ | 32 bit, little-endian |
| 6–7 | – | RSV | Đặt 0x0000 |

Trailer: CRC-16 (Mục 4.12), 2 byte thấp trước.

### 5.2. Payload chế độ thô

16 mẫu × 2 byte, little-endian, theo thứ tự thu thập. `L = 32`.

### 5.3. Payload chế độ nén

| Thành phần | Kích thước | Mô tả |
|---|---|---|
| Anchor | 2 byte | Mẫu thứ 0, little-endian |
| Token delta | 2 byte | Byte 0: `delta` (int8, −127 … +127); byte 1: `run` (1 … 255). Nghĩa: `run` mẫu liên tiếp, mỗi mẫu bằng mẫu trước cộng `delta` |
| Token escape | 4 byte | Byte 0: `0x80`; byte 1: `0x00`; byte 2–3: giá trị mẫu 16 bit (little-endian). Nghĩa: một mẫu nhận giá trị tuyệt đối đó |

Mã escape `0x80` (−128) dành riêng nên không dùng làm `delta` hợp lệ. Tổng số mẫu mô tả bởi các token phải bằng 15 (không kể anchor). Bộ giải nén dừng khi đủ 15 mẫu và bỏ qua mọi byte còn lại.

Chặn trên: toàn escape cho 2 + 15 × 4 = 62 byte; bộ nén buộc `abort` nên payload truyền đi không vượt 32 byte (Mục 4.4, quy tắc 4).

### 5.4. AES-128-CTR

Khối đếm 128 bit, theo thứ tự byte từ byte 0 đến byte 15:

| Byte | Trường | Mô tả |
|---|---|---|
| 0–3 | DEV_ID | Big-endian |
| 4–7 | SESSION | Big-endian |
| 8–11 | SEQ | Big-endian |
| 12–15 | BLK | Big-endian, 0 hoặc 1 |

Dòng khóa khối `b` = `AES-128_encrypt(KEY, counter_block(b))`. Bản mã byte `i` = bản rõ byte `i` ⊕ dòng khóa byte `i mod 16` của khối `⌊i/16⌋`.

Ràng buộc nonce: bộ `(DEV_ID, SESSION, SEQ, BLK)` phải duy nhất dưới cùng một khóa (chế độ CTR của NIST SP 800-38A yêu cầu khối đếm duy nhất cho mỗi khối bản rõ). Phần mềm phải đổi `SESSION` hoặc khóa mỗi lần cấp nguồn lại nếu `SEQ_INIT` không được lưu trong bộ nhớ không bay hơi; phần cứng không tự bảo đảm điều này.

### 5.5. Đệm cố định

Khi `PAD_EN = 1`: payload bản rõ được bổ sung byte `0x00` đến 32 byte trước khi XOR; `PAYLOAD_LEN = 32` cho cả hai chế độ. Bộ giải nén lấy đúng 15 mẫu và bỏ phần đệm. MODE vẫn ở dạng rõ trong tiêu đề, nên đệm cố định che độ dài nhưng **không che việc gói thuộc chế độ thô hay nén** (Mục 12, ghi chú bảo mật).

---

## 6. Điều khiển luồng

### 6.1. Máy trạng thái `ctrl_fsm`

| Trạng thái | Hành động | Điều kiện chuyển |
|---|---|---|
| IDLE | Chờ đủ mẫu | `full` và `en` và `key_ready` ⇒ COMPRESS (nếu `COMP_EN`) hoặc LOAD_RAW |
| COMPRESS | Phát `rd_start_sb`; chờ `rle_enc` | `done` hoặc `abort` ⇒ DECIDE |
| DECIDE | Chờ `mode_valid` | `mode = 1` ⇒ COMMIT; `mode = 0` ⇒ LOAD_RAW |
| LOAD_RAW | Phát `raw_load` | `raw_done` ⇒ COMMIT |
| COMMIT | Phát `commit` và `release` | ⇒ WAIT_RES |
| WAIT_RES | Chờ `ks_ready_for_pkt`, `out_space`, không `seq_exhausted` | đủ điều kiện ⇒ STREAM |
| STREAM | Phát `rd_start` và `hdr_start`; luồng byte tự chạy theo valid/ready | byte trailer cuối vào `out_fifo` ⇒ IDLE |

Ghi chú:
- Nén và sinh dòng khóa chạy song song: `ctr_gen` phát khối đếm cho gói kế tiếp ngay khi `ks_fifo` có chỗ, không chờ FSM.
- `release` chỉ phát khi payload đã nằm trong `pkt_buf`.
- `STREAM` không có điều kiện stall riêng: mọi stall đến từ valid/ready của các tầng phía sau.

### 6.2. Định nghĩa bộ đếm

| Bộ đếm | Bắt đầu | Kết thúc / điều kiện đếm |
|---|---|---|
| `CNT_CYCLES` | Sớm hơn của: chu kỳ phát khối đếm đầu tiên của SEQ này (`blk = 0`, `cb_valid & cb_ready`) và chu kỳ nhận mẫu thứ 16 | Chu kỳ ghi byte cuối của trailer (`i_last`) vào `out_fifo` |
| `CNT_AES_BUSY` | – | Số chu kỳ `aes_core_wrap.busy = 1`, cộng dồn |
| `CNT_STALL` | – | Số chu kỳ có `valid = 1`, `ready = 0` tại đầu vào `ctr_xor` |
| `CNT_STARVE` | – | Số chu kỳ `ctr_xor` chờ dòng khóa |
| `CNT_PKT` | – | Số gói hoàn tất |
| `CNT_RAW` | – | Số gói `mode = 0` |
| `CNT_ESC` | – | Tổng số token escape **đã phát, kể cả trong gói sau đó bị `abort`** (đo mức "thử nén") |
| `CNT_ESC_ACC` | – | Số token escape chỉ trong các gói có `mode = 1` (gói nén thành công) |
| `CNT_TOK_ACC` | – | Số token (delta và escape) chỉ trong các gói có `mode = 1` |

Thời gian đọc AXI do phần mềm quyết định, không thuộc `CNT_CYCLES`. Mọi cấu hình C1–C4 dùng cùng định nghĩa; `E_AES` tính từ `CNT_AES_BUSY` và công suất AES.

**Cách báo cáo trong bài:**
- Tỷ lệ escape trên gói nén thành công: `escape_token_ratio = CNT_ESC_ACC / CNT_TOK_ACC`.
- Mức escape khi thử nén (gồm cả gói bị `abort`): `CNT_ESC / CNT_PKT` (escape trung bình mỗi gói); ghi rõ đây là số liệu trước fallback.
- Hai số này không được trộn trong cùng một tỷ lệ.

---

## 7. Kích thước FIFO và bộ đệm

| Bộ đệm | Kích thước | Lý do |
|---|---|---|
| `sample_buffer` | 16 × 16 bit (32 byte) | Một gói; một bank |
| `pkt_buf` | 32 byte | Payload tối đa (nhờ ngắt sớm) |
| `ks_fifo` | `KS_DEPTH` = 2 khối (32 byte) | Đủ cho một gói |
| `out_fifo` dữ liệu | 64 byte | ≥ `MAX_PKT` = 42, lũy thừa của 2 |
| `out_fifo` hàng đợi độ dài | 4 mục × 6 bit | `⌊64 / 14⌋ = 4`; mỗi mục chứa độ dài gói (≤ 42) |
| Thanh ghi nội bộ `rle_enc` | 1 token đang chờ + 1 token escape | Không cần FIFO riêng |

Phân tích worst-case: `rle_enc` ghi tối đa 31 byte vào `pkt_buf`; `ctr_xor` rút đúng 2 khối mỗi gói; `out_fifo` chỉ nhận gói mới khi còn ≥ 42 byte trống và hàng đợi độ dài chưa đầy (`out_space`). Không có đường nào cho phép tràn nếu FSM tuân thủ các điều kiện; tràn được phát hiện bằng `ovf` và STATUS.ERR_OVF.

---

## 8. Giao diện AXI4-Lite và phần mềm

### 8.1. Đặc điểm giao diện

- AXI4-Lite, 32 bit dữ liệu, 8 bit địa chỉ (không gian 256 byte), không burst; mọi ghi dùng `WSTRB = 4'hF`.
- Truy cập theo bề rộng đầy đủ của bus dữ liệu 32 bit; `RDATA` 32 bit.
- Phản hồi: `OKAY` khi thành công; `SLVERR` khi truy cập địa chỉ không hợp lệ, ghi thanh ghi chỉ đọc, ghi `DATA_IN` khi `IN_READY = 0`, ghi KEY khi bận.
- Mỗi truy cập hoàn tất trong tối đa 4 chu kỳ khi datapath không bị chặn xung nhịp (tối đa 6 chu kỳ khi đang đánh thức).
- Ghi `DATA_IN`: logic AXI chỉ đẩy mẫu vào `sample_buffer` khi `s_ready = 1` tại chu kỳ chấp nhận; nếu `s_ready = 0` thì không đẩy, đặt `ERR_WR` và trả `SLVERR`.

### 8.2. Bản đồ thanh ghi

| Offset | Tên | Quyền | Mô tả |
|---|---|---|---|
| 0x00 | CTRL | R/W | Điều khiển (8.3) |
| 0x04 | STATUS | R/W1C | Trạng thái và lỗi dính (8.4) |
| 0x08 | KEY0 | W | Khóa bit [31:0] |
| 0x0C | KEY1 | W | Khóa bit [63:32] |
| 0x10 | KEY2 | W | Khóa bit [95:64] |
| 0x14 | KEY3 | W | Khóa bit [127:96] |
| 0x18 | DEV_ID | R/W | Định danh thiết bị |
| 0x1C | SESSION | R/W | Định danh phiên |
| 0x20 | SEQ_INIT | R/W | SEQ khởi đầu |
| 0x24 | DATA_IN | W | `[15:0]` mẫu; các bit còn lại bị bỏ qua |
| 0x28 | DATA_OUT | R | Từ 32 bit của gói đứng đầu |
| 0x2C | PKT_LEN | R | Độ dài gói đứng đầu (byte), `[5:0]`; 0 nếu không có gói |
| 0x30 | CNT_CYCLES | R | Số chu kỳ của gói gần nhất (6.2) |
| 0x34 | CNT_PKT | R | Tổng số gói đã hoàn tất |
| 0x38 | CNT_RAW | R | Số gói chế độ thô |
| 0x3C | CNT_ESC | R | Escape đã phát, kể cả gói bị `abort` |
| 0x40 | FIFO_MAXOCC | R | `[7:0]` `out_fifo` (byte), `[15:8]` `ks_fifo` (khối), `[23:16]` `pkt_buf` (byte) |
| 0x44 | CNT_AES_BUSY | R | Tổng chu kỳ AES bận |
| 0x48 | CNT_STALL | R | Chu kỳ stall |
| 0x4C | CNT_STARVE | R | Chu kỳ AES đói |
| 0x50 | VERSION | R | `[31:16]` mã thiết kế, `[15:8]` major, `[7:0]` minor; ban đầu `0xCAE5_0101` |
| 0x54 | CNT_ESC_ACC | R | Escape trong gói nén thành công |
| 0x58 | CNT_TOK_ACC | R | Token trong gói nén thành công |

Mọi bộ đếm 32 bit, bão hòa tại `0xFFFFFFFF`; xóa bằng CTRL.CNT_CLR hoặc `SOFT_RST`. KEY đọc về 0. Địa chỉ ngoài bảng trả `SLVERR`.

### 8.3. CTRL (0x00)

| Bit | Tên | Mô tả |
|---|---|---|
| 0 | EN | Cho phép nhận mẫu và phát gói |
| 1 | COMP_EN | 1 = bật nén; 0 = mọi gói thô (bỏ qua nếu `COMPRESS_EN = 0`) |
| 2 | PAD_EN | Đệm cố định 32 byte |
| 3 | CLKGATE_EN | Cho phép chặn xung nhịp |
| 4 | SOFT_RST | Tự xóa; đặt lại datapath |
| 5 | PKT_FLUSH | Tự xóa; xóa gói đứng đầu của `out_fifo` |
| 6 | KEY_LOAD | Tự xóa; nạp KEY0..3 vào AES và nạp `SEQ_INIT` |
| 7 | CNT_CLR | Tự xóa; xóa bộ đếm |
| [10:8] | STREAM_ID | Mã luồng cho gói kế tiếp; có hiệu lực khi nhận mẫu đầu gói |

Thay đổi `COMP_EN`, `PAD_EN`, `STREAM_ID` khi `STATUS.BUSY = 1` có hiệu lực từ gói kế tiếp.

### 8.4. STATUS (0x04)

| Bit | Tên | Loại | Mô tả |
|---|---|---|---|
| 0 | BUSY | RO | Có gói đang xử lý |
| 1 | IN_READY | RO | `sample_buffer` đang nhận được mẫu (= `s_ready`) |
| 2 | PKT_VALID | RO | Có gói hoàn chỉnh trong `out_fifo` |
| 3 | KEY_READY | RO | Khóa đã mở rộng xong |
| 4 | SEQ_WARN | RO | `SEQ ≥ SEQ_WARN_THR` |
| 5 | SEQ_EXHAUSTED | RO | Hết SEQ; ngừng phát gói |
| 8 | ERR_NONCE | W1C | Khối đếm lặp/không đơn điệu |
| 9 | ERR_OVF | W1C | Tràn FIFO dữ liệu, hàng đợi độ dài hoặc `ks_fifo` |
| 10 | ERR_RD | W1C | Vi phạm quy tắc đọc (8.5) |
| 11 | ERR_WR | W1C | Ghi `DATA_IN` khi `IN_READY = 0` |
| 12 | ERR_KEY | W1C | Ghi KEY hoặc `KEY_LOAD` khi bận |
| 13 | ERR_SEQ_MISMATCH | W1C | Thẻ SEQ dòng khóa khác SEQ tiêu đề |

### 8.5. Quy tắc truy cập

**Nhập mẫu**
1. Đặt `CTRL.EN = 1` sau khi nạp khóa (8.6).
2. Trước mỗi lần ghi `DATA_IN`, kiểm tra `STATUS.IN_READY = 1`. Ghi khi `IN_READY = 0` bị bỏ qua, đặt `ERR_WR` và trả `SLVERR`.
3. Ghi đủ 16 mẫu liên tiếp cùng luồng; mẫu thứ 16 kích hoạt xử lý và `IN_READY` về 0 ngay từ chu kỳ kế tiếp.

**Đọc gói (bắt buộc)**
1. Chờ `STATUS.PKT_VALID = 1` (hoặc ngắt `irq_pkt_valid`).
2. Đọc `PKT_LEN` **trước** để biết số từ: `W = ⌈PKT_LEN / 4⌉`. Đọc `PKT_LEN` khóa ngữ cảnh đọc cho gói hiện hành.
3. Đọc `DATA_OUT` đúng `W` lần. Mỗi lần trả 4 byte liên tiếp của gói, byte đầu ở `[7:0]`. Nếu `PKT_LEN` không chia hết cho 4, các byte thừa của từ cuối bằng `0x00` và phần mềm phải bỏ chúng.
4. Sau lần đọc thứ `W`, gói được giải phóng tự động; `PKT_VALID` và `PKT_LEN` chuyển sang gói tiếp theo (hoặc về 0).
5. Hủy giữa chừng bằng `CTRL.PKT_FLUSH`.

Vi phạm: đọc `DATA_OUT` khi `PKT_VALID = 0`, khi chưa đọc `PKT_LEN`, hoặc đọc quá `W` lần ⇒ trả `0x00000000`, đặt `ERR_RD`, phản hồi `SLVERR`.

### 8.6. Trình tự nạp khóa và phiên

1. `CTRL.EN = 0`, chờ `STATUS.BUSY = 0`.
2. Ghi `DEV_ID`, `SESSION`, `SEQ_INIT`.
3. Ghi KEY0..KEY3.
4. Ghi `CTRL.KEY_LOAD = 1`; chờ `STATUS.KEY_READY = 1`.
5. Ghi `CTRL.EN = 1`.

Khi đổi khóa hoặc khi `SEQ_WARN` xuất hiện, lặp lại từ bước 1 với `SESSION` mới.

### 8.7. Ngắt

`irq_pkt_valid` là ngắt mức bằng `STATUS.PKT_VALID`; hạ xuống khi gói cuối cùng được đọc xong hoặc bị `PKT_FLUSH`. Trên Zynq-7000, nối tín hiệu này vào cổng `IRQ_F2P` của khối ZYNQ7 Processing System trong Block Design để đưa vào bộ điều khiển ngắt GIC. Trình điều khiển giai đoạn đầu dùng thăm dò `STATUS.PKT_VALID`; chuyển sang ngắt ở giai đoạn tối ưu năng lượng phía ARM (ngoài phạm vi đo của đề tài).

### 8.8. Mã giả trình điều khiển ARM

```c
// Gửi một gói (16 mẫu) rồi đọc ra
for (i = 0; i < 16; i++) {
    while (!(reg_rd(STATUS) & IN_READY));
    reg_wr(DATA_IN, sample[i] & 0xFFFF);
}
while (!(reg_rd(STATUS) & PKT_VALID));
len   = reg_rd(PKT_LEN);            // phải đọc trước
words = (len + 3) >> 2;
for (w = 0; w < words; w++)
    buf32[w] = reg_rd(DATA_OUT);    // byte thừa của từ cuối = 0x00
// buf32 chứa len byte hợp lệ; bỏ phần còn lại
```

---

## 9. Phía thu và kiểm chứng

### 9.1. Bộ giải nén tham chiếu (Python, `ref_model.py`)

1. Kiểm tra `len ≥ 10`, đọc `PAYLOAD_LEN = L`, kiểm tra `len = 8 + L + 2`.
2. Kiểm tra CRC-16 trên `len − 2` byte đầu; sai CRC thì loại gói.
3. Tạo dòng khóa bằng `(DEV_ID, SESSION, SEQ, BLK)` và giải mã (XOR).
4. `MODE = 0`: lấy 16 mẫu từ 32 byte. `MODE = 1`: giải token đến khi đủ 15 mẫu sau anchor; bỏ qua byte đệm.
5. Kiểm tra SEQ liên tục theo luồng; khoảng trống được ghi nhận là gói mất.

### 9.2. Khẳng định cần có trong testbench

| Mã | Khẳng định |
|---|---|
| A-01 | Mọi giao diện valid/ready: dữ liệu ổn định khi `valid & !ready` |
| A-02 | `rle_enc`: không bao giờ ghi byte thứ 32 trở đi vào `pkt_buf` |
| A-03 | `mode_sel`: `mode = 1` ⇒ `comp_len < 32` |
| A-04 | `hdr_pad`: tiêu đề đúng 8 byte; `PAYLOAD_LEN` khớp số byte payload |
| A-05 | `ctr_gen`: `{seq, blk}` tăng nghiêm ngặt |
| A-06 | `ctr_xor`: sau mỗi gói rút đúng `KS_BLOCKS` khối; thẻ SEQ khớp tiêu đề |
| A-07 | `crc16`: trailer đúng giá trị tham chiếu; thấp trước |
| A-08 | `out_fifo`: `pkt_valid` chỉ lên sau byte `i_last` |
| A-09 | `out_fifo`: không ghi khi đầy; `ovf = 0` trong mọi kịch bản hợp lệ |
| A-10 | AXI: đọc DATA_OUT đúng `⌈PKT_LEN/4⌉` lần giải phóng gói |
| A-11 | Hai gói cùng nội dung nhưng khác SEQ cho bản mã khác nhau |
| A-12 | Không có `valid` mà `data` chứa `X` trong mô phỏng |
| A-13 | `sample_buffer`: sau khi nhận mẫu thứ 16, `s_ready = 0` ở chu kỳ kế tiếp và đến khi `release` |
| A-14 | `delta_enc`: `dl_delta` khớp mô hình tham chiếu với mọi cặp mẫu biên (0 và 65535, 65535 và 0, ±127, ±128) |
| A-15 | `out_fifo`: số mục hàng đợi độ dài bằng số gói đã hoàn tất chưa đọc; `pkt_len` luôn bằng độ dài gói đứng đầu |
| A-16 | `CNT_ESC ≥ CNT_ESC_ACC`; gói `abort` làm tăng `CNT_ESC` nhưng không tăng `CNT_ESC_ACC` |

---

## 10. Vector kiểm thử tham chiếu (golden vectors)

Khóa AES: `000102030405060708090a0b0c0d0e0f`. DEV_ID = `0x00000001`, SESSION = `0x00000001`, STREAM_ID = 0. Mẫu là số nguyên không dấu 16 bit.

Vector kiểm tra thành phần:
- AES-128 ECB, khóa trên, bản rõ `00112233445566778899aabbccddeeff` ⇒ `69c4e0d86a7b0430d8cdb78070b4c55a`.
- CRC-16/CCITT-FALSE của `313233343536373839` (`123456789`) ⇒ `0x29B1`.

### 10.1. Vector A – gói nén có escape (SEQ = 5, không đệm)

Mẫu: `[1000, 1000, 1001, 1001, 1001, 1002, 1002, 1002, 1002, 1300, 1301, 1301, 1301, 1301, 1301, 1301]`

Token: anchor 1000; delta 0 × 1; delta 1 × 1; delta 0 × 2; delta 1 × 1; delta 0 × 3; escape 1300; delta 1 × 1; delta 0 × 5.

| Trường | Giá trị (hex) |
|---|---|
| Payload nén (20 byte) | `e8 03 00 01 01 01 00 02 01 01 00 03 80 00 14 05 01 01 00 05` |
| Tiêu đề | `80 14 05 00 00 00 00 00` |
| Bản mã payload | `f4 da 4f 12 23 e2 c9 9a 17 7f d4 c6 b2 f6 2e 54 53 0b 3c 31` |
| CRC-16 | `0xE341` (trailer thấp trước) |
| Gói đầy đủ (30 byte) | `80 14 05 00 00 00 00 00 f4 da 4f 12 23 e2 c9 9a 17 7f d4 c6 b2 f6 2e 54 53 0b 3c 31 41 e3` |

`MODE = 1`, `L = 20`. Bộ đếm sau gói: `CNT_PKT +1`, `CNT_RAW +0`, `CNT_ESC +1`, `CNT_ESC_ACC +1`, `CNT_TOK_ACC +8`.

### 10.2. Vector B – gói thô do ngắt sớm (SEQ = 6, không đệm)

Mẫu: `[0, 500, 0, 500, 0, 500, 0, 500, 0, 500, 0, 500, 0, 500, 0, 500]` (mọi delta ±500 ⇒ toàn escape). Sau anchor (2 byte) mỗi escape thêm 4 byte: bảy escape đưa độ dài lên 30 byte; escape thứ tám sẽ cho 34 ≥ 32 nên `rle_enc` phát `abort`.

| Trường | Giá trị (hex) |
|---|---|
| Payload thô (32 byte) | `00 00 f4 01 00 00 f4 01 00 00 f4 01 00 00 f4 01 00 00 f4 01 00 00 f4 01 00 00 f4 01 00 00 f4 01` |
| Tiêu đề | `00 20 06 00 00 00 00 00` |
| Bản mã payload | `9d a7 1d ac a1 c9 ed b1 ca 45 88 bc 01 fc 5b fa a9 55 a9 0d be 4e 05 9a f4 76 52 49 a5 ac c9 29` |
| CRC-16 | `0x0033` (trailer thấp trước) |
| Gói đầy đủ (42 byte) | `00 20 06 00 00 00 00 00 9d a7 1d ac a1 c9 ed b1 ca 45 88 bc 01 fc 5b fa a9 55 a9 0d be 4e 05 9a f4 76 52 49 a5 ac c9 29 33 00` |

`MODE = 0`, `L = 32`. Bộ đếm sau gói: `CNT_PKT +1`, `CNT_RAW +1`, `CNT_ESC +7` (đã phát trước khi ngắt sớm), `CNT_ESC_ACC +0`, `CNT_TOK_ACC +0`.

### 10.3. Vector C – gói nén có đệm cố định (SEQ = 7, `PAD_EN = 1`)

Mẫu như vector A.

| Trường | Giá trị (hex) |
|---|---|
| Payload sau đệm (32 byte) | `e8 03 00 01 01 01 00 02 01 01 00 03 80 00 14 05 01 01 00 05 00 00 00 00 00 00 00 00 00 00 00 00` |
| Tiêu đề | `80 20 07 00 00 00 00 00` |
| Bản mã payload | `97 6c 5b 24 57 87 8a dc f2 10 b9 e9 ec 74 4d cf 4a ac 1c dc a2 e0 5e 8b 54 2a 2e d9 77 e6 c1 20` |
| CRC-16 | `0xBCC6` (trailer thấp trước) |
| Gói đầy đủ (42 byte) | `80 20 07 00 00 00 00 00 97 6c 5b 24 57 87 8a dc f2 10 b9 e9 ec 74 4d cf 4a ac 1c dc a2 e0 5e 8b 54 2a 2e d9 77 e6 c1 20 c6 bc` |

`MODE = 1`, `L = 32`. Bộ giải nén phải thu được cùng 16 mẫu như vector A. Bộ đếm sau gói giống vector A.

Các vector sinh bằng mô hình tham chiếu Python theo đúng tài liệu này; RTL phải khớp từng byte. Nếu mô hình và RTL khác nhau thì sửa RTL hoặc sửa tài liệu theo Mục 14.

---

## 11. Yêu cầu tích hợp phần mềm và công cụ

| Hạng mục | Quy định |
|---|---|
| Thanh ghi | Truy cập 32 bit, căn lề 4 byte |
| Thứ tự nạp | Theo Mục 8.6 |
| Đọc gói | Theo Mục 8.5; đọc PKT_LEN trước DATA_OUT |
| Kiểm tra lỗi | Đọc STATUS sau mỗi gói trong giai đoạn thực nghiệm; ghi 1 để xóa lỗi dính |
| Hồi quy | Sau mỗi thay đổi RTL chạy lại vector A–C và kịch bản S1–S4 |
| Macro biên dịch | `CAES_FPGA_XILINX` (tổng hợp Vivado), `CAES_SIM_ICG` (mô phỏng công suất C3); không định nghĩa macro nào cho mô phỏng chức năng |

---

## 12. Thay đổi so với SPEC-CAES-001 v1.2 (chấp thuận để lập v1.3)

| Mã | Nội dung | SPEC v1.2 | Tài liệu này | Lý do |
|---|---|---|---|---|
| D-01 | Phạm vi CRC | Byte 0–5 và bản mã | Toàn bộ 8 byte tiêu đề và bản mã | Luồng tuần tự đơn giản hơn; không bỏ sót RSV |
| D-02 | Vị trí `crc16` | `out_fifo → crc16` | `crc16` nội dòng trước `out_fifo` | CRC tính trên luồng đang phát |
| D-03 | Thanh ghi mới | Không có | CNT_AES_BUSY, CNT_STALL, CNT_STARVE, VERSION | Tách năng lượng AES khỏi độ trễ gói |
| D-04 | CTRL.start | Có | Bỏ; tự bắt đầu khi đủ 16 mẫu | Datapath dựa trên đủ mẫu |
| D-05 | Điều khiển khóa | Không rõ | CTRL.KEY_LOAD, STATUS.KEY_READY | Mở rộng khóa cần trạng thái rõ ràng |
| D-06 | CNT_CYCLES | Từ đủ N mẫu đến byte cuối | Từ sớm hơn của (khối đếm đầu, mẫu thứ 16) đến byte trailer cuối vào `out_fifo` | Không che thời gian sinh dòng khóa |
| D-07 | Dòng khóa sinh trước | Chưa nêu | Luôn `KS_BLOCKS = 2` khối mỗi gói | Che độ trễ AES; chi phí ghi nhận ở `CNT_AES_BUSY` |
| D-08 | Đọc `raw_rd_data` | Mơ hồ ("không đồng bộ 1 chu kỳ") | Đọc tổ hợp 0 chu kỳ; thủ tục nạp thô 16 chu kỳ | Loại bỏ mâu thuẫn; mạch đơn giản nhất |
| D-09 | Hàng đợi độ dài | Chưa có | `out_fifo` có hàng đợi `LQ_DEPTH = 4` × 6 bit; `pkt_len` lấy từ đầu hàng đợi; con trỏ đọc tiến `pkt_len` byte | `pkt_len` tự chuyển sang gói kế tiếp |
| D-10 | Định nghĩa CNT_ESC | Mơ hồ khi gói bị `abort` | `CNT_ESC` đếm cả gói `abort`; thêm `CNT_ESC_ACC`, `CNT_TOK_ACC` chỉ cho gói nén thành công | Báo cáo rõ hai mức; tránh trộn vào một tỷ lệ |
| D-11 | `s_ready` | Chưa quy định thời điểm hạ | Thanh ghi; hạ ngay sau cạnh clock nhận mẫu thứ 16 | Chặn mẫu thứ 17 chắc chắn |
| D-12 | Cài đặt chặn xung nhịp | "Dùng BUFGCE" | Macro `CAES_FPGA_XILINX` (BUFGCE), `CAES_SIM_ICG` (mô hình ICG để đo hoạt động), mặc định nối thẳng | Đo công suất C3 phản ánh đúng xung nhịp bị chặn |

**Ghi chú bảo mật bổ sung (đưa vào Discussion and Limitations):**
- Với đệm cố định, trường `MODE` ở dạng rõ vẫn cho biết gói thuộc chế độ nén hay thô (rò rỉ 1 bit).
- Tiêu đề (SEQ, STREAM_ID, thời điểm gửi) luôn quan sát được.
- Đệm cố định làm mất lợi ích nén ở phần đường truyền; mức mất đo bằng chênh lệch `PAYLOAD_LEN` trung bình giữa C2 và C4.

---

## 13. Các điểm còn mở

| Mã | Nội dung | Trạng thái | Người quyết định | Hạn |
|---|---|---|---|---|
| O-01 | Lõi AES | **Chọn `secworks/aes` (giấy phép BSD-2-Clause); bao `aes_core` bằng `aes_core_wrap` (Mục 4.9)**. Còn phải: xác minh giấy phép trong kho và ghi thông báo bản quyền; đo độ trễ để chốt `AES_LAT_MAX`; kiểm tra tổng hợp loại được nhánh giải mã | R2 | 13/12 (T0.5) |
| O-02 | `ks_fifo` sâu 4 khối để sinh trước hai gói | Mở | R1, R2 | Sau M3 |
| O-03 | Ngắt hay thăm dò | **Chốt: thăm dò trước, đưa `irq_pkt_valid` ra sẵn để nối `IRQ_F2P` sau** | R2 | Đã chốt |
| O-04 | UART thay AXI cho bản demo | Mở | R2 | 31/01 |
| O-05 | Lưu `SEQ_INIT` giữa các lần cấp nguồn (phần mềm/NVM) | Mở | R2 | Sau M3 |
| O-06 | `STREAM_ID` khi nhiều cảm biến: gói riêng mỗi luồng hay xen kẽ | Mở | R4 | 25/12 |

---

## 14. Quy trình thay đổi và nhật ký

Mọi thay đổi giao diện phải: (1) thêm dòng vào bảng nhật ký; (2) cập nhật mô hình tham chiếu và vector ở Mục 10; (3) cập nhật testbench liên quan; (4) được R1 và R3 xác nhận. Không sửa mã RTL để vượt qua kiểm thử mà không sửa tài liệu.

| Phiên bản | Ngày | Nội dung |
|---|---|---|
| 1.0 (dự thảo) | 03/12/2026 | Lập tài liệu giao diện ban đầu từ SPEC-CAES-001 v1.2 |
| 1.1 | 03/12/2026 | Chốt `raw_rd_data` đọc tổ hợp; thêm hàng đợi độ dài vào `out_fifo`; tách `CNT_ESC` và `CNT_ESC_ACC`/`CNT_TOK_ACC`; chuẩn hóa `s_ready`; quy định biểu thức delta 17 bit có dấu; mô tả điều kiện ngắt sớm đăng ký; macro cho chặn xung nhịp; ánh xạ lõi `secworks/aes`; chốt O-01 và O-03; chấp thuận D-01 … D-07 và bổ sung D-08 … D-12; thêm khẳng định A-13 … A-16; xóa ký hiệu trích dẫn khỏi nội dung |

---

## 15. Tài liệu tham chiếu

- NIST SP 800-38A, Recommendation for Block Cipher Modes of Operation (chế độ CTR, khối đếm duy nhất).
- NIST FIPS 197, Advanced Encryption Standard (vector KAT).
- AMD/Xilinx UG953, 7 Series Libraries Guide: nguyên thủy BUFGCE.
- AMD/Xilinx UG472, 7 Series FPGAs Clocking Resources: chặn xung nhịp bằng BUFGCE.
- Kho `secworks/aes` (Verilog, giấy phép BSD-2-Clause).
- SPEC-CAES-001 v1.2, `dac_ta_ke_hoach_nen_aes128_iot.md`.