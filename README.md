## Dịch vụ Proxy Chất Lượng Cao

**MPROXY.VN** - Nhà cung cấp proxy hàng đầu Việt Nam với:

- **Proxy 4G/5G/LTE** tốc độ cao, ổn định
- **Proxy Datacenter** đa dạng vị trí
- Hỗ trợ kỹ thuật 24/7
- **Đặc biệt**: Dùng thử miễn phí 3 ngày

Truy cập ngay: [https://mproxy.vn/register?ref=github](https://mproxy.vn)

# MPROXY.VN HTTP Proxy Chain

Dự án tạo chuỗi proxy HTTP sử dụng Node.js, cho phép chuyển tiếp yêu cầu qua nhiều proxy server.

## Yêu cầu

- Node.js 12.0.0 trở lên
- npm (đi kèm với Node.js)

## Cài đặt

1. Clone repository:
```bash
git clone https://github.com/mproxy-vn/mproxy-fw-node.git
cd mproxy-fw-node
```

2. Cài đặt các dependencies:
```bash
npm install
```

## Cấu hình

1. Chỉnh sửa file `proxy.txt` để thêm các proxy server của bạn:
```
# Định dạng: proxy_ip:proxy_port:proxy_user:proxy_pass
proxy1.example.com:8080:username:password
proxy2.example.com:3128::
192.168.1.100:8080:admin:123456
```

## Sử dụng

1. Khởi động proxy server:
```bash
npm start
```

2. Các proxy server sẽ được khởi động lần lượt từ port 12000 trở đi, mỗi proxy sẽ chuyển tiếp đến proxy tiếp theo trong danh sách.

## Cách sử dụng trong ứng dụng

Sau khi khởi động, bạn có thể sử dụng proxy trong ứng dụng của mình bằng cách trỏ đến `http://localhost:12xxx` (với xxx bắt đầu từ 000).

Ví dụ sử dụng với `curl`:
```bash
curl -x http://localhost:12000 http://example.com
```

## Gỡ lỗi

- Kiểm tra console để xem các thông báo lỗi nếu có
- Đảm bảo rằng các proxy server được liệt kê trong `proxy.txt` đang hoạt động
- Kiểm tra xem các port từ 12000 trở đi có đang được sử dụng hay không

## Bảo mật

- Không chia sẻ file `proxy.txt` chứa thông tin xác thực proxy
- Đảm bảo rằng proxy server của bạn chỉ được truy cập từ các nguồn đáng tin cậy


## Giấy phép

MIT
