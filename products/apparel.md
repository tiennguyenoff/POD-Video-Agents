# ÁO (thun, hoodie, sweat)

> Chỉ đọc file này khi làm áo. Đọc `AGENTS.md` trước. File này chỉ ghi phần riêng của áo, luật chung nằm ở `AGENTS.md`.

## 1. Đầu vào
- Dùng ảnh mockup user gửi làm tham chiếu người mẫu và áo. **Không tự tìm người mẫu, không tự tạo người mẫu khác.**
- Áo 2 mặt: cần ảnh mặt trước và mặt sau. Nếu user chỉ gửi mockup mặt trước kèm design mặt sau, tạo thêm ảnh mặt sau bằng AI ảnh với prompt: "Góc phía sau lưng nhân vật, trên áo có họa tiết như ảnh. Ảnh chụp bằng iPhone, ánh sáng tự nhiên, cân bằng trắng trung tính, không xóa phông, không chỉnh màu, không ám vàng/cam."
- File design 2 mặt gộp 1 ảnh: cắt mặt trước `crop=iw/2:ih:0:0`, mặt sau `crop=iw/2:ih:iw/2:0`. Thêm ảnh cắt riêng phần in làm tham chiếu thì cảnh cận nét hơn.
- **Bắt buộc làm ảnh áo mới tinh trước khi tạo video:** dùng AI ảnh chỉnh lại mockup user gửi để áo mới tinh, vải phẳng, không nhăn, không bạc màu, không đốm trắng, không sần sùi, giữ nguyên người mẫu, bối cảnh và design. Dùng ảnh đã làm mới này làm tham chiếu.

## 2. Số cảnh và mặt áo
- **Áo: tối thiểu 5 cảnh, mỗi cảnh tối đa 3s** (luật chung), nối bằng hard cut. Việc xoay người xảy ra ở điểm cắt, không quay cảnh xoay liên tục.
- **In 2 mặt:** cảnh áo xuất hiện đầu tiên luôn là **MẶT SAU**, sau đó xen kẽ trước/sau (sau, trước, sau, trước). Nếu user yêu cầu cảnh mở đầu khác (unbox, lấy áo từ túi, áo trải phẳng...), cảnh ngay sau cảnh mở đầu đó vẫn là mặt sau, rồi mới tới mặt trước. Không hoán đổi mặt trước và mặt sau. Mỗi source chỉ dùng ảnh tham chiếu đúng hướng; prompt ghi rõ từng cảnh người mẫu đang quay mặt (design mặt trước) hay quay lưng (design mặt sau).
- **In 1 mặt trước:** mọi cảnh hướng mặt trước hoặc chếch nhẹ. Ghi "only front or slight front angles, never show the back".
- **In 1 mặt sau:** mọi cảnh quay lưng hoặc sau chếch nhẹ. Ghi "the front of the shirt is plain, no print".
- **Hoodie:** "hood down behind the neck, never on the head". **Không có dây rút / drawstring** — mockup user không có dây thì video cũng không được có dây; không tự thêm. Prompt: "no drawstrings, no hoodie cords, plain hood opening". Không để dây (nếu lỡ sinh) che graphic.
- **Sweat:** "crewneck fleece sweatshirt, long sleeves, no hood, not a knitted sweater".
- **Sơ vin** (nếu yêu cầu): giữ sơ vin suốt video.

## 3. Khóa sản phẩm
- Giữ đúng graphic, chữ, màu, bố cục, vị trí in từng mặt. Không vẽ lại, không lật gương, không thêm hình in, không đổi kích thước.
- Áo luôn mới: vải phẳng, không nhăn, màu không bạc, hình in sắc nét.
- Tay, tóc, dây đeo, đồ vật không che graphic. Áo không bị vén.
- Giữ đúng mặt, tóc, màu da, vóc dáng người mẫu như mockup.
- **Logo ngực nhỏ ở mặt trước:** giữ đúng kích thước và vị trí như mockup, không phóng to; prompt: "small chest logo, same size and position as reference, do not enlarge". Áo 2 mặt có logo ngực nhỏ: cắt riêng khung cận logo, làm nét, đưa làm ảnh tham chiếu riêng cho mặt trước; prompt khóa "front chest logo exactly as <IMAGE_n>, small, left chest, no redraw, never use the back graphic on the front". Ghép source thì chỉ chọn source có logo trước đúng.

## 4. Hành động và nhiều người
- Hành động đơn giản, **tốc độ bình thường (không slow-motion)**: bước đi, lướt tay lan can, tựa tường, vuốt thân áo, chỉnh tay áo, kéo gấu áo, xoay nhẹ người, nhìn/gật nhẹ vào camera.
- **Mỗi cảnh áo (tối đa 3s) ghi rõ 4–5 hành động nhỏ tự nhiên, cụ thể**, nhân vật di chuyển và tương tác với đồ vật, người xung quanh (ví dụ: bước tới quầy, cầm muôi khuấy nồi, nghiêng đầu ngửi, quay sang cười với bà, đặt muôi xuống). Cấm ghi chung chung kiểu "đang nấu ăn", "đi lại tự nhiên". Máy cũng lia/đẩy/lùi trong cùng shot. Không để cả shot chỉ một động tác chậm — đó là nguyên nhân chính video áo bị slow-motion.
- **Ưu tiên kết hợp trung cảnh và cận cảnh, camera hạn chế rung mạnh để thấy rõ hình in trên áo.** Nhưng nhân vật không được đứng yên như robot để mỗi camera di chuyển, cũng không được thành kiểu trình chiếu slide: cảnh nào người cũng phải cử động. Cận cảnh ở đây là khung vừa trọn hình in, khác với cảnh đặc tả/zoom vào chi tiết design ở mục 5.
- Biểu cảm tiết chế. Vibe nghiêm trang (tưởng niệm, nhà thờ) thì không cười.
- Tránh: thao tác phức tạp, giơ tay cao che ngực áo, vật to che áo. Không tự thêm tuyết, quà, đạo cụ. Có tuyết thì áo vẫn khô.
- Có bạn đi cùng: nhân vật chính đứng giữa, người phụ lệch sang bên, không mặc áo giống, không che áo.
- Cặp đôi 2 áo khác nhau: khóa riêng từng người với đúng áo, không đổi áo, không làm 2 design giống nhau.

## 5. Áo có chữ nhỏ
> **Mặc định KHÔNG làm cảnh đặc tả/zoom cận design.** Từng có hoodie bị loại vì đoạn zoom mặt trước vỡ chữ và quá dài. **Chỉ áp dụng cách dưới đây khi user gửi kèm ảnh design đã crop rõ nét, hoặc khi brief của user yêu cầu rõ cảnh zoom cận.** Không tự crop để làm cảnh zoom (khác với việc cắt riêng logo ngực làm ảnh tham chiếu ở mục 3).
- Đưa 4 ảnh vào 1 lần tạo: mockup mặt trước, mockup mặt sau, ảnh cận chữ nhỏ rõ nét (dùng nguyên ảnh user gửi, không crop riêng khối chữ), ảnh design.
- Bố cục 5 cảnh (áo 2 mặt mở bằng mặt sau): (1) mặt sau đi tới, (2) mặt trước đi tới, (3) mặt sau máy đẩy cận, (4) đặc tả chữ mặt trước 3s, (5) trung cảnh góc 3/4 mặt sau có lia ngang. Áo 1 mặt thì chỉ dùng cảnh đúng mặt in.
- Prompt cảnh đặc tả: "Extreme close-up, camera square to his chest, the text block filling almost the whole frame exactly like <IMAGE_2>. He stands almost still, only breathing gently, shirt flat with no wrinkles over the text. The camera tilts down steadily from the first line to the last line over 3 seconds. Every word sharp and legible, no motion blur, text exactly as <IMAGE_1>, no redraw."
- Lỗi cần tránh: hình trong khối chữ bị nhân đôi, chồng hình ở chỗ chuyển cảnh.

## 6. Các kiểu mở đầu đặc biệt (khi user yêu cầu)
- **Nhận hàng, mở túi:** áo ba lỗ trơn mở cửa nhận túi, lấy áo ra, giơ áo trước camera (cầm vai áo; nếu brief yêu cầu khoe mặt sau thì xoay áo khoe lưng in rồi mới hard cut sang cảnh đã mặc). Trong cảnh unbox cũng phải nhiều hành động nối nhau, tốc độ bình thường.
- **Áo trải phẳng:** áo trải trên giường/sàn, máy lia ngang đều qua từng mặt áo; nếu brief yêu cầu thì POV một người đang vuốt nhẹ áo. Sau đó hard cut sang người mặc.
- **Trải phẳng POV cả video** (user yêu cầu "dạng trải phẳng áo góc nhìn thứ nhất"): mockup thường có 2 áo nằm cạnh nhau, 1 áo ngửa (mặt trước) và 1 áo úp (mặt sau). Mọi cảnh quay từ trên xuống hoặc góc 3/4, POV tay người Mỹ vuốt vai áo, kéo thẳng tay áo, chỉnh mũ, ép phẳng gấu (4–5 hành động mỗi cảnh); vẫn mở bằng mặt sau rồi xen kẽ; tay không che hình in; 2 áo giữ nguyên vị trí, không thêm bớt đồ vật.
- **POV chỉ chữ trên áo:** POV một người đang nhìn xuống mặt áo, ngón trỏ chỉ sát bên từng dòng chữ, không che chữ.
- **Bắt chước động tác ăn mừng:** chỉ tả động tác, tay thấp bên hông, không che ngực áo.

## 7. Prompt mẫu áo 2 mặt (thay phần trong [ ])
```
[Câu khóa chung trong AGENTS.md], 15 seconds.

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

## 8. Áo 2 mặt tạo nhiều source rồi ghép
- Nếu tạo nhiều source rồi ghép, **cắt bỏ 1–2 giây đầu của mỗi source** rồi mới ghép, để nhân vật không bị khựng và bối cảnh không lặp lại hành động.
- Tổng sau khi ghép đúng 15s. Ghép bằng hard cut, đưa các đoạn về cùng 1080×1920 và cùng fps.
- **Áo 1 mặt:** ưu tiên tạo 1 lần duy nhất 15s, không tách source rồi ghép.
- Ví dụ cắt 1,5s đầu: `ffmpeg -ss 1.5 -i src1.mp4 -c:v libx264 -crf 16 -an s1.mp4`, rồi nối bằng lệnh ghép ở mục 3 của `AGENTS.md`.

## 9. Checklist
- [ ] Áo 2 mặt mở đầu bằng mặt sau rồi xen kẽ đúng luật
- [ ] Áo không vén
- [ ] Tay và tóc không che chữ
- [ ] Hoodie hạ mũ và không dây
- [ ] Sweat không mũ
- [ ] Logo ngực nhỏ giữ đúng kích thước
- [ ] Mỗi cảnh 4–5 hành động cụ thể
- [ ] Kết hợp trung cảnh và cận cảnh, camera không rung mạnh, nhân vật không đứng yên
- [ ] Không có cảnh đặc tả/zoom vào chi tiết design (trừ khi có ảnh crop rõ nét hoặc brief yêu cầu)

## 10. Lỗi thường gặp
| Lỗi | Cách sửa |
|---|---|
| Tay che graphic | Ghi rõ "hands low, never cover the print" ở từng cảnh. |
| Sai design mặt trước (logo ngực nhỏ) / logo bị phóng to | Cắt riêng khung cận logo ngực, làm nét, tham chiếu riêng cho mặt trước; khóa "front chest logo exactly as <IMAGE_n>, small, left chest, no redraw, never use the back graphic on the front" và "same size and position as reference, do not enlarge". |
| Lật / đảo mặt trước-sau giữa các cảnh | Mỗi source chỉ dùng ảnh tham chiếu đúng hướng; ghi rõ từng cảnh người mẫu quay mặt (design mặt trước) hay quay lưng (design mặt sau), "never swap front and back". |
| Hoodie trùm đầu | "hood down behind the neck". |
| Vỡ chữ ở cảnh zoom design áo | Bỏ cảnh zoom cận, chỉ quay trung cảnh hoặc cận vừa thấy trọn áo. |
| Nhân vật khựng / lặp hành động khi ghép source áo | Cắt bỏ 1–2s đầu mỗi source rồi mới ghép (mục 8). |
| Áo trông cũ, nhăn, đốm trắng | Làm lại ảnh mockup áo mới tinh bằng AI ảnh trước khi tạo video. |
