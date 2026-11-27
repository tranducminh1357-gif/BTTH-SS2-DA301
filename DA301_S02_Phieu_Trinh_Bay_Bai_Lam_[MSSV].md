# PHIẾU TRÌNH BÀY BÀI LÀM THỰC HÀNH - MÔN DA301

## KỸ NĂNG PHÂN TÍCH DỮ LIỆU CÙNG AI AGENT

### Session 02: Xây dựng Data Quality & Preparation Agent Làm sạch Dữ liệu Bán lẻ Đa kênh tại FPT Shop

**Doanh nghiệp ứng dụng:** Hệ thống Bán lẻ Công nghệ FPT Shop (FPT Retail)

---

### PHẦN 1: THÔNG TIN SINH VIÊN & XÁC ĐỊNH BÀI TOÁN

- **Họ và tên sinh viên / Nhóm thực hiện:** [Điền họ và tên]
- **Mã số sinh viên (MSSV):** [Điền MSSV] | **Lớp:** [Điền Lớp]
- **Ngày thực hiện & Nộp bài:** [DD/MM/YYYY]
- **Vấn đề kinh doanh cốt lõi cần giải quyết:** Dữ liệu bán hàng đa kênh (POS và Online) của FPT Shop đang gặp nhiều lỗi nghiêm trọng như khuyết thiếu trường bắt buộc, trùng lặp mã đơn `Order_ID`, sai lệch định dạng ngày tháng, phân mảnh tên danh mục sản phẩm và dị biệt số lượng/đơn giá. Cần xây dựng quy trình Data Quality & Preparation Agent chạy trên Python Sandbox để kiểm định 5 trục chất lượng, chuẩn hóa dữ liệu, cách ly bản ghi lỗi theo nguyên tắc Zero-Deletion và xuất bộ dữ liệu sạch tin cậy cho báo cáo BI.
- **Tập dữ liệu đầu vào sử dụng:** `fpt_shop_raw_sales.csv`, `fpt_shop_store_master.csv`, `DATA_DICTIONARY.md`
- **Môi trường & Công cụ triển khai:** Google Antigravity Agent, Python Deterministic Sandbox

---

### PHẦN 2: BẢNG KẾ HOẠCH BREAK TASK NGHIỆP VỤ (TASK BREAKDOWN MATRIX)

| Task | Tên Nhiệm Vụ Nghiệp Vụ DA | Trọng Tâm Kỹ Thuật DA Áp Dụng | Công Cụ / Kỹ Năng Agent Sử Dụng | Sản Phẩm Đầu Ra Dự Kiến |
| --- | --- | --- | --- | --- |
| **Task 1** | Data Profiling & Kiểm định Toàn diện 5 Trục Chất lượng Dữ liệu | Thống kê tỷ lệ thiếu (Missing Rate), kiểm tra trùng lặp `duplicated()`, kiểm tra kiểu số/miền giá trị, đếm biến thể phân loại & định dạng ngày. | Python Sandbox (`pandas`, `re`), Data Profiling Skill | Bảng Đánh giá Sức khỏe Dữ liệu FPT Shop (Data Health Scorecard) kèm danh sách chi tiết các lỗi phát hiện. |
| **Task 2** | Chuẩn hóa Định dạng Ngày tháng & Đồng nhất Từ điển Danh mục Sản phẩm | Parse ngày đa định dạng (`DD/MM/YYYY`, `DD-MM-YYYY`, `YYYY-MM-DD`) về ISO 8601; chuẩn hóa chuỗi (`strip`) và ánh xạ Dictionary 4 nhóm sản phẩm chuẩn. | Python Sandbox (`fpt_shop_dq_pipeline.py`), Transformation Mapping | Bảng mã chuẩn hóa dữ liệu (Transformation Script) và bảng đối chiếu kết quả trước/sau khi chuẩn hóa. |
| **Task 3** | Nhận diện Dị biệt Thống kê & Thiết lập Bảng Cách ly (Quarantine Log) | Áp dụng quy tắc nghiệp vụ (`Quantity <= 0`, `Unit_Price <= 0`, phi số, `Quantity > 50`, `Total > 150M`, trùng `Order_ID`, thiếu trường bắt buộc) theo nguyên tắc Zero-Deletion. | Python Sandbox, Logic phân nhánh Clean vs. Quarantine | Tệp dữ liệu cách ly `fpt_shop_quarantine_records.csv` và Bảng phân loại nguyên nhân dị biệt. |
| **Task 4** | Xuất bản Bộ Dữ liệu Sạch & Lập Báo cáo Kiểm toán Chất lượng Dữ liệu | Kiểm chứng Null/Duplicate = 0 trên tập sạch, tính `Clean Data Yield Rate %`, đối soát Control Total (`Raw = Clean + Quarantine`), tổng hợp doanh thu theo nhóm/miền. | Python Sandbox, Executive Reporting (Minto Pyramid) | Tệp dữ liệu sạch `fpt_shop_clean_sales.csv` và Tệp Báo cáo Kiểm toán Chất lượng Dữ liệu `fpt_shop_data_quality_report.md`. |

---

### PHẦN 3: BÁO CÁO TIẾN TRÌNH THỰC THI CHI TIẾT TỪNG NHIỆM VỤ

#### NHIỆM VỤ 1: Data Profiling & Kiểm định Toàn diện 5 Trục Chất lượng Dữ liệu

1. **Mục tiêu & Kỹ thuật Phân tích Dữ liệu (DA Techniques):**
   - Các trường dữ liệu khảo sát / đối soát: Toàn bộ 8 cột của `fpt_shop_raw_sales.csv` (`Order_ID`, `Order_Date`, `Store_ID`, `Customer_ID`, `Product_Category`, `Quantity`, `Unit_Price`, `Payment_Method`) đối chiếu với `fpt_shop_store_master.csv` và `DATA_DICTIONARY.md`.
   - Chỉ số / Công thức toán học & thống kê áp dụng:
     - `Completeness (%) = (1 - Số ô trống / Tổng số ô) × 100`
     - `Uniqueness (%) = (1 - Số dòng trùng Order_ID / Tổng số dòng) × 100`
     - `Validity (%) = (1 - Số dòng sai kiểu hoặc vi phạm miền giá trị / Tổng số dòng) × 100`
     - `Consistency (%) = (1 - Số dòng sai chuẩn danh mục / Tổng số dòng) × 100`
     - `Date Format Score (%) = (Số dòng chuẩn ISO YYYY-MM-DD / Tổng số dòng) × 100`
   - Kết quả số học đo đạc cụ thể (60 bản ghi):
     - Completeness: `98,75%` theo ô (6 ô trống: `Customer_ID` 3 [5,00%], `Payment_Method` 2 [3,33%], `Store_ID` 1 [1,67%]); `54/60` dòng đầy đủ (`90,00%`).
     - Uniqueness: `96,67%` (2 dòng trùng `Order_ID`: `FPT-ORD-1015`, `FPT-ORD-1030`).
     - Validity: `93,33%` (4 dòng lỗi: `Quantity = -2`, `Unit_Price = -500000`, `Unit_Price = "Liên hệ"`, `Quantity = 250`).
     - Consistency: `16,67%` (50/60 dòng sai chuẩn, xuất hiện 19 biến thể danh mục).
     - Date Format: `33,33%` (20 dòng `YYYY-MM-DD`, 23 dòng `DD/MM/YYYY`, 17 dòng `DD-MM-YYYY`).
     - **Điểm trung bình 5 trục:** `67,75%`.

2. **Quy trình Điều phối AI Agent trên Google Antigravity:**
   - Câu lệnh Prompt điều phối Agent:

     ```text
     Đọc DATA_DICTIONARY.md, fpt_shop_store_master.csv và fpt_shop_raw_sales.csv. Chạy mã Python trong Sandbox để khảo sát 60 dòng dữ liệu theo 5 trục chất lượng (Completeness, Uniqueness, Validity, Consistency, Date Format) và xuất Bảng Điểm Sức khỏe Dữ liệu (Data Health Scorecard). Không tự ước lượng số học.
     ```
   - Kỹ năng / Tool Agent đã kích hoạt: `read_file`, `write_file`, `run_command` (Python Sandbox chạy `fpt_shop_dq_pipeline.py`).
   - Đánh giá phản hồi & Kiểm chứng ReAct Loop (Thought - Action - Observation): Agent đã đối chiếu đúng `DATA_DICTIONARY.md`, phát hiện chính xác cả lỗi phi số `"Liên hệ"` ở cột `Unit_Price` lẫn 19 biến thể danh mục, không bỏ sót dòng trùng `Order_ID`.

3. **Nhận định Kinh doanh & Rủi ro Phát hiện (Business Insights):**
   - Vấn đề thực tế phát hiện qua số liệu: `83,33%` bản ghi nhập sai tên danh mục chuẩn và `66,67%` bản ghi sai định dạng ngày ISO.
   - Tác động đến FPT Shop: Khi tổng hợp lên BI, doanh thu bị phân mảnh thành 19 nhóm ảo thay vì 4 ngành hàng chính, đồng thời việc lẫn lộn `DD/MM/YYYY` và `MM/DD/YYYY` dễ gây sai lệch báo cáo doanh thu theo tháng.

4. **Minh chứng Bàn giao Nhiệm vụ:**
   - Sản phẩm đầu ra: **Data Health Scorecard** (tổng hợp tại Mục 2 của `datasets/fpt_shop_data_quality_report.md`).

---

#### NHIỆM VỤ 2: Chuẩn hóa Định dạng Ngày tháng & Đồng nhất Từ điển Danh mục Sản phẩm

1. **Mục tiêu & Kỹ thuật Phân tích Dữ liệu (DA Techniques):**
   - Các trường dữ liệu khảo sát / đối soát: `Order_Date`, `Product_Category`, khoảng trắng thừa ở toàn bộ cột văn bản.
   - Chỉ số / Công thức toán học & thống kê áp dụng: Tách parser theo regex `^\d{4}-\d{2}-\d{2}$`, `^\d{2}/\d{2}/\d{4}$`, `^\d{2}-\d{2}-\d{4}$` để chuyển chính xác về `%Y-%m-%d`; áp dụng từ điển ánh xạ 19 biến thể về 4 giá trị chuẩn (`Smartphone`, `Laptop`, `Phụ kiện`, `Tablet`).
   - Kết quả số học đo đạc cụ thể: Chuẩn hóa thành công **60/60** dòng `Order_Date` về `YYYY-MM-DD` và **60/60** dòng `Product_Category` về 4 danh mục chuẩn.

2. **Quy trình Điều phối AI Agent trên Google Antigravity:**
   - Câu lệnh Prompt điều phối Agent:

     ```text
     Viết hàm chuẩn hóa trong Python Sandbox để đưa toàn bộ Order_Date về ISO 8601 (YYYY-MM-DD), loại bỏ khoảng trắng thừa và ánh xạ Product_Category về 4 nhóm chuẩn (Smartphone, Laptop, Phụ kiện, Tablet). In bảng đối chiếu Trước - Sau cho 10 dòng đầu tiên.
     ```
   - Kỹ năng / Tool Agent đã kích hoạt: `run_command` (Python `pandas`, `re`).
   - Đánh giá phản hồi & Kiểm chứng ReAct Loop: Agent xử lý đúng định dạng ngày Việt Nam (`08/04/2025` -> `2025-04-08`) thay vì để pandas tự đoán nhầm sang tháng 8 ngày 4.

3. **Nhận định Kinh doanh & Rủi ro Phát hiện (Business Insights):**
   - Vấn đề thực tế phát hiện qua số liệu: Nhân viên nhập tay quá nhiều tên thương hiệu/viết tắt (`Laptop Dell`, `Laptop Asus`, `iPad`, `Sac cap`, `Tai nghe`, `DT`, `PK`, `TB`, `LT`).
   - Tác động đến FPT Shop: Chuẩn hóa giúp gom đúng doanh thu từng ngành hàng để tính tồn kho và hoa hồng chính xác.

4. **Minh chứng Bàn giao Nhiệm vụ:**
   - Bảng đối chiếu Trước - Sau (10 dòng mẫu từ Python Sandbox):
     - `FPT-ORD-1001`: `08/04/2025` -> `2025-04-08` | `SmartPhone` -> `Smartphone`
     - `FPT-ORD-1002`: `08-09-2025` -> `2025-09-08` | `Dien thoai` -> `Smartphone`
     - `FPT-ORD-1003`: `25-03-2025` -> `2025-03-25` | `PK` -> `Phụ kiện`
     - `FPT-ORD-1004`: `03/07/2025` -> `2025-07-03` | `PK` -> `Phụ kiện`
     - `FPT-ORD-1005`: `13-02-2025` -> `2025-02-13` | `TB` -> `Tablet`
     - `FPT-ORD-1006`: `2025-04-22` -> `2025-04-22` | `DT` -> `Smartphone`
     - `FPT-ORD-1007`: `2025-06-06` -> `2025-06-06` | `iPad` -> `Tablet`
     - `FPT-ORD-1008`: `21-03-2025` -> `2025-03-21` | `Smartphone` -> `Smartphone`
     - `FPT-ORD-1009`: `27/01/2025` -> `2025-01-27` | `Laptop Dell` -> `Laptop`
     - `FPT-ORD-1010`: `23/06/2025` -> `2025-06-23` | `Laptop Asus` -> `Laptop`

---

#### NHIỆM VỤ 3: Nhận diện Dị biệt Thống kê & Thiết lập Bảng Cách ly (Quarantine Log)

1. **Mục tiêu & Kỹ thuật Phân tích Dữ liệu (DA Techniques):**
   - Các trường dữ liệu khảo sát / đối soát: `Order_ID`, `Store_ID`, `Customer_ID`, `Payment_Method`, `Quantity`, `Unit_Price`.
   - Chỉ số / Công thức toán học & thống kê áp dụng: Kiểm tra trùng lặp `Order_ID`; kiểm tra `Quantity <= 0` hoặc `Unit_Price <= 0` hoặc phi số; kiểm tra ngoại lai `Quantity > 50` hoặc `Quantity × Unit_Price > 150.000.000`; kiểm tra khuyết thiếu trường bắt buộc và `Store_ID` hợp lệ.
   - Kết quả số học đo đạc cụ thể: Tách **12 bản ghi (20,00%)** sang bảng cách ly:
     - `ERR_05_MISSING_MANDATORY`: **6** bản ghi (`FPT-ORD-1007`, `1018`, `1023`, `1042`, `1045`, `1050`).
     - `ERR_02_INVALID_NUMERIC`: **3** bản ghi (`FPT-ORD-1012` SL `-2`, `FPT-ORD-1028` Giá `-500.000`, `FPT-ORD-1055` Giá `"Liên hệ"`).
     - `ERR_01_DUPLICATE`: **2** bản ghi (`FPT-ORD-1015`, `FPT-ORD-1030`).
     - `ERR_03_EXTREME_OUTLIER`: **1** bản ghi (`FPT-ORD-1040` SL `250` Phụ kiện, tổng `62.500.000 VNĐ`).

2. **Quy trình Điều phối AI Agent trên Google Antigravity:**
   - Câu lệnh Prompt điều phối Agent:

     ```text
     Áp dụng nguyên tắc Zero-Deletion, tách các bản ghi lỗi/nghi vấn (trùng Order_ID, số lượng/đơn giá <= 0 hoặc phi số, SL > 50 hoặc tổng tiền > 150 triệu, thiếu trường bắt buộc) sang tệp datasets/fpt_shop_quarantine_records.csv kèm cột Error_Code và Quarantine_Reason.
     ```
   - Kỹ năng / Tool Agent đã kích hoạt: `run_command`, `write_file`.
   - Đánh giá phản hồi & Kiểm chứng ReAct Loop: Toàn bộ 12 bản ghi lỗi được bảo toàn nguyên vẹn kèm lý do cụ thể, không bị xóa mất dữ liệu gốc.

3. **Nhận định Kinh doanh & Rủi ro Phát hiện (Business Insights):**
   - Vấn đề thực tế phát hiện qua số liệu: Đơn `FPT-ORD-1040` có `Quantity = 250` (Phụ kiện, `62.500.000 VNĐ`) có thể là đơn B2B hoặc nhập thừa số 0; 3 đơn giá trị âm/chữ làm gãy phép tính doanh thu nếu đưa thẳng vào BI.
   - Tác động đến FPT Shop: Cần gửi danh sách 12 đơn này về quản lý cửa hàng xác minh trước khi ghi nhận doanh thu chính thức.

4. **Minh chứng Bàn giao Nhiệm vụ:**
   - Tệp `datasets/fpt_shop_quarantine_records.csv` (12 dòng + 2 cột `Error_Code`, `Quarantine_Reason`).

---

#### NHIỆM VỤ 4: Xuất bản Bộ Dữ liệu Sạch & Lập Báo cáo Kiểm toán Chất lượng Dữ liệu

1. **Mục tiêu & Kỹ thuật Phân tích Dữ liệu (DA Techniques):**
   - Các trường dữ liệu khảo sát / đối soát: 48 bản ghi sạch + `Total_Revenue_VND = Quantity × Unit_Price`.
   - Chỉ số / Công thức toán học & thống kê áp dụng: `Clean Data Yield Rate = (48 / 60) × 100 = 80,00%`; kiểm tra Control Total `48 + 12 = 60`; tính `Sum`, `Mean`, `Median`.
   - Kết quả số học đo đạc cụ thể:
     - Null count: `0` | Duplicate `Order_ID`: `0`.
     - Tổng doanh thu sạch: `1.191.550.000 VNĐ` (Mean: `24.823.958 VNĐ` | Median: `18.000.000 VNĐ`).
     - Laptop dẫn đầu doanh thu (`560.000.000 VNĐ` - 47,00%), theo sau là Tablet (`375.000.000 VNĐ`), Smartphone (`220.500.000 VNĐ`), Phụ kiện (`36.050.000 VNĐ`).

2. **Quy trình Điều phối AI Agent trên Google Antigravity:**
   - Câu lệnh Prompt điều phối Agent:

     ```text
     Xuất bộ dữ liệu sạch ra datasets/fpt_shop_clean_sales.csv, kiểm tra Control Total (Raw = Clean + Quarantine) và soạn Báo cáo Kiểm toán Chất lượng Dữ liệu tại datasets/fpt_shop_data_quality_report.md theo nguyên tắc Minto Pyramid kèm 3 giải pháp kiểm soát dữ liệu tại nguồn.
     ```
   - Kỹ năng / Tool Agent đã kích hoạt: `run_command`, `write_file`.
   - Đánh giá phản hồi & Kiểm chứng ReAct Loop: Agent xác minh `60 == 60 -> True`, Null = 0, Duplicate = 0, và xuất báo cáo đầy đủ số liệu thực chứng.

3. **Nhận định Kinh doanh & Rủi ro Phát hiện (Business Insights):**
   - Vấn đề thực tế phát hiện qua số liệu: Mất 20% số lượng giao dịch vào diện cách ly vì thiếu kiểm soát đầu vào tại POS/Web (đặc biệt khuyết `Customer_ID`, `Payment_Method`, `Store_ID`).
   - Tác động đến FPT Shop: Cần triển khai 3 giải pháp Validation on Input (Dropdown danh mục/cửa hàng, khóa kiểu số > 0 & Idempotency Key, cảnh báo đơn > 50 sản phẩm).

4. **Minh chứng Bàn giao Nhiệm vụ:**
   - Tệp `datasets/fpt_shop_clean_sales.csv` và `datasets/fpt_shop_data_quality_report.md`.

---

### PHẦN 4: ĐỐI SOÁT TOÀN VẸN & KIỂM CHỨNG SỐ HỌC (DATA SANITY CHECK)

- [x] 1. Tổng số dòng dữ liệu đầu ra được giải trình đầy đủ (`60 dòng gốc = 48 dòng sạch + 12 dòng cách ly`).
- [x] 2. Toàn bộ các chỉ số thống kê (`Mean = 24.823.958 VNĐ`, `Median = 18.000.000 VNĐ`, `Sum = 1.191.550.000 VNĐ`) đã được kiểm tra bằng Python Sandbox (`fpt_shop_dq_pipeline.py`), không có sai số ảo giác từ AI.
- [x] 3. Không có bất kỳ giá trị `NaN`, `Null` hoặc định dạng sai lệch nào xuất hiện trong tệp dữ liệu sạch bàn giao (`Null count = 0`, `Duplicate Order_ID = 0`).
- [x] 4. Báo cáo tuân thủ nguyên tắc Minto Pyramid (thông điệp trọng tâm đặt trước, số liệu minh chứng đặt sau).

---

### PHẦN 5: DANH MỤC 02 SẢN PHẨM BÀN GIAO (DELIVERABLES SUBMISSION)

1. **Sản phẩm 1: Phiếu trình bày bài làm thực hành (Worksheet Breakdown):**
   - Tên tệp nộp: `DA301_S02_Phieu_Trinh_Bay_Bai_Lam_[MSSV].md`
   - Tình trạng: Đã hoàn thiện 100% nội dung các phần trên theo chuẩn nghiệp vụ (chỉ cần điền thông tin cá nhân ở Phần 1 và đổi tên tệp theo MSSV).
2. **Sản phẩm 2: Tệp kết quả phân tích trả từ AI Agent:**
   - Tệp dữ liệu sạch xuất bản: `datasets/fpt_shop_clean_sales.csv`
   - Tệp dữ liệu cách ly: `datasets/fpt_shop_quarantine_records.csv`
   - Tệp báo cáo kiểm toán: `datasets/fpt_shop_data_quality_report.md`
   - Mã nguồn Python Sandbox: `fpt_shop_dq_pipeline.py`
   - Đường dẫn Google Drive / Kho lưu trữ bài làm: `[Điền link Google Drive bài làm của bạn nếu có]`

