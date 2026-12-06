# paimon-moe-wish-url

[English](README.md) · **Tiếng Việt**

Công cụ PowerShell lấy URL lịch sử cầu nguyện Genshin Impact mới nhất để nhập vào Paimon Moe.

## Cách dùng

1. Mở Lịch Sử Cầu Nguyện trong Genshin Impact trên Windows và chờ tải xong.
2. Mở [trang Nhập Lịch Sử Cầu Nguyện](https://paimon-moe.vercel.app/wish/import), sao chép lệnh được hiển thị.
3. Chạy lệnh trong Windows PowerShell trên cùng máy với game. Lệnh tải script trợ giúp đã ghim phiên bản, kiểm tra SHA-256 rồi chạy.
4. Dán URL cầu nguyện vừa lấy vào trang nhập. URL chứa khóa phiên riêng tư; không chia sẻ URL này.

Công cụ hỗ trợ máy chủ Global và China trên PowerShell 5.1 trở lên. Script đọc cache game bằng quyền người dùng hiện tại và xác minh URL với dịch vụ chính thức. Trang nhập có liên kết tới đúng mã nguồn để bạn xem trước.

## Nguồn và ghi công

Repo này là bản phân phối tùy chỉnh được frontend Paimon Moe sử dụng; đây không phải repo gốc.

- Tác giả script chính và người duy trì upstream: [jogerj](https://github.com/jogerj).
- Dự án upstream: [jogerj/genshin-wish-url](https://github.com/jogerj/genshin-wish-url).
- Phương pháp và script ban đầu: [Gist lấy URL lịch sử cầu nguyện của MadeBaruna](https://gist.github.com/MadeBaruna/1d75c1d37d19eca71591ec8a31178235).
- Nghiên cứu bổ sung về đường dẫn cache được ghi công trong changelog upstream: [PrimeCicada](https://github.com/PrimeCicada).
- Tích hợp với Paimon.moe: [MadeBaruna/paimon-moe](https://github.com/MadeBaruna/paimon-moe).

Giữ nguyên ghi công và giấy phép upstream khi phân phối lại hoặc sửa script.

## Liên kết và giấy phép

- [Paimon Moe](https://paimon-moe.vercel.app/)
- [Discord Paimon.moe](https://discord.com/channels/820601523125747712/820601523125747715/1012175730873991228)
- Dùng giấy phép MIT; xem [repo upstream](https://github.com/jogerj/genshin-wish-url) để biết giấy phép và lịch sử chính thức.

Dự án không liên kết hoặc được HoYoverse chứng thực. Genshin Impact và các nội dung trong game là nhãn hiệu và tài sản bản quyền của HoYoverse.
