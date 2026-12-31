# video_english_study_english

Trang web hỗ trợ dự án `listen_english_channel` của **Huu Bao Nguyen**. Khi bấm **📺 Xem video song ngữ** trong tin nhắn Telegram, người học mở thẳng trang của video và có thể xem video YouTube ngay trên trang đó, cùng bản dịch tiếng Việt và phần giải thích.

[Mở trang Video English Study](https://bennynguyen2309.github.io/video_english_study_english/) · [Dự án listen_english_channel](https://github.com/huubao2309/listen_english_channel)

## Cách xem từ Telegram

1. Bấm **📺 Xem video song ngữ** trong tin nhắn Telegram.
2. Nếu trang yêu cầu mật khẩu, nhập mật khẩu và bấm **Mở trang**. Chọn **Ghi nhớ trên thiết bị này** để mở lại nhanh trên cùng trình duyệt.
3. Phát video để theo dõi câu đang nói cùng bản dịch. Bấm vào một câu để phát từ đoạn tương ứng.

## Cấu trúc repo

- `index.html` là trang chủ liệt kê các video đã xuất bản.
- `<VIDEO_ID>.html` là trang học của từng video. Liên kết trong Telegram trỏ thẳng đến trang này theo mã video YouTube.
- `.nojekyll` giúp GitHub Pages phục vụ trực tiếp các tệp tĩnh.

## Cập nhật trang và liên kết Telegram

Dự án `listen_english_channel` quản lý nội dung bài học. Repo này lưu các trang HTML đã mã hóa để xuất bản qua GitHub Pages. Hai repo cần nằm cạnh nhau khi chạy công cụ xuất bản.

Từ thư mục gốc của `listen_english_channel`, chạy lần lượt hai lệnh sau. Lệnh đầu tạo và đưa các trang lên web. Lệnh sau chèn liên kết xem video vào các tin nhắn Telegram đã soạn còn thiếu liên kết.

```bash
python3 scripts/publish_site.py --push
python3 scripts/telegram_links.py
```
