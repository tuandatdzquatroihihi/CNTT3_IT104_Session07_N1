# Trả lời bài N1

## Bảng đo trước và sau khi sửa (chế độ thiết bị 390 px)

| Đo | Trước khi sửa | Sau khi sửa |
|---|---|---|
| Bề rộng `main` | 960 px | 351 px |
| Bề rộng khung đặt lịch tính đến viền | 1012 px | 351 px |
| Mép phải khung đặt lịch (lề trái của nó cộng bề rộng tính đến viền) so với mép màn hình 390 px | 1012 px | 370.5 px |
| Có phải kéo ngang mới đọc hết trang | Có | Không |
| `font-size` của `h1` ở cỡ Trung bình / cỡ Lớn | 30 px / 30 px | 30 px / 37.5 px |

## Câu hỏi

**1. Vì sao khung đặt lịch rộng 100% mà vẫn tràn?**

Vì mặc định trong CSS, `box-sizing` là `content-box`. Khi đó `width: 100%` chỉ tính phần nội dung (`content`), còn `padding: 24px` mỗi bên (48 px) và `border: 2px` mỗi bên (4 px) sẽ được cộng thêm ra ngoài. Do đó tổng bề rộng khung đặt lịch tính đến viền là `100% + 52 px` (trước khi sửa là `960 + 48 + 4 = 1012 px`), bị tràn ra khỏi phần tử cha `main` và vượt khỏi màn hình 390 px. Khi thêm `* { box-sizing: border-box; }` ở đầu tệp CSS, `width: 100%` đã tính gộp cả `padding` và `border`, nên khung đặt lịch nằm gọn đúng bằng bề rộng của `main` (351 px).

**2. Vì sao đệm, viền giữ `px` vẫn ổn khi chữ lớn theo cài đặt?**

Vì đệm (`padding`) và viền (`border`) chỉ dùng để tạo khoảng hở và đường bao bố cục, không phải nội dung chữ cần phóng to để dễ đọc. Khi người dùng tăng cỡ chữ trình duyệt (từ 16 px lên 20 px), chữ khai báo bằng `rem` sẽ lớn lên theo cài đặt, còn viền và đệm giữ nguyên `px` giúp đường viền không bị dày thô và khoảng đệm không phình quá lớn làm hẹp không gian hiển thị ngang (đặc biệt trên màn hình điện thoại 390 px).
