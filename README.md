# ReTech · Nhóm 03

**Sử dụng ChatGPT hỗ trợ xây dựng website mua bán và định giá thiết bị điện tử.**

Đồ án UTH với mã nguồn ứng dụng, dữ liệu có nguồn, báo cáo và minh chứng dùng AI Agent trong phân tích, thiết kế, hiện thực và kiểm thử.

## Chạy trong VS Code

Cài **Node.js từ 22.13**, tải hoặc clone kho này, sau đó mở thư mục bằng VS Code. Trong **Terminal → New Terminal**, chạy lần lượt:

```sh
cd source
npm ci
npm run setup:local
npm run dev
```

Mở địa chỉ được terminal hiển thị. Trên Windows, nếu PowerShell chặn `npm.ps1`, thay `npm` bằng `npm.cmd`; cũng có thể mở `source/Start_ReTech.cmd`.

Lệnh setup xây ứng dụng, áp dụng migration cho D1 local và tạo mã quản trị riêng trong `source/.dev.vars`. Đăng ký tài khoản trên website, vào **Tài khoản → Thiết lập quản trị** và nhập `ADMIN_BOOTSTRAP_TOKEN` từ tệp đó. Chi tiết ở [hướng dẫn mã nguồn](source/README.md) và [hướng dẫn sử dụng](docs/Huong_dan_su_dung.pdf).

## Nội dung kho

| Thư mục / tệp | Nội dung |
|---|---|
| [source/](source/) | React, TypeScript, Vinext, Cloudflare Worker, D1, R2; mã nguồn và migration |
| [docs/](docs/) | Báo cáo DOCX/PDF, hướng dẫn, API và kịch bản demo |
| [data/](data/) | Danh mục 1.000 model/SKU, dữ liệu giá, nguồn và snapshot tái lập |
| [evidence/](evidence/) | Nhật ký AI, kết quả kiểm thử và kiểm tra dữ liệu |
| [README_NOP_BAI.md](README_NOP_BAI.md) | Chỉ dẫn bộ sản phẩm nộp và phạm vi bàn giao |
| [CHECKSUMS.sha256](CHECKSUMS.sha256) | Mã kiểm tra các tệp trong bộ bàn giao gốc |

## Chức năng

- Tra cứu, lọc, so sánh thiết bị và lưu yêu thích.
- Đăng ký, đăng nhập; đăng tin bán có ảnh và duyệt tin bằng tài khoản quản trị.
- Gửi yêu cầu mua, giữ chỗ, xác nhận, hủy và đánh dấu đã bán.
- Định giá có giải thích dựa trên nguồn giá phù hợp; thông báo rõ khi thiếu dữ liệu.
- Trợ lý tra cứu và tích hợp hội thoại OpenAI gọi công cụ khi có cấu hình máy chủ.

## Bảo mật API và phân quyền

Đã rà toàn bộ route `/api` hiện có, gồm luồng thông báo đơn mua của bản fork. API danh mục, tin bán đang mở, định giá và trợ lý được dùng công khai theo chức năng. Dữ liệu yêu thích, lịch sử định giá, tin riêng và đơn mua được giới hạn theo phiên đăng nhập ở máy chủ; quyền sửa tin, xử lý đơn và quản trị được kiểm tra theo chủ sở hữu, bên giao dịch hoặc vai trò quản trị. ID hay vai trò do trình duyệt gửi lên không quyết định quyền truy cập.

Ảnh chưa công khai chỉ chủ ảnh, bên mua có đơn liên quan hoặc quản trị viên được xem; ảnh của tin đang mở bán được xem công khai. Ảnh không tồn tại hoặc đã gắn vào tin khác không thể dùng để tạo tin mới. Phản hồi ảnh không được lưu vào cache để thay đổi trạng thái tin không làm lộ ảnh cũ. API sửa đơn kiểm tra quyền trước khi trả thông tin trạng thái.

Các ca kiểm thử phân quyền gồm truy cập ẩn danh, đổi ID giữa tài khoản, vượt quyền quản trị và quyền xem ảnh theo trạng thái. Xem [mã nguồn và cách chạy kiểm thử](source/README.md) cùng [tài liệu API](docs/Tai_lieu_API.md). Đây là kiểm thử phân quyền, chưa thay thế đánh giá bảo mật toàn diện hoặc xử lý cảnh báo dependency.

## Dữ liệu và AI

Danh mục gồm **1.000 model/SKU có nguồn từ 2015–2026**: 410 điện thoại, 200 laptop, 100 tablet/iPad, 130 desktop/PC, 40 router/mesh và 120 TV. Đây là hồ sơ danh mục; các năm được giải thích tại `year_basis`.

Có **150 quan sát giá niêm yết thực của CellphoneS**; 76 quan sát ghép được với 60 model. Các thiết bị thiếu nguồn giá phù hợp giữ trạng thái chưa có giá. Quy tắc định giá thử nghiệm được công khai; chưa có dữ liệu giao dịch độc lập để công bố độ chính xác dự báo. Xem [nguồn dữ liệu](source/DATA_SOURCES.md) và [tài liệu dữ liệu](data/README_DATA.md).

Để bật hội thoại AI, cấu hình `OPENAI_API_KEY` và `OPENAI_MODEL` ở máy chủ hoặc `source/.dev.vars`, theo [mẫu cấu hình](source/config/runtime.env.example), rồi khởi động lại. Chế độ tra cứu và định giá theo dữ liệu hoạt động khi chưa có khóa. Tích hợp OpenAI chưa được kiểm thử trực tiếp bằng khóa trả phí trong bộ nộp.

## Kiểm tra

Chạy từ `source/`:

```sh
npm run typecheck
npm run build
npm test
```

Minh chứng trong bộ bàn giao gốc ghi nhận **35/35 ca chấp nhận** và **1.003 kiểm tra dữ liệu** đã đạt. [Lần kiểm thử bổ sung ngày 08/12/2026](docs/Kiem_thu_bo_sung_Phu.md) ghi nhận 39/39 ca trên mã nguồn thời điểm đó. Sau khi tích hợp với bản fork và thêm chức năng gỡ tin, [kết quả ngày 12/12/2026](evidence/acceptance-results-2026-12-12.json) đạt **51/51 ca**. Bộ kiểm thử dùng D1/R2 biệt lập; dữ liệu QA không được nạp làm tin bán thực tế.

## Phạm vi triển khai

Các lệnh trên chạy ứng dụng cục bộ. Đưa mã nguồn lên GitHub không tự triển khai website. Dự án dùng Worker, D1 và R2 nên cần môi trường máy chủ phù hợp; GitHub Pages không chạy đầy đủ phần máy chủ này. Ứng dụng hỗ trợ liên hệ và giữ chỗ; kiểm tra máy, thanh toán và giao nhận do hai bên thỏa thuận.

Không commit `.dev.vars`, `.env`, khóa API, trạng thái đăng nhập hay cơ sở dữ liệu cá nhân. Bản quyền mã nguồn và thông báo thư viện tại [source/LICENSE](source/LICENSE) và các tệp tương ứng.
