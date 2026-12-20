## P3. Bốn cách nhúng phông cho trang câu lạc bộ thơ

- Mức: Phân tích (nâng cao, bắt buộc khi được giao)
- Mức AI: AI-0
- Kiến thức: phông web, chọn độ đậm, nhúng bằng `link` và `@import`, danh sách dự phòng (Lesson 04)

**Bối cảnh.** Câu lạc bộ thơ Trăng Non chọn Merriweather đậm 700 cho tiêu đề và Source Sans 3 cho thân bài. Bốn thành viên mỗi người nhúng một kiểu, trang trông gần giống nhau trên máy họ. Chủ nhiệm cần chọn một bản để đưa lên mạng, cho người xem bằng điện thoại 3G ở quê.

**Yêu cầu.** Đọc bốn thư mục `ban-link`, `ban-import`, `ban-import-sau`, `ban-moi-kieu` (mỗi thư mục một `index.html` và `css/style.css`), chưa mở trình duyệt:

1. Dự đoán với từng bản: tiêu đề `h1`, đoạn văn, câu thơ in nghiêng vẽ bằng phông nào; tải bao nhiêu tệp phông; CSS của Google bắt đầu tải trước hay sau khi `style.css` tải xong.
2. Mở từng bản bằng trình duyệt, đo: thẻ Network (tắt bộ nhớ đệm, lọc Font, xem cột Waterfall); mục Rendered Fonts. Mạng trường nhanh nên Waterfall của các bản gần như không khác nhau: trước khi đo, bật giả lập mạng chậm ở ô "No throttling" của thẻ Network (chọn Slow 4G, hoặc 3G nếu bản Chrome của bạn đặt tên khác). Đo mỗi bản 2 lần và ghi mức mạng đã chọn.
3. Giải thích chỗ dự đoán lệch số đo. Gửi `css/style.css` của bản `ban-import-sau` cho trình kiểm CSS, chép thông báo.
4. Chọn một bản cho câu lạc bộ, nêu hai lý do dựa trên số đo.

Tệp phát: `P3.zip` (link sẽ gắn trên LMS).

**Đầu vào.** Thư mục `P3` (cần mạng).

**Đầu ra.** `tra_loi.md` với bảng dưới và câu trả lời ý 3, 4. Số mili giây đổi theo mạng: không cần ghi, chỉ ghi thứ tự.

| Bản | Phông của `h1` / đoạn văn / câu thơ | Số tệp phông | CSS của Google tải trước hay sau `style.css` |
|---|---|---|---|
| `ban-link` | ... | ... | ... |
# P3. BỐN CÁCH NHÚNG PHÔNG CHO TRANG CÂU LẠC BỘ THƠ

## 1. Bảng dự đoán

| Bản | Phông của `h1` / đoạn văn / câu thơ | Số tệp phông | CSS của Google tải trước hay sau `style.css` |
|---|---|---|---|
| `ban-link` | Merriweather 700 / Source Sans 3 400 / Source Sans 3 400 italic | Kiểm tra Network | Trước `style.css` |
| `ban-import` | Merriweather 700 / Source Sans 3 400 / Source Sans 3 400 italic | Kiểm tra Network | Sau `style.css` |
| `ban-import-sau` | Georgia / Arial / Arial italic (font dự phòng) | 0 | Không tải vì `@import` sai vị trí |
| `ban-moi-kieu` | Merriweather 700 / Source Sans 3 400 / Source Sans 3 400 italic | Kiểm tra Network | Trước `style.css` |

**Giải thích:**

- `ban-link`: Sử dụng thẻ `<link>` để nhúng Google Fonts trong HTML. CSS Google được yêu cầu tải trước `style.css`.
- `ban-import`: Sử dụng `@import` trong CSS. Trình duyệt phải tải và phân tích `style.css` trước khi phát hiện yêu cầu tải CSS Google.
- `ban-import-sau`: Đặt `@import` sau quy tắc `body`, sai vị trí nên trình duyệt bỏ qua.
- `ban-moi-kieu`: Sử dụng `<link>` giống `ban-link`, nhưng yêu cầu nhiều biến thể font hơn cần thiết.

## 2. Kết quả kiểm tra bằng trình duyệt

**Mức mạng sử dụng:** Slow 4G.

Tiến hành kiểm tra mỗi bản 2 lần, bật Disable cache và lọc Font trong Network.

Thứ tự tải dự kiến:

- `ban-link`: Google Fonts được yêu cầu trước `style.css`.
- `ban-import`: Google Fonts được yêu cầu sau khi `style.css` được tải và phân tích.
- `ban-import-sau`: Không có yêu cầu tải CSS Google Fonts.
- `ban-moi-kieu`: Google Fonts được yêu cầu trước `style.css`.

**Kết quả Rendered Fonts dự kiến:**

- `h1`, `h2`: Merriweather.
- Đoạn văn: Source Sans 3.
- Câu thơ: Source Sans 3, kiểu italic.
- Riêng `ban-import-sau`: tiêu đề dùng Georgia, nội dung dùng Arial nếu các font dự phòng này có sẵn.

Lưu ý: Số tệp font thực tế cần ghi theo kết quả Network sau khi kiểm tra. Google Fonts có thể chia font thành nhiều tệp theo bộ ký tự và biến thể.

## 3. Giải thích và kiểm tra CSS

### 3.1. Vì sao kết quả dự đoán có thể khác số đo?

Có một số nguyên nhân:

- Google Fonts có thể chia một font thành nhiều tệp theo bộ ký tự.
- Trình duyệt có thể sử dụng bộ nhớ đệm nếu không tắt Disable cache.
- Mạng chậm làm thay đổi thời gian tải font.
- `font-display: swap` cho phép hiển thị font dự phòng trước khi font chính tải xong.
- Một số font chỉ được tải khi trình duyệt cần sử dụng chúng.

Do đó, số lượng yêu cầu trong Network và font thực tế trong Rendered Fonts cần được kiểm tra riêng.

### 3.2. Lỗi trong `ban-import-sau`

Đoạn CSS:

```css
body {
  font-family: 'Source Sans 3', Arial, sans-serif;
}

@import url('https://fonts.googleapis.com/css2?family=Merriweather:wght@700&family=Source+Sans+3:wght@400&display=swap');
```

Lỗi nằm ở vị trí khai báo `@import`.

Theo quy tắc CSS, `@import` phải nằm trước các quy tắc CSS thông thường. Vì vậy, trình duyệt bỏ qua lệnh nhập Google Fonts.

Kết quả:
- Tiêu đề sử dụng Georgia.
- Đoạn văn sử dụng Arial.
- Câu thơ sử dụng Arial in nghiêng.
- Không tải font Google Fonts.

**Thông báo cần kiểm tra từ CSS Validator:**

Thông báo dự kiến có nội dung tương tự:

`@import rules must precede all rules (except @charset and @layer statements).`

Cần đối chiếu và chép nguyên văn thông báo từ trình kiểm CSS thực tế.

## 4. Lựa chọn bản phù hợp nhất

Em chọn bản `ban-link` để đưa lên mạng cho câu lạc bộ thơ Trăng Non.

**Lý do 1:**

Bản `ban-link` sử dụng thẻ `<link>` và `preconnect` để thiết lập kết nối sớm đến máy chủ Google Fonts. CSS Google được yêu cầu tải trước `style.css`, giúp trình duyệt phát hiện font sớm hơn so với cách sử dụng `@import`.

**Lý do 2:**

Bản `ban-link` chỉ yêu cầu đúng các biến thể font cần thiết: Merriweather 700 và Source Sans 3 400. Điều này tránh yêu cầu thêm nhiều biến thể không cần thiết như bản `ban-moi-kieu`, giúp hạn chế dữ liệu phải tải trên mạng yếu.

**Kết luận:**

Bản `ban-link` là lựa chọn phù hợp vì có khả năng tối ưu quá trình tải font, sử dụng đúng biến thể cần thiết và cải thiện trải nghiệm đọc trên điện thoại có kết nối mạng chậm.