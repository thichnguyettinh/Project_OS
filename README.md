# Nhận diện, phân tích hành vi thông qua video

Ứng dụng web nhận diện và phân tích hành vi người trong video ngắn và camera realtime: liệt kê từng người xuất hiện, phân loại hành vi theo mốc thời gian, thống kê theo mức độ an ninh, hỏi đáp qua chatbot, đồng thời giải quyết các bài toán hệ điều hành phát sinh (lập lịch hàng đợi video SJF, đồng bộ hóa luồng camera FIFO với cờ khóa loại trừ tương hỗ, giám sát tài nguyên thật qua OS Agent và chẩn đoán xung đột phần cứng).

Giao diện web viết bằng HTML, CSS, JavaScript thuần; phần AI gọi Google Gemini API (gói miễn phí); phần đọc số liệu hệ điều hành dùng tiến trình nền OS Agent viết bằng Python (`psutil`).

## Thông tin học phần

- **Đề tài:** Nhận diện, phân tích hành vi thông qua video
- **Học phần:** Hệ điều hành (Mã lớp: `2611COMP133202`)
- **Khoa:** Công nghệ Thông tin — Trường Đại học Sư phạm TP. Hồ Chí Minh
- **Giảng viên hướng dẫn:** ThS. Nguyễn Phương Nam

## Tính năng chính
### 1. Nhận diện, phân tích hành vi thông qua video & camera
- **Phân tích video tải lên:** Hỗ trợ chọn hoặc kéo thả tối đa 5 video mỗi lượt (tối đa 15 MB/video). AI trích xuất từng người (`P1`, `P2`…), đặc điểm nhận dạng, danh sách hành vi theo mốc thời gian (`start`, `end`), chuẩn hóa theo **13 nhãn hành động** và **4 nhóm tính chất hành vi** (`Nguy hiểm`, `Bất thường`, `An toàn`, `Bình thường`).
- **Tương tác kết quả:** Bấm vào mốc thời gian để tua video đến đúng khung hình; lọc theo hành động, tính chất hành vi hoặc từ khóa trang phục; xem biểu đồ cột thống kê (nhấp cột để lọc nhanh); xuất/nhập file JSON để tái hiện kết quả không phụ thuộc API.
- **Camera realtime:** Chụp khung hình theo chu kỳ `2`, `3` hoặc `5` giây, nhận diện người và hành vi theo thời gian thực, lưu nhật ký tối đa 50 mục kèm ảnh thumbnail (bấm phóng to trong modal), xuất/nhập nhật ký JSON.
- **Chatbot hỏi đáp:** Trả lời câu hỏi dựa trên kết quả phân tích video và tối đa 20 mục nhật ký camera gần nhất.

### 2. Giải quyết các bài toán Hệ điều hành
- **Lập lịch hàng đợi video (SJF):** Khi tải lên nhiều video (tối đa 5 video), hệ thống sắp xếp hàng đợi tăng dần theo dung lượng file (`bytes`) để giảm thời gian chờ trung bình.
- **Đồng bộ hóa luồng camera (FIFO + Mutex):** Khung hình camera được xử lý tuần tự theo FIFO; cờ khóa `cameraBusy` đảm bảo tại một thời điểm chỉ có tối đa 1 yêu cầu gửi lên AI, tự động bỏ khung hình (drop frame) khi kênh đang bận để tránh tràn bộ nhớ và sai thứ tự.
- **Giám sát tài nguyên thật (OS Agent):** Tiến trình nền `system_agent.py` (cổng `127.0.0.1:5001`) cung cấp REST API `/api/metrics` và `/api/benchmark-disk` để đo CPU, GPU, RAM, tốc độ/độ trễ I/O ổ đĩa, lưu lượng card mạng và ping TCP tới máy chủ Gemini. Khi chưa chạy OS Agent, các mục cần quyền hệ điều hành hiển thị `--` (RAM chuyển sang đo JS Heap của tab và mạng đo qua Cloudflare CDN).
- **Chẩn đoán xung đột tài nguyên:** Tự động phát hiện camera bị ứng dụng khác (Zoom, Teams, Zalo, OBS…) chiếm quyền độc quyền, GPU mất ngữ cảnh WebGL hoặc chạy dựng phần mềm (SwiftShader), CPU quá tải, RAM sắp đầy, ổ đĩa đầy/nghẽn I/O và mạng tới Gemini bị chặn.

## Cấu trúc thư mục

```text
Project_OS/
├── index.html          # Giao diện 5 mục: Phân tích video, Camera realtime, Giám sát hệ thống, Chatbot, Cài đặt
├── style.css           # Định dạng giao diện, biểu đồ, modal và thẻ giám sát
├── app.js              # Logic phân tích video/camera (Gemini API), hàng đợi SJF, khóa cameraBusy, chatbot và giám sát/chẩn đoán
├── system_agent.py     # OS Agent (Python + psutil) đọc số liệu thật của HĐH và đo tốc độ ổ đĩa tại 127.0.0.1:5001
├── run_agent.bat       # Script Windows tự cài thư viện trong requirements.txt và khởi chạy OS Agent
├── requirements.txt    # Danh sách thư viện Python cần thiết (psutil>=5.9)
├── logo/
│   └── fit210.png      # Logo Khoa Công nghệ Thông tin
├── test/               # Bộ 12 video kiểm thử (TEST_01.mp4 – TEST_08.mp4, TEST_10.mp4 – TEST_13.mp4)
└── README.md           # Tài liệu giới thiệu và hướng dẫn chạy dự án
```

Thư viện giao diện tải qua CDN: Font Awesome 6.5.2, Google Fonts (Be Vietnam Pro).

## Cài đặt và chạy

1. **Khởi chạy OS Agent (khuyến nghị để đọc số liệu phần cứng thật):**
   - Trên Windows: nhấp đúp hoặc chạy trực tiếp `run_agent.bat` từ PowerShell (`.\run_agent.bat`) để tự động kiểm tra thư viện trong `requirements.txt` và mở `system_agent.py`.
   - Hoặc chạy thủ công trên Windows PowerShell:
     ```powershell
     pip install -r requirements.txt
     python system_agent.py
     ```
   > **Lưu ý:** Không gõ `bash` trước khi chạy nếu muốn lấy số liệu trực tiếp của máy thật Windows.
2. **Mở trang web qua localhost** (bắt buộc dùng `localhost` hoặc HTTPS để trình duyệt cấp quyền Camera):
   - Mở thư mục bằng VS Code $\rightarrow$ chuột phải `index.html` $\rightarrow$ **Open with Live Server**, hoặc
   - Chạy `python -m http.server 5500` rồi truy cập `http://localhost:5500`.
3. **Cấu hình API key:**
   - Vào mục **Cài đặt**, dán Gemini API key lấy từ https://aistudio.google.com/apikey, chọn model và bấm **Lưu lại**.

## Cấu trúc dữ liệu phân tích (JSON Schema)

Request gửi Google Gemini API dùng `responseMimeType: "application/json"` và `responseSchema` cố định:

```json
{
  "summary": "Tóm tắt nội dung video trong 2-3 câu",
  "persons": [
    {
      "id": "P1",
      "appearance": "nam, áo đỏ, quần jean, đeo balo",
      "events": [
        {
          "start": 0,
          "end": 4,
          "action": "Đi bộ",
          "nature": "Bình thường",
          "detail": "đi từ trái sang phải"
        }
      ]
    }
  ]
}
```

- **13 nhãn `action` chuẩn:** `Đi bộ`, `Chạy`, `Đứng`, `Ngồi`, `Cúi người/Nằm`, `Dùng điện thoại`, `Cầm nắm đồ vật`, `Mang vác/Kéo lê`, `Bỏ lại đồ vật`, `Đột nhập/Leo trèo`, `Xô xát/Ẩu đả`, `Té ngã`, `Phá hoại`.
- **4 nhãn `nature`:** `Nguy hiểm`, `Bất thường`, `An toàn`, `Bình thường`.

## Giới hạn

- Mỗi video tải lên tối đa **15 MB** (mã hóa Base64 làm dung lượng payload tăng thêm khoảng 33%, giữ trong giới hạn request ~20 MB của Gemini API).
- Hàng đợi xử lý video tối đa **5 video** mỗi lượt; nhật ký camera lưu tối đa **50 bản ghi** gần nhất (thay thế theo FIFO).
- Model mặc định `gemini-3.8-flash`. Gói miễn phí có giới hạn lượt gọi theo phút/ngày; khi gặp thông báo vượt hạn mức (HTTP 429) có thể đợi ít phút hoặc đổi sang model `Flash-Lite` trong **Cài đặt**.
