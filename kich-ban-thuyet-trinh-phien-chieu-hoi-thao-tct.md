# Kịch Bản Thuyết Trình Phiên Chiều (Chính Sách, Quản Trị 5 Cấp, L1–L4 & Chi Phí)

**Tài liệu trình chiếu:** `20260810_Slide_Hoi thao Data Platform_Phien Chieu.pdf` (63 trang — chia 3 Phần lớn)
**Mục tiêu:** Trình bày đầy đủ nội dung cốt lõi của Phiên Chiều: **(1) Mô hình Kiến trúc Dữ liệu PPDM**, **(2) Chính sách & Quy chế Quản trị 5 cấp**, và **(3) Lộ trình mở rộng đơn vị `L1–L4` + Cơ chế đầu tư `PA3`**.
**Thời lượng gợi ý:** ~15–20 phút *(có thể lướt các trang mục lục `P04, P16, P32–P34, P39–P40, P49, P60` và tập trung sâu vào các trang nội dung chính bên dưới)*.

---

## PHẦN 1 · MÔ HÌNH KIẾN TRÚC DỮ LIỆU TOÀN TCT (`P05 → P15`) ⏱ ~4 phút

### Trang `P05 – P06` — Bối cảnh & Chuẩn quốc tế `PPDM`
**Em nói:**
> "Bước sang **Phiên Chiều**, phần 1 giải quyết bài toán: **làm sao để dữ liệu toàn PTSC nói chung một ngôn ngữ**.
> Trên **`P05`**, xu hướng các tập đoàn dịch vụ dầu khí quốc tế đều chuẩn hóa về một mô hình dữ liệu thống nhất thay vì để từng phần mềm tự định nghĩa.
> Sang **`P06`**, PTSC chọn tham chiếu chuẩn quốc tế **`PPDM`** với **5 đặc điểm cốt lõi**: cấu trúc linh hoạt theo thời gian, tách bạch dữ liệu chủ và giao dịch, hỗ trợ mã kép (`Dual-Code` — giữ mã nội bộ quen thuộc của PTSC nhưng dịch tự động sang mã chuẩn quốc tế khi làm việc với đối tác/khách hàng nước ngoài), dễ mở rộng và sẵn sàng cho phân tích."

*➜ Dẫn sang `P07–P10`:* "Đối chiếu chuẩn quốc tế đó vào hiện trạng hệ thống CSDL của PTSC hiện nay thì sao?" *(Chuyển `P07 → P10`)*

---

### Trang `P07 – P10` — Hiện trạng, Định hướng & Vòng đời dữ liệu PTSC
**Em nói:**
> - **Trên `P07` (Hiện trạng):** Hệ thống CSDL của PTSC hiện chưa liên kết được thành một mô hình quản trị định lượng tổng thể.
> - **Trên `P08 – P09` (Định hướng & Hành động):** Mục tiêu là xây dựng trung tâm dữ liệu sạch, đáng tin cậy — kết nối xuyên suốt *phương tiện, thiết bị, con người và hệ thống phần mềm*.
> - **Trên `P10` (Lộ trình & Dòng dữ liệu):** Vòng đời dữ liệu đi từ hiện trạng phân mảnh (`6/2026`) ➔ Giai đoạn 1 (`2026–2027`) hợp nhất sạch về trung tâm để phục vụ điều hành."

*➜ Dẫn sang `P11–P15`:* "Khi mô hình dữ liệu chuẩn hình thành, Ban Lãnh đạo sẽ nhận được kết quả gì trên bàn điều hành?" *(Chuyển `P11 → P15`)*

---

### Trang `P11 – P15` — Mô hình Doanh nghiệp & Trung tâm Giám sát Vận hành
**Em nói:**
> "Trên **`P11–P13`**, dữ liệu sạch được đưa vào **Trung tâm giám sát vận hành theo thời gian thực** — theo dõi, đánh giá hiệu suất liên tục. Trang **`P14–P15`** minh họa cụ thể cách đo lường (như thời gian quay vòng tàu, hiệu suất khai thác cầu bến, hay bộ chỉ số tài chính – vận hành chuẩn hóa)."

*➜ Dẫn sang Phần 2 (`P20`):* "Muốn một mô hình dữ liệu lớn như vậy chạy bền vững và không bị mạnh ai nấy làm, phần quan trọng thứ hai là **Chính sách và Quy chế Quản trị dữ liệu**." *(Chuyển `P20`)*

---

## PHẦN 2 · CHÍNH SÁCH DỮ LIỆU & QUẢN TRỊ 5 CẤP (`P20 → P30`) ⏱ ~6 phút

### Trang `P20` — Cấu trúc Khung Quy chế Quản trị Dữ liệu PTSC (Gắn trực tiếp vào PQN)
**Em nói:**
> "Trên **`P20`**, để dễ hiểu thì **Quy chế (`7 chương, 30 điều`)** đóng vai trò là **'luật khung'** (quy định nguyên tắc, phân loại, miền dữ liệu, vai trò và trách nhiệm), còn **`13 phụ lục`** đi kèm chính là **các biểu mẫu, bảng hướng dẫn và checklist cầm tay chỉ việc**.
>
> TCT gom 13 phụ lục đó thành **5 nhóm (`A → E`)** để **khớp 1-1 với hệ thống văn bản của Tập đoàn Petrovietnam**, và khi áp xuống **PTSC Quảng Ngãi** thì mỗi nhóm gắn thẳng vào đúng phần việc của đơn vị mình:
> - **Nhóm A (5 phụ lục) — Danh mục, siêu dữ liệu (`Metadata`) & lưu trữ:** PQN dùng để khai báo tên bảng, từ điển chỉ tiêu (như *Doanh thu `Fast ERP`* vs *Sản lượng `MESX`*), gắn 6 nhãn cho dữ liệu `FAST ERP, MESX, HSEQ, Cảng` và quy định thời hạn lưu/hủy;
> - **Nhóm B (2 phụ lục) — Chất lượng & làm sạch dữ liệu:** Quy định **8 tiêu chí dữ liệu sạch** — đây là căn cứ để đầu mối PQN kiểm tra trước khi bấm **`Approve`** ở Phòng đệm (hoặc trả về sửa ngay trên `Fast ERP / MESX`);
> - **Nhóm C (3 phụ lục) — Chia sẻ, kết nối & chuyển giao:** Khi PQN nối 5 phần mềm hiện hữu lên Hub, hoặc khi TCT/đơn vị khác muốn xin số liệu của PQN thì **bắt buộc dùng mẫu phiếu điện tử ở Nhóm C** để Ban Giám đốc PQN xét duyệt;
> - **Nhóm D (2 phụ lục) — Kiểm soát truy cập & đánh giá nội bộ:** Nhân sự PQN muốn mở quyền xem báo cáo `Power BI` thì điền mẫu Nhóm D; và hằng năm TCT sẽ dùng checklist Nhóm D để đánh giá tuân thủ tại PQN;
> - **Nhóm E (1 phụ lục) — Mở rộng riêng của PTSC:** Chứa các quy định đặc thù riêng của PTSC mà Tập đoàn chưa có — trong đó có cơ chế phân nhóm đơn vị **`L1–L4`** và chọn **`L3 Tenant / Combo 2`** cho PQN."

*➜ Dẫn sang `P21`:* "Vậy trong bộ quy chế 7 chương 30 điều đó, **nhân sự ở Tổng công ty và nhân sự ở PTSC Quảng Ngãi sẽ ngồi vào cấp nào**? Đó là Mô hình quản trị 5 cấp ở trang `P21`." *(Chuyển `P21`)*

---

### Trang `P21 – P22` — Mô hình Quản trị Dữ liệu `5 Cấp` & 8 Việc của Chủ quản Dữ liệu (Chi tiết tại PQN)
**Em nói:**
> "Trên **`P21`**, TCT phân quyền theo **5 cấp** thống nhất với Quy chế Quản trị Dữ liệu của Tập đoàn Petrovietnam (trong đó xác định rõ **Chủ sở hữu dữ liệu tối cao là tổ chức PTSC**, chứ không phải cá nhân hay riêng phòng IT nào). Khi soi vào thực tế, **Cấp 1, Cấp 2, Cấp 5 nằm ở TCT**, còn **PTSC Quảng Ngãi nắm trọn Cấp 3 và Cấp 4**:
> - **Cấp 1 — Hội đồng Quản trị Dữ liệu TCT (và Văn phòng QTDL):** Định hướng chiến lược toàn TCT; ban hành chính sách, bộ tiêu chuẩn dùng chung (như tiêu chí dữ liệu cốt lõi, dữ liệu cá nhân theo Luật `91/2025`); và làm trọng tài xử lý khi có xung đột giữa các miền dữ liệu lớn.
> - **Cấp 2 — Hội đồng Dữ liệu khối / chuyên ngành TCT:** Điều phối liên Ban theo từng khối (Tài chính, Nhân sự, Sản xuất, Kỹ thuật...); đồng bộ tiêu chuẩn giữa các miền để báo cáo hợp nhất toàn TCT khớp nhau.
> - **Cấp 3 — Chủ quản dữ liệu (`Tại PQN là 01 Lãnh đạo Ban Giám đốc PQN`):** Đây là cấp quan trọng nhất tại đơn vị vì **trách nhiệm giải trình (`accountability`) đặt trực tiếp ở cấp này** *(không thao tác kỹ thuật mà quản trị và ra quyết định)*. Cụ thể theo **`P22`**, Lãnh đạo PQN (`Cấp 3`) nắm **8 quyền & nhiệm vụ**:
>   1. Phê duyệt phân loại và gắn 6 nhãn dữ liệu do Cấp 4 đề xuất;
>   2. Quyết định định nghĩa chỉ tiêu, quy tắc nghiệp vụ, tiêu chuẩn chất lượng và ngưỡng lỗi;
>   3. Xác định thời hạn lưu trữ cho từng nhóm dữ liệu (để vận hành vòng đời & tiêu hủy đúng luật);
>   4. Thẩm định và phê duyệt yêu cầu truy cập, chia sẻ, chuyển giao dữ liệu của PQN;
>   5. Phê duyệt bản ghi chuẩn (`Golden Record`) khi các phần mềm có dữ liệu mâu thuẫn;
>   6. Xác định dữ liệu cá nhân nhạy cảm (`PII`) trong đơn vị để áp dụng biện pháp che/bảo vệ theo luật;
>   7. Chỉ định nhân sự **Cấp 4** của PQN và bảo đảm nguồn lực phối hợp;
>   8. **Nắm quyền dừng cung cấp, chia sẻ dữ liệu** nếu thấy yêu cầu vi phạm quy định hoặc gây mất an toàn — và quy chế nêu rõ **chất lượng dữ liệu là một tiêu chí đánh giá mức độ hoàn thành nhiệm vụ**.
> - **Cấp 4 — Quản trị miền dữ liệu (`Tại PQN là Trưởng phòng / Key User các phòng TCKT, Vật tư, Sản xuất, HSEQ, VP + IT biên`):** Là lực lượng trực tiếp cầm trịch nội dung: lập từ điển chỉ tiêu, xây quy tắc chất lượng, chuẩn hóa & khớp mã (`Fast ERP ↔ MESX`), đề xuất 6 nhãn, xử lý lỗi dữ liệu tại nguồn và bấm duyệt gói dữ liệu ở Phòng đệm; còn IT biên hỗ trợ giữ kết nối an toàn.
> - **Cấp 5 — Đơn vị vận hành hệ thống dữ liệu (`Ban NCPT & CĐS / Đội DOC TCT`):** Vận hành nền tảng kỹ thuật 24/7 (`dHCI, ESB, Lakehouse, SIEM`), cài đặt phân quyền trên hệ thống, giám sát an ninh và sao lưu — **tuyệt đối không sở hữu dữ liệu nghiệp vụ của PQN**.
>
> **Ví dụ thực tế để thấy 5 cấp chạy với nhau tại PQN:** Khi đối chiếu `Fast ERP` và `MESX` phát sinh xung đột cách tính *Doanh thu vs Sản lượng* hay trùng mã vật tư: **Cấp 4 (Kế toán & Vật tư PQN)** kiểm tra, lập phương án chuẩn hóa rồi trình **Cấp 3 (Ban Giám đốc PQN)** bấm duyệt; nếu liên quan tới chỉ tiêu chung toàn TCT thì đồng bộ theo chuẩn **Cấp 1–2 TCT**; còn **Cấp 5 (TCT)** chỉ cấu hình kỹ thuật lên phần mềm theo đúng quyết định đã duyệt."

*➜ Dẫn sang `P23`:* "Một trong những nhiệm vụ quan trọng nhất mà Ban Giám đốc PQN (`Cấp 3`) và các phòng (`Cấp 4`) sẽ phối hợp thực hiện là **gắn nhãn dữ liệu theo 6 chiều** ở trang `P23`." *(Chuyển `P23`)*

---

### Trang `P23` — Phân loại & Gắn nhãn Dữ liệu theo `6 Chiều` (Ví dụ trực tiếp trên `HSEQ / Fast ERP` PQN)
**Em nói:**
> "Mỗi bảng dữ liệu của PQN khi đưa lên nền tảng sẽ mang đồng thời **6 nhãn** để hệ thống tự biết cách bảo vệ — ví dụ ngay trên **bảng Hồ sơ sức khỏe & Chứng chỉ an toàn (`HSEQ`)** hoặc **bảng Lương/Công nợ (`Fast ERP`)** của PQN:
> 1. **Tính chất chia sẻ:** Ví dụ hồ sơ y tế cá nhân gắn nhãn **Dùng riêng PQN**; còn tỷ lệ giờ công an toàn gắn nhãn **Dùng chung có điều kiện** *(Ban Giám đốc PQN — Cấp 3 phê duyệt)*.
> 2. **Mức độ quan trọng:** **Cốt lõi / Quan trọng** *(theo tiêu chí Cấp 1 TCT ban hành)*.
> 3. **Tính chất bí mật:** **Mật (Bí mật nội bộ)** hoặc **Nội bộ** *(theo tiêu chí Cấp 1 & Văn phòng)*.
> 4. **Dữ liệu cá nhân (`Luật 91/2025`):** Cột `CCCD, kết quả khám bệnh, lương` gắn nhãn **Cá nhân nhạy cảm** → hệ thống tự động che (`masking`) trước khi rời On-Premise.
> 5. **Nguồn gốc:** Phân biệt rõ **Dữ liệu gốc** (kéo từ `HSEQ / Fast ERP`) với **Dữ liệu tổng hợp, phân tích** (báo cáo trên `Power BI`) *(Cấp 3 phê duyệt)*.
> 6. **Vòng đời:** Đang sử dụng → Lưu giữ lâu dài (`5–10 năm`) → Hết hạn / Tiêu hủy *(Cấp 3 phê duyệt)*."

*➜ Dẫn sang `P24 & P29`:* "Trên nền 6 nhãn đó là nguyên tắc **Một nguồn duy nhất (`SSOT`)** và **12 quy trình số hóa** chạy hằng ngày cho PQN." *(Chuyển `P24` rồi `P29`)*

---

### Trang `P24 & P29` — Nguyên tắc `SSOT`, `12 Quy trình Số hóa` & Ví dụ thực tế tại PQN
**Em nói:**
> - **Trên `P24` (Một nguồn duy nhất — `SSOT`):** Mọi dữ liệu sai phải sửa thẳng trên `FAST ERP, MESX, HSEQ, Cảng`, không sửa tay trên Excel rồi nộp.
> - **Trên `P29` (12 Quy trình số hóa):** Toàn bộ **12 quy trình quản trị dữ liệu** đều chạy thành phiếu điện tử có lưu vết 100% trên Data Platform, và **Ban Giám đốc PQN (Cấp 3) là người phê duyệt tới `10 / 12` quy trình** (`Cấp 4` duyệt quy trình #2 siêu dữ liệu, `Cấp 1` duyệt quy trình #12 đánh giá nội bộ).
> - **Ví dụ 3 quy trình PQN sẽ dùng thường xuyên nhất:**
>   - *Quy trình #3 (Chất lượng & Làm sạch):* Khi `Fast ERP` thiếu mã dự án ở 3 phiếu nhập, hệ thống mở ticket điện tử báo cho Key User TCKT sửa tại nguồn rồi mới cho qua Phòng đệm.
>   - *Quy trình #7 (Yêu cầu truy cập, phân quyền):* Khi phòng Kế hoạch nhận nhân sự mới cần xem dashboard `Power BI` sản lượng `MESX`, tạo phiếu điện tử xin quyền gửi **Cấp 3 PQN** bấm duyệt.
>   - *Quy trình #11 (Kết nối, chia sẻ, chuyển giao):* Khi TCT muốn kéo thêm một bảng dữ liệu mới từ `Fast ERP` hay `HSEQ` của PQN, phải gửi yêu cầu qua quy trình #11 để **Cấp 3 PQN** đồng ý mới được mở luồng.
>   *(Toàn bộ biểu mẫu & phần mềm duyệt quy trình do TCT xây sẵn — PQN không phải tự soạn quy chế mới mà chỉ cử đúng người vào bấm duyệt theo khung.)*"

*➜ Dẫn sang Phần 3 (`P35–P37`):* "Khi đã có Mô hình dữ liệu và Khung chính sách 5 cấp tại TCT rồi, câu hỏi lớn nhất cho **Phần 3** là: **triển khai mở rộng xuống các Đơn vị thành viên như thế nào, phân nhóm L1–L4 ra sao và chia chi phí thế nào?**" *(Chuyển `P35–P37`)*

---

## PHẦN 3 · LỘ TRÌNH MỞ RỘNG ĐƠN VỊ, LEVEL `L1–L4` & CHI PHÍ (`P35 → P63`) ⏱ ~7 phút

### Trang `P35 – P37 & P42 – P45` — Nền tảng GĐ1, Lý do mở rộng & Nguyên tắc chung
**Em nói:**
> "Ở **`P35–P37`**, GĐ1 tại Văn phòng TCT đã hình thành nền tảng và bộ tiêu chuẩn — nhưng **phần lớn dữ liệu SXKD lại phát sinh hằng ngày tại các Đơn vị thành viên**, cộng thêm áp lực tuân thủ **Luật BVDLCN, Luật An ninh mạng và Luật Dữ liệu**.
> Trên **`P42–P45`**, TCT đặt ra 5 lý do bắt buộc mở rộng, mục tiêu là **hệ thống hợp nhất toàn TCT**, và áp dụng chung **4 nguyên tắc triển khai** xuyên suốt các đơn vị."

*➜ Dẫn sang `P50–P52`:* "Về mặt kiến trúc mở rộng, TCT áp dụng mô hình **`Hub – Spoke – Tenant`** như trên trang `P50–P52`." *(Chuyển `P50 → P52`)*

---

### Trang `P50 – P52` — Kiến trúc `Hub – Spoke – Tenant` & Chủ quyền Dữ liệu
**Em nói:**
> "Trên **`P50–P52`**, **Hub** đặt tại Tổng công ty (gồm Lakehouse trung tâm, MDM Golden Record, Governance); các **đơn vị lớn** có nhu cầu realtime/OT cực lớn dùng **Spoke (`L4`)**, còn các **đơn vị nhỏ/vừa** dùng **Tenant (`L1–L3`)** ngay trên hạ tầng Hub TCT. Tất cả mọi luồng đều kiểm soát chủ quyền bằng **phân quyền, `Audit Log` và `Lineage`**, không cho xem chéo."

*➜ Dẫn sang `P53–P56`:* "Cụ thể 4 mức **`L1, L2, L3, L4`** được phân biệt theo những tiêu chí nào và `17 đơn vị` được chia ra sao?" *(Chuyển `P53 → P56`)*

---

### Trang `P53 – P56` — Phân nhóm `17 Đơn vị` theo 4 Mức `L1 – L4`
**Em nói:**
> "Trên **`P53`**, TCT phân loại theo **Pháp nhân, Mức trưởng thành số (`DBI`), Phần mềm dùng chung, Dữ liệu chuyên ngành và Hạ tầng**:
> - **`L1` (Dùng chung như 1 Ban của TCT):** Chi nhánh trực thuộc (`DBI 0–2`), dùng chung `100%` `HRM, ERP, EOF, SKCT, QTRR` trên hạ tầng TCT *(ví dụ: Petro Hotel, Hà Nội, Long Phú)*.
> - **`L2` (Dùng chung, có phần mềm riêng):** Chi nhánh trực thuộc (`DBI 0–2`), dùng chung `> 70%` hệ sinh thái TCT nhưng có thêm một số phần mềm riêng cần tích hợp.
> - **`L3` (Phân vùng dữ liệu riêng trên Hub — `Tenant`):** Pháp nhân độc lập hoặc chi nhánh có nhu cầu dữ liệu lớn (`DBI 2 – 3,5`), đăng ký phân vùng riêng cho dữ liệu chuyên ngành mà **không phải tự đầu tư hạ tầng riêng** *(ví dụ: Supply Base dùng chung phần mềm nghiệp vụ nhưng cần thêm khu vực dữ liệu cảng)*.
> - **`L4` (`Hybrid Data Platform` riêng — `Spoke`):** Pháp nhân độc lập (`DBI > 3,5`), nhiều phần mềm riêng và dữ liệu realtime/OT quy mô lớn, **tự đầu tư hạ tầng `dHCI` tại đơn vị**.
>
> Sang **`P54–P56`**, mỗi level có ưu/nhược điểm riêng (như `L3` vừa có vùng dữ liệu riêng vừa tối ưu chi phí, không cần hạ tầng riêng; còn `L4` chủ động hoàn toàn OT/realtime nhưng chi phí đầu tư & vận hành cao). TCT phân sơ bộ **17 đơn vị và chi nhánh vào 4 nhóm**, và **danh sách + mức level chính thức của từng đơn vị sẽ được chốt sau khảo sát Giai đoạn 2A**."

*➜ Dẫn sang `P61–P63`:* "Cuối cùng, bài toán quan trọng nhất với các đơn vị khi mở rộng là **chi phí gồm những khoản nào và cơ chế phân bổ đầu tư ra sao** ở 3 trang `P61–P63`." *(Chuyển `P61 → P63`)*

---

### Trang `P61 – P63` — 7 Cấu phần Chi phí & Kiến nghị Cơ chế Đầu tư `PA3`
**Em nói:**
> - **Trên `P61` (7 cấu phần chi phí mở rộng):**
>   `01. Hạ tầng` (`dHCI` cho L4 hoặc mở rộng Hub cho L1–L3) · `02. License nền tảng` (12 tháng cho Cloud & phần mềm lõi) · `03. Dịch vụ triển khai` (cấu hình Spoke hoặc Tenant) · `04. Tích hợp phần mềm dùng chung` · `05. Tích hợp phần mềm riêng/chuyên ngành` · `06. Thiết kế & làm sạch Master Data` · `07. Đào tạo & vận hành` (năm đầu + phân bổ theo mức sử dụng). Khái toán chi tiết sẽ trình tại **GĐ 2A** sau khi sizing.
> - **Trên `P62` (Ma trận chi phí phát sinh theo từng Level `L1–L4`):**
>   - Điểm khác biệt lớn nhất trên bảng: **chỉ riêng `L4` mới phát sinh hạng mục *"Hạ tầng dHCI riêng tại đơn vị"* và *"Đơn vị tự vận hành"***; còn **`L1, L2, L3` đều KHÔNG phải mua dHCI** và **chi phí vận hành phân bổ theo mức sử dụng**.
>   - Trong khi đó, chi phí **tích hợp & thiết kế dữ liệu cho phần mềm riêng** thì cả `L1–L4` nếu có phần mềm riêng đều phải làm.
> - **Trên `P63` (3 Phương án Cơ chế đầu tư — Kiến nghị `Phương án 3`):**
>   - *PA1 (TCT đầu tư 100%, phân bổ sau):* Đồng bộ nhất nhưng nặng ngân sách TCT và đơn vị thiếu gắn trách nhiệm.
>   - *PA2 (Đơn vị tự đầu tư Spoke):* Dễ lệch chuẩn và mất lợi thế đàm phán giá tập trung.
>   - **PA3 (KIẾN NGHỊ — Kết hợp):** **TCT đầu tư Hub, nền tảng dùng chung, bản quyền khung và bộ tiêu chuẩn; Đơn vị đầu tư hoặc thuê phân vùng (`Tenant/Spoke`) và chịu chi phí tích hợp nội bộ theo định mức chuẩn.** Đặc biệt, **đơn vị chưa có nguồn chi phí sẽ được TCT đầu tư trước và ghi nợ**; cơ chế phân bổ cụ thể xây dựng trong **GĐ 2A**."

---

## CÂU KẾT CHUYỂN TIẾP (Nối về bài toán PTSC Quảng Ngãi)
**Em nói:**
> "Như vậy toàn bộ khung chính sách **5 cấp**, **6 chiều gắn nhãn**, **12 quy trình số hóa**, **4 mức `L1–L4`** và **cơ chế đầu tư `PA3`** từ Phiên Chiều TCT đã rất rõ ràng. Áp đúng khung đó vào thực tế 5 phần mềm hiện tại của PTSC Quảng Ngãi (`FAST ERP, MESX, HSEQ, Cảng, E-Office`), phương án **`L3 Tenant`** kết hợp **`Combo 2`** chính là điểm cân bằng tối ưu nhất cho giai đoạn đầu của đơn vị mình."
