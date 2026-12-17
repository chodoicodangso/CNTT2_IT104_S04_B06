# Nhật ký giữ - sửa - loại bỏ: trang đặt móc khóa Len Sợi Nhỏ

Họ tên: Trịnh Nguyễn Vương Lâm
Lớp: CNTT2

Mỗi dòng là một đoạn mã bạn đã soát. Ít nhất 6 dòng, trong đó ít nhất 2 dòng "Giữ".
Cột bằng chứng ghi điều công cụ báo hoặc điều bạn thấy khi thử: tên mục của script, thông báo của trình kiểm, ô mà trình duyệt dừng lại khi bấm gửi, vai trò và số vùng trong ngăn Accessibility.

| Đoạn mã (dòng) | Quyết định | Lý do | Bằng chứng |
|---|---|---|---|
| `<form action="/dat-moc-khoa" method="post">` | Giữ | Đơn hàng có họ tên, số điện thoại: dữ liệu cá nhân không nằm trên địa chỉ và lịch sử | Đổi tạm sang `get`, mở tệp trực tiếp, gửi thử: địa chỉ hiện `ho_ten=...`; trả lại `post` thì địa chỉ không có dữ liệu |
| `<div class="menu">` | Sửa | `div` không tạo vùng điều hướng, đổi thành `<nav>` | Script báo lỗi `Không dùng div có tên vùng thay cho thẻ ngữ nghĩa`; Accessibility chỉ có 4 vùng. Đổi sang `<nav>` đủ 5 vùng |
| `<input id="thu-dien-tu">` | Sửa | `for="email"` không khớp `id="thu-dien-tu"`, đổi `id` thành `email` | W3C báo `Error`; bấm nhãn "Email" không vào ô; Accessibility hiện `ten@example.com`. Sửa xong W3C 0 lỗi, Accessibility hiện `Email` |
| `pattern="0[0-9]{10}"` | Sửa | Bắt 11 số trong khi số ĐT Việt Nam có 10 số, sửa thành `0[0-9]{9}` | Nhập `0912345678` bấm gửi bị dừng ở `#so-dien-thoai`. Đổi `0[0-9]{9}`: `091234567` vẫn chặn, `0912345678` gửi tới `/dat-moc-khoa` |
| `<header>`, `<main>`, `<aside>`, `<footer>` | Giữ | Đúng 1 `<main>`, `<aside>` đặt ngoài `<main>` | Script đạt `Đúng một main`; Accessibility hiện `banner`, `main`, `complementary`, `contentinfo` |
| Bảng mẫu và radio `cach_nhan` | Giữ | Bảng có `<thead>`, `<th>`; 2 radio chung `name` và có `required` | Script đạt mục bảng và nhãn; bấm nhãn chọn đúng nút; W3C 0 lỗi |

## Công cụ nào thấy vấn đề nào

| Vấn đề (dòng) | Script | Trình kiểm W3C | Gửi thử biểu mẫu | Ngăn Accessibility |
|---|---|---|---|---|
| `<div class="menu">` thay cho `<nav>` | Thấy | Không thấy | Không thấy | Thấy (thiếu `navigation`) |
| `for="email"` khác `id="thu-dien-tu"` | Thấy | Thấy | Thấy | Thấy (sai tên ô) |
| `pattern="0[0-9]{10}"` đòi 11 số | Không thấy | Không thấy | Thấy | Không thấy |

## Việc dùng AI (bỏ trống nếu không dùng)

- Tôi đã hỏi: Giải thích lỗi W3C ở thẻ label, lỗi thiếu vùng của `div.menu`, và cách sửa `pattern` số ĐT 10 số.
- Đề xuất tôi giữ, và cách tôi kiểm chứng: Đổi `div.menu` sang `<nav>` (Accessibility lên 5 vùng); đổi `id` ô email thành `email` (W3C 0 lỗi, bấm nhãn vào ô); đổi `pattern` thành `0[0-9]{9}` (gửi `0912345678` thành công).
- Đề xuất tôi loại, và vì sao: Không thêm `role="navigation"` (chưa học ARIA, script cấm); không xóa `pattern` (khách nhập sai số vẫn gửi được).
