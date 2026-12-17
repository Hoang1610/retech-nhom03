# Kiểm thử bổ sung của Lê Phong Phú

Ngày thực hiện: 08/12/2026. Phần việc được thực hiện với sự hỗ trợ của ChatGPT theo yêu cầu của Lê Phong Phú; nhóm cần rà soát trước khi đưa vào bản nộp cuối.

## Phạm vi và kết quả

Kiểm tra mã nguồn ở nhánh `main` tại commit `6dec5a531dbfa391056d041a47e28fe7413b57b1` trước khi bổ sung ca thử. Dùng Node.js 24.22.3 và npm 11.19.1 trong môi trường Linux.

| Bước | Kết quả |
|---|---|
| `npm ci` từ thư mục `source/` | Cài đặt thành công 683 gói |
| `npm run typecheck` | Thành công, mã thoát 0 |
| `npm run build` | Thành công, mã thoát 0 |
| `npm run setup:local -- --skip-build` | Áp dụng thành công hai migration D1 local và tạo mã quản trị riêng; không công bố mã này |
| `npm test` sau khi sửa lỗi và bổ sung ca thử | 39/39 ca đạt, 0 ca thất bại; xem [kết quả máy chạy](../evidence/acceptance-results-2026-12-08.json) |

## Ca thử mới: hủy giữ chỗ và đặt lại

Tệp [source/tests/acceptance.mjs](../source/tests/acceptance.mjs) được bổ sung kiểm tra một luồng chưa có trong 35 ca gốc:

1. Hai người mua cùng gửi yêu cầu; một người giữ được tin, người còn lại nhận lỗi 409.
2. Người không liên quan không thể hủy yêu cầu đang giữ chỗ (403).
3. Người bán hủy yêu cầu hợp lệ (200); tin xuất hiện lại trong danh sách đang bán.
4. Người mua còn lại gửi yêu cầu mới thành công (201); tin lại được giữ chỗ.
5. Luồng xác nhận và hoàn tất giao dịch vẫn chạy sau yêu cầu mới.

Ca thử chạy trên production Worker đã build với Miniflare, D1 và R2 biệt lập; không tạo tài khoản, tin đăng hay đơn hàng trên website thật. Kết quả gốc 35/35 của ngày 02/11/2026 được giữ nguyên để có thể phân biệt hai lần kiểm tra.

## Sửa lỗi kiểm tra ảnh tin đăng

Khi người dùng tạo tin đăng kèm `imageKey`, API trước đây chỉ so khớp tiền tố ID tài khoản. Một khóa cùng tiền tố nhưng chưa có đối tượng trong R2 vẫn được chấp nhận, khiến tin đăng trỏ tới ảnh không mở được. Ca thử mới đã tái hiện lỗi (API trả 201 thay vì 400). API hiện kiểm tra đối tượng R2 có tồn tại trước khi lưu tin; khóa ảnh không tồn tại bị từ chối, còn ảnh đã tải lên vẫn được dùng để tạo tin.

Kiểm tra tải ảnh trước đây cũng chỉ so vài byte đầu của PNG/WebP/JPG. Một tệp cực ngắn giả dạng PNG đã được tải lên thành công trong ca thử tái hiện. Kiểm tra mới yêu cầu chữ ký PNG đầy đủ và chunk IHDR đầu tiên, chunk WebP hợp lệ và độ dài tối thiểu cho JPG. Đây là kiểm tra cấu trúc ban đầu, **chưa phải xác minh toàn bộ nội dung ảnh có thể giải mã**. Các ca thử mới trong [bộ kiểm thử](../source/tests/acceptance.mjs) kiểm tra ảnh bị cắt cụt, ảnh WebP hợp lệ và việc tham chiếu ảnh R2 có thật.

## Phạm vi chưa xác minh

- Chưa xác minh thao tác giao diện bằng trình duyệt trong lần kiểm tra này. Môi trường kiểm thử không kết nối được tới cổng của máy chủ local, dù quá trình `npm run dev` đã báo địa chỉ; các ca API ở trên chạy qua Miniflare và đạt.
- Chưa gọi dịch vụ OpenAI bằng khóa API hoặc kiểm tra bản online riêng tư.
- Chưa thực hiện giao dịch mua bán, thanh toán hay giao nhận thật.

Trước khi nộp, thành viên nhóm nên mở ứng dụng trên máy cá nhân và chạy lại kịch bản trong [Kich_ban_demo.md](Kich_ban_demo.md), nhất là thao tác đăng tin, duyệt, giữ chỗ và hủy. Ghi riêng ảnh hoặc lỗi quan sát được; không coi kết quả API là bằng chứng đã kiểm tra giao diện.

## Tích hợp trên bản fork ngày 12/12/2026

Nhánh `main` của `Hoang1610/retech-nhom03` tại commit `679999a3612d10fb0761e75a48ed0022ac416a63` đã có kiểm tra ảnh tồn tại trong R2 và các ca kiểm thử phân quyền. Khi ghép phần việc này, giữ nguyên mã xác thực quyền của bản fork, thêm ca hủy giữ chỗ và kiểm tra ảnh WebP, ảnh cắt cụt; ca WebP dùng phiên chủ ảnh theo chính sách quyền mới. Bổ sung chức năng để chủ tin gỡ tin đang chờ duyệt hoặc đang bán; tin đã gỡ không thể được mua hoặc duyệt lại. Tin đang giữ chỗ không được gỡ cho đến khi xử lý yêu cầu mua. Các ca kiểm thử xác minh quyền chủ tin, trạng thái và kết quả trên chợ.

`npm run typecheck`, `npm run build` và `npm test` đều thành công, **51/51 ca đạt**; xem [minh chứng tích hợp](../evidence/acceptance-results-2026-12-12.json). `npm run lint` hiện không đạt do các lỗi `no-explicit-any` có sẵn ở mã nguồn; chưa dùng kết quả lint làm bằng chứng đạt. Các con số 39/39 ở phần trên chỉ thuộc lần chạy cũ trên mã nguồn upstream, không phải bản fork hiện tại.
