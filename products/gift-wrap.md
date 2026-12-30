# GIẤY GÓI QUÀ

> Chỉ đọc file này khi làm giấy gói quà. Đọc `AGENTS.md` trước. File này chỉ ghi phần riêng của giấy gói quà, luật chung nằm ở `AGENTS.md`.

## 1. Ba ảnh tham chiếu (bắt buộc)
> Nếu crop design hoặc ảnh hộp, làm nét trước khi dùng: `ffmpeg -i crop.png -vf scale=iw*2:ih*2:flags=lanczos,unsharp=5:5:1.0 sharp.png`. Soát ảnh B và C phải nét, không nhòe, trước khi tạo video.
1. **Ảnh A, design gốc:** file design user gửi, giữ nguyên.
   - **Nếu user gửi thêm ảnh design đã crop zoom:** ảnh crop chỉ dùng làm tham chiếu cho các đoạn cận/zoom (ví dụ cận nơ, cận mặt hộp) cho rõ nét. Ảnh B và cảnh trải phẳng, gấp giấy, cảnh toàn luôn dùng design đầy đủ, nếu không họa tiết sẽ bị to lên.
2. **Ảnh B, tờ giấy trải phẳng:** dán nguyên pixel design bằng script `flat-sheet.py` (mục 8), không cho AI vẽ lại. Có thể thêm phối cảnh nhẹ, bóng mờ ở mép, chỉnh sáng khớp mặt bàn. Màu nền bàn: gỗ `150,108,72`, sáng `236,234,230`.
   - **Tờ giấy trải phẳng là hình vuông 50 x 50 cm**, ảnh B dựng đúng tỉ lệ vuông. Prompt ghi: "the flat wrapping paper sheet is a square exactly 50 x 50 cm, about the width of two forearms, same size in every flat shot".
3. **Ảnh C, hộp quà đã gói xong, nơ thắt sẵn:** dùng ảnh user gửi nếu có. Không có thì tạo bằng AI ảnh, dùng ảnh B làm tham chiếu, soát từng nhân vật đúng kích thước như trên giấy.

Không đưa ảnh bối cảnh có giấy gói khác, AI sẽ chép giấy đó vào video. Bối cảnh chỉ tả bằng chữ.

**Giấy chỉ in 1 mặt:** giấy gói quà chỉ in design ở một mặt (mặt ngoài), mặt còn lại (mặt trong) là giấy trắng trơn. Cảnh nào thấy mặt trong của giấy (trải giấy, đặt hộp, gấp mép, cuộn giấy) thì mặt đó phải **trắng trơn, không có họa tiết**; mặt in design chỉ xuất hiện ở mặt ngoài. **Nếu mockup đã có sẵn cảnh gói hộp** (1 mặt trắng trơn ngửa lên dưới hộp carton và gấp 1 mép lên hộp) thì **bám theo đúng cảnh đó** làm tham chiếu, giữ đúng màu nơ và bối cảnh của mockup. Prompt khóa: "The inner side of the wrapping paper is plain solid white with no pattern and no print whenever it is visible (unfolding, placing the box, folding an edge, rolling); only the outer side carries the design exactly as <IMAGE_0>. If the mockup already shows the boxing scene, follow that reference scene exactly, same bow color and same setting as the mockup."

## 2. Tối thiểu 6 cảnh, bắt buộc có 3 cảnh sau
| Cảnh bắt buộc | Nội dung | Ảnh dùng |
|---|---|---|
| **Trải phẳng và vuốt nhẹ** | POV một người đang vuốt nhẹ mép và góc tờ giấy đã trải phẳng trên bàn, không quét qua mặt nhân vật. Máy lia ngang chậm, khoảng cách trung, thấy 2–3 cụm họa tiết. | B |
| **Gấp giấy vào hộp carton** | POV một người đang gấp mép trái và phải của giấy (hộp carton trơn đã đặt sẵn trên mặt trong trắng của tờ giấy) lên giữa nắp hộp, rồi miết mối nối. Chỉ cầm mép giấy. | B |
| **Vuốt nhẹ nơ** | Cận nơ đã thắt sẵn: POV một người đang vuốt nhẹ một vòng nơ cho phồng đều. **Không siết, không kéo mạnh, không thắt nơ.** | C |

Các cảnh còn lại (tối thiểu 3) dùng ảnh C: lia góc 3/4 quanh hộp, POV một người đang nhấc hộp xoay một phần tư vòng, lia ngang qua mặt trước hộp, trao hộp, cảnh kết đặt hộp cạnh gốc cây thông Giáng sinh (mặc định, trừ khi user dặn khác).

**Thời gian gợi ý 15s:** trải phẳng 0–2,5s, gấp giấy 2,5–5s, vuốt nơ 5–7,5s, 3 cảnh hộp từ 7,5–15s (mỗi cảnh khoảng 2,5s).

Không có cảnh cuộn giấy riêng. Không bao giờ quay cảnh thắt nơ.

## 3. Tách riêng cảnh trải phẳng rồi ghép (khuyến nghị)
Cảnh trải phẳng hay sai nhất (sai màu, vẽ lại họa tiết, đầu người lơ lửng, mặt trong có họa tiết), nên được tách riêng:
1. **Tạo cảnh trải phẳng riêng** (khoảng 3s, 9:16), chỉ đưa ảnh A và ảnh B, prompt chỉ có 1 cảnh trải phẳng và vuốt mép (mẫu ở mục 5). Chỉ xem nhanh 1 lần (không xem đi xem lại, tốn hạn mức) để đối chiếu design: đúng màu nền, đúng kích thước họa tiết, không nhân vật lạ. Sai rõ thì tạo lại cảnh này (tối đa 2 lần).
2. **Tạo phần còn lại 1 lần duy nhất** (khoảng 12s, từ cảnh gấp giấy tới cảnh kết), đưa đủ ảnh A, B, C. Các hard cut ghi trong prompt.
3. **Ghép bằng hard cut**, đưa 2 đoạn về cùng kích thước và fps rồi nối:
```
ffmpeg -i flat.mp4 -i rest.mp4 -filter_complex "[0:v]scale=1080:1920:flags=lanczos,fps=24,setsar=1[a];[1:v]scale=1080:1920:flags=lanczos,fps=24,setsar=1[b];[a][b]concat=n=2:v=1:a=0[v]" -map "[v]" -c:v libx264 -crf 16 -pix_fmt yuv420p final.mp4
```
4. Cắt bớt đầu/cuối mỗi đoạn nếu có khung đứng hình (kiểm bằng `freezedetect`), đảm bảo tổng 15s. Màu 2 đoạn phải khớp nhau, không chỉnh màu để khớp; nếu lệch rõ thì tạo lại đoạn lệch.

Nếu tạo nguyên 15s một lần mà cảnh trải phẳng đã đúng 100% thì không cần ghép.

## 4. Khóa design (dán vào prompt)
- "The wrapping paper in EVERY shot is ALWAYS this same paper from <IMAGE_0>, pattern exactly as <IMAGE_0> and <IMAGE_1>, no redraw."
- **Giữ đúng design là ưu tiên số 1.** Dùng ảnh design làm tham chiếu chính cho mọi cảnh có giấy, nhất là cảnh trải phẳng cận cảnh và cảnh gấp giấy lên hộp. Khi ảnh mockup và file design khác nhau, hai cảnh này phải dùng đúng file design user gửi (`flat.png` tạo từ `design.png`, làm nét, đối chiếu trước khi tạo video).
- Tả màu nền và từng họa tiết bằng chi tiết nhìn thấy, kể cả màu và vị trí bong bóng chữ. Thêm câu cấm màu sai, ví dụ "never orange bubbles". Liệt kê vật cấm để AI không thêm họa tiết lạ, ví dụ "no trucks, no cars".
- Ví dụ mô tả đủ chi tiết: nền cam đất, cầu thủ số 18 áo navy bật nhảy, chữ ICEMAN vòng cung màu kem, bánh gừng, tất Noel. Cấm tự thêm hoặc đổi họa tiết, cấm biến dạng chữ.
- Ghi mật độ và kích thước: "about four characters across the paper width, each about the width of a hand, offset brick rows".
- "Every character appears only as the full upper body exactly as in the pattern, never add extra floating heads or faces, never merge or morph motifs, never shrink the characters into tiny icons, never enlarge any motif, same motif size as <IMAGE_1> in every shot."
- "The paper is ALWAYS [màu nền] exactly as <IMAGE_0>, never another color, the inner side when visible is plain solid white with no pattern, no curled edges." Nhắc lại màu nền ngay trong cảnh gấp giấy.
- "exactly one bow", "the ribbon and bow stay on the box in every shot", "constant motion, never still". Không khóa số tay (xem luật POV trong `AGENTS.md`).
- Cảnh gấp ghi "the box already sits on the sheet, plain white inner side facing up under the box, one edge folded up onto the box", nếu không AI gấp giấy thành dải không có hộp. Mặt trong lộ ra luôn phải trắng trơn, không họa tiết; mockup có sẵn cảnh gói hộp thì bám đúng cảnh đó.
- Các cảnh hộp quay trung cảnh, cách khoảng 1–2 m. Quay cận quá AI sẽ vẽ nhân vật to lên.

## 5. Prompt mẫu cảnh trải phẳng riêng (khoảng 3s)
```
[Câu khóa chung trong AGENTS.md], 3 seconds, a single continuous shot.

<IMAGE_0> is the exact wrapping paper design. <IMAGE_1> is the same paper laid flat on the table. The paper is ALWAYS [màu nền] exactly as <IMAGE_0>, pattern exactly as <IMAGE_0> and <IMAGE_1>, no redraw, same motif size as <IMAGE_1>, never add floating heads, no curled edges. Pattern: [tả họa tiết].

Top-down POV of a person gently pressing and smoothing only the outer edges and corners of the paper outward over a [light wooden table]. The paper already lies flat and still, exactly as <IMAGE_1>. The motion never sweeps over the characters. The camera trucks steadily left to right at medium distance, showing about two to three motif groups clearly.
```

## 6. Prompt mẫu phần còn lại (khoảng 12s, hoặc cả 15s nếu không tách)
```
[Câu khóa chung trong AGENTS.md], [12 / 15] seconds.

REFERENCE LOCK: <IMAGE_0> is the exact wrapping paper design, <IMAGE_1> is the same paper laid flat on the table, <IMAGE_2> is the finished gift box wrapped in this same paper with a [red satin] bow already tied. The wrapping paper in EVERY shot is ALWAYS this same [màu nền] paper, pattern exactly as <IMAGE_0> and <IMAGE_1>, no redraw. Pattern: [tả nhân vật], a [màu] speech bubble [vị trí] with the text exactly "[CHỮ NGUYÊN VĂN]"; [họa tiết phụ]. About [số] characters across the paper width, each about the width of a hand, offset brick rows. Every character appears only as the full upper body exactly as in the pattern, never add extra floating heads or faces, never merge or morph motifs, never shrink or enlarge any motif, the pattern stays fixed in place. The inner side of the paper, whenever visible, is plain solid white with no pattern. Exactly one bow.

[Nếu không tách: SHOT trải phẳng 0–2.5s như mục 5, rồi hard cut.]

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

## 7. Biến thể user từng thích (chỉ đổi bối cảnh và chi tiết nhỏ)
- Buổi sáng tuyết ngoài cửa sổ: cốc bốc hơi, tuyết rơi ngoài kính, cảnh kết máy nâng lên.
- Không có ảnh hộp quà: tự chọn cảnh kết thật (bàn cạnh lò sưởi, dưới cây thông, ghế gỗ ở lối vào có đôi bốt cao bồi), thêm chi tiết nhỏ (thẻ giấy kraft, ruy băng khác).

## 8. Script tạo ảnh giấy trải phẳng (`flat-sheet.py`)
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

## 9. Checklist
- [ ] Đủ 3 cảnh bắt buộc (trải phẳng vuốt nhẹ, gấp vào hộp carton, vuốt nhẹ nơ)
- [ ] Dùng đúng `design.png`
- [ ] Tờ trải phẳng vuông 50 x 50 cm
- [ ] Giấy chỉ in 1 mặt, mặt trong lộ ra phải trắng trơn, không họa tiết
- [ ] Mockup có sẵn cảnh gói hộp thì bám đúng cảnh đó, đúng màu nơ và bối cảnh
- [ ] Nơ chỉ vuốt nhẹ

## 10. Lỗi thường gặp
| Lỗi | Cách sửa |
|---|---|
| Giấy gói sai màu / vẽ lại họa tiết / sai design | Dùng đúng `design.png`, ảnh B dán pixel (`flat.png`), nhắc màu nền ở câu khóa và trong cảnh, tách riêng cảnh trải phẳng (mục 3). |
| Mặt trong giấy có họa tiết, hoặc giấy lật sai mặt (lúc trải giấy, đặt hộp, gấp mép, cuộn giấy) | Giấy chỉ in 1 mặt, mặt trong phải trắng trơn. Ghi "only the outer side carries the design, the inner side is plain solid white, no pattern, no print". Mockup đã có sẵn cảnh gói hộp (mặt trắng ngửa lên dưới hộp carton, gấp 1 mép lên hộp) thì bám đúng cảnh đó, giữ đúng màu nơ và bối cảnh của mockup. |
| Nhân vật trên giấy to lên | Quay trung cảnh cách 1–2 m, "same motif size as <IMAGE_1>". |
| Giấy gói nhòe, vỡ | Ảnh crop phải làm nét trước (upscale lanczos x2 + unsharp), soát ảnh B, C nét rồi mới tạo; video nhòe thì làm lại từ đầu. |
| Nơ biến dạng / mất nơ | Chỉ vuốt nhẹ, "no pulling, no tightening", "exactly one bow, stays on the box in every shot". |
