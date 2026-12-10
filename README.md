# ev-buildings

Khối nhà (PMTiles) cho ứng dụng tìm trạm sạc và tủ đổi pin xe điện ở Việt Nam, tách khỏi repo bản đồ nền vì
dung lượng. Repo này chỉ chứa dữ liệu, được tạo bằng `pnpm map:buildings` và đưa lên bằng
`pnpm buildings:publish`; lịch sử bị ghi đè mỗi lần đăng.

- `buildings/manifest.json`: file nào phủ vùng nào.
- `buildings/buildings-N.pmtiles`: khối nhà ở nơi OpenStreetMap chưa có, zoom 15 (lớp `buildings`).

Dữ liệu: [Overture Maps Foundation](https://overturemaps.org) Buildings, bản 2026-11-18.0,
giấy phép [ODbL](https://opendatacommons.org/licenses/odbl/) (Microsoft ML Buildings, Google Open Buildings).
