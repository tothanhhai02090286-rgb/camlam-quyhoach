# Dự án Cam Lâm — App tra cứu quy hoạch đất

## 1. Tổng quan
- **Tên app:** app tra cứu quy hoạch đất Cam Lâm (Khánh Hòa), kiểu Guland.
- **Địa chỉ live:** https://tothanhhai02090286-rgb.github.io/camlam-quyhoach/
- **Repo GitHub:** `camlam-quyhoach` (branch main). File chạy chính là `index.html` ở thư mục GỐC repo.
- **Nguồn dữ liệu:** ArcGIS REST Portal `gis.khanhhoa.gov.vn` — service `QHSDDCamLam` (26.094 ô đất, CORS mở, browser query trực tiếp được).

## 2. Nền tảng & mốc đã chốt
- **Bản chuẩn hiện tại:** c2be6c3 (kiểu Guland raster cache — dùng ảnh render sẵn từ server, bấm ô mới truy vấn thông tin). **Đã lưu tag** `milestone-c2be6c3` trên GitHub làm mốc quay lại.
- **Tọa độ / lưới tile:** server dùng VN2000 (múi 3, Khánh Hòa), gốc tile (-5.122.600, 10.001.100), 12 cấp zoom. Lưới KHÔNG trùng Web Mercator XYZ — Leaflet phải dịch tọa độ khi xin tile. (Lưu ý: bản viết lại tile VN2000 đã thử nhưng KHÔNG tải được lớp quy hoạch trên máy user, đã bỏ quay lại đúng bản đã chốt.)

## 3. Tính năng đã có (trên nền c2be6c3)
- 📍 Bản đồ nền + lớp ô đất quy hoạch (tô màu theo `Info`/`Ma_Nhom`, bấm ô → hiện thông tin).
- 🗂️ Chú giải loại đất **thu gọn mặc định** (thanh nhỏ góc dưới trái, bấm mới mở, giới hạn chiều cao cuộn, kèm nút ⬇️ CSV).
- 🌗 **Thanh kéo độ mờ/đậm** (góc dưới phải, mặc định 70%) điều khiển độ trong suốt lớp quy hoạch — để nhìn thực tế lồng quy hoạch.
- 🧩 **Lớp "Thửa đất" (địa chính)** bật/tắt — vẽ ranh giới thửa đất thật (lớp `Base/DiaChinh` → `ThuaDat_region`, đường mảnh nét đứt) để so sánh ô quy hoạch với thực tế; tự tải theo vùng nhìn, dùng chung thanh kéo mờ.
- Dạng hiển thị: Guland/raster-cache (server render ảnh PNG sẵn, không tải toàn bộ geometry client-side).

## 4. Dữ liệu đã khảo sát
- **Chỉ có 1 bản quy hoạch cho Cam Lâm:** `QHSDDCamLam` (ô đất SDĐ + đất giao thông DGT + đường). KHÔNG có bản quy hoạch thứ 2 trên cổng.

- **Lớp bổ trợ có dữ liệu (dùng được):** Địa chính – Thửa đất (`Base/DiaChinh`, `ThuaDat_region`) phủ đủ Cam Lâm.
- **Không dùng được:** `KT3A_QuyHoachSDD` (ngoài vùng), `KhanhHoa_HienTrangSDD` (server lỗi), các `QH/QHC_*` (Nha Trang/Vân Phong/Cam Ranh — huyện khác).
- **Lĩnh vực đất:** phi nông nghiệp 15.997, nông nghiệp 9.785, chưa sử dụng 312. Field `Loai_Dat`/`Nhom_Dat` bị mojibake; `Info` có tiếng Việt đúng; `Ma_Nhom`/`Ma_Loai` là ASCII.

## 5. Đang làm: Bản vẽ quy hoạch chi tiết 1/500
### Mục tiêu
Chồng ảnh **đồ án 1/500** lên bản đồ cho chính xác (phương án 2 — georeference), vì user muốn xem quy hoạch 1/500.

### Thực trạng
- **7 đồ án 1/500 (tiểu khu)** công bố trên cổng huyện (mục *Quy hoạch đầu tư* — camlam.khanhhoa.gov.vn/vi/quy-hoach-dau-tu):
  1. Tiểu khu **G** – Khu Gia đình Quân đội (Trung tâm xã Cam Lâm)
  2. Một phần Tiểu khu **B** (đô thị phía Bắc)
  3. Một phần Tiểu khu **C** (Trung tâm)
  4. Một phần Tiểu khu **D** (phía Bắc)
  5. Một phần Tiểu khu **E** (phía Bắc)
  6. Một phần Tiểu khu **C** (Ven biển)
  7. Một phần Tiểu khu **D** (Trung tâm)
- Mỗi đồ án có **PDF thông báo** chính thức (`https://camlam.qlvb.khanhhoa.gov.vn/Systems/Temp/FileUploadTask/.../....pdf`). PDF thông báo chỉ là văn bản; **bản vẽ thật nằm trong folder Google Drive** được link bên trong PDF.

### Vướng mắc hiện tại (quan trọng)
- **Không thể tự trích được link Google Drive** từ 7 PDF: font trong PDF bị hỏng (mojibake — vd `google.com` → `soo sle. c om`), link Drive bị thay ký tự ngẫu nhiên → ID folder sai. Đã thử pypdf, pdfminer, PyMuPDF, poppler, link annotation (URI) — đều không lấy được URL sạch. (1 PDF còn dùng link `1drv.ms`/OneDrive.)
- Thử giải mã 1 link gần sạch (Tiểu khu C – Ven biển, ID `ltYTiHFqExSZMcOwX2OHAf4O`) → folder trả **404** → xác nhận ID vẫn sai do lỗi font.
- Các folder Drive có thể **yêu cầu quyền truy cập**.
- Model **không đọc được ảnh** → nếu georeference thủ công cần user **điền 4–6 điểm khống chế GCP**/sheet (tọa độ pixel ↔ tọa độ VN2000 đọc trên lưới).

### Phương án đã duyệt (georeference — 5 bước)
1. Lấy bản vẽ 1/500 từ Google Drive (cần user chia sẻ quyền / tải file).
2. Thu thập GCP: ưu tiên trích tự động (lớp chữ/tọa độ dạng vector), nếu không thì user điền 4–6 điểm/sheet.
3. Tính biến đổi projective/affine (pixel → VN2000 → WGS84), ≥4 điểm trải đều.
4. Kiểm chứng: tính RMSE, tự động đối chiếu với đường giao thông/địa chính thật để phát hiện lệch; chỉ bật sheet đạt sai số cho phép.
5. Tích hợp: thêm từng bản vẽ thành lớp bật/tắt theo tiểu khu, dùng chung thanh kéo mờ/đậm.

### Việc đang chờ
- **User cần gửi:** link Google Drive/OneDrive đầy đủ của 7 folder bản vẽ (copy từ PDF), HOẶC tải thẳng file bản vẽ 1/500, HOẶC chia sẻ quyền xem folder.
- Sau khi có file: trích lưới tọa độ nếu có thể, rồi nhờ user điền GCP 4–6 điểm/sheet để georeference chính xác.

## 6. Quy trình làm việc của user
- User **tự kiểm tra ảnh/kết quả trực quan** (model không đọc được ảnh).
- Mọi tính năng mới: theo **trình bày phương án → chờ user duyệt** rồi mới làm.
- Sau khi sửa/deploy: báo user mở lại trang bằng **Ctrl+F5 / hard refresh** (bỏ cache) để kiểm tra.
- Deploy: push `index.html` lên repo, GitHub Pages tự rebuild.
