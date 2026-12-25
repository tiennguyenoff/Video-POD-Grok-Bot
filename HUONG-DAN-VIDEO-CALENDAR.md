# HƯỚNG DẪN VIDEO LỊCH XOẮN (CALENDAR)

> **CHỈ đọc file này và thư mục `MEDIA-CALENDAR/` khi làm sản phẩm LỊCH. Làm áo, poster, giấy gói, cốc, móc khóa thì bỏ qua.**
>
> Đọc `QUY-TRINH-TEAM-POD-VIDEO.md` trước, rồi đọc file này. Luật chung (câu khóa, mỗi cảnh tối đa 3s, POV, người Mỹ, watermark, cách gửi video) theo file chính. File này chỉ ghi phần riêng của lịch.
>
> **User chỉ cần gửi ảnh design gốc.** Ảnh lịch mẫu trắng trơn có sẵn trong `MEDIA-CALENDAR/`; user gửi ảnh lịch mẫu riêng thì dùng ảnh của user. Bot tự làm bộ mockup, tạo video, ghép và giao video thành phẩm.

---

## 1. Quy trình

1. Nhận design, lấy ảnh lịch mẫu trong `MEDIA-CALENDAR/`, đặt tên và soát (mục 2).
2. Tạo bộ mockup bằng AI ảnh theo đúng thứ tự: bìa trước → bìa sau → tháng đầu tiên → các tháng còn lại (mục 3).
3. Đối chiếu từng mockup với design, xóa watermark (mục 4).
4. Tạo từng clip video từ mockup (mục 5, 6).
5. Ghép clip bằng hard cut, xuất 1080×1920, gửi (mục 7).

---

## 2. Nhận và soát design

**Ảnh có sẵn trong `MEDIA-CALENDAR/`:**

| File | Dùng để |
|---|---|
| `lich-dong.jpg` | Lịch đóng, trắng trơn. Ảnh khung cho bìa trước |
| `lich-mo.jpg` | Lịch mở, trắng trơn. Ảnh khung cho tháng đầu tiên |
| `vi-du-bia-sau.jpg` | Ví dụ để xem bố cục, decor, ánh sáng. Lỗi cần tránh: chữ nhỏ trên tấm bảng bên trái bị biến dạng |
| `vi-du-thang-4-sai-ngay.jpg` | Ví dụ để xem bố cục, decor, ánh sáng. Lỗi cần tránh: hàng ngày 18–22 bị lặp 2 lần |

- **2 ảnh `vi-du-...` chỉ để xem, không đưa vào làm ảnh tham chiếu**, nếu không AI chép luôn hình in, chữ và lỗi.
- Ảnh lịch mẫu chỉ lấy hình dạng cuốn lịch (gáy xoắn, độ dày, tỉ lệ, cách nằm). Mặt bàn và decor chọn theo chủ đề design.
- Design đặt tên: `cover.png`, `back.png`, `m01.png` ... `m12.png`.
- Nhiều trang gộp trong 1 ảnh thì cắt riêng từng trang bằng đúng pixel gốc, không tạo lại.
- Soát tên tháng, năm, thứ của ngày 1 và số ngày trong tháng. In lịch đúng để đối chiếu (tuần bắt đầu Chủ nhật): `python3 -c "import calendar; print(calendar.TextCalendar(6).formatyear(2027))"`, thay 2027 bằng năm trên design.
- Design sai ngày thì **không tự sửa**, báo user một dòng ngắn: tháng nào, sai chỗ nào.
- Không có bìa sau thì bỏ cảnh bìa sau, không tự vẽ thêm.

**Cấu tạo lịch:** gáy xoắn nằm ngang. Lúc mở, trang trên là ảnh của tháng, trang dưới là bảng ngày của tháng đó. Hình in có thể tràn liền cả 2 trang; vạch ngang giữa design là vị trí gáy xoắn. Mặt sau của tờ bảng ngày chính là ảnh của tháng kế tiếp, nên lật tờ dưới **lên trên** qua vòng xoắn là ra tháng sau. Lúc đóng, vòng xoắn nằm ở cạnh trên của bìa.

---

## 3. Tạo bộ mockup

Mỗi mockup dùng 1 ảnh khung (hình dạng lịch + bối cảnh) và 1 ảnh design, riêng tháng đầu tiên thêm `lich-mo.jpg`. Làm lần lượt, vì ảnh sau dùng ảnh trước làm khung.

| Bước | Ảnh khung | Ảnh design | Kết quả |
|---|---|---|---|
| 1. Bìa trước | `lich-dong.jpg` | `cover.png` | `mock-cover.png`, chốt luôn bàn và đạo cụ cho cả bộ |
| 2. Bìa sau | `mock-cover.png` | `back.png` | `mock-back.png` |
| 3. Tháng đầu tiên | `mock-cover.png` (bối cảnh) + `lich-mo.jpg` (hình dạng) | `m01.png` | `mock-01.png`, chốt góc máy và vị trí lịch mở |
| 4. Các tháng còn lại | **`mock-01.png`** | `m02.png`, `m03.png`... | `mock-02.png`, `mock-03.png`... |

- Bước 4 luôn lấy `mock-01.png` làm khung, **không lấy lại `mock-cover.png`**, nếu không góc lịch mỗi tháng một khác. Không lấy tháng 2 làm khung cho tháng 3, lỗi sẽ cộng dồn.
- Tự chọn mặt bàn và 2–3 món decor hợp chủ đề design (diễn viên, ca sĩ, bóng bầu dục...). Decor không đè lên lịch.
- Ảnh design đã là ảnh chụp cuốn lịch thật (thấy vòng xoắn) thì không cần ảnh lịch mẫu: dùng thẳng ảnh đó, bảo AI đặt lên bàn.
- Ảnh ra 9:16 hoặc vuông, thấy trọn cuốn lịch.

### 3.1. Bìa trước (`lich-dong.jpg` + `cover.png`)
```
Cận cảnh gần, in ảnh thứ hai lên bìa trắng của tấm lịch ở ảnh thứ nhất, phủ kín bìa, giống 100% với ảnh gốc và không bị thay đổi. Giữ đúng hình dạng cuốn lịch, gáy xoắn và độ dày của ảnh thứ nhất, bìa phẳng không cong góc. Tấm lịch được đặt trên [mặt bàn + vị trí], decor 2-3 món đồ liên quan đến [chủ đề design], không món nào đè lên lịch. Bức ảnh chân thật như được chụp bằng điện thoại, không xóa phông, ánh sáng ban ngày tự nhiên, không bị ám vàng, không chỉnh màu.
```

### 3.2. Bìa sau (`mock-cover.png` + `back.png`)
```
Cận cảnh gần, đổi ảnh trên tấm lịch ở ảnh thứ nhất thành ảnh thứ hai (mặt sau của cuốn lịch), giống 100% với ảnh gốc và không bị thay đổi. Bỏ hết hình in và chữ của bìa trước, không ghi thêm chữ nào. Giữ nguyên bối cảnh, góc máy, ánh sáng, vị trí và kích thước tấm lịch của ảnh thứ nhất.
```

### 3.3. Tháng đầu tiên (`mock-cover.png` + `lich-mo.jpg` + `m01.png`)
```
Cận cảnh gần, cuốn lịch này được đặt trên chiếc bàn ở ảnh thứ nhất, giữ nguyên mặt bàn và đồ decor. Lịch được mở ra, nằm ngửa để thấy rõ cùng lúc cả 2 trang, gáy xoắn nằm ngang ở giữa, đúng hình dạng, góc nằm và kích thước cuốn lịch mở ở ảnh thứ hai. Hình in phủ kín cả 2 trang, giống 100% ảnh thứ ba: đúng hình, đúng tên tháng [JANUARY] [2027], đúng từng con số ngày và đúng ô. Bỏ hết hình in của bìa. Thấy trọn cả 4 góc cuốn lịch. Bức ảnh chân thật như được chụp bằng điện thoại, không xóa phông, ánh sáng ban ngày tự nhiên, không bị ám vàng, không chỉnh màu.
```

### 3.4. Các tháng còn lại (`mock-01.png` + `m02.png`...)
```
Giữ nguyên bối cảnh, góc máy, ánh sáng, vị trí, kích thước cuốn lịch và gáy xoắn của ảnh thứ nhất. Chỉ thay toàn bộ hình in trên cả 2 trang lịch thành ảnh thứ hai, giống 100%: đúng hình, đúng tên tháng [FEBRUARY] [2027], đúng từng con số ngày và đúng ô. Không giữ lại hình, tên tháng hay số ngày nào của ảnh thứ nhất. Bức ảnh chân thật như được chụp bằng điện thoại, không xóa phông, không bị ám vàng, không chỉnh màu.
```

---

## 4. Soát mockup trước khi tạo video

Mở mỗi mockup xem một lần, đặt cạnh design:
- **Hình và tên tháng phải cùng một tháng.** Lỗi hay gặp: hình của tháng mới nhưng tên tháng còn sót từ ảnh khung (hình và ngày của tháng 6 mà ghi JANUARY).
- **Đọc từng hàng ngày từ đầu tới cuối, so với lịch in ở mục 2.** Ngày 1 đúng thứ, số tăng liên tục, không thiếu số, không thiếu hàng, **không hàng nào bị lặp** (xem `vi-du-thang-4-sai-ngay.jpg`).
- Chữ nhỏ trong hình in không bị biến dạng (xem `vi-du-bia-sau.jpg`).
- Bàn, đạo cụ, góc lịch khớp với các mockup khác.
- Chữ không lật ngược, thấy trọn cuốn lịch.
- Xóa watermark ngôi sao Gemini (nếu có). Ngôi sao hay nằm đè lên góc phải dưới cuốn lịch, xóa không làm hỏng hình in.

Sai chỗ nào thì tạo lại đúng ảnh đó, không đưa mockup sai vào tạo video.

---

## 5. Chia clip và thời lượng

Mỗi trang 1 cảnh 3s. **Mỗi clip tối đa 3 trang**, nhiều hơn AI dễ sai thứ tự và biến dạng chữ.

| Video | Clip | Tổng |
|---|---|---|
| 3 tháng | Bìa trước + sau (6s) → 3 tháng (9s) | 15s |
| 6 tháng | Bìa (6s) → T1–3 (9s) → T4–6 (9s) | 24s |
| 12 tháng | Bìa (6s) → T1–3 → T4–6 → T7–9 → T10–12 (mỗi clip 9s) | 42s |

- **Quay đủ mọi tháng user gửi design**, thời lượng theo bảng trên. User dặn thời lượng hoặc chọn tháng riêng thì theo user.
- **Tháng liền nhau** (1 → 2 → 3): dùng động tác lật nối tiếp, prompt 6.2.
- **Tháng cách nhau** (ví dụ 1 → 6 → 12): không quay lật từ tháng này ra tháng kia vì sai logic, dùng prompt 6.3.
- Chữ vẫn bị biến dạng thì hạ xuống 2 trang mỗi clip (6s).

---

## 6. Prompt mẫu

- Mỗi clip chỉ đưa mockup của clip đó, đúng thứ tự cảnh. Thay `[Câu khóa chung mục 3]` bằng câu khóa trong file chính.
- **Không tả nội dung trang lịch** (hình, trang phục, chữ, ngày). Chỉ ghi giữ đúng như ảnh tham chiếu.
- Tay chỉ chạm mép ngoài và góc giấy, không che chữ và số.

### 6.1. Bìa trước và bìa sau (6s)
```
[Câu khóa chung mục 3], 6 seconds.

REFERENCE LOCK: <IMAGE_0> is the front cover and <IMAGE_1> is the back cover of the same closed spiral wall calendar, on the same [mặt bàn + đạo cụ]. Keep the calendar size, the metal spiral, the table and the props exactly as in the images. All printed photos, layout and text stay exactly as in the images, no redraw, no altered text, no morphing, no mirroring. POV of a young American woman, only the outer edges of the calendar are touched, the print is never covered.

SHOT A (0–3s, <IMAGE_0>): High-angle medium close-up, POV of a person lifting the closed calendar slightly off the table by its outer edges, tilting it gently toward the daylight, then lowering it a little; the camera pushes in steadily, whole front cover in frame.
Instant hard cut on a single frame, no dissolve, no crossfade, no fade, no overlap, no morphing between shots.
SHOT B (3–6s, <IMAGE_1>): High-angle medium close-up, POV of a person holding the calendar with the back cover facing the camera, tilting it slightly, laying it flat on the table, then smoothing the outer margin; the camera pulls back steadily, whole back cover in frame.
```
Không có bìa sau: bỏ `<IMAGE_1>`, SHOT B dùng `<IMAGE_0>`, POV một người đang đặt lịch xuống bàn rồi vuốt mép ngoài.

### 6.2. Lật 3 tháng liền nhau (9s)
```
[Câu khóa chung mục 3], 9 seconds.

REFERENCE LOCK: <IMAGE_0>, <IMAGE_1> and <IMAGE_2> are three consecutive months of the same open spiral wall calendar lying flat on the same [mặt bàn + đạo cụ]. Keep the calendar size, the metal spiral, the table and the props exactly as in the images. All printed photos, layout, text and dates stay exactly as in the images, no redraw, no altered text, no morphing, no mirroring. Physically accurate flip: the bottom sheet always lifts from its bottom-right corner UPWARD over the horizontal center spiral, never sideways like a book. POV of a young American woman, only the outer edges and corners of the paper are touched, the print is never covered.

SHOT A (0–3s, <IMAGE_0>): High-angle shot looking down at the whole open calendar, POV of a person smoothing the outer right margin, pinching the bottom-right corner, then starting to lift the bottom sheet upward toward the spiral; the camera pushes in slightly.
Instant hard cut on a single frame, no dissolve, no crossfade, no fade, no overlap, no morphing between shots.
SHOT B (3–6s, <IMAGE_1>): Same high angle, POV of a person laying the flipped sheet flat above the spiral so the calendar shows exactly <IMAGE_1>, pressing the outer edge flat, then pinching the bottom-right corner and starting to lift the next sheet; the camera trucks slightly left.
Instant hard cut on a single frame, no dissolve, no crossfade, no fade, no overlap, no morphing between shots.
SHOT C (6–9s, <IMAGE_2>): Same high angle, POV of a person laying the flipped sheet flat above the spiral so the calendar shows exactly <IMAGE_2>, smoothing the outer right margin, then moving away from the page; the camera pulls back steadily, whole calendar in frame.
```

### 6.3. 3 tháng cách nhau (9s)
Giữ prompt 6.2, đổi "three consecutive months" thành "three different months", bỏ câu "Physically accurate flip", thay 3 cảnh bằng:
```
SHOT A (0–3s, <IMAGE_0>): High-angle shot looking down at the calendar already open at <IMAGE_0>, POV of a person smoothing the outer right margin, straightening the calendar on the table, then tapping lightly beside the bottom corner; the camera pushes in slightly.
Instant hard cut on a single frame, no dissolve, no crossfade, no fade, no overlap, no morphing between shots.
SHOT B (3–6s, <IMAGE_1>): Slight 3/4 high angle, the calendar already open at <IMAGE_1>, POV of a person pressing the outer left edge flat, sliding along the bottom edge, then nudging the calendar straight; the camera trucks steadily left to right.
Instant hard cut on a single frame, no dissolve, no crossfade, no fade, no overlap, no morphing between shots.
SHOT C (6–9s, <IMAGE_2>): High-angle shot, the calendar already open at <IMAGE_2>, POV of a person smoothing the outer right margin, pressing the bottom corner flat, then moving away from the page; the camera pulls back steadily, whole calendar in frame.
```

---

## 7. Ghép và xuất

Ghép theo thứ tự bìa → các tháng, chỉ hard cut. Đầu/cuối clip có khung đứng hình thì cắt bớt. Không chỉnh màu để khớp clip, không thêm nhạc hay tiếng lật giấy trừ khi user yêu cầu.

```
for i in 1 2; do ffmpeg -y -i clip$i.mp4 -vf "scale=1080:1920:flags=lanczos,fps=24,setsar=1" -an -c:v libx264 -crf 16 -pix_fmt yuv420p n$i.mp4; echo "file 'n$i.mp4'"; done > list.txt
ffmpeg -y -f concat -safe 0 -i list.txt -c copy final.mp4
```
Video 6 tháng đổi thành `1 2 3`, 12 tháng thành `1 2 3 4 5`.

---

## 8. Lỗi thường gặp

| Lỗi | Cách sửa |
|---|---|
| Hình tháng này nhưng tên tháng của tháng khác | Tạo lại bằng prompt 3.4, ghi rõ tên tháng và năm |
| Góc lịch mỗi tháng một khác | Dùng `mock-01.png` làm ảnh khung cho mọi tháng sau |
| Hàng ngày bị lặp hoặc thiếu | Tạo lại ảnh tháng đó, ghi thêm số hàng và ngày đầu mỗi hàng vào prompt, ví dụ "đúng 5 hàng, ngày Chủ nhật lần lượt: trống, 4, 11, 18, 25" |
| Bìa bị cong góc như ảnh mẫu | Giữ câu "bìa phẳng không cong góc" |
| Sai chữ từ trang thứ 2 trong video | Hạ xuống 2 trang mỗi clip, bỏ hết mô tả nội dung trang |
| Lật ngang như sách | Giữ nguyên câu "UPWARD over the horizontal center spiral, never sideways like a book" |
| Lật tháng 1 ra thẳng tháng 6 | Dùng prompt 6.3 |
| Đổi bàn hoặc đạo cụ giữa các cảnh | Mọi mockup phải đi từ cùng một `mock-cover.png` / `mock-01.png` |
| Tay che bảng ngày | Ghi "only the outer edges and corners are touched, the print is never covered" |
