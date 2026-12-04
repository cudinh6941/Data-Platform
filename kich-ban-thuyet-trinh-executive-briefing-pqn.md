# Kịch Bản Thuyết Trình Executive Briefing — PTSC Quảng Ngãi

**Tài liệu trình chiếu:** `PTSC_Data_Platform_Executive_Briefing_Reviewed.pptx` (15 slide chính + 3 slide Phụ lục)
**Đối tượng nghe:** Ban Giám đốc & Trưởng các phòng ban PTSC Quảng Ngãi
**Người trình bày:** Ban Dự án CĐS — PTSC Quảng Ngãi
**Thời lượng dự kiến:** ~15–18 phút trình bày + 10 phút hỏi đáp
**Mục tiêu cuộc họp:** Xin Ban Giám đốc thống nhất **4 định hướng chuẩn bị cho Giai đoạn 2A** (chọn hướng đàm phán `L3 Tenant`, giữ kỷ luật `SSOT`, phân công đầu mối Cấp 3–4 và khảo sát trung thực hiện trạng).

---

## MẠCH DẪN XUYÊN SUỐT BÀI TRÌNH BÀY

```text
[S1–S5: ĐẶT VẤN ĐỀ] Tại sao phải làm ngay & hiểu đúng bản chất (không thay phần mềm cũ)
        ↓
[S6–S7: GIẢI PHÁP & CHỦ QUYỀN] Kiến trúc Hybrid giữ dữ liệu ở VN & 5 cơ chế PQN không mất quyền
        ↓
[S8–S11: LỰA CHỌN & PHÂN VAI] Tại sao chọn L3 thay L4 + Ai giữ gì, phòng nào làm việc gì
        ↓
[S12–S14: LỘ TRÌNH & TÀI CHÍNH] 5 bước triển khai + Cơ chế PA3 + Chênh lệch chi phí L3 vs L4
        ↓
[S15: CHỐT HÀNH ĐỘNG] 3 điều kiện tiên quyết & 4 nội dung xin Ban Giám đốc thông qua hôm nay
```

---

## PHẦN 1 · ĐẶT VẤN ĐỀ & HIỂU ĐÚNG BẢN CHẤT (Slide 1 → 5) ⏱ ~4 phút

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

### Slide 2 — Bối cảnh & Sự cần thiết
**Em nói:**
> "Có **3 lý do** buộc chúng ta phải hành động ngay:
> - Thứ nhất, **Giai đoạn 1 tại Cơ quan TCT đã hình thành xong** nền tảng và bộ chuẩn chung — nhưng dữ liệu gốc từ cảng, cơ khí, dịch vụ kỹ thuật lại phát sinh hằng ngày ở đơn vị như Quảng Ngãi. Nếu không nối xuống đơn vị thì nền tảng TCT mới chỉ dừng ở khối văn phòng.
> - Thứ hai, **yêu cầu quản trị và CĐS Mức 3–5** đòi hỏi số liệu tổng hợp nhanh, chính xác và sẵn sàng cho dự báo — không thể tiếp tục ghép Excel bằng sức người.
> - Thứ ba, **áp lực tuân thủ pháp luật mới (2025–2026)** như Luật Bảo vệ Dữ liệu cá nhân `91/2025` (hiệu lực từ `01/01/2026`), Luật Dữ liệu `60/2024` và Luật An ninh mạng `2025` yêu cầu kiểm soát dữ liệu lương, CCCD, lưu vết truy cập và báo cáo sự cố trong `72 giờ`. Đi chung trên nền tảng TCT giúp PQN tuân thủ đồng bộ thay vì tự mày mò làm lại từ đầu."

*➜ Câu dẫn sang Slide 3:* "Tuy nhiên, trước khi đi vào bài toán nội bộ của PQN, em xin báo cáo thẳng **tiến độ thực tế hiện nay trên Tổng công ty đang tới đâu**, để Ban Giám đốc nắm đúng bối cảnh mà quyết định." *(Bấm `→`)*

---

### Slide 3 — Bức tranh hiện tại TCT & Vị trí của PQN (Cập nhật 12/2026)
**Em nói:**
> "Theo cập nhật mới nhất của Taskforce CĐS TCT và kế hoạch `PDT27`, bức tranh hiện tại gồm **3 điểm cốt lõi**:
> 1. **Tiến độ thật tại TCT (`12/2026`):** Phần lõi Cơ quan TCT (`Combo 1`) đang ở giai đoạn thiết kế (`12/2026`), tới **đầu `03/2027` mới Go-live tích hợp ESB**. Còn lớp hạ tầng **`Multi-tenant`** cho khối đơn vị mở rộng hiện **đang mô phỏng để trình A. Hùng duyệt (họp BCĐ `07/12`)** và **đang deal giá sỉ**; bộ chuẩn tích hợp, gán nhãn `ISO 27001` và Master Data dùng chung cũng đang hoàn thiện bản V1 (`15/12` review Sổ tay CĐS).
> 2. **Vị trí của PQN:** TCT chỉ mua tập trung `Combo 1` cho `6 Chi nhánh`. PQN thuộc **`Combo 2`** (giữ `Fast ERP, MESX, HSEQ`, dùng chung `E-Office` và nối `Data Platform`), **tự mua sắm theo giá sỉ TCT deal**. Trong tháng `12/2026` này phải đăng ký chọn **Nhóm 2** (mua xong trước `05/2027`, khá gấp thủ tục) hay **Nhóm 3** (mua từ `30/06/2027`, Go-live `09–12/2027` — **khuyến nghị cho PQN** để an toàn thủ tục và học kinh nghiệm Nhóm 1–2).
> 3. **Việc PQN cần làm ngay:** Bám sát đợt *deal giá sỉ* và góp ý chuẩn cùng TCT trong tháng 12, đồng thời chốt đăng ký `Combo 2 + L3 Tenant + Nhóm 3` và rà sẵn 5 phần mềm nội bộ."

*➜ Câu dẫn sang Slide 4:* "Đó là bối cảnh chung từ Tổng công ty. Còn nhìn thẳng vào thực tế vận hành tại PQN hiện nay, chúng ta đang gặp đúng 3 điểm nghẽn nào?" *(Bấm `→`)*

---

### Slide 4 — 3 Điểm nghẽn thực tế
**Em nói:**
> "Hiện trạng của PQN có 3 điểm nghẽn rất rõ:
> 1. **Dữ liệu phân mảnh:** Chúng ta đang chạy **5 hệ thống rời rạc** (`FAST ERP, MESX, HSEQ, Cảng, E-Office`), chưa kể các file Excel nghiệp vụ và trạm cân/OT nếu còn dùng riêng lẻ.
> 2. **Báo cáo thủ công:** Toàn PTSC có tới khoảng **310 báo cáo Excel ghép tay**. Mỗi kỳ chốt số gửi Ban Giám đốc hay TCT, các phòng phải xuất file rồi ghép lại — vừa chậm, vừa tốn công đối chiếu, lại khó xem chuỗi lịch sử 5–10 năm.
> 3. **Lệch mã danh mục (`1 → N`):** Cùng một đối tác hay vật tư nhưng mỗi phần mềm đặt một mã khác nhau *(ví dụ minh họa: `NCC-001` bên FAST nhưng là `KH-118` bên MESX)* khiến lãnh đạo rất khó nhìn tổng chi phí hay doanh thu thực."

*➜ Câu dẫn sang Slide 5:* "Khi nghe nói làm Data Platform, nhiều anh chị sẽ lo ngại: liệu có phải bỏ phần mềm đang quen dùng để thay bằng phần mềm mới không? Slide 5 xin làm rõ bản chất này." *(Bấm `→`)*

---

### Slide 5 — Hiểu đúng bản chất & Giá trị
**Em nói:**
> "Xin khẳng định ngay: **Data Platform KHÔNG PHẢI phần mềm tác nghiệp mới và KHÔNG thay thế phần mềm cũ**. Anh chị em vẫn làm việc bình thường trên `FAST ERP, MESX, HSEQ, Cảng, E-Office` như hằng ngày.
> Data Platform đóng vai trò **kho tổng hợp và trạm trung chuyển ở phía sau**: hút dữ liệu từ các phần mềm, kiểm tra chất lượng, chuẩn hóa mã dùng chung để tạo **một nguồn sự thật duy nhất (`SSOT`)**.
> Khác với ghép Excel rời rạc, mọi con số trên nền tảng đều biết rõ đến từ phòng nào, ngày nào, ai phê duyệt — từ đó mang lại **4 giá trị trực tiếp**: Dashboard điều hành tức thời, bỏ nhập liệu lặp lại, minh bạch trách nhiệm sửa sai tại gốc, và an toàn pháp lý mặc định."

*➜ Câu dẫn sang Slide 6:* "Vậy về mặt tổng thể, dữ liệu của PQN sẽ đi theo con đường nào để vừa có báo cáo thông minh, vừa đảm bảo an toàn trong nước?" *(Bấm `→`)*

---

## PHẦN 2 · KIẾN TRÚC TỔNG THỂ & CHỦ QUYỀN DỮ LIỆU (Slide 6 → 6) ⏱ ~3 phút

### Slide 6 — Mô hình tổng thể (Hybrid)
**Em nói:**
> "Để hình dung chữ **Hybrid**, hiện nay trên thế giới có **3 cách dựng kho dữ liệu**:
> 1. **Đặt 100% tại chỗ (`On-Premises`):** Toàn bộ máy chủ đặt trong phòng máy nội bộ — rất an toàn nhưng muốn làm báo cáo thông minh hay AI thì phải tự mua máy chủ AI rất đắt đỏ và tự nuôi đội vận hành lớn.
> 2. **Đưa 100% lên đám mây (`Cloud`):** Nhẹ khâu đầu tư phần cứng và tận dụng ngay AI của Microsoft — nhưng đẩy toàn bộ dữ liệu gốc nhạy cảm như lương, CCCD ra ngoài sẽ vướng quy định giữ dữ liệu trong nước của Luật An ninh mạng và Luật `91/2025`.
> 3. **Mô hình Kết hợp (`Hybrid` — Cách TCT chọn):** Lấy **ưu điểm của cả hai** — **giữ 100% dữ liệu gốc, nhạy cảm trong nước**, chỉ đẩy phần **dữ liệu sạch, đã duyệt** lên đám mây Microsoft để làm báo cáo và AI.
>
> Cụ thể, luồng dữ liệu đi qua **3 chặng rất rành mạch**:
> - **Chặng 1 — Tại PQN:** 5 phần mềm nguồn giữ nguyên hoạt động; dữ liệu được kéo qua đường truyền riêng mã hóa bằng cơ chế an toàn, **không làm chậm phần mềm đang chạy**.
> - **Chặng 2 — Trung tâm nội bộ tại Việt Nam (On-Premise):** Dữ liệu vào **Phòng đệm riêng của PQN** để kiểm tra và **chỉ đi tiếp khi PQN bấm Duyệt**. Dữ liệu gốc, nhạy cảm giữ 100% tại trung tâm trong nước, kèm làm sạch, che dữ liệu cá nhân và lưu nhật ký an ninh 24/7.
> - **Chặng 3 — Khai thác & Báo cáo (Cloud Microsoft Fabric):** Chỉ **dữ liệu sạch, đã duyệt** mới đưa lên Power BI và công cụ AI phục vụ lãnh đạo xem mọi nơi theo đúng thẩm quyền. Đồng thời mã chuẩn hóa được **trả ngược** về để các phần mềm tại PQN đồng bộ theo."

*➜ Câu dẫn sang Slide 7:* "Nghe đến việc đưa dữ liệu về trung tâm chung của TCT, câu hỏi quan trọng nhất của Ban Giám đốc chắc chắn là: **PQN có bị mất quyền kiểm soát dữ liệu của mình hay không?**" *(Bấm `→`)*

---

### Slide 7 — Chủ quyền & An toàn dữ liệu
**Em nói:**
> "Câu trả lời là **KHÔNG**, nhờ **5 cơ chế bảo vệ** thiết kế sẵn trong quy chế và hệ thống của TCT:
> 1. **Không bị lấy tùy ý:** PQN có *Phòng đệm riêng (`Landing Zone`)* — dữ liệu chỉ vào kho dùng chung khi đại diện PQN bấm `Approve`.
> 2. **Không ai xem chéo:** Kho tách biệt từng đơn vị, khóa chặt theo tài khoản định danh và phân quyền do PQN phê duyệt.
> 3. **Che thông tin nhạy cảm:** Lương, CCCD, dữ liệu mật được gắn nhãn và che tự động trước khi chia sẻ theo Luật `91/2025`.
> 4. **Mọi truy cập có vết:** Lưu nhật ký an ninh riêng từng đơn vị — ai xem gì, lúc nào đều có vết.
> 5. **PQN không phải ôm hết:** PQN kiểm soát nguồn và duyệt chất lượng; phần hạ tầng nặng, làm sạch và dựng báo cáo do TCT gánh.
> Và quan trọng nhất: **Ban Giám đốc PQN (Chủ quản dữ liệu Cấp 3) giữ quyền kiểm soát tối cao** — có quyền dừng chia sẻ nếu thấy yêu cầu không phù hợp hoặc mất an toàn."

*➜ Câu dẫn sang Slide 8:* "Đã yên tâm về chủ quyền dữ liệu rồi, vậy câu hỏi tiếp theo là: với quy mô đơn vị lớn như PQN (Nhóm 4), chúng ta nên tham gia theo cách nào để vừa hiệu quả vừa không quá tải?" *(Bấm `→`)*

---

## PHẦN 3 · PHƯƠNG ÁN THAM GIA, RANH GIỚI & PHÂN VAI (Slide 8 → 10) ⏱ ~4 phút

### Slide 8 — Phương án tham gia (Nhóm 4): L3 Tenant vs L4 Spoke
**Em nói:**
> "TCT phân 17 đơn vị vào 4 mức `L1–L4`; PQN thuộc **Nhóm 4** (không dùng `L1–L2` vì chúng ta có 3 phần mềm riêng: `Fast ERP, MESX, HSEQ`). Lúc này có 2 lựa chọn để đưa vào đàm phán:
> - **Phương án 1 (`L3 Tenant` — Kiến nghị giai đoạn đầu):** PQN thuê một *'phòng dữ liệu riêng có khóa'* trên cụm máy chủ trung tâm TCT. Ta **không phải mua cụm máy chủ mới**, tận dụng thiết bị sẵn có cho kết nối nhẹ, **vừa quân số IT hiện tại** (không phải trực lõi 24/7), mà vẫn giữ nguyên nút duyệt và cách ly dữ liệu hoàn toàn.
> - **Phương án 2 (`L4 Spoke` — Dự phòng):** Tự mua cụm máy chủ & lưu trữ riêng tại Quảng Ngãi, kèm bổ sung **4–5 kỹ sư chuyên sâu trực 24/7**.
> Vì sao kiến nghị đi **`L3` trước**? Để **tránh đầu tư lãng phí** khi chưa phát sinh nhu cầu xử lý thời gian thực cường độ cao tại chỗ, **không gây sốc nhân sự IT**, và vẫn giữ cửa **nâng cấp lên `L4`** linh hoạt khi rà soát định kỳ sau `2028`. Cấp chính thức sẽ chốt sau khảo sát GĐ2A."

*➜ Câu dẫn sang Slide 9:* "Nếu đi theo hướng `L3 Tenant` này, ranh giới công việc giữa PQN và Tổng công ty sẽ phân chia cụ thể như thế nào?" *(Bấm `→`)*

---

### Slide 9 — Ranh giới vận hành (theo hướng L3)
**Em nói:**
> "Ranh giới rất rõ ràng:
> - **Tại PTSC Quảng Ngãi:** Giữ nguyên 5 phần mềm nguồn phục vụ SXKD hằng ngày; chỉ cài bộ kết nối nhẹ ở biên và giữ **quyền phê duyệt đầu vào** tại Phòng đệm.
> - **Tại Tổng công ty:** Đảm nhiệm **100% hạ tầng lõi** — từ cụm máy chủ lưu trữ, sao lưu dự phòng, giám sát an ninh 24/7, trục tích hợp chung, cổng sẵn cho `E-Office`, cho tới việc làm sạch, hợp nhất mã và dựng bộ dashboard chuẩn.
> Tóm gọn 1 câu: **Với `L3`, PQN không phải ôm gánh nặng phần cứng và trực kỹ thuật 24/7, nhưng vẫn nắm trọn quyền kiểm soát và nhận đầy đủ giá trị báo cáo.**"

*➜ Câu dẫn sang Slide 10:* "Đi cùng với quyền lợi lớn như vậy thì phía PQN cũng cần cam kết đúng những trách nhiệm tương xứng nào?" *(Bấm `→`)*

---

### Slide 10 — Quyền lợi & Trách nhiệm
**Em nói:**
> "Slide 10 đặt lên bàn cân rất thẳng thắn giữa **Quyền lợi** và **Trách nhiệm**:
> - Về **Quyền lợi:** PQN được thừa hưởng nền tảng quy mô Tập đoàn, chấm dứt lệch mã giữa các phòng, tuân thủ sẵn khung pháp luật bảo vệ dữ liệu, không gián đoạn SXKD và giữ toàn quyền quyết định ai được xem báo cáo của PQN.
> - Về **Trách nhiệm:** PQN phải cử đủ đầu mối Cấp 3–4; thực hiện kỷ luật **sửa sai tại phần mềm nguồn (`SSOT`)** thay vì sửa tay trên Excel; tuân thủ duyệt dữ liệu đúng hạn tại Phòng đệm; minh bạch hiện trạng khi khảo sát và đóng góp chi phí theo phương án chốt ở GĐ2A."

*➜ Câu dẫn sang Slide 11:* "Và để thực hiện các trách nhiệm đó, từng cấp trong PQN — từ Ban Giám đốc, các phòng nghiệp vụ đến bộ phận IT — sẽ vào vai ra sao?" *(Bấm `→`)*

---

### Slide 11 — Phân vai trong đơn vị (Quy chế 5 cấp TCT)
**Em nói:**
> "Thông điệp quan trọng nhất ở Slide 11 là: **Dữ liệu không phải việc riêng của phòng IT**. Theo Quy chế 5 cấp của TCT, tại PQN chia 3 vai rõ rệt:
> - **Cấp 3 — Chủ quản dữ liệu (Ban Giám đốc PQN):** Quản trị và ra quyết định (không thao tác kỹ thuật) — chốt mô hình tham gia, phê duyệt phân quyền, duyệt khi có xung đột dữ liệu và nắm nút dừng chia sẻ.
> - **Cấp 4 — Chủ sở hữu nghiệp vụ (Trưởng các phòng TCKT, KH/TM, KT/Vật tư, Sản xuất, HSEQ, VP & Key User):** Đây là lực lượng **cầm trịch nội dung** — thống nhất định nghĩa chỉ tiêu, chuẩn hóa mã khách hàng/vật tư/tài sản, duyệt gói dữ liệu tại Phòng đệm và đối soát số liệu báo cáo BI với số gốc.
> - **Cấp 4 Kỹ thuật — Cầu nối biên (Bộ phận CNTT PQN):** Giữ kết nối biên an toàn, kiểm kê kiến trúc 5 phần mềm riêng (`FAST ERP, MESX, HSEQ, Cảng`), mở quyền chỉ đọc tránh giờ chốt sổ và phối hợp Cấp 5 TCT khi có sự cố."

*➜ Câu dẫn sang Slide 12:* "Vậy lộ trình triển khai các đầu việc này từ nay đến khi vận hành chính thức sẽ đi qua mấy bước?" *(Bấm `→`)*

---

## PHẦN 4 · LỘ TRÌNH, TÀI CHÍNH & ĐIỀU KIỆN CHỐT (Slide 12 → 14) ⏱ ~5 phút

### Slide 12 — Lộ trình triển khai dự kiến (5 bước từ khảo sát đến vận hành chính thức)
**Em nói:**
> "Để Ban Giám đốc và các phòng ban nhìn thấy rõ từng bước ai làm gì và ra kết quả gì, lộ trình gồm **5 bước rất cụ thể**:
> - **Bước 1 (`GĐ 1` — Chuẩn bị tại PQN, làm ngay):** Cử Lãnh đạo phụ trách và đầu mối từng phòng cho **5 phần mềm** (`FAST ERP, MESX, HSEQ, Cảng, E-Office`); các phòng liệt kê hết file Excel ghép tay và dữ liệu cũ cần giữ; Team IT đo lại đường truyền mạng về TCT và kiểm tra máy chủ sẵn có. **Kết quả:** Có ngay *Hồ sơ hiện trạng PQN* để chủ động tiếp đoàn TCT.
> - **Bước 2 (`GĐ 2A` — Khảo sát & Chốt thiết kế):** Đoàn TCT và PQN cùng mở 3 phần mềm riêng ra để chốt 3 việc:
>   1. Thống nhất **cách tính chỉ tiêu** (doanh thu, tồn kho, an toàn) — ví dụ rạch ròi giữa *Doanh thu xuất hóa đơn trên `Fast ERP`* với *Sản lượng nghiệm thu trên `MESX`* để không bị 2 phòng báo 2 số.
>   2. Chốt **bảng đối chiếu cột dữ liệu** (TCT cần cột nào thì lấy ở bảng nào của `Fast ERP / MESX / HSEQ`) và quy chế bấm duyệt tại Phòng đệm.
>   3. **Chốt chính thức phương án `L3` hay `L4` cùng công thức chia chi phí**.
> - **Bước 3 (`GĐ 2B` — Khớp mã & Cấu hình):** Chạy song song 2 mũi:
>   - *Phía nghiệp vụ PQN:* Rà trùng mã vật tư, khách hàng giữa `Fast ERP` và `MESX` theo mã chuẩn TCT (ví dụ cùng 1 loại ống thép hay van). Đặc biệt, **chứng từ kế toán cũ nhiều năm trước dưới `Fast ERP` vẫn giữ nguyên mã cũ 100%, chỉ lập bảng đối chiếu khi lên báo cáo nên tuyệt đối không hỏng sổ sách cũ**.
>   - *Phía kỹ thuật TCT:* Dựa trên bảng thiết kế đã chốt ở Bước 2, đội TCT cấu hình phân vùng `L3`, nối luồng cho 5 phần mềm (né giờ chốt sổ kế toán) và dựng sẵn báo cáo mẫu để sang Bước 4 chạy thử ngay.
> - **Bước 4 (`GĐ 3` — Chạy thử & Đối soát):** Kéo thử dữ liệu 5 phần mềm lên phân vùng riêng PQN; các phòng **đối chiếu số trên `Power BI` khớp `100%` với sổ gốc trong phần mềm**; đồng thời kiểm tra thực tế việc che `CCCD`, lương, hồ sơ sức khỏe `HSEQ` và phân quyền xem theo chức danh rồi mới ký biên bản nghiệm thu.
> - **Bước 5 (`GO-LIVE` — Vận hành chính thức):** Bỏ dần báo cáo Excel ghép tay, dùng chung dashboard chuẩn hóa; hằng ngày đầu mối chỉ việc bấm duyệt tại Phòng đệm — thấy sai đâu sửa ngay tại phần mềm gốc, và rà soát nâng cấp định kỳ hằng năm với TCT.
>
> Tiến độ cụ thể phụ thuộc lịch Đoàn khảo sát TCT, nhưng làm gọn **Bước 1** ngay từ bây giờ sẽ giúp PQN hoàn toàn chủ động."

*➜ Câu dẫn sang Slide 13:* "Chuyển sang bài toán nguồn lực và tài chính — hiện nay TCT định hướng cơ chế đầu tư kết hợp ra sao?" *(Bấm `→`)*

---

### Slide 13 — Nguồn lực & Cơ chế đầu tư (Phương án 3)
**Em nói:**
> "Chi phí triển khai được chia thành **6 nhóm hạng mục**: Hạ tầng (`01`), Bản quyền nền tảng (`02`), Cấu hình triển khai (`03`), Tích hợp 5 phần mềm (`04`), Làm sạch & chuẩn hóa dữ liệu (`05`), và Đào tạo vận hành (`06`).
> Cơ chế kiến nghị là **Phương án 3 (Kết hợp)**: TCT đầu tư cụm Hub lõi, nền tảng dùng chung và bản quyền khung; đơn vị đóng phần thuê phân vùng và chi phí tích hợp nội bộ theo định mức.
> Xin nhấn mạnh nguyên tắc: **ngân sách và định mức chính thức chỉ được chốt sau khảo sát GĐ2A**, hiện tại chúng ta chưa dùng con số phê duyệt chính thức nào của TCT."

*➜ Câu dẫn sang Slide 14:* "Tuy nhiên, để Ban Giám đốc dễ hình dung vì sao Ban Dự án kiến nghị đi `L3` thay vì tự dựng `L4` ngay, chúng em đã tham chiếu mặt bằng giá thị trường hiện nay để đối chiếu 2 phương án ở Slide 13." *(Bấm `→`)*

---

### Slide 14 — Tham chiếu chi phí đầu tư: L3 Tenant vs L4 Spoke
**Em nói:**
> "Nhìn trên bảng tham chiếu thị trường (`2025–2026`), phần việc **tích hợp và làm sạch 5 phần mềm (mục `03–05`) là tương đương nhau** dù chọn `L3` hay `L4`. Điểm tạo ra chênh lệch rất lớn nằm ở **2 khoản**:
> 1. **Hạ tầng phần cứng (`01`):** Đi `L3` thì **0 đồng mua cụm máy chủ mới**; còn đi `L4` tự dựng cụm `dHCI 5 node` tiêu chuẩn doanh nghiệp tại Quảng Ngãi, giá thị trường sau chiết khấu cũng rơi vào khoảng **3,8 – 8,9 tỷ VNĐ** (chưa tính license ảo hóa).
> 2. **Nhân sự & Vận hành hằng năm (`06`):** Đi `L3` vừa quân số IT hiện tại; còn đi `L4` cần **4–5 kỹ sư Data/SysAdmin trực 24/7**, quỹ lương tham chiếu thị trường Việt Nam cộng chi phí phòng máy khoảng **1,8 – 3,0 tỷ VNĐ/năm**.
> Cộng cả 2 khoản này, việc chọn **`L3 Tenant` ở giai đoạn đầu giúp PQN tránh ngay khoảng 5,6 – 12 tỷ VNĐ chi phí đầu tư và vận hành năm đầu tiên**, trong khi vẫn giữ nguyên quyền kiểm soát dữ liệu."

*➜ Câu dẫn sang Slide 15:* "Để đi được theo lộ trình nhẹ gánh nhưng hiệu quả như vậy, PQN cần chuẩn bị 3 điều kiện tiên quyết nào ngay sau cuộc họp hôm nay?" *(Bấm `→`)*

---

### Slide 15 — 3 Điều kiện tiên quyết & Chốt 4 nội dung xin Ban Giám đốc thông qua
**Em nói:**
> "Để triển khai thành công mà không gây gánh nặng, chúng em đề xuất **3 điều kiện tiên quyết**:
> 1. **Đủ đầu mối theo từng hệ thống:** 1 lãnh đạo Ban Giám đốc làm Chủ quản Cấp 3, kèm đầu mối nghiệp vụ, Key User và IT cho từng phần mềm trên biên chế hiện hữu.
> 2. **Kỷ luật 1 nguồn sự thật (`SSOT`):** Sửa sai tại phần mềm gốc, thống nhất chọn nguồn chuẩn cho từng danh mục và gắn chất lượng dữ liệu vào tiêu chí đánh giá hoàn thành nhiệm vụ.
> 3. **Khảo sát trung thực, không giấu vùng tối:** Khai đủ các file Excel quan trọng, phần mềm cũ hay nguồn cân cảng OT nếu còn dùng, đồng thời kiểm tra sớm đường truyền biên.
>
> **Kết luận buổi báo cáo hôm nay, Ban Dự án kính trình Ban Giám đốc xem xét thống nhất 4 nội dung để triển khai ngay Bước 1:**
> 1. Thống nhất chủ trương **đàm phán tham gia theo hướng `L3 Tenant`** trong Giai đoạn đầu (giữ quyền nâng lên `L4` khi đủ điều kiện sau này).
> 2. Phân công **01 lãnh đạo Ban Giám đốc làm Chủ quản dữ liệu Cấp 3** và chỉ định **đầu mối Cấp 4** của các phòng ban cho 5 hệ thống nguồn.
> 3. Cho phép tiến hành **kiểm kê hiện trạng 5 phần mềm riêng (`FAST ERP, MESX, HSEQ, Cảng`), file Excel nghiệp vụ và hạ tầng biên** để sẵn sàng hồ sơ tiếp Đoàn khảo sát GĐ2A của TCT.
> 4. Thống nhất nguyên tắc **sửa dữ liệu tại phần mềm gốc (`SSOT`)** làm kỷ luật phối hợp giữa các phòng ban.
>
> Em xin kết thúc phần trình bày, kính mời Ban Giám đốc và các anh chị Trưởng phòng cho ý kiến chỉ đạo và đặt câu hỏi ạ."

---

## PHỤ LỤC THAM KHẢO (Chỉ mở khi Ban Giám đốc hỏi sâu)

- **Mở Slide 16 (`PHỤ LỤC · HỒ SƠ TCT`):** Dùng khi Lãnh đạo hỏi *"Nền tảng TCT đã có gì thật rồi, công nghệ phía sau ra sao?"* → Nhấn mạnh GĐ1 đã kết nối `8 phần mềm, 35 quy trình, 50 API chuẩn`, dùng chuẩn mở `Iceberg / Parquet`, `ESB`, `MDM 9 domain`, `SIEM` và `Microsoft Fabric`.
- **Mở Slide 18 (`PHỤ LỤC A · LUỒNG DỮ LIỆU`):** Dùng khi hỏi *"Dữ liệu đi qua các bước nào trước khi thành báo cáo?"* → Chỉ 5 bước `Nguồn → ESB → Landing Zone & QC (Approve/Reject) → Lakehouse/MDM → Power BI/AI`.
- **Mở Slide 17 (`PHỤ LỤC B · 9 DOMAIN & 8 TIÊU CHÍ`):** Dùng khi các phòng hỏi *"Chuẩn hóa dữ liệu chủ là chuẩn hóa những gì và đo chất lượng bằng gì?"* → Chỉ `9 domain Master Data` và `8 tiêu chí chất lượng`.

---

## BỘ CÂU HỎI DỰ PHÒNG (Q&A) KHI BAN GIÁM ĐỐC & TRƯỞNG PHÒNG HỎI

1. **Hỏi: "Sao Slide 13 nói chưa dùng khái toán của TCT mà Slide 14 lại đưa con số 5,6 – 12 tỷ?"**
   - **Trả lời:** "Dạ, Slide 13 nói đúng nguyên tắc là **không đưa số dự toán nội bộ của TCT khi GĐ2A chưa chốt**. Còn Slide 14 là **giá tham chiếu thị trường** của cụm phần cứng `dHCI` và lương kỹ sư IT tại Việt Nam để Ban Giám đốc thấy rõ quy mô chi phí nếu PQN tự dựng trạm riêng (`L4`), từ đó có cơ sở vững chắc để đàm phán phương án `L3` ở GĐ2A."
2. **Hỏi: "Đi L3 thì dữ liệu đưa về Hub TCT, lỡ phòng khác hoặc đơn vị khác xem mất dữ liệu nhạy cảm của PQN thì sao?"**
   - **Trả lời:** "Dạ không ạ. Trên Hub TCT, PQN có **Phòng đệm riêng (`Landing Zone`)** và kho tách biệt hoàn toàn. Dữ liệu chỉ đi tiếp khi **đầu mối PQN bấm Duyệt**, các cột nhạy cảm như lương, CCCD được che tự động, và **Ban Giám đốc PQN nắm nút dừng chia sẻ** bất kỳ lúc nào."
3. **Hỏi: "Các phòng nghiệp vụ đang bận SXKD, giờ thêm việc duyệt dữ liệu tại Phòng đệm có bị quá tải không?"**
   - **Trả lời:** "Dạ ban đầu ở GĐ 2B sẽ mất công phối hợp rà trùng mã và thống nhất định nghĩa chỉ tiêu một lần. Nhưng khi đã chạy ổn định, hệ thống kiểm tra tự động hết, Key User chỉ xử lý ngoại lệ khi có cảnh báo lỗi — đổi lại các phòng **bỏ được cảnh xuất và ghép tay hàng chục file Excel** mỗi cuối tháng."
4. **Hỏi: "Nếu sau này PQN mở rộng cảng, dữ liệu cân/IoT tăng vọt mà L3 không đáp ứng kịp thì có bị kẹt luôn ở L3 không?"**
   - **Trả lời:** "Dạ không bị kẹt ạ. Theo quy chế TCT, cấp độ tham gia được **rà soát định kỳ hằng năm (đặc biệt sau 2028)**. Khi PQN đủ 4 điều kiện về lưu lượng realtime/OT và đội ngũ vận hành, ta hoàn toàn nâng cấp chuyển tiếp từ `L3` lên `L4` mà không phải làm lại từ đầu phần chuẩn hóa dữ liệu."
