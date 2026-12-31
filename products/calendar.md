# HƯỚNG DẪN VIDEO LỊCH XOẮN (CALENDAR)

> **CHỈ đọc file này và thư mục `MEDIA-CALENDAR/` (ở thư mục gốc) khi làm sản phẩm LỊCH. Làm áo, poster, giấy gói, cốc, móc khóa thì bỏ qua.**
>
> Đọc `AGENTS.md` trước, rồi đọc file này. Luật chung (câu khóa, POV, người Mỹ, watermark, 720p) theo `AGENTS.md`. **Lịch có 2 ngoại lệ:** mỗi source là một cảnh liền dài hơn 3s, và được ghim khung đầu, giữa, cuối.
>
> **User chỉ cần gửi ảnh design gốc.** Ảnh lịch mẫu trắng trơn có sẵn trong `MEDIA-CALENDAR/`; user gửi ảnh lịch mẫu riêng thì dùng ảnh của user. Bot tự làm bộ mockup, tạo video rồi gửi **từng source**. **Chỉ ghép khi user yêu cầu.**

---

## 1. Quy trình

1. Nhận design, lấy ảnh lịch mẫu trong `MEDIA-CALENDAR/`, đặt tên và soát (mục 2).
2. Tạo bộ mockup bằng AI ảnh theo đúng thứ tự: bìa trước → bìa sau → tháng đầu tiên → các tháng còn lại (mục 3).
3. Đối chiếu từng mockup với design, xóa watermark (mục 4).
4. Tạo từng source video từ mockup (mục 5, 6).
5. Soát và gửi từng source, 720×1280, không upscale (mục 7).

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
- **Mở từng file để soát tên file:** ảnh tháng và bảng ngày phải cùng một tháng. Từng gặp hai loại file bị đặt tên ngược nhau.
- Soát tên tháng, năm, thứ của ngày 1 và số ngày trong tháng. In lịch đúng để đối chiếu (tuần bắt đầu Chủ nhật): `python3 -c "import calendar; print(calendar.TextCalendar(6).formatyear(2027))"`, thay 2027 bằng năm trên design.
- Lỗi design hay gặp: dùng lại bảng ngày của năm trước.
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
- Ảnh ra 9:16, thấy trọn cuốn lịch.
- **Giữ đúng tỉ lệ design:** đo trang lịch trên ảnh, so với file gốc, không kéo giãn hình in.
- **Mockup phải giống ảnh chụp bằng điện thoại:** ánh sáng ban ngày từ cửa sổ, bóng đổ tự nhiên, giấy cong nhẹ và có độ bóng, mép giấy không quá hoàn hảo, mặt bàn phản chiếu nhẹ.
- **Không dán phẳng design lên ảnh (mockup ghép) để làm khung hình video.** Mockup ghép đúng design nhưng video ra trông như render 3D. Chỉ đổi hình in bằng công cụ tạo ảnh AI.

### 3.1. Bìa trước (`lich-dong.jpg` + `cover.png`)
```
Cận cảnh gần, in ảnh thứ hai lên bìa trắng của tấm lịch ở ảnh thứ nhất, phủ kín bìa, giống 100% với ảnh gốc và không bị thay đổi. Giữ đúng hình dạng cuốn lịch, gáy xoắn và độ dày của ảnh thứ nhất, giấy có độ bóng nhẹ, bóng đổ tự nhiên, mép giấy không quá hoàn hảo, góc giấy không bị gập. Tấm lịch được đặt trên [mặt bàn + vị trí], decor 2-3 món đồ liên quan đến [chủ đề design], không món nào đè lên lịch. Bức ảnh chân thật như được chụp bằng điện thoại, không xóa phông, ánh sáng ban ngày tự nhiên, không bị ám vàng, không chỉnh màu.
```

### 3.2. Bìa sau (`mock-cover.png` + `back.png`)
```
Cận cảnh gần, đổi ảnh trên tấm lịch ở ảnh thứ nhất thành ảnh thứ hai (mặt sau của cuốn lịch), giống 100% với ảnh gốc và không bị thay đổi. Bỏ hết hình in và chữ của bìa trước, không ghi thêm chữ nào. Giữ nguyên bối cảnh, góc máy, ánh sáng, vị trí và kích thước tấm lịch của ảnh thứ nhất.
```

### 3.3. Tháng đầu tiên (`mock-cover.png` + `lich-mo.jpg` + `m01.png`)
```
Cận cảnh gần, cuốn lịch này được đặt trên chiếc bàn ở ảnh thứ nhất, giữ nguyên mặt bàn và đồ decor. Lịch được mở ra, nằm ngửa để thấy rõ cùng lúc cả 2 trang, gáy xoắn nằm ngang ở giữa, đúng hình dạng, góc nằm và kích thước cuốn lịch mở ở ảnh thứ hai. Hình in phủ kín cả 2 trang, giống 100% ảnh thứ ba: đúng hình, đúng tên tháng [JANUARY] [2027], đúng từng con số ngày và đúng ô. Bỏ hết hình in của bìa. Thấy trọn cả 4 góc cuốn lịch. Giấy cong nhẹ, có độ bóng, bóng đổ tự nhiên, mép giấy không quá hoàn hảo. Bức ảnh chân thật như được chụp bằng điện thoại, không xóa phông, ánh sáng ban ngày tự nhiên, không bị ám vàng, không chỉnh màu.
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

## 5. Chia source và thời lượng

Không tạo cả video trong một lần. **Mỗi source là một cảnh liền, lỗi source nào chỉ làm lại source đó.** AI có ảnh đúng ở khung đầu, giữa và cuối làm mốc nên giữ được thứ tự tháng, ít sai chữ và số ngày.

| Source | Thời lượng | Khung đầu | Khung giữa | Khung cuối |
|---|---|---|---|---|
| Bìa | 6s | Bìa trước | Không có | Bìa sau |
| Tháng 1–3 | 10s | Tháng 1 | Tháng 2 (giây 5) | Tháng 3 |
| Tháng 4–6 | 10s | Tháng 4 | Tháng 5 (giây 5) | Tháng 6 |

- Lịch 12 tháng làm thêm source T7–9 và T10–12 theo cùng cách.
- **Quay đủ mọi tháng user gửi design.** Tổng khi ghép: 3 tháng 16s, 6 tháng 26s, 12 tháng 46s. User dặn thời lượng hoặc chọn tháng riêng thì theo user.
- **Đổi sang 2 clip 5s** (tháng 1 → 2, tháng 2 → 3, mỗi clip chỉ ghim khung đầu và cuối) khi công cụ không nhận khung giữa, hoặc khi tờ giấy bị rời gáy, bay khỏi khung hình. Nối 2 clip ở khung tháng giữa, bỏ khung trùng, thành lại 1 source 10s. Vẫn lỗi thì thêm ảnh giữa lúc lật làm mốc.
- **Tháng cách nhau** (ví dụ 1 → 6 → 12): không quay lật từ tháng này ra tháng kia vì sai logic, dùng prompt 6.3.
- Các source tháng phải cùng bối cảnh, góc máy và ánh sáng. Đổi kiểu quay ở một source thì làm lại các source còn lại cho cùng kiểu.
- Mỗi source chỉ giao 1 bot, không để 2 bot làm trùng.

**Chuyển động chung**
- Máy cầm tay, rung và trôi nhẹ, không đứng im hoàn toàn. Không thêm rung hay nhiễu hạt giả vào video có sẵn.
- Một người, không thừa tay. Tay chỉ chạm mép và góc giấy, không che hình in lâu.

**Source bìa**
- Cầm lịch đóng lên, xoay cả cuốn từ mặt trước ra mặt sau, đặt xuống, rồi vuốt nhẹ gần mép.
- Lịch mỏng như thật, không dày như quyển sách. Không đưa lịch sát máy làm mép chạm viền khung hình.

**Source tháng**
- Tờ dưới dính vào gáy xoắn suốt cú lật, đi LÊN rồi nằm phẳng đè lên trang trên. Không lật ngang như sách.
- Mặt sau của tờ đang lật là ảnh tháng kế tiếp, phủ kín đến mép.
- Tay giữ mép tờ đến khi giấy nằm xuống mới rời.
- Tháng đầu nên thoáng tay khoảng 1s. AI không phải lần nào cũng làm đúng.

---

## 6. Prompt mẫu

> Prompt 6.1 và 6.2 viết lại từ kinh nghiệm làm thật, chưa chạy thử nguyên văn. Thử một lần rồi chỉnh theo công cụ đang dùng.

- Mỗi source chỉ đưa mockup của source đó, đúng thứ tự. Thay `[Câu khóa chung trong AGENTS.md]` bằng câu khóa đó.
- **Không tả nội dung trang lịch** (hình, trang phục, chữ, ngày). Chỉ ghi giữ đúng như ảnh tham chiếu.

### 6.1. Bìa (6s)
```
[Câu khóa chung trong AGENTS.md], 6 seconds, one continuous take, natural window daylight.
First frame: <IMAGE_0>, front cover. Last frame: <IMAGE_1>, back cover of the same closed, thin spiral wall calendar.
POV of a young American woman picking up the closed calendar by its outer edges, turning the whole calendar around in one smooth motion from front to back, laying it flat on the table, then gently smoothing the lower margin.
The calendar stays closed and thin, the spiral stays on the top edge, the whole calendar stays inside the frame. Slight natural hand shake and drift. Printed photos and text stay exactly as in the images. Only one person, natural anatomy, no extra hands. No cuts, no dissolve, no music, no dialogue.
```
Không có bìa sau: khung đầu và khung cuối đều là `<IMAGE_0>`, POV một người đang cầm lịch lên nghiêng nhẹ rồi đặt xuống, không xoay ra mặt sau.

### 6.2. Ba tháng liền nhau (10s)
```
[Câu khóa chung trong AGENTS.md], 10 seconds, one continuous take, natural window daylight.
First frame: <IMAGE_0>. Middle frame at 5 seconds: <IMAGE_1>. Last frame: <IMAGE_2>. They are three consecutive months of the same open spiral wall calendar on the same table.
POV of a young American woman flipping the bottom sheet twice. Each time the sheet lifts from its bottom-right corner, travels UPWARD over the horizontal center spiral and lies flat over the upper page, never sideways like a book. The sheet stays attached to the spiral during the whole flip and never leaves the frame. The back of the flipping sheet is the next month's photo, printed edge to edge, with no white band and no dates. The edge is held until the sheet lies flat.
Paper bends and sags naturally. Slight natural hand shake and drift. Printed photos, text and dates stay exactly as in the images. Only one person, natural anatomy, no extra hands. No cuts, no dissolve, no music, no dialogue.
```
Clip 5s: chỉ dùng 2 ảnh, đổi "10 seconds" thành "5 seconds", bỏ "Middle frame", đổi "three" thành "two" và "twice" thành "once".

### 6.3. Ba tháng cách nhau (9s, 3 cảnh hard cut, không ghim khung)
```
[Câu khóa chung trong AGENTS.md], 9 seconds.

REFERENCE LOCK: <IMAGE_0>, <IMAGE_1> and <IMAGE_2> are three different months of the same open spiral wall calendar lying flat on the same [mặt bàn + đạo cụ]. Keep the calendar size, the metal spiral, the table and the props exactly as in the images. All printed photos, layout, text and dates stay exactly as in the images, no redraw, no altered text, no morphing, no mirroring. POV of a young American woman, only the outer edges and corners of the paper are touched, the print is never covered.

SHOT A (0–3s, <IMAGE_0>): High-angle shot looking down at the calendar already open at <IMAGE_0>, POV of a person smoothing the outer right margin, straightening the calendar on the table, then tapping lightly beside the bottom corner; the camera pushes in slightly.
Instant hard cut on a single frame, no dissolve, no crossfade, no fade, no overlap, no morphing between shots.
SHOT B (3–6s, <IMAGE_1>): Slight 3/4 high angle, the calendar already open at <IMAGE_1>, POV of a person pressing the outer left edge flat, sliding along the bottom edge, then nudging the calendar straight; the camera trucks steadily left to right.
Instant hard cut on a single frame, no dissolve, no crossfade, no fade, no overlap, no morphing between shots.
SHOT C (6–9s, <IMAGE_2>): High-angle shot, the calendar already open at <IMAGE_2>, POV of a person smoothing the outer right margin, pressing the bottom corner flat, then moving away from the page; the camera pulls back steadily, whole calendar in frame.
```

---

## 7. Soát, gửi và ghép

**Soát từng source trước khi gửi** (số lần xem và tự sửa theo `GROK-BOT.md` / `MUSE.md`, tính riêng từng source):
- [ ] Khung đầu, giữa, cuối đúng tháng và khớp ảnh tham chiếu
- [ ] Ảnh trên và bảng ngày dưới cùng một tháng; tên tháng, năm, số ngày đúng design
- [ ] Từng cú lật và lúc xoay bìa: giấy dính gáy, không có dải trắng
- [ ] Không thừa tay, đồ vật không đổi chỗ
- [ ] Nhìn như quay bằng điện thoại, không giống render 3D
- [ ] 9:16, 720×1280, không upscale, không âm thanh, không dissolve

**Gửi từng source cho user**, ghi rõ phần nào, ví dụ `1. Mẫu Harry Styles, bìa`, `2. Mẫu Harry Styles, tháng 1–3`. Còn lỗi thì ghi thêm một dòng ngắn.

**Chỉ ghép khi user yêu cầu:** hard cut theo thứ tự bìa → các tháng, cắt khung đứng hình ở đầu/cuối, không chỉnh màu, không thêm nhạc hay tiếng lật giấy trừ khi user dặn.
```
for i in 1 2 3; do ffmpeg -y -i clip$i.mp4 -vf "scale=720:1280,fps=24,setsar=1" -an -c:v libx264 -crf 16 -pix_fmt yuv420p n$i.mp4; echo "file 'n$i.mp4'"; done > list.txt
ffmpeg -y -f concat -safe 0 -i list.txt -c copy final.mp4
```
Đổi `1 2 3` theo đúng số source.

---

## 8. Lỗi thường gặp

**Ảnh mockup**

| Lỗi | Cách sửa |
|---|---|
| Hình tháng này nhưng tên tháng của tháng khác | Tạo lại bằng prompt 3.4, ghi rõ tên tháng và năm |
| Góc lịch mỗi tháng một khác | Dùng `mock-01.png` làm ảnh khung cho mọi tháng sau |
| Hàng ngày bị lặp hoặc thiếu | Tạo lại ảnh tháng đó, ghi thêm số hàng và ngày đầu mỗi hàng vào prompt, ví dụ "đúng 5 hàng, ngày Chủ nhật lần lượt: trống, 4, 11, 18, 25" |
| Đổi bàn hoặc đạo cụ giữa các cảnh | Mọi mockup phải đi từ cùng một `mock-cover.png` / `mock-01.png` |
| Bìa bị gập góc như ảnh mẫu | Giữ câu "góc giấy không bị gập" |
| Hình in bị kéo ngang | Đo tỉ lệ ảnh tham chiếu trước khi tạo video (chưa kiểm chứng) |

**Video**

| Lỗi | Cách sửa | Trạng thái |
|---|---|---|
| Tờ giấy rời gáy, bay ra khỏi khung hình | Tách thành 2 clip 5s, nối ở khung tháng giữa, bỏ khung trùng, thêm ảnh giữa lúc lật làm mốc | Đã hết lỗi |
| Video giống render 3D | Làm lại ảnh tham chiếu kiểu ảnh chụp điện thoại, cho máy cầm tay | User đã duyệt |
| Mặt sau tờ đang lật có dải trắng in số ngày | Giữ đoạn đạt, tạo lại riêng cú lật lỗi | Chưa kiểm chứng |
| Cuốn lịch dày như sách, khựng khi xoay cạnh | Ghi rõ lịch mỏng, xoay một mạch | Chưa kiểm chứng |
| Mép lịch chạm viền khung hình khi cầm lên | Ghi rõ toàn bộ lịch nằm trong khung hình | Chưa kiểm chứng |
| Tay vào hình quá sớm | Ghi rõ khoảng 1s đầu không có tay | Có lúc được, có lúc không |
| Lật ngang như sách | Giữ câu "UPWARD over the horizontal center spiral, never sideways like a book" | Chưa kiểm chứng |
| Lật tháng 1 ra thẳng tháng 6 | Dùng prompt 6.3 | Chưa kiểm chứng |
