# KỊCH BẢN THUYẾT TRÌNH — TÀI LIỆU BỔ TRỢ CHUYÊN SÂU PTSC DATA PLATFORM (29 SLIDES)

> **Bộ slide chính (Báo cáo định hướng):** `PTSC_Data_Platform_Executive_Briefing_Reviewed.pptx` *(18 slides — trình bày bức tranh tổng thể, hiện trạng TCT 12/2026, chủ quyền dữ liệu, phân vai, tham chiếu chi phí & 4 quyết định chốt)*
> **Bộ slide bổ trợ chuyên sâu (File HTML đi kèm kịch bản này):** `slide-de-xuat-ky-thuat-tct-data-platform.html` (**29 slides chuyên sâu · 6 Phần**) — *dùng để giải thích sâu kỹ thuật bên dưới giúp Ban Lãnh đạo hiểu rõ hậu phương TCT và phương án kết nối chi tiết tại PTSC Quảng Ngãi.*
>
> **Đối tượng nghe:** Ban Giám đốc & Ban Lãnh đạo PTSC Quảng Ngãi *(xưng **em / Team IT**)*o
> **Thời lượng:** **30–35 phút** (Đi trọn 29 slide chuyên sâu) · **15 phút** (Bản rút gọn Fast-Track — xem Phụ lục A) · Hoặc **mở tra cứu nhanh theo từng câu hỏi của Lãnh đạo** bằng phím `G`.
> **Phím tắt:** `→` / `Space` sang trang · `←` lùi trang · `G` mở Jump Menu · `N` xem Speaker Notes · Bấm tên **Phần** ở thanh đáy để nhảy nhanh.

---

## 0. NGUYÊN TẮC NÓI ĐỂ LÃNH ĐẠO NGHE KỸ THUẬT MÀ KHÔNG BỊ NGỘP

1. **Nối mạch mượt từ file PPTX chính sang bộ HTML chuyên sâu:** Không lặp lại phần "Data Platform là gì / 310 báo cáo Excel / 4 quyết định xin chốt" đã nói ở PPTX — đi thẳng vào **"Bên dưới lớp quản trị đó, Tổng công ty thiết kế kỹ thuật bài bản như thế nào và Quảng Ngãi đấu nối cụ thể ra sao"**.
2. **Luôn dịch thuật ngữ kỹ thuật sang ngôn ngữ quản trị:**
   - *CDC đọc Transaction Log* → "đọc từ sổ ghi chép phụ của CSDL, không làm chậm hay khóa phần mềm lúc kế toán đang chốt sổ".
   - *ESB* → "trục giao tiếp trung tâm, nhập 1 lần dùng chung, bỏ mạng nhện nối tay 1-1".
   - *MDM / Golden Record* → "bộ mã chuẩn duy nhất dùng chung cho FAST, MESX, Cảng, Bán hàng".
   - *dHCI* → "hạ tầng tách riêng tính toán và ổ cứng để thiếu gì nâng nấy, không lãng phí".
   - *CDP ≤ 10 giây + Veeam Immutable* → "chụp lưu liên tục từng chục giây và khóa cứng bản sao chống ransomware mã hóa".
   - *L3 Tenant vs L4 Spoke* → "thuê phòng riêng có khóa trên cụm máy chủ TCT (không mua phần cứng mới) so với tự dựng trạm riêng tại PQN (tự mua cụm dHCI + nuôi đội trực 24/7)".
3. **Minh bạch tuyệt đối các điểm chưa chốt:**
   - Cấp triển khai chính thức (`L3` hay `L4`), tỷ lệ % chia chi phí `Phương án 3` và khái toán chính thức **chưa chốt** — sẽ thống nhất với Đoàn TCT tại **GĐ2A**.
   - Danh mục 5 phần mềm hiện hữu PQN (*FAST ERP, MESX, HSEQ, Cảng, E-Office*) sẽ rà soát chốt lại chính xác trong bước kiểm kê GĐ1.
4. **7 điểm bấm tương tác "ăn tiền" trên slide (nhớ bấm khi nói):**
   - **Slide 4:** Tab `6 Tiêu chí Kỹ thuật` ↔ `Chi phí Đầu tư & TCO`
   - **Slide 5:** 3 nút lọc SVG `Chỉ On-Prem` → `Chỉ Cloud` → `Luồng Đồng bộ 2 chiều`
   - **Slide 8:** 4 tab thiết kế Chương 3 `(b) Trục ESB` → `(c) ERD & Master Data` → `(d) SSO & RBAC` → `(e) Data Pipeline`
   - **Slide 11:** 10 ô MDM — bấm nhấn vào `CN 04`, `CN 07`, và đặc biệt **`CN 09 · CLOUD`**
   - **Slide 22:** 4 tab BOM cấp TCT (`Tổng quan 5 Nhóm` → `II. Hybrid` → `III–IV. ATTT & DOC` → `V. Triển khai & Đào tạo`)
   - **Slide 23:** 3 tab so sánh trực diện **`1 · Kiến trúc L3 (Tenant)`** → **`2 · Kiến trúc L4 (Spoke)`** → **`3 · Khác biệt L3 ↔ L4`** *(kèm 4 nút lọc luồng con ở tab L3)*
   - **Slide 25:** 2 tab công việc Team IT **`Đi theo L3 Tenant`** ↔ **`Nếu lên L4 Spoke`**

---

## PHẦN 1 · TỔNG QUAN KỸ THUẬT & CHỌN MÔ HÌNH HYBRID (Slide 1 → 5)

### Slide 1 — Trang bìa: Tài liệu Bổ trợ Chuyên sâu Data Platform ⏱ 0,5 phút
**Em nói:**
> "Kính thưa Giám đốc và Ban Lãnh đạo. Tiếp nối phần báo cáo định hướng tổng thể ở file trình bày chính, bộ slide chuyên sâu này đi thẳng vào **chiều sâu kỹ thuật bên dưới**: từ 5 Chương + 2 Phụ lục trong hồ sơ Tổng công ty đến **phương án đấu nối kỹ thuật cho 5 hệ thống tại PTSC Quảng Ngãi**, nhằm giúp Ban Lãnh đạo thấy rõ độ chắc chắn của giải pháp trước khi phê duyệt triển khai."

**➜ Câu dẫn sang Slide 2:** "Mọi lựa chọn công nghệ của Tổng công ty đều không phải chọn theo cảm tính, mà xuất phát từ 6 mục tiêu và 6 nguyên tắc kỹ thuật cứng ngay ở Chương 1." *(Bấm `→`)*

---

### Slide 2 — 6 Mục tiêu Trọng tâm & 6 Nguyên tắc Kỹ thuật Cứng (Chương 1) ⏱ 1,5 phút
**Em nói:**
> "Ở cột trái là **6 mục tiêu** đi theo đúng chu trình sống của dữ liệu: *Tích lũy – Tích hợp – Đồng bộ – Phân cấp – Phân tích – Quản trị*.
>
> Đi kèm là **6 nguyên tắc cứng ở cột phải** làm hàng rào bảo vệ tuyệt đối cho Tổng công ty và từng đơn vị:
> - **Thứ nhất:** `100% dữ liệu gốc (Raw Data)` bắt buộc phải lưu trữ và xử lý **trong lãnh thổ Việt Nam**, tuyệt đối không chuyển ra nước ngoài khi chưa được cấp phép.
> - **Thứ hai:** PTSC nắm quyền sở hữu tuyệt đối **6 tài sản cốt lõi** — từ dữ liệu gốc, quy trình xử lý, bộ khóa mã hóa đến dữ liệu chủ — đảm bảo không lệ thuộc vào bất kỳ nhà cung cấp nào."

**➜ Câu dẫn sang Slide 3:** "Từ 6 nguyên tắc cứng đó, Tổng công ty đã tổ chức khảo sát thị trường thực tế như thế nào để chọn ra mô hình phù hợp?" *(Bấm `→`)*

---

### Slide 3 — Thực tế Khảo sát 5 Hãng Cloud & 10 SI (Phụ lục 1) ⏱ 1 phút
**Em nói:**
> "Tổng công ty đã làm việc chính thức trong 2 tháng qua **20 buổi đánh giá** với 5 hãng công nghệ đám mây hàng đầu thế giới và 10 đơn vị tích hợp lớn tại Việt Nam. Kết quả có 2 hãng (Google Cloud, Oracle) từ chối tham gia do chưa có đối tác triển khai phù hợp tại Việt Nam; 3 hãng còn lại (Microsoft, IBM, AWS) cùng 9/10 đơn vị tích hợp trong nước đã nộp đầy đủ phương án để chấm điểm theo 6 nguyên tắc."

**➜ Câu dẫn sang Slide 4:** "Tổng hợp từ 20 buổi khảo sát đó, thị trường hội tụ về 3 mô hình triển khai — và khi đặt lên bàn cân kỹ thuật lẫn chi phí, câu chuyện đánh đổi hiện ra rất rõ." *(Bấm `→`)*

---

### Slide 4 — Đánh giá 3 Mô hình: On-Premise vs On-Cloud vs Hybrid (Chương 2) ⏱ 1,5 phút
*(Mặc định mở tab `6 Tiêu chí Kỹ thuật`. Nói xong kỹ thuật thì **BẤM TAB `Chi phí Đầu tư & TCO`**.)*

**Em nói:**
> "Nếu đặt **100% tại chỗ (`On-Premise`)**, mình kiểm soát tuyệt đối nhưng đầu tư ban đầu rất nặng và thiếu sức mạnh AI. Ngược lại, nếu đưa **100% lên mây (`On-Cloud`)**, chi phí thuê bao hàng tháng phình rất nhanh theo dung lượng và vướng rủi ro pháp lý khi đưa dữ liệu gốc nhạy cảm ra ngoài Việt Nam.
>
> Vì vậy, phương án **Hybrid (Mô hình Lai)** là lựa chọn duy nhất đạt điểm tối ưu: **giữ toàn bộ dữ liệu gốc tại phòng máy nội bộ ở Việt Nam**, chỉ đưa dữ liệu sạch đã chuẩn hóa lên Cloud để khai thác báo cáo và AI."

*(👉 **Thao tác:** Bấm tab **`Chi phí Đầu tư & TCO`**.)*

> "Xét trên **Tổng chi phí sở hữu (TCO)** đến năm 2035, Hybrid cũng là mô hình tối ưu nhất vì không phải đầu tư dàn trải phần cứng GPU đắt đỏ tại chỗ ngay từ đầu."

**➜ Câu dẫn sang Slide 5:** "Một kiến trúc Hybrid hiệu quả không phải là nhân đôi hệ thống ở hai nơi, mà phải chia rạch ròi phân hệ nào nằm ở dưới đất và phân hệ nào đặt trên mây." *(Bấm `→`)*

---

### Slide 5 — Phân bổ 12 Phân hệ Chức năng: On-Premise vs Cloud ⏱ 1,5 phút
*(👉 **Thao tác:** Bấm lần lượt 3 nút lọc `Chỉ On-Prem` → `Chỉ Cloud` → `Luồng Đồng bộ 2 chiều`.)*

**Em nói:**
> "Trên bản đồ **12 phân hệ chức năng** của toàn nền tảng:
> - **Tại phòng máy nội bộ (`On-Premise`):** Giữ toàn bộ xương sống kết nối (**Trục tích hợp ESB #3**), giám sát an ninh (**SIEM #11**) và chuẩn hóa dữ liệu chủ (**MDM đầy đủ 10 chức năng #4**).
> - **Trên nền tảng đám mây (`Cloud`):** Chỉ đặt **AI / Machine Learning (#10)** và mở rộng chức năng công bố mã chuẩn (#9) lên mây.
> - **Giữa hai tầng** là luồng đồng bộ mã hóa 2 chiều: dữ liệu thô dừng lại ở Việt Nam, chỉ **Sản phẩm dữ liệu sạch** mới đi lên Cloud."

**➜ Câu dẫn sang Slide 6:** "Khi đã định vị xong 12 phân hệ nằm ở đâu, trước khi mua sắm hay lập trình, Chương 3 yêu cầu phải khảo sát dữ liệu thực tế và lập 5 bộ bản vẽ thiết kế chi tiết." *(Bấm `→`)*

---

## PHẦN 2 · BẢN VẼ THIẾT KẾ DỮ LIỆU & QUY CHUẨN — CHƯƠNG 3 (Slide 6 → 8)

### Slide 6 — Phạm vi Thiết kế Kiến trúc Dữ liệu & DDD (Chương 3) ⏱ 2 phút
**Em nói:**
> "Chương 3 quy định gói tư vấn thiết kế trước khi xây, áp dụng phương pháp **DDD *(Thiết kế hướng theo Miền Nghiệp vụ)*** — nghĩa là lấy chính nghiệp vụ thực tế của các phòng ban làm gốc chứ không làm theo kiểu kỹ thuật máy móc.
>
> Để Ban Lãnh đạo dễ hình dung, em lấy ngay một **ví dụ thực tế tại PTSC Quảng Ngãi** khi cùng nói về chữ **'Khách hàng'** và **'Doanh thu'**:
> - **Nếu KHÔNG làm DDD:** IT thấy trong *Fast ERP*, *MESX* và *HSEQ* đều có bảng lưu đối tác nên gộp thẳng thành 1 bảng chung. Hậu quả là khi lên báo cáo cho Sếp: bên *PM Cảng* hiểu khách hàng là hãng tàu/đại lý (tính doanh thu theo **ngày tàu rời cầu**), còn bên *ERP FAST* hiểu khách hàng là pháp nhân xuất hóa đơn & công nợ (tính doanh thu theo **ngày xuất hóa đơn VAT**) — ai cũng đúng theo phần mềm của mình nhưng **Ban Giám đốc nhìn vào thấy 2 con số lệch nhau**.
> - **Khi áp dụng 4 bước DDD ở cột trái:**
>   1. **Tách ranh giới mảng nghiệp vụ (`Subdomains & Bounded Contexts`):** Chia rõ 3 miền độc lập (*Miền Khai thác Cảng · Miền Tài chính Kế toán · Miền Vật tư/Cơ khí MESX*), chốt rõ thông số tàu/bến do Phòng Cảng làm chủ, mã số thuế/công nợ/hóa đơn do Phòng TCKT làm chủ, vật tư/bảo dưỡng do Phòng Kỹ thuật/Vật tư làm chủ.
>   2. **Chốt 'từ điển chung' giữa IT & Nghiệp vụ (`Ubiquitous Language`):** Phân biệt rạch ròi 2 chỉ tiêu trên Dashboard (*Sản lượng/Doanh thu tạm tính Cảng* theo ngày rời bến vs *Doanh thu ghi nhận Tài chính* theo hóa đơn FAST) và thống nhất đơn vị tính vật tư giữa MESX ↔ FAST (tránh bên lưu `Cái`, bên lưu `Bộ` hay `Kg`).
>   3. **Vẽ bản đồ phần mềm nói chuyện với nhau (`Context Mapping`):** Quy định rõ quy tắc liên thông qua trục ESB — ví dụ khi *HRM* thêm mới hoặc cho nghỉ 1 nhân viên thì tự động báo sang *E-Office* để cấp/khóa tài khoản trình ký và sang *FAST* để cập nhật danh sách lương, không cần nhập tay lại.
>   4. **Dò luồng & bắt điểm nghẽn (`Data Flow Mapping`):** Chỉ ra đúng chỗ cuối tháng nhân viên Cảng phải xuất Excel gửi Kế toán gõ tay lại vào FAST, hoặc danh sách nhân sự HRM đang lệch với FAST.
>
> Tóm lại, **DDD** giống như việc kỹ sư xây dựng ngồi họp với chủ nhà và từng phòng ban để chốt rõ công năng từng phòng + thống nhất tên gọi trước khi đặt bút vẽ **5 gói thiết kế chi tiết `(a → e)`** ở cột phải và nghiệm thu theo Phụ lục 3."

**➜ Câu dẫn sang Slide 7:** "Trong 5 bản vẽ đó, gói `(a)` là bộ khung xương sống quy định cách dữ liệu chảy qua 5 lớp và bộ máy con người quản trị ra sao." *(Bấm `→`)*

---

### Slide 7 — Kiến trúc Data Lakehouse 5 Lớp & Mô hình Data Governance ⏱ 2 phút
**Em nói:**
> "Bên trái là dòng chảy **Lakehouse 5 lớp**: thu thập ở Lớp 1 → làm sạch ở Lớp 2 → lưu phân tầng `RAW → CLEAN → GOLD` ở Lớp 3 → phục vụ BI/AI ở Lớp 4, dưới sự bảo vệ xuyên suốt của Lớp 5.
> - **Ví dụ dễ hiểu cho 3 tầng dữ liệu:** Một chứng từ dịch vụ cảng từ FAST/Cảng đi vào kho sẽ qua 3 bước: ở tầng **`RAW`**, hệ thống giữ nguyên bản gốc y hệt lúc kéo về để làm bằng chứng đối chiếu; sang tầng **`CLEAN`**, dữ liệu được lọc bỏ dòng trùng, chuẩn hóa định dạng ngày tháng và đơn vị tính; lên tầng **`GOLD`**, hệ thống tính sẵn bảng tổng hợp doanh thu thuần theo từng khách hàng/tháng để Power BI mở lên là chạy ngay trong vài giây.
>
> Bên phải là bộ máy quản trị 2 cấp (Tổng công ty và Đơn vị) phân rõ **Data Owner** (Ban Giám đốc đơn vị chịu trách nhiệm cuối cùng), **Data Steward** (kiểm soát chất lượng theo bộ tiêu chí chuẩn — khi thấy dữ liệu sai sẽ trả về để Key User sửa thẳng trên phần mềm gốc) và **Data Consumer** (người khai thác)."

**➜ Câu dẫn sang Slide 8:** "Sau gói `(a)`, 4 gói thiết kế còn lại từ `(b)` đến `(e)` quy định các chuẩn kỹ thuật bắt buộc cho từng đường truyền và bảng dữ liệu." *(Bấm `→`)*

---

### Slide 8 — Thiết kế ESB, ERD/Master Data, SSO/RBAC & Data Pipeline ⏱ 2 phút
*(👉 **Thao tác:** Bấm lần lượt 4 tab `(b) Trục ESB` → `(c) ERD & Master Data` → `(d) SSO & RBAC` → `(e) Data Pipeline`.)*

**Em nói:**
> "Ở Slide 8 này là **4 bộ bản vẽ quy chuẩn kỹ thuật** mà Nhà thầu phải hoàn thiện và nghiệm thu trước khi cài đặt phần mềm — cụ thể bên dưới từng mục sẽ làm những việc sau:
> - **Tab `(b)` Thiết kế Trục tích hợp ESB *(Quy chuẩn "Ngôn ngữ giao tiếp" giữa các phần mềm)*:** Bên dưới Nhà thầu chốt **hợp đồng bản tin** (gửi JSON/XML gồm trường nào, định dạng ngày `ISO-8601`, tiền tệ, đơn vị tính để mã `VT001` hiểu giống nhau giữa FAST và MESX), vẽ **luồng định tuyến** *(VD: tạo nhân viên mới trên HRM tự đẩy sang E-Office & FAST)*, và thiết kế **hàng đợi lỗi (`Retry / Dead Letter Queue`)** để khi rớt mạng thì bản tin chờ gửi lại, không mất dữ liệu.
> - **Tab `(c)` Thiết kế ERD & Master Data *(Thiết kế cấu trúc bảng kho & "Bản ghi vàng")*:** Bên dưới kỹ sư vẽ **3 tầng sơ đồ bảng (`Conceptual → Logical → Physical ERD`)** trong Lakehouse, áp dụng chuẩn hóa `3NF` kết hợp `Denormalization có kiểm soát` để Power BI chạy nhanh, thêm cột **lịch sử thời gian (`Temporal Data`)** *(VD: vật tư đổi giá hay nhân sự chuyển phòng qua nhiều năm vẫn truy vết được)*, và chạy **Data Profiling** rà trùng/thiếu để ra bộ **Master Data chuẩn**.
> - **Tab `(d)` Quy chuẩn SSO & RBAC *(Thiết kế "Khóa cửa" chi tiết)*:** Đấu nối giao thức xác thực (`OAuth2 / OIDC / SAML`) vào **Azure AD / Keycloak** sẵn có (kèm `MFA`), đồng thời kẻ **Ma trận phân quyền 3 chiều (`Vùng dữ liệu × Bảng/Dashboard × Quyền đọc/ghi/duyệt/che`)** — ví dụ kế toán viên chỉ xem chứng từ tài chính, không xem được bảng lương nhân sự và tự động che cột CCCD/lương nhạy cảm.
> - **Tab `(e)` Thiết kế Data Pipeline *(Bản vẽ "Đi dây" từng phần mềm)*:** Lập bảng **`Data Mapping` 1-1 tới từng cột** *(VD: cột `MA_KH` trong FAST đổ sang cột nào ở Lakehouse, cắt khoảng trắng/đổi kiểu ngày ra sao)*, chốt lịch chạy **`Batch`** (FAST chạy 23h đêm né giờ chốt sổ) hay **`Streaming`** (cân cảng/IoT), và thiết kế cơ chế **`Idempotency`** để nếu đứt WAN giữa chừng chạy lại không bị nhân đôi bản ghi."

**➜ Câu dẫn sang Slide 9:** "Đó là 4 bộ bản vẽ quy chuẩn trên giấy ở Chương 3; còn cụ thể bên dưới từng mục dùng công nghệ gì (`Airbyte, Debezium, MinIO, Iceberg, ESB, MDM 10 chức năng, Spark, Azure AD…`) thì từ **Slide 9 → 14** tiếp theo em sẽ đi sâu vào từng phân hệ." *(Bấm `→`)*

---

## PHẦN 3 · CHI TIẾT 12 PHÂN HỆ ON-PREM, CLOUD & HẠ TẦNG TCT (Slide 9 → 22)

### Slide 9 → 14 — Chi tiết Kỹ thuật 12 Phân hệ On-Premise (Chương 4 – Phần I) ⏱ 7 phút
*(Đi lần lượt qua Slide 9–14, giữ nhịp mạch lạc bằng câu nối giữa các nhóm phân hệ; giải thích rõ cơ chế kỹ thuật bên dưới bằng ví dụ thực tế để Ban Lãnh đạo nắm bản chất.)*

**Em nói:**
- **[Slide 9 — Phân hệ 1 Ingestion]:**
  > "Phân hệ 1 chịu trách nhiệm **kéo toàn bộ dữ liệu từ các nguồn hiện hữu về kho trung tâm**, xử lý đủ **5 nhóm nguồn thực tế** theo nguyên tắc chọn phương thức tối ưu nhất:
  > 1. **Nếu phần mềm có API chuẩn (REST/GraphQL):** Với nhu cầu kéo dữ liệu theo lịch về kho phân tích (Batch/Incremental), dùng **Airbyte / Apache NiFi / IBM StreamSets** (sẵn 400+ connector, tự động phân trang và cập nhật phần mới). Còn nếu cần liên thông 2 chiều tức thời giữa các phần mềm thì đi qua trục **ESB** ở slide kế tiếp.
  > 2. **Nếu phần mềm đóng, không có API hoặc API yếu:** Dùng **CDC (`Debezium` kết hợp `Airbyte`)** đọc gián tiếp từ cuốn *'sổ ghi chép phụ'* (`Transaction Log`) bằng tài khoản chỉ đọc (`read-only`) và có giới hạn tải (`throttling`).
  > 3. **Các nguồn còn lại (`Fallback`):** Truy vấn DB ngoài giờ hành chính, đọc file tự động qua **SFTP/Folder**, hoặc trích xuất dữ liệu từ **Email** đính kèm.
  > - **Ví dụ thực tế:** Lúc 17h chiều ngày 30 cuối tháng, phòng Kế toán đang chốt sổ trên ERP FAST. Nếu kéo dữ liệu kiểu cũ (bắn câu lệnh nặng đâm thẳng vào bảng đang giao dịch), FAST rất dễ bị chậm hoặc treo máy kế toán. Với **CDC**, hệ thống chỉ đọc log bên ngoài nên kế toán vẫn chốt sổ bình thường, **tuyệt đối không bị khóa bảng**."
  *➜ Dẫn sang Slide 10:* "Khi đã kéo được dữ liệu về an toàn, bài toán tiếp theo là lưu ở đâu để mở rộng không bị lệ thuộc hãng, và nối các phần mềm lại thế nào để bỏ cảnh nối tay 1-1." *(Bấm `→`)*

- **[Slide 10 — Phân hệ 2 Lakehouse & Phân hệ 3 ESB]:**
  > "Ở nửa trái là **Phân hệ 2 — Lưu trữ Lakehouse chuẩn mở**: dùng **MinIO (tương thích S3) + định dạng cột Parquet + lớp quản lý bảng Apache Iceberg** — toàn bộ dùng **mã nguồn mở Apache 2.0 (0 đồng bản quyền phần mềm**, chỉ đầu tư phần cứng và công triển khai). Bên trong **Apache Iceberg** có 4 cơ chế rất thông minh:
  > - **Giao dịch ACID (`Atomic Commit`):** Dữ liệu đang nạp dở thì người dùng vẫn chỉ thấy phiên bản hoàn chỉnh trước đó, không bao giờ đọc nhầm số liệu nửa vời.
  > - **Chụp ảnh & Tua ngược (`Snapshot / Time-travel / Rollback`):** Nếu pipeline đêm qua nạp nhầm dữ liệu, chỉ cần 1 lệnh tua ngược lại đúng trạng thái sạch tối hôm trước.
  > - **Đánh chỉ mục tự động (`Partitioning & Min/Max stats`):** Khi Sếp lọc báo cáo Quý 1/2026, hệ thống tự bỏ qua 95% file dữ liệu không liên quan nên chạy rất nhanh.
  > - **Tiến hóa lược đồ (`Schema Evolution`):** Mai mốt ERP thêm cột mới hay đổi tên cột, dữ liệu cũ không bị gãy. Nhờ chuẩn mở này, 5–10 năm sau PTSC mang toàn bộ lịch sử dữ liệu đi nơi khác được ngay mà không bị hãng khóa chân (`no vendor lock-in`).
  >
  > Còn ở nửa phải là **Phân hệ 3 — Trục tích hợp ESB** (`Apache Camel / WSO2 / IBM App Connect`). Thay vì nối tay 1-1 thành mạng nhện (sửa 1 phần mềm là đứt dây hàng loạt), mỗi phần mềm chỉ nối đúng 1 đường vào trục ESB. Bên trong trục ESB vận hành **5 bánh răng kỹ thuật**:
  > 1. **Phiên dịch định dạng (`Message Transformation`):** Dịch qua lại giữa XML/SOAP của phần mềm cũ, CSV của máy trạm, MQTT của cảm biến IoT sang chuẩn JSON/Avro thống nhất của PTSC.
  > 2. **Định tuyến thông minh (`Routing`):** Chọn luồng đồng bộ (`Request-Response`) khi cần phản hồi ngay (như tra cứu mã vật tư), hoặc bất đồng bộ qua hàng đợi (`Kafka / RabbitMQ`) khi đẩy sự kiện hàng loạt.
  > 3. **Cầu dao & Hàng đợi chống sập (`Timeout, Circuit Breaker, Retry & Backpressure`):** Ví dụ ERP FAST bảo trì 15 phút, MESX vẫn gửi lệnh xuất kho bình thường — trục ESB tự giữ tin nhắn trong hàng đợi an toàn, đợi FAST sống lại sẽ tự đẩy bù, **không mất dữ liệu và không làm treo MESX**.
  > 4. **Trạm soát vé (`Security`):** Kiểm tra `OAuth2 / JWT / SAML / API Key` cho mọi gói tin đi qua trục.
  > 5. **Camera giám sát & Quy trình triển khai (`ELK / Prometheus / Grafana + Git CI/CD`):** Toàn bộ luồng tích hợp được quản lý code trên Git, có bước Approve trước khi chạy thật và Rollback ngay nếu lỗi."
  *➜ Dẫn sang Slide 11:* "Có trục nối rồi nhưng cùng một vật tư hay khách hàng mà FAST đặt một mã, MESX đặt một mã khác thì vẫn không ghép báo cáo được — đó là lúc Phân hệ 4 MDM vào cuộc." *(Bấm `→`)*

- **[Slide 11 — Phân hệ 4 MDM (👉 Bấm nhấn `CN 04`, `CN 07`, `CN 09 · CLOUD`)]:**
  > "Phân hệ **MDM (Quản lý Dữ liệu Chủ)** chuẩn hóa các danh mục xương sống dùng chung toàn Tổng công ty (Khách hàng, Nhà cung cấp, Vật tư, Nhân sự, Tài sản) qua **10 chức năng cốt lõi**:
  > - Từ khâu thiết kế mô hình dữ liệu (`CN 01`), đồng bộ từ các nguồn (`CN 02`), làm sạch định dạng (`CN 03`) cho đến **rà trùng & hợp nhất (`CN 04 — Matching & Merging`)**.
  > - **Ví dụ minh họa:** Cùng một đối tác cung cấp dịch vụ nhưng bên kế toán FAST ghi mã `NCC-001`, bên MESX ghi `KH-118`, bên Cảng lại ghi tên viết tắt khác *(ví dụ minh họa)*. MDM tự đối chiếu mã số thuế/tên/địa chỉ, áp dụng luật ưu tiên nguồn chuẩn (`Survivorship`) để gộp thành một **Bản ghi vàng (`Golden Record`)** duy nhất.
  > - Sau đó lưu lịch sử phiên bản để có thể hoàn tác nếu sai (`CN 06 — Versioning/Rollback`), gửi người phụ trách nghiệp vụ bấm phê duyệt (`CN 07 — Workflow`), rồi mới **công bố ngược mã chuẩn về cho các phần mềm dùng chung (`CN 09` — chức năng duy nhất mở lên Cloud)**, kèm phân quyền 4 cấp chặt chẽ (`CN 10`). Đề xuất giữ kiến trúc mở: có thể dùng nền tảng hãng như IBM/SAP hoặc tự phát triển theo chuẩn mở để chủ động 100%."
  *➜ Dẫn sang Slide 12:* "Sau khi lưu trữ và chuẩn hóa dữ liệu chủ, hệ thống cần phân quyền chặt chẽ ai được xem cột nào và xử lý tính toán dữ liệu lớn ra sao." *(Bấm `→`)*

- **[Slide 12 — Phân hệ 5 RBAC, 6 IAM/SSO & 7 Transform]:**
  > "Phân hệ 5 và 6 đảm bảo **đúng người — đúng dữ liệu**:
  > - **IAM/SSO (#6):** Kết nối **Azure Active Directory** sẵn có của PTSC (hoặc Keycloak), hỗ trợ chuẩn `OAuth2 / OIDC / SAML` và bắt buộc xác thực đa lớp **MFA**.
  > - **RBAC/ABAC (#5):** Phân quyền sâu 4 lớp từ vùng dữ liệu → bảng → **đến từng dòng (`RLS`) và từng cột (`CLS`)**, tự động che mờ dữ liệu nhạy cảm (`Data Masking`).
  > - **Ví dụ thực tế:** Anh Trưởng phòng chỉ cần đăng nhập 1 lần bằng tài khoản Microsoft công ty là mở được báo cáo; xem báo cáo nhân sự thì chỉ thấy đúng nhân viên thuộc PQN (`RLS`), còn các cột nhạy cảm như lương hay số CCCD tự động bị che (`CLS`) nếu không thuộc diện được cấp quyền.
  > - **Transform (#7):** Dùng cụm **Apache Spark, Apache Flink, Airflow, dbt và Trino** xử lý song song: chạy theo lô (`Batch`) cho báo cáo tài chính cuối ngày, và xử lý luồng tức thời (`Streaming` với cơ chế cửa sổ thời gian `windowing`, `watermark` xử lý dữ liệu trễ `late data`) cho dữ liệu trạm cân cảng và cảm biến IoT."
  *➜ Dẫn sang Slide 13:* "Và toàn bộ phần xử lý đó cuối cùng phục vụ cho 3 đầu ra khai thác trực tiếp cho Lãnh đạo và nghiệp vụ." *(Bấm `→`)*

- **[Slide 13 — Phân hệ 8 Power BI, 9 NLP & 10 AI/ML]:**
  > "Đầu ra phục vụ khai thác gồm 3 lớp rõ ràng:
  > - **Power BI (#8):** Nền tảng báo cáo điều hành chuẩn hóa, dùng **On-Premises Data Gateway** kéo dữ liệu an toàn theo đúng quyền **RLS** của người đang xem báo cáo.
  > - **NLP tiếng Việt (#9):** Công cụ hỏi đáp dữ liệu bằng tiếng Việt tự nhiên (`Text-to-SQL / Metadata`) được đặt **cục bộ 100% tại On-Prem** — ví dụ Sếp gõ thẳng *'Cho tôi danh sách 5 khách hàng doanh thu cảng lớn nhất quý I'* thì hệ thống trả lời ngay trong mạng nội bộ, **tuyệt đối không gửi dữ liệu hay cấu trúc bảng mật ra ChatGPT hay AI bên ngoài**.
  > - **AI/ML (#10):** Các bài toán nặng như dự báo sản lượng cảng hay bảo trì dự đoán thiết bị thì đẩy dữ liệu đã làm sạch lên **Microsoft Fabric** để tận dụng `MLOps / AutoML`, tránh phải đầu tư cụm máy chủ GPU đắt đỏ tại chỗ."
  *➜ Dẫn sang Slide 14:* "Cuối cùng, để vận hành an toàn một hệ thống lớn như vậy thì không thể thiếu camera giám sát an ninh và bản đồ truy vết nguồn gốc dữ liệu." *(Bấm `→`)*

- **[Slide 14 — Phân hệ 11 SIEM & Phân hệ 12 Metadata Governance]:**
  > "Hai phân hệ cuối là lá chắn giám sát và minh bạch số liệu:
  > - **SIEM (#11):** Được cấp riêng **Node 7** cấu hình mạnh nhất cụm (`32 vCPU / 256 GB RAM / 4 TB SSD`), lưu trữ nhật ký kiểm toán (`Audit Log`) từ **6–12 tháng**, áp dụng các bộ luật phát hiện bất thường theo ngưỡng và chuỗi hành vi, kèm cơ chế phản ứng tự động có giới hạn tốc độ (`rate-limit`). Ví dụ 2 giờ sáng có tài khoản lạ tải hàng loạt danh sách khách hàng hay bảng giá, SIEM lập tức phát hiện bất thường, cảnh báo SOC và khóa phiên truy cập.
  > - **Metadata Governance (#12):** Dùng nền tảng quản trị siêu dữ liệu (`OpenMetadata / Apache Atlas / DataHub`) gắn **nhãn 6 chiều** (nghiệp vụ, kỹ thuật, phân loại bảo mật, chủ sở hữu, chất lượng, nguồn gốc), xây dựng **Từ điển nghiệp vụ (`Business Glossary`)** và **Bản đồ truy vết tới từng cột (`Column-level Lineage`)** — khi thấy 1 con số doanh thu trên Power BI nghi ngờ bị lệch, bấm vào là truy ngược ra ngay con số đó được cộng từ cột nào, bảng nào của FAST hay Cảng."

**➜ Câu dẫn sang Slide 15:** "Đó là toàn bộ 12 phân hệ ở tầng phần mềm. Câu hỏi tiếp theo là: với phần đặt trên đám mây, tại sao Tổng công ty không dùng Cloud trong nước mà lại chọn Microsoft Fabric?" *(Bấm `→`)*

---

### Slide 15 → 16 — Lựa chọn Nền tảng Cloud Quốc tế & Microsoft Fabric (Chương 4 – II) ⏱ 1,5 phút
**Em nói:**
> "Vì toàn bộ dữ liệu gốc nhạy cảm đã được giữ an toàn tại phòng máy ở Việt Nam rồi, nên tầng Cloud chỉ tập trung vào năng lực Big Data, AI và tính đồng bộ. Trên Slide 15, khảo sát chỉ ra Cloud nội địa hiện còn thiếu dịch vụ Spark/Delta/AutoML ngang tầm, thiếu shortcut đa đám mây và chưa đủ chứng chỉ quốc tế (`SOC 2 Type II / ISO 27017`).
>
> Sang **Slide 16**, trong 5 nền tảng Cloud quốc tế, **Microsoft Fabric đạt tuyệt đối 6/6 tiêu chí**, vì tận dụng trực tiếp **Microsoft 365, Power BI và Entra ID** đang chạy ổn định tại PTSC, đồng thời đồng bộ với chiến lược dữ liệu chung của Tập đoàn PVN."

**➜ Câu dẫn sang Slide 17:** "Chọn xong phần mềm và Cloud rồi, vậy phần cứng đặt tại Tổng công ty (Chương 5) được thiết kế thế nào để chịu tải cho cả Tổng công ty và các đơn vị thành viên?" *(Bấm `→`)*

---

### Slide 17 → 22 — Hạ tầng dHCI 8 Node, Lưu trữ 3 Bản, Bảo mật 7 Lớp & BOM TCT (Chương 5 & PL 2) ⏱ 4 phút
**Em nói:**
- **[Slide 17 — Truyền thống vs HCI vs dHCI]:**
  > "Dữ liệu Data Platform tăng dung lượng rất nhanh, nên hạ tầng tại chỗ chọn kiến trúc **dHCI (HCI phân tách)**.
  > - **Ví dụ dễ hiểu:** Cụm `HCI` truyền thống giống như mua máy tính nguyên bộ đóng kín — sau 2 năm dữ liệu Cảng và chứng từ phình từ `40 TB` lên `150 TB` dù CPU vẫn còn dư, mình vẫn bị ép mua cả bộ CPU+RAM+ổ cứng mới rất lãng phí. Còn **`dHCI`** tách riêng bộ não (`Compute`) và kho chứa (`Storage`), thiếu ổ cứng chỉ việc cắm thêm ổ SAN."
  *➜ Dẫn sang Slide 18:* "Cụ thể, cấu hình cụm máy chủ dHCI đặt tại Tầng 10 Cơ quan Tổng công ty có quy mô tài nguyên ra sao?" *(Bấm `→`)*
- **[Slide 18 — Tài nguyên 8 Node Logic, IOPS & Mạng]:**
  > "Cụm gồm **8 Node logic** (tổng `192 vCPU`, `1.088 GB RAM`), khởi điểm `40 TB` mở rộng trên `200 TB`, tốc độ `15.000–50.000 IOPS`, độ trễ SSD `≤ 1 ms`."
  *➜ Dẫn sang Slide 19:* "Quan trọng hơn cấu hình mạnh là chiến lược sao lưu để vừa không làm ảnh hưởng phần mềm sản xuất kinh doanh, vừa chống được mã hóa tống tiền." *(Bấm `→`)*
- **[Slide 19 — Lưu trữ 3 Bản Raw & CDP ≤ 10s]:**
  > "Dữ liệu gốc (`Raw Data`) được lưu **3 bản tại Việt Nam** (Trung tâm chính – Site dự phòng DR – Nền tảng On-Prem) nên mọi tác vụ phân tích tách rời hoàn toàn khỏi hệ thống SXKD; tích hợp sao lưu liên tục **CDP ≤ 10 giây** — ví dụ nếu không may lúc `10h05` có người bấm nhầm file chứa mã độc tống tiền (`ransomware`), hệ thống cho phép tua ngược dữ liệu về đúng thời điểm `10h04p50s` trước khi bị mã hóa từ bản sao đã khóa cứng không thể xóa."
  *➜ Dẫn sang Slide 20:* "Để vận hành 8 node logic và cơ chế sao lưu đó ngoài thực tế, phần cứng chi tiết được thiết kế thành 6 thành phần." *(Bấm `→`)*
- **[Slide 20 — Thiết kế Chi tiết Switch, Compute, SAN, VMware & Veeam]:**
  > "8 node logic chạy trên **4 máy chủ vật lý (`Compute`)**, nối qua **2 Core Switch `25/100GbE`**, **2 hệ thống SAN tách biệt** (`SSD/NVMe` tốc độ cao + `HDD` dung lượng lớn), ảo hóa **VMware vSphere (192 core)** và **Veeam v12 bất biến (`Immutable`)** khóa cứng bản sao lưu."
  *➜ Dẫn sang Slide 21:* "Phần cứng mạnh phải đi cùng lớp giáp an ninh và trung tâm giám sát vận hành tập trung." *(Bấm `→`)*
- **[Slide 21 — Bảo mật 7 Lớp & Phòng DOC]:**
  > "Toàn bộ hệ thống áp dụng **7 lớp bảo mật theo ISO 27001** (giữ nhật ký `6–12 tháng`, DLP chặn gửi Excel nhạy cảm qua email cá nhân) và được giám sát 24/7 bởi **Trung tâm Vận hành Dữ liệu (DOC)** với hệ thống 16 màn hình ghép tại TCT."
  *➜ Dẫn sang Slide 22:* "Và toàn bộ thiết bị, bản quyền, phòng DOC nói trên đều nằm trong phạm vi đầu tư của Tổng công ty ở Phụ lục 2." *(Bấm `→`)*
- **[Slide 22 — Phụ lục 2 BOM cấp TCT (👉 Bấm lướt 4 tab `Tổng quan` → `Hybrid` → `ATTT & DOC` → `Triển khai`)]:**
  > "Trên Slide 22 là bảng tổng hợp **5 nhóm BOM cấp TCT** — khẳng định với Ban Lãnh đạo rằng toàn bộ hậu phương lõi này do Tổng công ty đầu tư làm bệ đỡ chung cho các đơn vị."

**➜ Câu dẫn sang Slide 23:** "Với một hậu phương kỹ thuật đã được Tổng công ty thiết kế bài bản như vậy, khi về tới **PTSC Quảng Ngãi**, kiến trúc đấu nối cụ thể giữa mô hình đề xuất **L3 Tenant** và phương án dự phòng **L4 Spoke** khác nhau như thế nào?" *(Bấm `→`)*

---

## PHẦN 4 · CHI TIẾT KỸ THUẬT TRIỂN KHAI TẠI PTSC QUẢNG NGÃI (Slide 23 → 29)

### Slide 23 — Kiến trúc Dự kiến PQN: So sánh L3 Tenant vs L4 Spoke ⏱ 2,5 phút
*(👉 **Thao tác:** Mặc định ở tab **`1 · Kiến trúc L3 (Tenant)`** (bấm nhanh các nút lọc luồng con nếu cần), sau đó bấm sang **`2 · Kiến trúc L4 (Spoke)`** rồi chốt ở **`3 · Khác biệt L3 ↔ L4`**.)*

**Em nói:**
> - **Ở Tab 1 — Kiến trúc L3 Tenant *(phương án đề xuất GĐ đầu)*:** Tại Quảng Ngãi giữ nguyên **5 phần mềm hiện hữu (`FAST ERP, MESX, HSEQ, Cảng, E-Office`)**, chỉ tận dụng máy chủ sẵn có (`Dell R760xs`) dựng **1–2 máy ảo Agent nhẹ (`Debezium / Airbyte`)**, đẩy dữ liệu qua đường truyền **MPLS/SD-WAN mã hóa `mTLS`** vào **Landing Zone riêng** (nơi Data Owner PQN giữ nút `Approve/Reject`) và phân vùng **Tenant cách ly** trên Hub 8 node TCT.
> - **Bấm sang Tab 2 — Kiến trúc L4 Spoke *(phương án dự phòng)*:** Cụm máy chủ **dHCI Spoke (~5 node + SAN)** và kho lưu trữ/xử lý `RAW → SILVER` được dời xuống đặt tại Quảng Ngãi để xử lý dữ liệu lớn/OT tại chỗ, đường WAN chỉ gửi bảng tổng hợp về TCT. Tuy nhiên, **cả L3 lẫn L4 đều vẫn dùng chung 1 trục ESB Vùng 5, MDM 10 CN và Node 7 SIEM tại TCT** — không có ESB riêng tại đơn vị.
> - **Bấm sang Tab 3 — Khác biệt L3 ↔ L4:** Bảng này đối chiếu gọn 6 điểm khác nhau, trong đó điểm cốt lõi kiến nghị đi L3 trước là **L4 đòi hỏi tự đầu tư cụm dHCI/SAN và phải bổ sung 4–5 kỹ sư chuyên sâu K8s/Storage trực 24/7**."

**➜ Câu dẫn sang Slide 24:** "Dù đi theo hướng nào, bài toán thực tế nhất của Quảng Ngãi vẫn là **5 hệ thống nguồn đang chạy** — chúng ta cần biết từng hệ thống dự kiến nối vào trục chung bằng cách nào." *(Bấm `→`)*

---

### Slide 24 — 5 Hệ thống Nguồn PQN: Dự kiến Kết nối & Điểm cần Rà soát Sẵn ⏱ 1,5 phút
**Em nói:**
> "Trên bảng kỹ thuật 5 hệ thống của PQN *(dự kiến phục vụ khảo sát — triển khai chính thức khi có công văn & spec từ TCT)*:
> - **5 hệ thống hiện hữu tại PQN (`FAST ERP`, `MESX`, `HSEQ`, `Cảng`, `E-Office` — kèm rà soát thêm Excel nghiệp vụ/nguồn OT nếu còn dùng):** Xác định trước các điểm cần lưu ý khi TCT khảo sát — như khả năng trùng mã vật tư (`Fast ERP ↔ MESX`), gắn nhãn `PII` trên `HSEQ` theo chuẩn `ISO 27001`, và nguyên tắc chỉ mở `read-only` / đọc `Transaction Log` né giờ chốt sổ khi có lệnh chính thức từ TCT."

**➜ Câu dẫn sang Slide 25:** "Vậy nếu đi theo mô hình kiến nghị **L3 Tenant**, hệ thống L3 của PQN cụ thể gồm những lớp nào và cần đáp ứng yêu cầu kỹ thuật gì?" *(Bấm `→`)*

---

### Slide 25 — Cấu trúc & Yêu cầu Kỹ thuật Hệ thống L3 của PQN (vs L4) ⏱ 1,5 phút
*(👉 **Thao tác:** Mặc định mở tab `Hệ thống L3 Tenant`, sau đó bấm sang tab `Nếu lên L4 Spoke` để đối chiếu.)*

**Em nói:**
> "Nếu đi theo **L3 Tenant**, hệ thống của PQN được tổ chức gọn trong **3 lớp kỹ thuật**:
> 1. **Lớp Biên & Kết nối tại PQN:** Đường truyền `SD-WAN / MPLS / VPN IPSec` có dự phòng, `1–2 VM Agent` nhẹ (`Debezium / Airbyte` tận dụng server sẵn có), và chuẩn `Firewall / IP Whitelist / mTLS` *(chỉ mở khi có công văn TCT)*.
> 2. **Yêu cầu với 5 Phần mềm Nguồn:** `FAST ERP, MESX, HSEQ, Cảng, E-Office` mở cổng `read-only` / `Transaction Log` né giờ chốt sổ (hoặc API/Batch phù hợp) và giữ `Log Retention` đủ dài; gắn nhãn cột `PII` theo chuẩn `ISO 27001` TCT.
> 3. **Phân vùng Riêng PQN trên Hub TCT:** `Landing Zone` riêng có nút `Approve/Reject` độc lập, `Tenant Lakehouse` cách ly (`MinIO / Iceberg / Spark / Trino / dbt / MDM`) và Workspace `Power BI` có `RLS/CLS` — **hoàn toàn không cần đặt cụm `dHCI`, `ESB`, `K8s`, `SIEM` hay trực hạ tầng lõi 24/7 tại Quảng Ngãi**.
>
> Ngược lại, bấm sang tab **Nếu lên L4 Spoke** sẽ thấy hệ thống phải dựng thêm cả cụm `dHCI (~5 node) + SAN + Backup Immutable` và đội **4–5 kỹ sư trực 24/7** theo SLA của TCT."

**➜ Câu dẫn sang Slide 26:** "Vậy khi hệ thống L3 này chạy thật, **một dòng dữ liệu của PQN từ lúc nằm ở `FAST ERP / MESX / HSEQ / Cảng` cho tới lúc hiện lên `Power BI` của Sếp** sẽ đi qua từng trạm cụ thể nào?" *(Bấm `→`)*

---

### Slide 26 — Luồng Dữ liệu Chi tiết PQN: Từ 5 Phần mềm tới Power BI ⏱ 2 phút
*(👉 **Thao tác:** Trình bày Tab 1 (`Luồng Báo cáo 5 Trạm`), sau đó bấm sang Tab 2 (`Xử lý Reject & Hồi lưu Mã chuẩn`).)*

**Em nói:**
> - **Ở Tab 1 (`5 Trạm từ Nguồn → Power BI`):**
>   1. *Trạm 1–2 (Nguồn PQN → Vùng 5):* `VM Agent` kéo đúng các bảng/cột trong danh sách cho phép từ `FAST ERP, MESX, HSEQ, Cảng` qua kênh `SD-WAN` mã hóa `mTLS` về **Vùng 5 (`ESB / Kafka`)** làm băng chuyền vận chuyển.
>   2. *Trạm 3 (`Landing Zone` — Phòng đệm PQN):* Dữ liệu đậu lại tại `s3://pqn-landing/` để `Great Expectations / dbt` kiểm tra chất lượng tự động, `OpenMetadata` gắn 6 nhãn & đánh dấu cột `PII` (`CCCD, Lương, Y tế HSEQ`), rồi chờ **đầu mối Cấp 4 PQN bấm `Approve`** mới được đi tiếp.
>   3. *Trạm 4–5 (`Tenant PQN → Power BI`):* Tại `Tenant Lakehouse` cách ly (`MinIO/Iceberg`), `Spark/dbt` tra bảng đối chiếu MDM để làm sạch, quy đổi và **cắt/băm cứng `PII` tại On-Prem** trước khi đồng bộ phần sạch/tổng hợp lên `Microsoft Fabric`; trên Cloud, `Purview` tiếp tục gắn nhãn mật kinh doanh, còn Sếp PQN đăng nhập `SSO + MFA` mở `Power BI` xem đúng số của PQN.
> - **Bấm sang Tab 2 (`Xử lý Reject & Hồi lưu Mã chuẩn`):**
>   - Nếu có dòng lỗi (ví dụ thiếu Mã dự án ở `Fast ERP`, hoặc chưa che `CCCD`), gói dữ liệu bị **`Reject` vào vùng cách ly `Quarantine`** (tuyệt đối không trôi lên báo cáo) và bắn ticket về cho Key User **sửa trực tiếp tại phần mềm gốc (`SSOT`: `FAST ERP / MESX / HSEQ / Cảng`)** — nếu quá hạn chưa sửa hệ thống leo thang cảnh báo và nén lưu trữ lạnh (vẫn kéo bù `Backfill` lại được bất cứ lúc nào).
>   - Ở chiều ngược lại, `#4 MDM` lưu bảng đối chiếu trong DB riêng và qua `#3 ESB` **hồi lưu mã chuẩn 2 chiều** về `MESX / Cảng / E-Office`, còn chứng từ kế toán cũ trên `Fast ERP` vẫn giữ nguyên mã cũ 100%."

**➜ Câu dẫn sang Slide 27:** "Nhưng cụ thể **bên trong bảng đối chiếu mã đó làm sao xử lý hết cảnh lệch số giữa các phòng ban** mà lại không làm hỏng sổ sách kế toán cũ? Xin mời sang Slide 27." *(Bấm `→`)*

---

### Slide 27 — Chuẩn hóa Mã (`MDM`) & Từ điển Chỉ tiêu Đặc thù PQN ⏱ 2 phút
**Em nói:**
> "Slide 27 giải quyết thẳng câu hỏi lớn nhất của Ban Lãnh đạo: **Làm sao chấm dứt cảnh hai phòng báo hai con số?**
> - **Ở cột trái (`Bảng Đối chiếu Mã MDM Crosswalk`):**
>   - Cặp `VT-102` (*Van DN100 thép* bên `Fast ERP`) vs `M-884` (*Van DN100 inox* bên `MESX`): qua rà soát GĐ2B, PQN xác nhận **`KHÔNG TRÙNG`** → MDM tách 2 mã riêng và dạy thuật toán lần sau không gộp nhầm.
>   - Cặp `VT-205` (*Ống thép D114*, ĐVT `Mét` bên `Fast ERP`) vs `M-910` (*Ống phi 114*, ĐVT `Cây 6m` bên `MESX`): PQN xác nhận **`TRÙNG`** → MDM gộp thành **1 mã vàng `MDM-VT-205` (`Mét`)**, và tầng `Transform` tự động nhân `× 6` cho mọi phiếu xuất từ `MESX`.
>   - Quan trọng nhất: **chứng từ cũ 5–10 năm trên `Fast ERP` vẫn giữ nguyên `VT-205`**, tầng giữa tự tra bảng đối chiếu để cộng đúng báo cáo nhiều năm. Còn nếu mai mốt kho tạo mã mới `M-999`, hệ thống tự bắn qua `Kafka/API` vào hàng đợi MDM cho Data Steward PQN duyệt bổ sung.
> - **Ở cột phải (`Từ điển Chỉ tiêu Đặc thù PQN`):**
>   - Chốt ngay ở `GĐ2A` một công thức duy nhất cho từng chỉ tiêu: tách bạch rõ **`Doanh thu thuần` (`Fast ERP` — hóa đơn đã xuất chưa VAT)** với **`Sản lượng nghiệm thu` (`MESX / Cảng` — khối lượng nghiệm thu cơ khí / khai thác cảng)**; thống nhất **`Giá trị tồn kho`** (số lượng `MESX` × đơn giá `Fast ERP` lúc 23h59) và **`An toàn LTIR` (`HSEQ`)**. Trên `Power BI`, hai chỉ số nằm rạch ròi cạnh nhau và bấm vào là thấy công thức + nguồn gốc."

**➜ Câu dẫn sang Slide 28:** "Giải quyết xong bài toán số liệu, hai câu hỏi cuối cùng của Lãnh đạo là: **dữ liệu PQN đặt trên Hub TCT có chắc chắn không bị đơn vị khác xem chéo, và tình hình chi phí / mua sắm cập nhật đến `12/2026` ra sao?**" *(Bấm `→`)*

---

### Slide 28 — Bảo mật 4 Lớp cho PQN, `Combo 2 · Nhóm 3` & Chi phí Tham chiếu ⏱ 2 phút
**Em nói:**
> - **Ở cột trái (`4 Lớp Khóa Cách ly PQN trên Hub`):** Dữ liệu PQN giống như thuê **két sắt riêng trong cùng kho bạc của TCT**, khóa chặt bằng **4 lớp**: *(1)* Khóa tầng đĩa `MinIO S3 Policy` (`s3://pqn-*`, đơn vị khác gọi sang bị chặn `403`); *(2)* Khóa truy vấn `Azure AD + RBAC/RLS/CLS`; *(3)* Gắn **6 nhãn** tại Landing Zone & cắt/băm cứng `PII` (`CCCD, Lương, Y tế HSEQ`) trước khi lên Cloud; *(4)* Tách quyền Admin Cấp 5 TCT (chỉ bảo trì hạ tầng, không được xem báo cáo kinh doanh và bị `SIEM` ghi vết 100%), còn Ban Giám đốc PQN (`Cấp 3`) giữ nút dừng chia sẻ.
> - **Ở cột phải (`Vị trí PQN theo PDT27 & 12/2026` + `Chi phí Tham chiếu L3 vs L4`):**
>   - Theo cập nhật mới nhất `12/2026`, lõi CQTCT tới `03/2027` mới Go-live ESB, lớp `Multi-tenant` đang mô phỏng trình duyệt & *deal giá sỉ*. TCT chỉ mua tập trung `Combo 1` cho `6 Chi nhánh`; **PQN thuộc `Combo 2`** (giữ `FAST ERP, MESX, HSEQ, Cảng, E-Office`) nên **tự mua theo giá sỉ TCT deal**.
>   - Khuyến nghị chọn **`Nhóm 3`** (mua sắm từ `30/06/2027`, Go-live `09–12/2027`) để đủ thời gian làm thủ tục an toàn và học kinh nghiệm Nhóm 1–2, thay vì `Nhóm 2` (phải mua xong trước `05/2027` rất gấp).
>   - Đối chiếu tham chiếu thị trường: chọn **`L3 Tenant`** giúp PQN tránh ngay khoảng **`5,6 – 12 tỷ VNĐ` năm đầu** (gồm cụm `dHCI 5 node ~3,8–8,9 tỷ` và `4–5 kỹ sư trực 24/7 ~1,8–3,0 tỷ/năm`), đơn giá chính thức chờ kết quả *deal giá sỉ* & GĐ2A."

**➜ Câu dẫn sang Slide 29:** "Cuối cùng, để PQN chủ động chuẩn bị trước khi TCT gửi công văn khảo sát xuống, Slide 29 tổng hợp cấu trúc **Phiếu khảo sát 11 phần (`A–L`)** của nhà thầu cùng **5 điểm kỹ thuật cần chờ TCT làm rõ**." *(Bấm `→`)*

---

### Slide 29 — Khung Chuẩn bị Phiếu Khảo sát (`A–L`) & 5 Điểm Chờ TCT ⏱ 2 phút
**Em nói:**
> "Ở cột trái là **4 cụm thông tin từ Phiếu khảo sát 11 phần (`Phần A → L`) và 8 tài liệu gửi kèm (`Phần L`)** mà nhà thầu/TCT dùng để đánh giá đơn vị thành viên:
> - **Phần B–C–D–E–F:** Kê 5 phần mềm (`FAST ERP, MESX, HSEQ, Cảng, E-Office`) + Excel nghiệp vụ chính, Top 5 nhu cầu tích hợp (`C2`), hiện trạng danh mục (`D1`), báo cáo gửi TCT (`E1`) và khối lượng dữ liệu chuyên ngành (`F1` — căn cứ chốt `L3/L4`).
> - **Phần G & I:** Thông số đường truyền `SD-WAN/VPN`, server sẵn có (`G`) và hiện trạng dữ liệu cá nhân/nhạy cảm, chuẩn `ISO`, hồ sơ BVDLCN (`I1–I9`).
> - **Phần H & K:** Dự kiến bộ máy 7 vai trò ở bảng `H7` và hình thức đầu tư/ngân sách 2027 (`K5–K6`).
> - **Phần L:** 8 tài liệu gửi kèm (sơ đồ tổ chức, sơ đồ mạng/hệ thống, tài liệu API/DB 5 PM hiện hữu, mẫu báo cáo TCT, mẫu danh mục KH/NCC/VT, quy chế nội bộ, hồ sơ ATTT, kế hoạch CĐS).
>
> Ở cột phải là nguyên tắc phối hợp rõ ràng: **PQN chủ động rà sẵn hiện trạng nội bộ theo khung `A–L`, còn mọi thao tác mở cổng mạng, cấp user `read-only` hay cài Agent chỉ thực hiện khi có công văn & bộ chuẩn chính thức từ TCT**, kèm **5 điểm cần chờ TCT làm rõ**: *(1) Tiến độ lõi `03/2027`, mô hình `Multi-tenant` & đơn giá deal giá sỉ; (2) Lịch ban hành Quy định tích hợp, Chuẩn `ISO 27001` & Master Data; (3) Phương thức kết nối `CDC/API/File` từng PM & cơ chế Landing Zone; (4) Định hướng `Combo 2` dài hạn `Fast ERP` & mốc `Nhóm 2/3`; (5) Ngưỡng sizing `L3/L4` & công thức phân bổ chi phí.*
>
> Em xin kết thúc phần giải trình kỹ thuật chuyên sâu, rất mong nhận được câu hỏi hoặc chỉ đạo thêm từ Giám đốc và Ban Lãnh đạo ạ!"

---

## PHỤ LỤC A · BẢN ĐỒ RÚT GỌN 15 PHÚT (FAST-TRACK KHI CẦN GIẢI THÍCH NHANH)

Khi Lãnh đạo chỉ cần nắm nhanh **"bên dưới kỹ thuật có chắc chắn không & hệ thống L3 PQN chạy thế nào"** sau khi đã nghe file `.pptx` chính, bấm `G` đi qua các slide xương sống sau:

| Chặng | Slide giữ lại | Trọng tâm trình bày | Thời lượng |
|---|---|---|---|
| **1. Nguyên tắc & Hybrid** | **S2 → S4 → S5** | Raw Data 100% tại VN, vì sao chọn Hybrid (tab TCO) & phân bổ 12 phân hệ | 3 phút |
| **2. Công nghệ lõi & MDM** | **S9 → S11 → S14** | CDC đọc Log không khóa DB nguồn, MDM 10 CN (bấm `CN09 Cloud`), SIEM Node 7 | 3 phút |
| **3. Cloud & Hạ tầng TCT** | **S16 → S17 → S19 → S21** | MS Fabric 6/6, vì sao dHCI, 3 bản Raw + CDP ≤ 10s, Bảo mật 7 lớp & DOC | 3 phút |
| **4. Hệ thống PQN (chi tiết)** | **S23 → S25 → S26 → S27 → S28 → S29** | **L3 vs L4**, Cấu trúc L3 PQN, Luồng 5 trạm & Reject, MDM + Từ điển PQN, Bảo mật 4 lớp + Combo 2/Nhóm 3 & Phiếu A–L | 6 phút |

---

## PHỤ LỤC B · NGÂN HÀNG 12 CÂU HỎI PHẢN BIỆN & TRẢ LỜI BỎ TÚI (Q&A)

### A. Nhóm câu hỏi về PTSC Quảng Ngãi
**1. *“Đưa dữ liệu lên Hub của Tổng công ty thì Quảng Ngãi có mất quyền kiểm soát không? Đơn vị khác có nhìn thấy số liệu của mình không?”***
- **Mở lại:** Slide 23 (Tab L3) & PPTX Slide 6.
- **Trả lời:** Dạ không mất quyền kiểm soát. Trên Hub TCT, dữ liệu PQN nằm trong **phân vùng Tenant riêng cách ly bằng RBAC/ABAC** và audit log SIEM tách riêng theo từng đơn vị. Trước khi vào kho dùng chung, gói dữ liệu phải qua **Landing Zone riêng của PQN** do Data Owner (Ban Giám đốc PQN) giữ nút **Approve / Reject** và có quyền dừng chia sẻ ngay lập tức.

**2. *“Kéo dữ liệu từ Fast ERP, MESX hay HSEQ có làm chậm hay treo phần mềm lúc anh em đang làm việc, nhất là giờ chốt sổ cuối tháng không?”***
- **Mở lại:** Slide 9 & Slide 24.
- **Trả lời:** Dạ không nhờ cơ chế **CDC (đọc Transaction Log)** và **điều phối theo tải**. Hệ thống đọc từ sổ nhật ký phụ hoặc kéo batch ngoài giờ chốt sổ kế toán bằng tài khoản `read-only`, tránh tuyệt đối hiện tượng khóa bảng (`lock DB`).

**3. *“Quảng Ngãi mình là đơn vị lớn (Nhóm 4), sao không lên luôn L4 Spoke cho chủ động mà lại chọn L3 Tenant?”***
- **Mở lại:** Slide 23 (bấm Tab 2 `L4` & Tab 3 `Khác biệt L3 ↔ L4`) & Slide 25 (tab `L4`).
- **Trả lời:** Dạ có 3 lý do kỹ thuật thực tế: (1) L4 đòi hỏi đạt đủ 4 điều kiện bắt buộc nhưng **vẫn không có trục ESB riêng** (vẫn dùng ESB Vùng 5 TCT); (2) L4 buộc tự đầu tư cụm dHCI/SAN/Immutable Backup tại chỗ; (3) L4 đòi hỏi thêm **4–5 kỹ sư chuyên sâu K8s/Storage/Lakehouse trực 24/7** — biên chế IT hiện tại của PQN chưa gánh được mà không ảnh hưởng 5 hệ thống đang chạy. Đi L3 trước là bước đi an toàn nhất; sau này phát sinh nhu cầu thực tế vẫn nâng cấp được sau GĐ2A.

**4. *“Mình có phải mua phần mềm mới hay tuyển thêm nhiều người IT nếu đi L3 không?”***
- **Mở lại:** Slide 23 (Tab 1 `L3`) & Slide 25 (tab `L3`).
- **Trả lời:** Dạ **không phải mua thay thế 5 phần mềm đang chạy** và **không phải tuyển đội trực hạ tầng 24/7**. Tại PQN chỉ tận dụng 1–2 VM nhẹ trên server Dell R760xs sẵn có để cài Agent, còn toàn bộ hạ tầng lõi 24/7 do Cấp 5 TCT gánh.

### B. Nhóm câu hỏi kỹ thuật sâu về Giải pháp của TCT
**5. *“Microsoft Fabric chưa có Data Center tại Việt Nam (đặt ở Singapore/Hong Kong), dùng có vi phạm Luật An ninh mạng & Luật BVDLCN 91/2025 không?”***
- **Mở lại:** Slide 5 & Slide 19.
- **Trả lời:** Dạ không vi phạm nhờ kiến trúc **Hybrid Data Platform**. `100% Raw Data`, dữ liệu gốc giao dịch và thông tin cá nhân chưa xử lý được giữ lại, che PII và kiểm duyệt hoàn toàn trên cụm On-Premise tại Việt Nam (lưu 3 bản: DC – DR – On-Prem Platform). Chỉ **Data Product sạch (GOLD)** đã duyệt mới đẩy lên OneLake cho BI và AI/ML.

**6. *“Tại sao TCT không chọn Cloud nội địa (Viettel, FPT, CMC) cho yên tâm mà chọn Cloud quốc tế?”***
- **Mở lại:** Slide 15.
- **Trả lời:** Vì dữ liệu nhạy cảm đã giữ lại ở On-Prem trong nước rồi. Tầng Cloud cần sức mạnh Big Data, AI/ML và governance hiện đại — trong khi khảo sát TCT chỉ ra Cloud nội địa còn thiếu dịch vụ Spark/Delta/AutoML ổn định ngang tầm, thiếu native shortcut đa đám mây, thiếu governance tầm Purview và chưa đạt đủ chứng chỉ quốc tế SOC 2 Type II / ISO 27017.

**7. *“Tại sao trong 5 Cloud quốc tế lại chọn Microsoft Fabric thay vì AWS hay Google Cloud?”***
- **Mở lại:** Slide 3 & Slide 16.
- **Trả lời:** Google Cloud (và Oracle) từ chối tham gia khảo sát do chưa có đối tác triển khai phù hợp. Khi chấm điểm 6 tiêu chí, **Microsoft Fabric đạt tuyệt đối 6/6** vì PTSC đang dùng sẵn M365, Power BI và Azure AD (Entra ID) — kế thừa luôn license và quản trị định danh, đồng bộ với chiến lược dữ liệu PVN.

**8. *“Tại sao hạ tầng On-Prem không mua HCI cho gọn mà lại chọn dHCI phức tạp hơn?”***
- **Mở lại:** Slide 17.
- **Trả lời:** Dữ liệu Data Platform phình dung lượng rất nhanh (`40 TB → >200 TB`). Dùng HCI truyền thống thì thiếu ổ cứng vẫn bị ép mua kèm CPU/RAM nguyên node gây lãng phí lớn, và hiệu năng SDS không ổn định bằng SAN chuyên dụng ở mức `15K–50K IOPS`. **dHCI** tách độc lập Compute & Storage để thiếu gì nâng nấy, nhưng vẫn quản trị trên 1 giao diện có AI tối ưu.

**9. *“Sao bảng tài nguyên Chương 5 ghi 8 Node mà Phụ lục 2 BOM lại mua 4 Server vật lý?”***
- **Mở lại:** Slide 18 & Slide 20 (hoặc Tab II.2.2 Slide 22).
- **Trả lời:** **8 Node** (`192 vCPU, 1.088 GB RAM`) là **8 Node logic (VM) phân theo chức năng workload**. Khi triển khai vật lý trên cụm dHCI chạy **VMware vSphere (192 license core)**, 8 node logic này chạy trên **4 máy chủ vật lý (`Compute Nodes`)** kết nối 2 hệ SAN tách biệt và 2 Core Switch — tối ưu phần cứng mà vẫn đảm bảo HA/vMotion/DRS.

**10. *“Sao Node 7 (SIEM) lại cấp tới 256 GB RAM và 4 TB SSD — lớn nhất cả cụm?”***
- **Mở lại:** Slide 14 & Slide 18.
- **Trả lời:** Vì SIEM phải thu thập, parse và đối chiếu quy tắc bất thường thời gian thực trên toàn bộ log từ tường lửa, mạng, OS, ứng dụng và truy cập dữ liệu toàn hệ thống (giữ log tối thiểu 6–12 tháng). Cấp thấp hơn sẽ gây nghẽn index và báo động trễ khi có sự cố.

**11. *“Tại sao không triển khai thư viện Machine Learning ở On-Prem luôn?”***
- **Mở lại:** Slide 5 & Slide 13.
- **Trả lời:** Huấn luyện AI/ML cần phần cứng GPU rất đắt, nhanh lỗi thời và tải chạy theo đợt không đều. Đẩy Phân hệ #10 lên **Microsoft Fabric Cloud-Native** giúp dùng đến đâu trả đến đó và tận dụng luôn bộ công cụ MLOps/Copilot mới nhất.

**12. *“MDM nên mua hãng lớn (IBM/SAP) hay để nhà cung cấp tự phát triển?”***
- **Mở lại:** Slide 11.
- **Trả lời:** Hồ sơ kỹ thuật TCT giữ phương án mở cho cả hai hướng để tối ưu cạnh tranh đấu thầu: dùng giải pháp thương mại (IBM InfoSphere MDM, SAP MDG…) hoặc nhà cung cấp tự phát triển — nhưng **bắt buộc đáp ứng đầy đủ 10 chức năng kỹ thuật**, minh bạch chuẩn tích hợp mở và cam kết bảo trì dài hạn.
