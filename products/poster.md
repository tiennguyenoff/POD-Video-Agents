# POSTER (khung tranh)

> Chỉ đọc file này khi làm poster. Đọc `AGENTS.md` trước. File này chỉ ghi phần riêng của poster, luật chung nằm ở `AGENTS.md`.

## 1. Quy trình làm video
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
- **Không có mockup khung trống:** user gửi design gốc để tạo mockup thì làm theo mục 2 rồi mở bằng cảnh lồng khung như trên. Còn lại cảnh đầu tự sáng tạo theo concept trong `CONCEPT.md`, miễn là kích thước poster đồng nhất và không bị biến thành hình vuông.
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

## 2. Tạo ảnh mockup poster từ design gốc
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

**Dùng cho video:** tham chiếu gồm design gốc, ảnh khung trống và ảnh khung có poster (để cuối cùng). Vẫn làm 18s, 6 cảnh theo mục 1. Cảnh kết (tựa sofa, treo tường, đặt lên kệ...) bot tự tạo, không cần mockup riêng, miễn kích thước, tỉ lệ poster và khung không đổi.

## 3. Checklist
- [ ] Vừa khít khung, đúng hướng ngang/dọc, không thành hình vuông, đúng tỉ lệ ở mọi cảnh
- [ ] Không chữ hay số lạ ở góc
- [ ] Unbox có cảnh rút cuộn ra từ ống

## 4. Lỗi thường gặp
| Lỗi | Cách sửa |
|---|---|
| Poster lệch hoặc không vừa khít khung | Ghi "the poster fits the frame opening exactly, edge to edge, as <IMAGE_n>", dùng ảnh mockup đã gắn khung làm tham chiếu. |
| Poster ngang thành hình vuông | Ghi rõ landscape rectangle, cùng tỉ lệ như mockup ở mọi cảnh, "never square". |
| Poster bị lẫn cặp mockup (khung trống của bối cảnh này ghép với poster của bối cảnh khác) | Mỗi cặp một thư mục riêng, Leader kiểm tra ảnh ghép cạnh nhau trước khi giao. |
| Kính phản chiếu che chữ / chữ ký, cảnh cận cắt mép quote | Ghi "glass reflection never covers the text or signature, the whole quote stays inside the frame"; nghiêng kính nhẹ, máy không đẩy sát quá mép chữ. |
| Poster dính chữ / số lạ ở góc trên bên phải | Khóa "poster exactly as reference, no extra text or numbers, top-right corner clean" ở mọi cảnh, nhất là cảnh camera đổi góc. |
