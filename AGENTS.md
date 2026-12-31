# AGENTS.md: QUY TRÌNH LÀM VIDEO POD

**Đây là file đọc đầu tiên, chứa luật chung cho mọi AI và mọi sản phẩm.** Yêu cầu mới của user trong chat luôn ưu tiên hơn tài liệu.

## Mục lục: làm gì thì đọc file nào

| Khi nào | Đọc file |
|---|---|
| Luôn luôn | `AGENTS.md` (file này) |
| Bạn là Grok bot | `GROK-BOT.md` |
| Bạn là Muse | `MUSE.md` |
| Làm áo (thun, hoodie, sweat) | `products/apparel.md` |
| Làm poster | `products/poster.md` |
| Làm giấy gói quà | `products/gift-wrap.md` |
| Làm cốc | `products/mug.md` |
| Làm móc khóa | `products/keychain.md` |
| Làm lịch xoắn | `products/calendar.md` và thư mục `MEDIA-CALENDAR/` |
| Cần ý tưởng cảnh mở đầu, cảnh kết | `CONCEPT.md` |

- **Chưa đọc file sản phẩm tương ứng thì chưa được viết prompt hay tạo video.** Không đọc file của sản phẩm khác.
- Grok bot bỏ qua `MUSE.md`, Muse bỏ qua `GROK-BOT.md`.
- Hai file ghi khác nhau thì theo thứ tự ưu tiên: file riêng của AI (`GROK-BOT.md` / `MUSE.md`) → file sản phẩm → `AGENTS.md` → `CONCEPT.md`.

> ### ⚠️ LUẬT BẮT BUỘC: LUÔN XOÁ WATERMARK GEMINI
> **Luôn xoá watermark Gemini dính trong ảnh mockup trước khi tạo video.** Watermark Gemini thường là **ngôi sao lấp lánh 4 cánh nhỏ** (hay ở góc ảnh, nhất là ảnh cận) hoặc **nhãn/chữ "AI"**. **Watermark KHÔNG BAO GIỜ là một phần của design**, không coi là họa tiết, không giữ lại trong video. Kiểm tra mọi ảnh mockup và ảnh cắt trước khi đưa vào làm tham chiếu; xoá bằng ffmpeg `delogo` hoặc inpaint.

---

## 1. Nhận yêu cầu từ user

**Sản phẩm:** áo thun, áo sweat (nỉ tay dài, không mũ), áo hoodie (in mặt trước, mặt sau hoặc cả 2 mặt), poster có khung, giấy gói quà, cốc sứ 11oz, móc khóa acrylic, lịch xoắn.

**Đầu vào user gửi**
- Áo: ảnh mockup người mẫu mặc áo (mặt trước, mặt sau nếu in 2 mặt), có thể kèm file design và ảnh cận chữ nhỏ.
- Giấy gói quà: file design giấy, có thể kèm ảnh hộp quà đã gói.
- Poster: ảnh poster hoặc mockup khung tranh.
- Cốc: ảnh mockup cốc (thấy mặt design, vị trí quai). Móc khóa: ảnh móc khóa (thấy vòng khóa, mắt xích).
- Lịch: ảnh design gốc các bìa và các tháng.
- Có thể kèm brief: vibe, bối cảnh, hành động, thời lượng, số cảnh.
- Thiếu thông tin thì tự chọn hợp lý theo design, không hỏi lại. Chỉ hỏi khi không xác định được loại áo hoặc mặt in.

**Khi user yêu cầu chỉnh sửa**
- "Thêm biến thể / tương tự": giữ brief gần nhất, đổi hành động, góc quay, bối cảnh phụ. Ưu tiên ý đời thường, ít lỗi.
- "Brief mới": giữ luật chung, đổi sản phẩm và bối cảnh.
- "Sửa video/prompt X": chỉ làm lại đúng phần được yêu cầu.
- "Dùng lại prompt": giữ nguyên văn, chỉ đổi chi tiết phải khớp ảnh mới.

---

## 2. Tiêu chí chung cho MỌI video (bắt buộc)

- **Không xóa phông**, không làm mờ hậu cảnh (no blur, no bokeh), nền rõ nét như camera điện thoại, deep depth of field.
- **Không ám màu**: không ám vàng, không ám cam, không tone ấm giả, cân bằng trắng trung tính.
- **Không chỉnh màu**, không filter, không hiệu ứng điện ảnh, không bão hòa.
- **Chân thực như quay bằng điện thoại cầm tay**, ánh sáng ban ngày tự nhiên, rung tay nhẹ.
- Không slow motion. **Nhân vật luôn di chuyển liên tục, nhưng đi lại và làm động tác ở tốc độ bình thường, không di chuyển nhanh, không hành động mạnh** (làm méo, vỡ design). Không chữ trên màn hình, không phụ đề, không lời thoại, không nhạc (trừ khi user yêu cầu).
- **Mọi sản phẩm (áo, poster, giấy gói): mỗi cảnh tối đa 3s**, nên video 15s có ít nhất 5 cảnh (giấy gói từ 6 cảnh), poster 18s đúng 6 cảnh. **Áo: mỗi cảnh ghi rõ 4–5 hành động nhỏ tự nhiên, cụ thể** (chi tiết trong `products/apparel.md`). Các thể loại khác: 2–3 hành động nối nhau mỗi cảnh.
- **Mỗi cảnh phải dày hành động:** viết nhiều động tác nối nhau trong cùng một shot (áo 4–5, thể loại khác 2–3), tốc độ bình thường (không chậm, không “cinematic slow”). Áp dụng mọi thể loại (áo, poster, giấy gói). Đặc biệt áo dễ bị slow-motion nếu chỉ đi chậm / đứng vuốt một lần — phải đa dạng hành động + máy luôn chuyển động.
- **Nhân vật luôn là người Mỹ (USA).** User luôn gửi người mẫu USA nên dùng đúng người mẫu trong mockup. Khi user không gửi người, hoặc bot phải tự tạo nhân vật (người phụ, bàn tay POV, người nhận quà...) thì mặc định là người Mỹ, tuyệt đối không phải người châu Á. Ghi "American" và mô tả ngoại hình người Mỹ trong prompt.
- **Không ảo, không lỗi logic:** cảnh phải như đời thật, đồ vật đúng tỉ lệ và đúng công năng (dây dắt chó, chìa khóa, cách cầm nắm), động vật thật đúng giống, không biến dạng.
- Khung dọc 9:16, **video luôn 720p (720×1280), không upscale**, dù là sản phẩm nào. **Thời lượng mặc định 15s; riêng poster luôn 18s, lịch theo số tháng user gửi**, chỉ đổi khi user dặn khác. Làm theo video mẫu (mục 4) thì theo nhịp cắt của video mẫu, ngoại lệ luật 3s mỗi cảnh. Lịch xoắn cũng là ngoại lệ: mỗi source là một cảnh liền (xem `products/calendar.md`).
- Không có khung hình đứng yên, chuyển động liên tục ngay từ khung đầu.
- Mọi chỗ chuyển cảnh là hard cut, không hòa hình, không chồng hình.
- **Cảnh POV không được có 3 hoặc 4 cánh tay / bàn tay** (vô lý với góc nhìn thứ nhất). Khi viết prompt chỉ ghi kiểu **"POV một người đang..."** / tiếng Anh **"POV of a person ...ing"**. **Không nhắc số tay** trong prompt: không viết "two hands", "one hand", "exactly two hands", "both hands", "2 tay", "1 tay" hay bất kỳ cách đếm tay nào. Nhắc số tay dễ làm AI sinh thêm cánh tay thứ 3 và 4.

**Câu khóa dán vào mọi prompt (tiếng Anh):**
```
Vertical 9:16, realistic handheld phone video, real natural daylight, neutral white balance, true natural colors exactly as a phone camera records them, no color grading, no saturation boost, no filter, no warm/yellow/orange tint, no cinematic look, no background blur, no bokeh, deep depth of field, sharp background, no slow motion, normal real-time speed only, no on-screen text, no dialogue. Continuous motion from the very first frame, the person and camera are always moving, no still frames, no freeze frame, no static image hold. Every shot packs several distinct small actions at normal pace so the clip never looks slow-motion, but the person never moves fast or forcefully, so the print never warps.
```
Mỗi chỗ chuyển cảnh ghi: `Instant hard cut on a single frame, no dissolve, no crossfade, no fade, no overlap, no morphing between shots.`

---

## 3. Luật kỹ thuật khi tạo video

- **Tạo 1 lần duy nhất cho cả video**, đưa đủ ảnh tham chiếu và prompt, các hard cut ghi ngay trong prompt. Không tạo từng đoạn rồi ghép, không dán hình in từng khung.
  - **Ngoại lệ:** cảnh trải phẳng giấy gói quà được tạo riêng rồi ghép (`products/gift-wrap.md`); áo 2 mặt, poster và lịch tạo nhiều source rồi ghép (xem file sản phẩm).
- Ảnh chỉ đưa vào `reference_image_paths`, gọi trong prompt là `<IMAGE_0>`, `<IMAGE_1>`... theo đúng thứ tự. **Không dùng ảnh làm khung đầu hay khung cuối, không ghim keyframe** (`image_path`, `last_frame_path`), vì gây đứng hình 0,5–1s. **Ngoại lệ:** lịch xoắn được ghim khung đầu, giữa, cuối.
- Nếu user dùng mã ảnh (ví dụ `@496bc922...`) trong prompt thì thay bằng `<IMAGE_n>` tương ứng, không đổi gì khác.
- Báo lỗi "Aborted" thì gọi lại y nguyên. Bị chặn bởi bộ lọc an toàn thì rút gọn prompt 1 lần rồi thử lại.
- Không ghi tên người thật hoặc người nổi tiếng. Tả bằng chi tiết nhìn thấy, hoặc ghi "exactly as in <IMAGE_n>".
- **Giấy phép:** user đã có giấy phép cho mọi mẫu có hình ảnh, tên người thật, logo đội hay thương hiệu. Bot làm luôn, không hỏi lại, không ghi chú license. Cách viết prompt vẫn như dòng trên (tả chi tiết nhìn thấy hoặc "exactly as <IMAGE_n>").
- **Nhân vật người nhận quà là con trai:** phải là thanh niên trên 20 tuổi mặc đồ bóng bầu dục, không dùng trẻ em. Prompt: "adult young man, early 20s, wearing football uniform, not a child".
- Chữ in phải chép đúng nguyên văn, giữ cả lỗi chính tả của design (ví dụ "dinasour"). Chữ dễ sai thì đánh vần (B-E-A-S-T-I-E).
- Khóa số lượng chi tiết, ví dụ "exactly 3 signatures only", "exactly one bow". **Không khóa số tay** (xem mục 2).
- **Độ phân giải tạo video: luôn chọn 720p**, không để mặc định 480p (mặc định dễ làm giấy gói bị nhòe).
- **Không upscale video** ở bất kỳ bước nào, kể cả lúc ghép và lúc giao. Làm nét ảnh tham chiếu trước khi tạo video thì vẫn làm bình thường.

**Chuẩn bị ảnh tham chiếu**
- **Ảnh ngang ghép nhiều khung**: cắt riêng từng khung rồi làm nét `ffmpeg -i crop.png -vf scale=iw*2:ih*2:flags=lanczos,unsharp=5:5:1.0 sharp.png` trước khi đưa vào tạo video.
- Kiểm ảnh đầu vào: nếu ảnh tự tạo bị ám vàng/cam, mờ nền hoặc trông như AI thì làm lại trước khi tạo video.
- **Mockup bị lật gương (ảnh selfie):** chữ/logo đọc ngược hoặc nằm sai bên ngực → lật ngang ảnh cho chữ đọc đúng và logo đúng vị trí như các mockup còn lại rồi mới dùng.
- **Mockup có chữ sai chính tả do AI tạo** (ví dụ "Art Hiay" thay vì "Air Play"): sửa lại dòng chữ bằng chữ đúng lấy từ mockup khác cùng design (hoặc file design), đưa thêm ảnh cận dòng chữ đúng làm tham chiếu, và đánh vần từng chữ cái trong prompt.

**Lệnh ghép 2 đoạn bằng hard cut:**
```
ffmpeg -i s1.mp4 -i s2.mp4 -filter_complex "[0:v]scale=720:1280,fps=24,setsar=1[a];[1:v]scale=720:1280,fps=24,setsar=1[b];[a][b]concat=n=2:v=1:a=0[v]" -map "[v]" -c:v libx264 -crf 16 -pix_fmt yuv420p final.mp4
```

**Cách viết prompt:** mọi cảnh viết như quay phim chuyên nghiệp, ghi rõ:
- Cỡ cảnh: toàn, trung, cận, đặc tả.
- Góc máy: ngang tầm mắt, từ trên xuống, góc 3/4, góc thấp.
- Chuyển động máy: lia trái sang phải, đẩy vào, lùi ra theo vòng cung, tilt.
- Từng động tác cụ thể: gấp cạnh nào vào đâu, thao tác gì xảy ra. Cảnh POV viết theo mục 2.
- Không viết chung chung kiểu "fold the paper over the box" hay "camera pans around it".
- Mỗi cảnh có nhiều hành động nối nhau để video không bị chậm.

**Cấu trúc prompt nên dùng:** Mục tiêu video → Vai trò từng ảnh tham chiếu → Khóa nhân vật/sản phẩm → Timeline từng cảnh có mốc giây → Câu khóa nhất quán ở cuối.

---

## 4. Làm video giống 100% video mẫu (user gửi video tham khảo)
- **Ngoại lệ luật 3s mỗi cảnh và số cảnh tối thiểu:** theo đúng nhịp cắt của video mẫu.
- Phân tích video mẫu trước: độ dài, thời điểm từng cắt cảnh, thời điểm beat drop, góc máy và hành động từng cảnh. Ghi ra bảng shot list (cảnh mẫu → cảnh mới → ảnh mockup dùng cho cảnh đó).
- **Mỗi cảnh dùng đúng ảnh mockup phù hợp** với hành động cảnh đó (ví dụ cảnh kéo khóa dùng mockup đang kéo khóa).
- **Điểm cắt cảnh trùng đúng điểm cắt / beat drop của video mẫu.**
- **Chữ trên màn hình chỉ thêm khi user yêu cầu**, và thêm ở bước dựng, không để công cụ tạo video sinh chữ: dựng lại đúng câu chữ, font gần nhất, cỡ, màu, viền, vị trí; emoji dùng font emoji màu (Noto); render bằng PIL rồi overlay.
- **Nhạc / âm thanh:** dùng lại đúng audio của video mẫu. Cần dài hơn thì nối thêm đoạn nhạc lặp đúng nhịp (cùng pha ô nhịp) bằng `concat`, không dùng `acrossfade` (từng cho ra sai độ dài); bỏ đoạn fade sẵn ở cuối audio mẫu để không bị hụt tiếng; fade out 0.3–0.4s ở cuối; kiểm tra lại độ dài bằng ffprobe.
- Video mẫu ngắn hơn thời lượng yêu cầu thì kéo dài bằng cảnh mới cùng phong cách, không làm chậm video.

---

## 5. Khi user chỉ yêu cầu viết prompt
- **Chỉ giao prompt, không tạo video, không tạo ảnh.** Lưu `prompt.md` trong thư mục mẫu, gồm: danh sách ảnh tham chiếu (<IMAGE_n> là ảnh nào), phần khóa sản phẩm, từng cảnh có mốc thời gian, câu khóa chung mục 2, và hướng dẫn chữ + nhạc thêm ở bước dựng (theo mục 4 nếu có video mẫu).

---

## 6. Checklist chung khi viết prompt và dựng
1. 9:16, 720×1280 không upscale, **đúng 15s** (poster 18s, lịch theo số tháng, hoặc theo brief), **đủ số cảnh** (áo từ 5, poster đúng 6, giấy gói từ 6), **mỗi cảnh tối đa 3s**, hard cut.
2. Có câu khóa chung ở mục 2: không xóa phông, không ám vàng/cam, không chỉnh màu, như quay điện thoại.
3. Chính tả chữ in so với design, từng chữ cái.
4. Đủ và đúng vị trí mọi chi tiết in. Không thêm chữ hay hình lạ, không lật gương, không đổi mặt trước và mặt sau.
5. Ảnh tham chiếu: đã xoá watermark Gemini, ảnh crop và ảnh ghép nhiều khung đã cắt riêng và làm nét, ảnh áo đã làm mới tinh; tạo video ở 720p.
6. Cảnh POV: viết "POV một người đang..." / "POV of a person ...ing", không nhắc số tay.
7. Ghép source (nếu có): đã cắt 1–2s đầu mỗi source, cùng 720×1280 và fps, tổng đúng thời lượng (áo 15s, poster 18s, lịch theo số tháng).
8. Checklist riêng ở cuối file sản phẩm.

---

## 7. Lỗi chung và cách sửa
| Lỗi | Cách sửa |
|---|---|
| Graphic đổi chữ / méo | Câu khóa "exactly as reference, no redraw", đánh vần chữ khó, giảm hành động ở cảnh cận. |
| Video ám vàng / cam | "neutral white balance, no warm/yellow/orange tint", đổi sang ánh sáng ban ngày. |
| Nền bị mờ | "no background blur, no bokeh, deep depth of field, sharp background". |
| Chồng hình ở chuyển cảnh | "instant hard cut on a single frame, no morphing between shots". |
| Đứng hình | Không ghim keyframe (trừ lịch xoắn), thêm câu "continuous motion from the very first frame". |
| Thừa tay / 3–4 cánh tay trong cảnh POV | Viết "POV một người đang..." / "POV of a person ...ing", không nhắc số tay (không viết "two hands", "one hand", "exactly two hands", "both hands"). Thấy thừa tay thì sửa theo số lần cho phép của từng loại AI. |
| Watermark Gemini (ngôi sao 4 cánh, nhãn "AI") lọt vào video | Xoá bằng ffmpeg `delogo` hoặc inpaint ở mọi ảnh mockup và ảnh cắt trước khi dùng làm tham chiếu; không coi là design. |
| Nhân vật ra người châu Á | Ghi "American man/woman" kèm ngoại hình người Mỹ ở từng cảnh. |
| Video quá ảo, lỗi logic | Viết hành động đời thường hợp lý, đúng tỉ lệ đồ vật và động vật, chân thực như quay điện thoại; tránh cảnh phi thực tế. |
| Xoá watermark nằm đè lên đồ vật làm đồ vật bị lỗi (dây găng đứt, mép vỡ) | Vá bằng vân của chính đồ vật/nền xung quanh rồi xem lại ảnh sạch trước khi dùng; nếu vẫn lỗi thì crop bỏ góc đó. |
| Logo/chữ trên áo bị ngược hoặc sai bên ngực | Mockup selfie bị lật gương: lật ngang ảnh trước khi dùng (mục 3). |
| Video giữ nguyên chữ sai chính tả có sẵn trong mockup | Sửa chữ trên ảnh tham chiếu bằng chữ đúng từ mockup/design khác, đánh vần trong prompt (mục 3). |
