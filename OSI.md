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
>- Network ID và Host ID không phải lục nào cũng được chia theo ranh giới của từng octet, subnet mask hoặc CIDR mới xác định chính xác ranh giới này
>- Subnet Mask giúp thiết bị xác định phần nào của địa chỉ IPv4 là Network ID, phần nào là Host ID
><img width="1344" height="756" alt="image" src="https://github.com/user-attachments/assets/6f25aa9c-c039-441d-8e9d-c6e64fb476f8" />
>- Quy tắc: Bit `0` thuộc phần network, bit `1` thuộc phần host
>=> `192.168.1` : network; `0`: host
>=> giúp thiết bị xác định một địa chỉ IP có thuộc cùng mạng nội bộ với mình hay không, nếu không cùng mạng, thiết bị thường gửi dữ liệu thông qua default gateway để đến mạng khác
## IPv6 (Internet Protocol version 6)
### 1. Hoàn cảnh ra đời
- Internet phát triển, số lượng thiết bị kết nối ngày càng tăng, không gian địa chỉ IPv4 dần không đáp ứng đủ nhu cầu. Một số giải pháp như NAT được sd để nhiều thiết bị trong mạng nội bộ chia sẻ một IPv4 public. Tuy nhiên, NAT không làm tăng số lượng địa chỉ IPv4 thực sự tồn tại
- IPv6 được phát triển với mục tiêu thay thế IPv4 lâu dài:
  + Thiếu địa chỉ IP => tăng độ dài địa chỉ lên 128 bit
  + Khó mở rộng hệ thống định tuyến => hỗ trợ cấu trúc địa chỉ phân cấp và tổng hợp tuyến
  + IPv4 header có nhiều trường phức tạp => đơn giản hóa header cơ bản
  + Cấu hình địa chỉ: hỗ trợ tự động cấu hình địa chỉ
  + Khả năng mở rộng giao thức: sử dụng extension headers
=> IPv6 không chỉ được tạo ra để giải quyết tình trạng thiếu địa chỉ của IPv4, nó còn cải thiện cấu trúc giao thức và khả năng mở rộng
### 2. Cấu trúc IPv6
- Có 128 bit, chia thành 8 nhóm, mỗi nhóm 16 bit và được biểu diễn bằng hệ thập lục phân (vì mỗi ký tự hex biểu diễn 4 bit)
- Ví dụ: <img width="1276" height="442" alt="image" src="https://github.com/user-attachments/assets/3eccb313-9f92-417b-b87e-db7bb41c6dbd" />
- Một nhóm 16 bit được gọi là một hextet
- IPv6 cũng chia thành phần xác định mạng và phần xác định giao diện mạng
- 2 thành phần chính:
  + Network prefix: xác định mạng mà địa chỉ thuộc về
  + Interface ID: xác định giao diện mạng trong phạm vi mạng đó
- Ví dụ: `2001:db8:1234:5678:abcd:ef01:2345:6789/64`
  + `64` bit network prefix
  + `64` bit interface ID
- `/64` là kích thước subnet rất phổ biến trong mạng LAN IPv6
### 3. Rút gọn địa chỉ IPv6
- Quy tắc 1: bỏ các số `0` ở đầu mỗi nhóm
  + Ví dụ: `2001:0DB8:0000:0000:0000:FF00:0042:8329` có thể viết thành `2001:DB8:0:0:0:FF00:42:8329`
  + Chỉ được bỏ số `0` ở đầu nhóm, không được tùy tiển bỏ `0` ở giữa hoặc cuối nhóm
- Quy tắc 2: dùng `::` để thay thế một chuối nhóm `0` liên tiếp
  + Ví dụ: `2001:DB8:0:0:0:FF00:42:8329` có thể viết thành `2001:DB8::FF00:42:8329`
  + Lưu ý: chỉ được sử dụng `::` tối đa 1 lần (nếu sử dụng 2 lần, người đọc không thể xác định chính xác mỗi `::` đại diện cho bao nhiêu số `0`)

### 4. Các loại địa chỉ IPv6: có 3 loại chính
- Unicast: một đến một, một địa chỉ xác định một giao diện mạng. Gói tin được gửi đến giao diện được chỉ định
- Multicast: một đến một nhóm, gói tin được gửi đến một nhóm giao diện đã tham gia nhóm multicast
- Anycast: một đến một trong nhóm. Nhiều giao diện có thể sử dụng cùng một địa chỉ anycast, gói tin được định tuyến đến một giao diện phù hợp, thường là giao diện gần hất theo định tuyến

>[!IMPORTANT]
>- IPv4 có Broadcast, tức là có thể gửi gói tin đến tất cả thiết bị trong một subnet
>- IPv6 loại bỏ Broadcast và sử dụng multicast cho những mục đích tương ứng
>- Multicast và broadcast không giống nhau, multicast chir gửi đến các thành viên của 1 nhóm cụ thể, không mặc định gửi đến tất cả thiết bị trong subnet

- IPv6 address và IPv6 header không phải cùng một thứ:
  + IPv6 address: địa chỉ dùng để xác định nguồn và đích
  + IPv6 header: phần thông tin điều khiển đi kèm gói tin, giúp mạng xử lý và chuyển tiếp gói tin

### 5. IPv6 hoạt động thế nào?
Quy trình khái quát:
- Máy A xác định địa chỉ IPv6 của máy B
- Máy A sử dụng network prefix để xác định máy B có thuộc cùng subnet không
- Nếu cùng subnet, máy A sử dụng NDP (Neighbot Discovery Protocol) để tìm địa chỉ MAC của máy B
- Nếu khác subnet, máy A gửi gói tin đến default gateway
- Router định tuyến gói tin đến mạng đích
- Máy B nhận và xử lý gói tin

>[!NOTE]
>- Trong IPv4, ARP được sử dụng để tìm địa chỉ MAC tướng ứng với một địa chỉ IPv4 trong mạng LAN
>- Trong IPv6, chức năng này được thay bằng NDP, hoạt động dựa trên ICMPv6. NDP có thể thực hiện nhiều nhiệm vụ như:
>  + Tìm router
>  + Gửi yêu cầu tìm thông tin về thiết bị lân cận
>  + Phản hồi thiết bị thông tin
>  + Kiểm tra địa chỉ IPv6 có bị trùng không
>  + Router quảng bá thông tin mạng và hỗ trỡ cấu hình địa chỉ

## III. NAT (Network Address Translation)
### 1. Định nghĩa
- NAT là kỹ thuật chuyển đổi địa chỉ IP trong các gói tin khi chúng đi qua một thiết bị mạng, thường là router hoặc firewall
=> Tức là NAT cho phép nhiều thiết bị trong mạng nội bộ sử dụng địa chỉ IP Private nhưng vẫn có thể giao tiếp với Internet thông qua một hoặc một số địa chỉ IP public
<img width="1114" height="752" alt="image" src="https://github.com/user-attachments/assets/73aca6d5-b8ec-4fa9-bc17-8e5e60bc0a77" />
- NAT hỗ trợ sử dụng IPv4 hiệu quả. NAT không làm tăng số lượng địa chỉ IPv4 mà chỉ giúp sử dụng public hiệu quả hơn.
- NAT thường được thực hiện trên router hoặc firewall
### 2. Các loại NAT phổ biến
#### Static NAT
- Một địa chỉ private được ánh xạ cố định với một địa chỉ public
  Ví dụ: `192.168.1.10`  <-->  `203.0.113.10`

#### Dynamic NAT
- Địa chỉ private được ánh xạ sang một địa chỉ public được lấy từ một pool địa chỉ có sẵn
- Địa chỉ được cấp từ pool tùy theo kết nối và cấu hình
#### PAT (Port Address Translation)
- Cho phép nhiều thiết bị sử dụng chung một địa chỉ public IP bằng cách phân biệt các kết nối thông qua số port
- Đây là cơ chế thường được sử dụng trong mạng gia đình và văn phòng, còn được gọi là NAT overload
  VD: <img width="1052" height="300" alt="image" src="https://github.com/user-attachments/assets/d8a52d01-447f-44c9-a219-4c22dc377e60" />
  + Cả 3 thiết bị cùng sử dụng public IP `203.0.113.10`, nhưng có các port ánh xạ khác nhau. Nhờ vậy router phân biệt được kết nối nào thuộc thiết bị nào

>[!NOTE]
>- NAT là thuật ngữ tổng quát, PAT là 1 hình thức NAT có sử dụng port để phân biệt các kết nối
>- Private IP được sử dụng trong mạng nội bộ và không được định tuyến trực tiếp trên internet công cộng. Public IP là địa chỉ định tuyến trên internet công cộng, theo quy hoạch và cấp phát địa chỉ internet
>- NAT không phải firewall và không nên kết luận rằng NAT tự nó là 1 cơ chế bảo mật đầy đủ
