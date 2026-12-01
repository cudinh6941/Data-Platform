# KỊCH BẢN THUYẾT TRÌNH — KỸ THUẬT PTSC DATA PLATFORM & ĐỊNH HƯỚNG TRIỂN KHAI TẠI PTSC QUẢNG NGÃI

> **Slide đi kèm:** `slide-de-xuat-ky-thuat-tct-data-platform.html` (**38 slides · 8 Phần**)
> **Tài liệu nguồn:**
> 1. `Data Platform/01_Bao cao ky thuat/TCT_Bao cao de xuat ky thuat Data Platform_Final.docx` (5 Chương + 2 Phụ lục kỹ thuật cấp TCT)
> 2. Hồ sơ hiện trạng & định hướng triển khai tại **PTSC Quảng Ngãi** (6 hệ thống nguồn, L3 Tenant vs L4 Spoke, cơ chế đầu tư PA3, 73 mục khảo sát)
>
> **Đối tượng nghe:** Ban Giám đốc & Ban Lãnh đạo PTSC Quảng Ngãi *(xưng **em / Team IT**)*
> **Mục tiêu buổi báo cáo:**
> 1. Giúp Lãnh đạo **hiểu đúng bản chất Data Platform là gì** (không mơ hồ, không kỳ vọng sai).
> 2. Trình bày **đầy đủ chiều sâu kỹ thuật** của nền tảng TCT — đi từ bức tranh kiến trúc tổng quan (Hình 3.1) đến chi tiết 12 phân hệ, Cloud và hạ tầng dHCI — để Lãnh đạo thấy rõ hậu phương đã thiết kế bài bản và **Team IT nắm chắc từng thành phần kỹ thuật**.
> 3. Đề xuất **định hướng cho PTSC Quảng Ngãi (L3 Tenant vs L4 Spoke)**, **hệ thống dự kiến 6 phần mềm**, **Team IT phải làm cụ thể việc gì**, và **xin Ban Lãnh đạo chốt 4 quyết định ngay**.
>
> **Thời lượng:** **35–40 phút** (Bản đầy đủ 38 slide) · **18–20 phút** (Bản rút gọn — xem bảng Fast-Track ở Phụ lục A)
> **Phím tắt:** `→` / `Space` sang trang · `←` lùi trang · `G` mở Jump Menu · `N` xem Speaker Notes · Bấm tên **Phần** ở thanh đáy để nhảy nhanh.

---

## 0. NGUYÊN TẮC NÓI ĐỂ LÃNH ĐẠO NGHE KỸ THUẬT MÀ KHÔNG NGÁY NGỦ

1. **Kỹ thuật sâu nhưng luôn gắn "dịch nghĩa quản trị":** Khi nhắc thuật ngữ chuẩn trong hồ sơ TCT (*Hybrid, CDC, ESB, Iceberg, MDM, dHCI, SIEM, CDP*), luôn kèm ngay 1 vế giải thích tác dụng thực tế:
   - *CDC đọc Transaction Log* → "đọc từ sổ ghi chép phụ của CSDL, không làm chậm hay khóa phần mềm lúc kế toán đang chốt sổ".
   - *ESB* → "trục giao tiếp trung tâm, nhập 1 lần dùng chung, bỏ mạng nhện nối tay 1-1".
   - *MDM / Golden Record* → "bộ mã chuẩn duy nhất dùng chung cho FAST, MESX, Cảng, Bán hàng".
   - *dHCI* → "hạ tầng tách riêng tính toán và ổ cứng để thiếu gì nâng nấy, không lãng phí".
   - *CDP ≤ 10 giây + Veeam Immutable* → "chụp lưu liên tục từng chục giây và khóa cứng bản sao chống ransomware mã hóa".
   - *L3 Tenant* → "thuê phòng riêng có khóa ngay trên cụm máy chủ 8 node của TCT, PQN giữ nút duyệt mà không phải mua cụm máy chủ mới".
2. **Minh bạch tuyệt đối các điểm chưa chốt:**
   - Ví dụ `NCC-001` / `KH-118` ở Slide 2: luôn nói rõ **"đây là ví dụ minh họa"**.
   - Chi phí L3 vs L4 ở Slide 31: luôn nói rõ **"đây là ước tính tham chiếu thị trường cho 4 PM riêng, không phải báo giá chính thức PTSC — số chốt có sau khảo sát GĐ2A"**.
   - Cấp chính thức (L3 hay L4) và tỷ lệ % chia tiền Phương án 3: nói rõ **"hiện chưa chốt, sẽ thống nhất với Đoàn TCT tại GĐ2A"**.
3. **7 điểm bấm tương tác "ăn tiền" trên slide (nhớ bấm khi nói):**
   - **Slide 5:** Tab `6 Tiêu chí Kỹ thuật` ↔ `Chi phí Đầu tư & TCO`
   - **Slide 6 (Hình 3.1):** 4 nút lọc sơ đồ động `Toàn cảnh` → `1 · Đơn vị → Hub` → `2 · Publishing → Cloud` → `3 · SSO & Bảo mật`
   - **Slide 7:** 3 nút lọc SVG `Chỉ On-Prem` → `Chỉ Cloud` → `Luồng Đồng bộ 2 chiều`
   - **Slide 10:** 4 tab thiết kế Chương 3 `(b) ESB` → `(c) ERD` → `(d) SSO/RBAC` → `(e) Pipeline`
   - **Slide 13:** 10 ô MDM — bấm nhấn vào `CN 04`, `CN 07`, và đặc biệt **`CN 09 · CLOUD`**
   - **Slide 28:** 3 nút lọc SVG 3 tầng PQN (`4 PM riêng PQN` → `E-Office & HRM TCT` → `Hồi lưu Mã chuẩn & BI`)
   - **Slide 32:** 2 tab `Đi theo L3 Tenant` ↔ `Nếu lên L4 Spoke`

---


## PHẦN 0 · TỪ THỰC TRẠNG ĐẾN BẢN CHẤT CỦA DATA PLATFORM (Slide 1 → 3)

### Slide 1 — Trang bìa: Kỹ thuật Data Platform & Định hướng PQN ⏱ 1 phút
**Em nói:**
> "Kính thưa Giám đốc và Ban Lãnh đạo PTSC Quảng Ngãi. Trong quá trình chuyển đổi số của bất kỳ doanh nghiệp nào, các đơn vị thường đi qua một quy luật chung: khi mỗi phòng ban đầu tư một phần mềm chuyên biệt để giải quyết tốt nghiệp vụ riêng, thì theo thời gian, dữ liệu lại bị phân mảnh thành từng ốc đảo độc lập.
>
> Hôm nay, đại diện Team IT xin báo cáo tổng thể về **Giải pháp Kỹ thuật PTSC Data Platform** theo hồ sơ của Tổng công ty và **Định hướng triển khai tại PTSC Quảng Ngãi**, nhằm làm rõ 3 trọng tâm: bản chất Data Platform là gì, nền tảng kỹ thuật của Tổng công ty được thiết kế bài bản ra sao, và PTSC Quảng Ngãi cần đi theo hướng nào trong thời gian tới."

*(Bấm `→` sang Slide 2.)*

---

### Slide 2 — 3 Nỗi đau Hiện tại & Data Platform thực chất là gì? ⏱ 2 phút
**Em nói:**
> "Nhìn vào thực tế tại đơn vị mình: PTSC Quảng Ngãi đang vận hành 6 phần mềm — gồm 4 phần mềm riêng (*Cảng, ERP FAST, MESX, HSEQ*) và 2 hệ thống dùng chung của Tổng công ty (*E-Office, HRM*). Vì các phần mềm này chưa có trục liên thông, toàn PTSC đang phải duy trì tới **310 báo cáo tổng hợp thủ công bằng Excel**, vừa chậm trễ, vừa dễ phát sinh sai lệch khi cùng một đối tượng lại mang hai mã khác nhau — chẳng hạn ví dụ minh họa như một nhà cung cấp có thể mang mã `NCC-001` bên FAST nhưng lại là `KH-118` bên MESX.
>
> Để hiểu đúng giải pháp, điều quan trọng nhất cần thống nhất là **bản chất của Data Platform**: nó **không phải** một phần mềm tác nghiệp mới để thay thế FAST hay MESX. Ngược lại, nó là **lớp hạ tầng trung gian dùng chung** đặt ở phía sau, giữ nguyên toàn bộ 6 phần mềm hiện hữu và thói quen làm việc của CBNV, chỉ làm nhiệm vụ thu thập, làm sạch và chuẩn hóa dữ liệu về một nguồn thống nhất theo đúng **6 chữ vàng: *Đúng · Đủ · Sạch · Sống · Thống nhất · Dùng chung***. Nhờ đó, Ban Lãnh đạo có thể xem báo cáo tổng hợp tức thời thay vì chờ ghép Excel thủ công, số liệu truy vết được nguồn gốc rõ ràng, **đơn vị chủ động kiểm duyệt** trước khi dữ liệu đi vào kho dùng chung — và đây là **điều kiện bắt buộc để đơn vị đạt Chuyển đổi số Mức 3–5**."

**➜ Câu dẫn sang Slide 3:** "Và với bất kỳ hệ thống dữ liệu dùng chung nào, niềm tin về an toàn và chủ quyền dữ liệu luôn là điều kiện tiên quyết. Đó là lý do Chương 1 đặt ra 6 mục tiêu và 6 nguyên tắc cốt lõi." *(Bấm `→`)*

---

### Slide 3 — 6 Mục tiêu Trọng tâm & 6 Nguyên tắc Kỹ thuật (Chương 1) ⏱ 1,5 phút
**Em nói:**
> "Ở cột trái là **6 mục tiêu trọng tâm** đi theo đúng chu trình sống của dữ liệu: *Tích lũy – Tích hợp – Đồng bộ – Phân cấp – Phân tích – Quản trị*.
>
> Đi kèm với đó là **6 nguyên tắc cứng ở cột phải** để bảo vệ tuyệt đối cho Tổng công ty và từng đơn vị thành viên. Trong đó có hai cam kết mang tính nền tảng:
> - **Thứ nhất:** Toàn bộ dữ liệu gốc (`Raw Data`) bắt buộc phải lưu trữ và xử lý **trong lãnh thổ Việt Nam**, không chuyển ra nước ngoài khi chưa được cấp phép.
> - **Thứ hai:** PTSC nắm quyền sở hữu tuyệt đối toàn bộ tài sản cốt lõi — từ dữ liệu gốc, quy trình xử lý, bộ khóa mã hóa đến dữ liệu chủ — đảm bảo chủ động hoàn toàn và không bị phụ thuộc vào bất kỳ nhà cung cấp nào."

**➜ Câu dẫn sang Slide 4:** "Với bất kỳ hệ thống phần mềm quy mô lớn nào, việc lựa chọn đúng mô hình kiến trúc ngay từ đầu là yếu tố mang tính sống còn — bởi nếu chọn sai kiến trúc, chi phí sửa đổi và mở rộng về sau sẽ lớn gấp nhiều lần." *(Bấm `→`)*

---

## PHẦN 1 · KHẢO SÁT & LỰA CHỌN MÔ HÌNH KIẾN TRÚC HYBRID (Slide 4 → 7)

### Slide 4 — Thực tế Khảo sát 5 Hãng Cloud & 10 SI (Phụ lục 1) ⏱ 1 phút
**Em nói:**
> "Nhận thức rõ tầm quan trọng của việc chọn đúng kiến trúc, Tổng công ty đã triển khai khảo sát thị trường một cách bài bản trong 2 tháng qua **20 buổi làm việc chính thức** với 5 hãng công nghệ đám mây hàng đầu thế giới và 10 đơn vị tích hợp lớn tại Việt Nam.
>
> Kết quả khảo sát cho thấy: có 2 hãng là Google Cloud và Oracle từ chối tham gia do chưa có đối tác triển khai phù hợp tại Việt Nam; 3 hãng còn lại (Microsoft, IBM, AWS) cùng 9/10 đơn vị tích hợp trong nước đều đã gửi phương án kỹ thuật chi tiết, tạo cơ sở dữ liệu khách quan cho bước đánh giá mô hình."

**➜ Câu dẫn sang Slide 5:** "Từ kết quả khảo sát đó, thị trường hội tụ về 3 mô hình kiến trúc phổ biến — và khi đặt lên bàn cân theo 6 nguyên tắc của PTSC, câu chuyện đánh đổi hiện ra rất rõ." *(Bấm `→`)*

---

### Slide 5 — So sánh 3 Mô hình: On-Premise vs On-Cloud vs Hybrid (Chương 2) ⏱ 2 phút
*(Mặc định mở tab `6 Tiêu chí Kỹ thuật`. Nói xong kỹ thuật thì **BẤM TAB `Chi phí Đầu tư & TCO`**.)*

**Em nói:**
> "Để Ban Lãnh đạo dễ hình dung, hiện nay có 3 cách đặt nền tảng dữ liệu:
> - **Thứ nhất là `On-Premise` (Triển khai tại chỗ):** tức là đặt toàn bộ máy chủ, phần mềm và lưu trữ dữ liệu trực tiếp tại phòng máy nội bộ của Tổng công ty trong lãnh thổ Việt Nam, do đội ngũ kỹ thuật của mình trực tiếp quản lý. Ưu điểm là kiểm soát tuyệt đối và tuân thủ pháp lý, nhưng nhược điểm là đầu tư ban đầu lớn, mở rộng chậm và hạn chế khi ứng dụng AI phân tích nâng cao.
> - **Thứ hai là `On-Cloud` (Điện toán đám mây):** tức là thuê hạ tầng tính toán và dịch vụ phân tích trên mạng đám mây của các hãng lớn như Microsoft hay AWS. Ưu điểm là mở rộng nhanh, công nghệ AI rất mạnh, nhưng lại tiềm ẩn rủi ro pháp lý khi đưa dữ liệu gốc nhạy cảm ra ngoài lãnh thổ Việt Nam và chi phí thuê bao hàng tháng tăng nhanh theo dung lượng.
> - **Thứ ba là `Hybrid` (Kiến trúc Lai / Kết hợp):** Đây là phương án kết hợp ưu điểm của cả hai: **giữ toàn bộ dữ liệu gốc, dữ liệu nhạy cảm tại phòng máy nội bộ ở Việt Nam**, đồng thời **kết nối lên nền tảng đám mây** cho những dữ liệu báo cáo đã làm sạch nhằm tận dụng năng lực phân tích nâng cao và AI."

*(👉 **Thao tác:** Bấm tab **`Chi phí Đầu tư & TCO`**.)*

> "Xét trên bài toán **Chi phí & Tổng chi phí sở hữu (TCO)**, mô hình Hybrid cũng cho kết quả tối ưu nhất: tránh được việc đầu tư phần cứng dàn trải ngay từ đầu như thuần tại chỗ, đồng thời kiểm soát được chi phí thuê bao đám mây theo đúng lộ trình chuyển đổi số đến năm 2035."

**➜ Câu dẫn sang Slide 6:** "Trước khi bóc tách từng phân hệ kỹ thuật bên trong, em xin mời Ban Lãnh đạo nhìn qua **bức tranh kiến trúc tổng quan toàn hệ thống (Hình 3.1)** để thấy rõ một dòng dữ liệu đi từ các đơn vị thành viên về Tổng công ty và lên Cloud như thế nào." *(Bấm `→`)*

---

### Slide 6 — Mô hình Kiến trúc Nền tảng Dữ liệu Tích hợp Tổng quan (Hình 3.1) ⏱ 2 phút
*(Mặc định mở chế độ `Toàn cảnh`. Bấm lần lượt 3 nút lọc luồng động: **`1 · Đơn vị → Hub`** → **`2 · Publishing → Cloud`** → **`3 · SSO & Bảo mật`**.)*

**Em nói:**
> "Đây là sơ đồ kiến trúc tổng quan **Hình 3.1** trong hồ sơ kỹ thuật của Tổng công ty — thể hiện trọn vẹn hành trình của dữ liệu qua 3 luồng chính:"

*(👉 **Thao tác:** Bấm nút **`1 · Đơn vị → Hub`**.)*
> - "**Luồng thứ nhất — Từ Đơn vị về Hub On-Premise tại Việt Nam:** Dữ liệu từ các phần mềm nghiệp vụ của Tổng công ty và các đơn vị thành viên *(như FAST, MESX, Cảng tại Quảng Ngãi)* đi qua lớp **Thu thập dữ liệu (Ingestion)** và **Trục tích hợp ESB** về cụm máy chủ **On-Premise đặt tại Việt Nam**. Tại đây, dữ liệu được lưu trữ phân tầng theo mô hình **Lakehouse (`Raw → Clean → Gold`)** và chuẩn hóa mã danh mục qua **MDM**. Điểm mấu chốt là **100% dữ liệu gốc và thông tin nhạy cảm đều dừng lại và xử lý tại lớp On-Premise trong nước**."

*(👉 **Thao tác:** Bấm nút **`2 · Publishing → Cloud`**.)*
> - "**Luồng thứ hai — Công bố dữ liệu sạch lên Cloud:** Chỉ những **Sản phẩm dữ liệu (`Data Product`) đã được làm sạch, che thông tin cá nhân và phê duyệt** mới đi qua lớp **Publishing** mã hóa lên nền tảng đám mây (**Microsoft Fabric / OneLake**) để phục vụ báo cáo quản trị **Power BI**, truy vấn thông minh và huấn luyện **AI/ML**."

*(👉 **Thao tác:** Bấm nút **`3 · SSO & Bảo mật`**.)*
> - "**Luồng thứ ba — Quản trị & Bảo mật xuyên suốt:** Bao trùm lên cả hai tầng On-Prem và Cloud là trục **Đăng nhập một lần SSO (Azure AD / Entra ID)**, **Phân quyền RBAC/ABAC theo từng đơn vị**, **Giám sát an ninh SIEM 24/7** và **Quản trị siêu dữ liệu (Metadata Governance)** — đảm bảo dữ liệu đi đến đâu đều kiểm soát quyền và truy vết được đến đó."

**➜ Câu dẫn sang Slide 7:** "Từ bức tranh tổng thể Hình 3.1 này, Tổng công ty phân bổ cụ thể 12 phân hệ chức năng vào hai tầng On-Premise và Cloud ra sao — mời Ban Lãnh đạo xem chi tiết ở slide tiếp theo." *(Bấm `→`)*

---

### Slide 7 — Kiến trúc Hybrid & Ma trận Phân bổ 12 Phân hệ ⏱ 1,5 phút
*(👉 **Thao tác:** Bấm lần lượt 3 nút lọc `Chỉ On-Prem` → `Chỉ Cloud` → `Luồng Đồng bộ 2 chiều`.)*

**Em nói:**
> "Trên bản đồ **12 phân hệ chức năng** cấu thành nên Data Platform, Tổng công ty quy hoạch rạch ròi:
> - **Tại phòng máy nội bộ (`On-Premise`):** Giữ toàn bộ những thành phần thuộc về kết nối xương sống (**Trục tích hợp ESB #3**), giám sát an ninh (**SIEM #11**) và chuẩn hóa dữ liệu chủ (**MDM đầy đủ 10 chức năng #4**).
> - **Trên nền tảng đám mây (`Cloud`):** Chỉ đặt **Thư viện Machine Learning / AI (#10)** để không phải đầu tư cụm phần cứng GPU đắt đỏ tại chỗ, và mở rộng chức năng công bố mã chuẩn (#9) lên mây.
> - **Giữa hai tầng** là luồng đồng bộ mã hóa 2 chiều: dữ liệu thô luôn nằm lại tại Việt Nam; chỉ những **Sản phẩm dữ liệu (`Data Product`) đã được làm sạch và kiểm duyệt** mới đưa lên đám mây phục vụ báo cáo và AI."

**➜ Câu dẫn sang Slide 8:** "Sau khi đã định vị xong 12 phân hệ nằm ở đâu giữa On-Premise và Cloud, bước tiếp theo ở Chương 3 là khảo sát dữ liệu thực tế của các phần mềm đang chạy để chốt 5 bộ bản vẽ dữ liệu và quy chuẩn tích hợp chi tiết." *(Bấm `→`)*

---

## PHẦN 2 · BẢN VẼ DỮ LIỆU CHI TIẾT & QUY CHUẨN TÍCH HỢP — CHƯƠNG 3 (Slide 8 → 10)

### Slide 8 — Từ Khung 12 Phân hệ đến Bản vẽ Dữ liệu Chi tiết (a→e) ⏱ 1 phút
**Em nói:**
> "Từ khung 12 phân hệ vừa xác định, Chương 3 chuyển sang bước cụ thể hóa dữ liệu và quy chuẩn tích hợp qua 2 bước chặt chẽ: Bước 1, Tổng công ty và Nhà thầu phối hợp cùng đầu mối từng đơn vị để khảo sát hiện trạng phần mềm, thống nhất cách định nghĩa dữ liệu nghiệp vụ và xác định các điểm lệch số liệu. Bước 2, Nhà thầu hoàn thiện **5 bộ bản vẽ dữ liệu chi tiết từ `(a)` đến `(e)`** làm quy chuẩn chung trước khi cấu hình và mua sắm."

*(Bấm `→`)*

### Slide 9 — Kiến trúc Data Lakehouse 5 Lớp & Khung Data Governance ⏱ 1,5 phút
**Em nói:**
> "Trong 5 bản thiết kế đó, nền tảng nhất là **gói `(a)`: Kiến trúc Kho dữ liệu 5 lớp và Bộ máy quản trị**.
> - **Bên trái là dòng chảy dữ liệu đi từ dưới lên:** Dữ liệu đa nguồn được thu thập ở **Lớp 1** → đi qua phễu làm sạch ETL ở **Lớp 2** → lưu trữ phân tầng `RAW → CLEAN → GOLD` ở **Lớp 3** *(cho phép lưu lịch sử biến động nhiều năm)* → phục vụ báo cáo BI và AI ở **Lớp 4**, dưới sự giám sát bảo mật và truy vết xuyên suốt của **Lớp 5**.
> - **Bên phải là bộ máy con người 2 cấp** (Tổng công ty và Đơn vị thành viên): phân rạch ròi 3 vai trò là **Data Owner** (Ban Giám đốc đơn vị chịu trách nhiệm cuối cùng), **Data Steward** (kiểm soát chất lượng theo đủ **8 tiêu chí chuẩn của TCT**: *Đầy đủ, Chính xác, Hợp lệ, Toàn vẹn, Kịp thời, Thống nhất, Duy nhất, Truy vết được*) và **Data Consumer** (người khai thác), đi kèm từ điển thuật ngữ nghiệp vụ để các đơn vị hiểu thống nhất một con số."

*(Bấm `→`)*

### Slide 10 — 4 Quy chuẩn Thiết kế: ESB · ERD/MDM · SSO/RBAC · Pipeline ⏱ 1,5 phút
*(👉 **Thao tác:** Bấm lần lượt 4 tab `(b) ESB` → `(c) ERD` → `(d) SSO/RBAC` → `(e) Pipeline`.)*

**Em nói:**
> "4 bộ thiết kế còn lại quy định chi tiết các quy chuẩn kỹ thuật bắt buộc: từ quy tắc truyền tin đồng nhất trên trục **ESB**; thiết kế sơ đồ quan hệ **ERD 3 mức** và chuẩn hóa danh mục **Master Data**; thiết kế đăng nhập một lần **SSO** kèm ma trận phân quyền tối thiểu **RBAC** đến từng bảng/cột; và cuối cùng là đặc tả kỹ thuật đường ống **Data Pipeline** cho cả dữ liệu định kỳ và thời gian thực."

**➜ Câu dẫn sang Slide 11:** "Từ 5 bộ bản vẽ dữ liệu và quy chuẩn chi tiết đó, Chương 4 đi sâu vào lựa chọn công nghệ cho từng bánh răng trong 12 phân hệ." *(Bấm `→`)*

---

## PHẦN 3 · CẤU TRÚC KỸ THUẬT 12 PHÂN HỆ & CHỌN CLOUD / dHCI Ở TCT (Slide 11 → 24)

### Slide 11 → 16 — 3 Bài toán Kỹ thuật Cốt lõi của 12 Phân hệ On-Premise ⏱ 5,5 phút
*(Đi lần lượt qua Slide 11–16, mỗi slide nhấn đúng điểm kỹ thuật cốt lõi và giải thích ngắn gọn tác dụng thực tế.)*

**Em nói:**
- **[Slide 11 — Phân hệ 1 Ingestion]:**
  > "Khi kết nối vào hệ thống đang vận hành, bài toán đầu tiên là **thu thập dữ liệu mà không làm gián đoạn nghiệp vụ**. Phân hệ 1 giải quyết đủ 5 loại nguồn thực tế — kể cả những phần mềm đời cũ không có API — bằng công nghệ **CDC (`Airbyte / Debezium`)** đọc gián tiếp từ sổ nhật ký thay đổi của Database và tự động điều phối theo tải để không gây quá tải hay khóa bảng hệ thống nguồn."
- **[Slide 12 — Phân hệ 2 & 3 Lakehouse & ESB]:**
  > "Bài toán thứ hai là **lưu trữ mở và tích hợp tập trung**. Tầng lưu trữ tại chỗ dùng chuẩn mở **MinIO (tương thích S3) + Parquet + Apache Iceberg**, hỗ trợ giao dịch ACID và chụp ảnh dữ liệu (`snapshot`) để khôi phục khi cần thiết. Trong khi đó, **Trục tích hợp ESB** (`Apache Camel / WSO2 / IBM App Connect`) đóng vai trò cửa khẩu giao tiếp trung tâm, thay thế hoàn toàn các kết nối 1-1 rời rạc."
- **[Slide 13 — Phân hệ 4 MDM (Bấm nhấn `CN 04`, `CN 07`, `CN 09 · CLOUD`)]:**
  > "Để giải quyết triệt để tình trạng mỗi phần mềm đặt một mã riêng, **Phân hệ MDM với 10 chức năng** quản lý tập trung **9 miền dữ liệu chủ (`9 Domain MDM Hub`)** — từ *Đơn vị, Dự án, Khách hàng, Nhà cung cấp, Hợp đồng, Tài sản, Vật tư/Dịch vụ, Nhân sự đến Bộ mã dùng chung* — thực hiện rà soát trùng lặp, gộp thành một **Bản ghi vàng (`Golden Record`)** duy nhất qua quy trình phê duyệt chặt chẽ, rồi công bố ngược mã chuẩn về cho các phần mềm dùng chung."
- **[Slide 14 → 16 — Phân hệ 5–12]:**
  > "Ở tầng xử lý và khai thác: **RBAC (#5)** và **SSO (#6)** tích hợp trực tiếp với **Azure Active Directory** sẵn có kèm xác thực đa lớp; **Transform (#7)** dùng Spark/Flink/Trino xử lý song song cả lô và thời gian thực; đầu ra dùng **Power BI (#8)**, kết hợp **truy vấn tiếng Việt NLP (#9)** triển khai cục bộ tại chỗ để đảm bảo an toàn dữ liệu; còn **Machine Learning (#10)** đặt trên Cloud. Toàn bộ hệ thống được giám sát bởi **SIEM (#11)** như hệ thống camera an ninh nhật ký 24/7 và **Metadata Governance (#12)** cho phép truy vết nguồn gốc dữ liệu tới từng cột."

---

### Slide 17 → 24 — Nền tảng Cloud Microsoft Fabric & Hạ tầng dHCI tại TCT ⏱ 4 phút
**Em nói:**
- **[Slide 17 → 18 — Chọn Cloud Quốc tế & Microsoft Fabric]:**
  > "Về việc lựa chọn nền tảng đám mây: khi toàn bộ dữ liệu nhạy cảm đã được giữ an toàn tại phòng máy trong nước, việc chọn Cloud tập trung vào năng lực công nghệ mở, AI và tính đồng bộ. Cloud nội địa hiện còn hạn chế về hệ sinh thái Big Data/AutoML và các chứng chỉ quốc tế. Trong 5 nền tảng quốc tế, **Microsoft Fabric đạt tuyệt đối 6/6 tiêu chí**, vì tận dụng trực tiếp hạ tầng **Microsoft 365, Power BI và Entra ID** đang vận hành ổn định tại PTSC, đồng thời đồng bộ với chiến lược dữ liệu chung của Tập đoàn PVN."
- **[Slide 19 → 24 — Hạ tầng dHCI 8 Node, Lưu trữ 3 bản & BOM TCT]:**
  > "Đối với hạ tầng phần cứng đặt tại Cơ quan Tổng công ty (Chương 5), để đáp ứng nhu cầu dữ liệu tăng trưởng nhanh (khởi điểm 40 TB mở rộng trên 200 TB, 15.000–50.000 IOPS), Tổng công ty lựa chọn kiến trúc **dHCI (Hạ tầng siêu hội tụ phân tách)** — cho phép tách độc lập tài nguyên tính toán và lưu trữ để mở rộng linh hoạt từng phần, nhưng vẫn quản trị tập trung trên một giao diện tích hợp AI.
  >
  > Để đảm bảo an toàn tuyệt đối, dữ liệu thô được lưu **3 bản tại Việt Nam** (Trung tâm dữ liệu chính – Site dự phòng DR – Nền tảng On-Premise) nên việc phân tích dữ liệu không ảnh hưởng tới hệ thống sản xuất kinh doanh; tích hợp cơ chế sao lưu liên tục **CDP ≤ 10 giây** và **Veeam v12 bất biến** chống ransomware, bảo vệ qua **7 lớp an ninh ISO 27001** và **Trung tâm Vận hành Dữ liệu (DOC)**. Toàn bộ khối hạ tầng lõi này được Tổng công ty đầu tư mới để làm hậu phương chung."

**➜ Câu dẫn sang Slide 25:** "Trên nền tảng hậu phương vững chắc đã được Tổng công ty đầu tư bài bản như vậy, câu hỏi trọng tâm dành cho **PTSC Quảng Ngãi** hôm nay là: đơn vị mình nên tham gia ở cấp độ nào để vừa hiệu quả, vừa phù hợp với nguồn lực thực tế?" *(Bấm `→`)*

---

## PHẦN 4 · ĐỊNH HƯỚNG, HỆ THỐNG DỰ KIẾN & LỘ TRÌNH PTSC QUẢNG NGÃI (Slide 25 → 38)

### Slide 25 — Vì sao Mở rộng ngay & 5 Cam kết Chủ quyền cho PQN ⏱ 2 phút
**Em nói:**
> "Trước khi chọn mô hình nào cho Quảng Ngãi, có hai câu hỏi thực tế cần làm rõ với Ban Lãnh đạo:
> - **Thứ nhất, tại sao phải mở rộng xuống đơn vị ngay lúc này?** Tổng công ty đã hoàn thành Giai đoạn 1 (`IMIP Data Platform`) với **8 phần mềm nguồn, 35 quy trình liên phòng ban và 50 API chuẩn** — nhưng phạm vi GĐ1 mới dừng ở Văn phòng TCT. Phần lớn dữ liệu SXKD nằm ở đơn vị như Quảng Ngãi; đồng thời để đạt **Chuyển đổi số Mức 3–5** (realtime, AI, IT–OT) và tuân thủ **4 Luật mới 2025–2026** (đặc biệt Luật BVDLCN `91/2025`), việc kết nối về nền tảng chung là bắt buộc.
> - **Thứ hai, đưa dữ liệu về Hub TCT thì Quảng Ngãi có mất quyền kiểm soát không?** Xin khẳng định bằng **5 cam kết kỹ thuật**: (1) Có **Landing Zone riêng** — chỉ vào kho chung khi PQN bấm **Approve**; (2) Cách ly bằng **IAM + RBAC + SSO + MFA** — đơn vị khác không xem chéo được; (3) **Purview + DLP** tự che dữ liệu nhạy cảm; (4) **Audit Log + SIEM** ghi vết mọi truy cập; và (5) PQN chỉ duyệt thô, **TCT gánh phần làm sạch và dựng Data Product**."

*(Bấm `→`)*

### Slide 26 — Khung L1–L4: PTSC Quảng Ngãi chọn L3 Tenant hay L4 Spoke? ⏱ 2 phút
**Em nói:**
> "Theo khung phân cấp L1–L4 của Tổng công ty, PTSC Quảng Ngãi thuộc Nhóm 4 — có thể cân nhắc giữa hai cấp độ: **L3 Tenant** *(giữ nguyên phần mềm tại chỗ, chỉ thuê một phân vùng riêng có khóa trên cụm máy chủ Hub của TCT)* hoặc **L4 Spoke** *(tự đầu tư cụm máy chủ dHCI dựng trạm riêng tại Quảng Ngãi)*.
>
> Theo quy định, để lên L4 phải đáp ứng đủ 4 điều kiện bắt buộc — đặc biệt là phải có đội ngũ IT chuyên sâu trực vận hành 24/7 — trong khi trục tích hợp ESB vẫn dùng chung ở Tổng công ty. Vì vậy, **Team IT kiến nghị Giai đoạn đầu PTSC Quảng Ngãi đi theo hướng L3 Tenant**, vừa tối ưu ngân sách, vừa phù hợp với biên chế nhân sự hiện tại."

*(Bấm `→`)*

### Slide 27 → 28 — Hệ thống Dự kiến PQN (3 Tầng L3) & 6 Hệ thống Nguồn ⏱ 2,5 phút
*(👉 **Thao tác:** Trên Slide 27 bấm lần lượt 3 nút lọc `4 PM riêng PQN` → `E-Office & HRM TCT` → `Hồi lưu Mã chuẩn & BI`.)*

**Em nói:**
> "Theo kiến trúc dự kiến 3 tầng ở mô hình L3: tại phòng máy Quảng Ngãi giữ nguyên **4 phần mềm riêng**, chỉ bố trí thêm 1–2 máy ảo Agent nhẹ trên máy chủ Dell sẵn có, kết nối qua đường truyền SD-WAN bảo mật về TCT; còn **E-Office và HRM** được thừa hưởng trực tiếp luồng chuẩn của TCT. Dữ liệu của đơn vị trước khi vào kho dùng chung sẽ đi qua **Landing Zone (phòng đệm) riêng của PQN**, nơi **Data Owner của Quảng Ngãi giữ nút phê duyệt hoặc từ chối**, đồng thời nhận mã chuẩn hồi lưu 2 chiều về FAST và MESX.
>
> Qua rà soát kỹ thuật 6 hệ thống tại Slide 28, Team IT đã nhận diện trước **2 điểm nóng trùng mã** là Vật tư (giữa FAST ↔ MESX) và Khách hàng (trên 3 hệ Bán hàng – FAST – Cảng) — xử lý bằng bảng ánh xạ **Dual-Code `XREF`** *(không sửa mã cũ mà chỉ retire để bảo toàn chứng từ kế toán)*; đồng thời xác định cơ chế mở tài khoản chỉ đọc log để **tuyệt đối không gây lock bảng trong giờ chốt sổ**, gắn nhãn che dữ liệu cá nhân theo Luật `91/2025`, và hướng tới mở khóa các **KPI điều hành thực tế tại PQN** như *hiệu suất bến cảng, thời gian quay vòng tàu, sản lượng thông qua và ngày an toàn*."

*(Bấm `→`)*

### Slide 29 → 31 — Con người, Chi phí Tham khảo & Việc của Team IT PQN ⏱ 2,5 phút
*(👉 **Thao tác:** Trên Slide 31 bấm chuyển tab `Đi theo L3 Tenant` ↔ `Nếu lên L4 Spoke`.)*

**Em nói:**
> "Về tổ chức vận hành ở L3: Ban Giám đốc (Cấp 3) chỉ giữ vai trò quản trị và quyền dừng chia sẻ; Nghiệp vụ và Team IT (Cấp 4) tập trung làm sạch dữ liệu tại phần mềm gốc theo nguyên tắc SSOT và giữ kết nối biên — không phải lập đội trực hạ tầng lõi 24/7.
>
> Về chi phí tham khảo *(ước tính thị trường cho 4 phần mềm riêng, chưa phải báo giá chính thức)*: đi theo L3 giúp **tiết kiệm khoảng 24–26 tỷ đồng sau 5 năm** so với phương án tự đầu tư L4, và áp dụng **cơ chế đầu tư Phương án 3** chia sẻ trách nhiệm hợp lý giữa TCT và đơn vị *(thay vì PA1 TCT ôm hết gây nặng ngân sách tập trung hay PA2 đơn vị tự lo dễ lệch chuẩn — nếu đơn vị chưa kịp nguồn, TCT đầu tư trước và ghi nợ)*. Trên Slide 31 cũng tách bạch rõ 3 mảng việc vừa sức của Team IT ở L3 so với gánh nặng hạ tầng 24/7 nếu lên L4."

*(Bấm `→`)*

### Slide 32 → 37 — Lộ trình 5 Giai đoạn PQN phải làm & Kết quả cần đạt ⏱ 2,5 phút
**Em nói:**
> "Để hiện thực hóa định hướng L3 một cách chủ động, Team IT đã xây dựng **lộ trình 5 giai đoạn** gắn trực tiếp với từng đầu ra của Chương 3 đến Chương 5:
> - **Giai đoạn 1 (Slide 32):** Kiện toàn đầu mối 6 PM × 3 người, kiểm kê 4 PM riêng cùng các dữ liệu lịch sử/Excel ngầm, đo băng thông SD-WAN → *Đạt Biên bản hiện trạng PQN chính thức*.
> - **Giai đoạn 2 (Slide 33–34):** Phối hợp Nhà thầu chốt quy chế duyệt Landing Zone, từ điển nghiệp vụ, ma trận phân quyền RBAC nội bộ, xử lý trùng mã Vật tư/Khách hàng (kiểm tra `Dual-Code` không gãy chứng từ cũ) và đặt lịch kéo dữ liệu né giờ chốt sổ.
> - **Giai đoạn 3 (Slide 35):** Cấu hình Firewall/mTLS, dựng VM Agent, mở quyền `read-only`/Log và chạy đối soát kiểm thử UAT → *Đạt biên bản khớp số liệu Power BI 100%*.
> - **Giai đoạn 4–5 (Slide 36):** Vận hành hằng ngày theo chuẩn SSOT (sai đâu sửa thẳng tại phần mềm gốc) và đàm phán GĐ 2A chốt cấp L3, tỷ lệ chi phí Phương án 3, license Open Source và SLA hai chiều.
> - **Slide 37** tổng hợp gọn **Ma trận phân vai 1 trang** giữa Ban Giám đốc – Nghiệp vụ – Team IT cùng **5 kết quả tổng thể** mà PTSC Quảng Ngãi đạt được."

*(Bấm `→`)*

### Slide 38 — Hồ sơ Khảo sát & 4 Quyết định Xin Ban Lãnh đạo PQN Chốt ⏱ 1,5 phút
**Em nói:**
> "Kính thưa Giám đốc và Ban Lãnh đạo, để Team IT hoàn thiện hồ sơ khảo sát và sẵn sàng làm việc với Đoàn Tổng công ty, em xin kính trình Ban Giám đốc xem xét phê duyệt **4 nội dung cốt lõi**:
> 1. **Thống nhất chủ trương tiếp cận theo hướng L3 Tenant** để tối ưu nguồn lực đầu tư và phù hợp với biên chế IT hiện tại.
> 2. **Chỉ định khung nhân sự phối hợp:** Cấp 3 (*Data Owner*), Cấp 4 (*Data Steward*) và đủ 3 đầu mối cho mỗi hệ thống trong 6 phần mềm.
> 3. **Cho phép Team IT đo kiểm băng thông SD-WAN, rà soát quyền truy cập DB (`read-only`) của 4 phần mềm riêng** và kiểm kê đầy đủ các dữ liệu lịch sử/ngầm.
> 4. **Giao đầu mối làm việc với Đoàn TCT** để làm rõ 5 vấn đề kỹ thuật và công thức phân bổ chi phí Phương án 3 tại GĐ 2A.
>
> Em xin kết thúc phần trình bày, rất mong nhận được ý kiến chỉ đạo của Giám đốc và Ban Lãnh đạo ạ!"

---

## PHỤ LỤC A · BẢN ĐỒ RÚT GỌN 18–20 PHÚT (FAST-TRACK CHO LÃNH ĐẠO BẬN)

Nếu cuộc họp bị rút ngắn xuống ~20 phút, dùng phím `G` để đi qua **16 slide xương sống** sau (giữ trọn cả 3 ý: DP là gì + Nền tảng kỹ thuật TCT + Định hướng & Hành động PQN):

| Chặng | Slide giữ lại | Trọng tâm trình bày | Thời lượng |
|---|---|---|---|
| **1. Hiểu DP là gì** | **S1 → S2 → S3** | 3 nỗi đau PQN, DP không thay thế 6 PM, 6 nguyên tắc cứng (Raw tại VN) | 3 phút |
| **2. Kiến trúc lõi TCT** | **S5 → S6 → S7** | Vì sao chọn Hybrid (tab KT + TCO), **Tổng quan Hình 3.1 (bấm 3 luồng động)** & phân bổ 12 phân hệ | 3,5 phút |
| **3. Công nghệ & Cloud** | **S11 → S13 → S17 → S18** | CDC không làm treo nguồn, MDM 10 CN, bỏ Cloud nội địa → chốt MS Fabric 6/6 | 4 phút |
| **4. Hạ tầng & An ninh** | **S19 → S21 → S23** | Vì sao dHCI, 3 bản Raw + CDP ≤10s chống ransomware, Bảo mật 7 lớp & DOC | 3 phút |
| **5. Định hướng & Lộ trình PQN** | **S25 → S26 → S27 → S28 → S30 → S31 → S37 → S38** | Chốt hướng L3 Tenant, Sơ đồ 3 tầng 6 PM PQN, Chi phí L3 vs L4, Việc Team IT làm, **Ma trận RACI** & **Xin chốt 4 quyết định** *(nếu cần nói sâu từng bước mở thêm S32–S36)* | 7,5 phút |

*(Các slide kỹ thuật chi tiết còn lại giữ nguyên trong deck để bấm `G` mở ngay khi sếp hoặc đội kỹ thuật hỏi sâu!)*

---

## PHỤ LỤC B · NGÂN HÀNG 12 CÂU HỎI PHẢN BIỆN & TRẢ LỜI BỎ TÚI (Q&A)

### A. Nhóm câu hỏi về PTSC Quảng Ngãi (Lãnh đạo PQN hay hỏi nhất)

**1. *“Đưa dữ liệu lên Hub của Tổng công ty thì Quảng Ngãi có mất quyền kiểm soát không? Đơn vị khác có nhìn thấy số liệu kinh doanh của mình không?”***
- **Mở lại:** Slide 27 & Slide 29.
- **Trả lời:** Dạ không mất quyền kiểm soát. Thứ nhất, trên Hub TCT, dữ liệu PQN nằm trong **phân vùng Tenant riêng cách ly bằng RBAC/ABAC** và audit log SIEM tách riêng theo từng đơn vị — đơn vị khác không thể truy cập chéo. Thứ hai, trước khi bất kỳ gói dữ liệu nào đi vào kho dùng chung, nó phải qua **Landing Zone riêng của PQN** do **Data Owner (Ban Giám đốc PQN)** giữ nút **Approve / Reject** và có quyền dừng chia sẻ ngay nếu phát hiện rủi ro.

**2. *“Kéo dữ liệu từ ERP FAST, MESX hay PM Cảng có làm chậm hay treo phần mềm lúc anh em đang làm việc, nhất là giờ chốt sổ cuối tháng không?”***
- **Mở lại:** Slide 11 & Slide 28.
- **Trả lời:** Dạ đó là lý do Team IT phải rà kỹ cơ chế **CDC (đọc Transaction Log)** và **điều phối theo tải** ngay từ khâu khảo sát. Thay vì chạy câu lệnh query nặng đè trực tiếp lên bảng đang giao dịch, hệ thống đọc từ sổ log phụ hoặc kéo batch ngoài giờ cao điểm (đêm/cuối ngày) bằng tài khoản `read-only`, tránh tuyệt đối hiện tượng lock bảng trong giờ chốt sổ.

**3. *“Quảng Ngãi mình là đơn vị lớn (Nhóm 4), sao không lên luôn L4 Spoke cho chủ động mà lại chọn L3 Tenant?”***
- **Mở lại:** Slide 26, Slide 30 & Slide 31 (bấm tab L4).
- **Trả lời:** Dạ có 3 lý do thực tế: (1) L4 bắt buộc đạt đủ 4 điều kiện (kể cả ràng buộc pháp lý lưu tại chỗ & nhu cầu phân tích OT cường độ cao) và **vẫn không có trục ESB riêng**; (2) Về chi phí tham khảo, L4 đội lên ~19–21 tỷ Năm 1 và ~3,9–4,4 tỷ/năm, chênh ~24–26 tỷ sau 5 năm so với L3; (3) Về nhân lực, L4 đòi hỏi thêm **4–5 kỹ sư chuyên sâu K8s/Storage/Lakehouse trực 24/7** — biên chế IT hiện tại của PQN chưa gánh được mà không ảnh hưởng 6 hệ thống đang chạy. Đi L3 trước là bước đi an toàn, hiệu quả nhất; sau này nếu phát sinh nhu cầu thực sự vẫn có thể nâng cấp sau GĐ2A.

**4. *“Mình có phải mua phần mềm mới hay tuyển thêm nhiều người IT nếu đi L3 không?”***
- **Mở lại:** Slide 2, Slide 29 & Slide 31 (tab L3).
- **Trả lời:** Dạ **không phải mua thay thế 6 phần mềm đang chạy** và **không phải tuyển đội trực hạ tầng 24/7**. Tại PQN chỉ tận dụng 1–2 VM nhẹ trên server Dell R760xs sẵn có để cài Agent, và phân công lại rõ vai trò kiêm nhiệm trên bộ máy hiện hữu: Ban Giám đốc làm Cấp 3 (Data Owner), phòng ban nghiệp vụ & Team IT làm Cấp 4 (Data Steward + 6 PM × 3 đầu mối).

### B. Nhóm câu hỏi kỹ thuật sâu về Giải pháp của TCT

**5. *“Microsoft Fabric chưa có Data Center tại Việt Nam (đặt ở Singapore/Hong Kong), dùng có vi phạm Luật An ninh mạng & Luật BVDLCN 91/2025 không?”***
- **Mở lại:** Slide 6, Slide 7 & Slide 21.
- **Trả lời:** Dạ không vi phạm nhờ kiến trúc **Hybrid Data Platform**. 100% **Raw Data**, dữ liệu gốc giao dịch và thông tin cá nhân chưa xử lý được giữ lại, masking PII và kiểm duyệt hoàn toàn trên cụm On-Premise tại Việt Nam (lưu 3 bản: DC – DR – On-Prem Platform). Chỉ **Data Product sạch, tổng hợp (GOLD)** đã duyệt mới đẩy lên OneLake cho BI và AI/ML.

**6. *“Tại sao TCT không chọn Cloud nội địa (Viettel, FPT, CMC) cho yên tâm mà chọn Cloud quốc tế?”***
- **Mở lại:** Slide 17.
- **Trả lời:** Vì dữ liệu nhạy cảm đã giữ lại ở On-Prem trong nước rồi. Khi đó, tầng Cloud cần sức mạnh Big Data, AI/ML và quản trị hiện đại. Khảo sát của TCT chỉ ra 4 điểm yếu của Cloud nội địa: chưa có dịch vụ Spark/Delta/AutoML ổn định ngang tầm, không có native shortcut đa đám mây (OneLake/S3), thiếu bộ governance tầm Microsoft Purview, và chưa đạt đủ chứng chỉ quốc tế SOC 2 Type II / ISO 27017.

**7. *“Tại sao trong 5 Cloud quốc tế lại chọn Microsoft Fabric thay vì AWS hay Google Cloud?”***
- **Mở lại:** Slide 4 & Slide 18.
- **Trả lời:** Google Cloud (và Oracle) từ chối tham gia khảo sát do chưa có đối tác triển khai phù hợp. Khi chấm điểm 6 tiêu chí, **Microsoft Fabric đạt tuyệt đối 6/6** vì toàn PTSC đang dùng sẵn M365, Power BI và Azure AD (Entra ID) — kế thừa luôn license và quản trị định danh, tích hợp Copilot AI và đồng bộ với chiến lược dữ liệu PVN (còn AWS/IBM/SAP đều cần đội chuyên gia vận hành riêng tốn kém).

**8. *“Tại sao hạ tầng On-Prem không mua HCI cho gọn mà lại chọn dHCI phức tạp hơn?”***
- **Mở lại:** Slide 19.
- **Trả lời:** Dữ liệu Data Platform phình dung lượng rất nhanh (40 TB → >200 TB). Dùng HCI truyền thống thì thiếu ổ cứng vẫn bị ép mua kèm cả CPU/RAM nguyên node gây lãng phí lớn, và hiệu năng SDS không ổn định bằng SAN chuyên dụng ở mức 15K–50K IOPS. **dHCI** tách độc lập Compute & Storage để thiếu gì nâng nấy, nhưng vẫn quản trị trên 1 giao diện có AI tối ưu.

**9. *“Sao bảng tài nguyên Chương 5 ghi 8 Node mà Phụ lục 2 BOM lại mua 4 Server vật lý?”***
- **Mở lại:** Slide 20 & Slide 22 (hoặc Tab II.2.2 Slide 24).
- **Trả lời:** **8 Node** ở Mục 2.2.2 (tổng 192 vCPU, 1.088 GB RAM) là **8 Node logic (VM) phân theo chức năng workload**. Khi triển khai vật lý trên kiến trúc dHCI chạy ảo hóa **VMware vSphere (192 license core)**, 8 node logic này chạy trên cụm **4 máy chủ vật lý (Compute Nodes)** kết nối 2 hệ SAN tách biệt và 2 Core Switch — tối ưu phần cứng mà vẫn đảm bảo HA/vMotion/DRS khi một máy chủ gặp sự cố.

**10. *“Sao Node 7 (SIEM) lại cấp tới 256 GB RAM và 4 TB SSD — lớn nhất cả cụm?”***
- **Mở lại:** Slide 16 & Slide 20.
- **Trả lời:** Vì SIEM phải thu thập, parse và đối chiếu quy tắc bất thường thời gian thực trên toàn bộ log từ tường lửa, mạng, OS, ứng dụng và truy cập dữ liệu toàn hệ thống (giữ log tối thiểu 6–12 tháng). Cấp RAM/SSD thấp sẽ gây nghẽn index và báo động trễ khi xảy ra tấn công hoặc rò rỉ.

**11. *“Tại sao không triển khai thư viện Machine Learning ở On-Prem luôn?”***
- **Mở lại:** Slide 7 & Slide 15.
- **Trả lời:** Huấn luyện AI/ML cần phần cứng GPU rất đắt, nhanh lỗi thời và tải chạy theo đợt không đều. Đẩy Phân hệ #10 lên **Microsoft Fabric Cloud-Native** giúp dùng đến đâu trả đến đó và tận dụng luôn bộ công cụ MLOps/Copilot mới nhất.

**12. *“MDM nên mua hãng lớn (IBM/SAP) hay để nhà cung cấp tự phát triển?”***
- **Mở lại:** Slide 13.
- **Trả lời:** Hồ sơ kỹ thuật TCT giữ phương án mở cho cả hai hướng để tối ưu cạnh tranh đấu thầu: dùng giải pháp thương mại (IBM InfoSphere MDM, SAP MDG…) hoặc nhà cung cấp tự phát triển — nhưng **bắt buộc đáp ứng đầy đủ 10 chức năng kỹ thuật**, minh bạch chuẩn tích hợp mở và cam kết bảo trì dài hạn.
