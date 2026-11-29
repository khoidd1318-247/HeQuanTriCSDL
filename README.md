# Urban Traffic Pattern Analysis & Congestion Forecasting Using Drone Data

> **Môn học:** Hệ quản trị cơ sở dữ liệu (Database Management Systems)  
> **Đề tài:** Phân tích mô hình giao thông đô thị và dự báo ùn tắc ngắn hạn sử dụng dữ liệu giao thông thu thập bằng UAV  
> **Tên tiếng Anh:** Urban Traffic Pattern Analysis and Short-Term Congestion Forecasting Using Drone-Collected Traffic Data  
> **Hệ quản trị CSDL:** Microsoft SQL Server (T-SQL Engine) — Database: `UAV_TrafficDB`  

---

## Hướng dẫn cài đặt và chạy dự án (Setup & Execution Guide)

### Yêu cầu hệ thống (Prerequisites)
1. **Hệ quản trị CSDL:** Microsoft SQL Server (2019 / 2022 trở lên) và công cụ **SQL Server Management Studio (SSMS)**.
2. **Trình điều khiển kết nối:** `ODBC Driver 17 for SQL Server` hoặc `ODBC Driver 18 for SQL Server`.
3. **Môi trường lập trình:** Python `3.10+` (khuyến nghị `Python 3.11` hoặc `3.12`).

---

### Bước 1: Khởi tạo CSDL `UAV_TrafficDB` trên SQL Server (SSMS)

Toàn bộ 6 mô-đun của dự án sử dụng chung một Cơ sở dữ liệu duy nhất là **`UAV_TrafficDB`**. Mở **SSMS**, kết nối vào SQL Server (`localhost`) và mở lần lượt các file `.sql` theo thứ tự dưới đây rồi nhấn **`F5` (Execute)**:

1. **Khởi tạo Mô-đun 1 (Tạo Database `UAV_TrafficDB` và bảng gốc):**
   - `sql/Module1_Traffic_Dataset_Management/01_schema.sql`
   - `sql/Module1_Traffic_Dataset_Management/02_procedures_triggers.sql`
2. **Khởi tạo Mô-đun 2 (Bảng phân tích, Hàm, Thủ tục, Trigger & Kiểm thử):**
   - Chạy các file trong `sql/Module2_Traffic_Pattern_Analysis/01_schema/` (`01_create_database.sql` -> `04_create_indexes.sql`)
   - Chạy các file trong `02_functions/`, `03_procedures/`, `04_triggers/`
   - *(Tùy chọn)* Chạy `sql/Module2_Traffic_Pattern_Analysis/tests/01_insert_test_data.sql` và `02_test_cases.sql` để xem kết quả kiểm thử T-SQL.
3. **Khởi tạo Mô-đun 4 (Bảng quan sát & View phục vụ Dashboard):**
   - `sql/Module4_Traffic_Dashboard/sql/01_schema_and_programmability.sql`
4. **Khởi tạo Mô-đun 5 (Bảng thực nghiệm, Hàm, Thủ tục & Dữ liệu Benchmark ARIMA vs Prophet):**
   - `sql/Module5_Experiment_Management/01_experiment_schema.sql`
   - `sql/Module5_Experiment_Management/02_experiment_functions_views.sql`
   - `sql/Module5_Experiment_Management/03_experiment_procedures.sql`
   - `sql/Module5_Experiment_Management/04_sample_benchmarks.sql`
5. **Khởi tạo Mô-đun 6 (Bảng Kiểm toán Audit Trail, Trigger bảo mật & Thủ tục xuất báo cáo):**
   - `sql/Module6_Reporting/01_reporting_audit_schema.sql`
   - `sql/Module6_Reporting/02_audit_triggers.sql`
   - `sql/Module6_Reporting/03_reporting_views_procedures.sql`

---

### Bước 2: Cài đặt thư viện Python

Mở **Windows PowerShell** hoặc **Terminal** tại thư mục gốc của dự án và cài đặt đầy đủ các thư viện cần thiết:

```powershell
python -m pip install pandas numpy scipy statsmodels prophet scikit-learn matplotlib openpyxl reportlab streamlit plotly sqlalchemy pyodbc pytest
```

Hoặc cài đặt trực tiếp từ các tệp `requirements.txt` của từng mô-đun:

```powershell
python -m pip install -r sql/Module1_Traffic_Dataset_Management/requirements.txt
python -m pip install -r sql/Module3_Traffic_Forecasting/requirements.txt
python -m pip install -r sql/Module4_Traffic_Dashboard/requirements.txt
python -m pip install -r sql/Module6_Reporting/requirements.txt
```

---

### Bước 3: Chạy các Mô-đun xử lý dữ liệu, Dự báo & Xuất báo cáo (CLI)

Từ thư mục gốc của dự án, bạn có thể chạy độc lập từng mô-đun bằng các lệnh sau:

#### 1. Chạy Mô-đun 1 — Kiểm định chất lượng dữ liệu & Trích xuất Metadata:
```powershell
python sql/Module1_Traffic_Dataset_Management/src/dataset_manager.py --input data/uav_traffic_sample.csv --dataset-name "inD" --location "Intersection_A"
```
> Kết quả sẽ sinh ra báo cáo kiểm định chất lượng dữ liệu tại `reports/data_quality_report.json` và `reports/dataset_metadata.json`.

#### 2. Chạy Mô-đun 3 — Huấn luyện mô hình dự báo ngắn hạn (ARIMA & Prophet):
```powershell
cd sql/Module3_Traffic_Forecasting
python main.py
cd ../..
```
> Chương trình tự động nạp dữ liệu từ `data/uav_traffic_sample.csv`, tổng hợp theo khung thời gian, huấn luyện mô hình ARIMA và Facebook Prophet, in bảng đánh giá sai số (`MAE`, `RMSE`, `MAPE`) và lưu biểu đồ dự báo `forecast_comparison.png`.

#### 3. Chạy Mô-đun 5 — Quản lý cấu hình thực nghiệm & Tái lập kết quả:
```powershell
python sql/Module5_Experiment_Management/src/experiment_manager.py
```
> Xuất tệp cấu hình thực nghiệm chuẩn hóa tại `reports/experiment_manifest.json`.

#### 4. Chạy Mô-đun 6 — Xuất báo cáo tổng hợp tự động (Excel `.xlsx` & PDF):
```powershell
python sql/Module6_Reporting/src/report_generator.py
```
> Tự động sinh báo cáo trang tính đa tab tại `reports/Traffic_Pattern_Report.xlsx` và báo cáo tổng hợp PDF tại `reports/Traffic_Analytics_Executive_Summary.pdf`.

#### 5. Chạy bộ Kiểm thử tự động (Unit Tests):
```powershell
python -m pytest sql/Module1_Traffic_Dataset_Management/tests sql/Module5_Experiment_Management/tests sql/Module6_Reporting/tests
```

---

### Bước 4: Khởi chạy Giao diện Web Dashboard (Streamlit)

Dự án cung cấp **2 giao diện Web Dashboard** trực quan:

#### Cách 1: Chạy Dashboard chuyên biệt của Mô-đun 4 (`sql/Module4_Traffic_Dashboard/app.py`)
```powershell
streamlit run sql/Module4_Traffic_Dashboard/app.py
```
Sau khi trình duyệt mở địa chỉ `http://localhost:8501`, ở thanh công cụ bên trái (**Nguồn dữ liệu**), bạn có thể chọn 1 trong 2 chế độ:
- **Tải CSV chuẩn hóa:** Nhấn **Upload** và chọn file `data/uav_traffic_sample.csv`.
- **SQL Server:** Giữ nguyên cấu hình mặc định (`Server: localhost`, `Database: UAV_TrafficDB`, `Bảng: dbo.TrafficObservation`, tích chọn `Windows Authentication`) và nhấn **Kết nối và tải dữ liệu**. *(Nếu bảng `dbo.TrafficObservation` đang trống, ứng dụng sẽ tự động nạp 2.100 dòng dữ liệu mẫu từ `data/uav_traffic_sample.csv` vào SQL Server và hiển thị ngay biểu đồ).*

#### Cách 2: Chạy Ứng dụng Quản trị Tổng hợp toàn dự án (`app/app.py`)
```powershell
streamlit run app/app.py
```
> Cung cấp cái nhìn tổng thể xuyên suốt cả 6 mô-đun: Quản lý Dataset, Phân tích Điểm nóng ùn tắc, Dự báo ARIMA/Prophet, Quản lý Thực nghiệm và Nhật ký Kiểm toán Hệ thống.



---

## Tài liệu Checklist, Requirements và Đánh giá Đồ án

### 1. Bảng Checklist hoàn thiện hệ thống và đánh giá thực tế

| STT | Hạng mục Checklist | Phụ trách | Kết quả đạt được & Vị trí báo cáo | Mức đạt | Hạn chế còn tồn tại |
|:---:|---|---|---|:---:|---|
| 1 | CSDL `UAV_TrafficDB` trên SQL Server | Khôi & Cả nhóm | Kết nối ổn định `.\SQLEXPRESS` (ODBC 18), tích hợp 6 mô-đun (Trang 14–26). | **100%** | Chạy trên SQL Server Express cục bộ, chưa triển khai Cloud. |
| 2 | Module 1 – Import & Kiểm định dữ liệu | Trần Tiến Dũng | 4 bảng SQL, 5 quy tắc kiểm định, SHA-256, JSON & pytest (Trang 11, 14–16). | **90%** | Mới test trên tập mẫu 2.100 dòng, chưa stress-test dữ liệu gốc 25 Hz. |
| 3 | Module 2 – Phân tích giao thông & Index | Phạm Quốc Huy | 4 Views 5 phút, `usp_TrafficPatternSummary` & Covering Index (Trang 16–20). | **85%** | Luồng ETL ánh xạ tọa độ `(X,Y)` -> `RoadSegmentID` & dấu thập phân staging chưa tự động 100%. |
| 4 | Module 3 – Dự báo ARIMA vs Prophet | Ngọc Trầm | Gom cụm 1/5/15min, MAE/RMSE/MAPE/R², xuất CSV & PNG (Trang 20, 29, 39). | **90%** | Ở khung 1min mẫu ngắn 30 phút, Prophet bật `daily_seasonality=True` nên bị lệch pha. |
| 5 | Module 4 – Dashboard 6 Tab & RBAC | Vũ Thị Thanh Ngân | `vw_TrafficMinuteSummary`, `usp_DashboardKPI`, 6 Tab Plotly (Trang 22, 27–29). | **90%** | Phân quyền RBAC dùng hộp chọn vai trò mô phỏng, chưa có đăng nhập mật khẩu/JWT. |
| 6 | Module 5 – Quản lý Thực nghiệm | Dương Đình Khôi | Auto-seed 6 chuẩn + form lưu trực tiếp -> 11 dòng `dbo.EXPERIMENTS` (Trang 23, 29). | **100%** | Chưa có nút xóa/chỉnh sửa trực tiếp thực nghiệm cũ trên giao diện Web. |
| 7 | Module 6 – Xuất Báo cáo Excel/PDF | Dương Đình Khôi | Xuất Excel 4 sheet (`.xlsx`) & PDF tiếng Việt Unicode (`.pdf`) (Trang 24, 32–34). | **95%** | Tệp PDF tóm tắt điều hành hiện mới có bảng số liệu, chưa nhúng trực tiếp ảnh biểu đồ. |
| 8 | Giao dịch ACID, Cô lập & Audit Log | Dương Đình Khôi | Chạy thật `COMMIT` `TrackID=9`, `REPEATABLE READ`, `Deadlock` & Tab 6 (Trang 25, 35–37). | **100%** | Kịch bản Deadlock mới mô phỏng thủ công qua 2 cửa sổ SSMS. |
| 9 | Bộ sơ đồ Draw.io & Báo cáo 45 trang | Cả 5 thành viên | Đủ 39 Hình, 10 Bảng, Mục lục tự động, Logo UTH, Phụ lục A (Trang 1–45). | **95%** | Một vài sơ đồ cũ ở M1/M2 còn khác tông màu nền tối/sáng so với bộ Draw.io chuẩn. |

---

### 2. Bảng Đóng góp thực tế của 5 thành viên (GitHub & Báo cáo)

| STT | Họ và tên | Vai trò & Mô-đun | Commits | Nội dung đóng góp chính (Kèm trang trong Báo cáo 45 trang) |
|:---:|---|---|:---:|---|
| 1 | Dương Đình Khôi | Nhóm trưởng — Module 5, 6 & Tích hợp | **20** | Use Case & RBAC, Kiến trúc 4 tầng, Module 5–6, ACID/Audit Log, Master Dashboard `app.py` & Tổng hợp báo cáo (Trang 1–10, 14, 23–26, 32–38). |
| 2 | Trần Tiến Dũng | Thành viên — Module 1 (Dataset) | **10** | Đặc tả inD/pNEUMA, ERD 4 bảng, script 01–03 SQL, `dataset_manager.py`, kiểm định 5 tiêu chí & pytest (Trang 11, 14–16). |
| 3 | Phạm Quốc Huy | Thành viên — Module 2 (Analysis) | **24** | Lý thuyết Greenshields ($q, k, v$), 4 Views 5 phút, `usp_TrafficPatternSummary`, điểm nóng & Covering Index (Trang 11–13, 16–20). |
| 4 | Ngọc Trầm | Thành viên — Module 3 (Forecasting) | **14** | Gom cụm 1/5/15min, Train/Test, ARIMA(2,1,2) vs Prophet, MAE/RMSE/MAPE/R², `main.py` & `forecasting.py` (Trang 13, 20–22, 29–31, 39–44). |
| 5 | Vũ Thị Thanh Ngân | Thành viên — Module 4 (Dashboard) | **12** | `TrafficObservation`, `vw_TrafficMinuteSummary`, `usp_DashboardKPI`, sơ đồ 6 Tab & giao diện trực quan hóa Streamlit (Trang 22–23, 27–29). |

---

### 3. Đánh giá các Requirements đã đáp ứng (FR1–FR6 & Kỹ thuật HQTCSDL)

#### 3.1. Yêu cầu chức năng theo Đề cương nghiên cứu (FR1 – FR6)

| Mã | Nhóm Requirement | Nội dung đã cài đặt thực tế | Mức đạt | Ghi chú / Giới hạn hiện tại |
|:---:|---|---|:---:|---|
| **FR1** | Phân quyền người dùng (RBAC) | Khóa/mở thật theo 4 vai trò (Admin, Researcher, Analyst, Student) trên Dashboard. | **90%** | Dùng Role Selector mô phỏng, chưa tích hợp đăng nhập mật khẩu/JWT & SQL Login riêng. |
| **FR2** | Quản lý & Kiểm định tập dữ liệu | Đọc CSV/TSV/TXT; kiểm định 5 quy tắc; sinh SHA-256, JSON & lưu 4 bảng SQL. | **90%** | Kiểm thử trên tập mẫu 2.100 dòng, chưa có giao diện tải file lớn trực tiếp từ Web. |
| **FR3** | Phân tích mô hình giao thông | Tính $q, k, v$; biểu đồ Greenshields động; 4 Views 5 phút & phát hiện điểm nóng. | **85%** | Chưa tự động hóa hoàn toàn ETL ánh xạ tọa độ `(X,Y)` -> `RoadSegmentID`; ngưỡng 20 km/h cố định. |
| **FR4** | Dự báo ùn tắc ngắn hạn | Đối sánh ARIMA(2,1,2) vs Prophet trên 1/5/15min; chuyển Dự báo động & Chuẩn SQL. | **90%** | Dự báo đơn biến; Prophet cần tắt `daily_seasonality` khi chạy trên đợt bay mẫu ngắn 30 phút. |
| **FR5** | Quản lý thực nghiệm & Tái lập | Lưu cố định 11 thực nghiệm (siêu tham số, Seed=42, TrainTestRatio) vào `dbo.EXPERIMENTS`. | **100%** | Đáp ứng đầy đủ yêu cầu tái lập thực nghiệm. |
| **FR6** | Xuất báo cáo & Kiểm toán | Xuất Excel 4 sheet & PDF tiếng Việt Unicode; ghi vết `dbo.GENERATED_REPORTS` & `AUDIT_LOGS`. | **95%** | File PDF tóm tắt điều hành chưa nhúng trực tiếp hình biểu đồ. |

#### 3.2. Yêu cầu kỹ thuật học phần Hệ quản trị Cơ sở dữ liệu (Microsoft SQL Server)

| Nhóm kỹ thuật HQTCSDL | Các đối tượng đã triển khai thực tế trong `UAV_TrafficDB` | Mức đạt | Ghi chú kiểm chứng |
|---|---|:---:|---|
| Thiết kế chuẩn hóa & Ràng buộc | `PK`, `FK`, `CHECK` (vận tốc, mật độ, TrainTestRatio), `DEFAULT` trên 15+ bảng. | **100%** | Đã kiểm tra lược đồ & ERD trong SSMS. |
| Views & Stored Procedures & UDFs | 5 Views phân tích/tổng hợp, 10+ Stored Procedures tham số hóa & Scalar UDFs. | **95%** | Một số SP kiểm định/tái gom cụm cần dữ liệu đầy đủ ở mọi đợt bay. |
| Chỉ mục (Non-Clustered Index) | `IX_TrafficRecords_Time_Segment` (`KeyOrdinal` + `INCLUDE`) & `IX_TrafficObservation`. | **90%** | Đã tạo & kiểm tra cột Index; chưa đo benchmark `STATISTICS IO` trên bảng >1 triệu dòng. |
| Giao dịch ACID, Cô lập & Audit | `TRY...CATCH` / `COMMIT` / `ROLLBACK`; `READ COMMITTED` & `REPEATABLE READ`; `Deadlock`; `AUDIT_LOGS`. | **100%** | Đã chạy thực tế `COMMIT` `TrackID=9` & ghi nhận Tab 6 Audit Log. |

---

### 4. Tổng hợp các hạn chế hiện tại và hướng khắc phục (Báo cáo trung thực)

| STT | Hạn chế tồn tại thực tế | Ảnh hưởng hiện tại | Hướng khắc phục / Phát triển |
|:---:|---|---|---|
| 1 | Chưa có luồng ETL tự động ánh xạ tọa độ `(X, Y)` sang mã đoạn đường `RoadSegmentID` & chuẩn hóa dấu thập phân từ bảng staging ở Module 2. | Khi chạy riêng Module 2 trên máy khác có thiết lập vùng Windows dùng dấu phẩy (`,`), cần đổi Decimal symbol sang dấu chấm (`.`) mới nạp sạch vào `TrafficRecords`. | Viết script Python/T-SQL chuẩn hóa dấu thập phân độc lập thiết lập vùng và định nghĩa lưới tọa độ ánh xạ sang `RoadSegments`. |
| 2 | Phân quyền RBAC (FR1) mới dừng ở mức chọn vai trò mô phỏng (Role Selector) trên Dashboard. | Đủ minh họa cơ chế khóa/mở quyền theo 4 vai trò khi bảo vệ, nhưng chưa bảo mật xác thực thực tế ở môi trường sản xuất. | Bổ sung màn hình đăng nhập (Password Hash + Session/JWT) kết hợp phân quyền SQL Server Login/Role tương ứng. |
| 3 | Trên đợt bay mẫu ngắn 30 phút (CLI 1min), Prophet bật mặc định `daily_seasonality=True` gây ngoại suy lệch. | Khi chạy `main.py` ở khung 1min, ARIMA ổn định hơn Prophet (đã phân tích trung thực tại Mục 4.2, trang 31 báo cáo). | Tự động tắt `daily_seasonality` khi tổng thời lượng đợt bay < 24 giờ và mở rộng kiểm thử trên chuỗi dữ liệu nhiều ngày. |
| 4 | Quy mô kiểm thử dữ liệu còn ở mức mẫu đại diện (2.100 dòng) trên SQL Server Express cục bộ. | Chưa đánh giá được mức độ cải thiện hiệu năng (`STATISTICS IO` / `Execution Plan`) của Non-Clustered Index trên kho dữ liệu hàng triệu dòng. | Kiểm thử tải trên dữ liệu gốc 25 Hz kết hợp Table Partitioning theo đợt bay và Columnstore Index. |
| 5 | Báo cáo PDF tự động (Module 6) mới trình bày bảng số liệu & kết luận, chưa nhúng trực tiếp biểu đồ hình ảnh. | Người xem cần mở kèm Dashboard hoặc file PNG để xem đồ thị đối sánh. | Nhúng trực tiếp ảnh `forecast_comparison.png` và biểu đồ Greenshields vào trang 2 của tệp PDF xuất ra. |
