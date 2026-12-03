<!-- ==================== TRANG 1: THÔNG TIN CÁ NHÂN ==================== -->
<div align="center">
  <h3>TRƯỜNG ĐẠI HỌC KỸ THUẬT CÔNG NGHIỆP</h3>
  <h4>KHOA ĐIỆN TỬ - BỘ MÔN CÔNG NGHỆ THÔNG TIN</h4>
  <br>
  <br>
  <h1>BÁO CÁO BÀI TẬP LỚN</h1>
  <h2>HỌC PHẦN: PHÁT TRIỂN ỨNG DỤNG TRÊN NỀN WEB</h2>
</div>

<br>

### SINH VIÊN THỰC HIỆN

| Hạng mục | Nội dung chi tiết |
| :--- | :--- |
| **Họ và tên sinh viên** | Hoàng Nhất Long |
| **Mã sinh viên** | K235480106046 |
| **Lớp** | K59KTP.K01 |
| **Tên học phần** | Phát triển ứng dụng trên nền web |
| **Tên thư mục gốc** | Hoang_Nhat_Long_BTweb |
| **Kho lưu trữ GitHub (Public)** | https://github.com/LongHN555/Hoang_Nhat_Long_BTweb |
| **Tên miền Website 1 (Thực tế)** | https://longweb1.longhn055.id.vn/`|
| **Tên miền Website 2 (Thực tế)** | https://longweb2.longhn055.id.vn/`|

<div style="page-break-after: always;"></div>

# BÀI TẬP 1: XÂY DỰNG HẠ TẦNG MÁY CHỦ VÀ TRIỂN KHAI ĐA TÊN MIỀN (MULTI-DOMAIN HOSTING)

## 1. Thiết lập môi trường hệ điều hành Linux OS
* **Nền tảng ảo hóa sử dụng:** Windows Subsystem for Linux 2 (WSL2) trên hệ điều hành Windows.
* **Hệ điều hành:** Ubuntu 24.04 LTS
* **Kiểm tra thông tin hệ điều hành:**
  ![alt text](images/image.png)

---

## 2. Cài đặt công cụ điều phối container (Docker & Docker Compose)

* **Cài đặt Docker Desktop:**
  ![alt text](images/image-2.png)

  Phiên bản 29.8.0
  ![alt text](images/image-1.png)
---

## 3. Triển khai hệ thống dịch vụ Microservices 
Hệ thống được đóng gói và khởi chạy đồng thời gồm **05 dịch vụ (container)** :
* **`nginx`:** Đóng vai trò là Web Server phục vụ tệp tĩnh (HTML/CSS/JS) cho 2 website và Reverse Proxy phân luồng truy cập theo tên miền (Virtual Host) cũng như chuyển tiếp yêu cầu API sang Node-RED.
* **`nodered`:** Là nền tảng lập trình hướng luồng (Flow-based) hoạt động ở cổng nội bộ 1880, đảm nhiệm xử lý logic nghiệp vụ và cung cấp RESTful API.
* **`mariadb`:** Là hệ quản trị cơ sở dữ liệu quan hệ (RDBMS) lưu trữ dữ liệu bền vững thông qua cơ chế Docker Volume.
* **`phpmyadmin`:** Ứng dụng web hỗ trợ quản trị, truy vấn và kiểm tra cấu trúc bảng dữ liệu của mariadb trực quan trên trình duyệt.
* **`cloudflared`:** Thành phần kết nối Cloudflare Tunnel, thiết lập kênh truyền mã hóa chiều đi (outbound) từ máy chủ nội bộ lên Cloudflare Edge mà không cần IP tĩnh hay cấu hình Port Forwarding trên router.

### Chuẩn bị tên miền thực tế
Tạo tunnel

![alt text](images/image-4.png)

![alt text](images/image-3.png)

Copy lấy token và thay vào trong file docker-compose.yml

### Mã nguồn tệp cấu hình `docker-compose.yml` định nghĩa thông số
```yaml
services:
  nginx:
    image: nginx:latest
    container_name: btl_nginx
    restart: unless-stopped
    volumes:
      - ./nginx/nginx.conf:/etc/nginx/nginx.conf:ro
      - ./web1:/usr/share/nginx/html/web1:ro
      - ./web2:/usr/share/nginx/html/web2:ro
    depends_on:
      - nodered
    networks:
      - web_network

  nodered:
    image: nodered/node-red:latest
    container_name: btl_nodered
    restart: unless-stopped
    ports:
      - "1881:1880"
    environment:
      - TZ=Asia/Ho_Chi_Minh
    volumes:
      - nodered_data:/data
    networks:
      - web_network

  mariadb:
    image: mariadb:10.11
    container_name: btl_mariadb
    restart: unless-stopped
    environment:
      MYSQL_ROOT_PASSWORD: ${MYSQL_ROOT_PASSWORD}
      MYSQL_DATABASE: "btl_web"
    volumes:
      - mariadb_data:/var/lib/mysql
    networks:
      - web_network

  phpmyadmin:
    image: phpmyadmin:latest
    container_name: btl_phpmyadmin
    restart: unless-stopped
    ports:
      - "8080:80"
    environment:
      PMA_HOST: mariadb
      PMA_PORT: 3306
    depends_on:
      - mariadb
    networks:
      - web_network

  cloudflared:
    image: cloudflare/cloudflared:latest
    container_name: btl_cloudflared
    restart: unless-stopped
    command: tunnel --no-autoupdate run --token ${CLOUDFLARED_TOKEN}
    depends_on:
      - nginx
    networks:
      - web_network

volumes:
  nodered_data:
  mariadb_data:

networks:
  web_network:
    driver: bridge
```

### Khởi chạy và kiểm tra trạng thái các container
```bash
docker compose up -d
docker ps
```
![alt text](images/image-5.png) 

Kết nối thành công tunnel
![alt text](images/image-6.png)

Khởi chạy thành công các dịch vụ
![alt text](images/image-7.png)

---

## 4. Cấu hình Web Server (Reverse Proxy / Virtual Host) và Tên miền thực tế

### 4.1. Cấu hình định tuyến 2 tên miền trên Nginx 
Sử dụng `server_name` trong Nginx để phân luồng độc lập 2 subdomain về 02 thư mục mã nguồn giao diện riêng biệt:

a) Tạo 2 tên miền phụ
longweb1.longhn055.id.vn
![alt text](images/image-8.png)

longweb2.longhn055.id.vn
![alt text](images/image-9.png)

b) Phân luồng 2 tên miền trong file (`nginx.conf`)
```nginx
events {
    worker_connections 1024;
}

http {
    include       /etc/nginx/mime.types;
    default_type  application/octet-stream;
    sendfile      on;

    # Website 1
    server {
        listen 80;
        server_name longweb1.longhn055.id.vn;

        root /usr/share/nginx/html/web1;
        index index.html;

        location / {
            try_files $uri $uri/ =404;
        }
    }

    # Website 2
    server {
        listen 80;
        server_name longweb2.longhn055.id.vn;

        root /usr/share/nginx/html/web2;
        index index.html;

        location / {
            try_files $uri $uri/ =404;
        }
    }
}
```

### 4.2. Tạo 2 trang giao diện `index.html` và kiểm thử quá trình phân luồng 
a) Trang web thứ nhất
![alt text](images/image-10.png)

b) Trang web thứ 2
![alt text](images/image-11.png)

---

## 5. Tổng kết và bài học kinh nghiệm (Bài tập 1)

### 5.1. Các sự cố kỹ thuật đã gặp và phương pháp khắc phục
1. **Lỗi xung đột cổng mạng khi khởi chạy container (`Bind for 0.0.0.0:8080 failed: port is already allocated`):**
   * *Nguyên nhân:* Cổng `8080` trên máy chủ Windows đã bị một tiến trình khác chiếm dụng trước đó nên container không thể ánh xạ cổng.
   * *Khắc phục:* Điều chỉnh tham số ánh xạ cổng trong `docker-compose.yml` sang cổng trống `"8081:80"` và khởi chạy lại dịch vụ bằng `docker compose up -d`.
2. **Lỗi truy cập cả 02 tên miền phụ đều hiển thị nội dung của Website 1:**
   * *Nguyên nhân:* Do cơ chế bind-mount tệp đơn lẻ (`nginx.conf`), sau khi chỉnh sửa cấu hình trên máy host nhưng chưa khởi động lại container nên Nginx vẫn sử dụng cấu hình mặc định ban đầu, đẩy toàn bộ yêu cầu về khối `server` đầu tiên.
   * *Khắc phục:* Thực hiện khởi động lại container Nginx (`docker compose restart nginx`) để nạp mới tệp cấu hình và kiểm tra lại giá trị `server_name` khớp với từng subdomain trên Cloudflare.

### 5.2. Kiến thức rút ra
* Nắm vững cách triển khai hệ thống đa dịch vụ (Microservices) với Docker Compose và cơ chế giao tiếp nội bộ qua tên dịch vụ trong mạng `bridge`.
* Hiểu rõ nguyên lý hoạt động của **Virtual Host** trên Nginx để vận hành độc lập nhiều website trên cùng một máy chủ.
* Biết cách sử dụng **Cloudflare Tunnel** để xuất bản dịch vụ web cục bộ ra Internet an toàn với chứng chỉ SSL/TLS mà không cần mở cổng (Port Forwarding) trên router.
* Hiểu được cách cấu hình phân luồng 2 tragn web riêng biệt.
* Một cổng chỉ có thể ánh xạ riêng một tiến trình.


<div style="page-break-after: always;"></div>

# BÀI TẬP 2: XÂY DỰNG VÀ TÍCH HỢP DỊCH VỤ API

## 1. Phát triển Backend RESTful API bằng Node-RED

### 1.1. Thiết kế luồng xử lý (Flow) và thuật toán
Dịch vụ Backend API được xây dựng trên nền tảng Node-RED (cổng nội bộ `1880`) sử dụng tổ hợp 03 node tiêu chuẩn:<br>
* **`http in:`** tiếp nhận yêu cầu  
* **`function:`** thực thi thuật toán (tính điểm trung bình và phân loại học lực tự động) 
* **`http response`** đóng gói dữ liệu JSON và phản hồi về Client.

![alt text](images/image-12.png)

### 1.2 Triển khai `http in`
web thứ nhất
![alt text](images/image-13.png)

web thứ 2
![alt text](images/image-17.png)

### 1.3 Mã nguồn thuật toán trong node `function`
a) trong function của web thứ nhất
```javascript
const action = (msg.req && msg.req.query && msg.req.query.action) ? msg.req.query.action : "";

let thongBao = "Sẵn sàng nhận thao tác ví cá nhân";

if (action === "rut") {
    thongBao = "không có tiền để rút";
} else if (action === "gui") {
    thongBao = "không có tiền để gửi";
} else if (action === "kiem") {
    thongBao = "Chúc may mắn";
}

msg.payload = {
    ok: 1,
    action: action || "none",
    msg: thongBao,
    sinh_vien: {
        ho_ten: "Hoàng Nhất Long",
        msv: "K235480106046",
        lop: "K59KTP.K01",
        hoc_phan: "Lập trình Web"
    }
};

return msg;
```
b) Trong function của web thứ 2
```javascript
msg.payload = {
    ok: 1,
    msg: "Tra cứu số dư ví thành công",
    thong_tin: {
        ho_ten: "Hoàng Nhất Long",
        msv: "K235480106046",
        lop: "K59KTP.K01",
        hoc_phan: "Lập trình Web",
        so_du: "5000 VNĐ"
    }
};
return msg;
```

## 2. Cấu hình Nginx định tuyến API
### 2.1 Nguyên lý
Do giao diện người dùng được truy cập công khai qua giao thức HTTPS (thông qua Cloudflare Tunnel), trong khi dịch vụ Node-RED chạy giao thức HTTP ở cổng nội bộ 1880, việc gọi trực tiếp từ trình duyệt tới cổng của Node-RED sẽ bị chặn bởi chính sách bảo mật CORS (Cross-Origin Resource Sharing) và Mixed Content.

Để giải quyết triệt để, khối chỉ thị location /api/ được cấu hình vào cả hai Virtual Host (longweb1.longhn055.id.vn và longweb2.longhn055.id.vn) trong tệp nginx/nginx.conf. Nginx đóng vai trò Reverse Proxy tiếp nhận mọi yêu cầu có tiền tố /api/ qua HTTPS và chuyển tiếp nội bộ sang http://nodered:1880/api/, giúp đồng nhất nguồn gốc (Same-Origin).

### 2.2 Mã cấu hình trong `nginx.conf`
```javascript
events {
    worker_connections 1024;
}

http {
    include       /etc/nginx/mime.types;
    default_type  application/octet-stream;
    sendfile      on;

    # Website 1
    server {
        listen 80;
        server_name longweb1.longhn055.id.vn;

        root /usr/share/nginx/html/web1;
        index index.html;

        location / {
            try_files $uri $uri/ =404;
        }
        location /api/ {
            proxy_pass http://nodered:1880/api/;
            proxy_set_header Host $host;
            proxy_set_header X-Real-IP $remote_addr;
            proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        }
    }

    # Website 2
    server {
        listen 80;
        server_name longweb2.longhn055.id.vn;

        root /usr/share/nginx/html/web2;
        index index.html;

        location / {
            try_files $uri $uri/ =404;
        }
        location /api/ {
            proxy_pass http://nodered:1880/api/;
            proxy_set_header Host $host;
            proxy_set_header X-Real-IP $remote_addr;
            proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        }
    }
}
```


## 3. Tích hợp Frontend gọi API bằng JavaScript (Fetch API)

### 3.1. Cơ chế giao tiếp Client – Server và cập nhật giao diện động
Thay vì tải lại toàn bộ trang web mỗi khi người dùng thao tác, cả hai giao diện tĩnh (`web1/index.html` và `web2/index.html`) đều sử dụng **Fetch API** kết hợp cú pháp bất đồng bộ **`async/await`** của JavaScript để trao đổi dữ liệu ngầm với Backend Node-RED thông qua đường dẫn tương đối (`/api/...`).

Quy trình xử lý dữ liệu tại phía trình duyệt (Client) diễn ra theo 04 bước khép kín:
1. **Kích hoạt sự kiện (Event Trigger):** Bắt sự kiện nhấn nút của người dùng (`onclick`) trên Website 1 hoặc sự kiện tải xong trang (`window.onload`) trên Website 2.
2. **Gửi yêu cầu HTTP GET:** Hàm `fetch()` gửi truy vấn tới Nginx Reverse Proxy trên cùng tên miền HTTPS.
3. **Phân tích dữ liệu JSON:** Tiếp nhận luồng phản hồi từ máy chủ và chuyển đổi sang đối tượng JavaScript thông qua phương thức `await response.json()`.
4. **Cập nhật DOM và bắt lỗi:** Kiểm tra cờ trạng thái (`data.ok === 1`), cập nhật nội dung trực tiếp lên các thẻ HTML (`textContent`) và hiển thị cấu trúc JSON thô lên khung kiểm thử; đồng thời dùng khối `try...catch` để thông báo rõ ràng nếu xảy ra sự cố mạng.

---

### 3.2. Tích hợp giao diện tương tác trên Website 1

* **Tổ chức thành phần giao diện:**
  * **Khung định danh sinh viên:** Hiển thị cố định thông tin cá nhân (`Hoàng Nhất Long`, MSV `K235480106046`, Lớp `K59KTP.K01`, Học phần `Lập trình Web`).
  * **Nhóm nút chức năng:** Gồm 03 nút bấm (**1. Rút tiền**, **2. Gửi tiền**, **3. Kiếm tiền**), mỗi nút truyền một tham số truy vấn `action` tương ứng (`rut`, `gui`, `kiem`) vào hàm `goiAPI(action)`.
  * **Vùng hiển thị kết quả:** Khung thông báo trạng thái trích xuất giá trị `data.msg` từ Server và khung mã nguồn định dạng chuỗi JSON bằng `JSON.stringify(data, null, 2)`.

### 3.3. Tích hợp giao diện tra cứu trên Website 2
* **Tổ chức thành phần giao diện:

  * **Khung thông tin ví điện tử (wallet-box): Hiển thị nổi bật số dư khả dụng và dòng trạng thái kèm mốc thời gian đồng bộ thực tế được định dạng theo chuẩn Việt Nam (vi-VN).

  * **Cơ chế tự động hóa: Gán hàm traCuuVi cho sự kiện window.onload để tự động nạp số dư (5000 VNĐ) ngay khi người dùng mở trang, đồng thời cung cấp nút làm mới số dư ví để truy vấn lại bất kỳ lúc nào.

## 4. Kiểm thử kết quả
a) Trang web thứ nhất
![alt text](images/image-22.png)

![alt text](images/image-23.png)

![alt text](images/image-24.png)

![alt text](images/image-25.png)

b) Trang web thứ hai
![alt text](images/image-26.png)

---

## 5. Tổng kết và bài học kinh nghiệm

### 5.1. Tổng hợp các sự cố kỹ thuật thực tế và phương pháp khắc phục

Trong quá trình triển khai Backend API trên Node-RED, cấu hình định tuyến qua Nginx Reverse Proxy và tích hợp lên giao diện Web, hệ thống đã phát sinh một số lỗi kỹ thuật . Bảng dưới đây tổng hợp nguyên nhân gốc rễ và giải pháp xử lý triệt để:

| STT | Hiện tượng / Thông báo lỗi | Nguyên nhân kỹ thuật | Giải pháp khắc phục |
| :--- | :--- | :--- | :--- |
| **1** | `Bind for 0.0.0.0:1880 failed: port is already allocated` khi chạy `docker compose up -d` | Cổng `1880` trên máy chủ Windows đã bị một tiến trình nền khác chiếm dụng trước đó, khiến container `btl_nodered` không thể khởi động. | Đổi ánh xạ cổng ra máy host trong `docker-compose.yml` thành `"1881:1880"` (có thể cổng khác). Giữ nguyên cổng nội bộ `1880` trong `nginx.conf` vì Nginx và Node-RED giao tiếp trực tiếp qua mạng nội bộ Docker. |
| **2** | Trình duyệt báo lỗi **`502 Bad Gateway`** sau khi chỉnh sửa và khởi động lại riêng container `nginx` | Khi khởi động lại đơn lẻ `btl_nginx`, Docker cấp phát địa chỉ IP nội bộ mới trên mạng `bridge`, trong khi container `btl_cloudflared` vẫn giữ kết nối tới IP cũ đã ngắt. | Chạy đồng bộ `docker compose up -d` và khởi động lại cả hai dịch vụ biên bằng lệnh `docker compose restart nginx cloudflared` để làm mới bảng định tuyến nội bộ. |
| **3** | `SyntaxError: Unexpected token '<', "<html>..." is not valid JSON` | Hàm `fetch()` gọi tới đường dẫn chưa được định tuyến trong khối `server` của Website 1 trên Nginx (hoặc gọi sai tên Endpoint), khiến Nginx trả về trang lỗi HTML `404 Not Found` thay vì JSON. | Bổ sung khối `location /api/` cho cả hai Virtual Host trong `nginx/nginx.conf`, đồng bộ chính xác tên Endpoint (`/api/long` và `/api/sodu`) giữa Frontend và Backend. |
| **4** | `SyntaxError: Unexpected token '<', "<!DOCTYPE "... is not valid JSON` | Nginx đã chuyển tiếp thành công yêu cầu sang Node-RED, nhưng luồng xử lý trên cổng `1881` chưa được tạo mới hoặc chưa nhấn nút **Deploy**, nên Node-RED trả về trang HTML mặc định `Cannot GET /api/...`. | Truy cập đúng cổng quản trị `http://localhost:1881`, thiết lập đầy đủ 02 luồng `http in` $\rightarrow$ `function` $\rightarrow$ `http response`, nhấn **Deploy** và kiểm thử trực tiếp URL API trên trình duyệt trước khi gọi từ giao diện. |

---

# Tổng kết
## Kiến thức chuyên môn và kỹ năng thực tiễn đúc kết được

Qua việc hoàn thiện bài tập nói riêng và toàn bộ bài tập lớn nói chung, em đã củng cố được các nhóm kiến thức cốt lõi sau:

1. **Tư duy kiến trúc Microservices và Container hóa (Docker):**
   * Hiểu cơ chế phân tách cổng **Host Port** (cổng ánh xạ ra máy vật lý để quản trị, ví dụ `1881`, `8081`) và **Container Port** (cổng dịch vụ gốc chạy bên trong mạng nội bộ Docker như `1880`, `80`, `3306`).
   * Đọc log (`docker logs`), kiểm tra trạng thái container (`docker ps`) và xử lý xung đột cổng mạng khi triển khai đa dịch vụ đồng thời.

2. **Cơ chế định tuyến Reverse Proxy và bảo mật giao thức (Nginx & Cloudflare):**
   * Hiểu được cách sử dụng chỉ thị `location` và `proxy_pass` trên Nginx để hợp nhất nhiều dịch vụ độc lập (Web tĩnh và Backend API) về chung một tên miền duy nhất.
   * Giải quyết triệt để hai rào cản phổ biến khi triển khai web thực tế là lỗi chính sách chia sẻ tài nguyên chéo nguồn (**CORS**) và lỗi chặn nội dung hỗn hợp (**Mixed Content** khi trang HTTPS gọi API HTTP).

3. **Xây dựng RESTful API theo mô hình lập trình hướng luồng (Node-RED):**
   * Biết cách thiết kế các Endpoint API độc lập (`/api/long` và `/api/sodu`), tiếp nhận và phân loại tham số truy vấn từ Client để rẽ nhánh thuật toán xử lý và đóng gói dữ liệu phản hồi chuẩn định dạng **JSON**.

4. **Lập trình bất đồng bộ và tương tác giao diện động (Frontend JavaScript):**
   * Sử dụng **Fetch API** kết hợp `async/await` và khối bắt lỗi `try...catch` để gửi yêu cầu HTTP ngầm, phân tích cú pháp JSON và cập nhật dữ liệu thời gian thực lên cây DOM mà không làm gián đoạn trải nghiệm người dùng.

---

## Kết luận chung

Toàn bộ hệ thống gồm 02 Website độc lập (`https://longweb1.longhn055.id.vn` và `https://longweb2.longhn055.id.vn`) tích hợp 02 dịch vụ RESTful API (`/api/long` và `/api/sodu`) trên nền tảng hạ tầng Docker – Nginx – Node-RED – MariaDB – Cloudflare Tunnel đã được triển khai, vận hành ổn định qua giao thức bảo mật HTTPS và đáp ứng được các yêu cầu kỹ thuật của học phần "Phát triển ứng dụng trên nền Web".

<div style="page-break-after: always;"></div>

# Phụ lục
## Push  mã nguồn dự án, tệp cấu hình, tài liệu Markdown và thư mục ảnh lên GitHub
1. Khởi tạo Git
![alt text](images/image-18.png)

2. Đóng gói và đẩy lên github cá nhân: https://github.com/LongHN555/Hoang_Nhat_Long_BTweb
![alt text](images/image-19.png)