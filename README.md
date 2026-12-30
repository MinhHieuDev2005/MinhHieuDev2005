<p align="center">
  <a href="https://minhhieudev2005.vercel.app/"><img src="./assets/ho-guom.svg" width="100%" alt="Nguyễn Minh Hiểu · Java Backend Developer · Hà Nội, Việt Nam · Xem portfolio"></a>
</p>

Mình làm backend bằng Java tại **Viettel Telecom**, Hà Nội. Trước đây, mình phát triển tính năng mua vật phẩm trong game tại **Gear Games** và viết công cụ thu thập audit log bằng Go tại **V2 Secure**.

🏆 **Giải Nhất PROCON Quốc gia 2025** · Giải Nhất ICPC cấp trường 2026 tại Đại học Công nghiệp Hà Nội.

<p align="center">
  <a href="https://minhhieudev2005.vercel.app/#stack"><img src="./assets/stack.svg" width="100%" alt="Java · Spring Boot · MySQL · Redis · Docker · Kubernetes · Git · PostgreSQL"></a>
</p>

## Dự án nổi bật

<p align="center">
  <a href="https://github.com/MinhHieuDev2005/TTCSN-2025/tree/develop"><img src="./assets/creatshop.svg" width="406" alt="CreaTShop · Tìm giày theo ngữ nghĩa · Spring Boot · MySQL · Redis"></a>
  <a href="https://github.com/MinhHieuDev2005/go-log-monitor"><img src="./assets/log-monitor.svg" width="406" alt="Go Log Monitor · Thu thập và cảnh báo log · Go · NATS JetStream · MySQL"></a>
  <a href="https://github.com/HaUI-DangSuyNghi/Smart-Service-Desk"><img src="./assets/service-desk.svg" width="406" alt="Smart Service Desk · Hỗ trợ kỹ thuật phòng máy · Java · PostgreSQL · Keycloak"></a>
  <a href="https://github.com/MinhHieuDev2005/HIT-FireFlies"><img src="./assets/hit-network.svg" width="406" alt="HIT Network · Mạng xã hội của CLB HIT · Spring Boot · JWT · MySQL"></a>
</p>

## Chuyện phía sau mã nguồn

<details>
<summary><strong>CreaTShop</strong> · Hai người cùng đặt đôi giày cuối cùng, ai mua được?</summary>

Trong đồ án tốt nghiệp này, mình theo dõi tồn kho theo từng màu và cỡ giày. Giả sử chỉ còn một đôi màu đen cỡ 41. Mình đặt điều kiện `quantity >= 1` ngay trong câu lệnh trừ kho khi khách mua một đôi. Khi giao dịch đầu tiên thành công, số lượng về 0 và yêu cầu thứ hai không thể trừ tiếp.

[Xem hàm `reserveStock`](https://github.com/MinhHieuDev2005/TTCSN-2025/blob/77b3274e8f9bf0151ea90931169668ba392d6086/CreaTShop-server/creatshop/src/main/java/com/example/creatshop/repository/ProductVariantRepository.java#L21-L25) · [Sơ đồ kiến trúc](https://github.com/MinhHieuDev2005/TTCSN-2025/blob/develop/docs/anh/kien-truc-tong-the.gif)

</details>

<details>
<summary><strong>Go Log Monitor</strong> · Nếu MySQL tạm ngừng hoạt động thì log đi đâu?</summary>

Mình dùng NATS JetStream để lưu bản tin. Bộ xử lý chỉ xác nhận với JetStream sau khi ghi log vào MySQL và phát sự kiện `logs.persisted` thành công. Nếu cả ba lần ghi đều thất bại, bộ xử lý yêu cầu JetStream gửi lại bản tin sau 30 giây.

[Xem cách bộ xử lý thử lại và xác nhận bản tin](https://github.com/MinhHieuDev2005/go-log-monitor/blob/3fb9e0e3fbe6d2a2ea8abd63dcb97488f8e0ab68/internal/processor/worker_pool.go#L154-L208)

</details>

<details>
<summary><strong>Smart Service Desk</strong> · Kỹ thuật viên báo đã sửa xong nhưng máy vẫn hỏng thì sao?</summary>

Mình phụ trách backend và dẫn dắt nhóm ba người. Khi kiểm thử trên Azure, nhóm mình lần lượt đóng vai sinh viên, điều phối viên và kỹ thuật viên. Ở bước xác nhận, sinh viên đã báo hỏng có thể yêu cầu sửa lại để điều phối viên tiếp nhận lần nữa.

[Xem cách hệ thống kiểm tra người xác nhận](https://github.com/HaUI-DangSuyNghi/Smart-Service-Desk/blob/56a75a2ef56e35ab5d4f12225c9e65cf95274fe2/backend/src/main/java/vn/haui/dx/apps/servicedesk/TicketConfirmation.java#L45-L68) · [Bản phát hành](https://github.com/HaUI-DangSuyNghi/Smart-Service-Desk/releases)

</details>

<details>
<summary><strong>HIT Network</strong> · Excel lưu ngày sinh dưới dạng chữ thì sao?</summary>

Khi nhập danh sách thành viên, mình kiểm tra xem ô ngày sinh có phải là ô ngày tháng của Excel hay không. Nếu là văn bản, hệ thống thử đọc theo `d/M/yyyy`, `dd/MM/yyyy` và `yyyy-MM-dd`. Nếu cả ba cách đều thất bại, thông báo lỗi chỉ rõ dòng cần sửa.

[Xem cách đọc ngày sinh từ Excel](https://github.com/MinhHieuDev2005/HIT-FireFlies/blob/80c7daaeaa8cc1b6ba69ea0b39805445b28a0338/hit-networking-base/src/main/java/com/example/hit_networking_base/service/impl/ExcelUploadServiceImpl.java#L103-L144)

</details>

<p align="center">
  <a href="https://minhhieudev2005.vercel.app/"><img src="./assets/night-run.svg" width="100%" alt="Mèo chạy qua thành phố và nhặt sao · Xem portfolio của Minh Hiểu"></a>
</p>

<p align="center">
  <a href="https://minhhieudev2005.vercel.app/"><strong>Portfolio ↗</strong></a> &nbsp; · &nbsp;
  <a href="https://minhhieudev2005.vercel.app/#experience">Kinh nghiệm</a> &nbsp; · &nbsp;
  <a href="https://minhhieudev2005.vercel.app/#stack">Công nghệ</a> &nbsp; · &nbsp;
  <a href="https://minhhieudev2005.vercel.app/#contact">Liên hệ</a>
</p>
