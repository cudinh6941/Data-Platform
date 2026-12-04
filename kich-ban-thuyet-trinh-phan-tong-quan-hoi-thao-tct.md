# Kịch Bản Thuyết Trình Phần Tổng Quan (Chi Tiết Đầy Đủ Theo Slide Hội Thảo TCT)

**Tài liệu trình chiếu:** `20260810_Slide_Hoi thao Data Platform_Phien Sang.pdf` *(8 trang chọn lọc: `P06 → P07 → P08 → P09 → P17 → P18 → P21 → P24`)*
**Bước tiếp theo ngay sau phần này:** Chuyển sang `slide-de-xuat-ky-thuat-tct-data-platform.html` — nhảy thẳng vào **Slide 6** *(bỏ qua Slide 1–5 của HTML để không lặp lại)*.
**Thời lượng phần Tổng quan:** ~8–10 phút *(nói đầy đủ hết các ý, số liệu và thành phần hiển thị trên từng slide)*.

---

### Trang `P06` — 6 Mục tiêu cụ thể của Dự án Data Platform
**Em nói:**
> "Kính thưa các anh chị, phần đầu em xin trình bày bức tranh tổng quan từ tài liệu Hội thảo của Tổng công ty. Dự án *Xây dựng Nền tảng dữ liệu tại Tổng công ty PTSC* đặt ra **6 mục tiêu cụ thể** như trên màn hình:
> 1. **Tuân thủ pháp lý về bảo vệ dữ liệu:** Đáp ứng các quy định mới của Nhà nước về dữ liệu và bảo vệ dữ liệu cá nhân.
> 2. **Quyền sở hữu và kiểm soát kỹ thuật với CSDL dùng chung:** PTSC nắm toàn quyền kiểm soát dữ liệu và kiến trúc kỹ thuật, không bị khóa chân bởi một nhà cung cấp.
> 3. **Kiến trúc mô hình dữ liệu hiện đại và linh hoạt:** Đáp ứng được cả dữ liệu có cấu trúc lẫn phi cấu trúc, xử lý định kỳ lẫn thời gian thực.
> 4. **Đảm bảo có thể chuyển đổi, tái sử dụng và mở rộng quy mô trong tương lai:** Khi Tổng công ty hoặc các đơn vị thành viên phình to dữ liệu thì mở rộng được ngay, không phải đập đi xây lại.
> 5. **Đảm bảo An toàn thông tin trên đủ 3 trụ cột:** Bảo mật (`Confidentiality`) – Sẵn sàng (`Availability`) – Toàn vẹn (`Integrity`).
> 6. **Đáp ứng lộ trình Chuyển đổi số theo Chiến lược CĐS của PTSC** từ nay tới các giai đoạn tiếp theo."

*➜ Dẫn sang `P07`:* "Để hiện thực hóa được cả 6 mục tiêu này, Tổng công ty đã đặt 3 mô hình kiến trúc Data Platform phổ biến trên thế giới lên bàn cân so sánh." *(Chuyển `P07`)*

---

### Trang `P07` — 3 Mô hình Data Platform phổ biến hiện nay
**Em nói:**
> "Trên màn hình là **3 mô hình Data Platform phổ biến nhất** mà TCT đã phân tích ưu – nhược điểm:
> 1. **Mô hình 1 — Tại chỗ (`On-Premise Data Platform`):** Toàn bộ hạ tầng và dữ liệu đặt tại hệ thống máy chủ nội bộ của TCT PTSC. Mô hình này giúp **kiểm soát toàn bộ dữ liệu**, nhưng **nhược điểm là đòi hỏi đầu tư rất lớn** vào ứng dụng, hạ tầng phần cứng, an toàn thông tin, bảo trì và đội ngũ nhân sự vận hành tại chỗ.
> 2. **Mô hình 2 — Điện toán đám mây (`Cloud Data Platform`):** Dùng trọn bộ dịch vụ thương mại của các hãng lớn như Microsoft Fabric/Azure, AWS, Google Cloud... Ưu điểm là **không cần đầu tư máy chủ vật lý**, mở rộng rất nhanh và dùng sẵn **AI/ML**; nhưng **nhược điểm là phải cân nhắc rất kỹ yếu tố pháp lý, bảo mật và quyền kiểm soát dữ liệu gốc** khi đẩy toàn bộ ra đám mây.
> 3. **Mô hình 3 — Kết hợp (`Hybrid Data Platform` — Multi-cloud, Multi-site):** Kết hợp giữa `On-Premise` và `Cloud`: **giữ và kiểm soát hoàn toàn dữ liệu gốc tại chỗ (`On-Prem`)**, đồng thời **tận dụng sự linh hoạt và sức mạnh phân tích của đám mây (`Cloud`)** cho phần dữ liệu phù hợp."

*➜ Dẫn sang `P08`:* "Và như trang kế tiếp thể hiện, Tổng công ty PTSC đã lựa chọn **Mô hình thứ 3 — Hybrid Data Platform**." *(Chuyển `P08`)*

---

### Trang `P08` — Lựa chọn Kiến trúc Mô hình Hybrid (`Multi-site · Multi-cloud`)
**Em nói:**
> "Kiến trúc **Hybrid Data Platform** của PTSC đi theo định hướng **`Multi-site` và `Multi-cloud`**:
> - **`Multi-site` (Nhiều địa điểm):** Hạ tầng lưu trữ tại chỗ liên kết xuyên suốt nhiều vị trí địa lý khác nhau — từ **Cơ quan Tổng công ty kết nối tới các Đơn vị thành viên**.
> - **`Multi-cloud` (Nhiều hãng đám mây):** Cho phép mở rộng kết nối linh hoạt với nhiều nền tảng Cloud tùy theo nhu cầu và thế mạnh của từng hãng cung cấp.
> - Bên trong nền tảng này gồm **12 phân hệ chức năng**, đáp ứng đủ **6 tính năng chính**: *Tích lũy – Tích hợp – Đồng bộ – Phân chia – Phân tích – Quản trị dữ liệu lớn*."

*➜ Dẫn sang `P09`:* "Vậy nhìn vào thực tế vận hành hiện tại của PTSC, những con số nào cho thấy việc chuyển sang nền tảng tập trung là cấp thiết?" *(Chuyển `P09`)*

---

### Trang `P09` — Hiện trạng Dữ liệu – Báo cáo tại PTSC
**Em nói:**
> "Đây là bức tranh khảo sát thực tế của TCT trên phạm vi **17 Đơn vị/Chi nhánh và 12 Ban chức năng** *(theo mức tính tối thiểu)*:
> - Hệ thống thống kê đã xác định được **`310` báo cáo** đang vận hành.
> - Tổng thời gian xử lý ước tính lên tới **`109.184 giờ / năm`** — quy đổi tương đương **`13.648 ngày công / năm`**, hay mất công sức của khoảng **`~62 nhân sự làm việc toàn thời gian`** chỉ để phục vụ làm báo cáo.
> - Nhìn sang khung **Hiện trạng thực hiện** bên phải có **4 vấn đề lớn**:
>   1. Tổng hợp chủ yếu **thủ công**;
>   2. Dữ liệu gửi qua lại rời rạc bằng **Excel / SharePoint / Email / Công văn**;
>   3. **Nhiều đầu mối cung cấp** dẫn tới **trùng lặp số liệu**;
>   4. Nhân sự mất rất nhiều thời gian để **rà soát, đối chiếu, tổng hợp** *(như hai ảnh chụp bảng Excel danh mục báo cáo và file đối chiếu tài chính chằng chịt ở nửa dưới màn hình)*."

*➜ Dẫn sang `P17`:* "Để giải quyết tình trạng đó, TCT đã triển khai bộ sản phẩm **Hybrid Data Platform tại Cơ quan Tổng công ty**, chia rõ thành 2 phần: **trên Cloud (`P17`)** và **tại chỗ On-Premise (`P18`)**." *(Chuyển `P17`)*

---

### Trang `P17` — Sản phẩm Hybrid Data Platform: Phần Cloud (`Microsoft Fabric`)
**Em nói:**
> "Ở trên **Cloud Data Platform (Microsoft)**, TCT thiết kế cho quy mô **70 người dùng (`70 Users`)** gồm 5 nhóm vai trò: *Lãnh đạo, Phân tích dữ liệu, Báo cáo, AI/Data Scientist và Quản trị hệ thống*.
> - **Định danh & Bảo mật cửa vào:** Toàn bộ `70 user` dùng **`Azure AD Premium P1`** để **đăng nhập 1 lần (`SSO`)**, xác thực đa lớp (`MFA`), kiểm soát điều kiện truy cập (`Conditional Access`) và quản lý nhóm người dùng.
> - **Lõi xử lý phân tích — `Microsoft Fabric (Capacity F16)`** gồm **6 dịch vụ hợp nhất**:
>   1. `Data Factory`: ingest và quản lý pipeline dữ liệu;
>   2. `Data Engineering`: xử lý, chuẩn hóa dữ liệu;
>   3. `Data Warehouse`: kho dữ liệu doanh nghiệp;
>   4. `Data Science`: phát triển mô hình ML, AI;
>   5. `Real-Time Analytics`: phân tích dữ liệu thời gian thực;
>   6. `Power BI`: tạo báo cáo, dashboard trực quan hóa.
> - **Kho lưu trữ — `OneLake Storage (20 TB)`:** Lưu trữ dữ liệu tập trung trên Cloud theo 5 lớp: *Raw Data, Processed Data, Semantic Model, Reports và AI/ML Data*, phục vụ 4 đầu ra khai thác bên phải (*Dashboard/Báo cáo, Phân tích nâng cao, AI/ML, Ứng dụng dữ liệu*).
> - **Quản trị dữ liệu — `Microsoft Purview (500 Assets)`:** Quản lý đủ 5 mảng: *Data Catalog (danh mục), Metadata & Lineage (nguồn gốc), Data Quality (chất lượng), Classification (phân loại/bảo mật) và Policy & Access Control (chính sách truy cập)*.
> - **3 khối nền bên dưới:**
>   1. *Bảo mật & Tuân thủ:* Mã hóa at-rest/in-transit, kiểm soát tới `RBAC, RLS, CLS`, Audit log, tuân thủ `ISO 27001, GDPR, NĐ 13/2023, Luật ANM, Luật Dữ liệu`.
>   2. *Tích hợp & Mở rộng:* Kết nối an toàn với `On-Premise` qua `VPN/ExpressRoute`, sẵn sàng Multi-cloud (`AWS, GCP...`), mở `API & SDK`, hỗ trợ `DevOps & CI/CD`.
>   3. *Giám sát & Quản trị:* Theo dõi `Monitoring/Alerting`, chỉ số tải (`Capacity Metrics`), quản lý chi phí (`Cost Management`) trên `Microsoft Fabric Admin & Azure Portal`.
> - Bên cột phải là **Danh mục 4 gói bản quyền 12 tháng** của Microsoft tương ứng: `Azure AD Premium P1 (70 users)`, `Fabric Capacity F16`, `OneLake Storage 20 TB` và `Microsoft Purview (500 Assets)`."

*➜ Dẫn sang `P18`:* "Đó là phần trên Đám mây. Còn toàn bộ dữ liệu gốc, nhạy cảm và hạ tầng kiểm soát tại chỗ của TCT thì nằm ở **Tầng 10 Cơ quan Tổng công ty (`P18`)**." *(Chuyển `P18`)*

---

### Trang `P18` — Sản phẩm Hybrid Data Platform: Phần On-Premise (`Tầng 10 – CQTCT`)
**Em nói:**
> "Tại **Tầng 10 Cơ quan TCT (`On-Prem Data Platform`)**, kiến trúc được xếp thành **6 tầng kỹ thuật từ dưới lên trên** (cùng bảng giải thích chi tiết từng công cụ ở cột bên phải):
> 1. **Tầng Hạ tầng & Nền tảng (`Infrastructure & Platform`):** Chạy trên `Kubernetes`, `Docker`, kèm `Networking`, `Monitoring`, `Logging` và `Backup & DR`.
> 2. **Tầng Dịch vụ nền (`Foundation Services`):** Dùng **`PostgreSQL`** làm database nền lưu Metadata, trạng thái chạy, cấu hình và nhật ký kiểm toán (`Audit Logs`) cho toàn bộ các dịch vụ bên trên.
> 3. **Tầng Lưu trữ & Catalog (`Storage & Data Lake`):**
>    - **`MinIO`:** Object Storage tương thích chuẩn `S3` để làm Data Lake lưu dữ liệu cho `Trino, Spark, Airbyte`.
>    - **`OpenMetadata`:** Quản lý danh mục dữ liệu, `Data Lineage` (truy vết), chất lượng và tìm kiếm dữ liệu.
>    - **`Lakekeeper`:** Quản lý Catalog và kiểm soát quyền truy cập ở tầng Metadata/Iceberg (kết hợp `OpenFGA`).
> 4. **Tầng Xử lý & Truy vấn (`Processing & Query`):** Dùng **`Trino`** — công cụ truy vấn SQL phân tán đọc trực tiếp bảng Iceberg trên `MinIO` và các nguồn khác.
> 5. **Tầng Thu thập – Điều phối – Biến đổi:**
>    - **`Airbyte`:** Kéo đồng bộ dữ liệu từ Database, API, File, Streaming về `MinIO`;
>    - **`Airflow`:** Điều phối lịch chạy (`Orchestration`) và quản lý phụ thuộc giữa các pipeline;
>    - **`dbt`:** Biến đổi (`Transformation`) và kiểm thử chất lượng dữ liệu;
>    - **`Jupyter`:** Môi trường phát triển cho Data Engineer / Analyst.
> 6. **Tầng Bảo mật & Truy cập (`Access & Security`):** Dùng **`Keycloak`** (`SSO/IAM`), **`OpenLDAP`** (quản lý user/group), **`OPA + OPAL`** (kiểm soát phân quyền theo chính sách `ABAC/RBAC` đồng bộ realtime) và mã hóa đường truyền **`SSL/TLS`**.
> - **Ngoài ra ở góc dưới bên phải có 2 phân hệ riêng rất quan trọng:**
>   - **Phần mềm khai thác dữ liệu bằng ngôn ngữ tự nhiên (`Text to Data`):** Cho phép hỏi đáp dữ liệu bằng tiếng Việt tự nhiên để trả ra biểu đồ/dashboard ngay trong nội bộ.
>   - **Phần mềm giám sát hệ thống & ATTT (`SIEM`):** Thu thập log, phát hiện sự kiện an ninh và cảnh báo/ứng cứu sự cố bảo mật.
> - **Tóm lại theo thanh luồng dưới đáy slide:** `Nguồn dữ liệu` ➔ `Ingestion (Airbyte)` ➔ `Orchestration (Airflow)` ➔ `Transformation (dbt)` ➔ `Storage (MinIO)` ➔ `Processing/Query (Trino)` ➔ `Consume (BI / Analytics / ML)`."

*➜ Dẫn sang `P21`:* "Vậy khi nối từ các Đơn vị thành viên như PTSC Quảng Ngãi lên hệ thống lõi TCT này, toàn bộ bức tranh kết nối và khai thác 2 chiều trông như thế nào? Xin mời sang trang `P21`." *(Chuyển `P21`)*

---

### Trang `P21` — Mô hình Kết nối Khai thác Dữ liệu Tổng công ty – Đơn vị
**Em nói:**
> "Trang `P21` tóm gọn toàn bộ luồng kết nối giữa **Đơn vị thành viên** và **TCT** qua **3 khối đánh số `1 – 2 – 3`** và **4 giá trị cốt lõi ở đáy**:
> - **Khối 1 (`Kết nối như thế nào?`):** Dữ liệu từ các phần mềm nguồn tại Đơn vị (`ERP, MES, HRM, CRM, SCM`, file Excel, thiết bị IoT/logs) đi qua **5 lớp bảo đảm an toàn**: *Mạng riêng `VPN / MPLS / SD-WAN`* → *Xác thực tập trung `SSO – Azure AD`* → *Chuẩn kết nối `API/REST, ETL/ELT`* → *Đồng bộ an toàn `Data Replication / CDC`* → *Phân quyền `RBAC`*.
>   - Dữ liệu đi vào **`On-Premise Data Platform (Data Center TCT)`** (gồm API Gateway/Ingestion/Streaming, Data Lake/Warehouse/Spark, Data Catalog/Lineage/MDM, lớp Bảo mật `IAM/RBAC, DLP, Audit Log, SIEM` và hạ tầng Compute/Storage/Backup/DR).
>   - Sau đó, qua kết nối bảo mật `VPN / ExpressRoute` để đồng bộ lên **`Cloud Data Platform (Microsoft)`** (`Power BI, OneLake 20 TB, Purview, Azure AD, Fabric F16`) tạo ra các sản phẩm dữ liệu (`Reporting, Dashboard, AI/ML, Data API, Data Mart`).
>   - Ở dưới cùng của khối giữa là khung **Quản trị – Chính sách – Tiêu chuẩn chung** điều phối xuyên suốt (*Chính sách dữ liệu, Tiêu chuẩn dữ liệu, Phân quyền & bảo mật, Chất lượng dữ liệu, Kiểm soát tuân thủ, Kiểm toán & giám sát*).
> - **Khối 2 (`Khai thác gì?`):** Đưa ra **6 nhóm khai thác**: *Báo cáo & Dashboard thời gian thực; Phân tích đa chiều – đa đơn vị; AI/Machine Learning; Dự báo & tối ưu hóa; Data Product / API cho ứng dụng; Chia sẻ dữ liệu chuẩn hóa*.
> - **Khối 3 (`Lợi ích đạt được gì?`):** Đạt **6 lợi ích**: *Dữ liệu hợp nhất – chính xác – tin cậy (bỏ trùng lặp); Ra quyết định nhanh; Tiết kiệm chi phí – nguồn lực (dùng chung hạ tầng/giấy phép); Tuân thủ & ATTT nhiều lớp; Tăng năng suất nhờ tự động hóa; Tạo giá trị mới từ dữ liệu (AI)*.
> - **Đáy slide — `4 Giá trị cốt lõi`:** `1. Hợp nhất` *(Một nền tảng – Một chuẩn – Một nguồn tin cậy)* · `2. Liên thông` *(Kết nối tất cả đơn vị, chia sẻ an toàn)* · `3. Khai thác toàn diện` *(Phân tích – BI – AI – Data Product)* · `4. Phát triển bền vững` *(Quản trị tốt – Tuân thủ – Tạo giá trị lâu dài)*."

*➜ Dẫn sang `P24`:* "Để các đơn vị thành viên hoàn toàn yên tâm khi tham gia mô hình kết nối này, TCT chốt lại **5 thông điệp bảo vệ quyền kiểm soát của đơn vị** ở `P24`." *(Chuyển `P24`)*

---

### Trang `P24` — 5 Thông điệp gửi đến các Đơn vị
**Em nói:**
> "Trang `P24` trả lời thẳng 5 băn khoăn lớn nhất của đơn vị khi đưa dữ liệu về nền tảng chung:
> 1. **Dữ liệu không bị lấy tùy ý:** Mỗi đơn vị có một **`Landing Zone` (Phòng đệm) riêng**; dữ liệu chỉ được đưa vào vùng dùng chung sau khi **đơn vị kiểm duyệt và bấm phê duyệt**.
> 2. **Không phải ai ở Tổng công ty cũng xem được dữ liệu:** Kiểm soát chặt bằng **`IAM + RBAC + SSO + MFA`** — ai được phân quyền đúng phạm vi mới truy cập được.
> 3. **Dữ liệu nhạy cảm được bảo vệ:** Dùng **`Purview + DLP/DSPM + Encryption`** để tự động phân loại, mã hóa và che dữ liệu nhạy cảm.
> 4. **Không thể truy cập mà không để lại dấu vết:** **`Audit Log + SIEM`** ghi nhận 100% *ai – lúc nào – truy cập gì – thực hiện gì*.
> 5. **Đơn vị không phải tự làm toàn bộ công việc dữ liệu:** Đơn vị chỉ tập trung kiểm duyệt dữ liệu thô; Tổng công ty hỗ trợ phần làm sạch, chuẩn hóa, quản lý theo chính sách và dựng sản phẩm dữ liệu."

---

### Câu chuyển tiếp sang File Chi tiết Kỹ thuật (`slide-de-xuat-ky-thuat-tct-data-platform.html` · Slide 6)
*(Đóng/thu nhỏ file PDF, mở file HTML và bấm Jump Menu tới **Slide 6**)*

**Em nói:**
> "Vừa rồi là toàn bộ bức tranh tổng quan từ Hội thảo Tổng công ty. Bây giờ em xin chuyển sang **bộ slide chi tiết kỹ thuật** — bắt đầu từ **Slide 6** trở đi để đi sâu vào **cách thiết kế chuẩn dữ liệu (`DDD / ERD`)**, **bên trong 12 phân hệ vận hành thế nào**, **hạ tầng dHCI & bảo mật 7 lớp**, và **phương án triển khai cụ thể cho 5 phần mềm hiện tại của PTSC Quảng Ngãi**." *(Bấm sang HTML Slide 6)*

---

## BẢNG "CỨU HỘ NHANH" NẾU SẾP HỎI NGƯỢC LẠI CÁC SLIDE ĐÃ LƯỚT QUA

| Nếu Sếp hỏi... | Mở nhanh trang nào? | Trả lời ngắn gọn 1 câu |
|---|---|---|
| *"Căn cứ từ đâu TCT làm cái này? Ai khảo sát và làm việc với hãng nào chưa?"* | PDF **`P04–P05`** hoặc HTML **`Slide 3`** | "TCT làm theo trụ cột CSDL của Chiến lược CĐS; Tổ Dữ liệu đã họp **20 buổi chính thức** với **5 hãng Cloud** (Microsoft, IBM, AWS nộp hồ sơ) và **10 SI** (9/10 nộp) rồi mới chốt kiến trúc." |
| *"So sánh chi phí giữa 3 mô hình On-Prem, Cloud, Hybrid chênh nhau sao?"* | HTML **`Slide 4`** *(bấm tab Chi phí & TCO)* | "Dạ đây là bảng so sánh TCO đến `2035`: `On-Prem 100%` nặng CAPEX/GPU, `Cloud 100%` vướng pháp lý dữ liệu gốc; `Hybrid` là phương án tối ưu nhất cả chi phí dài hạn lẫn pháp lý." |
| *"Hiện trạng Master Data & quy trình BPMN bên TCT phân mảnh thế nào?"* | PDF **`P10–P13`** | "Hiện tại cùng một đối tác/vật tư mỗi phần mềm đặt một mã riêng; TCT đã rà theo **35 quy trình liên phòng ban** để gom thành bộ dữ liệu dùng chung." |
| *"12 phân hệ cụ thể gồm những cái nào nằm On-Prem, cái nào nằm Cloud?"* | HTML **`Slide 5`** *(bấm 3 nút lọc SVG)* | "Dạ đây là ma trận đủ 12 phân hệ: `ESB` và `SIEM` chỉ chạy On-Prem; `AI/ML` chạy Cloud Fabric; `MDM` chạy đủ 10 chức năng ở On-Prem còn Cloud chỉ nhận bản công bố `#9`." |
| *"Trung tâm điều hành số IOC & kiến trúc ATTT tổng thể ra sao?"* | PDF **`P19–P20`** hoặc HTML **`Slide 21`** | "Dạ phần IOC & bảo mật chiều sâu **7 lớp + Trung tâm vận hành DOC** sẽ trình bày kỹ ở phần hạ tầng phía sau (hoặc em mở ngay `P19–P20` để Sếp xem sơ đồ)." |
