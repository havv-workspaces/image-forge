# image-forge

Công cụ chuyển đổi ảnh miễn phí chạy trong trình duyệt. Ảnh không bao giờ rời khỏi thiết bị của bạn. Chúng tôi không lưu và không ghi log địa chỉ IP.

Repo này chỉ gom hai dự án dưới dạng Git submodule, theo đúng cấu trúc thư mục trong workspace của tác giả. Mã nguồn nằm trong các repo submodule:

| Đường dẫn | Repo | Nội dung |
|---|---|---|
| `rust/apps/image-forge` | [havv-workspaces/rust-image-forge](https://github.com/havv-workspaces/rust-image-forge) | Lõi Rust (giải mã, quản lý màu, đổi kích thước, mã hoá), binding WebAssembly và Worker Cloudflare đếm định dạng ẩn danh |
| `react/apps/image-forge` | [havv-workspaces/react-image-forge](https://github.com/havv-workspaces/react-image-forge) | Giao diện React chạy lõi WebAssembly trong nhóm Web Worker |

Con trỏ submodule ở đây được cập nhật bằng tay, nên có thể chậm hơn nhánh `dev` của từng repo.

[English](README.md)

## Clone

```sh
git clone --recurse-submodules https://github.com/havv-workspaces/image-forge.git
# nếu đã clone mà chưa có submodule:
git submodule update --init
```

Chế độ local của UI đọc bản build Rust ở `../../../rust/apps/image-forge`, khớp với cấu trúc này. Build phần Rust trước, rồi làm theo README của UI. Chi tiết, định dạng hỗ trợ và giới hạn: xem README của từng repo.

## Giấy phép

MIT
