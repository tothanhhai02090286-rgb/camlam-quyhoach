# 🗺️ Bản đồ Quy hoạch Đất Cam Lâm

App web tra cứu **quy hoạch sử dụng đất huyện Cam Lâm, tỉnh Khánh Hòa** — chạy hoàn toàn trong trình duyệt, giống kiểu Guland: mở bản đồ, bấm vào ô đất là hiện thông tin.

## Tính năng
- Bản đồ nền đường (OpenStreetMap) hoặc vệ tinh (Esri)
- Lớp quy hoạch sử dụng đất (26.094 ô đất) tải theo vùng nhìn, tự tải lại khi kéo/thu phóng
- Lớp đất giao thông (DGT) và lớp đường quy hoạch
- Bấm ô đất → popup: loại đất, nhóm đất, mã loại, diện tích (m²/ha)
- Chú giải màu theo loại đất; nút định vị "📍 Vị trí của tôi"; nút về toàn huyện

## Nguồn dữ liệu
- **Cổng GIS tỉnh Khánh Hòa** (chính thức): `https://gis.khanhhoa.gov.vn/arcgis/rest/services/Portal/QHSDDCamLam/MapServer`
  - Layer 2: `CamLam_QHSDD_region` — quy hoạch sử dụng đất (GeoJSON, WGS84)
  - Layer 1: `CamLam_DGT_region` — đất giao thông
  - Layer 0: `CamLam_TimDuong_polyline` — đường quy hoạch
- Server cho phép CORS nên app gọi trực tiếp từ trình duyệt, mỗi lần tối đa 1.000 đối tượng (tự phân trang).
- Ghi chú: trường `Info` là tên loại đất tiếng Việt hiển thị đúng; trường `Loai_Dat`/`Nhom_Dat` trên server đang lỗi mã hóa nên app dùng `Info` + `Ma_Nhom`.

## Chạy
Mở `index.html` qua web server (vd: `python3 -m http.server 8791`) hoặc xem bản deployed trên GitHub Pages.

## Lưu ý
- Dữ liệu quy hoạch mang tính tham khảo, không thay thế văn bản pháp lý của cơ quan nhà nước.
- App không lưu dữ liệu cá nhân; định vị chỉ chạy khi bấm nút.
