# Handoff phong cách: phim ngắn trào phúng "Làng nghề thủ công"

Tài liệu này dùng để mang sang một session khác làm prompt. Nó tự đủ nghĩa, không cần đọc repo game.
Art direction lấy từ trailer game *Chiến Địa Doodle*: sheet nhân vật trong `docs/art/sheets/`, cách viết prompt trong `docs/art/character-sheets.md` và `docs/art/trailer/`.

---

## 0. Đã chốt

- **Đối tượng trào phúng:** cười thời đại, và tác giả tự cười mình. Nhân vật chính là người đã thắng nhờ tự tay làm nhiều hơn người khác suốt một thời gian dài, rồi chứng kiến lợi thế đó mất giá.
- **Giọng:** nhân vật chính **giỏi thật và đúng thật**. Tay nghề của ông không bị bôi xấu. Cái buồn cười là sự giỏi đó không còn ai cần. Nếu vẽ ông thành kẻ ngốc thì phim thành chế giễu người làm tay, sai ý.
- **Phim làm bằng AI** bởi chính người cổ vũ làm tay: đây là cú tự giễu, nên nói thẳng ra ở cuối phim (ví dụ credit "100% thủ công\*") chứ đừng giấu.
- **Nơi đăng:** blog cá nhân, không gắn tên game.

## Còn mở
- Nhân vật chính có mang nét mặt hay dấu hiệu nhận ra tác giả không (kiểu tóc, kính, một món đồ quen thuộc). Tác giả tự quyết, prompt dưới để mặt chung chung.

---

## 1. Phong cách lõi (giữ nguyên từ trailer)

| Yếu tố | Mô tả |
|---|---|
| Kỹ thuật | 2D kiểu concept art vẽ tay. Mảng màu phẳng lớn, nét cọ khô gouache còn thấy. Gần như **không có nét viền**: khối hình do mảng sáng tối tạo ra |
| Hình khối | Phóng đại kiểu anh hùng: vai và tay to, đầu nhỏ, chân thon, silhouette đọc được ngay |
| Đổ bóng | Bóng cắt sắc, 2–3 sắc độ, mảng tối hình học, có ánh ấm dội vào vùng tối |
| Bảng màu | Nền trầm, bạc màu. **Chỉ một màu nhấn** cho mỗi nhân vật hoặc mỗi cảnh |
| Vải | Nếp gấp lớn và đơn giản, mép sờn rách có mảnh vụn bay |
| Hiệu ứng | Lửa, khói, phép thuật vẽ bằng **một nét cọ lớn bán trong suốt** |
| Mặt người | Người lớn, góc cạnh, có tàn nhang và sẹo. Không cute, không mặt búp bê |
| Ánh sáng trailer | Rừng thông sương sớm, lục xám bạc màu, tia nắng vàng nhạt chiếu xiên |

**Đề xuất giọng phim:** quay những việc thủ công lặt vặt bằng ngữ pháp của trailer sử thi (góc thấp, slow-motion, tia nắng, nhạc hùng tráng), nhưng hành động trên màn hình thì vụn vặt. Cái hài nằm ở độ vênh đó. Nếu vẽ dân làng theo kiểu hoạt hình hài thì phim sẽ mất luôn art direction này.

---

## 2. Thế giới và bối cảnh

- **Thời đại:** làng nghề Việt thời trung đại, cảm hứng nhà Đinh và nhà Trần. Chỉ lấy cảm hứng, không tái hiện nghiêm ngặt. Cùng thế giới với phe người trong game.
- **Luật nghịch thời (động cơ gây cười):** mọi khái niệm hiện đại được làm bằng vật liệu trung đại, và nhân vật xử lý chúng **cực kỳ nghiêm túc**. Bảng dưới là đề xuất, mày chọn hoặc thay:

| Khái niệm hiện đại | Phiên bản làng nghề |
|---|---|
| Viết code | Khắc từng dòng lệnh lên thẻ tre rồi xâu thành cuộn. Sai một dòng thì đẽo lại cả thẻ |
| Màn hình / UI | Khung gỗ căng giấy dó, vẽ bằng bút lông |
| Pixel art | Ghép mảnh gốm men từng ô một |
| Design system | Bộ khuôn in gỗ khắc sẵn (như khuôn tranh in), xếp trên giá |
| Phiên bản / git | Sổ cái đóng gáy chỉ, mỗi lần sửa thì chép tay lại cả quyển |
| Server | Kho thóc chất đầy cuộn thẻ tre, có người gác |
| Gửi file | Người chạy trạm cõng tráp gỗ qua đồi |
| Bug | Mọt thật đang ăn thẻ tre |
| Render | Cả làng ngồi tô màu cùng một khung, chuyền tay nhau |

- **Bối cảnh chính:** sân đình, nhà xưởng mái lá, giàn phơi giấy dó, lò gốm, bến sông. Dùng tông rừng thông sương sớm của trailer cho ngoại cảnh, nến và đèn dầu ấm cho nội cảnh xưởng đêm.

---

## 3. Chất liệu và texture

Nói tên chất liệu trong prompt, model bám theo tốt hơn là chỉ nói "cũ kỹ":

- **Giấy:** giấy dó ngà, mép xơ, có thớ sợi
- **Tre:** thẻ tre ngả vàng, vết khắc dao còn sạn, dây gai xâu
- **Gỗ:** gỗ mít nâu đỏ, sơn then đen, sơn son đỏ đã sờn ở cạnh
- **Gốm:** men lam trên nền trắng ngà, men rạn
- **Vải:** nâu sồng, chàm bạc màu, khăn mỏ quạ, yếm, áo tứ thân cho nữ
- **Mực:** mực tàu đen, mực son đỏ đóng dấu

Phải cầm thứ gì đó thì cầm đồ nghề thật: bút lông, dao khắc, đục, bàn xoay gốm, khung cửi, bàn tính.

---

## 4. Bảng màu

- **Nền:** nâu đất, nâu sồng, chàm bạc, lục xám, trắng ngà giấy dó.
- **Màu nhấn của cả phim (đề xuất):** **đỏ son của mực dấu**. Nó gắn với chữ ký và chứng nhận "làm tay", và hợp với luật một màu nhấn.
- Nếu cần một tín hiệu cho "thời đại" (thứ tự xuất hiện sẵn), dùng một màu lạnh tương phản, ví dụ xanh lục nhạt. Màu này **không được xuất hiện trên dân làng**.

---

## 5. Nhân vật

Ngôn ngữ tạo hình chung: dân làng là **người lao động có thân hình anh hùng**, vai to, cẳng tay to, tay chai, có sẹo nghề (bỏng lò, đứt dao). Mặt nghiêm và tự hào. Không ai cười toe toét. Họ không biết mình buồn cười.

| Vai | Tạo hình | Màu nhấn |
|---|---|---|
| **Nghệ nhân** (nhân vật chính, người làm được mọi nghề) | Đàn ông trung niên, vai to, cẳng tay chai và đầy sẹo nghề (bỏng lò, vết dao). Mặc áo nâu sồng xắn tay, khăn quấn đầu. Đeo trên người đồ nghề của mọi nghề: dao khắc thẻ tre, bút lông cắm sau tai, thước gỗ, bộ khuôn in gỗ sau lưng. Đứng thẳng, tự hào, mắt quầng vì thức đêm | đỏ son (con dấu riêng đeo ở cổ, đóng lên mọi thứ ông làm) |
| **Cụ đồ code** (thầy cũ của nghệ nhân) | Ông già gầy, cao, râu dài bạc, khăn xếp đen, áo the nâu, kính đồng mắt tròn, cuộn thẻ tre dài kéo lê sau lưng | không có, toàn tông nền |
| **Thợ vẽ tay** (bạn cùng nghề, đã bỏ nghề) | Phụ nữ trung niên, khăn mỏ quạ, yếm nâu, tay áo xắn, ngón tay còn dính màu cũ | chàm (vệt màu cũ trên tay) |
| **Học việc** | Cậu bé mười mấy tuổi, chân đất, áo nâu vá, gánh hai bó thẻ tre nặng gấp đôi người | không có |
| **Người chạy trạm** (giao file) | Thanh niên chân dài, quấn xà cạp, cõng tráp gỗ sơn then có khóa đồng | đỏ son (niêm phong trên tráp) |

**Thời đại không có mặt người.** Không có nhân vật phản diện, không có máy móc. Thời đại hiện ra qua bối cảnh: ví dụ những thứ trước kia phải chờ nghệ nhân thì nay đã có sẵn ở khắp nơi mà không ai biết từ đâu ra. Vẽ nó thành một kẻ lạ thì phim thành chuyện "người tốt đấu kẻ xấu", mất phần tự cười.
Không đưa điện thoại, laptop hay logo công ty AI thật nào vào khung hình.

---

## 6. Cấu trúc prompt ảnh (sheet nhân vật)

Ghép theo đúng thứ tự: **BỐ CỤC → NHÂN VẬT → PHONG CÁCH → LOẠI TRỪ**. Model đọc phần đầu nặng hơn, nên bố cục và nhận dạng phải đứng trước.
Model đã dùng: `gpt_image_2_6`, 16:9, quality high. Keyframe cho video dùng Seedream.

**BỐ CỤC**
```
Character model sheet, one large heroic full-body view on the left, a row of three smaller full-body views on the right showing front, side profile and back, three head-and-shoulders expression studies (neutral, proud, exhausted) and one close-up of the hands and craft tool detail, identical original character in every view, single character only, off-white paper background with a soft ground shadow under the feet, professional character sheet presentation,
```

**NHÂN VẬT** (ví dụ: nghệ nhân, nhân vật chính)
```
a Vietnamese medieval village master craftsman inspired loosely by the Dinh and Tran dynasties, a man in his forties with broad shoulders and heavy calloused forearms covered in old craft scars and small burn marks, tired shadowed eyes, short stubble, brown cloth head wrap, rough brown peasant shirt with rolled-up sleeves and dark trousers, barefoot, carrying the tools of every craft at once: a small bamboo-carving knife at his belt, two calligraphy brushes tucked behind his ear, a straight wooden ruler, a stack of carved woodblock printing stamps strapped to his back, a red cinnabar seal hanging on a cord around his neck, standing upright and proud, accent color: cinnabar red seal,
```

**PHONG CÁCH**
```
stylized painterly 2D concept art, flat color blocks with visible dry gouache brush texture, shape-driven rendering with almost no outlines, heroic exaggerated proportions, hard-edged cel shadows in two to three values with warm bounce color in the shadows, limited desaturated earthy palette with one strong accent color, big simple cloth folds with frayed edges, mature angular face with natural skin marks, strong readable silhouette, even neutral studio lighting from the upper left, high-end game cinematic character art, 4K, sharp
```

**LOẠI TRỪ**
```
original character, does not resemble any existing character or real person, no text, no labels, no watermark, no logos, no frame borders, no background scenery, no extra characters, no cartoon comedy style, no cute proportions, no babyface, no modern objects, no distorted hands, no extra fingers
```

`no cartoon comedy style` quan trọng: cứ nghe "trào phúng" là model đổi sang kiểu hoạt hình hài.

---

## 7. Prompt video

Model đã dùng: Seedance 2.5, mode `omni_reference`. Gen nháp bằng `draft` 480p, mỗi lần 5 giây. Đặt keyframe đã duyệt làm khung đầu, sheet nhân vật làm ảnh tham chiếu. Clip nào đạt thì upscale lên 1080p.
Viết prompt hai thứ tiếng EN + ZH, chia ba khối:

```
<<<image_1>>> [tên nhân vật] character sheet.
Style & Mood: Stylized painterly 2D game-trailer animation matching the reference sheets: flat gouache color blocks, hard-edged cel shadows, almost no outlines, clean smooth shading, no mosaic texture. [ánh sáng / không khí]. Not photorealistic, not a 3D render.
Dynamic Description: [góc máy, chuyển động máy, hành động theo thứ tự thời gian].
Static Description: [bối cảnh, đạo cụ, thời tiết].
```

Ngữ pháp quay của trailer để nhại lại: góc thấp sát đất, slow-motion lúc cao trào, máy bám theo một vật đang bay (trước là mũi tên, ở đây có thể là một thẻ tre bị ném), kéo ra cực rộng ở cảnh kết.

---

## 8. Bài học đã trả giá (đọc trước khi gen)

1. **Luôn đính kèm ảnh tham chiếu.** Chỉ có chữ thì model tự thêm chi tiết: lần đầu, cung thủ có thêm mũ lông, ria và cung sừng, thành lính du mục. Sheet nào ưng rồi thì dùng chính nó làm tham chiếu cho mọi khung hình sau.
2. **Ô khảm:** GPT Image vẽ vệt cọ thành ô khảm nhỏ. Ở prompt video, bỏ cụm "dry gouache brush texture" và ghi `clean smooth shading, no mosaic texture`.
3. **Vật cứng không được cong:** thẻ tre, bút lông, thước, cán dao, đòn gánh, khung gỗ. Thêm vào prompt: `RIGID OBJECTS RULE: bamboo slips, brushes, rulers, carrying poles and wooden frames are perfectly straight rigid objects; none of them bend, curve or wrap around the body`.
4. **Kiểm giải phẫu khi duyệt:** tai đối xứng, đủ tay chân, năm ngón. Nhân vật cầm đồ nghề tỉ mỉ nên tay sẽ lên hình nhiều; lỗi tay sẽ là lỗi lộ nhất phim.
5. **Sửa một chi tiết thì giữ nguyên prompt cũ** và chỉ thay đúng chỗ đó. Viết lại cả prompt dài từng làm ảnh bị "cartoon" và mất chi tiết.
6. **Chữ trên màn hình** (chữ Nôm, chữ Hán trên thẻ tre, credit): model vẽ chữ sai. Để thẻ tre có vết khắc không đọc được, rồi chèn chữ thật ở bước dựng.
7. **Tỉ lệ:** khi nhiều nhân vật cùng khung, ghi `all figures on the same ground plane at similar distance from camera`. Thiếu câu này, model tự phóng to người đứng trước.

---

## 9. Ảnh tham chiếu nên mang theo

Lấy từ repo game, `docs/art/sheets/`:
- `archer_human.png`: phong cách và trang phục phe người, đạt nhất
- `militia_human.png`: áo vải, dáng người dân thường gần nhất
- `necromancer.png`: dùng nếu cần màu nhấn lạnh và hiệu ứng nét cọ lớn
- `docs/art/trailer/roughcut_frames.jpg`: ánh sáng và bố cục khung hình trailer
