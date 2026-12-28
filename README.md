[README.md](https://github.com/user-attachments/files/36911782/README.md)
# Sample Finder

Tìm, nghe thử và kéo sample vào FL Studio (Windows).

## Chạy
1. Cài [Node.js LTS](https://nodejs.org) (chỉ một lần).
2. Giải nén thư mục này, bấm đúp `CHAY.bat`. Lần đầu cần mạng để tải Electron.
3. Muốn có file `.exe` riêng: bấm đúp `DONG-GOI-EXE.bat`, kết quả nằm trong thư mục `dist`.

Không chạy FL Studio bằng quyền Administrator: Windows sẽ chặn kéo thả từ ứng dụng thường sang.

## Dùng
- **+ Thêm thư mục** hoặc thả thư mục vào cửa sổ. Hỗ trợ WAV, MP3, FLAC, OGG, M4A. File gốc không bị sửa.
- Kéo một dòng, hoặc nút **Kéo vào Playlist**, thả vào Playlist hay Channel Rack.
- Nút ghim trên thanh tiêu đề giữ cửa sổ luôn nằm trên FL Studio.
- Phím: `Space` phát/dừng, `/` tìm, `↑ ↓` chuyển và nghe, `← →` tua.

## BPM, tông, nhạc cụ lấy từ đâu
Từ tên file, tên thư mục (`Loop_96BPM_Am.wav`, `Drums/Kick 01.wav`) và dữ liệu ACID trong WAV. Ứng dụng không phân tích âm thanh để đoán BPM; sample thiếu thông tin hiện dấu —.

## Mã nguồn
`main.js` cửa sổ, đọc file, kéo thả · `preload.js` cầu nối · `app/app.js` giao diện · `app/files.js` đọc thông tin file · `app/demo.js` thư viện demo
<img width="1360" height="800" alt="image" src="https://github.com/user-attachments/assets/31b6dbee-1a01-41b3-9e2a-cc09cda35cce" />
