# chess.dih v1.0 (Bản Android + Giao diện Glass)

Bản đóng gói **1 file duy nhất** (`index.html`) — chỉ cần upload lên GitHub Pages là dùng được ngay trên điện thoại Android và máy tính, không cần cài server hay build gì thêm.

## Cấu trúc thư mục
- `index.html` — Toàn bộ game cờ vua `chess.dih v1.0` (đã gộp sạch CSS, JS, SVG, âm thanh, engine AI + Stockfish, 6 bot 2D, câu đố, bài học, phòng online, giao diện Glass).
- `manifest.json` — Cấu hình cài đặt như ứng dụng (PWA) trên Android.
- `icons/` — Bộ 5 mẫu icon app thiết kế riêng (512×512 PNG + SVG) cho Android & Samsung Theme Park:
  - `chess-dih-glass.png` — Kính mờ xanh ngọc (Glass)
  - `chess-dih-dark.png` — Tối Studio
  - `chess-dih-gold.png` — Đen vàng hoàng gia
  - `chess-dih-light.png` — Sáng gốm ngà
  - `chess-dih-transparent.png` — Nền trong suốt (để ghép trực tiếp trong Samsung Theme Park)

## Cách đưa lên GitHub Pages (2 phút)
1. Tạo 1 repository mới trên GitHub (để chế độ **Public**), ví dụ tên `chess-dih`.
2. Bấm **Add file → Upload files**, kéo `index.html` (hoặc kèm `manifest.json` và thư mục `icons/`) vào rồi bấm **Commit changes**.
3. Vào **Settings → Pages → Build and deployment → Branch**, chọn `main` / `(root)` → **Save**.
4. Chờ khoảng 1 phút, mở link `https://<ten-github>.github.io/chess-dih/` trên Chrome Android.
5. Bấm menu `⋮` của Chrome → **Thêm vào màn hình chính** (Add to Home screen).

## Cách đổi icon kính mờ bằng Samsung Theme Park
1. Tải ảnh `icons/chess-dih-transparent.png` hoặc `icons/chess-dih-glass.png` về điện thoại.
2. Mở **Good Lock → Theme Park → Icon → Create New**.
3. Chạm vào icon `chess.dih` → chọn **Change icon → Gallery** → chọn file PNG vừa tải.
4. Chỉnh độ mờ / hình dáng kính (Squircle / Round) theo ý thích → **Save & Apply**.
