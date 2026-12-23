# App Policies — KhacDanh

Trang chính sách công khai cho các ứng dụng của KhacDanh. Liên hệ: [support@gehihi.dev](mailto:support@gehihi.dev).

Website: https://longkunz.github.io/app-policies/

## Các ứng dụng

| Ứng dụng | Privacy policy | Terms of Service |
| --- | --- | --- |
| Tết Countdown | https://longkunz.github.io/app-policies/tet-countdown/privacy/ | https://longkunz.github.io/app-policies/tet-countdown/terms/ |

## Cấu trúc và route

```text
index.html                         # Danh sách ứng dụng
assets/site.css                    # Giao diện trang danh sách
tet-countdown/
  index.html                       # Trang thông tin ứng dụng
  privacy/
    index.html                     # /tet-countdown/privacy/
  terms/
    index.html                     # /tet-countdown/terms/
```

Mỗi app dùng một slug riêng, chữ thường và dấu gạch ngang. Chính sách privacy luôn ở `/<app-slug>/privacy/`, bên dưới đường dẫn website. Khi bổ sung loại tài liệu khác, dùng thư mục riêng như `/<app-slug>/terms/` hoặc `/<app-slug>/support/` và tạo nội dung phù hợp trước khi liên kết.

## Thêm ứng dụng

1. Tạo `<app-slug>/index.html` và `<app-slug>/privacy/index.html`.
2. Viết chính sách đúng với dữ liệu, quyền và SDK thực tế của app đó; cập nhật tên app, nhà phát triển, liên hệ và ngày hiệu lực. Không chỉ sao chép nguyên chính sách của app khác.
3. Thêm link vào `index.html` ở gốc và bảng ứng dụng trong README này.
4. Dùng link tương đối cho tài nguyên/điều hướng để giữ đúng tiền tố `/app-policies/`. Chính sách Tết Countdown hiện là HTML độc lập với CSS nội tuyến.
5. Commit/push lên `main`, chờ GitHub Pages deploy và kiểm tra URL công khai trước khi đưa vào ứng dụng hoặc cửa hàng.

Giữ ổn định các route đã khai báo với cửa hàng. Khi cần đổi route, giữ trang chuyển tiếp ở địa chỉ cũ.

## Xuất bản

GitHub Pages phục vụ HTML tĩnh từ nhánh `main`, thư mục gốc `/`. File `.nojekyll` giữ nguyên cấu trúc thư mục. Không cần JavaScript, build frontend, analytics hoặc dịch vụ bên ngoài.

Repo này chỉ chứa trang chính sách, nội dung hỗ trợ và tài nguyên web công khai. Không đưa mã nguồn ứng dụng, khóa ký hoặc thông tin nội bộ vào đây.
