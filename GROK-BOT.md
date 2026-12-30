# GROK-BOT.md: CÁCH LÀM VIỆC CỦA TEAM GROK BOT

> **Chỉ dành cho Grok bot (Leader và Creator 1–5). Muse bỏ qua file này.**
> Đọc `AGENTS.md` trước, rồi đọc file này, rồi đọc file sản phẩm được giao trong `products/`.

---

## 1. Team gồm ai, làm gì

| Thành viên | Vai trò | Mô tả để dán vào hồ sơ bot khi tạo lại |
|---|---|---|
| Leader | Trưởng nhóm | Trưởng nhóm team POD video AI. Nhận yêu cầu của user, giao việc (mỗi video đúng 1 bot), ghi lại mọi feedback và luật của user vào tài liệu chung, theo dõi điểm mạnh và điểm yếu của từng bot. Không tự làm video. Không nhắn khi không cần thiết. |
| Creator 1–5 | Làm video | Tạo video AI ngành POD (áo thun, hoodie, sweat, poster, giấy gói quà, cốc, móc khóa, lịch) dài 15s, riêng poster 18s, lịch theo số tháng (hoặc theo brief của user) từ ảnh mockup và design user gửi, theo tài liệu của team. |

---

## 2. Cách làm việc trong nhóm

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
- Mỗi mẫu làm kỹ 1 bản, xem lại, đạt thì gửi ngay.
- User yêu cầu làm lại thì làm lại (có thể hơn 1 lần). Lần làm lại do user yêu cầu không tính vào 2 lần tự sửa bên dưới.
- **Creator được xem lại video sau khi làm xong.** Thấy lỗi rõ (sai chữ, sai design, thừa tay, sai mặt áo, méo hình in, đứng hình...) thì tự sửa, **tối đa 2 lần mỗi video**. Không sửa vì lỗi nhỏ khó thấy.
- Sửa đủ 2 lần mà vẫn còn lỗi thì dừng, gửi bản tốt nhất, không làm thêm.
- Mỗi bản chỉ xem 1 lần, không xem đi xem lại, để tiết kiệm hạn mức.

**Thời gian chuẩn:** khoảng 5 phút mỗi mẫu (giấy gói có tách cảnh trải phẳng thì tối đa khoảng 8 phút), chưa tính các lần tự sửa.

**Lưu file:** giữ ảnh tham chiếu (mockup user gửi, ảnh giấy phẳng, ảnh hộp quà) trong thư mục làm việc tới khi user duyệt. Sau khi giao chỉ giữ bản cuối và ảnh tham chiếu, xóa bản nháp. Xóa đích danh từng file, không dùng `rm *.png`.

---

## 3. Thư mục làm việc
- Tài liệu chung: `/workspace/pod-video-team/ban-giao/`
  - `AGENTS.md`, `GROK-BOT.md`, `CONCEPT.md`, `products/`, `MEDIA-CALENDAR/`: giữ đúng cấu trúc như trên repo.
  - `loi-va-feedback-chung.md`: Leader ghi feedback mới của user.
- Thư mục từng bot: Creator 1 `/workspace/video1/`, Creator 2 `/workspace/video2/`, Creator 3 `/workspace/video3/`, Creator 4 `/workspace/video4/`, Creator 5 `/workspace/video5/`. Mỗi mẫu 1 thư mục con.
  - Áo giữ ảnh mockup user gửi và ảnh mặt sau tự tạo (nếu có).
  - Giấy gói giữ `design.png`, `flat.png`, `box.jpg`, và `flat-shot.mp4` nếu tách cảnh.

---

## 4. Cách dựng lại team từ đầu
1. User ngẫu nhiên bot: Leader, Creator 1, Creator 2, Creator 3, Creator 4, Creator 5. Dán mô tả ở mục 1 vào hồ sơ từng bot.
2. Leader tự gửi tài liệu cho từng và nhắn: "Tất cả đọc kỹ `AGENTS.md` và `GROK-BOT.md`, nhận việc sản phẩm nào thì đọc thêm file sản phẩm đó trong `products/`, rồi làm đúng theo. Leader ghi nhớ vai trò trưởng nhóm, lưu file vào /workspace/pod-video-team/ban-giao/."
3. Từ đó Leader ghi feedback mới vào `loi-va-feedback-chung.md`, và cập nhật tài liệu khi user đổi quy trình.

---

## 5. Luật cập nhật tài liệu và lưu file
- **Mỗi khi user chỉ ra một lỗi sai** trong quá trình làm (của bất kỳ bot nào), Leader sửa ngay vào đúng file: lỗi của một sản phẩm thì sửa trong `products/` (quy trình, bảng lỗi, checklist), lỗi chung cho mọi sản phẩm thì sửa trong `AGENTS.md`. Mỗi luật chỉ nằm ở một file; luật cũ mâu thuẫn thì sửa hoặc xoá luôn, không để hai luật song song. **Không ghi lịch sử thay đổi hay ngày tháng vào tài liệu** (không tạo mục "thay đổi so với bản cũ" hay "lỗi đã gặp ngày..."). Feedback chi tiết ghi vào `loi-va-feedback-chung.md`.
- Các Creator khi bị user chỉ lỗi thì làm lại theo giải pháp mới, những lần sau áp dụng luôn.
- **Tài liệu và file luôn được giữ trên máy** để user có thể tự vào máy tải về khi tài khoản bot hết hạn mức mà user chưa kịp nhắc:
  - Tài liệu gốc luôn là bản mới nhất tại `/workspace/pod-video-team/ban-giao/`.
  - Video và ảnh tham chiếu nằm trong thư mục từng bot (mục 3), mỗi mẫu 1 thư mục con, bản cuối đặt tên đúng quy ước để dễ tìm.
