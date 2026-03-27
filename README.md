# 📰 ĐọcBáo — TTS Tiếng Việt

Webapp đọc báo bằng giọng nói chạy hoàn toàn trên trình duyệt. Không cần server, không cần API key, không tốn tiền.

---

## Tính năng

- **▶ Play / Pause / Resume** — điều khiển đơn giản, phím Space cũng được
- **⚡ Tốc độ** — 1× / 1.25× / 1.5× / 2×, đổi ngay khi đang đọc
- **🎚 Chọn giọng** — giọng Tiếng Việt tự động lên đầu danh sách
- **📋 Auto paste** — bấm một nút dán từ clipboard và phân đoạn luôn
- **📖 Highlight đoạn đang đọc** — click vào đoạn bất kỳ để nhảy tới
- **🌙 Dark mode** — cho vibe nghe đêm
- **📱 Phát nền** — tắt màn hình điện thoại vẫn đọc tiếp (xem bên dưới)
- **Không giới hạn ký tự** — tự động phân đoạn thông minh theo câu/đoạn

---

## Cách dùng

1. Mở file `viet-tts.html` trong trình duyệt (Chrome/Edge khuyến nghị)
2. Dán bài báo vào ô văn bản — hoặc bấm **📋 Dán từ clipboard**
3. Bấm **▶ Đọc ngay** để phân đoạn và bắt đầu đọc
4. Điều chỉnh tốc độ và giọng đọc theo ý thích

---

## Phát nền trên điện thoại (tắt màn hình vẫn đọc)

App dùng 3 kỹ thuật kết hợp để duy trì audio khi màn hình tắt:

| Kỹ thuật | Tác dụng |
|---|---|
| **Silent AudioContext loop** | Giữ browser không suspend tab khi tắt màn hình |
| **Media Session API** | Hiện controls Play/Pause/Prev/Next trên lock screen |
| **Wake Lock API** | Giữ màn hình sáng nếu cần, tự re-acquire khi quay lại |

Khi đang phát sẽ thấy badge **"Phát nền"** nhấp nháy đỏ ở góc trên phải.

### Lưu ý theo thiết bị

**Android + Chrome** ✅ Hoạt động tốt nhất. Hiện notification trên lock screen.

**iOS + Safari** ⚠️ Apple khá hạn chế. Nếu bị dừng khi tắt màn hình, thử:
- Settings → Safari → Advanced → Experimental Features → bật *AudioWorklet*
- Hoặc thêm app vào Home Screen (Add to Home Screen) để chạy như native app

**Desktop** ✅ Không có vấn đề gì, chạy bình thường.

---

## Giọng Tiếng Việt

Web Speech API dùng giọng cài sẵn trong hệ điều hành — **không phải browser**. Nếu không thấy giọng Việt:

**Windows (Chrome/Edge)**
```
Settings → Time & Language → Speech → Add voices → Vietnamese
```
Sau khi cài sẽ có giọng `Microsoft HoaiMy Online` hoặc tương tự.

**Android**
```
Cài đặt → Trợ năng → Văn bản sang lời nói → Google TTS → tải Tiếng Việt
```

**iPhone / Mac**
```
Settings → Accessibility → Spoken Content → Voices → Vietnamese
```

> App sẽ tự hiện hướng dẫn kèm số lượng giọng tìm được nếu không thấy giọng Việt.

---

## Cách phân đoạn văn bản dài

Thay vì cắt cứng theo số ký tự, app phân đoạn theo logic:

1. Tách theo **đoạn văn** (dòng trống) trước
2. Nếu đoạn quá dài → tách theo **câu** (dấu `.` `!` `?` `…`)
3. Mỗi chunk tối đa ~220 ký tự — vừa đủ để browser Speech API không bị timeout

Bài 10.000 chữ sẽ ra khoảng 60–80 đoạn, mỗi đoạn là một câu hoàn chỉnh.

---

## Yêu cầu

- Trình duyệt hiện đại: **Chrome 80+**, **Edge 80+**, **Safari 14+**, **Firefox 75+**
- Không cần internet sau khi tải file (trừ Google Fonts — chỉ ảnh hưởng font chữ)
- Không cần cài đặt, không cần server

---

## Giới hạn đã biết

- **Firefox**: Web Speech API hỗ trợ hạn chế, giọng Việt có thể không có
- **iOS Safari**: Phát nền không ổn định do policy của Apple
- **Một số Android cũ**: Giọng Google TTS cần cập nhật lên phiên bản mới để có tiếng Việt

---

## Tech stack

Không có dependency nào. Thuần HTML + CSS + JS.

| API | Dùng để |
|---|---|
| `Web Speech API` | Text-to-speech |
| `AudioContext API` | Silent loop giữ background playback |
| `Media Session API` | Lock screen controls |
| `Wake Lock API` | Giữ screen awake |
| `Clipboard API` | Auto paste |

---

*Không có backend. Không có tracking. Không có API key. Mở file lên là dùng được.*
