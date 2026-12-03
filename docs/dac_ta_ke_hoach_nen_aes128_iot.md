# BẢN ĐẶC TẢ VÀ KẾ HOẠCH THỰC HIỆN ĐỀ TÀI

**Tên đề tài (VI):** Thiết kế và đánh giá kiến trúc phần cứng nén dữ liệu cảm biến kết hợp AES-128-CTR nhằm giảm năng lượng truyền thông cho nút IoT trong tòa nhà xanh

**Tên đề tài (EN):** Design and Evaluation of a Hardware Data-Compression and AES-128-CTR Encryption Architecture for Energy-Efficient IoT Sensor Nodes in Green Buildings

**Mã tài liệu:** SPEC-CAES-001  |  **Phiên bản:** 1.2  |  **Ngày cập nhật:** 03/12/2026
**Hội thảo mục tiêu:** ATiGB 2027, 09–10/07/2027

---

## 0. Tóm tắt thay đổi

| Phiên bản | Nội dung thay đổi |
|---|---|
| 1.0 | Lập bản đặc tả và kế hoạch ban đầu |
| 1.1 | Tích hợp 5 vấn đề kỹ thuật: escape và chặn trên; lưu–rồi–chuyển, FIFO, valid/ready, dòng khóa CTR song song; anchor, SEQ 32 bit, CRC-16; AES-128-CTR và quản lý nonce; mô hình radio nhiều thành phần và ngưỡng hòa vốn; bảng truy vết; cập nhật WBS, rủi ro, bài báo |
| 1.2 | Sửa giao diện đọc AXI-Lite (đọc PKT_LEN trước, padding từ cuối); chuyển CRC-16 thành trailer; định nghĩa lại CNT_CYCLES để so sánh công bằng; gộp Discussion và Threats to Validity thành một mục; bổ sung kiểm tra giấy phép lõi AES; nhấn mạnh mô hình radio là ước lượng và rò rỉ độ dài gói |

---

## 1. Thông tin chung

### 1.1. Mốc thời gian của hội thảo

| Sự kiện | Thời hạn |
|---|---|
| Nộp bài đầy đủ | 30/03/2027 |
| Thông báo kết quả | 30/04/2027 |
| Camera-ready và đăng ký | 30/05/2027 |
| Hội thảo | 09–10/07/2027 |

Bài báo bằng tiếng Anh, nội dung gốc, dùng mẫu chính thức, nộp qua EasyChair. Hạn nội bộ nộp bài: **26/03/2027**. Cần đối chiếu lại Call for Papers chính thức trước khi nộp.

### 1.2. Vai trò

| Mã | Vai trò | Trách nhiệm chính |
|---|---|---|
| R1 | Kiến trúc sư RTL | Module nén, bộ đệm gói, FSM, top-level |
| R2 | Kỹ sư tích hợp AES/SoC | Lõi AES, bộ sinh dòng khóa CTR, AXI-Lite, Zynq PS–PL, driver C |
| R3 | Kỹ sư kiểm chứng | Mô hình tham chiếu, testbench, NIST KAT, kiểm thử ngẫu nhiên, hồi quy |
| R4 | Kỹ sư dữ liệu và đánh giá | Tiền xử lý dữ liệu, PPA, công suất, mô hình năng lượng, biểu đồ |
| R5 | Biên tập bài báo | Viết bản thảo, hình vẽ, trích dẫn, định dạng, nộp bài |

Khi thực hiện một mình, một người đảm nhiệm R1–R5 theo thứ tự ưu tiên ở Mục 9.

---

## 2. Mục tiêu và câu hỏi nghiên cứu

### 2.1. Mục tiêu

- **MT1.** Thiết kế datapath RTL: thu thập mẫu, Delta, RLE, chọn chế độ, đóng gói, mã hóa AES-128-CTR, CRC-16 trailer.
- **MT2.** Kiểm chứng chức năng đạt 100% so với mô hình tham chiếu và vector NIST KAT.
- **MT3.** Triển khai và đo tài nguyên, tần số, công suất trên FPGA Zynq-7000.
- **MT4.** Đánh giá tỷ lệ nén, năng lượng trên gói, ngưỡng hòa vốn với dữ liệu cảm biến công khai.
- **MT5.** Hoàn thiện và nộp bài báo trước hạn.

### 2.2. Câu hỏi nghiên cứu

- **RQ1.** Delta + RLE phần cứng giảm kích thước payload của dữ liệu cảm biến tòa nhà ở mức nào, và tỷ lệ gói phải dùng chế độ thô là bao nhiêu?
- **RQ2.** Nén trước khi mã hóa có giảm tổng năng lượng trên gói so với chỉ mã hóa không, và ngưỡng hòa vốn theo các tham số vô tuyến là bao nhiêu?
- **RQ3.** Cấu hình nào cân bằng tốt nhất giữa tỷ lệ nén, diện tích, độ trễ và năng lượng?
- **RQ4.** Kích thước gói sau nén làm lộ thông tin gì, và chi phí của đệm cố định là bao nhiêu?

### 2.3. Đóng góp dự kiến

1. Kiến trúc nén–mã hóa tích hợp ở mức RTL, có raw fallback, ngắt sớm và cô lập lỗi theo gói.
2. Bộ số liệu PPA và năng lượng cho các cấu hình C0–C4 trên cùng nền tảng.
3. Phân tích ngưỡng hòa vốn năng lượng theo mô hình vô tuyến nhiều thành phần.
4. Phân tích rò rỉ độ dài gói và chi phí của biện pháp đệm cố định.

---

## 3. Phạm vi

### 3.1. Trong phạm vi

- Nén không mất dữ liệu bằng Delta + RLE (Huffman tĩnh là hạng mục mở rộng có điều kiện).
- **AES-128 ở chế độ CTR là chế độ mã hóa mặc định của mọi cấu hình đánh giá hệ thống.**
- Chế độ ECB chỉ được bật trong bench kiểm chứng riêng của lõi AES để đối chiếu vector NIST KAT; không dùng cho bất kỳ cấu hình C0–C4 nào.
- Triển khai và đo trên FPGA Zynq-7000 bằng Vivado.
- Mô hình năng lượng vô tuyến nhiều thành phần, có phân tích độ nhạy.
- Dữ liệu: UCI Appliances Energy Prediction.

### 3.2. Ngoài phạm vi (ghi vào Hướng phát triển)

- Masking DOM, TVLA, CPA, phân tích kênh bên.
- Mã hóa xác thực (GCM/CCM), xác thực thông điệp mật mã, quản lý khóa đầy đủ, chống phát lại ở tầng giao thức.
- Học máy, phát hiện bất thường.
- Triển khai ASIC (OpenLane, Cadence).
- Máy chủ đám mây, bảng điều khiển, giao thức vô tuyến thực.
- Nén có mất dữ liệu; sửa lỗi (FEC).

### 3.3. Giả định mô hình đe dọa

- Kẻ tấn công thụ động nghe lén kênh vô tuyến; không điều khiển dữ liệu cảm biến đầu vào.
- Kẻ tấn công quan sát được độ dài gói, thời điểm gửi và phần tiêu đề không mã hóa.
- CTR chỉ bảo đảm tính bí mật nội dung payload; không bảo đảm toàn vẹn. CRC-16 chỉ phát hiện lỗi ngẫu nhiên, không phải cơ chế xác thực.

---

## 4. Yêu cầu hệ thống

### 4.1. Yêu cầu chức năng

| Mã | Yêu cầu | Tiêu chí kiểm tra | Vấn đề |
|---|---|---|---|
| FR-01 | Nhận mẫu 16 bit theo luồng cảm biến, gom thành gói N = 16 mẫu | Testbench đếm đủ N mẫu mỗi gói | – |
| FR-02 | Delta chỉ tính trong phạm vi một gói; mẫu đầu gói luôn được ghi nguyên giá trị 16 bit (anchor) | Không phụ thuộc trạng thái gói trước; kiểm thử xóa gói giữa chuỗi | ISS-3 |
| FR-03 | RLE trên chuỗi delta; run tối đa 255; tách token khi vượt | Khớp mô hình tham chiếu 100% | ISS-1 |
| FR-04 | Escape khi delta ngoài [-127, +127]; escape chiếm 32 bit (Mục 5.2) | Khớp mô hình tham chiếu; kiểm thử chuỗi toàn escape | ISS-1 |
| FR-05 | Ngắt sớm: nếu độ dài payload nén dự kiến ≥ 32 byte, dừng nén và chuyển sang chế độ thô | Không có gói nào có payload > 32 byte | ISS-1 |
| FR-06 | `mode_sel` chọn chế độ nén chỉ khi payload nén < 32 byte | Bộ đếm raw fallback khớp mô hình tham chiếu | ISS-1 |
| FR-07 | Lưu–rồi–chuyển: payload được giữ trong bộ đệm gói cho đến khi biết độ dài cuối để ghi vào tiêu đề | Tiêu đề luôn chứa PAYLOAD_LEN đúng | ISS-2 |
| FR-08 | Giao thức valid/ready ở mọi giao diện giữa các module; không được mất, lặp, hoặc đảo thứ tự byte khi bị chặn (stall) | Kiểm thử stall ngẫu nhiên | ISS-2 |
| FR-09 | Mã hóa payload bằng AES-128-CTR; độ dài bản mã bằng độ dài bản rõ | Khớp mô hình tham chiếu; KAT CTR | ISS-4 |
| FR-10 | Khối đếm (counter block) duy nhất cho mọi khối đã mã hóa dưới cùng khóa; SEQ 32 bit; chặn gửi khi SEQ sắp tràn mà chưa đổi khóa/phiên | Bộ kiểm tra tính duy nhất nonce đạt | ISS-4 |
| FR-11 | Tiêu đề không mã hóa; CRC-16 là trailer ở cuối gói, tính trên tiêu đề (byte 0–5) và bản mã payload; phía nhận loại bỏ gói sai CRC | Chèn lỗi bit: gói lỗi bị loại, gói khác không ảnh hưởng | ISS-3 |
| FR-12 | Tùy chọn đệm cố định: payload bản rõ được đệm 0x00 đến kích thước cố định (32 byte) trước khi mã hóa CTR | Độ dài gói không đổi khi bật | ISS-4 |
| FR-13 | Giao tiếp cấu hình và trạng thái qua AXI-Lite; ARM đọc PKT_LEN trước DATA_OUT; từ 32 bit cuối được đệm 0x00 nếu cần | Đọc/ghi từ ARM thành công; driver đọc đúng số từ | ISS-1.2 |
| FR-14 | Tùy chọn chặn xung nhịp khi nhàn rỗi | Công suất động giảm ở trạng thái idle | – |
| FR-15 | Bộ đếm thống kê: số gói, số gói thô, số token escape, độ sâu tối đa FIFO | Đọc được qua thanh ghi | ISS-1, ISS-2 |

### 4.2. Yêu cầu phi chức năng

| Mã | Yêu cầu | Chỉ tiêu |
|---|---|---|
| NFR-01 | Tái lập kết quả | Mỗi kịch bản chạy bằng một lệnh script; cố định phiên bản công cụ |
| NFR-02 | Tần số mục tiêu | ≥ 100 MHz trên Zynq-7000 (tham khảo; điều chỉnh sau khi đo baseline) |
| NFR-03 | Chất lượng mã | Mô-đun hóa; mỗi module có testbench |
| NFR-04 | Kiểm soát phiên bản | Mã nguồn, script, dữ liệu mẫu trong Git |
| NFR-05 | Không mất dữ liệu | Không có tràn FIFO trong mọi kịch bản kiểm thử |
| NFR-06 | Giấy phép lõi AES phù hợp | Cho phép nghiên cứu, công bố, tái sử dụng; ghi nguồn theo yêu cầu |

---

## 5. Kiến trúc hệ thống

### 5.1. Sơ đồ khối

```
 Dữ liệu cảm biến (UCI CSV → .mem)
                │
                ▼
 ┌─────────────────────────────┐
 │ sample_buffer (N = 16 mẫu)  │
 └──────────────┬──────────────┘
                ▼
 ┌─────────────────────────────┐
 │ delta_enc  (anchor + delta) │
 └──────────────┬──────────────┘
                ▼
 ┌─────────────────────────────┐
 │ rle_enc (escape, early-abort)│
 └──────────────┬──────────────┘
                ▼
 ┌─────────────────────────────┐
 │ pkt_buf  (store-and-forward)│◄── mode_sel (nén / thô)
 └──────────────┬──────────────┘
                ▼
 ┌─────────────────────────────┐          ┌──────────────────────┐
 │ hdr_pad (tiêu đề, đệm)      │          │ aes_core (mã hóa)    │
 └──────────────┬──────────────┘          │ + ctr_gen (nonce_mgr)│
                │                         └──────────┬───────────┘
                ▼                                    ▼
 ┌─────────────────────────────┐          ┌──────────────────────┐
 │ ctr_xor  ◄── ks_fifo ◄──────┼──────────┤ keystream FIFO       │
 └──────────────┬──────────────┘          └──────────────────────┘
                ▼
 ┌─────────────────────────────┐
 │ out_fifo → crc16 trailer → AXI/UART │
 └─────────────────────────────┘

 Điều khiển: ctrl_fsm + axi_lite_regs + clk_gate_ctrl
```

**Nguyên tắc thiết kế:**
- Dòng khóa AES-CTR không phụ thuộc dữ liệu nên được sinh trước và song song với quá trình nén; độ trễ AES được che giấu, giảm áp lực lệch thông lượng.
- AES chỉ cần chiều mã hóa (encrypt-only) cho cả mã hóa và giải mã ở chế độ CTR; có thể giảm diện tích so với lõi hai chiều.
- Dữ liệu được lưu trọn một gói trong `pkt_buf` trước khi phát để biết PAYLOAD_LEN và chế độ cuối cùng.
- CRC-16 được đặt ở cuối gói (trailer) để tính liên tục một lượt, không phải chèn ngược vào giữa gói trong `out_fifo`.

### 5.2. Định dạng gói tin

**Tiêu đề (8 byte, không mã hóa):**

| Byte | Trường | Mô tả |
|---|---|---|
| 0 | MODE[7], STREAM_ID[6:4], RSV[3:0] | MODE: 0 = thô, 1 = nén |
| 1 | PAYLOAD_LEN | Độ dài payload (byte) sau đệm tùy chọn |
| 2–5 | SEQ | Số thứ tự gói 32 bit, toàn cục theo thiết bị |
| 6–7 | RSV | Dự phòng (đặt 0x0000) |

**Payload chế độ thô:** 16 mẫu × 2 byte = 32 byte.

**Payload chế độ nén:**
- Anchor: mẫu đầu tiên, 16 bit nguyên giá trị (2 byte).
- Token delta: 16 bit gồm `delta` (int8) và `run` (uint8, 1–255); nghĩa là `run` mẫu liên tiếp, mỗi mẫu cộng thêm `delta`.
- Token escape: **32 bit** gồm `0x80` (byte delta), `0x00` (byte run) và 16 bit giá trị mẫu nguyên giá trị; dùng khi |delta| > 127.
- Giá trị delta = -128 (0x80) dành riêng làm mã escape, nên phạm vi delta hợp lệ là [-127, +127].

**Chặn trên kích thước (phân tích worst-case):**

| Trường hợp | Payload (byte) | So với thô (32 byte) |
|---|---|---|
| Tất cả mẫu bằng nhau | 2 + 2 = 4 | 12,5% |
| Mọi delta khác nhau, trong phạm vi int8 | 2 + 15×2 = 32 | 100% |
| Mọi delta vượt phạm vi (toàn escape) | 2 + 15×4 = 62 | **193,75%** |

Do kết quả toàn escape có thể gần gấp đôi, thiết kế bắt buộc có (i) ngắt sớm khi độ dài nén dự kiến ≥ 32 byte và (ii) chọn chế độ thô. Nhờ đó payload trên đường truyền không bao giờ vượt 32 byte và bộ đệm gói chỉ cần 32 byte cộng đệm làm việc của RLE.

**Khối đệm CTR:** payload không cần đệm đến bội số 16 byte vì CTR là mã dòng (độ dài bản mã bằng bản rõ); dòng khóa được cắt theo PAYLOAD_LEN.

**Đệm cố định (tùy chọn):** nén thành payload ≤ 32 byte, đệm 0x00 đến 32 byte trước khi XOR với dòng khóa. Với CTR, các byte đệm không tạo khối bản mã lặp.

**Trailer CRC-16 (2 byte, cuối gói):** CRC-16 tính trên tiêu đề (byte 0–5) và bản mã payload; đặt ở cuối gói để `crc16` tính liên tục một lượt.

> Định dạng chốt tại mốc M1 và ghi vào tài liệu giao diện.

### 5.3. Danh sách module

| Mã | Module | Mô tả | Vai trò |
|---|---|---|---|
| MOD-01 | `sample_buffer` | Gom N mẫu 16 bit | R1 |
| MOD-02 | `delta_enc` | Anchor + Delta trong phạm vi gói | R1 |
| MOD-03 | `rle_enc` | RLE, escape, tách run > 255, ngắt sớm | R1 |
| MOD-04 | `mode_sel` | So sánh độ dài, chọn nén/thô, tăng bộ đếm | R1 |
| MOD-05 | `pkt_buf` | Bộ đệm lưu–rồi–chuyển một gói, 32 byte payload + đệm làm việc | R1 |
| MOD-06 | `hdr_pad` | Sinh tiêu đề, đệm cố định tùy chọn | R1 |
| MOD-07 | `aes_core_wrap` | Bao lõi AES-128 mã nguồn mở, giao diện khối 128 bit, chiều mã hóa | R2 |
| MOD-08 | `ctr_gen` | Tạo khối đếm {DEV_ID, SESSION, SEQ, BLK}; kiểm tra nonce duy nhất | R2 |
| MOD-09 | `ks_fifo` | FIFO dòng khóa, độ sâu ≥ 2 khối | R2 |
| MOD-10 | `ctr_xor` | XOR payload với dòng khóa, cắt theo PAYLOAD_LEN | R1 |
| MOD-11 | `crc16` | Tính CRC-16 liên tục trên tiêu đề (byte 0–5) và bản mã payload; xuất ở cuối gói (trailer) | R1 |
| MOD-12 | `out_fifo` | FIFO đầu ra, valid/ready | R1 |
| MOD-13 | `ctrl_fsm` | Điều khiển luồng, xử lý stall, flush cuối gói | R1 |
| MOD-14 | `axi_lite_regs` | Bản đồ thanh ghi AXI-Lite | R2 |
| MOD-15 | `clk_gate_ctrl` | Chặn xung nhịp khi nhàn rỗi | R2 |
| MOD-16 | `top_caes` | Module mức cao nhất | R1 |
| MOD-17 | `aes_ecb_kat_tb` | Bench riêng đối chiếu NIST KAT cho lõi AES (không thuộc datapath) | R3 |

### 5.4. Bản đồ thanh ghi AXI-Lite (đề xuất)

| Offset | Tên | Quyền | Mô tả |
|---|---|---|---|
| 0x00 | CTRL | R/W | start, enable, bật nén, bật đệm cố định, bật chặn xung nhịp |
| 0x04 | STATUS | R | busy, done, lỗi, FIFO đầy, cảnh báo SEQ sắp tràn |
| 0x08–0x14 | KEY[0..3] | W | Khóa AES-128 |
| 0x18 | DEV_ID | R/W | Định danh thiết bị (32 bit) |
| 0x1C | SESSION | R/W | Định danh phiên (32 bit); đổi khi đổi khóa |
| 0x20 | SEQ_INIT | R/W | Giá trị SEQ khởi đầu |
| 0x24 | DATA_IN | W | Đẩy mẫu vào |
| 0x28 | DATA_OUT | R | Đọc dữ liệu gói đầu ra theo từ 32 bit; ARM phải đọc PKT_LEN trước để xác định số lần đọc; từ 32 bit cuối được đệm 0x00 nếu tổng byte không chia hết cho 4 |
| 0x2C | PKT_LEN | R | Độ dài gói đầu ra (byte); phải đọc trước DATA_OUT |
| 0x30 | CNT_CYCLES | R | Tổng chu kỳ từ khi nhận đủ N mẫu đến khi xuất byte cuối cùng của gói (bao gồm cả tạo dòng khóa CTR) |
| 0x34 | CNT_PKT | R | Tổng số gói |
| 0x38 | CNT_RAW | R | Số gói dùng chế độ thô |
| 0x3C | CNT_ESC | R | Số token escape |
| 0x40 | FIFO_MAXOCC | R | Mức chiếm dụng tối đa của các FIFO |

**Quy tắc đọc DATA_OUT:** AXI4-Lite đọc theo từ 32 bit; ARM phải đọc PKT_LEN (0x2C) trước để biết số lần cần đọc DATA_OUT; từ 32 bit cuối được đệm 0x00 nếu tổng byte không chia hết cho 4.

### 5.5. Xử lý nén âm và cô lập lỗi (ISS-1, ISS-3)

- Bộ đếm độ dài chạy trong `rle_enc`; khi độ dài dự kiến + token tiếp theo ≥ 32 byte thì phát tín hiệu `abort` và `mode_sel` chọn thô.
- `mode_sel` là điểm quyết định duy nhất; không có đường nào đưa payload > 32 byte vào `pkt_buf`.
- Mỗi gói bắt đầu bằng anchor và không dùng trạng thái của gói trước; mất hoặc hỏng một gói không ảnh hưởng gói khác.
- Phía nhận kiểm tra CRC-16 (trailer) và liên tục của SEQ; gói sai CRC bị loại; khoảng trống SEQ được ghi nhận là mất gói.
- Nhắc lại: CRC-16 không phải cơ chế xác thực.

### 5.6. Điều khiển luồng và FIFO (ISS-2)

- Mọi giao diện giữa module dùng valid/ready; module phía sau được phép chặn (stall) module phía trước, không được bỏ dữ liệu.
- Độ sâu FIFO được xác định bằng phân tích worst-case: `pkt_buf` ≥ 32 byte payload; `ks_fifo` ≥ 2 khối (32 byte); `out_fifo` ≥ 8 byte tiêu đề + 32 byte payload + 2 byte trailer.
- `ctrl_fsm` có các trạng thái tối thiểu: IDLE, COLLECT, COMPRESS, DECIDE, BUILD_HDR, ENCRYPT, CRC, EMIT, FLUSH; mỗi trạng thái nêu rõ điều kiện stall.
- Dòng khóa cho gói kế tiếp được sinh trong khi gói hiện tại đang nén/phát.
- `CNT_CYCLES` đo tổng thời gian từ khi nhận đủ N mẫu đến khi xuất byte cuối cùng của gói, bao gồm cả thời gian chạy `aes_core` tạo dòng khóa, để so sánh công bằng giữa C1 và C2.

### 5.7. Quản lý nonce AES-CTR (ISS-4)

Khối đếm 128 bit: `{DEV_ID[31:0], SESSION[31:0], SEQ[31:0], BLK[31:0]}`. Quy tắc:
- (DEV_ID, SESSION, SEQ, BLK) duy nhất cho mỗi khối đã mã hóa dưới cùng một khóa.
- SEQ tăng đơn điệu; BLK đặt về 0 ở đầu mỗi gói.
- Khi SEQ đạt ngưỡng cảnh báo, phải thay đổi SESSION và khóa; `ctr_gen` chặn phát gói khi SEQ tràn mà chưa đổi.
- SEQ và SESSION không được đặt lại khi cấp nguồn lại nếu khóa giữ nguyên.

---

## 6. Dữ liệu và tiền xử lý

### 6.1. Nguồn dữ liệu

- **Chính:** UCI Appliances Energy Prediction, tệp `energydata_complete.csv` (khoảng 11,4 MB): nhiệt độ `T1–T9`, độ ẩm `RH_1–RH_9`, `Appliances`, `lights`.
- **Dự phòng/đối chứng (tùy chọn):** bộ dữ liệu năng lượng và chất lượng môi trường trong nhà (nhiệt độ, CO2) công bố trên Scientific Data; dữ liệu mô phỏng tự sinh.

### 6.2. Quy trình tiền xử lý

1. Đọc CSV; chọn một cột nhiệt độ, một cột độ ẩm, một cột điện năng.
2. Chọn khoảng thời gian; lấy mẫu lại theo chu kỳ cấu hình (1 hoặc 5 phút).
3. Lượng tử hóa về số nguyên 16 bit; ghi rõ hệ số tỷ lệ và độ phân giải.
4. Chia gói N = 16 mẫu.
5. **Phân tích đặc tính trước khi viết RTL:** phân phối delta, tỷ lệ delta vượt [-127, +127], độ dài run, tỷ lệ gói dự kiến phải dùng chế độ thô (ISS-1).
6. Phân đoạn thành kịch bản; xuất `.mem`/`.hex`.

### 6.3. Kịch bản dữ liệu

| Kịch bản | Tiêu chí chọn | Mục đích |
|---|---|---|
| S1 – Ổn định | Độ lệch chuẩn thấp | Giới hạn trên hiệu quả nén |
| S2 – Trung bình | Đoạn điển hình | Trường hợp thường gặp |
| S3 – Biến động mạnh | Có sự kiện bật/tắt tải đột ngột | Giới hạn dưới; kiểm tra escape và raw fallback |
| S4 – Tổng hợp xấu nhất | Dữ liệu tự sinh có delta ngoài phạm vi liên tục | Kiểm tra chặn trên 62 byte và ngắt sớm |

Mỗi kịch bản S1–S3: tối thiểu 1.000 gói, mục tiêu 5.000 gói. S4 phục vụ kiểm chứng, không dùng để suy luận hiệu năng thực tế. Tiêu chí phân đoạn phải được định lượng (ví dụ ngưỡng độ lệch chuẩn) và nêu trong bài báo.

---

## 7. Cấu hình thực nghiệm và chỉ số

### 7.1. Các cấu hình (tất cả dùng AES-128-CTR, trừ C0)

| Mã | Cấu hình | Mục đích |
|---|---|---|
| C0 | Không nén, không mã hóa | Mốc truyền thông cơ sở |
| C1 | Không nén + AES-128-CTR | Mốc bảo mật cơ sở |
| C2 | Delta + RLE + AES-128-CTR | Cấu hình đề xuất chính |
| C3 | C2 + chặn xung nhịp khi nhàn rỗi | Tối ưu năng lượng |
| C4 | C2 + đệm cố định 32 byte | Chi phí che giấu độ dài |

### 7.2. Chỉ số

| Nhóm | Chỉ số | Cách xác định |
|---|---|---|
| Nén | Tỷ lệ nén | `byte_gốc / byte_payload` |
| Nén | **Tỷ lệ gói thô (raw_fallback_ratio)** | CNT_RAW / CNT_PKT |
| Nén | **Tỷ lệ token escape (escape_token_ratio)** | CNT_ESC / tổng token |
| Nén | Kích thước payload tối đa, phân phối kích thước | Mô phỏng |
| Phần cứng | LUT, FF, BRAM, DSP | Báo cáo utilization |
| Thời gian | Fmax, WNS | Báo cáo timing |
| Thời gian | Độ trễ (chu kỳ), thông lượng | Mô phỏng RTL; đo từ khi nhận đủ N mẫu đến khi xuất byte cuối cùng của gói, bao gồm cả tạo dòng khóa CTR |
| Luồng dữ liệu | **Mức chiếm dụng tối đa FIFO; số chu kỳ stall; số chu kỳ AES đói** | Bộ đếm, mô phỏng |
| Công suất | Công suất động, tổng | Vivado Report Power với hoạt động chuyển mạch từ mô phỏng |
| Năng lượng | Năng lượng/gói (xử lý) | `P × t_gói` |
| Hệ thống | Năng lượng/gói gồm radio | Mục 7.3 |
| Độ tin cậy | Tỷ lệ phục hồi đúng khi chèn lỗi gói | Kiểm thử chèn lỗi |
| Bảo mật | Số độ dài gói phân biệt, entropy độ dài gói | Phân tích từ mô phỏng |

### 7.3. Mô hình năng lượng vô tuyến nhiều thành phần (ISS-5)

\[
E_{\text{gói}} = E_{\text{nén}} + E_{\text{AES}} + E_{\text{radio}}
\]

\[
E_{\text{radio}} = E_{\text{wake}} + E_{\text{pre}} + e_{\text{byte}} \times (N_{\text{payload}} + N_{\text{ovh}}) + p_{\text{retry}} \times E_{\text{lần gửi}}
\]

| Tham số | Ý nghĩa | Cách xử lý |
|---|---|---|
| E_wake | Năng lượng đánh thức và khởi động RF | Lấy từ datasheet; quét giá trị |
| E_pre | Preamble và đồng bộ | Lấy từ datasheet; quét giá trị |
| e_byte | Năng lượng truyền mỗi byte payload | Quét từ 1 nJ/byte đến 1.000 nJ/byte |
| N_ovh | Byte overhead giao thức (địa chỉ, CRC, tiêu đề lớp liên kết) | Quét 0, 8, 16, 32 byte |
| p_retry | Xác suất gửi lại | Quét 0, 0,05, 0,1, 0,2 |

Bài báo phải nêu rõ: (i) phần vô tuyến là **mô hình ước lượng**, không phải đo thực nghiệm; (ii) mô hình không bao gồm toàn bộ hành vi MAC, bắt tay mạng và chế độ ngủ; (iii) kết quả trình bày theo vùng làm việc.

### 7.4. Phân tích độ nhạy và ngưỡng hòa vốn

- Với mỗi kịch bản dữ liệu, tìm miền tham số (e_byte, E_wake, N_ovh, p_retry) trong đó năng lượng/gói của C2 thấp hơn C1.
- Báo cáo ngưỡng hòa vốn: e_byte tối thiểu để C2 có lợi, theo từng giá trị E_wake và N_ovh.
- Báo cáo kịch bản nén bất lợi (ví dụ gói quá nhỏ hoặc dữ liệu biến động mạnh) và giải thích.
- Dùng các tham số tham khảo từ ít nhất hai module vô tuyến công bố (ví dụ LoRa, BLE) làm điểm neo, tách rời khỏi dải quét.
- Nêu rõ trong bài: mô hình không bao gồm toàn bộ hành vi MAC, bắt tay mạng, chế độ ngủ, và là ước lượng; kết quả ngưỡng hòa vốn chỉ có giá trị trong phạm vi tham số đã quét.

### 7.5. Phương pháp công suất

- Mọi cấu hình dùng cùng tần số, cùng phiên bản Vivado, cùng chiến lược triển khai.
- Công suất lấy từ Report Power sau triển khai, có hoạt động chuyển mạch từ mô phỏng khi khả dụng.
- Ghi rõ đây là ước lượng của công cụ, không phải đo thiết bị.

---

## 8. Môi trường và công cụ

| Hạng mục | Công cụ/Thiết bị |
|---|---|
| Thiết kế RTL | Verilog/SystemVerilog |
| Mô phỏng | Vivado Simulator hoặc Icarus Verilog/Verilator |
| Tổng hợp, triển khai, công suất | Vivado Design Suite (cố định phiên bản) |
| Phần mềm nhúng | Vitis, C trên ARM Cortex-A9 (nếu dùng Zynq) |
| Mô hình tham chiếu | Python 3 (NumPy, pandas, pycryptodome) |
| Kiểm soát phiên bản | Git |
| Soạn bài báo | LaTeX hoặc Word theo mẫu hội thảo |
| Nền tảng phần cứng | Zynq-7000 (ZC702 hoặc board tương đương) |

Nếu không có board: dùng mô phỏng RTL và kết quả post-implementation, ghi rõ trong bài báo.

---

## 9. Cấu trúc công việc (WBS) và hạn nộp

Quy ước: **P** = ưu tiên (H cao, M trung bình, L thấp); **Phụ thuộc** = mã task phải xong trước.

### Giai đoạn 0 – Khởi động (07/12 – 13/12/2026)

| Mã | Công việc | Vai trò | P | Phụ thuộc | Hạn | Sản phẩm bàn giao |
|---|---|---|---|---|---|---|
| T0.1 | Tạo kho Git, cấu trúc thư mục, quy ước đặt tên | R3 | H | – | 08/12 | Kho Git |
| T0.2 | Cài Vivado, kiểm tra mô phỏng mẫu | R2 | H | – | 10/12 | Biên bản môi trường |
| T0.3 | Khảo sát tài liệu: nén dữ liệu IoT, AES phần cứng, nén–mã hóa, chế độ CTR | R5 | H | – | 13/12 | Bảng tổng hợp 15–20 tài liệu |
| T0.4 | Tải dữ liệu UCI, khảo sát cột và chất lượng | R4 | H | – | 11/12 | Báo cáo khảo sát dữ liệu |
| T0.5 | Chọn lõi AES mã nguồn mở; kiểm tra giấy phép (cho phép nghiên cứu/công bố, yêu cầu ghi nguồn, hạn chế thương mại hóa); nếu không phù hợp, chọn lõi khác hoặc tự viết lõi AES đơn giản (không khuyến khích) | R2 | H | – | 13/12 | Quyết định chọn lõi, biên bản giấy phép |

**M0 (13/12/2026):** môi trường sẵn sàng, đã chọn lõi AES, đã có bảng tài liệu.

### Giai đoạn 1 – Nền tảng AES, dữ liệu, định dạng (14/12 – 27/12/2026)

| Mã | Công việc | Vai trò | P | Phụ thuộc | Hạn | Sản phẩm bàn giao |
|---|---|---|---|---|---|---|
| T1.1 | Mô hình tham chiếu Python: Delta, RLE, escape, ngắt sớm, tiêu đề, CTR, CRC-16 trailer | R3 | H | T0.3 | 18/12 | `ref_model.py` |
| T1.2 | Chốt định dạng gói, giới hạn delta/run, nonce, bản đồ thanh ghi, quy tắc đọc DATA_OUT/PKT_LEN | R1 | H | T0.3 | 18/12 | Tài liệu giao diện v1.0 |
| T1.3 | Bench ECB đối chiếu NIST KAT cho lõi AES | R3 | H | T0.5 | 20/12 | Báo cáo KAT đạt 100% |
| T1.4 | Kiểm thử CTR: vector tham chiếu, kiểm tra khối đếm duy nhất | R3 | H | T1.3 | 23/12 | Báo cáo CTR |
| T1.5 | Script tiền xử lý: lượng tử hóa, chia gói, xuất `.mem` | R4 | H | T0.4 | 22/12 | `prep_data.py`, `.mem` |
| T1.6 | Phân tích đặc tính dữ liệu: phân phối delta, tỷ lệ escape, tỷ lệ gói thô kỳ vọng | R4 | H | T1.5, T1.1 | 25/12 | Báo cáo đặc tính dữ liệu |
| T1.7 | Phân đoạn kịch bản S1–S4, định lượng tiêu chí | R4 | M | T1.6 | 26/12 | Danh sách đoạn dữ liệu |
| T1.8 | Đo baseline AES-CTR (LUT, FF, Fmax, công suất) | R4 | H | T1.4 | 27/12 | Bảng baseline C1 sơ bộ |
| T1.9 | Tính tỷ lệ nén phần mềm trên S1–S3 | R4 | H | T1.1, T1.7 | 27/12 | Bảng tỷ lệ nén |

**M1 (27/12/2026):** AES đạt KAT, CTR hoạt động đúng, định dạng gói chốt, dữ liệu và mô hình tham chiếu sẵn sàng, có tỷ lệ nén và tỷ lệ gói thô kỳ vọng.

> **Cổng quyết định G1 (27/12):** nếu tỷ lệ nén phần mềm trên S1–S3 xấp xỉ hoặc dưới 1, hoặc tỷ lệ gói thô kỳ vọng cao (ví dụ > 50% ở S2), cân nhắc đổi phương pháp (Delta + Huffman tĩnh), đổi độ phân giải lượng tử hóa hoặc kích thước gói N trước khi đầu tư RTL.

### Giai đoạn 2 – RTL bộ nén và đệm gói (28/12/2026 – 17/01/2027)

| Mã | Công việc | Vai trò | P | Phụ thuộc | Hạn | Sản phẩm bàn giao |
|---|---|---|---|---|---|---|
| T2.1 | RTL `sample_buffer` và testbench | R1, R3 | H | T1.2 | 31/12 | Module đạt kiểm thử |
| T2.2 | RTL `delta_enc` (anchor) và testbench | R1, R3 | H | T2.1 | 04/01 | Module đạt kiểm thử |
| T2.3 | RTL `rle_enc` (escape, tách run, ngắt sớm) và testbench | R1, R3 | H | T2.2 | 08/01 | Module đạt kiểm thử |
| T2.4 | RTL `mode_sel`, `pkt_buf`, bộ đếm CNT_RAW/CNT_ESC | R1, R3 | H | T2.3 | 11/01 | Module đạt kiểm thử |
| T2.5 | Kiểm thử biên: chuỗi toàn escape, run > 255, delta = ±127/±128, gói nén ≥ gói thô, S4 | R3 | H | T2.4 | 13/01 | Báo cáo ca biên |
| T2.6 | Kiểm thử ngẫu nhiên có ràng buộc và bộ giải nén kiểm chứng phục hồi | R3 | H | T2.4 | 15/01 | Báo cáo độ phủ |
| T2.7 | Xác nhận chặn trên: payload ≤ 32 byte trong mọi kịch bản | R3 | H | T2.5 | 16/01 | Biên bản xác nhận |
| T2.8 | Rà soát thiết kế, sửa lỗi | R1, R3 | M | T2.6 | 17/01 | Biên bản rà soát |

**M2 (17/01/2027):** chuỗi nén đạt 100% so với mô hình tham chiếu; phục hồi chính xác; chặn trên 32 byte được xác nhận.

### Giai đoạn 3 – Tích hợp CTR, luồng dữ liệu, FPGA (18/01 – 31/01/2027)

| Mã | Công việc | Vai trò | P | Phụ thuộc | Hạn | Sản phẩm bàn giao |
|---|---|---|---|---|---|---|
| T3.1 | RTL `aes_core_wrap`, `ctr_gen`, `ks_fifo`, `ctr_xor` | R2, R1 | H | T1.4, T2.4 | 21/01 | Module đạt kiểm thử |
| T3.2 | RTL `hdr_pad`, `crc16` (trailer), `out_fifo`, `ctrl_fsm`, `top_caes` | R1 | H | T3.1 | 24/01 | Top-level mô phỏng được |
| T3.3 | Kiểm thử luồng dữ liệu: stall ngẫu nhiên ở mọi giao diện, FIFO đầy, AES chậm, gói xen kẽ thô/nén | R3 | H | T3.2 | 26/01 | Báo cáo stall/FIFO |
| T3.4 | Kiểm thử cô lập lỗi: xóa gói, chèn lỗi bit, phát hiện mất SEQ | R3 | H | T3.2 | 26/01 | Báo cáo chèn lỗi |
| T3.5 | Kiểm thử nonce: hai gói cùng nội dung cho bản mã khác; SEQ sắp tràn bị chặn | R3 | H | T3.2 | 27/01 | Báo cáo nonce |
| T3.6 | Kiểm thử đầu-cuối S1–S4 | R3 | H | T3.3–T3.5 | 28/01 | Báo cáo đầu-cuối đạt |
| T3.7 | RTL `axi_lite_regs`, đóng gói IP, Block Design Zynq, bitstream | R2 | H | T3.2 | 30/01 | IP AXI-Lite, bitstream |
| T3.8 | Chương trình C trên ARM nạp dữ liệu, đọc kết quả (đọc PKT_LEN trước DATA_OUT) | R2 | M | T3.7 | 31/01 | Mã nguồn C, nhật ký |
| T3.9 | Báo cáo utilization và timing cho C1, C2 | R4 | H | T3.2 | 31/01 | Báo cáo Vivado |

**M3 (31/01/2027):** hệ thống đầu-cuối đúng trong mô phỏng; qua kiểm thử stall, lỗi và nonce; có báo cáo Vivado cho C1, C2.

### Giai đoạn 4 – Đệm Tết, công việc nhẹ (01/02 – 14/02/2027)

Tết Nguyên đán 2027 khoảng 06/02/2027; chỉ bố trí công việc không đòi hỏi phần cứng.

| Mã | Công việc | Vai trò | P | Phụ thuộc | Hạn | Sản phẩm bàn giao |
|---|---|---|---|---|---|---|
| T4.1 | Lập dàn ý bài báo, vẽ hình kiến trúc | R5 | H | M3 | 07/02 | Dàn ý, hình v1 |
| T4.2 | Viết Introduction, Related Work | R5 | H | T0.3 | 14/02 | Bản thảo 2 phần |
| T4.3 | Xây dựng script mô hình năng lượng vô tuyến và quét độ nhạy (chưa cần số liệu RTL) | R4 | H | T1.9 | 14/02 | `energy_model.py` |
| T4.4 | Chạy hồi quy tự động (chạy nền) | R3 | M | T3.6 | 14/02 | Nhật ký hồi quy |

### Giai đoạn 5 – Thực nghiệm và đo lường (15/02 – 28/02/2027)

| Mã | Công việc | Vai trò | P | Phụ thuộc | Hạn | Sản phẩm bàn giao |
|---|---|---|---|---|---|---|
| T5.1 | Thực hiện C3 (chặn xung nhịp) | R2 | M | T3.2 | 18/02 | RTL C3 |
| T5.2 | Thực hiện C4 (đệm cố định) | R1 | M | T3.2 | 18/02 | RTL C4 |
| T5.3 | Sinh hoạt động chuyển mạch (SAIF/VCD) cho C1–C4 | R3, R4 | H | T5.1, T5.2 | 22/02 | Tệp hoạt động chuyển mạch |
| T5.4 | Report Power C1–C4, tính năng lượng/gói xử lý (dùng CNT_CYCLES công bằng) | R4 | H | T5.3 | 24/02 | Bảng công suất, năng lượng |
| T5.5 | Chạy mô hình radio nhiều thành phần, quét độ nhạy, tìm ngưỡng hòa vốn | R4 | H | T5.4, T4.3 | 26/02 | Biểu đồ độ nhạy, bảng hòa vốn |
| T5.6 | Phân tích rò rỉ độ dài gói, chi phí đệm cố định | R4 | M | T5.2 | 28/02 | Bảng và biểu đồ |
| T5.7 | Tổng hợp tỷ lệ gói thô, tỷ lệ escape, chiếm dụng FIFO theo kịch bản | R4 | H | T3.6 | 26/02 | Bảng thống kê |
| T5.8 | Chốt số liệu, đóng băng phiên bản mã | R3 | H | T5.4–T5.7 | 28/02 | Tag Git `results-v1` |

**M4 (28/02/2027):** số liệu C0–C4 được chốt; không thay đổi thiết kế trừ khi phát hiện lỗi.

### Giai đoạn 6 – Viết bài và hoàn thiện (01/03 – 26/03/2027)

| Mã | Công việc | Vai trò | P | Phụ thuộc | Hạn | Sản phẩm bàn giao |
|---|---|---|---|---|---|---|
| T6.1 | Viết Proposed Architecture, Experimental Setup | R5 | H | M4 | 05/03 | Bản thảo bổ sung |
| T6.2 | Viết Results, Discussion and Limitations (hòa vốn, rò rỉ độ dài, giới hạn mô hình radio/công suất), Conclusion | R5, R4 | H | M4 | 10/03 | Bản thảo v1 |
| T6.3 | Rà soát nội bộ: nhất quán số liệu, thuật ngữ, giới hạn | R3 | H | T6.2 | 14/03 | Danh sách chỉnh sửa |
| T6.4 | Chỉnh sửa, định dạng theo mẫu hội thảo | R5 | H | T6.3 | 19/03 | Bản thảo v2 |
| T6.5 | Hiệu đính tiếng Anh, kiểm tra trích dẫn và trùng lặp | R5 | H | T6.4 | 22/03 | Bản thảo v3 |
| T6.6 | Nộp thử trên EasyChair, kiểm tra PDF | R5 | H | T6.5 | 24/03 | Bản nộp thử |
| T6.7 | **Nộp chính thức** | R5 | H | T6.6 | **26/03** | Xác nhận nộp |

**M5 (26/03/2027):** nộp bài. Hạn chính thức 30/03/2027 là khoảng dự phòng.

### Giai đoạn 7 – Sau nộp bài

| Mã | Công việc | Hạn |
|---|---|---|
| T7.1 | Công bố mã nguồn và kết quả (nếu giấy phép cho phép) | 10/04/2027 |
| T7.2 | Chỉnh sửa theo nhận xét phản biện, chuẩn bị camera-ready | 30/05/2027 |
| T7.3 | Chuẩn bị bài trình bày | 30/06/2027 |

---

## 10. Truy vết vấn đề – yêu cầu – kiểm thử

| Vấn đề | Yêu cầu | Module | Task kiểm thử | Chỉ số báo cáo |
|---|---|---|---|---|
| ISS-1 Nén âm | FR-03, FR-04, FR-05, FR-06, FR-15 | MOD-03, MOD-04, MOD-05 | T1.6, T2.5, T2.7, T5.7 | raw_fallback_ratio, escape_token_ratio, kích thước payload tối đa |
| ISS-2 Thông lượng | FR-07, FR-08, NFR-05 | MOD-05, MOD-09, MOD-12, MOD-13 | T3.3 | FIFO_MAXOCC, chu kỳ stall, AES đói |
| ISS-3 Đồng bộ giải nén | FR-02, FR-11 | MOD-02, MOD-06, MOD-11 | T3.4 | Tỷ lệ phục hồi đúng khi chèn lỗi |
| ISS-4 ECB/CTR | FR-09, FR-10, FR-12 | MOD-08, MOD-10, MOD-17 | T1.3, T1.4, T3.5 | Độ duy nhất nonce, entropy độ dài |
| ISS-5 Mô hình radio | – (mô hình phân tích) | – | T4.3, T5.5 | Ngưỡng hòa vốn, vùng làm việc |
| ISS-1.2 Giao diện AXI | FR-13 | MOD-14, MOD-12 | T3.8 | Đọc đúng số từ, padding từ cuối |
| ISS-1.3 CRC trailer | FR-11 | MOD-11, MOD-13 | T3.4, T3.6 | CRC đúng, độ trễ phát giảm |
| ISS-1.4 CNT_CYCLES công bằng | – | MOD-13, MOD-08 | T5.4 | Độ trễ bao gồm cả tạo dòng khóa |
| ISS-1.5 Giấy phép lõi AES | NFR-06 | MOD-07 | T0.5 | Biên bản giấy phép |
| ISS-1.6 Bố cục bài báo | – | R5 | T6.2 | Số trang ≤ 6 |

---

## 11. Quản lý rủi ro

| Mã | Rủi ro | Xác suất | Tác động | Giảm thiểu | Dự phòng |
|---|---|---|---|---|---|
| RK1 | Lõi AES lỗi hoặc giấy phép không phù hợp (hạn chế thương mại hóa, yêu cầu ghi nguồn nghiêm ngặt) | Trung bình | Cao | KAT sớm; kiểm tra giấy phép ở T0.5; ưu tiên giấy phép cho phép công bố và tái sử dụng | Đổi lõi AES khác; tự viết lõi AES đơn giản (chỉ khi cần, rủi ro cao) |
| RK2 | Delta + RLE nén kém, tỷ lệ gói thô cao | Trung bình | Cao | T1.6, T1.9, cổng G1; raw fallback | Huffman tĩnh; đổi lượng tử hóa hoặc N |
| RK3 | Không có board Zynq | Trung bình | Trung bình | Mô phỏng và post-implementation | Ghi rõ giới hạn |
| RK4 | Công suất ước lượng bị cho là thiếu tin cậy | Trung bình | Trung bình | Hoạt động chuyển mạch từ mô phỏng; độ nhạy | Trình bày như ước lượng có điều kiện |
| RK5 | Trễ tiến độ (thi cử, Tết) | Cao | Trung bình | Đệm Giai đoạn 4; dự phòng 4 ngày | Cắt hạng mục theo 11.1 |
| RK6 | Bài bị cho là trùng lặp ý tưởng nén–mã hóa | Trung bình | Cao | Nhấn mạnh RTL, hòa vốn, rò rỉ độ dài, cô lập lỗi | Làm rõ khác biệt ở Related Work |
| RK7 | Tràn hoặc đói FIFO, deadlock FSM | Trung bình | Cao | Phân tích worst-case; kiểm thử stall ngẫu nhiên; assertion | Tăng độ sâu FIFO; đơn giản hóa FSM |
| RK8 | Tái sử dụng nonce CTR | Thấp | Cao | `ctr_gen` kiểm tra; quy tắc SESSION/SEQ | Đổi khóa/phiên; chặn phát |
| RK9 | Phản biện chất vấn mô hình radio | Cao | Trung bình | Mô hình nhiều thành phần; độ nhạy; nêu giới hạn | Đưa ngưỡng hòa vốn vào kết luận |
| RK10 | Rò rỉ độ dài gói và thiếu toàn vẹn | Trung bình | Trung bình | C4; nêu rõ trong Discussion and Limitations | Hướng phát triển: AEAD |
| RK11 | Bài vượt 6 trang do bố cục 8 mục | Trung bình | Trung bình | Gộp Discussion và Threats to Validity thành một mục | Cắt chi tiết ít quan trọng, chuyển sang phụ lục nếu cho phép |

### 11.1. Thứ tự cắt giảm phạm vi khi chậm tiến độ

1. Bỏ Huffman tĩnh.
2. Bỏ triển khai trên board; giữ kết quả post-implementation.
3. Bỏ C3 (chặn xung nhịp).
4. Bỏ C4 (đệm cố định); chỉ phân tích độ dài bằng mô phỏng.
5. Không cắt: C0, C1, C2, AES-CTR, raw fallback, ngắt sớm, kiểm thử stall/lỗi/nonce, mô hình radio nhiều thành phần, bài báo.

---

## 12. Tiêu chí hoàn thành

**Task RTL hoàn thành khi:** mã trong Git; có testbench; đạt 100% so với mô hình tham chiếu; có rà soát (hoặc tự rà soát theo danh sách kiểm tra).

**Kết quả thực nghiệm hoàn thành khi:** có script tái lập; ghi rõ phiên bản công cụ, tần số, ràng buộc; số liệu lưu CSV; biểu đồ sinh từ script.

**Đề tài hoàn thành khi:** M0–M5 đạt; bài báo được nộp; kho mã có hướng dẫn chạy lại.

---

## 13. Cấu trúc kho mã nguồn

```
caes/
├── docs/            # đặc tả, tài liệu giao diện, ghi chú thiết kế
├── rtl/             # MOD-01 … MOD-16
├── tb/              # testbench, bench KAT (MOD-17), kịch bản stall/lỗi/nonce
├── ref/             # mô hình tham chiếu Python
├── data/            # dữ liệu gốc (không đưa tệp lớn), tệp .mem
├── scripts/         # tiền xử lý, mô phỏng, trích báo cáo Vivado, mô hình năng lượng
├── vivado/          # dự án, ràng buộc xdc, tcl
├── sw/              # chương trình C cho ARM
├── results/         # CSV số liệu, biểu đồ
└── paper/           # bản thảo, hình, trích dẫn
```

Nhánh: `main` (ổn định), `dev` (tích hợp), `feature/<mã task>`. Mỗi task có ít nhất một commit tham chiếu mã task.

---

## 14. Cấu trúc bài báo dự kiến (6 trang IEEE)

| Mục | Nội dung | Task |
|---|---|---|
| Abstract | Vấn đề, phương pháp, kết quả định lượng | T6.2 |
| I. Introduction | Bối cảnh IoT tòa nhà xanh, giới hạn năng lượng, đóng góp | T4.2 |
| II. Related Work | Nén dữ liệu IoT, AES phần cứng, nén–mã hóa | T4.2 |
| III. Proposed Architecture | Datapath, định dạng gói, escape và raw fallback, FIFO và FSM, CTR và nonce, CRC trailer | T6.1 |
| IV. Experimental Setup | Nền tảng, dữ liệu, C0–C4, mô hình năng lượng | T6.1 |
| V. Results | Tỷ lệ nén, tỷ lệ gói thô, PPA, năng lượng/gói, độ nhạy, hòa vốn | T6.2 |
| VI. Discussion and Limitations | Điều kiện nén có lợi, rò rỉ độ dài và trade-off của đệm cố định (C4), cô lập lỗi; giới hạn mô hình radio (ước lượng, không đo thực nghiệm), công suất do công cụ ước lượng, CTR không bảo đảm toàn vẹn, ECB chỉ dùng kiểm chứng, dữ liệu thuộc một tòa nhà | T6.2 |
| VII. Conclusion | Kết luận, hướng phát triển (AEAD, FEC, ASIC, Huffman) | T6.2 |

Bài hội nghị IEEE thường giới hạn 6 trang nội dung (có thể thêm trang riêng cho tài liệu tham khảo tùy quy định hội thảo); cấu trúc 7 mục trên được thiết kế để vừa khung này. [web:116][web:118][web:119]

---

## 15. Hạng mục mở rộng (chỉ khi đạt M3 đúng hạn)

- Delta + Huffman tĩnh (C5).
- Chạy OpenLane/SkyWater 130 nm ước lượng diện tích ASIC.
- Thay CRC-16 bằng mã xác thực (AES-CCM/GCM) và đánh giá chi phí.
- Đo công suất thực bằng thiết bị.

---

## 16. Nhật ký thay đổi

| Phiên bản | Ngày | Nội dung |
|---|---|---|
| 1.0 | 03/12/2026 | Lập bản đặc tả và kế hoạch ban đầu |
| 1.1 | 03/12/2026 | Tích hợp 5 vấn đề kỹ thuật: định nghĩa escape và chặn trên, ngắt sớm; kiến trúc lưu–rồi–chuyển, FIFO, valid/ready, dòng khóa CTR song song; anchor, SEQ 32 bit, CRC-16; chuyển sang AES-128-CTR và quản lý nonce; mô hình radio nhiều thành phần và ngưỡng hòa vốn; thêm bảng truy vết; cập nhật WBS, rủi ro, bài báo |
| 1.2 | 03/12/2026 | Sửa giao diện đọc AXI-Lite (quy tắc đọc PKT_LEN trước, padding từ cuối); chuyển CRC-16 thành trailer; định nghĩa lại CNT_CYCLES để so sánh công bằng; gộp Discussion và Threats to Validity thành một mục; bổ sung kiểm tra giấy phép lõi AES; nhấn mạnh mô hình radio là ước lượng và rò rỉ độ dài gói |