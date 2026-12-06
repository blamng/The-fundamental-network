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
## 3. Hoạt động từng tầng OSI
### T1 - Tầng vật lý
- **Nhiệm vụ:** chịu trách nhiệm truyền các bit (0, 1) thông qua môi trường vật lý bằng tín hiệu đèn, ánh sáng hoặc sóng vô tuyến
-  Giả sử 2 máy tính kết nối với nhau bằng cáp Ethernet:
  + Layer 2 cung cấp 1 frame cho layer 1
  + Layer 1 tiếp nhận chuỗi bit của frame
  + Phần cứng mã hóa các bit thành tín hiệu vật lý theo công nghệ truyền dẫn được sử dụng
  + Tín hiệu di chuyển qua cáp mạng
  + Thiết bị nhận tiếp nhận tín hiệu
  + Phần cứng giải mã tín hiệu để khôi phục chuỗi bit ban đầu
    <img width="1142" height="634" alt="image" src="https://github.com/user-attachments/assets/75dac974-5975-4a6f-9c8a-3a6806aec021" />
- Thiết bị hoạt động ở layer 1:
  + Repeater: khuếch đại hoặc tái tạo tín hiệu để mở rộng phạm vi truyền
  + Hub: phát tín hiệu nhận được ra cổng khác
  + Cáp mạng, đầu nối và bộ thu phát tín hiệu
- Ở tầng này, các vấn đề thường liên quan đến bảo mật vật lý:
  + Attacker cắm thiết bị trái phép vào cổng mạng. VD: cắp laptop cá nhân vào một cổng LAN đang để trống trong văn phòng, từ đó có thể xâm nhập vào mạng nội bộ
  + Nghe lén tín hiệu trong một môi trường truyền dẫn không được bảo vệ (mã hóa dữ liệu khi truyền giúp ngăn kẻ tấn công đọc được nội dung dữ liệu ngay cả khi họ thu nhập được các gói tin. Vd: HTTPS sử dugnj TLS để bảo vệ dữ liệu trao đổi giữa trình duyệt và máy chủ)
- Layer 1 không hiểu IP, MAC, TCP hay HTTP, nó chỉ xử lý việc truyền và nhận tín hiệu mang các bit
### T2 - Tầng liên kết dữ liệu (data link)
- **Nhiệm vụ:** chịu trách nhiệm truyền dữ liệu giữa các thiết bị trên cùng một liên kết mạng, sử dụng cơ chế đóng gói frame và địa chỉ MAC trong ethernet
- **MAC Address** là địa chỉ được sử dụng ở tầng lk dữ liệu để nhận diện giao diện mạng trong các công nghệ như ethernet. Một địa chỉ MAC thường có độ dài 48 bit, đường biểu diễn bằng 12 ký tự. Vd: `00:1A:2B:3C:4D:5E`(mỗi cặp ký tự hex tương ứng với 8 bit)
  + MAC thường được gắn cho giao diện mạng, ví dụ như card ethernet hoặc wi-fi
- Khi layer 3 chuyển một IP packet xuống layer 2, data link sẽ đóng gói packet thành một frame
  + Ví dụ: <img width="1236" height="488" alt="image" src="https://github.com/user-attachments/assets/0b9a87ad-53cc-4821-8052-f71ffd20f06f" />
- Switch là thiết bị phổ biến hoạt động tại layer 2, sử dụng MAC address để quyết định chuyển frame ra cổng nào.
<img width="1240" height="604" alt="image" src="https://github.com/user-attachments/assets/e0079660-820a-4017-805a-824ff1602d04" />
- Khi máy A gửi frame đến máy B:
  + Switch nhận frame từ cổng của máy A
  + Switch đọc source MAC để biết rằng máy A nằm ở cổng đó
  + Switch đọc destination MAC
  + Switch tra cứu MAC address table
  + Nếu biết máy B ở cổng nào, switch chuyển frame đến cổng tương ứng
  + Nếu chưa biết MAC đích, switch thường flood frame ra các cổng phù hợp trong cùng VLAN, trừ cổng nhận

>[!NOTE]
>- Payload: chứa dữ liệu tầng trên, thường là IP packet
>- EtherType là trường dùng để xác định giao thức đóng gói bên trong ethernet frame. Vd: IPv4 hay IPv6
>- IP packet (gói tin IP) là một đơn vị dữ liệu đc sử dụng ở layer 3
>- IP packet gồm IP header (địa chỉ IP nguồn, địa chỉ IP đích, TTL-giới hạn số lượng router mà packet có thể đi qua, protocol - cho biết giao thức tầng trên - ví dụ TCP hoặc UDP) và payload (chứa dữ liệu cần truyền)
>- Quy trình:
>  + Máy tính tạo dữ liệu cần gửi
>  + TCP chia dữ liệu thành các segment (nếu sd TCP)
>  + IP đóng gói các segment vào IP packet, thêm địa chỉ IP nguồn và đích
>  + Router đọc thông tin IP header để quyết định packet đi đâu
>  + Packet đến máy chỉ đích và được xử lý
>    <img width="1078" height="464" alt="image" src="https://github.com/user-attachments/assets/ce478ee5-8fc9-434c-b59c-3ceb3a619f25" />

>[!IMPORTANT]
>- Destination IP là địa chỉ IP của thiết bị đích cuối cùng mà dữ liệu muốn đến
>- Destination MAC là địa chỉ MAC của thiết bị nhận frame trên chặng truyền hiện tại, tức là địa chỉ MAC của thiết bị tiếp theo (nãy giờ cứ thắc mắc 2 địa chỉ dùng để làm gì mãi:)))
>=> Destination IP sẽ không thay đổi trong suốt quá trình định tuyến (trừ khi NAT), còn MAC nguồn và MAC đích sẽ thay đổi khi packet đi qua các mạng layer 2 khác nhau
>- Ví dụ: <img width="1242" height="548" alt="image" src="https://github.com/user-attachments/assets/c38bf111-6018-46d7-9304-359134d91c94" />
### T3 - Tầng mạng
- **Nhiệm vụ:** giải quyết câu hỏi packet cần đi đến địa chỉ IP nào và được chuyển tiếp qua mạng thế nào
- Ví dụ: máy A nằm trong mạng LAN của trường đại học, máy chủ B nằm trong trung tâm dữ liệu ở quốc gia khác. 2 thiết bị không nằm trong cùng một mạng LAN, switch thông thường không thể tự đảm nhiệm việc định tuyến giữa 2 mạng IP khác nhau. Vậy làm cách nào để có thể đi từ mạng của máy A đến mạng của máy chủ B? => Đây chính là nhiệm vụ của tầng 3
#### IP Address hoạt động thế nào?
- IP (internet protocol) là giao thức cốt lõi của tầng mạng, nó cung cấp cơ chế địa chỉ hóa và chuyển tiếp packet giữa các mạng
- IP header chứa các thông tin cần thiết để xử lý và chuyển tiếp packet
<img width="1278" height="756" alt="image" src="https://github.com/user-attachments/assets/7b5fc331-2085-4e08-868f-bc501971ef52" />
- TTL giảm đi mỗi khi packet được router xử lý để chuyển tiếp. Khi TTL về 0, router loại bỏ packet và thường gửi thông báo ICMP về nguồn => giúp tránh tình trạng packet di chuyển vô hạn trong mạng khi có lỗi định tuyến
#### Router hoạt động thế nào
- Nhiệm vụ chính là chuyển tuyến packet giữa các mạng IP

#### Một số giao thức quan trọng ở layer 3
- IPv4: địa chỉ hóa và chuyển tiếp packet
- IPv6: phiên bản IP mới hơn
- ICMP: thông báo lỗi và hỗ trợ chẩn đoán mạng
- IPsec: cung cấp cơ chế bảo vệ ở tầng IP
- OSPF: giao thức định tuyến nội bộ
- BGP: giao thức định tuyến giữa các hệ thống mạng lớn
#### Một số lệnh liên quan
- `ip addr`: xem địa chỉ ip trên linux
- `ip route`: xem bảng định tuyến
- `ping 8.8.8.8`: xem bảng định tuyến
- `traceroute 8.8.8.8`: kiểm tra khả năng liên lạc bằng ICMP Echo
#### Kiến thức layer 3 được sử dụng trong pentest
- Network discovery: xác định các mạng và thiết bị có thể tiếp cận
- Network scanning: sử dụng Nmap để khám phá host
- Routing analysis: phân tích đường đi của packet
- IP spoofing: giả mạo địa chỉ IP nguồn trong một số tình huống
- Firewall analysis: hiểu cách các quy tắc lọc IP hoạt động
- Network segmentation: kiểm tra việc phân chia mạng và kiểm soát truy cập giữa các vùng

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
