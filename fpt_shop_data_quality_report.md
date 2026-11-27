# BÁO CÁO KIỂM TOÁN CHẤT LƯỢNG DỮ LIỆU (DATA QUALITY AUDIT REPORT)

**Đơn vị:** Hệ thống Bán lẻ Công nghệ FPT Shop (FPT Retail)  
**Người nhận:** Giám đốc Vận hành (COO)  
**Nguồn dữ liệu kiểm toán:** `fpt_shop_raw_sales.csv` (60 bản ghi), `fpt_shop_store_master.csv` (15 cửa hàng), `DATA_DICTIONARY.md`  
**Công cụ thực thi:** Google Antigravity Data Quality Agent & Python Deterministic Sandbox

---

## 1. Tóm tắt Điều hành (Executive Summary - Minto Pyramid)

Dữ liệu bán hàng thô (`fpt_shop_raw_sales.csv`) chỉ đạt **67,75%** điểm sức khỏe tổng thể trên 5 trục chất lượng, trong đó nghiêm trọng nhất là tính nhất quán danh mục (**16,67%**) và chuẩn hóa ngày tháng (**33,33%**). Sau khi chạy quy trình làm sạch và áp dụng nguyên tắc **Zero-Deletion**, hệ thống đã thu hồi được **48/60 bản ghi sạch (Clean Data Yield Rate = 80,00%)** với tổng doanh thu thực chứng **1.191.550.000 VNĐ**, đồng thời cách ly **12 bản ghi lỗi/nghi vấn (20,00%)** sang bảng `fpt_shop_quarantine_records.csv` để bộ phận cửa hàng đối soát.

---

## 2. Bảng Điểm Sức khỏe Dữ liệu Trước & Sau Làm sạch

| Trục Chất lượng Dữ liệu | Kết quả Đo đạc Dữ liệu Thô (60 dòng) | Điểm Trước Làm sạch | Trạng thái Sau Làm sạch (48 dòng) |
| :--- | :--- | :---: | :---: |
| **1. Completeness (Hoàn chỉnh)** | 6 ô khuyết thiếu (`Customer_ID`: 3, `Payment_Method`: 2, `Store_ID`: 1) | 98,75% (ô) / 90,00% (dòng) | **100,00%** (0 giá trị Null) |
| **2. Uniqueness (Duy nhất)** | 2 bản ghi trùng lặp `Order_ID` (`FPT-ORD-1015`, `FPT-ORD-1030`) | 96,67% | **100,00%** (0 trùng lặp) |
| **3. Validity (Hợp lệ)** | 4 bản ghi lỗi/ngoại lai (`SL=-2`, `Giá=-500.000`, `Giá="Liên hệ"`, `SL=250`) | 93,33% | **100,00%** (100% số nguyên > 0) |
| **4. Consistency (Nhất quán)** | 50/60 dòng dùng 19 biến thể gõ tay danh mục (`DT`, `PK`, `TB`, `LT`...) | 16,67% | **100,00%** (4 nhóm chuẩn) |
| **5. Timeliness / Format (Ngày)** | 40/60 dòng sai chuẩn ISO (`23` dòng `DD/MM/YYYY`, `17` dòng `DD-MM-YYYY`) | 33,33% | **100,00%** (`YYYY-MM-DD`) |
| **Điểm Tổng thể (Trung bình 5 trục)** | — | **67,75%** | **100,00%** |

---

## 3. Phân bổ Lỗi & Dữ liệu Cách ly (`fpt_shop_quarantine_records.csv`)

Áp dụng nguyên tắc **Zero-Deletion**, 12 bản ghi vi phạm được giữ nguyên vẹn để đối soát theo phân bổ sau:

```text
ERR_05_MISSING_MANDATORY | ██████ (6 bản ghi - 50,0%) : FPT-ORD-1007, 1018, 1023, 1042, 1045, 1050
ERR_02_INVALID_NUMERIC   | ███    (3 bản ghi - 25,0%) : FPT-ORD-1012 (SL=-2), 1028 (Giá=-500k), 1055 ("Liên hệ")
ERR_01_DUPLICATE         | ██     (2 bản ghi - 16,7%) : FPT-ORD-1015, FPT-ORD-1030 (trùng lặp đồng bộ)
ERR_03_EXTREME_OUTLIER   | █      (1 bản ghi -  8,3%) : FPT-ORD-1040 (SL=250 Phụ kiện = 62,5 triệu VNĐ)
```

---

## 4. Kết quả Kinh doanh Thực chứng trên Bộ Dữ liệu Sạch (48 Đơn hàng)

- **Tổng doanh thu sạch:** `1.191.550.000 VNĐ` (Trung bình: `24.823.958 VNĐ/đơn` | Trung vị: `18.000.000 VNĐ/đơn`).
- **Theo danh mục chuẩn:**
  - `Laptop`: 12 đơn | 22 sản phẩm | **560.000.000 VNĐ** (47,00% doanh thu)
  - `Tablet`: 11 đơn | 23 sản phẩm | **375.000.000 VNĐ** (31,47% doanh thu)
  - `Smartphone`: 8 đơn | 13 sản phẩm | **220.500.000 VNĐ** (18,51% doanh thu)
  - `Phụ kiện`: 17 đơn | 44 sản phẩm | **36.050.000 VNĐ** (3,03% doanh thu)
- **Theo vùng miền:** Miền Bắc (`507.200.000 VNĐ`, 16 đơn), Miền Nam (`354.550.000 VNĐ`, 24 đơn), Miền Trung (`329.800.000 VNĐ`, 8 đơn).

---

## 5. Đề xuất 03 Giải pháp Kiểm soát Dữ liệu tại Nguồn (Validation on Input)

1. **Khóa danh mục bằng Dropdown & Bảng tham chiếu (Master Data Enforcement):** Thay thế ô nhập tay `Product_Category` và `Store_ID` trên POS/Web bằng danh sách chọn cố định (chỉ cho phép 4 giá trị chuẩn và `Store_ID` có trong `fpt_shop_store_master`), loại bỏ triệt để 19 biến thể gõ tay và lỗi khuyết `Store_ID`.
2. **Ràng buộc kiểu dữ liệu, miền giá trị & Idempotency Key tại API/POS:** Chặn lưu đơn hàng nếu `Quantity <= 0`, `Unit_Price <= 0` hoặc chứa ký tự chữ (`"Liên hệ"`), đồng thời gắn cơ chế chống trùng lặp `Order_ID` (Idempotency) khi đồng bộ đa kênh và tự động chuẩn hóa `Order_Date` về ISO `YYYY-MM-DD` ở tầng ứng dụng.
3. **Cảnh báo ngưỡng đơn hàng lớn (Soft Warning > 50 sản phẩm hoặc > 150 triệu VNĐ) & Trường bắt buộc:** Bắt buộc nhập `Payment_Method` và `Customer_ID` (hoặc mã khách vãng lai chuẩn hóa `CUST-GUEST`) trước khi xuất hóa đơn; yêu cầu xác nhận quản lý cửa hàng khi `Quantity > 50` để tách bạch đơn B2B và lỗi gõ thừa số 0.

