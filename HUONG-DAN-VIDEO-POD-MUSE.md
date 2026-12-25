# HƯỚNG DẪN BỔ SUNG CHO MUSE: VIDEO ÁO POD

> **Chỉ dành cho Muse. Grok bot bỏ qua file này.**
> Đọc `QUY-TRINH-TEAM-POD-VIDEO.md` và `CONCEPT.md` trước, rồi đọc file này. Muse làm một mình nên bỏ qua phần phân vai Leader/Creator. **Chỗ nào file này ghi khác thì theo file này.** Giao tiếp với user bằng **tiếng Việt**.
>
> File này chỉ áp dụng cho **video áo** (thun, hoodie, sweat). Sản phẩm khác làm theo file chính.

---

## 0. Điểm khác file chính

| Hạng mục | Muse làm thế này |
|---|---|
| Ảnh tham chiếu | Nhận ảnh design và ảnh nhân vật/bối cảnh, tự làm mockup 4 khung, cắt 4 panel rồi mới tạo video (mục 5) |
| Số lượt tạo | **1 lượt = 1 video 15s hoàn chỉnh**, cảnh hard cut ghi sẵn trong một prompt. Không tạo nhiều source rồi ghép |
| Độ phân giải | 720p (720×1280), **không upscale** |
| Cảnh cận hình in | Được dùng mặc định, vì hình in đã khóa bằng panel cận của mockup |
| Bị từ chối | **Không tự thử lại**, báo user và chờ quyết định |
| Kiểm tra video | **Được xem video để kiểm tra**, xem một lần (mục 10) |

---

## 1. Thông số video

| Hạng mục | Chuẩn |
|---|---|
| Thời lượng | Đúng 15 giây (user dặn khác thì theo user) |
| Cấu trúc | 5 cảnh × 3s, hoặc 6 cảnh × 2,5s khi có cảnh mở đầu trải phẳng |
| Góc máy | Trung cảnh và cận cảnh. Không toàn cảnh rộng (trừ khung mockup toàn thân) |
| Camera | Ổn định, chỉ rung tay vi mô, đẩy vào đều tay. Không rung mạnh, không whip pan |
| Logo ngực nhỏ | Giữ đúng kích thước và vị trí (thường ở ngực trái người mặc) |

Mục tiêu số một là **hình in rõ nét, đọc được chữ**.

---

## 2. Hạn mức tạo video và quản lý lượt

- Công cụ có **hạn mức video theo 7 ngày**. Chạm trần sẽ báo lỗi `video_daily_budget_exhausted`.
- Công cụ **không** cho biết số lượt còn lại hay thời điểm mở lại. Chưa rõ lượt bị từ chối nội dung có tính vào hạn mức không.
- Không tìm cách vòng qua giới hạn. Chạm trần thì dừng, báo rõ, giữ mockup/panel để tạo lại sau.

**Nguyên tắc:**
1. Mỗi video thành phẩm tối đa 1 lượt tạo.
2. Không tự thử lại khi bị từ chối hay chạm hạn mức: báo user, đề xuất phương án, chờ quyết định.
3. Không tự làm lại vì lỗi nhỏ: báo lỗi kèm video để user quyết.
4. User yêu cầu làm lại thì nói rõ đây là lượt tốn thêm.
5. Mẫu rủi ro bị từ chối (mục 9): cảnh báo trước, chỉ thử 1 lượt.
6. Đếm và báo cáo số lượt đã dùng: thành công / bị từ chối / chạm hạn mức.
7. Làm mockup và cắt panel **trước** khi tốn lượt video. Lỗi thì sửa ở khâu ảnh.

---

## 3. Quy trình từng bước

```
Ảnh design áo + ảnh nhân vật/bối cảnh (user gửi)
        │
        ▼
[1] Phân tích mẫu: loại áo, in 1 mặt hay 2 mặt, logo ngực, bối cảnh, vibe
        │
        ▼
[2] Tạo mockup 4 khung (ảnh ngang 16:9), mục 5
        │
        ▼
[3] Kiểm tra mockup. Lỗi thì tạo lại mockup
        │
        ▼
[4] Cắt 4 panel, đặt tên theo mục 4
        │
        ▼
[5] Tạo video: 1 lượt, chỉ đưa 4 panel đúng thứ tự, mục 6–8
        │
        ▼
[6] Kiểm tra video, mục 10
        │
        ▼
[7] Bàn giao, mục 11
```

Nhiều mẫu cùng lúc: tạo mockup song song, kiểm tra từng cái, rồi tạo video song song. Mỗi video vẫn đúng 1 lượt.

---

## 4. Tổ chức file và đặt tên

```
workspace/pod-video/
├── mockups/    # mockup 4 khung: NN-<loại áo>-<bối cảnh>.webp
├── panels/     # panel cắt từ mockup: NN-<số khung>-<tên khung>.png
├── videos/     # thành phẩm: NN-<loại áo>-<bối cảnh>-15s-720p.mp4
├── qc/         # khung trích kiểm tra: NN-contact.jpg
└── prompts/    # prompt lưu lại khi user yêu cầu gửi prompt
```

- Đánh số `NN` tăng dần, **không dùng lại số** của mẫu đã bỏ hoặc bị từ chối.
- Bản sửa dùng **số mới**, khi bàn giao nói rõ thay thế bản nào.
- Ghi rõ đường dẫn file đích khi gọi công cụ tạo video; kiểm tra file tồn tại trong `videos/` trước khi báo xong.

---

## 5. Mockup 4 khung

### Nguyên tắc

- **Ảnh 1 (design)** là tham chiếu chính xác cho áo và họa tiết in.
- **Ảnh 2 (nhân vật)** là tham chiếu chính xác cho nhân vật và bối cảnh. Giữ diện mạo, mũ, quần, phụ kiện; chỉ thay áo.
- Một ảnh ngang **16:9 gồm 4 khung dọc**, viền trắng mỏng, cùng nhân vật, địa điểm, ánh sáng.
- Bối cảnh gốc ban đêm/tối mà user yêu cầu ánh sáng tự nhiên: chuyển sang cùng địa điểm ban ngày và nói rõ khi bàn giao.
- Áo gốc là sát nách/vest/crop top mà áo đích là hoodie/sweatshirt: nhấn mạnh **tay dài đầy đủ, dáng áo thường**, vì model hay giữ dáng áo gốc.

### 4 khung theo loại mẫu

| Khung | Áo in 2 mặt | Áo in 1 mặt trước |
|---|---|---|
| 1 | Toàn thân mặt trước | Toàn thân mặt trước |
| 2 | Cận hình in mặt trước | Cận hình in mặt trước |
| 3 | Toàn thân mặt sau | Trung cảnh mặt trước nghiêng 3/4 |
| 4 | Cận lưng trên (toàn bộ in lưng) | Cận chặt hình in mặt trước |

### Prompt mockup, áo in 2 mặt (thay phần trong [ ])

```text
Dùng ảnh thứ nhất làm tham chiếu chính xác cho họa tiết in, chuyển họa tiết sang
[áo hoodie đen, mũ hạ sau cổ không trùm đầu, không dây rút, túi kangaroo /
 áo sweatshirt đen cổ tròn nỉ fleece tay dài, không mũ, không phải áo len đan /
 áo thun đen phom thường].
Dùng ảnh thứ hai làm tham chiếu nhân vật và bối cảnh: cùng một [mô tả nhân vật:
giới tính, tóc, mũ, quần, phụ kiện], ở [bối cảnh], ánh sáng tự nhiên ban ngày.
Nhân vật mặc [áo đích] thay cho [áo gốc], giữ nguyên [mũ/quần/phụ kiện/diện mạo],
tay buông thấp, tóc gạt sau vai để không che hình in.

Tạo MỘT ảnh ngang 16:9 gồm 4 khung dọc cạnh nhau, viền trắng mỏng,
cùng nhân vật cùng địa điểm:
Khung 1: toàn thân mặt trước, đứng thẳng, tay buông thấp. Mặt trước chỉ có MỘT
hình in nhỏ ở ngực trái của người mặc: [mô tả logo], đúng ảnh thứ nhất, giữ đúng
kích thước nhỏ và vị trí, không phóng to, không thêm hình in khác.
Khung 2: cận ngực trên mặt trước, rõ hình in nhỏ ngực trái, đúng kích thước vị trí.
Khung 3: toàn thân mặt sau quay lưng về camera, [mũ hoodie hạ sau cổ không che in],
cùng bối cảnh. Mặt sau in đúng ảnh thứ nhất: [mô tả bố cục in lưng], chép đúng
nguyên văn từng ký tự.
Khung 4: cận lưng áo, rõ toàn bộ họa tiết mặt sau, không bị che.
Họa tiết giống hệt ảnh thứ nhất về bố cục, màu, tỉ lệ, hình và chữ;
không đưa in lưng lên mặt trước. Áo mới tinh, vải dày sạch, đen sâu,
không nhăn bạc xù bẩn, rũ tự nhiên.
Ảnh chụp chân thật như điện thoại, ánh sáng tự nhiên ban ngày, cân bằng trắng
trung tính, tuyệt đối không chỉnh màu, không filter, không ám vàng/cam,
không xóa phông, hậu cảnh rõ nét, không thêm chữ ngoài họa tiết in, không watermark.
```

### Prompt mockup, áo in 1 mặt trước

```text
Dùng ảnh thứ nhất làm tham chiếu chính xác cho họa tiết in mặt trước, chuyển họa
tiết sang [áo đích]. Dùng ảnh thứ hai làm tham chiếu nhân vật và bối cảnh:
cùng một [mô tả nhân vật], ở [bối cảnh], nắng ban ngày. Nhân vật mặc [áo đích]
thay cho [áo gốc], tóc gạt ra sau vai để không che hình in, giữ nguyên
[mũ/quần/phụ kiện/diện mạo].

Tạo MỘT ảnh ngang 16:9 gồm 4 khung dọc cạnh nhau, viền trắng mỏng, cùng nhân vật
cùng địa điểm. Mẫu này in một mặt trước nên cả 4 khung đều là mặt trước:
Khung 1: toàn thân mặt trước, đứng thẳng, tay buông thấp. Hình in lớn giữa ngực
đúng ảnh thứ nhất: [mô tả bố cục hình in], chép đúng nguyên văn từng ký tự.
Khung 2: cận cảnh hình in mặt trước, rõ toàn bộ họa tiết và chữ, sắc nét.
Khung 3: trung cảnh mặt trước hơi nghiêng 3/4, [tư thế bám bối cảnh], hình in
vẫn hiện rõ trọn vẹn, tóc sau vai không che in.
Khung 4: cận cảnh chặt hơn vào phần trên hình in, rõ chi tiết chính và chữ lớn.
Họa tiết giống hệt ảnh thứ nhất về bố cục, màu, tỉ lệ, hình và chữ;
mặt sau áo trơn không in. Áo mới tinh, vải dày sạch, đen sâu, không nhăn bạc.
Ảnh chân thật như điện thoại, ánh sáng tự nhiên ban ngày, cân bằng trắng
trung tính, tuyệt đối không chỉnh màu, không filter, không ám vàng/cam,
không xóa phông, hậu cảnh rõ nét, không thêm chữ ngoài họa tiết in, không watermark.
```

### Biến thể: bối cảnh có vật thật giống hệt hình in

Khi user yêu cầu (ví dụ xe in trên lưng áo đỗ cạnh người mẫu), thêm đoạn này vào prompt mockup và giữ yêu cầu trong prompt video:

```text
QUAN TRỌNG NHẤT: đỗ/đặt ngay cạnh nhân vật trong bối cảnh là [vật thật] giống hệt
100% [vật] in trên mặt sau áo ở ảnh thứ nhất: [mô tả chi tiết nhận diện: màu,
kiểu dáng, chi tiết đặc trưng], không đổi màu, không đổi kiểu. Cả 4 khung đều
thấy [vật thật] trong bối cảnh; [vật] không che áo.
```

Chi tiết nhận diện càng cụ thể thì vật trong cảnh càng khớp hình in. Ở cảnh cận ngực, vật thật chỉ còn thấy một phần ở mép khung là bình thường, báo trước cho user.

### Kiểm tra mockup (bắt buộc mở ảnh xem)

- [ ] Chữ trên áo đúng nguyên văn, không sai/thiếu ký tự, không lật gương
- [ ] Logo ngực đúng kích thước và vị trí, không bị phóng to
- [ ] In lưng không bị đưa lên mặt trước và ngược lại
- [ ] Đủ hai tay áo dài (hoodie/sweatshirt), mũ hạ sau cổ, không dây rút thừa
- [ ] Ánh sáng tự nhiên, không ám vàng/cam, không xóa phông
- [ ] Nhân vật/bối cảnh nhất quán cả 4 khung, tóc/tay không che in
- [ ] Không watermark, không chữ lạ ngoài họa tiết

Mockup lỗi thì tạo lại ở khâu ảnh. **Không** đưa mockup lỗi vào tạo video.

### Cắt panel

Cắt theo viền trắng: quét tìm cột trắng nhất quanh các mốc 1/4, 1/2, 3/4 chiều ngang, cắt lùi 4px mỗi phía.

```python
from PIL import Image

def crop_panels(src, prefix, names):
    im = Image.open(src).convert("RGB")
    W, H = im.size
    px = im.load()
    dividers = []
    for target in (W // 4, W // 2, 3 * W // 4):
        dividers.append(max(
            range(target - 30, target + 31),
            key=lambda x: sum(1 for y in range(0, H, 8) if min(px[x, y]) > 242),
        ))
    bounds = [0] + dividers + [W]
    for i, name in enumerate(names):
        x0 = bounds[i] + (4 if i > 0 else 0)
        x1 = bounds[i + 1] - (4 if i < 3 else 0)
        im.crop((x0, 0, x1, H)).save(f"panels/{prefix}-{i+1}-{name}.png")

# Áo 2 mặt:
crop_panels("mockups/NN-....webp", "NN",
            ["front-medium", "front-close", "back-medium", "back-close"])
# Áo 1 mặt trước:
crop_panels("mockups/NN-....webp", "NN",
            ["front-medium", "front-close", "front-34", "front-close2"])
```

---

## 6. Nguyên tắc prompt video

1. **Chỉ đưa 4 panel làm tham chiếu, không đưa ảnh design gốc.** Brief dài kèm design gốc từng bị từ chối.
2. **Thứ tự panel cố định:**
   - Áo 2 mặt: `back-medium → front-medium → back-close → front-close`
   - Áo 1 mặt: `front-medium → front-close → front-34 → front-close2`
3. **Prompt dưới khoảng 4000 ký tự.** Không chép lại toàn bộ chữ trên áo, chỉ ghi giữ đúng như ảnh tham chiếu (chữ đã khóa trong panel).
4. Mỗi cảnh ghi: **mặt áo (SAU/TRƯỚC) + cỡ cảnh + 4–5 hành động nhỏ tự nhiên + chuyển động máy**. Nhân vật luôn chuyển động, tay thấp, không che in, không làm méo hình in.
5. Ghi rõ file đích và yêu cầu kiểm chứng (thời lượng, độ phân giải).

### Động tác mẫu (chọn 4–5 mỗi cảnh, bám bối cảnh)

- Bước ngang qua vật trong cảnh, lướt tay trên mép bàn/lan can ở ngang hông
- Kéo nhẹ gấu áo, vuốt hai bên áo **dưới** hình in
- Chạm vành mũ/kính rồi hạ tay ngay
- Chỉnh cổ tay áo ở vị trí thấp, gật đầu nhẹ, liếc sang bên
- Đổi chân trụ, bước thêm một bước, xoay vai rất nhẹ
- Cảnh trải phẳng: vuốt tay áo, kéo thẳng cổ tay áo, ép phẳng mép gấu, không chạm lên họa tiết

Tránh: khoanh tay trước ngực, giơ tay che in, quay người nhanh, nhảy, động tác mạnh, cầm đồ uống che áo.

---

## 7. Prompt video, áo in 2 mặt (5 cảnh × 3s)

Cấu trúc: **SAU trung → TRƯỚC trung → SAU trung-cận → TRƯỚC cận ngực → SAU trung-cận kết**. Mặt trước là họa tiết chính thì vẫn mở bằng mặt sau, đổi cảnh kết thành TRƯỚC cận.

```text
Create ONE finished product video, exactly 15 seconds, vertical 9:16,
720p (720x1280), no upscale, single generation with hard cuts inside it.
Save the finished file as
workspace/pod-video/videos/[NN-ten-file]-15s-720p.mp4 and verify
duration and resolution.

Use only the four attached references in order: back view, front view,
back close-up, front close-up. Same American [man/woman] throughout:
[mô tả nhân vật ngắn: tóc, mũ, quần, phụ kiện], in/at [bối cảnh],
bright natural daylight. [He/She] wears the same black [hoodie/sweatshirt/
T-shirt] exactly as in the references: [hood down behind the neck,
no drawstrings, long sleeves, kangaroo pocket / crewneck fleece, long
sleeves, ribbed cuffs and hem, no hood]. Keep the garment and its printed
artwork exactly as shown in every shot, sharp and legible, never mirrored,
never swapped between front and back; the small chest print stays small
on [his/her] left chest. Hands stay low so nothing covers the print.
[Hair swept behind the shoulders so it never covers the print.]

Style: realistic phone video, natural daylight, neutral white balance,
absolutely no color grading, no filter, no warm tint, no background blur,
sharp background, normal real-time pace, no slow motion, continuous
motion, no on-screen text, no dialogue, no music. Camera stable, only
faint handheld micro-movement. Medium shots and close-ups only.

Five shots of 3 seconds, instant hard cut between shots:
1) Back medium: [he/she] walks [along/past vật trong cảnh] away from
camera, [động tác tay thấp], tugs the hem, glances aside, steps again;
camera follows steadily, whole back print sharp.
2) Front medium: [he/she] walks toward camera, touches [hat brim/glasses]
and lowers the hand, smooths the sides below the chest print, gives a
slight nod, steps again; camera pushes in steadily.
3) Back medium-close, square behind [him/her]: takes small steps, adjusts
a sleeve cuff, tugs the hem, turns the head to the side, shifts weight to
the other leg; camera pushes in toward the back artwork, lettering sharp.
4) Front close-up of the upper chest: [he/she] breathes, adjusts a sleeve
cuff low, glances aside, looks back to camera, gives a slight nod; camera
pushes in, small chest print readable at its true size.
5) Back medium-close ending, square behind [him/her]: [he/she] takes a
step, looks over toward [vật trong cảnh], tugs the hem, shifts weight,
steps again, hands low; one steady push-in toward the back artwork, sharp
to the final frame.
```

---

## 8. Prompt video, mở đầu trải phẳng (6 cảnh × 2,5s)

Dùng khi user yêu cầu mở đầu trải phẳng. Áo 2 mặt: trải **mặt sau** hướng lên, các cảnh sau xen kẽ theo mục 7. Áo 1 mặt trước: trải **mặt trước** hướng lên, các cảnh sau toàn mặt trước như mẫu dưới.

```text
Create ONE finished product video, exactly 15 seconds, vertical 9:16,
720p (720x1280), no upscale, single generation with hard cuts inside it.
Save the finished file as
workspace/pod-video/videos/[NN-ten-file]-flatlay-15s-720p.mp4 and verify
duration and resolution.

Use only the four attached references in order: [front medium, front
close-up, front three-quarter, tighter front close-up, hoặc thứ tự
2 mặt ở mục 6]. Same American [man/woman] throughout: [mô tả nhân vật
ngắn], in/at [bối cảnh], bright natural daylight. [He/She] wears the same
black [loại áo] exactly as in the references: [đặc điểm áo]. The print is
on the front only [hoặc: keep front and back artwork exactly as shown];
keep the garment and its printed artwork exactly as shown in every shot,
sharp and legible, never mirrored. Hands and hair never cover the print.

Style: realistic phone video, natural daylight, neutral white balance,
absolutely no color grading, no filter, no warm tint, no background blur,
sharp background, normal real-time pace, no slow motion, continuous
motion, no on-screen text, no dialogue, no music. Camera stable, only
faint handheld micro-movement. Medium shots and close-ups only, except
the opening flat-lay shot.

Six shots of 2.5 seconds, instant hard cut between shots:
1) OPENING FLAT LAY: the same black [loại áo] laid perfectly flat on
[clean concrete floor / weathered wooden planks / wooden porch floor],
[front/back] side facing up, whole artwork visible exactly as the
close-up reference, both sleeves fully inside the frame. POV of a person
smoothing one sleeve, straightening a cuff, pressing the hem edge flat
and brushing the shoulder seam, never touching the artwork. Camera looks
down at a slight angle and trucks steadily across the garment.
2) Front medium: [he/she] walks toward camera [along vật trong cảnh],
brushes a hand along [lan can/mép bàn] at hip height, tugs the hem,
smiles slightly, steps again; camera pushes in, whole front print sharp.
3) Front close-up of the chest print: [he/she] breathes, adjusts a sleeve
cuff low, glances aside, looks back, gives a slight nod; camera pushes in
steadily, artwork crisp and legible.
4) Front three-quarter medium: [tư thế bám bối cảnh], touches [hat brim]
then lowers the hand, smooths the side below the print, turns the head,
shifts weight; camera drifts steadily, print fully visible.
5) Tighter front close-up, square to the chest: [he/she] sways naturally,
rolls the shoulders slightly, adjusts the hem low, nods; steady push-in,
artwork sharp with no warping.
6) Front medium-close ending: [he/she] steps toward camera, smiles, nods,
tugs the hem, keeps moving with hands low; one steady push-in toward the
front artwork, sharp to the final frame.
```

Luôn giữ câu **"both sleeves fully inside the frame"**, thiếu thì tay áo dễ bị cắt ở mép khung.

---

## 9. Mẫu rủi ro bị từ chối

- **Mẫu tưởng niệm người đã khuất** (chân dung + năm sinh–năm mất + chữ tưởng niệm) rất dễ bị từ chối `integrity_check_failed`, kể cả khi brief rút gọn và không mô tả họa tiết.
- **Mẫu có chân dung người thật kèm nội dung sức khỏe/bệnh tật** cũng nên coi là rủi ro.
- Cảnh báo user **trước** khi tạo, chỉ thử 1 lượt (nhiều mẫu giống nhau thì thử 1 video trước). Bị từ chối thì dừng và báo rõ, không tìm cách vòng qua kiểm tra của công cụ.
- Phương án đề xuất cho user: giữ mockup để dùng ảnh tĩnh; gửi prompt đầy đủ để user tự chạy ở công cụ khác; hoặc dựng video tạm từ panel bằng zoom/pan (không tốn lượt, người mẫu không chuyển động thật), chỉ làm khi user đồng ý.

---

## 10. Kiểm tra video sau khi tạo (xem một lần)

Muse được ngoại lệ luật "không tự xem lại video" của file chính. Kiểm tra **một lần** trước khi bàn giao, không xem đi xem lại để tiết kiệm hạn mức.

```bash
# Thời lượng + độ phân giải + fps
ffprobe -v error -select_streams v:0 \
  -show_entries stream=width,height,avg_frame_rate \
  -show_entries format=duration -of csv=p=0 <file.mp4>
# Kỳ vọng: 720,1280,24/1 và 15.000000

# Trích khung giữa mỗi cảnh, ghép contact sheet để xem một lượt
# 5 cảnh: 1.5 4.5 7.5 10.5 13.5 | 6 cảnh: 1.25 3.75 6.25 8.75 11.25 13.75
ffmpeg -y -v error -ss <t> -i <file.mp4> -frames:v 1 -vf scale=360:640 qc/NN-f<i>.jpg
ffmpeg -y -v error -i qc/NN-f1.jpg ... -filter_complex hstack=inputs=<n> qc/NN-contact.jpg
```

Trên contact sheet kiểm tra: đủ số cảnh và đúng thứ tự mặt áo, hình in rõ không lật gương, logo đúng size/vị trí, mũ hạ sau cổ, không ám màu, vật trong cảnh (nếu yêu cầu) có mặt và khớp hình in.

Lỗi nhỏ thì **báo cho user, không tự làm lại**:
- Logo ngực lệch nhẹ về giữa ở cảnh cận.
- Tay áo/tay che tạm một phần chữ: báo rõ mốc giây.
- Chữ rất nhỏ khó đọc ở 720p: nói rõ giới hạn độ phân giải, không hứa upscale.
- Vật thật chỉ thấy ít ở cảnh cận ngực.

---

## 11. Bàn giao và giao tiếp với user

- Gửi mockup cho user xem trước hoặc trong lúc video đang tạo, kèm phân công mẫu/nhân vật, cấu trúc cảnh, rủi ro nếu có.
- Video xong: đính kèm file ngay trong tin nhắn, ghi nhãn từng video, nêu thông số **đã kiểm chứng** (thời lượng, độ phân giải, fps), số lượt tạo, cấu trúc cảnh và lỗi nhỏ.
- Nhiều video xong lệch thời điểm: bàn giao từng video, nói rõ còn video nào đang chờ.
- Bị từ chối/chạm hạn mức: báo ngay, phân biệt **lỗi nội dung** (`integrity_check_failed`) với **chạm hạn mức** (`video_daily_budget_exhausted`), nêu mockup/panel còn giữ và phương án tiếp theo.
- Phân biệt **video thành phẩm** với **bản chốt để đăng** (bản sửa thay thế bản cũ).
- Không hứa thời gian hoàn thành, không khẳng định số lượt còn lại, không nói "chắc chắn qua" với mẫu rủi ro.

---

## 12. Checklist một mẫu

- [ ] Xác định loại áo, in 1 mặt/2 mặt, logo ngực, nhân vật, bối cảnh, vibe, yêu cầu đặc biệt
- [ ] Cảnh báo rủi ro nếu mẫu thuộc mục 9
- [ ] Tạo mockup 4 khung, mở ảnh kiểm tra, sửa ở khâu ảnh nếu lỗi
- [ ] Cắt 4 panel đúng tên, gửi mockup cho user
- [ ] Tạo video 1 lượt: 4 panel đúng thứ tự, prompt mục 7 hoặc 8, ghi file đích
- [ ] ffprobe + contact sheet, xem một lần
- [ ] Bàn giao video đính kèm + thông số + lỗi nhỏ, cập nhật đếm lượt
