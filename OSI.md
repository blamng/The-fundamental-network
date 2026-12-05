# I. The OSI model
## 1. Tổng quan
- OSI là mô hình chia quá trình truyền thông mạng thành 7 tầng, mỗi tầng đảm nhiệm một nhóm chức năng riêng và phối hợp với các tầng khác để dữ liệu có thể truyền từ thiết bị nguồn đến thiết bị đích.
- Khi gửi: đi từ tầng 7 -> tầng 1
- Khi nhận: đi từ tầng 1 -> tầng 7
- 7 tầng gồm:
  + Application: cung cấp dịch vụ mạng cho ứng dụng người dùng
  + Presentation: chuyển đổi định dạng, mã hóa, giải mã và nén dữ liệu
  + Session: Quản lý phiên giao tiếp
  + Transport: truyền dữ liệu giữa các tiến trình, kiểm soát luồng và độ tin cậy
  + Network: địa chỉ IP và định tuyến
  + Data Link: đóng gói frame, địa chỉ MAC, phát hiện lỗi
  + Physical: truyền tín hiệu dưới dạng bit
#### Tại sao chia quá trình thành 7 tầng thay vì thiết kế một hệ thống duy nhất để xử lý tất cả mọi thứ?
- 

> [!NOTE]
> OSI là mô hình tham chiếu. Một số giao thức thực tế không chỉ nằm trong 1 tầng duy nhất
#### Cách 7 tầng phối hợp khi truyền dữ liệu
- Khi mở trình duyệt và truy cập: `https://example.com`
- Quá trình:
  + Máy A:
    - Tầng 7-app: trình duyệt tạo HTTP request để yêu cầu server cung cấp nội dung
    - Tầng 6-presentation: dữ liệu được biểu diễn theo định dạng phù hợp và có thể được mã hóa
    - Tầng 5-session: quản lý phiên giao tiếp giữa 2 bên
    - Tầng 4-transport: TCP chia dữ liệu thành các segment, sử dụng port để xác định tiến trình đích
    - Tầng 3-network: đóng gói segment vào IP packet, thêm địa chỉ IP nguồn và đích
    - Tầng 2-data link: đóng gói packet thành Ethernet frame, thêm địa chỉ MAC nguồn và đích trên liên kết hiện tại
    - Tầng 1-physical: chuyển frame thành tín hiệu và truyền qua cáp hoặc sóng vô tuyến
  + Máy B:
    - Tầng 1: nhận tín hiệu và chuyển thành bit
    - Tầng 2: xử lý frame và kiểm tra địa chỉ MAC
    - Tầng 3: xử lý IP packet
    - Tầng 4: TCP xử lý segment và chuyển dữ liệu đến đúng port
    - Tầng 5-6: xử lý phiên và biểu diễn dữ liệu
    - Tầng 7: ứng dụng xử lý HTTP request
## 2. Đóng gói và tháo gói
- Đóng gói: khi gửi dữ liệu từ tầng 7 xuống tầng 1, mỗi tầng bổ sung 1 thông tin điều khiển (thường là header, tầng data link còn có trailer)
- Tháo gói: khi đến thiết bị tiếp nhận, mỗi tầng xử lý và loại bỏ phần thông tin tương ứng để chuyển dữ liệu lên tầng tiếp theo
VD: các dữ liệu sau khi đóng gói
- Tầng 7: HTTP data
- Tầng 4: TCP header + data = segment
- Tầng 3: IP header + segment = packet
- Tầng 2: Ethernet header + packet + trailer = frame
- Tầng 1: bits
## 3. 

# II. IPv4 và IPv6
## IPv4 (Internet protocol version 4)
### 1. Định nghĩa
- Là một giao thức thuộc tầng 3 (network) trong mô hình OSI, có 2 chức năng chính:
  + Cung cấp địa chỉ IP để xác định thiết bị hoặc giao diện mạng
  + Giúp các router chuyển tiếp gói tin đến mạng đích dựa trên địa chỉ IP
### 2. Cấu trúc của một địa chỉ IPv4
- Ví dụ một cấu trúc IPv4:
<img width="1160" height="470" alt="image" src="https://github.com/user-attachments/assets/7031f9cb-8cc4-42df-b117-6beed1466633" />
- Với 32 bit, IPv4 có thể tạo ra khoảng 4,3 tỷ địa chỉ IPv4
- IPv4 được chia thành 4 phần gọi là Octet
  + Mỗi octet có 8 bit
  + Các octet được phân cách bằng dấu chấm
  + Mỗi octet có giá trị từ 0 đến 255
- Chia làm 2 thành phần:
  + Network ID: xác định thiết bị thuộc mạng nào
  + Host ID: xác định thiết bị nào trong mạng đó
    <img width="1150" height="348" alt="image" src="https://github.com/user-attachments/assets/a067fff1-c7c1-41e6-a439-092330365032" />
- Cả 2 máy tính có thể có cùng Network ID là `192.168.1`, nhưng Host ID khác nhau
=> Có nghĩa là chúng thuộc cùng một mạng con (subnet), nhưng là 2 thiết bị khác nhau

>[!NOTE]
>Network ID và Host ID không phải lục nào cũng được chia theo ranh giới của từng octet, subnet mask hoặc CIDR mới xác định chính xác ranh giới này


