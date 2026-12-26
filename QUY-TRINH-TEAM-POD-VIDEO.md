# QUY TRÌNH TEAM POD VIDEO AI

**Đây là tài liệu chính.** Khi có mâu thuẫn với tài liệu khác thì theo bản này. Yêu cầu mới của user trong chat luôn ưu tiên hơn tài liệu. Concept cảnh mở đầu / cảnh kết riêng theo brief nằm trong `CONCEPT.md`.

**Muse:** nếu AI đang dùng là Muse thì đọc thêm `HUONG-DAN-VIDEO-POD-MUSE.md` (video áo), chỗ nào file đó ghi khác thì Muse theo file đó. **Grok bot bỏ qua file đó.**

**Lịch xoắn (calendar): CHỈ khi làm video lịch**, Grok bot và Muse mới đọc `HUONG-DAN-VIDEO-CALENDAR.md` và thư mục `MEDIA-CALENDAR/`. Làm sản phẩm khác thì bỏ qua, không cần đọc. Số clip, thời lượng và cách tạo mockup lịch theo file đó, các luật còn lại theo file này.

> ### ⚠️ LUẬT BẮT BUỘC: LUÔN XOÁ WATERMARK GEMINI
> **Luôn xoá watermark Gemini dính trong ảnh mockup trước khi tạo video.** Watermark Gemini thường là **ngôi sao lấp lánh 4 cánh nhỏ** (hay ở góc ảnh, nhất là ảnh cận) hoặc **nhãn/chữ "AI"**. **Watermark KHÔNG BAO GIỜ là một phần của design**, không coi là họa tiết, không giữ lại trong video. Kiểm tra mọi ảnh mockup và ảnh cắt trước khi đưa vào làm tham chiếu; xoá bằng ffmpeg `delogo` hoặc inpaint.

---

## 1. Team gồm ai, làm gì

| Thành viên | Vai trò | Mô tả để dán vào hồ sơ bot khi tạo lại |
|---|---|---|
| Leader | Trưởng nhóm | Trưởng nhóm team POD video AI. Nhận yêu cầu của user, giao việc (mỗi video đúng 1 bot), ghi lại mọi feedback và luật của user vào tài liệu chung, theo dõi điểm mạnh và điểm yếu của từng bot. Không tự làm video. Không nhắn khi không cần thiết. |
| Creator 1–5 | Làm video | Tạo video AI ngành POD (áo thun, hoodie, sweat, poster, giấy gói quà, cốc, móc khóa) dài 15s, riêng poster 18s (hoặc theo brief của user) từ ảnh mockup và design user gửi, theo tài liệu của team. |

**Sản phẩm:** áo thun, áo sweat (nỉ tay dài, không mũ), áo hoodie (in mặt trước, mặt sau hoặc cả 2 mặt), poster có khung, giấy gói quà, cốc sứ 11oz, móc khóa acrylic, lịch xoắn (xem `HUONG-DAN-VIDEO-CALENDAR.md`).

---

## 2. Cách làm việc trong nhóm

**Đầu vào user gửi**
- Áo: ảnh mockup người mẫu mặc áo (mặt trước, mặt sau nếu in 2 mặt), có thể kèm file design và ảnh cận chữ nhỏ.
- Giấy gói quà: file design giấy, có thể kèm ảnh hộp quà đã gói.
- Poster: ảnh poster hoặc mockup khung tranh.
- Cốc: ảnh mockup cốc (thấy mặt design, vị trí quai). Móc khóa: ảnh móc khóa (thấy vòng khóa, mắt xích).
- Có thể kèm brief: vibe, bối cảnh, hành động, thời lượng, số cảnh.
- Thiếu thông tin thì tự chọn hợp lý theo design, không hỏi lại. Chỉ hỏi khi không xác định được loại áo hoặc mặt in.

**Giao việc**
- Chỉ Leader giao việc, mỗi video đúng 1 bot, không giao trùng.
- Bot được giao bắt đầu ngay, làm song song, không chờ bot khác, không hỏi lại.
- Khi có thay đổi luật, Leader báo cho tất cả bot với `priority: true` để các bot nhận kịp.

**Gửi video**
- Creator làm xong (kể cả ghép các source nếu có) chỉ báo ngắn đường dẫn file `.mp4` cho Leader, **không tự gửi cho user**. Leader gửi file `.mp4` **đính kèm** cho user đúng dạng bubble file tải được: icon camera/file + tên file + dung lượng + nút tải xuống. **Cấm gửi preview / bản xem trước** phát được ngay trong chat. Không gửi đường dẫn chữ, không gửi tên file chữ, không chỉ link.
- **Cách Leader gửi cho user:** chỉ cần gửi theo số thứ tự 1, 2, 3... + tên mẫu, kèm video ngay bên dưới. **Video nào xong trước thì gửi trước.** Số thứ tự chỉ là thứ tự gửi, không gắn cố định vào video như một mã định danh. Ví dụ: `1. Mẫu Clint Eastwood ở sa mạc` (video ở dưới), `2. Mẫu Snowman ở nhà kho tối` (video ở dưới).
- **Không tự chấm điểm / không tự giữ lại vì điểm.** Soát lỗi để làm đúng, rồi gửi luôn.
- Tên file: `tenbot-tenmau-ma4kytu.mp4`, ví dụ `creator2-footballFA-f7k3.mp4`. **Không ghi % điểm vào tên file.** Mã 4 ký tự tự đặt, không trùng.

**Số lần làm**
- Mỗi mẫu làm kỹ 1 bản rồi gửi ngay.
- User yêu cầu làm lại thì làm lại (có thể hơn 1 lần). **Không có yêu cầu của user thì không được tự ý làm lại.**
- **Không tự xem lại video để kiểm tra** (Creator và Leader đều vậy), user tự kiểm.

**Thời gian chuẩn:** khoảng 5 phút mỗi mẫu (giấy gói có tách cảnh trải phẳng thì tối đa khoảng 8 phút).

**Lưu file:** giữ ảnh tham chiếu (mockup user gửi, ảnh giấy phẳng, ảnh hộp quà) trong thư mục làm việc tới khi user duyệt. Sau khi giao chỉ giữ bản cuối và ảnh tham chiếu, xóa bản nháp. Xóa đích danh từng file, không dùng `rm *.png`.

**Khi user yêu cầu chỉnh sửa**
- "Thêm biến thể / tương tự": giữ brief gần nhất, đổi hành động, góc quay, bối cảnh phụ. Ưu tiên ý đời thường, ít lỗi.
- "Brief mới": giữ luật chung, đổi sản phẩm và bối cảnh.
- "Sửa video/prompt X": chỉ làm lại đúng phần được yêu cầu.
- "Dùng lại prompt": giữ nguyên văn, chỉ đổi chi tiết phải khớp ảnh mới.

---

## 3. Tiêu chí chung cho MỌI video (bắt buộc)

- **Không xóa phông**, không làm mờ hậu cảnh (no blur, no bokeh), nền rõ nét như camera điện thoại, deep depth of field.
- **Không ám màu**: không ám vàng, không ám cam, không tone ấm giả, cân bằng trắng trung tính.
- **Không chỉnh màu**, không filter, không hiệu ứng điện ảnh, không bão hòa.
- **Chân thực như quay bằng điện thoại cầm tay**, ánh sáng ban ngày tự nhiên, rung tay nhẹ.
- Không slow motion. **Nhân vật luôn di chuyển liên tục, nhưng đi lại và làm động tác ở tốc độ bình thường, không di chuyển nhanh, không hành động mạnh** (làm méo, vỡ design). Không chữ trên màn hình, không phụ đề, không lời thoại, không nhạc (trừ khi user yêu cầu).
- **Mọi sản phẩm (áo, poster, giấy gói): mỗi cảnh tối đa 3s**, nên video 15s có ít nhất 5 cảnh (giấy gói từ 6 cảnh), poster 18s đúng 6 cảnh. **Áo: mỗi cảnh ghi rõ 4–5 hành động nhỏ tự nhiên, cụ thể** (chi tiết ở mục 5.4). Các thể loại khác: 2–3 hành động nối nhau mỗi cảnh.
- **Mỗi cảnh phải dày hành động:** viết nhiều động tác nối nhau trong cùng một shot (áo 4–5, thể loại khác 2–3), tốc độ bình thường (không chậm, không “cinematic slow”). Áp dụng mọi thể loại (áo, poster, giấy gói). Đặc biệt áo dễ bị slow-motion nếu chỉ đi chậm / đứng vuốt một lần — phải đa dạng hành động + máy luôn chuyển động.
- **Nhân vật luôn là người Mỹ (USA).** User luôn gửi người mẫu USA nên dùng đúng người mẫu trong mockup. Khi user không gửi người, hoặc bot phải tự tạo nhân vật (người phụ, bàn tay POV, người nhận quà...) thì mặc định là người Mỹ, tuyệt đối không phải người châu Á. Ghi "American" và mô tả ngoại hình người Mỹ trong prompt.
- **Không ảo, không lỗi logic:** cảnh phải như đời thật, đồ vật đúng tỉ lệ và đúng công năng (dây dắt chó, chìa khóa, cách cầm nắm), động vật thật đúng giống, không biến dạng.
- Khung dọc 9:16, xuất 1080×1920. **Thời lượng mặc định 15s; riêng poster luôn 18s, lịch theo số tháng user gửi**, chỉ đổi khi user dặn khác. Làm theo video mẫu (mục 10) thì theo nhịp cắt của video mẫu, ngoại lệ luật 3s mỗi cảnh.
- Không có khung hình đứng yên, chuyển động liên tục ngay từ khung đầu.
- Mọi chỗ chuyển cảnh là hard cut, không hòa hình, không chồng hình.
- **Cảnh POV không được có 3 hoặc 4 cánh tay / bàn tay** (vô lý với góc nhìn thứ nhất). Khi viết prompt chỉ ghi kiểu **"POV một người đang..."** / tiếng Anh **"POV of a person ...ing"**. **Không nhắc số tay** trong prompt: không viết "two hands", "one hand", "exactly two hands", "both hands", "2 tay", "1 tay" hay bất kỳ cách đếm tay nào. Nhắc số tay dễ làm AI sinh thêm cánh tay thứ 3 và 4.

**Câu khóa dán vào mọi prompt (tiếng Anh):**
```
Vertical 9:16, realistic handheld phone video, real natural daylight, neutral white balance, true natural colors exactly as a phone camera records them, no color grading, no saturation boost, no filter, no warm/yellow/orange tint, no cinematic look, no background blur, no bokeh, deep depth of field, sharp background, no slow motion, normal real-time speed only, no on-screen text, no dialogue. Continuous motion from the very first frame, the person and camera are always moving, no still frames, no freeze frame, no static image hold. Every shot packs several distinct small actions at normal pace so the clip never looks slow-motion, but the person never moves fast or forcefully, so the print never warps.
```
Mỗi chỗ chuyển cảnh ghi: `Instant hard cut on a single frame, no dissolve, no crossfade, no fade, no overlap, no morphing between shots.`

---

## 4. Luật kỹ thuật khi tạo video

- **Tạo 1 lần duy nhất cho cả video**, đưa đủ ảnh tham chiếu và prompt, các hard cut ghi ngay trong prompt. Không tạo từng đoạn rồi ghép, không dán hình in từng khung.
  - **Ngoại lệ:** cảnh trải phẳng giấy gói quà được tạo riêng rồi ghép (mục 7.3); áo 2 mặt và poster tạo nhiều source rồi ghép (mục 5.8, 6).
- Ảnh chỉ đưa vào `reference_image_paths`, gọi trong prompt là `<IMAGE_0>`, `<IMAGE_1>`... theo đúng thứ tự. **Không dùng ảnh làm khung đầu hay khung cuối, không ghim keyframe** (`image_path`, `last_frame_path`), vì gây đứng hình 0,5–1s.
- Nếu user dùng mã ảnh (ví dụ `@496bc922...`) trong prompt thì thay bằng `<IMAGE_n>` tương ứng, không đổi gì khác.
- Báo lỗi "Aborted" thì gọi lại y nguyên. Bị chặn bởi bộ lọc an toàn thì rút gọn prompt 1 lần rồi thử lại.
- Không ghi tên người thật hoặc người nổi tiếng. Tả bằng chi tiết nhìn thấy, hoặc ghi "exactly as in <IMAGE_n>".
- **Giấy phép:** user đã có giấy phép cho mọi mẫu có hình ảnh, tên người thật, logo đội hay thương hiệu. Bot làm luôn, không hỏi lại, không ghi chú license. Cách viết prompt vẫn như dòng trên (tả chi tiết nhìn thấy hoặc "exactly as <IMAGE_n>").
- **Nhân vật người nhận quà là con trai:** phải là thanh niên trên 20 tuổi mặc đồ bóng bầu dục, không dùng trẻ em. Prompt: "adult young man, early 20s, wearing football uniform, not a child".
- Chữ in phải chép đúng nguyên văn, giữ cả lỗi chính tả của design (ví dụ "dinasour"). Chữ dễ sai thì đánh vần (B-E-A-S-T-I-E).
- Khóa số lượng chi tiết, ví dụ "exactly 3 signatures only", "exactly one bow". **Không khóa số tay** (xem mục 3).
- **Độ phân giải tạo video: luôn chọn 720p**, không để mặc định 480p (mặc định dễ làm giấy gói bị nhòe).
- **Upscale:** `ffmpeg -i in.mp4 -vf scale=1080:1920:flags=lanczos -c:v libx264 -crf 16 out.mp4`

**Cách viết prompt:** mọi cảnh viết như quay phim chuyên nghiệp, ghi rõ:
- Cỡ cảnh: toàn, trung, cận, đặc tả.
- Góc máy: ngang tầm mắt, từ trên xuống, góc 3/4, góc thấp.
- Chuyển động máy: lia trái sang phải, đẩy vào, lùi ra theo vòng cung, tilt.
- Từng động tác cụ thể: gấp cạnh nào vào đâu, thao tác gì xảy ra. Cảnh POV viết theo mục 3.
- Không viết chung chung kiểu "fold the paper over the box" hay "camera pans around it".
- Mỗi cảnh có nhiều hành động nối nhau để video không bị chậm.

**Cấu trúc prompt nên dùng:** Mục tiêu video → Vai trò từng ảnh tham chiếu → Khóa nhân vật/sản phẩm → Timeline từng cảnh có mốc giây → Câu khóa nhất quán ở cuối.

---

## 5. Quy trình ÁO (thun, hoodie, sweat)

### 5.1. Đầu vào
- Dùng ảnh mockup user gửi làm tham chiếu người mẫu và áo. **Không tự tìm người mẫu, không tự tạo người mẫu khác.**
- Áo 2 mặt: cần ảnh mặt trước và mặt sau. Nếu user chỉ gửi mockup mặt trước kèm design mặt sau, tạo thêm ảnh mặt sau bằng AI ảnh với prompt: "Góc phía sau lưng nhân vật, trên áo có họa tiết như ảnh. Ảnh chụp bằng iPhone, ánh sáng tự nhiên, cân bằng trắng trung tính, không xóa phông, không chỉnh màu, không ám vàng/cam."
- File design 2 mặt gộp 1 ảnh: cắt mặt trước `crop=iw/2:ih:0:0`, mặt sau `crop=iw/2:ih:iw/2:0`. Thêm ảnh cắt riêng phần in làm tham chiếu thì cảnh cận nét hơn.
- **Bắt buộc làm ảnh áo mới tinh trước khi tạo video:** dùng AI ảnh chỉnh lại mockup user gửi để áo mới tinh, vải phẳng, không nhăn, không bạc màu, không đốm trắng, không sần sùi, giữ nguyên người mẫu, bối cảnh và design. Dùng ảnh đã làm mới này làm tham chiếu.
- **Ảnh ngang ghép nhiều khung** (áp dụng mọi sản phẩm): cắt riêng từng khung rồi làm nét `ffmpeg -i crop.png -vf scale=iw*2:ih*2:flags=lanczos,unsharp=5:5:1.0 sharp.png` trước khi đưa vào tạo video.
- Kiểm ảnh đầu vào: nếu ảnh tự tạo bị ám vàng/cam, mờ nền hoặc trông như AI thì làm lại trước khi tạo video.
- **Mockup bị lật gương (ảnh selfie):** chữ/logo đọc ngược hoặc nằm sai bên ngực → lật ngang ảnh cho chữ đọc đúng và logo đúng vị trí như các mockup còn lại rồi mới dùng.
- **Mockup có chữ sai chính tả do AI tạo** (ví dụ "Art Hiay" thay vì "Air Play"): sửa lại dòng chữ bằng chữ đúng lấy từ mockup khác cùng design (hoặc file design), đưa thêm ảnh cận dòng chữ đúng làm tham chiếu, và đánh vần từng chữ cái trong prompt.

### 5.2. Số cảnh và mặt áo
- **Áo: tối thiểu 5 cảnh, mỗi cảnh tối đa 3s** (mục 3), nối bằng hard cut. Việc xoay người xảy ra ở điểm cắt, không quay cảnh xoay liên tục.
- **In 2 mặt:** cảnh áo xuất hiện đầu tiên luôn là **MẶT SAU**, sau đó xen kẽ trước/sau (sau, trước, sau, trước). Nếu user yêu cầu cảnh mở đầu khác (unbox, lấy áo từ túi, áo trải phẳng...), cảnh ngay sau cảnh mở đầu đó vẫn là mặt sau, rồi mới tới mặt trước. Không hoán đổi mặt trước và mặt sau. Mỗi source chỉ dùng ảnh tham chiếu đúng hướng; prompt ghi rõ từng cảnh người mẫu đang quay mặt (design mặt trước) hay quay lưng (design mặt sau).
- **In 1 mặt trước:** mọi cảnh hướng mặt trước hoặc chếch nhẹ. Ghi "only front or slight front angles, never show the back".
- **In 1 mặt sau:** mọi cảnh quay lưng hoặc sau chếch nhẹ. Ghi "the front of the shirt is plain, no print".
- **Hoodie:** "hood down behind the neck, never on the head". **Không có dây rút / drawstring** — mockup user không có dây thì video cũng không được có dây; không tự thêm. Prompt: "no drawstrings, no hoodie cords, plain hood opening". Không để dây (nếu lỡ sinh) che graphic.
- **Sweat:** "crewneck fleece sweatshirt, long sleeves, no hood, not a knitted sweater".
- **Sơ vin** (nếu yêu cầu): giữ sơ vin suốt video.

### 5.3. Khóa sản phẩm
- Giữ đúng graphic, chữ, màu, bố cục, vị trí in từng mặt. Không vẽ lại, không lật gương, không thêm hình in, không đổi kích thước.
- Áo luôn mới: vải phẳng, không nhăn, màu không bạc, hình in sắc nét.
- Tay, tóc, dây đeo, đồ vật không che graphic. Áo không bị vén.
- Giữ đúng mặt, tóc, màu da, vóc dáng người mẫu như mockup.
- **Logo ngực nhỏ ở mặt trước:** giữ đúng kích thước và vị trí như mockup, không phóng to; prompt: "small chest logo, same size and position as reference, do not enlarge". Áo 2 mặt có logo ngực nhỏ: cắt riêng khung cận logo, làm nét, đưa làm ảnh tham chiếu riêng cho mặt trước; prompt khóa "front chest logo exactly as <IMAGE_n>, small, left chest, no redraw, never use the back graphic on the front". Ghép source thì chỉ chọn source có logo trước đúng.

### 5.4. Hành động và nhiều người
- Hành động đơn giản, **tốc độ bình thường (không slow-motion)**: bước đi, lướt tay lan can, tựa tường, vuốt thân áo, chỉnh tay áo, kéo gấu áo, xoay nhẹ người, nhìn/gật nhẹ vào camera.
- **Mỗi cảnh áo (tối đa 3s) ghi rõ 4–5 hành động nhỏ tự nhiên, cụ thể**, nhân vật di chuyển và tương tác với đồ vật, người xung quanh (ví dụ: bước tới quầy, cầm muôi khuấy nồi, nghiêng đầu ngửi, quay sang cười với bà, đặt muôi xuống). Cấm ghi chung chung kiểu "đang nấu ăn", "đi lại tự nhiên". Máy cũng lia/đẩy/lùi trong cùng shot. Không để cả shot chỉ một động tác chậm — đó là nguyên nhân chính video áo bị slow-motion.
- **Ưu tiên kết hợp trung cảnh và cận cảnh, camera hạn chế rung mạnh để thấy rõ hình in trên áo.** Nhưng nhân vật không được đứng yên như robot để mỗi camera di chuyển, cũng không được thành kiểu trình chiếu slide: cảnh nào người cũng phải cử động. Cận cảnh ở đây là khung vừa trọn hình in, khác với cảnh đặc tả/zoom vào chi tiết design ở mục 5.5.
- Biểu cảm tiết chế. Vibe nghiêm trang (tưởng niệm, nhà thờ) thì không cười.
- Tránh: thao tác phức tạp, giơ tay cao che ngực áo, vật to che áo. Không tự thêm tuyết, quà, đạo cụ. Có tuyết thì áo vẫn khô.
- Có bạn đi cùng: nhân vật chính đứng giữa, người phụ lệch sang bên, không mặc áo giống, không che áo.
- Cặp đôi 2 áo khác nhau: khóa riêng từng người với đúng áo, không đổi áo, không làm 2 design giống nhau.

### 5.5. Áo có chữ nhỏ
> **Mặc định KHÔNG làm cảnh đặc tả/zoom cận design.** Từng có hoodie bị loại vì đoạn zoom mặt trước vỡ chữ và quá dài. **Chỉ áp dụng cách dưới đây khi user gửi kèm ảnh design đã crop rõ nét, hoặc khi brief của user yêu cầu rõ cảnh zoom cận.** Không tự crop để làm cảnh zoom (khác với việc cắt riêng logo ngực làm ảnh tham chiếu ở mục 5.3).
- Đưa 4 ảnh vào 1 lần tạo: mockup mặt trước, mockup mặt sau, ảnh cận chữ nhỏ rõ nét (dùng nguyên ảnh user gửi, không crop riêng khối chữ), ảnh design.
- Bố cục 5 cảnh (áo 2 mặt mở bằng mặt sau): (1) mặt sau đi tới, (2) mặt trước đi tới, (3) mặt sau máy đẩy cận, (4) đặc tả chữ mặt trước 3s, (5) trung cảnh góc 3/4 mặt sau có lia ngang. Áo 1 mặt thì chỉ dùng cảnh đúng mặt in.
- Prompt cảnh đặc tả: "Extreme close-up, camera square to his chest, the text block filling almost the whole frame exactly like <IMAGE_2>. He stands almost still, only breathing gently, shirt flat with no wrinkles over the text. The camera tilts down steadily from the first line to the last line over 3 seconds. Every word sharp and legible, no motion blur, text exactly as <IMAGE_1>, no redraw."
- Lỗi cần tránh: hình trong khối chữ bị nhân đôi, chồng hình ở chỗ chuyển cảnh.

### 5.6. Các kiểu mở đầu đặc biệt (khi user yêu cầu)
- **Nhận hàng, mở túi:** áo ba lỗ trơn mở cửa nhận túi, lấy áo ra, giơ áo trước camera (cầm vai áo; nếu brief yêu cầu khoe mặt sau thì xoay áo khoe lưng in rồi mới hard cut sang cảnh đã mặc). Trong cảnh unbox cũng phải nhiều hành động nối nhau, tốc độ bình thường.
- **Áo trải phẳng:** áo trải trên giường/sàn, máy lia ngang đều qua từng mặt áo; nếu brief yêu cầu thì POV một người đang vuốt nhẹ áo. Sau đó hard cut sang người mặc.
- **Trải phẳng POV cả video** (user yêu cầu "dạng trải phẳng áo góc nhìn thứ nhất"): mockup thường có 2 áo nằm cạnh nhau, 1 áo ngửa (mặt trước) và 1 áo úp (mặt sau). Mọi cảnh quay từ trên xuống hoặc góc 3/4, POV tay người Mỹ vuốt vai áo, kéo thẳng tay áo, chỉnh mũ, ép phẳng gấu (4–5 hành động mỗi cảnh); vẫn mở bằng mặt sau rồi xen kẽ; tay không che hình in; 2 áo giữ nguyên vị trí, không thêm bớt đồ vật.
- **POV chỉ chữ trên áo:** POV một người đang nhìn xuống mặt áo, ngón trỏ chỉ sát bên từng dòng chữ, không che chữ.
- **Bắt chước động tác ăn mừng:** chỉ tả động tác, tay thấp bên hông, không che ngực áo.

### 5.7. Prompt mẫu áo 2 mặt (thay phần trong [ ])
```
[Câu khóa chung mục 3], 15 seconds.

REFERENCE LOCK: <IMAGE_0> is the model wearing the [t-shirt / hoodie / crewneck sweatshirt], FRONT view. <IMAGE_1> is the same model and shirt, BACK view. Keep the face, hair, skin tone, body shape and outfit exactly as in the images. FRONT print: exactly as <IMAGE_0>, [vị trí, kích thước]. BACK print: exactly as <IMAGE_1>, [vị trí, kích thước]. Text exactly "[CHỮ NGUYÊN VĂN]". Never redraw, never mirror, never add prints, never swap front and back. The shirt is brand new, flat, unwrinkled, deep unfaded color, crisp print. Hands, hair and straps never cover the graphic. [Hoodie: hood down behind the neck.]

CAMERA: mix of medium shots and close-ups that keep the whole print in frame, stable camera with only faint handheld movement, no strong shake, print always clearly visible. The person keeps moving naturally in every shot, never standing still like a robot while only the camera moves, never like a photo slideshow.

SHOT 1 (0–3s, back): Medium shot from behind at eye level, the camera follows him walking at a normal pace through [bối cảnh]: he steps forward, trails a hand along [vật có sẵn], glances at [đồ vật], tugs the hem down, steps again; the back print fully visible.
Instant hard cut on a single frame, no dissolve, no crossfade, no fade.
SHOT 2 (3–6s, front): Medium shot, slight front 3/4 angle, he turns toward the camera, pulls the hem down, smooths both sides of the shirt, adjusts one sleeve, takes a step; the camera pushes in steadily.
Instant hard cut on a single frame, no dissolve, no crossfade, no fade.
SHOT 3 (6–9s, back): Medium-close shot from behind, the whole back graphic in frame, undistorted: he walks away, reaches for [đồ vật], looks to the side, adjusts the shirt at the shoulder, steps on; the camera tilts down steadily.
Instant hard cut on a single frame, no dissolve, no crossfade, no fade.
SHOT 4 (9–12s, front): Medium shot at eye level, he adjusts one sleeve, smooths the shirt, looks into the camera with a slight nod, turns half a step, walks toward the camera; the camera trucks slightly left.
Instant hard cut on a single frame, no dissolve, no crossfade, no fade.
SHOT 5 (12–15s, back): Medium shot from behind and slightly to the side, he walks along [bối cảnh], touches [vật có sẵn], pulls the hem, looks around, keeps walking; the camera follows at a steady distance.
```
Áo 1 mặt trước: mọi cảnh hướng trước, thêm "only front or slight front angles, never show the back". Áo 1 mặt sau: mọi cảnh hướng sau, thêm "the front is plain".

### 5.8. Áo 2 mặt tạo nhiều source rồi ghép
- Nếu tạo nhiều source rồi ghép, **cắt bỏ 1–2 giây đầu của mỗi source** rồi mới ghép, để nhân vật không bị khựng và bối cảnh không lặp lại hành động.
- Tổng sau khi ghép đúng 15s. Ghép bằng hard cut, đưa các đoạn về cùng 1080×1920 và cùng fps.
- **Áo 1 mặt:** ưu tiên tạo 1 lần duy nhất 15s, không tách source rồi ghép.
- Ví dụ cắt 1,5s đầu: `ffmpeg -ss 1.5 -i src1.mp4 -c:v libx264 -crf 16 -an s1.mp4`, rồi nối như lệnh ghép ở mục 7.3.

---

## 6. Quy trình POSTER (khung tranh)
- **Poster luôn dài 18s** (trừ khi user dặn khác), đúng 6 cảnh, mỗi cảnh 3s, hard cut. Công cụ tạo tối đa 15s mỗi clip nên tạo 2 source rồi ghép (xem bên dưới).
- Mẫu đã làm tốt:
  - **Nhấc tranh, treo tường:** POV một người đang nhấc tranh, nghiêng qua lại để mặt kính phản chiếu ánh sáng. Đặc tả chữ nhỏ, lia đều từng dòng, tối đa 3s. Treo tranh lên tường, máy lùi đều thấy toàn bộ tranh.
  - **Đặt vào khung, đặt kính:** POV một người đang cầm tờ poster phẳng (không cuộn), nghiêng qua lại, đặt vừa khít vào khung gỗ, rồi đặt tấm kính vừa khít lên trên.
  - **Tặng quà:** POV một người đang nhấc tranh nghiêng nhẹ, rồi trao cho người nhận.
  - **Gắn kính:** POV một người đang đặt tờ poster phẳng vừa khít khung gỗ trống trên bàn (góc từ trên xuống), đặt tấm kính lên trên, rồi cầm khung đặt lên kệ, máy di chuyển nhiều góc (lia ngang, góc 3/4, đẩy vào).
  - **Unbox:** nhận hàng từ shipper, mở ống poster, rút cuộn poster ra từ trong ống đựng, mở cuộn giấy ra (chỉ ở cảnh này poster được cuộn), đặt phẳng vào khung gỗ, đặt khung lên kệ.
  - **Unbox, kết treo tường:** bưu tá trao ống cuộn → mở ống trải poster → lồng khung → treo tường → cảnh cuối camera di chuyển đổi vài góc nhìn poster.
  - **Treo tường:** user gửi ảnh tường trống + ảnh tranh đã treo; POV nhấc khung nghiêng cho kính bắt sáng, treo đúng vị trí, máy lùi thấy trọn tranh và đồ decor.
- **Có mockup sẵn (ảnh khung trống + ảnh khung có poster): cảnh đầu luôn là POV một người đang lồng poster phẳng vào khung trống rồi đặt tấm kính vừa khít lên trên.** Dùng cả 2 ảnh làm tham chiếu, ảnh khung có poster là ảnh cuối cùng. Các cảnh sau (nhấc khung, cảnh kết) tính từ đó. Prompt mẫu cảnh lồng khung:
```
POV một người cầm nguyên tờ poster phẳng (không cuộn) trong ảnh tham chiếu cuối cùng tới nghiêng qua nghiêng lại, sau đó đặt vừa khớp vào khung gỗ, sau đó lấy tấm kính đặt vừa khít lên tiếp vào khung gỗ.
```
- **Không có mockup khung trống:** user gửi design gốc để tạo mockup thì làm theo mục 6.1 rồi mở bằng cảnh lồng khung như trên. Còn lại cảnh đầu tự sáng tạo theo concept trong `CONCEPT.md`, miễn là kích thước poster đồng nhất và không bị biến thành hình vuông.
- Đầu vào hay gặp: ảnh khung trống trên bàn/tường + ảnh cùng bối cảnh đã có poster trong khung. Dùng cả 2 làm tham chiếu, đồ vật trên bàn giữ đúng vị trí.
- Luật riêng: kích thước tranh không đổi suốt video; khóa đúng chữ và hình, chép nguyên văn chữ; giữ nguyên đồ vật trên bàn như ảnh user gửi; không ghi tên người thật (tả "exactly as <IMAGE_n>").
- **Không để dính chữ, số lạ ở góc trên bên phải** (nhất là các cảnh cuối, cảnh camera đổi góc): khóa prompt ở mọi cảnh "poster exactly as reference, no extra text or numbers, top-right corner clean".
- Unbox poster bắt buộc có cảnh rút cuộn poster ra từ trong ống đựng.
- **Poster vừa khít khung:** khi đặt tờ poster vào, mép poster khớp đúng lòng khung gỗ như ảnh mockup, không lệch, không thừa thiếu mép, và giữ đúng như vậy ở mọi cảnh sau.
- **Giữ đúng tỉ lệ và hướng:** poster ngang luôn là hình chữ nhật ngang, poster dọc luôn là hình chữ nhật dọc, đúng tỉ lệ khung như mockup, không bao giờ biến thành hình vuông. Ghi vào prompt: "the framed poster is always a [landscape / portrait] rectangle exactly as <IMAGE_n>, same aspect ratio in every shot, never square" (poster ngang ghi landscape, poster dọc ghi portrait).
- **Ghép 2 source (bắt buộc với poster 18s):** cắt bỏ 1–2s đầu mỗi source, hard cut, cùng 1080×1920 và fps, tổng đúng 18s, màu các đoạn khớp nhau.
- **Cách làm poster 18s:** làm 2 source, mỗi source 11s có 3 cảnh (cảnh đầu viết 5s). Cắt 2s đầu mỗi source để được 6 cảnh x 3s = đúng 18s, hard cut. Source A: lồng poster vào khung (có đặt kính) → khung có poster → cận poster. Source B: nhấc khung → mang đi → cảnh kết (kệ phòng ngủ, tựa sofa, treo tường… theo brief).
- **Nhiều cặp mockup một lúc (khung trống + khung có poster):** Leader ghép cặp theo đúng bối cảnh (cùng mặt bàn/sàn, cùng đồ vật, cùng vị trí), kiểm tra bằng ảnh ghép cạnh nhau, rồi để mỗi cặp vào một thư mục riêng tên `mockup_empty.png` + `mockup_poster.png`. Creator chỉ dùng cặp trong đúng thư mục được giao, không lấy ảnh thư mục khác.
- **Chữ ký nhỏ và quote phải đọc được:** cắt riêng ảnh cận chữ ký / dòng quote (phóng lanczos x2 + unsharp) làm tham chiếu; ở cảnh rộng AI hay vẽ lại chữ ký gần giống chứ không khớp nét, nên luôn có ít nhất 1 cảnh cận chữ ký rõ nét. Ánh phản chiếu trên kính không được che chữ hay chữ ký; cảnh quay sát không được cắt mất mép quote.

### 6.1. Tạo ảnh mockup poster từ design gốc
**Luồng làm việc (đúng thứ tự, không làm tắt)**
1. User gửi design poster gốc.
2. Bot tạo ảnh khung có poster, **mỗi bối cảnh 4 ảnh**, gửi hết cho user rồi **dừng lại chờ user chọn**. Không tự chọn thay, chưa làm khung trống, chưa làm video.
3. User gửi lại 1 ảnh ưng ý.
4. Bot tạo ảnh khung trống từ **đúng ảnh user đã chọn**.
5. Bot làm video từ cặp ảnh đó.

**Yêu cầu chung**
- Đầu vào chỉ cần ảnh design poster gốc, không cần ảnh nhân vật.
- Poster mặc định **nhỏ, cầm vừa tay, 12x8 inch** (poster dọc là 8x12 inch), trừ khi user dặn kích thước khác.
- Poster phải **hiện trọn vẹn 100%** trong khung: giữ nguyên ảnh poster đúng tỉ lệ gốc, không crop, không kéo giãn, không cắt mép, khung và đồ decor không che chữ, chữ ký hay hình.
- Ảnh xuất **khung dọc 9:16 (1080×1920)** dù poster dọc hay ngang. **9:16 là tỉ lệ của ảnh, không phải của poster**, không ép poster thành 9:16.
- **Cận cảnh góc 90 độ, từ trên nhìn thẳng xuống.** Khung gỗ mỏng màu đen nằm ngửa trên mặt phẳng, không treo.
- Bối cảnh hiện đại, tông xám đậm (ga giường, sofa vải...), nền sạch, decor 2–3 món.
- **Decor phải hợp chủ đề poster.** Xem design trước (nhân vật, môn thể thao, phim, nhạc, câu quote, không khí) rồi mới chọn đồ vật, không dùng một bộ decor cho mọi poster. Ví dụ:
  - Bóng bầu dục: quả bóng bầu dục, găng tay, còi huấn luyện viên.
  - Ca sĩ, ban nhạc: băng cassette, tai nghe, miếng gảy đàn.
  - Phim, diễn viên: bảng clapper, kính mát, bắp rang.
  - Cao bồi, miền Tây: mũ cao bồi, dây thừng, tách cà phê thiếc.
  - Quote, phong cảnh, chủ đề nhẹ nhàng: nến thơm không thắp, tách trà, kính mắt.
- Decor không có chữ, logo lạ hay hình người, để không lẫn với poster.
- Ảnh như chụp điện thoại, ánh sáng ban ngày tự nhiên, cân bằng trắng trung tính, không ám vàng, không xóa phông.
- Số bối cảnh theo user, không dặn thì làm 2 bối cảnh. 4 ảnh trong một bối cảnh giữ cùng bộ decor, chỉ đổi vị trí.
- User yêu cầu ảnh thì giao **dạng file chất lượng cao** (gói zip) để user tải, không chỉ ảnh xem trước.

**Bước 1. Ảnh khung có poster** (tham chiếu: design gốc, aspect ratio 9:16). Poster ngang chọn landscape và 12x8, poster dọc chọn portrait và 8x12:
```
Top-down 90 degree close-up, realistic phone photo. The exact provided poster artwork, unchanged, sits in a thin black wooden frame lying face up on [a dark gray bedsheet in a modern bedroom / a dark gray fabric sofa in a modern living room]. The poster is a small [landscape 12x8 inch / portrait 8x12 inch] rectangle, exact same aspect ratio as the original artwork, fully visible, fits the frame opening edge to edge, not cropped, not stretched, never square. Decor that matches the poster theme: [2-3 món decor hợp chủ đề poster], [vị trí từng món, ví dụ: football left, gloves right, whistle above], no text or logos on the decor, nothing covers the poster. Clean background, minimal details. Real natural daylight, neutral white balance, no color grading, no yellow or orange tint, no background blur. No text changes, no extra text, no watermark. Output image is vertical 9:16.
```
Để ra ảnh khác nhau, đổi phần vị trí decor: "clustered near the bottom", "one item on each side", "arranged neatly around the frame".

**Bước 2. Ảnh khung trống** cho cảnh lồng khung, chỉ làm sau khi user đã chọn (tham chiếu: đúng ảnh user đã chọn):
```
Xóa hoàn toàn bức ảnh bên trong khung, giữ nguyên khung gỗ mỏng màu đen, không có kính, không có ảnh bên trong (khung trống hoàn toàn). Giữ nguyên kích thước, tỉ lệ, vị trí khung và toàn bộ bối cảnh xung quanh: [ga trải giường xám đậm / sofa vải xám đậm], [các món decor trong ảnh], góc 90 độ, ánh sáng và bố cục y hệt ảnh gốc. Ảnh chân thật như chụp bằng điện thoại.
```

**Bước 3. Soát:** soát ảnh có poster trước khi gửi user chọn, soát khung trống trước khi làm video. Poster đúng hướng, đúng tỉ lệ design gốc, vừa khít khung; chữ và chữ ký giống design; decor hợp chủ đề và không che poster; khung trống không còn sót họa tiết, không có kính; hai ảnh trùng vị trí khung và decor; không watermark. Sai ảnh nào tạo lại ảnh đó. Đạt thì lưu thành cặp `mockup_empty.png` + `mockup_poster.png`.

**Dùng cho video:** tham chiếu gồm design gốc, ảnh khung trống và ảnh khung có poster (để cuối cùng). Vẫn làm 18s, 6 cảnh theo mục 6. Cảnh kết (tựa sofa, treo tường, đặt lên kệ...) bot tự tạo, không cần mockup riêng, miễn kích thước, tỉ lệ poster và khung không đổi.

---

## 7. Quy trình GIẤY GÓI QUÀ

### 7.1. Ba ảnh tham chiếu (bắt buộc)
> Nếu crop design hoặc ảnh hộp, làm nét trước khi dùng: `ffmpeg -i crop.png -vf scale=iw*2:ih*2:flags=lanczos,unsharp=5:5:1.0 sharp.png`. Soát ảnh B và C phải nét, không nhòe, trước khi tạo video.
1. **Ảnh A, design gốc:** file design user gửi, giữ nguyên.
   - **Nếu user gửi thêm ảnh design đã crop zoom:** ảnh crop chỉ dùng làm tham chiếu cho các đoạn cận/zoom (ví dụ cận nơ, cận mặt hộp) cho rõ nét. Ảnh B và cảnh trải phẳng, gấp giấy, cảnh toàn luôn dùng design đầy đủ, nếu không họa tiết sẽ bị to lên.
2. **Ảnh B, tờ giấy trải phẳng:** dán nguyên pixel design bằng script `flat-sheet.py` (mục 13), không cho AI vẽ lại. Có thể thêm phối cảnh nhẹ, bóng mờ ở mép, chỉnh sáng khớp mặt bàn. Màu nền bàn: gỗ `150,108,72`, sáng `236,234,230`.
   - **Tờ giấy trải phẳng là hình vuông 50 x 50 cm**, ảnh B dựng đúng tỉ lệ vuông. Prompt ghi: "the flat wrapping paper sheet is a square exactly 50 x 50 cm, about the width of two forearms, same size in every flat shot".
3. **Ảnh C, hộp quà đã gói xong, nơ thắt sẵn:** dùng ảnh user gửi nếu có. Không có thì tạo bằng AI ảnh, dùng ảnh B làm tham chiếu, soát từng nhân vật đúng kích thước như trên giấy.

Không đưa ảnh bối cảnh có giấy gói khác, AI sẽ chép giấy đó vào video. Bối cảnh chỉ tả bằng chữ.

**Giấy chỉ in 1 mặt:** giấy gói quà chỉ in design ở một mặt (mặt ngoài), mặt còn lại (mặt trong) là giấy trắng trơn. Cảnh nào thấy mặt trong của giấy (trải giấy, đặt hộp, gấp mép, cuộn giấy) thì mặt đó phải **trắng trơn, không có họa tiết**; mặt in design chỉ xuất hiện ở mặt ngoài. **Nếu mockup đã có sẵn cảnh gói hộp** (1 mặt trắng trơn ngửa lên dưới hộp carton và gấp 1 mép lên hộp) thì **bám theo đúng cảnh đó** làm tham chiếu, giữ đúng màu nơ và bối cảnh của mockup. Prompt khóa: "The inner side of the wrapping paper is plain solid white with no pattern and no print whenever it is visible (unfolding, placing the box, folding an edge, rolling); only the outer side carries the design exactly as <IMAGE_0>. If the mockup already shows the boxing scene, follow that reference scene exactly, same bow color and same setting as the mockup."

### 7.2. Tối thiểu 6 cảnh, bắt buộc có 3 cảnh sau
| Cảnh bắt buộc | Nội dung | Ảnh dùng |
|---|---|---|
| **Trải phẳng và vuốt nhẹ** | POV một người đang vuốt nhẹ mép và góc tờ giấy đã trải phẳng trên bàn, không quét qua mặt nhân vật. Máy lia ngang chậm, khoảng cách trung, thấy 2–3 cụm họa tiết. | B |
| **Gấp giấy vào hộp carton** | POV một người đang gấp mép trái và phải của giấy (hộp carton trơn đã đặt sẵn trên mặt trong trắng của tờ giấy) lên giữa nắp hộp, rồi miết mối nối. Chỉ cầm mép giấy. | B |
| **Vuốt nhẹ nơ** | Cận nơ đã thắt sẵn: POV một người đang vuốt nhẹ một vòng nơ cho phồng đều. **Không siết, không kéo mạnh, không thắt nơ.** | C |

Các cảnh còn lại (tối thiểu 3) dùng ảnh C: lia góc 3/4 quanh hộp, POV một người đang nhấc hộp xoay một phần tư vòng, lia ngang qua mặt trước hộp, trao hộp, cảnh kết đặt hộp cạnh gốc cây thông Giáng sinh (mặc định, trừ khi user dặn khác).

**Thời gian gợi ý 15s:** trải phẳng 0–2,5s, gấp giấy 2,5–5s, vuốt nơ 5–7,5s, 3 cảnh hộp từ 7,5–15s (mỗi cảnh khoảng 2,5s).

Không có cảnh cuộn giấy riêng. Không bao giờ quay cảnh thắt nơ.

### 7.3. Tách riêng cảnh trải phẳng rồi ghép (khuyến nghị)
Cảnh trải phẳng hay sai nhất (sai màu, vẽ lại họa tiết, đầu người lơ lửng, mặt trong có họa tiết), nên được tách riêng:
1. **Tạo cảnh trải phẳng riêng** (khoảng 3s, 9:16), chỉ đưa ảnh A và ảnh B, prompt chỉ có 1 cảnh trải phẳng và vuốt mép (mẫu ở 7.5). Chỉ xem nhanh 1 lần (không xem đi xem lại, tốn hạn mức) để đối chiếu design: đúng màu nền, đúng kích thước họa tiết, không nhân vật lạ. Sai rõ thì tạo lại cảnh này (tối đa 3 lần, đây là phần rẻ).
2. **Tạo phần còn lại 1 lần duy nhất** (khoảng 12s, từ cảnh gấp giấy tới cảnh kết), đưa đủ ảnh A, B, C. Các hard cut ghi trong prompt.
3. **Ghép bằng hard cut**, đưa 2 đoạn về cùng kích thước và fps rồi nối:
```
ffmpeg -i flat.mp4 -i rest.mp4 -filter_complex "[0:v]scale=1080:1920:flags=lanczos,fps=24,setsar=1[a];[1:v]scale=1080:1920:flags=lanczos,fps=24,setsar=1[b];[a][b]concat=n=2:v=1:a=0[v]" -map "[v]" -c:v libx264 -crf 16 -pix_fmt yuv420p final.mp4
```
4. Cắt bớt đầu/cuối mỗi đoạn nếu có khung đứng hình (kiểm bằng `freezedetect`), đảm bảo tổng 15s. Màu 2 đoạn phải khớp nhau, không chỉnh màu để khớp; nếu lệch rõ thì tạo lại đoạn lệch.

Nếu tạo nguyên 15s một lần mà cảnh trải phẳng đã đúng 100% thì không cần ghép.

### 7.4. Khóa design (dán vào prompt)
- "The wrapping paper in EVERY shot is ALWAYS this same paper from <IMAGE_0>, pattern exactly as <IMAGE_0> and <IMAGE_1>, no redraw."
- **Giữ đúng design là ưu tiên số 1.** Dùng ảnh design làm tham chiếu chính cho mọi cảnh có giấy, nhất là cảnh trải phẳng cận cảnh và cảnh gấp giấy lên hộp. Khi ảnh mockup và file design khác nhau, hai cảnh này phải dùng đúng file design user gửi (`flat.png` tạo từ `design.png`, làm nét, đối chiếu trước khi tạo video).
- Tả màu nền và từng họa tiết bằng chi tiết nhìn thấy, kể cả màu và vị trí bong bóng chữ. Thêm câu cấm màu sai, ví dụ "never orange bubbles". Liệt kê vật cấm để AI không thêm họa tiết lạ, ví dụ "no trucks, no cars".
- Ví dụ mô tả đủ chi tiết: nền cam đất, cầu thủ số 18 áo navy bật nhảy, chữ ICEMAN vòng cung màu kem, bánh gừng, tất Noel. Cấm tự thêm hoặc đổi họa tiết, cấm biến dạng chữ.
- Ghi mật độ và kích thước: "about four characters across the paper width, each about the width of a hand, offset brick rows".
- "Every character appears only as the full upper body exactly as in the pattern, never add extra floating heads or faces, never merge or morph motifs, never shrink the characters into tiny icons, never enlarge any motif, same motif size as <IMAGE_1> in every shot."
- "The paper is ALWAYS [màu nền] exactly as <IMAGE_0>, never another color, the inner side when visible is plain solid white with no pattern, no curled edges." Nhắc lại màu nền ngay trong cảnh gấp giấy.
- "exactly one bow", "the ribbon and bow stay on the box in every shot", "constant motion, never still". Không khóa số tay (xem mục 3).
- Cảnh gấp ghi "the box already sits on the sheet, plain white inner side facing up under the box, one edge folded up onto the box", nếu không AI gấp giấy thành dải không có hộp. Mặt trong lộ ra luôn phải trắng trơn, không họa tiết; mockup có sẵn cảnh gói hộp thì bám đúng cảnh đó.
- Các cảnh hộp quay trung cảnh, cách khoảng 1–2 m. Quay cận quá AI sẽ vẽ nhân vật to lên.

### 7.5. Prompt mẫu cảnh trải phẳng riêng (khoảng 3s)
```
[Câu khóa chung mục 3], 3 seconds, a single continuous shot.

<IMAGE_0> is the exact wrapping paper design. <IMAGE_1> is the same paper laid flat on the table. The paper is ALWAYS [màu nền] exactly as <IMAGE_0>, pattern exactly as <IMAGE_0> and <IMAGE_1>, no redraw, same motif size as <IMAGE_1>, never add floating heads, no curled edges. Pattern: [tả họa tiết].

Top-down POV of a person gently pressing and smoothing only the outer edges and corners of the paper outward over a [light wooden table]. The paper already lies flat and still, exactly as <IMAGE_1>. The motion never sweeps over the characters. The camera trucks steadily left to right at medium distance, showing about two to three motif groups clearly.
```

### 7.6. Prompt mẫu phần còn lại (khoảng 12s, hoặc cả 15s nếu không tách)
```
[Câu khóa chung mục 3], [12 / 15] seconds.

REFERENCE LOCK: <IMAGE_0> is the exact wrapping paper design, <IMAGE_1> is the same paper laid flat on the table, <IMAGE_2> is the finished gift box wrapped in this same paper with a [red satin] bow already tied. The wrapping paper in EVERY shot is ALWAYS this same [màu nền] paper, pattern exactly as <IMAGE_0> and <IMAGE_1>, no redraw. Pattern: [tả nhân vật], a [màu] speech bubble [vị trí] with the text exactly "[CHỮ NGUYÊN VĂN]"; [họa tiết phụ]. About [số] characters across the paper width, each about the width of a hand, offset brick rows. Every character appears only as the full upper body exactly as in the pattern, never add extra floating heads or faces, never merge or morph motifs, never shrink or enlarge any motif, the pattern stays fixed in place. The inner side of the paper, whenever visible, is plain solid white with no pattern. Exactly one bow.

[Nếu không tách: SHOT trải phẳng 0–2.5s như 7.5, rồi hard cut.]

SHOT A (fold, <IMAGE_1>): High-angle medium shot, POV of a person folding the left and right edges of the [màu nền] paper up to the middle of the box top, then pressing the seam flat. A plain brown cardboard box already sits on the center of the sheet, the plain white inner side facing up under the box (exactly as the mockup boxing scene if provided). Only the paper edges are held. The paper is ALWAYS [màu nền] exactly as <IMAGE_0>.
Instant hard cut on a single frame, no dissolve, no crossfade, no fade.
SHOT B (bow, <IMAGE_2>): Close-up from a front-left 3/4 angle at table height: POV of a person gently smoothing one bow loop on the finished box exactly as <IMAGE_2>, the bow already tied (never show tying), no pulling, no tightening; the camera steadily pushes in.
Instant hard cut on a single frame, no dissolve, no crossfade, no fade.
SHOT C (<IMAGE_2>): Medium shot, eye level, about 1.5 m away: POV of a person lifting the box and turning it a quarter turn to show the side, the camera arcs steadily to the right.
Instant hard cut on a single frame, no dissolve, no crossfade, no fade.
SHOT D (<IMAGE_2>): Medium shot from the right 3/4 angle, the camera trucks laterally right to left across the front of the box, pattern small and exact on every side.
Instant hard cut on a single frame, no dissolve, no crossfade, no fade.
SHOT E (<IMAGE_2>): Low-angle medium shot: POV of a person placing the box on the floor right next to the trunk of a decorated Christmas tree, then stepping back while the camera steadily pulls back, revealing the box beside the tree.
```

### 7.7. Biến thể user từng thích (chỉ đổi bối cảnh và chi tiết nhỏ)
- Buổi sáng tuyết ngoài cửa sổ: cốc bốc hơi, tuyết rơi ngoài kính, cảnh kết máy nâng lên.
- Không có ảnh hộp quà: tự chọn cảnh kết thật (bàn cạnh lò sưởi, dưới cây thông, ghế gỗ ở lối vào có đôi bốt cao bồi), thêm chi tiết nhỏ (thẻ giấy kraft, ruy băng khác).

---

## 8. Quy trình CỐC (mug)
- Cốc sứ trắng **11oz** cỡ thật, không quá to, **kích thước đồng nhất mọi cảnh**, đúng tỉ lệ với tay người cầm.
- **Cốc 2 mặt** (1 mặt bên phải quai, 1 mặt bên trái quai, đối diện nhau): prompt ghi rõ từng cảnh quai đang ở bên nào và thấy mặt design nào; không đảo, không trộn, không để 2 mặt giống nhau. Cắt riêng ảnh cận từng mặt làm tham chiếu.
- **Cốc 1 mặt:** mặt còn lại trắng trơn, ghi "the other side of the mug is plain white, no print".
- Design in phẳng theo thân cốc, không lật gương, không vẽ lại, không méo khi xoay cốc.
- **"Tự mockup bối cảnh mới":** tạo ảnh bối cảnh mới bằng AI ảnh với cốc giữ đúng design, rồi dùng ảnh đó làm tham chiếu; bối cảnh theo concept user nêu (quân đội, bếp, bàn tiệc Giáng sinh, bàn ngoài trời vibe bóng bầu dục...).
- Góc nhìn: user có thể yêu cầu kết hợp POV (góc nhìn thứ nhất) và góc nhìn thứ ba trong cùng video; nhân vật vẫn là người Mỹ.

---

## 9. Quy trình MÓC KHÓA acrylic
- Là **móc khóa**, không phải ornament treo cây thông. Vòng khóa bạc và chuỗi mắt xích **giống hệt ảnh gốc** (cùng số mắt, cùng hình dạng); cắt riêng ảnh cận vòng khóa + mắt xích làm tham chiếu.
- **Kích thước nhỏ khoảng 5–7cm**, đồng nhất mọi cảnh, đúng tỉ lệ với tay và chìa khóa.
- Khi cầm hoặc treo **không xoay 360 độ, không lật**, mặt design luôn hướng camera. Ghi "design side always faces the camera, never spins or flips".
- Design giữ 100% kể cả viền acrylic trong theo dáng hình; không lật gương.
- Hành động đời thường hợp lý (gắn vào chùm chìa khóa, cầm đưa lên, treo vào balo/túi), không lỗi logic. Nếu brief có động vật (ví dụ chó Chihuahua) thì là con vật thật, đúng giống, đúng tỉ lệ.

---

## 10. Làm video giống 100% video mẫu (user gửi video tham khảo)
- **Ngoại lệ luật 3s mỗi cảnh và số cảnh tối thiểu:** theo đúng nhịp cắt của video mẫu.
- Phân tích video mẫu trước: độ dài, thời điểm từng cắt cảnh, thời điểm beat drop, góc máy và hành động từng cảnh. Ghi ra bảng shot list (cảnh mẫu → cảnh mới → ảnh mockup dùng cho cảnh đó).
- **Mỗi cảnh dùng đúng ảnh mockup phù hợp** với hành động cảnh đó (ví dụ cảnh kéo khóa dùng mockup đang kéo khóa).
- **Điểm cắt cảnh trùng đúng điểm cắt / beat drop của video mẫu.**
- **Chữ trên màn hình chỉ thêm khi user yêu cầu**, và thêm ở bước dựng, không để công cụ tạo video sinh chữ: dựng lại đúng câu chữ, font gần nhất, cỡ, màu, viền, vị trí; emoji dùng font emoji màu (Noto); render bằng PIL rồi overlay.
- **Nhạc / âm thanh:** dùng lại đúng audio của video mẫu. Cần dài hơn thì nối thêm đoạn nhạc lặp đúng nhịp (cùng pha ô nhịp) bằng `concat`, không dùng `acrossfade` (từng cho ra sai độ dài); bỏ đoạn fade sẵn ở cuối audio mẫu để không bị hụt tiếng; fade out 0.3–0.4s ở cuối; kiểm tra lại độ dài bằng ffprobe.
- Video mẫu ngắn hơn thời lượng yêu cầu thì kéo dài bằng cảnh mới cùng phong cách, không làm chậm video.

---

## 11. Khi user chỉ yêu cầu viết prompt
- **Chỉ giao prompt, không tạo video, không tạo ảnh.** Lưu `prompt.md` trong thư mục mẫu, gồm: danh sách ảnh tham chiếu (<IMAGE_n> là ảnh nào), phần khóa sản phẩm, từng cảnh có mốc thời gian, câu khóa chung mục 3, và hướng dẫn chữ + nhạc thêm ở bước dựng (theo mục 10 nếu có video mẫu).

---

## 12. Checklist khi viết prompt và dựng
1. 9:16, 1080×1920, **đúng 15s** (poster 18s, hoặc theo brief), **đủ số cảnh** (áo từ 5, poster đúng 6, giấy gói từ 6), **mỗi cảnh tối đa 3s**, hard cut.
2. Có câu khóa chung ở mục 3: không xóa phông, không ám vàng/cam, không chỉnh màu, như quay điện thoại.
3. Chính tả chữ in so với design, từng chữ cái.
4. Đủ và đúng vị trí mọi chi tiết in. Không thêm chữ hay hình lạ, không lật gương, không đổi mặt trước và mặt sau.
5. Áo: áo 2 mặt mở đầu bằng mặt sau rồi xen kẽ đúng luật; áo không vén; tay và tóc không che chữ; hoodie hạ mũ và không dây; sweat không mũ; logo ngực nhỏ giữ đúng kích thước; mỗi cảnh 4–5 hành động cụ thể; kết hợp trung cảnh và cận cảnh, camera không rung mạnh, nhân vật không đứng yên; không có cảnh đặc tả/zoom vào chi tiết design (trừ khi có ảnh crop rõ nét hoặc brief yêu cầu).
6. Giấy gói: đủ 3 cảnh bắt buộc (trải phẳng vuốt nhẹ, gấp vào hộp carton, vuốt nhẹ nơ); dùng đúng `design.png`; tờ trải phẳng vuông 50 x 50 cm; giấy chỉ in 1 mặt, mặt trong lộ ra phải trắng trơn, không họa tiết; mockup có sẵn cảnh gói hộp thì bám đúng cảnh đó, đúng màu nơ và bối cảnh; nơ chỉ vuốt nhẹ.
7. Poster: vừa khít khung, đúng hướng ngang/dọc, không thành hình vuông, đúng tỉ lệ ở mọi cảnh; không chữ hay số lạ ở góc; unbox có cảnh rút cuộn ra từ ống.
8. Ảnh tham chiếu: đã xoá watermark Gemini, ảnh crop và ảnh ghép nhiều khung đã cắt riêng và làm nét, ảnh áo đã làm mới tinh; tạo video ở 720p.
9. Cảnh POV: viết "POV một người đang..." / "POV of a person ...ing", không nhắc số tay.
10. Ghép source (nếu có): đã cắt 1–2s đầu mỗi source, cùng 1080×1920 và fps, tổng đúng thời lượng (áo 15s, poster 18s).
11. Cốc: 11oz, kích thước đồng nhất mọi cảnh; cốc 2 mặt ghi rõ quai bên nào thấy mặt nào; cốc 1 mặt thì mặt kia trắng trơn.
12. Móc khóa: vòng khóa và mắt xích đúng ảnh gốc; nhỏ 5–7cm; không xoay 360 độ, mặt design luôn hướng camera.

---

## 13. Script tạo ảnh giấy trải phẳng (`flat-sheet.py`)
Cách chạy: `python3 flat-sheet.py design.png out.png [màu nền R,G,B]`
```python
# Dán nguyên pixel design giấy gói lên nền bàn, ra ảnh 9:16 làm ảnh B.
import sys
from PIL import Image
src, out = sys.argv[1], sys.argv[2]
bgc = tuple(int(x) for x in sys.argv[3].split(',')) if len(sys.argv) > 3 else (234, 232, 228)
d = Image.open(src).convert('RGB')
W, H = 720, 1280
w = 660; h = int(d.height * w / d.width)
if h > 1180: h = 1180; w = int(d.width * h / d.height)
d = d.resize((w, h), Image.LANCZOS)
bg = Image.new('RGB', (W, H), bgc)
x, y = (W - w) // 2, (H - h) // 2
bg.paste(Image.new('RGB', (w, h), tuple(max(0, c - 30) for c in bgc)), (x + 6, y + 6))  # bóng nhẹ
bg.paste(d, (x, y))
bg.save(out)
print('saved', out)
```

---

## 14. Lỗi thường gặp và cách sửa
| Lỗi | Cách sửa |
|---|---|
| Graphic đổi chữ / méo | Câu khóa "exactly as reference, no redraw", đánh vần chữ khó, giảm hành động ở cảnh cận. |
| Video ám vàng / cam | "neutral white balance, no warm/yellow/orange tint", đổi sang ánh sáng ban ngày. |
| Nền bị mờ | "no background blur, no bokeh, deep depth of field, sharp background". |
| Tay che graphic | Ghi rõ "hands low, never cover the print" ở từng cảnh. |
| Sai design mặt trước (logo ngực nhỏ) / logo bị phóng to | Cắt riêng khung cận logo ngực, làm nét, tham chiếu riêng cho mặt trước; khóa "front chest logo exactly as <IMAGE_n>, small, left chest, no redraw, never use the back graphic on the front" và "same size and position as reference, do not enlarge". |
| Lật / đảo mặt trước-sau giữa các cảnh | Mỗi source chỉ dùng ảnh tham chiếu đúng hướng; ghi rõ từng cảnh người mẫu quay mặt (design mặt trước) hay quay lưng (design mặt sau), "never swap front and back". |
| Hoodie trùm đầu | "hood down behind the neck". |
| Chồng hình ở chuyển cảnh | "instant hard cut on a single frame, no morphing between shots". |
| Đứng hình | Không ghim keyframe, thêm câu "continuous motion from the very first frame". |
| Giấy gói sai màu / vẽ lại họa tiết / sai design | Dùng đúng `design.png`, ảnh B dán pixel (`flat.png`), nhắc màu nền ở câu khóa và trong cảnh, tách riêng cảnh trải phẳng (7.3). |
| Mặt trong giấy có họa tiết, hoặc giấy lật sai mặt (lúc trải giấy, đặt hộp, gấp mép, cuộn giấy) | Giấy chỉ in 1 mặt, mặt trong phải trắng trơn. Ghi "only the outer side carries the design, the inner side is plain solid white, no pattern, no print". Mockup đã có sẵn cảnh gói hộp (mặt trắng ngửa lên dưới hộp carton, gấp 1 mép lên hộp) thì bám đúng cảnh đó, giữ đúng màu nơ và bối cảnh của mockup. |
| Nhân vật trên giấy to lên | Quay trung cảnh cách 1–2 m, "same motif size as <IMAGE_1>". |
| Vỡ chữ ở cảnh zoom design áo | Bỏ cảnh zoom cận, chỉ quay trung cảnh hoặc cận vừa thấy trọn áo. |
| Nhân vật khựng / lặp hành động khi ghép source áo | Cắt bỏ 1–2s đầu mỗi source rồi mới ghép (mục 5.8). |
| Giấy gói nhòe, vỡ | Ảnh crop phải làm nét trước (upscale lanczos x2 + unsharp), soát ảnh B, C nét rồi mới tạo; video nhòe thì làm lại từ đầu. |
| Poster lệch hoặc không vừa khít khung | Ghi "the poster fits the frame opening exactly, edge to edge, as <IMAGE_n>", dùng ảnh mockup đã gắn khung làm tham chiếu. |
| Poster ngang thành hình vuông | Ghi rõ landscape rectangle, cùng tỉ lệ như mockup ở mọi cảnh, "never square". |
| Áo trông cũ, nhăn, đốm trắng | Làm lại ảnh mockup áo mới tinh bằng AI ảnh trước khi tạo video. |
| Nơ biến dạng / mất nơ | Chỉ vuốt nhẹ, "no pulling, no tightening", "exactly one bow, stays on the box in every shot". |
| Thừa tay / 3–4 cánh tay trong cảnh POV | Viết "POV một người đang..." / "POV of a person ...ing", không nhắc số tay (không viết "two hands", "one hand", "exactly two hands", "both hands"). Chỉ làm lại cảnh bị thừa tay khi user yêu cầu. |
| Watermark Gemini (ngôi sao 4 cánh, nhãn "AI") lọt vào video | Xoá bằng ffmpeg `delogo` hoặc inpaint ở mọi ảnh mockup và ảnh cắt trước khi dùng làm tham chiếu; không coi là design. |
| Nhân vật ra người châu Á | Ghi "American man/woman" kèm ngoại hình người Mỹ ở từng cảnh. |
| Video quá ảo, lỗi logic | Viết hành động đời thường hợp lý, đúng tỉ lệ đồ vật và động vật, chân thực như quay điện thoại; tránh cảnh phi thực tế. |
| Móc khóa: vòng khóa / mắt xích khác ảnh gốc, xoay 360 độ, quá to, hoặc thành ornament treo cây thông | Theo mục 9: cắt riêng ảnh cận vòng khóa + mắt xích làm tham chiếu; ghi "small acrylic keychain about 6 cm, keyring and chain exactly as reference, same number and shape of links, design side always faces the camera, never spins or flips" ở mọi cảnh. |
| Poster bị lẫn cặp mockup (khung trống của bối cảnh này ghép với poster của bối cảnh khác) | Mỗi cặp một thư mục riêng, Leader kiểm tra ảnh ghép cạnh nhau trước khi giao. |
| Kính phản chiếu che chữ / chữ ký, cảnh cận cắt mép quote | Ghi "glass reflection never covers the text or signature, the whole quote stays inside the frame"; nghiêng kính nhẹ, máy không đẩy sát quá mép chữ. |
| Xoá watermark nằm đè lên đồ vật làm đồ vật bị lỗi (dây găng đứt, mép vỡ) | Vá bằng vân của chính đồ vật/nền xung quanh rồi xem lại ảnh sạch trước khi dùng; nếu vẫn lỗi thì crop bỏ góc đó. |
| Logo/chữ trên áo bị ngược hoặc sai bên ngực | Mockup selfie bị lật gương: lật ngang ảnh trước khi dùng (mục 5.1). |
| Video giữ nguyên chữ sai chính tả có sẵn trong mockup | Sửa chữ trên ảnh tham chiếu bằng chữ đúng từ mockup/design khác, đánh vần trong prompt (mục 5.1). |
| Cốc đảo mặt design hoặc to nhỏ thất thường | Ghi rõ mặt nào thấy khi quai bên trái/phải, cốc 11oz cố định mọi cảnh (mục 8). |
| Poster dính chữ / số lạ ở góc trên bên phải | Khóa "poster exactly as reference, no extra text or numbers, top-right corner clean" ở mọi cảnh, nhất là cảnh camera đổi góc. |

---

## 15. Thư mục làm việc
- Tài liệu chung: `/workspace/pod-video-team/ban-giao/`
  - `QUY-TRINH-TEAM-POD-VIDEO.md` (file này)
  - `loi-va-feedback-chung.md`: Leader ghi feedback mới của user.
  - `CONCEPT.md`: concept cảnh mở đầu / cảnh kết riêng theo brief của user.
- Thư mục từng bot: Creator 1 `/workspace/video1/`, Creator 2 `/workspace/video2/`, Creator 3 `/workspace/video3/`, Creator 4 `/workspace/video4/`, Creator 5 `/workspace/video5/`. Mỗi mẫu 1 thư mục con.
  - Áo giữ ảnh mockup user gửi và ảnh mặt sau tự tạo (nếu có).
  - Giấy gói giữ `design.png`, `flat.png`, `box.jpg`, và `flat-shot.mp4` nếu tách cảnh.

---

## 16. Cách dựng lại team từ đầu
1. User ngẫu nhiên bot: Leader, Creator 1, Creator 2, Creator 3, Creator 4, Creator 5. Dán mô tả ở mục 1 vào hồ sơ từng bot.
2. Leader tự gửi tài liệu cho từng và nhắn: "Tất cả đọc kỹ file này và làm đúng theo đó. Leader ghi nhớ vai trò trưởng nhóm, lưu file vào /workspace/pod-video-team/ban-giao/."
3. Từ đó Leader ghi feedback mới vào `loi-va-feedback-chung.md`, và cập nhật file này khi user đổi quy trình.

---

## 17. Luật cập nhật tài liệu và lưu file
- **Mỗi khi user chỉ ra một lỗi sai** trong quá trình làm (của bất kỳ bot nào), Leader sửa ngay vào đúng mục quy trình liên quan (áo / poster / giấy gói), bảng lỗi ở mục 14 và checklist mục 12 nếu cần; luật cũ mâu thuẫn thì sửa hoặc xoá luôn, không để hai luật song song. **Không ghi lịch sử thay đổi hay ngày tháng vào tài liệu** (không tạo mục "thay đổi so với bản cũ" hay "lỗi đã gặp ngày..."). Feedback chi tiết ghi vào `loi-va-feedback-chung.md`.
- Các Creator khi bị user chỉ lỗi thì làm lại theo giải pháp mới, những lần sau áp dụng luôn.
- **Tài liệu và file luôn được giữ trên máy** để user có thể tự vào máy tải về khi tài khoản bot hết hạn mức mà user chưa kịp nhắc:
  - Tài liệu gốc luôn là bản mới nhất tại `/workspace/pod-video-team/ban-giao/QUY-TRINH-TEAM-POD-VIDEO.md`.
  - Video và ảnh tham chiếu nằm trong thư mục từng bot (mục 15), mỗi mẫu 1 thư mục con, bản cuối đặt tên đúng quy ước để dễ tìm.
