# Sâu Sách Sửa Sai
### Game Design Document · Bản portfolio · Tuấn (TuanNor) · TTLG · 12/2026

> Tổng hợp từ bộ GDD của dự án (khoảng 25 hệ thống, cùng tài liệu UX, cốt truyện và art bible). Bản này giữ lại các quyết định có tính cấu trúc và lý do đằng sau chúng.

---

## 1. Định vị

| | |
|---|---|
| **High concept** | Action 2D góc trên xuống, nơi vũ khí là quyền sửa chữ |
| **Thể loại** | Action top-down × giải đố chữ |
| **Nền tảng** | PC (Windows), Unity 6 (2D URP) |
| **Đối tượng** | Người chơi Việt 16–35, mid-core |
| **Phạm vi** | 10 chương. Demo v0.1: màn tập + Tấm Cám, Cây Khế, Thạch Sanh |
| **Tham chiếu** | *Baba Is You*, *Hades*, *Undertale* |

**Player fantasy.** Bạn là sinh vật nhỏ bé nhất thư viện, nhưng có quyền mà nhân vật cổ tích không có: sửa lại câu chữ đã viết nên số phận họ. Cảm giác cần đạt khi thắng: *"câu của mày, luật của tao."*

---

## 2. Pillars và anti-pillars

| Pillar | Quy tắc quyết định |
|---|---|
| **Chữ là luật** | Giữa một cơ chế bằng chỉ số và một cơ chế bằng chữ, chọn chữ |
| **Hiểu trong 3 giây** | Giữa câu hay mà dài và câu ngắn kém ý hơn, chọn câu ngắn |
| **Một chữ, nhiều nghĩa** | Giữa thêm chữ mới và thêm cách dùng cho chữ cũ, chọn cách dùng mới |
| **Cổ tích lệch nhịp** | Bẻ lệch chi tiết, nhưng người chơi vẫn phải nhận ra truyện gốc |

**Anti-pillars:** không hệ chỉ số RPG phức tạp; không ghép câu tự do kiểu *Scribblenauts*; không cắt cảnh hay lồng tiếng dài; không chế giễu truyện gốc.

Anti-pillar được dùng như bộ lọc ngang hàng với pillar: một đề xuất có thể hay, nhưng chạm vào một trong bốn điều trên thì không vào game.

---

## 3. Core loop

| Nhịp | Thời lượng | Hành động |
|---|---|---|
| Khoảnh khắc | 30 giây | Đọc → (Đọc Chậm) → chém chữ → nhặt → ném hoặc chèn |
| Trang | 5–15 phút | Lời dẫn ở mép trang đặt luật của phòng ("Cây cầu đã sập"); sửa lời dẫn hoặc hạ địch để lật trang |
| Chương | 30–60 phút | Chuỗi trang đánh xen trang đố → trùm → trang kết chọn 1 trong 3 kết |
| Cả game | 2–4 giờ+ | Phục hồi thư viện, mở cây kỹ năng, giải mã dòng nguyền |

**Nhịp độ:** trang đố yên được xen giữa trang đánh, và không bao giờ hai trang đố liền nhau. Người chơi luân phiên giữa *phản xạ* và *suy nghĩ*.

---

## 4. Hệ thống cốt lõi

### 4.1 Ngữ pháp sáu ô
Mọi câu trong game theo một khuôn: `[Chủ thể] [Phủ định?] [Thời?] [Hành động] [Đối tượng] [Bổ ngữ?]`, tối đa 6 chữ. Khi bị cắt, câu được đọc lại theo luật đầu tiên khớp:

| Luật | Điều kiện | Kết quả |
|---|---|---|
| R1 | Mất Hành động | **Tan**: câu vô hại |
| R2 | Còn Phủ định | **Bị phủ nhận**: "Cổng không mở" giữ cổng đóng |
| R3 | Mất Chủ thể | **Vô chủ**: câu vỡ thành chữ bay theo hướng Mọt nhắm |
| R4 | Mất Đối tượng | **Phản chú**: câu quay về kẻ nói |
| R5 | Còn lại | **Bình thường** |

**Vì sao chọn một khuôn cố định thay vì phân tích câu tự do:** người chơi phải đoán được kết quả *trước khi chém*. Năm luật, một thứ tự ưu tiên, không ngoại lệ. Đây là điều kiện để giữ "Hiểu trong 3 giây" khi combat diễn ra nhanh.

**Ví dụ, trùm Cây Khế:** *"Ta sẽ ném ba hòn vàng ngươi"*

| Cắt | Kết quả | Vai trò thiết kế |
|---|---|---|
| "ngươi" | Phản chú, ba hòn vàng về trùm | Lời giải chính |
| "ba hòn vàng" | Còn một hòn | Lời giải phòng thủ |
| "ném" | Câu tan, nhặt "ném" dùng lại | Lời giải tài nguyên |
| "sẽ" | Câu bay nhanh gấp 2,5 | Bẫy: thưởng cho người đọc kỹ |
| "Ta" | Câu vô chủ | Lời giải sáng tạo |

**Mở rộng có kiểm soát:** mỗi chương thêm đúng **một** luật chữ mới (phủ định, biến hình, liên từ "và", tính từ đổi môi trường, LỚN/NHỎ, thời hạn "sắp"). Chương là đơn vị dạy luật.

### 4.2 Chém chữ
Nhát bút mở vùng quạt về phía con trỏ, cắt **một chữ gần con trỏ nhất** trong mỗi câu và gây sát thương lên thân địch trong vùng. Bắn mực cắt chữ ở xa, tốn Mực.

**Sửa sau playtest:** bản đầu cho cảm giác "nhìn như trúng mà trượt" và hay cắt nhầm chữ. Lời giải: đầu bút là con trỏ, **một chữ mỗi nhát**, chữ sắp bị cắt có viền sáng. Độ chính xác của input phải tương xứng với độ chính xác mà cơ chế đòi hỏi.

**Chữ cứng dần:** "Ta" và "ngươi" cần thêm nhát chém mỗi lần bị cắt lại trong cùng trang. Lý do: một chữ vừa dễ phản chú vừa mạnh ("ngươi") làm người chơi bỏ qua mọi chữ khác, vô hiệu hóa pillar "Một chữ, nhiều nghĩa".

### 4.3 Đọc Chậm và Mực
Giữ chuột phải: thời gian còn 25%, khe chèn sáng lên. Bể Mực 100: tiêu 40/giây khi Đọc Chậm, hồi 5/giây khi không giữ, **+15 mỗi chữ chém trúng**; đầy lại khi sang trang.

**Ý đồ:** Đọc Chậm là van giảm độ khó cho người đọc chậm, và đồng thời là thước đo tiến bộ: người giỏi dùng nó ít dần. Việc chém trúng nạp Mực tạo vòng phản hồi tích cực cho người chơi chủ động.

### 4.4 Kho chữ, ném, chèn
Chữ cắt ra vào kho có giới hạn ô; ném vào địch (hiệu ứng theo màu chữ) hoặc chèn vào khe khi Đọc Chậm.

**Quyết định:** kho chữ là túi chiến thuật **trong phạm vi một trang**, không mang qua truyện. Concept ban đầu dự kiến người chơi sẽ tích chữ mạnh để dành cho trùm; động lực đó bị bỏ vì các hệ thống còn lại không hỗ trợ nó (trùm tự cung cấp chữ, kho trở về trạng thái lúc vào trang). Kho theo trang giữ cho việc dùng chữ diễn ra ngay trong combat.

### 4.5 Câu đố chữ
Câu cố định trên đồ vật có khe trống hoặc chữ sai. Chữ lấy bằng cách **cắt từ câu khác trên cùng trang**, nên mỗi lần lấy chữ đều làm câu kia đổi nghĩa. Lời giải đúng thay đổi thế giới: cửa mở, nước rút, quả thị hóa cô Tấm.

**Lý do bổ sung:** playtest cho thấy chỉ có combat thì nhàm sau vài trang. Câu đố dùng lại đúng bộ cơ chế chữ, nên không tăng chi phí học.

### 4.6 Cây kỹ năng
- Hạ quái rơi Giọt Mực Sổ; mở nút ở thư viện hoặc đầu trang, không mở giữa trận.
- 4 nhánh (Chém, Mực, Né, Thân), 16 nút, **chỉ tăng chỉ số** (hồi chiêu, tốc đánh, tầm mực, số lần né, máu tối đa).
- Mỗi chương dạy một kỹ năng; trùm cuối chương kiểm tra đúng kỹ năng đó, nhưng **vẫn thắng được khi không mở nút nào**. Cây kỹ năng giảm độ khó, không phải điều kiện qua màn.
- Mỗi mốc mở nút làm lộ thêm một mảnh dòng nguyền: tiến triển gameplay và tiến triển truyện đi cùng một kênh.

---

## 5. Thiết kế trùm

Trùm niệm một **câu đặc trưng** mạnh gấp ba câu thường. Người chơi thắng bằng cách bẻ chính câu đó. Trùm có nhiều pha; từ pha 2, chữ bay của trùm được báo trước 1 giây, chém kịp thì vỡ và Mọt nhặt được chữ.

**Nguyên tắc:** khoảnh khắc cuối của trận trùm **không phải đòn kết liễu mà là một quyết định** ở trang kết. Combat dẫn tới lựa chọn, không thay thế lựa chọn.

| Chương | Trùm | Kỹ năng được kiểm tra |
|---|---|---|
| 0 · Trang nháp | Bù nhìn | Thao tác cơ bản |
| 1 · Tấm Cám | Mụ dì ghẻ | Chém và dùng chữ |
| 2 · Cây Khế | Người anh tham lam | Mực bắn xa |
| 3 · Thạch Sanh | Chằn tinh | Né, né áp sát |
| 4–9 | Phú ông · Hai cô chị · Chúa giặc Ân · Ngư Tinh · Ngọc Hoàng · Sơn Tinh + Thủy Tinh | Tổng hợp |
| 10 · Nhà Biên Tập | Mọt già → Quan tham | Mọi kỹ năng |

---

## 6. Cốt truyện và hệ thống kết

**Mạch chính.** Quan tham cướp bút thần, trộm sổ Nam Tào, sửa số mệnh để kẻ tham thoát tội. Hắn xé trang số mệnh của chính mình và viết lên đó một dòng nguyền. Mọt gặm phải trang ấy. Dòng nguyền nằm *trong bụng* Mọt nên không chém được, và chỉ lộ dần qua cây kỹ năng.

**Ba kết mỗi chương.** Câu kết có một chữ nét nâu do Nhà Biên Tập (một con mọt già bị quan tham lợi dụng) viết hiền truyện đi.

| Kết | Thao tác |
|---|---|
| Kết Gốc | Trả câu về đúng chữ dân gian |
| Kết Biên Tập | Giữ chữ của Nhà Biên Tập |
| Kết Của Bạn | Sửa theo cách thứ ba |

Cuối chương có trang **kể lại truyện**, nửa tranh nửa chữ, phần bị người chơi thay đổi in màu đỏ, để người chơi *thấy* hệ quả của mình. Lập trường qua các chương quyết lời thoại của mọt già ở trận cuối. Ba kết cuối game: **Trả bút**, **Giữ bút**, **Xé dòng số phận**. Không kết nào được đóng khung là "đúng".

---

## 7. FTUE

- Thao tác được dạy ở **2 trang tập** trước chương đầu, bỏ qua được. Bổ sung sau playtest vì người học chậm theo không kịp khi dạy lồng trong chương.
- Lời dạy là **chữ in trên trang giấy**, không phải bảng hướng dẫn: tối đa 10 chữ, một dòng mỗi lúc, tự phai khi người chơi làm được. Phím hiển thị theo bảng phím người chơi đã đổi.
- **Thất bại có thông tin:** chết thì làm lại đầu trang, câu chú đánh trúng hiện đầy đủ để người chơi hiểu vì sao.

---

## 8. Art và audio direction

- **Luật một dòng:** *mọi thứ trông như in từ ván gỗ lên giấy dó; chỗ nào bị cháy thì giấy xém và mực loang.*
- Chữ gameplay dùng phông thư pháp; chữ bị chém rách đôi kèm tiếng xé giấy.
- Kẻ địch và trùm vẽ theo tranh Đông Hồ; trùm lấy cảm hứng rối bóng.
- Giao diện là một cuốn sách truyện mở; thoại hiện bằng bóng chữ trên đầu nhân vật, cảm xúc biểu đạt qua dấu câu thay cho lồng tiếng.
- Nhạc: mỗi chương 1–2 nhạc cụ Việt dẫn dắt, nhạc cụ thế giới làm nền; nhạc trùm theo hướng rock giao hưởng, chuyển bài ở pha cuối.

---

## 9. Quy trình thiết kế

- Mỗi hệ thống có tài liệu riêng theo cùng một khung: tóm tắt, player fantasy, luật, công thức, trường hợp biên, phụ thuộc, thông số chỉnh, tiêu chí nghiệm thu.
- Mọi quyết định được ghi kèm ngày và lý do; khi một quyết định thay đổi, các tài liệu phụ thuộc được cập nhật theo.
- Các vòng kiểm tra chéo giữa tài liệu được chạy trước khi đưa vào sản xuất.

| Tín hiệu từ playtest | Quyết định |
|---|---|
| Chém "nhìn như trúng mà trượt", cắt nhầm chữ | Một chữ mỗi nhát, đầu bút là con trỏ, viền chữ mục tiêu |
| Một chữ áp đảo ("ngươi") | Chữ cứng dần khi bị cắt lặp lại |
| Chỉ có combat thì nhàm | Câu đố chèn chữ xen giữa |
| Người học chậm không theo kịp | Tách 2 trang tập riêng |
