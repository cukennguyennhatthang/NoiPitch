<div align="center">
  <img src="./logo.png" alt="NoirBass Logo" width="220" />
  <h1>NoirBass — NoirSuite</h1>
  <p>Ứng dụng web xử lý và tăng cường âm trầm (Bass Boost / Bass Isolator) trực tiếp trên trình duyệt với giao diện <strong>Liquid Glass</strong> tối giản.</p>
</div>

---

**NoirBass** thuộc hệ sinh thái **NoirSuite**, được đóng gói trong một file HTML duy nhất với khả năng tự động thích ứng Sáng/Tối và xử lý âm thanh cục bộ ngay trên thiết bị mà không cần tải file lên máy chủ.

## Tính năng chính

- **Hỗ trợ mọi định dạng Âm thanh & Video:** Mở trực tiếp MP3, WAV, FLAC, M4A, AAC, OGG, Opus, MP4, WebM, MOV, MKV... kèm trình phát Video tích hợp.
- **3 Chế độ xử lý âm thanh (Native Web Audio API):**
  - **Bass Boost *(Mặc định — mức Nhẹ +3.5 dB)*:** Giữ nguyên âm thanh gốc và lời bài hát, đẩy lực trầm sâu chắc sạch không rè với 5 mức chọn nhanh (`Gốc`, `Nhẹ`, `Vừa`, `Mạnh`, `Cực đại`), lọc cận âm `28 Hz`, tự động căn chỉnh headroom và bộ giới hạn (Limiter) trong suốt.
  - **Chỉ Bass (Bass Isolator):** Bộ lọc thông thấp nhiều tầng (`24 / 48 / 72 dB/oct`) cắt sạch giọng hát và dải cao, chỉ giữ lại âm trầm.
  - **Xóa Lời *(Không ổn định)*:** Tách tín hiệu Mid-Side kết hợp cắt formant để giảm giọng hát trung tâm và giữ lại phần nhạc nền.
- **Ổn định âm lượng (Stable Volume):** Tự động phân tích độ lớn RMS và cân bằng mức âm lượng giữa các bài nhạc (`Tắt` / `Cân bằng` / `Mạnh`).
- **Trích xuất Ảnh bìa & Metadata tự động:** Đọc trực tiếp ảnh bìa nhúng từ MP3/WAV (`ID3v2`), M4A/MP4 (`covr`), FLAC, OGG, tự chụp khung hình đầu tiên cho Video, hỗ trợ phóng to ảnh bìa và đồng bộ màn hình khóa qua **Media Session API**.
- **Xuất file chất lượng cao:** Render tốc độ cao ra file `.WAV` có chuẩn hóa đỉnh âm (tự động chuyển sang ghi âm `.WEBM` thời gian thực nếu gặp định dạng video đặc biệt).
- **Đa ngôn ngữ & Tối ưu di động:** Hỗ trợ **36 ngôn ngữ** (bao gồm bố cục RTL) và giao diện chuẩn Mobile-First (`100dvh`).

## Phím tắt trên máy tính

| Phím | Chức năng |
| :--- | :--- |
| `Space` | Phát / Tạm dừng |
| `↑` / `↓` | Tăng / Giảm âm lượng (`5%`) |
| `←` / `→` | Tua lùi / Tua tới `15 giây` |
| `M` | Tắt / Bật tiếng |
| `1` / `2` / `3` | Chuyển chế độ (`Bass Boost` / `Chỉ Bass` / `Xóa Lời`) |
| `G` | Đổi nhanh 5 mức đập Bass |
| `V` | Bật / Tắt Ổn định âm lượng |
| `S` | Mở / Đóng bảng Tinh chỉnh |
| `H` | Ẩn / Hiện giao diện (Chế độ tối giản) |
| `F` | Bật / Tắt toàn màn hình |

## Triển khai

1. Lưu ảnh logo đầu tiên bạn đã chọn vào cùng thư mục với tên `logo.png` (hoặc đổi đường dẫn trong thẻ `<img src="./logo.png" ... />` cho khớp tên file của bạn).
2. Tải `index.html`, `logo.png` và `README.md` lên **GitHub Pages**, **Cloudflare Pages**, **Vercel** hoặc **Netlify** để sử dụng ngay trên máy tính và điện thoại.

## Tác giả & Liên hệ

- **Tác giả:** NNTW *(NoirSuite)*
- **TikTok:** [@nnt.nw](https://www.tiktok.com/@nnt.nw)
- **Email phản hồi:** `noirsuite@hotmail.com`
