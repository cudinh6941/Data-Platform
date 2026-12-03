# Kịch Bản Thuyết Trình Executive Briefing — PTSC Quảng Ngãi

**Tài liệu trình chiếu:** `PTSC_Data_Platform_Executive_Briefing_Reviewed.pptx` (**14 slide chính + 1 slide Phụ lục = 15 slides**)
**Đối tượng nghe:** Ban Giám đốc & Trưởng các phòng ban PTSC Quảng Ngãi
**Người trình bày:** Ban Dự án CĐS — PTSC Quảng Ngãi
**Thời lượng dự kiến:** ~12–15 phút trình bày + 10 phút hỏi đáp
**Mục tiêu cuộc họp:** Xin Ban Giám đốc thống nhất **4 định hướng chuẩn bị cho Giai đoạn 2A** (chọn hướng đàm phán `L3 Tenant`, giữ kỷ luật `SSOT`, phân công đầu mối Cấp 3–4 và khảo sát trung thực hiện trạng).

---

## MẠCH DẪN XUYÊN SUỐT BÀI TRÌNH BÀY

```text
[S1–S4: ĐẶT VẤN ĐỀ] Tại sao phải làm ngay & hiểu đúng bản chất (không thay phần mềm cũ)
        ↓
[S5–S6: GIẢI PHÁP & CHỦ QUYỀN] Kiến trúc Hybrid giữ dữ liệu ở VN & 5 cơ chế PQN không mất quyền
        ↓
[S7–S10: LỰA CHỌN & PHÂN VAI] Tại sao chọn L3 thay L4 + Ai giữ gì, phòng nào làm việc gì
        ↓
[S11–S13: LỘ TRÌNH & TÀI CHÍNH] 5 bước triển khai + Cơ chế PA3 + Chênh lệch chi phí L3 vs L4
        ↓
[S14: ĐIỀU KIỆN TIÊN QUYẾT & CHỐT] 3 điều kiện tiên quyết & xin Ban Giám đốc định hướng chuẩn bị GĐ2A
        ↓
[S15: PHỤ LỤC THAM KHẢO] Chỉ mở khi Lãnh đạo hỏi sâu về công nghệ hậu phương TCT
```

---

## PHẦN 1 · ĐẶT VẤN ĐỀ & HIỂU ĐÚNG BẢN CHẤT (Slide 1 → 4) ⏱ ~3,5 phút

### Slide 1 — Trang bìa & 4 Trọng tâm buổi báo cáo
**Em nói:**
> "Kính thưa Ban Giám đốc và các anh chị Trưởng phòng ban. Hôm nay Ban Dự án CĐS xin báo cáo **Định hướng triển khai PTSC Data Platform tại PTSC Quảng Ngãi**.
> Buổi báo cáo hôm nay xoay quanh đúng **4 trọng tâm**:
> 1. **Giá trị:** Chấm dứt cảnh ghép Excel thủ công, tiến tới số liệu điều hành tức thời và tin cậy.
> 2. **Chủ quyền:** Dữ liệu nhạy cảm giữ ở trung tâm nội bộ Việt Nam, PQN kiểm duyệt trước khi chia sẻ.
> 3. **Phù hợp:** Kiến nghị đi theo hướng **thuê phân vùng L3**, giữ nguyên các phần mềm đang chạy và không phải mua cụm máy chủ lớn.
> 4. **Hành động:** Xin Ban Giám đốc thống nhất 4 định hướng để PQN chủ động chuẩn bị trước khi Đoàn khảo sát GĐ2A của Tổng công ty vào làm việc."

*➜ Câu dẫn sang Slide 2:* "Trước hết, vì sao việc kết nối nền tảng dữ liệu từ Tổng công ty về đơn vị lại cần làm ở thời điểm này?" *(Bấm `→`)*

---

### Slide 2 — Bối cảnh & Sự cần thiết (`01 · BỐI CẢNH & SỰ CẦN THIẾT`)
**Em nói:**
> "Có **3 lý do** buộc chúng ta phải hành động ngay:
> - Thứ nhất, **Giai đoạn 1 tại Cơ quan TCT đã hình thành xong** nền tảng và bộ chuẩn chung — nhưng dữ liệu gốc từ cảng, cơ khí, dịch vụ kỹ thuật lại phát sinh hằng ngày ở đơn vị như Quảng Ngãi. Nếu không nối xuống đơn vị thì nền tảng TCT mới chỉ dừng ở khối văn phòng.
> - Thứ hai, **yêu cầu quản trị và CĐS Mức 3–5** đòi hỏi số liệu tổng hợp nhanh, chính xác và sẵn sàng cho dự báo — không thể tiếp tục ghép Excel bằng sức người.
> - Thứ ba, **áp lực tuân thủ pháp luật mới (2025–2026)** như Luật Bảo vệ Dữ liệu cá nhân `91/2025` (hiệu lực từ `01/01/2026`), Luật Dữ liệu `60/2024` và Luật An ninh mạng `2025` yêu cầu kiểm soát dữ liệu lương, CCCD, lưu vết truy cập và báo cáo sự cố trong `72 giờ`. Đi chung trên nền tảng TCT giúp PQN tuân thủ đồng bộ thay vì tự mày mò làm lại từ đầu."

*➜ Câu dẫn sang Slide 3:* "Nhìn thẳng vào thực tế vận hành tại PTSC Quảng Ngãi hiện nay, chúng ta đang gặp đúng 3 điểm nghẽn nào?" *(Bấm `→`)*

---

### Slide 3 — 3 Điểm nghẽn thực tế (`02 · VẤN ĐỀ THỰC TẾ`)
**Em nói:**
> "Hiện trạng của PQN có 3 điểm nghẽn rất rõ:
> 1. **Dữ liệu phân mảnh:** Hiện tại PQN đang chạy **4 hệ thống chính rời rạc** (`Fast ERP, MESX, HSEQ, E-Office`), đồng thời cần kiểm kê thêm các file Excel nghiệp vụ, phần mềm cũ và nguồn OT/cân cảng nếu còn vận hành.
> 2. **Báo cáo thủ công:** Toàn PTSC có tới khoảng **310 báo cáo Excel ghép tay**. Mỗi kỳ chốt số gửi Ban Giám đốc hay TCT, các phòng phải xuất file rồi ghép lại — vừa chậm, vừa tốn công đối chiếu, lại khó xem chuỗi lịch sử 5–10 năm.
> 3. **Lệch mã danh mục (`1 → N`):** Cùng một đối tác hay vật tư nhưng mỗi phần mềm đặt một mã khác nhau *(ví dụ minh họa: `NCC-001` bên FAST nhưng là `KH-118` bên MESX)* khiến lãnh đạo rất khó nhìn tổng chi phí hay doanh thu thực."

*➜ Câu dẫn sang Slide 4:* "Khi nghe nói làm Data Platform, nhiều anh chị sẽ lo ngại: liệu có phải bỏ phần mềm đang quen dùng để thay bằng phần mềm mới không? Slide 4 xin làm rõ bản chất này." *(Bấm `→`)*

---

### Slide 4 — Hiểu đúng bản chất & Giá trị (`03 · HIỂU ĐÚNG BẢN CHẤT & GIÁ TRỊ`)
**Em nói:**
> "Xin khẳng định ngay: **Data Platform KHÔNG PHẢI phần mềm tác nghiệp mới và KHÔNG thay thế phần mềm cũ**. Anh chị em vẫn làm việc bình thường trên `Fast ERP, MESX, HSEQ, E-Office` như hằng ngày.
> Data Platform đóng vai trò **kho tổng hợp và trạm trung chuyển ở phía sau**: hút dữ liệu từ các phần mềm, kiểm tra chất lượng, chuẩn hóa mã dùng chung để tạo **một nguồn sự thật duy nhất (`SSOT`)**.
> Khác với ghép Excel rời rạc, mọi con số trên nền tảng đều biết rõ đến từ phòng nào, ngày nào, ai phê duyệt — từ đó mang lại **4 giá trị trực tiếp**: Dashboard điều hành tức thời, bỏ nhập liệu lặp lại, minh bạch trách nhiệm sửa sai tại gốc, và an toàn pháp lý mặc định."

*➜ Câu dẫn sang Slide 5:* "Vậy về mặt tổng thể, dữ liệu của PQN sẽ đi theo con đường nào để vừa có báo cáo thông minh, vừa đảm bảo an toàn trong nước?" *(Bấm `→`)*

---

## PHẦN 2 · KIẾN TRÚC TỔNG THỂ & CHỦ QUYỀN DỮ LIỆU (Slide 5 → 6) ⏱ ~2,5 phút

### Slide 5 — Mô hình tổng thể (Hybrid) (`04 · MÔ HÌNH TỔNG THỂ`)
**Em nói:**
> "TCT lựa chọn mô hình **Hybrid (Kết hợp)**: **giữ 100% dữ liệu gốc, nhạy cảm tại trung tâm nội bộ ở Việt Nam**, chỉ đẩy phần **dữ liệu sạch, đã duyệt** lên đám mây Microsoft Fabric để làm báo cáo Power BI và AI — tránh phải mua phần cứng AI đắt đỏ tại chỗ mà vẫn tuân thủ Luật An ninh mạng và Luật `91/2025`.
>
> Luồng dữ liệu đi qua **3 chặng rất rành mạch**:
> - **Chặng 1 — Tại PQN:** `Fast ERP, MESX, HSEQ, E-Office` giữ nguyên hoạt động; dữ liệu được kéo qua đường truyền riêng mã hóa (`ESB / API / CDC / batch`), **không làm chậm phần mềm đang chạy**.
> - **Chặng 2 — Trung tâm nội bộ tại Việt Nam (On-Premise):** Dữ liệu vào **Phòng đệm riêng của PQN** để kiểm tra và **chỉ đi tiếp khi PQN bấm Duyệt**. Dữ liệu gốc, nhạy cảm giữ 100% tại on-prem, kèm làm sạch, che dữ liệu cá nhân và lưu nhật ký an ninh 24/7.
> - **Chặng 3 — Khai thác & Báo cáo (Cloud Microsoft Fabric):** Chỉ **dữ liệu sạch, đã duyệt** mới đưa lên Power BI và công cụ AI phục vụ lãnh đạo xem mọi nơi đúng thẩm quyền. Đồng thời trung tâm VN **trả ngược bộ mã chuẩn** về PQN."

*➜ Câu dẫn sang Slide 6:* "Nghe đến việc đưa dữ liệu về trung tâm chung của TCT, câu hỏi quan trọng nhất của Ban Giám đốc chắc chắn là: **PQN có bị mất quyền kiểm soát dữ liệu của mình hay không?**" *(Bấm `→`)*

---

### Slide 6 — Chủ quyền & An toàn dữ liệu (`05 · CHỦ QUYỀN & AN TOÀN DỮ LIỆU`)
**Em nói:**
> "Câu trả lời là **KHÔNG**, nhờ **5 cơ chế bảo vệ** thiết kế sẵn trong quy chế và hệ thống của TCT:
> 1. **Không bị lấy tùy ý:** PQN có *Phòng đệm riêng (`Landing Zone`)* — dữ liệu chỉ vào kho dùng chung khi đại diện PQN bấm `Approve`.
> 2. **Không ai xem chéo:** Kho tách biệt từng miền, khóa chặt theo tài khoản định danh và vai trò do PQN phê duyệt.
> 3. **Che thông tin nhạy cảm:** Lương, CCCD, dữ liệu mật được gắn nhãn và che tự động trước khi chia sẻ theo Luật `91/2025`.
> 4. **Mọi truy cập có vết:** Lưu nhật ký an ninh tách riêng từng đơn vị — ai, lúc nào, xem gì, thao tác gì đều có vết.
> 5. **PQN không phải ôm hết:** PQN kiểm soát nguồn và duyệt chất lượng; phần hạ tầng, làm sạch và dựng báo cáo do TCT đảm nhiệm.
> Và quan trọng nhất: **Ban Giám đốc PQN (Chủ quản dữ liệu) giữ quyền kiểm soát tối cao** — có quyền dừng chia sẻ nếu thấy yêu cầu không phù hợp hoặc mất an toàn."

*➜ Câu dẫn sang Slide 7:* "Đã yên tâm về chủ quyền dữ liệu rồi, vậy câu hỏi tiếp theo là: với quy mô đơn vị lớn như PQN (Nhóm 4), chúng ta nên tham gia theo cách nào để vừa hiệu quả vừa không quá tải?" *(Bấm `→`)*

---

## PHẦN 3 · PHƯƠNG ÁN THAM GIA, RANH GIỚI & PHÂN VAI (Slide 7 → 10) ⏱ ~3,5 phút

### Slide 7 — Phương án tham gia (Nhóm 4): L3 Tenant vs L4 Spoke (`06 · PHƯƠNG ÁN THAM GIA`)
**Em nói:**
> "TCT phân 17 đơn vị vào 4 mức `L1–L4`; PQN thuộc **Nhóm 4** (không dùng `L1–L2` vì chúng ta có 3 phần mềm riêng: `Fast ERP, MESX, HSEQ`). Lúc này có 2 lựa chọn để đưa vào bàn đàm phán:
> - **PA1 — `L3 Tenant` (Đề xuất giai đoạn đầu):** PQN thuê một *'phòng dữ liệu riêng có khóa'* trên cụm máy chủ trung tâm TCT. Ta **không phải mua máy chủ mới**, tận dụng thiết bị sẵn có cho kết nối nhẹ, **vừa quân số IT hiện tại** (không trực hệ thống lõi 24/7), mà vẫn giữ nguyên nút duyệt và phân quyền cách ly hoàn toàn.
> - **PA2 — `L4 Spoke` (Dự phòng):** Tự mua cụm máy chủ & lưu trữ riêng tại Quảng Ngãi, kèm bổ sung **4–5 kỹ sư chuyên sâu trực 24/7**.
> Vì sao kiến nghị đi **`L3` trước**? Để **tránh đầu tư lãng phí** khi chưa phát sinh nhu cầu xử lý thời gian thực cường độ cao tại chỗ, **vừa sức nhân sự IT**, và vẫn giữ cửa **nâng cấp linh hoạt lên `L4`** khi rà soát định kỳ hằng năm (đặc biệt sau `2028`). Cấp chính thức sẽ chốt sau khảo sát GĐ2A."

*➜ Câu dẫn sang Slide 8:* "Nếu đi theo hướng `L3 Tenant` này, ranh giới công việc giữa PQN và Tổng công ty sẽ phân chia cụ thể như thế nào?" *(Bấm `→`)*

---

### Slide 8 — Ranh giới vận hành theo hướng L3 (`07 · RANH GIỚI VẬN HÀNH`)
**Em nói:**
> "Ranh giới rất rõ ràng:
> - **Tại PTSC Quảng Ngãi:** Giữ nguyên `Fast ERP, MESX, HSEQ, E-Office` phục vụ SXKD hằng ngày; chỉ cài bộ kết nối nhẹ trên server sẵn có, giữ **quyền phê duyệt đầu vào** tại Phòng đệm, sửa lỗi tại nguồn và nhận lại bộ mã chuẩn + không gian báo cáo BI riêng.
> - **Tại Tổng công ty:** Đảm nhiệm **100% hạ tầng lõi** — cụm máy chủ, sao lưu dự phòng, giám sát ATTT 24/7, trục tích hợp chung, cổng sẵn cho `E-Office`, chuẩn hóa 9 nhóm dữ liệu chủ và Power BI/AI dùng chung.
> Tóm gọn 1 câu: **Với `L3`, PQN không phải ôm gánh nặng phần cứng và trực kỹ thuật 24/7, nhưng vẫn nắm trọn quyền kiểm soát và nhận đầy đủ giá trị báo cáo.**"

*➜ Câu dẫn sang Slide 9:* "Đi cùng với quyền lợi lớn như vậy thì phía PQN cũng cần cam kết đúng những trách nhiệm tương xứng nào?" *(Bấm `→`)*

---

### Slide 9 — Quyền lợi & Trách nhiệm (`08 · QUYỀN LỢI & TRÁCH NHIỆM`)
**Em nói:**
> "Slide 9 đặt lên bàn cân rất thẳng thắn giữa **Quyền lợi** và **Trách nhiệm**:
> - Về **Quyền lợi:** PQN được thừa hưởng nền tảng quy mô Tập đoàn, chấm dứt tình trạng một khách hàng/vật tư nhiều mã giữa các phòng, tuân thủ sẵn khung pháp luật bảo vệ dữ liệu, không gián đoạn SXKD và giữ toàn quyền quyết định ai được xem báo cáo của PQN.
> - Về **Trách nhiệm:** PQN phải cử đủ đầu mối Cấp 3–4; thực hiện kỷ luật **sửa sai tại phần mềm nguồn (`SSOT`)** thay vì sửa tay trên Excel; tuân thủ duyệt và gắn nhãn đúng hạn tại Phòng đệm; minh bạch hiện trạng khi khảo sát và đóng góp chi phí theo phương án chốt ở GĐ2A."

*➜ Câu dẫn sang Slide 10:* "Và để thực hiện các trách nhiệm đó, từng cấp trong PQN — từ Ban Giám đốc, các phòng nghiệp vụ đến Bộ phận CNTT — sẽ vào vai ra sao?" *(Bấm `→`)*

---

### Slide 10 — Phân vai trong đơn vị (`09 · PHÂN VAI TRONG ĐƠN VỊ`)
**Em nói:**
> "Thông điệp quan trọng nhất ở Slide 10 là: **Dữ liệu không phải việc riêng của IT**. Theo Quy chế 5 cấp của TCT, tại PQN chia 3 vai rõ rệt:
> - **Cấp 3 — Chủ quản dữ liệu (Ban Giám đốc PQN):** Quản trị và ra quyết định (không thao tác kỹ thuật) — chốt mô hình tham gia, phê duyệt phân loại dữ liệu nhạy cảm, phân quyền, duyệt khi có xung đột số liệu và nắm nút dừng chia sẻ.
> - **Cấp 4 — Chủ sở hữu nghiệp vụ (Trưởng các phòng TCKT, KH/TM, KT/Vật tư, Sản xuất, HSEQ, VP & Key User):** Đây là lực lượng **cầm trịch nội dung** — thống nhất định nghĩa chỉ tiêu, chuẩn hóa mã khách hàng/vật tư/tài sản, duyệt gói dữ liệu tại Phòng đệm và đối soát báo cáo BI với nguồn nghiệp vụ trước nghiệm thu.
> - **Cấp 4 Kỹ thuật — Cầu nối biên (Bộ phận CNTT PQN):** Giữ kết nối biên an toàn — không trực lõi 24/7; kiểm kê kiến trúc 3 phần mềm riêng (`Fast ERP, MESX, HSEQ`), đo đường truyền, mở quyền chỉ đọc né giờ chốt sổ và phối hợp Cấp 5 TCT khi có sự cố (`72h`)."

*➜ Câu dẫn sang Slide 11:* "Vậy lộ trình triển khai các đầu việc này từ khảo sát đến khi vận hành chính thức sẽ đi qua mấy bước?" *(Bấm `→`)*

---

## PHẦN 4 · LỘ TRÌNH, TÀI CHÍNH & ĐIỀU KIỆN TIÊN QUYẾT (Slide 11 → 14) ⏱ ~4,5 phút

### Slide 11 — Lộ trình triển khai dự kiến (`10 · LỘ TRÌNH TRIỂN KHAI DỰ KIẾN`)
**Em nói:**
> "Lộ trình gồm **5 bước rất cụ thể** từ khảo sát đến vận hành chính thức:
> - **Bước 1 (`GĐ 1` — Chuẩn bị tại PQN):** Cử Lãnh đạo và đầu mối các phòng cho **4 phần mềm** (`Fast ERP, MESX, HSEQ, E-Office`); liệt kê hết file Excel ghép tay và dữ liệu cũ cần giữ; đo đường truyền về TCT và kiểm tra máy chủ sẵn có để có ngay *Hồ sơ hiện trạng PQN*.
> - **Bước 2 (`GĐ 2A` — Khảo sát & Chốt thiết kế):** Thống nhất cách tính chỉ tiêu (doanh thu, tồn kho, an toàn) trên 3 PM riêng; chốt bảng đối chiếu cột, quy chế duyệt tại Phòng đệm và **chốt phương án `L3/L4` cùng cách chia chi phí**.
> - **Bước 3 (`GĐ 2B` — Khớp mã & Cấu hình):** Rà trùng mã vật tư, khách hàng (`Fast ERP ↔ MESX`) theo mã chuẩn TCT — **giữ nguyên mã cũ trên sổ sách cũ, chỉ ghép bảng đối chiếu**; phía TCT cấu hình phân vùng `L3`, nối 4 PM và dựng báo cáo mẫu.
> - **Bước 4 (`GĐ 3` — Chạy thử & Đối soát):** Kéo thử dữ liệu 4 PM lên phân vùng PQN (né giờ chốt sổ); các phòng **đối chiếu `Power BI` khớp `100%` với sổ gốc**; kiểm tra che `CCCD`, lương, hồ sơ `HSEQ` và phân quyền xem.
> - **Bước 5 (`GO-LIVE` — Vận hành chính thức):** Bỏ dần báo cáo Excel ghép tay; hằng ngày duyệt tại Phòng đệm, sai đâu sửa tại phần mềm gốc và rà soát nâng cấp hằng năm với TCT."

*➜ Câu dẫn sang Slide 12:* "Chuyển sang bài toán nguồn lực và tài chính — hiện nay TCT định hướng cơ chế đầu tư kết hợp ra sao?" *(Bấm `→`)*

---

### Slide 12 — Nguồn lực & Cơ chế đầu tư (`11 · NGUỒN LỰC & CƠ CHẾ ĐẦU TƯ`)
**Em nói:**
> "Chi phí triển khai được chia thành **6 nhóm hạng mục**: Hạ tầng (`01`), License nền tảng (`02`), Triển khai Data Platform (`03`), Tích hợp hệ thống (`04`), Thiết kế & làm sạch dữ liệu (`05`), và Đào tạo & vận hành (`06`).
> Cơ chế kiến nghị là **Phương án 3 (Kết hợp)**: TCT đầu tư Hub, nền tảng dùng chung, bản quyền khung và tiêu chuẩn; đơn vị đầu tư hoặc thuê phân vùng và chịu chi phí tích hợp nội bộ theo định mức. **Cơ chế phân bổ cụ thể sẽ chốt tại GĐ2A**."

*➜ Câu dẫn sang Slide 13:* "Để Ban Giám đốc dễ hình dung vì sao Ban Dự án kiến nghị đi `L3` thay vì tự dựng `L4` ngay, Slide 13 tham chiếu mặt bằng giá thị trường hiện nay để đối chiếu 2 phương án." *(Bấm `→`)*

---

### Slide 13 — Tham chiếu chi phí đầu tư: L3 Tenant vs L4 Spoke (`11B · THAM CHIẾU CHI PHÍ ĐẦU TƯ`)
**Em nói:**
> "Nhìn trên bảng tham chiếu thị trường (`2025–2026`), phần việc **tích hợp và làm sạch 4 phần mềm (mục `03–05`) là tương đương nhau** dù chọn `L3` hay `L4`. Điểm tạo ra chênh lệch rất lớn nằm ở **2 khoản**:
> 1. **Hạ tầng phần cứng (`01`):** Đi `L3` thì **0 VNĐ mua cụm máy chủ mới**; còn đi `L4` tự dựng cụm `dHCI 5 node` tiêu chuẩn doanh nghiệp tại Quảng Ngãi, giá thị trường sau chiết khấu khoảng **3,8 – 8,9 tỷ VNĐ** (chưa tính license ảo hóa).
> 2. **Nhân sự & Vận hành hằng năm (`06`):** Đi `L3` vừa quân số IT hiện tại; còn đi `L4` cần **4–5 kỹ sư trực 24/7**, quỹ lương tham chiếu cộng chi phí phòng máy khoảng **1,8 – 3,0 tỷ VNĐ/năm**.
> Cộng cả 2 khoản này, chọn **`L3 Tenant` ở giai đoạn đầu giúp PQN tránh ngay khoảng 5,6 – 12 tỷ VNĐ chi phí đầu tư và vận hành năm đầu**, trong khi vẫn giữ nguyên quyền kiểm soát dữ liệu. Xin lưu ý đây là khái toán tham chiếu thị trường, không thay thế báo giá/định mức chính thức của TCT tại GĐ2A."

*➜ Câu dẫn sang Slide 14:* "Cuối cùng, để triển khai thuận lợi mà không gây gánh nặng, PQN cần chuẩn bị 3 điều kiện tiên quyết nào ngay sau cuộc họp hôm nay?" *(Bấm `→`)*

---

### Slide 14 — 3 Điều kiện tiên quyết (`12 · ĐIỀU KIỆN TIÊN QUYẾT`)
**Em nói:**
> "Để triển khai thuận lợi, chúng em đề xuất **3 điều kiện tiên quyết**:
> 1. **Nhân sự đầu mối đủ (`Hệ thống × Đầu mối`):** Bố trí 01 lãnh đạo Ban Giám đốc làm Chủ quản dữ liệu Cấp 3, cùng đầu mối Data Steward, nghiệp vụ, Key User và IT Cấp 4 cho từng hệ thống nguồn — **bố trí trên biên chế hiện hữu theo hướng L3, không tuyển ồ ạt**.
> 2. **Nguyên tắc 1 nguồn dữ liệu (`SSOT`):** Sửa sai tại phần mềm gốc (`Fast ERP, MESX, HSEQ`), không sửa tay ngoài Excel; chốt rõ nguồn tin cậy (vật tư & khách hàng giữa `Fast ERP` và `MESX` lấy hệ nào làm gốc) và đưa chất lượng dữ liệu vào tiêu chí đánh giá hoàn thành nhiệm vụ (`KPI`).
> 3. **Khảo sát trung thực & rà kỹ (`Chống bỏ sót`):** Kê khai đầy đủ file Excel quan trọng, phần mềm cũ và thiết bị OT/cân cảng nếu còn dùng; đo kiểm sớm hạ tầng máy chủ và đường truyền biên trước GĐ2A. Đồng thời PQN không làm từ con số 0 vì hành lang tiêu chuẩn, hồ sơ Luật `91/2025` mẫu và kịch bản ứng cứu `72h` đều do TCT ban hành đồng bộ.
>
> Trên cơ sở đó, Ban Dự án kính trình Ban Giám đốc xem xét thống nhất **4 định hướng chuẩn bị** đã nêu ở đầu buổi: **(1)** chủ trương đàm phán hướng `L3 Tenant`, **(2)** phân công đầu mối Cấp 3–4 cho 4 hệ thống nguồn, **(3)** cho phép kiểm kê hiện trạng & hạ tầng biên trước GĐ2A, và **(4)** giữ kỷ luật `SSOT` sửa dữ liệu tại phần mềm gốc. Em xin kết thúc phần trình bày và kính mời Ban Giám đốc cùng các anh chị cho ý kiến chỉ đạo ạ."

---

## PHỤ LỤC THAM KHẢO (Slide 15 — Chỉ mở khi Ban Giám đốc hỏi sâu)

- **Slide 15 (`PHỤ LỤC THAM KHẢO · HỒ SƠ TCT`):** Dùng khi Lãnh đạo hỏi *"Nền tảng TCT đã có gì thật rồi, công nghệ phía sau ra sao?"* → Nhấn mạnh GĐ1 tại CQ TCT đã kết nối `8 phần mềm nguồn, 35 quy trình liên phòng ban, 50 API chuẩn` *(theo tài liệu Hội thảo)*; kiến trúc Hybrid kết hợp On-prem với Microsoft Fabric/OneLake; công nghệ mở `ESB, Lakehouse Iceberg/Parquet, Trino/Flink/Spark, dbt/Great Expectations`; bảo mật `Landing Zone, Purview/catalog, IAM/SSO/RBAC/ABAC, Audit Log, SIEM`; `MDM Hub` quản lý `9 domain`; và nguyên tắc mở rộng `Hub tại TCT · Tenant L3 · Spoke L4`.

---

## BỘ CÂU HỎI DỰ PHÒNG (Q&A) KHI BAN GIÁM ĐỐC & TRƯỞNG PHÒNG HỎI

1. **Hỏi: "Sao Slide 12 nói ngân sách chốt tại GĐ2A mà Slide 13 lại đưa con số 5,6 – 12 tỷ?"**
   - **Trả lời:** "Dạ, Slide 12 nói đúng nguyên tắc là **không đưa số dự toán nội bộ của TCT khi GĐ2A chưa chốt**. Còn Slide 13 là **giá tham chiếu thị trường** của cụm phần cứng `dHCI` và lương kỹ sư IT tại Việt Nam để Ban Giám đốc thấy rõ quy mô chi phí nếu PQN tự dựng trạm riêng (`L4`), từ đó có cơ sở vững chắc để đàm phán phương án `L3` ở GĐ2A."
2. **Hỏi: "Đi L3 thì dữ liệu đưa về Hub TCT, lỡ phòng khác hoặc đơn vị khác xem mất dữ liệu nhạy cảm của PQN thì sao?"**
   - **Trả lời:** "Dạ không ạ. Trên Hub TCT, PQN có **Phòng đệm riêng (`Landing Zone`)** và kho tách biệt hoàn toàn. Dữ liệu chỉ đi tiếp khi **đầu mối PQN bấm Duyệt**, các cột nhạy cảm như lương, CCCD được che tự động, và **Ban Giám đốc PQN nắm nút dừng chia sẻ** bất kỳ lúc nào."
3. **Hỏi: "Các phòng nghiệp vụ đang bận SXKD, giờ thêm việc duyệt dữ liệu tại Phòng đệm có bị quá tải không?"**
   - **Trả lời:** "Dạ ban đầu ở GĐ 2B sẽ mất công phối hợp rà trùng mã và thống nhất định nghĩa chỉ tiêu một lần. Nhưng khi đã chạy ổn định, hệ thống kiểm tra tự động hết, Key User chỉ xử lý ngoại lệ khi có cảnh báo lỗi — đổi lại các phòng **bỏ được cảnh xuất và ghép tay hàng chục file Excel** mỗi cuối tháng."
4. **Hỏi: "Nếu sau này PQN mở rộng cảng, dữ liệu cân/IoT tăng vọt mà L3 không đáp ứng kịp thì có bị kẹt luôn ở L3 không?"**
   - **Trả lời:** "Dạ không bị kẹt ạ. Theo quy chế TCT, cấp độ tham gia được **rà soát định kỳ hằng năm (đặc biệt sau 2028)**. Khi PQN đủ 4 điều kiện về lưu lượng realtime/OT và đội ngũ vận hành, ta hoàn toàn nâng cấp chuyển tiếp từ `L3` lên `L4` mà không phải làm lại từ đầu phần chuẩn hóa dữ liệu."
