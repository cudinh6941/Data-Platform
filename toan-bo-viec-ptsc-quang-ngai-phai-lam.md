# TOÀN BỘ VIỆC PTSC QUẢNG NGÃI PHẢI LÀM & KẾT QUẢ CẦN ĐẠT (DATA PLATFORM)

> **Mục đích tài liệu:** Hệ thống hóa toàn bộ đầu việc thực tế mà **PTSC Quảng Ngãi (PQN)** — gồm **Ban Giám đốc**, **Các phòng ban Nghiệp vụ / Key User** và **Team IT** — phải thực hiện từ lúc chuẩn bị khảo sát đến khi vận hành ổn định, kèm **kết quả bắt buộc phải đạt** ở từng bước.
> **Giả định kiến trúc:** Áp dụng theo định hướng kiến nghị **L3 Tenant** trên Hub TCT *(có bổ sung mục riêng ở cuối nếu phải lên **L4 Spoke**)*.
> **Nguồn đối chiếu:** `TCT_Bao cao de xuat ky thuat Data Platform_Final.docx` (Chương 1–5) & Hồ sơ hiện trạng 6 hệ thống PTSC Quảng Ngãi.

---

## TỔNG QUAN NHANH: PQN KHÔNG PHẢI LÀM GÌ & PQN PHẢI LÀM GÌ?

Trước khi đi vào chi tiết, cần phân định rạch ròi ranh giới trách nhiệm giữa **Tổng công ty (TCT)** và **PTSC Quảng Ngãi**:

- **Những việc TCT & Nhà thầu làm (PQN KHÔNG phải tự làm ở mô hình L3):**
  - Không phải mua cụm máy chủ `dHCI 8 node`, SAN Storage, Backup Veeam hay phần mềm ảo hóa VMware.
  - Không phải tự dựng trục tích hợp `ESB`, hệ thống `MDM Hub`, `Lakehouse (MinIO/Iceberg)`, `SIEM` hay `Phòng DOC`.
  - Không phải lập đội kỹ sư trực hạ tầng lõi `24/7`.
  - Không phải tự viết lại 2 phần mềm dùng chung của TCT (**E-Office** và **HRM**).
- **Những việc PQN BẮT BUỘC phải làm (không ai làm thay được):**
  1. **Chốt chủ trương & bộ máy nhân sự** (Cấp 3 Data Owner, Cấp 4 Data Steward, đầu mối 6 phần mềm).
  2. **Chuẩn bị 6 hệ thống nguồn & hạ tầng biên tại PQN** (mạng SD-WAN, 1–2 VM Agent, tài khoản đọc DB/Log an toàn, rà dữ liệu ngầm).
  3. **Khớp nối thiết kế Chương 3** (chốt bảng ánh xạ mã Vật tư/Khách hàng, ma trận phân quyền nội bộ, che dữ liệu cá nhân PII).
  4. **Kiểm soát cổng Landing Zone & Vận hành hằng ngày** (duyệt/từ chối dữ liệu đi lên, sửa lỗi tại phần mềm gốc, đối soát số liệu BI).
  5. **Đàm phán chốt quyền lợi, chi phí (Phương án 3) & SLA** với Tổng công ty.

---

## GIAI ĐOẠN 1 · CHUẨN BỊ TỔ CHỨC & KHẢO SÁT HIỆN TRẠNG (CHƯƠNG 3 – MỤC B.1)

Đây là bước PQN tiếp Đoàn khảo sát của TCT và Nhà thầu tư vấn thiết kế. Nếu bước này chuẩn bị sơ sài, bản thiết kế sau đó sẽ sai hoặc bỏ sót dữ liệu thực tế của PQN.

### 1.1. Thành lập bộ máy nhân sự phối hợp tại PQN
- **PQN phải làm gì?**
  - **Ban Giám đốc (Cấp 3 – Data Owner):** Chỉ định người chịu trách nhiệm cao nhất về dữ liệu đơn vị và ủy quyền người điều phối chung.
  - **Nghiệp vụ & Team IT (Cấp 4):** Bố trí đủ **3 đầu mối cho mỗi phần mềm** *(1 IT + 1 Key User hiểu nghiệp vụ + 1 Lãnh đạo/chuyên viên phụ trách mảng)* cho toàn bộ **6 hệ thống** (*Cảng, ERP FAST, MESX, Bán hàng, E-Office, HRM*) và chỉ định **Data Steward** cho từng mảng.
- **Kết quả cần đạt:**
  - Danh sách nhân sự chính thức (có tên, vai trò, SĐT/email) sẵn sàng làm việc trực tiếp với Đoàn TCT.

### 1.2. Kiểm kê hiện trạng 6 hệ thống & "dữ liệu ngầm"
- **PQN phải làm gì?**
  - **Team IT:** Lập hồ sơ kỹ thuật chi tiết cho **4 phần mềm riêng** (*ERP FAST, MESX, PM Cảng, PM Bán hàng*): đang dùng Database gì (SQL Server/Oracle/MySQL...), phiên bản DBMS, dung lượng hiện tại, tốc độ tăng trưởng/năm, cơ chế sao lưu và khả năng mở API / tài khoản `read-only`.
  - **IT + Nghiệp vụ:** Rà soát toàn bộ **"vùng tối" ngoài 6 phần mềm**: các file Excel tổng hợp tay quan trọng, phần mềm cũ đã ngưng dùng nhưng còn dữ liệu lịch sử cần tra cứu, và thiết bị ngoài/OT (như cân cảng) nếu có.
  - **Nghiệp vụ:** Liệt kê rõ các báo cáo hiện vẫn phải ghép Excel thủ công và các chỗ số liệu giữa các phòng ban đang lệch nhau.
- **Kết quả cần đạt:**
  - **Hồ sơ khảo sát hiện trạng PQN** đầy đủ, được TCT/Nhà thầu và PQN cùng xác nhận (không bỏ sót phần mềm ngầm hay dữ liệu lịch sử).

### 1.3. Đo kiểm hạ tầng mạng biên & máy chủ tận dụng tại chỗ
- **PQN phải làm gì?**
  - **Team IT:** Đo băng thông thực tế và độ ổn định của tuyến **SD-WAN / VPN** kết nối về Cơ quan Tổng công ty (đặc biệt vào giờ cao điểm).
  - Kiểm tra tài nguyên còn trống trên máy chủ hiện hữu (ví dụ `Dell R760xs`) xem có đủ cấp **1–2 máy ảo (VM) nhẹ** để chạy Agent thu thập dữ liệu hay không; kiểm tra phương án đường truyền dự phòng (Internet / 4G-5G).
- **Kết quả cần đạt:**
  - Báo cáo năng lực mạng biên & phương án đặt VM Agent tại phòng máy PQN.

---

## GIAI ĐOẠN 2 · KHỚP NỐI THIẾT KẾ KIẾN TRÚC DỮ LIỆU (CHƯƠNG 3 – MỤC B.2)

Nhà thầu là người vẽ thiết kế tổng thể, nhưng PQN phải ngồi cùng để **khớp nối 5 đầu việc thiết kế `(a) → (e)`** sao cho đúng nghiệp vụ Quảng Ngãi và bảo vệ được hệ thống đang chạy.

### 2.1. Thiết kế Lakehouse & Khung quản trị dữ liệu (`Mục B.2.1`)
- **PQN phải làm gì?**
  - **Nghiệp vụ:** Giải thích và chốt định nghĩa các thuật ngữ, công thức chỉ số đặc thù của PQN (khai thác cảng, tồn kho, doanh thu...) đưa vào **Từ điển nghiệp vụ (*Business Glossary*)** để lên báo cáo TCT không bị hiểu sai.
  - **Ban Giám đốc + Steward:** Thống nhất quy trình vận hành **Landing Zone (Phòng đệm) riêng của PQN** — quy định rõ ai bấm nút *Approve / Reject*, thời hạn SLA xử lý khi có gói dữ liệu lỗi.
  - **Nhân sự / IT:** Rà soát và gắn nhãn toàn bộ cột **Dữ liệu cá nhân nhạy cảm (PII)** (đặc biệt trong **HRM** như bảng lương, số CCCD, SĐT, thông tin cá nhân) để **che giấu (masking)** bắt buộc theo Luật Bảo vệ dữ liệu cá nhân `91/2025/QH15`.
- **Kết quả cần đạt:**
  - Chốt xong thiết kế **Phân vùng Tenant + Landing Zone riêng của PQN** và **Quy chế Data Governance nội bộ** (đảm bảo dữ liệu thô chỉ vào kho chung khi PQN đã duyệt).

### 2.2. Thiết kế nguyên tắc Trục tích hợp ESB (`Mục B.2.2`)
- **PQN phải làm gì?**
  - **Team IT:** Cung cấp chuẩn định dạng ngày giờ, tiền tệ, đơn vị tính, cấu trúc mã chứng từ đang dùng ở 4 phần mềm riêng; xác nhận khả năng gọi **4 API ngang hàng của E-Office** (`CreateTicket`, `ApproveSignEO`, `UpdateDocument`, `UpdateInvoice`).
- **Kết quả cần đạt:**
  - Thống nhất **bộ quy tắc chuẩn hóa & luồng trao đổi dữ liệu qua ESB** cho PQN (đảm bảo số liệu PQN gửi lên trục chung đồng nhất về định dạng và ý nghĩa).

### 2.3. Thiết kế ERD & Chuẩn hóa Master Data (`Mục B.2.3`)
*(Đây là khâu PQN phải dồn nhiều công sức nghiệp vụ nhất!)*
- **PQN phải làm gì?**
  - **Kế toán (FAST) + Vật tư (MESX):** Ngồi đối chiếu xử lý **điểm nóng trùng mã Vật tư / Dịch vụ / Tài sản** giữa FAST và MESX; thống nhất **đâu là nguồn tin cậy chính**.
  - **Bán hàng + Kế toán (FAST) + Khai thác cảng:** Đối chiếu xử lý **điểm nóng trùng mã Khách hàng** nằm rải rác trên cả 3 hệ thống.
  - **Team IT:** Kiểm tra cấu trúc bảng DB của từng phần mềm trong 4 hệ riêng xem phần mềm nào **cho phép bổ sung cột mã chuẩn (`Dual-Code`)** để nhận mã vàng từ MDM hồi lưu về, phần mềm nào **đóng (không sửa DB được)** phải dịch qua bảng ánh xạ trên Hub.
- **Kết quả cần đạt:**
  - **Bảng ánh xạ (Mapping)** các danh mục chủ của PQN về bộ mã chuẩn TCT (sau khi TCT ban hành bộ mã 9 miền).
  - Chốt **phương án hồi lưu mã chuẩn MDM** cho từng phần mềm mà **không làm gãy chứng từ/lịch sử cũ**.

### 2.4. Thiết kế Định danh tập trung & Phân quyền SSO / RBAC (`Mục B.2.4`)
- **PQN phải làm gì?**
  - **Team IT:** Rà soát danh sách user PQN trên **Azure AD (Entra ID / M365)**, E-Office, HRM và 4 phần mềm riêng; kiểm tra đồng bộ tài khoản.
  - **Ban Giám đốc + Các phòng:** Xây dựng **Ma trận phân quyền nội bộ PQN** — quy định rõ từng nhóm chức danh (Ban Giám đốc, Trưởng phòng, Kế toán, Vật tư, Cảng, IT) được xem/sửa/xuất/duyệt bảng dữ liệu và báo cáo nào.
- **Kết quả cần đạt:**
  - **Ma trận phân quyền RBAC riêng cho Tenant PQN & Workspace Power BI (RLS)** tích hợp SSO + MFA qua Azure AD — cô lập tuyệt đối dữ liệu nhạy cảm giữa các phòng ban và với các đơn vị thành viên khác.

### 2.5. Thiết kế kỹ thuật Data Pipeline (`Mục B.2.5`)
- **PQN phải làm gì?**
  - **Team IT:** Chỉ rõ cho nhà thầu **khung giờ cao điểm và giờ chốt sổ kế toán** của ERP FAST, PM Cảng, Bán hàng để né lịch kéo dữ liệu.
  - Phối hợp chốt phương thức thu thập cho từng phần mềm: hệ nào kéo **CDC (đọc Transaction Log)**, hệ nào gọi **API**, hệ nào chạy **Batch ban đêm**.
- **Kết quả cần đạt:**
  - **Bản đặc tả kỹ thuật Pipeline cho 4 PM riêng PQN** (nguồn → đích, tần suất, cơ chế retry/replay khi đứt mạng) với cam kết **0% gây lock bảng hay chậm phần mềm tác nghiệp**.

---

## GIAI ĐOẠN 3 · CHUẨN BỊ KỸ THUẬT & TRIỂN KHAI KẾT NỐI (CHƯƠNG 4 & CHƯƠNG 5)

Khi bắt tay vào triển khai thực tế (cài đặt, nối ống dữ liệu, kiểm thử), Team IT và Nghiệp vụ PQN thực hiện các việc sau:

### 3.1. Cấu hình mạng biên, bảo mật & VM Agent tại PQN
- **PQN phải làm gì?**
  - **Team IT:** Mở **Firewall rule**, cấp `IP Whitelist`, cài đặt chứng chỉ bảo mật **mTLS / VPN IPSec** kết nối từ phòng máy PQN vào **Vùng 5 (DMZ/Integration)** trên Hub TCT.
  - Cấp **1–2 VM nhẹ** (trên Dell R760xs) để cài đặt Agent thu thập (`Debezium / Airbyte`), đồng bộ giờ hệ thống (`NTP`) và kiểm tra định tuyến `DNS` tới 4 server nguồn.
- **Kết quả cần đạt:**
  - Đường truyền mã hóa từ PQN → Hub TCT thông suốt, ổn định, có đường dự phòng khi đứt tuyến chính.

### 3.2. Mở quyền DB an toàn & Cấu hình log trên 4 phần mềm nguồn
- **PQN phải làm gì?**
  - **Team IT:** Tạo tài khoản **`read-only`** (chỉ đọc) hoặc cấp quyền đọc **Transaction Log** cho Cảng, ERP FAST, MESX, Bán hàng; tuyệt đối không cấp tài khoản `admin/write` bừa bãi.
  - Kiểm tra và tăng thời gian giữ log (**`log retention`**) trên DB nguồn đủ dài để khi mạng WAN bị gián đoạn tạm thời, Agent nối lại vẫn đọc tiếp được mà không mất dữ liệu.
- **Kết quả cần đạt:**
  - Dữ liệu từ 4 PM riêng + 2 PM chung (E-Office, HRM) chảy về **Landing Zone PQN** thành công, không ảnh hưởng tốc độ nhập liệu của nhân viên.

### 3.3. Kiểm thử chất lượng, UAT & Đối soát số liệu báo cáo BI
- **PQN phải làm gì?**
  - **Key User + Nghiệp vụ:** Tham gia kiểm thử (**UAT**) các pipeline và bộ báo cáo Power BI đầu ra cho PQN; đối chiếu từng con số trên Dashboard với số liệu gốc đang chạy trên FAST, MESX, Cảng, Bán hàng, HRM.
  - Kiểm tra cơ chế che giấu DLCN (PII masking) xem lương, CCCD có bị lộ ở vùng báo cáo chung hay không.
- **Kết quả cần đạt:**
  - Biên bản **nghiệm thu độ chính xác số liệu 100%** (khớp số giữa báo cáo BI trên Fabric với phần mềm gốc tại PQN) và xác nhận phân quyền RLS đúng người đúng việc.

---

## GIAI ĐOẠN 4 · VẬN HÀNH HẰNG NGÀY, GIÁM SÁT & SỬA LỖI TẠI NGUỒN

Sau khi hệ thống đi vào chạy thật (*Go-Live*), PQN vận hành theo **3 nhịp khép kín** và nguyên tắc tối thượng **SSOT (Single Source of Truth)**:

### 4.1. Vận hành cổng Landing Zone & Xử lý dữ liệu lỗi (Nhịp hằng ngày)
- **PQN phải làm gì?**
  - **Data Steward PQN:** Hằng ngày theo dõi cảnh báo từ cổng **Landing Zone PQN**. Gói dữ liệu nào đạt chuẩn QC thì bấm **Approve** cho vào kho dùng chung; gói nào sai định dạng/thiếu trường/trùng mã thì bấm **Reject** (cách ly lại).
  - **Key User 6 phần mềm:** Khi nhận Ticket báo lỗi Reject, phải **sửa trực tiếp ngay trên phần mềm gốc** (FAST, MESX, Cảng, Bán hàng, HRM, E-Office) để hệ thống tự đồng bộ lại — **tuyệt đối không sửa tay trên file Excel hay sửa đè trong kho báo cáo**.
  - **Ban Giám đốc (Cấp 3):** Phê duyệt trên **10/12 quy trình số hóa** (cấp/thu hồi quyền truy cập, thay đổi cấu trúc, xử lý sự cố, phê duyệt bản ghi chuẩn khi có mâu thuẫn, gắn nhãn 6 chiều, chia sẻ dữ liệu ra ngoài) và giữ quyền **dừng chia sẻ ngay** nếu thấy rủi ro.
- **Kết quả cần đạt:**
  - Dữ liệu lên báo cáo điều hành luôn **sạch – đúng – đủ – kịp thời**, có truy vết nguồn gốc rõ ràng và PQN kiểm soát hoàn toàn dữ liệu của mình.

### 4.2. Giám sát Agent & Phối hợp xử lý sự cố với DOC TCT
- **PQN phải làm gì?**
  - **Team IT:** Theo dõi trạng thái hoạt động của 1–2 VM Agent và tuyến mạng biên SD-WAN tại PQN; phối hợp với **Trung tâm DOC / SOC TCT** khi có cảnh báo đứt luồng dữ liệu, chậm cập nhật hoặc sự cố an ninh (diễn tập ứng cứu theo quy trình 72h).
- **Kết quả cần đạt:**
  - Đảm bảo SLA thông suốt luồng dữ liệu từ PQN lên Hub, xử lý kịp thời các sự cố đường truyền/Agent.

---

## GIAI ĐOẠN 5 · ĐÀM PHÁN CƠ CHẾ, TÀI CHÍNH & CHỐT CẤP VỚI TCT (GĐ 2A)

Song song với kỹ thuật, PQN phải chủ động làm việc với TCT để chốt rõ các điều khoản tài chính và pháp lý nội bộ:

- **PQN phải làm gì?**
  - **Ban Giám đốc + Tài chính + IT:** Làm rõ và chốt **4 vấn đề cốt lõi** với Đoàn TCT trong Giai đoạn 2A:
    1. **Chốt cấp chính thức (L3 Tenant vs L4 Spoke):** Xác nhận ngưỡng sizing cụ thể để bảo vệ phương án **L3 Tenant** (phù hợp nhân lực và tiết kiệm ngân sách cho PQN).
    2. **Chốt tỷ lệ % phân bổ chi phí theo Phương án 3:** Làm rõ công thức chia tiền vận hành/license hằng năm giữa TCT và đơn vị *(và cơ chế TCT đầu tư trước – ghi nợ nếu PQN chưa bố trí kịp ngân sách)*.
    3. **Làm rõ danh mục License & Tích hợp chung:** Mục nào trong 10 mục phần mềm dùng Open Source (`0đ`) vs thương mại; xác nhận 2 hệ dùng chung TCT (**E-Office, HRM**) được miễn phí tích hợp cho đơn vị.
    4. **Chốt tiến độ & SLA thật:** Tiến độ hoàn thành hạ tầng dHCI, trục ESB ở TCT và thời gian SLA duyệt/phản hồi sự cố giữa DOC TCT và PQN.
- **Kết quả cần đạt:**
  - Có **văn bản/biên bản thống nhất rõ ràng** về cấp triển khai, lộ trình, trách nhiệm chi phí và SLA vận hành giữa TCT và PTSC Quảng Ngãi.

---

## PHỤ LỤC · NẾU PQN PHẢI LÊN CẤP L4 SPOKE THÌ PHẢI LÀM THÊM GÌ?

*(Chỉ phát sinh nếu kết quả sizing GĐ2A cho thấy PQN bắt buộc đáp ứng đủ 4 điều kiện lên L4: dữ liệu cực lớn, phân tích OT cường độ cao tại chỗ, ràng buộc pháp lý lưu tại chỗ, và đủ đội IT trực 24/7).*

Nếu lên **L4 Spoke**, PQN vẫn phải làm **đủ 100% toàn bộ các việc L3 ở trên**, và **phải làm thêm 3 khối việc nặng sau**:
1. **Tự đầu tư hạ tầng tại phòng máy PQN:** Mua sắm, lắp đặt cụm **dHCI (~5 node) + SAN Storage + Switch 10G**, thiết bị Backup Immutable (Veeam), nâng cấp nguồn dự phòng/điều hòa phòng máy.
2. **Tự tuyển/bố trí đội ngũ trực 24/7 (khoảng 4–5 kỹ sư chuyên sâu):** Tự quản trị cụm `Kubernetes`, `MinIO`, `Apache Iceberg`, tự chạy pipeline `RAW → SILVER`, giám sát Prometheus/Grafana/ELK, tự vá lỗi bảo mật (patching) và chịu trách nhiệm SLA vận hành tại chỗ.
3. **Đóng gói đồng bộ lên Hub:** Vẫn phải đóng gói các bảng tổng hợp đẩy qua trục **ESB Vùng 5** lên Hub TCT *(vì L4 vẫn không có ESB riêng)*.

---

## BẢNG TÓM TẮT PHÂN VAI TẠI PTSC QUẢNG NGÃI (NHÌN NHANH)

| Đầu việc chính | Ban Giám đốc (Cấp 3) | Nghiệp vụ & Key User (Cấp 4) | Team IT PQN (Cấp 4) |
|---|---|---|---|
| **1. Chủ trương & Nhân sự** | Chốt hướng L3, cử Owner/Steward/Đầu mối | Cử Key User cho 6 PM | Cử IT cho 6 PM, tổng hợp danh sách |
| **2. Khảo sát & Hạ tầng biên** | Duyệt hồ sơ khảo sát | Rà dữ liệu ngầm/Excel tay, chỉ chỗ lệch số | Đo SD-WAN, cấp 1–2 VM Agent, kiểm kê DB 4 PM |
| **3. Thiết kế Chương 3** | Phê duyệt quy chế Governance & RBAC | Chốt từ điển nghiệp vụ, khớp mã Vật tư/KH | Mở `read-only`/Log, kiểm tra Dual-Code, chốt lịch kéo |
| **4. Triển khai & Kiểm thử** | Nghiệm thu tổng thể | Test UAT & đối soát số liệu BI | Cấu hình Firewall/mTLS, cài Agent, mask PII |
| **5. Vận hành hằng ngày** | Duyệt 10/12 quy trình; quyền dừng chia sẻ | Data Steward duyệt Landing Zone; sửa lỗi tại nguồn | Trực Agent & mạng biên; phối hợp DOC TCT |
| **6. Làm việc với TCT** | Chốt cấp L3/L4 & cơ chế vốn PA3 | Xác nhận nghiệp vụ chung | Chốt spec kỹ thuật CDC/API/ESB với Đoàn TCT |
