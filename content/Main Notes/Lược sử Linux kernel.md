## 1. Bối cảnh

Trong khi hệ điều hành UNIX (xem thêm [[UNIX là gì]]) ,rất phổ biến vào thời điểm những năm 1980, bị biến thành phần mềm độc quyền, các lập trình viên vẫn giữ truyền thống "hacker": chia sẻ code và đóng góp cho nhau và không ít trong số đó thực sự là thiên tài (đôi khi hơi lập dị và khó tính một chút). Một trong số họ - Richard Stallman - đã thành lập dự án GNU (xem thêm [[GNU là gì]]) để phát triển một hệ điều hành tương tự như UNIX nhưng với triết lí *free*, gìn giữ một môi trường làm việc mở, hợp tác, miễn phí và tự do. 

Thời điểm đó, Linus Torvalds - một Computer Science  tại Univeristy of Helsinki - đang làm việc với hệ điều hành như một sở thích riêng. Cũng giống như Richard Stallman, Linus rất mệt mỏi và bực bội với các hệ điều hành lúc bấy giờ với cùng một đặc điểm "độc quyền".

![[linus-torvalds-young-cropped.jpg | center]]
[Linus Torvalds in his young days](https://pclosmag.com/html/Issues/201608/page01.html)

Nói một chút về kernel: đây là thành phần (có thể hiểu như một phần mềm) đặc biệt đóng vai trò cung cấp cho lập trình viên một tập các công cụ giúp họ giao tiếp được với phần cứng của máy tính thông qua các API đơn giản, bảo mật. Đây là một thành phần rất quan trọn và cần có một kernel để tạo nên một hệ điều hành hoàn chỉnh.

Tại thời điểm này, với mục tiêu tạo nên một hệ điều hành miễn phí, GNU cũng đang phát triển một kernel tên là GNU Hurd, tuy nhiên do triết lí thiết kế phức tạp nên mãi GNU vẫn chưa thể tạo ra kernel hoàn chỉnh được. Song song đó, một hệ điều hành khác tên là Minix được tạo ra bởi một giáo sư nhằm mục đích giảng dạy, nó đơn giản, không có nhiều chức năng, tuy vậy lại còn bị giới hạn bởi bản quyền về sửa đổi và phân phối.

Linus Torvalds không thích điều này, và đợi GNU Hurd thì cũng không phải là một phương án hay. Linus quyết định tự phát triển một hệ điều hành riêng cho mình luôn (quá khủng :D). 

Linus đã tự mình phát triển một kernel mới, công bố nó trên Internet (free!) vào 17 tháng 9 năm 1991 với 10,239 dòng code và mời các devs trên khắp thế giới đóng góp vào dự án. Và thành quả của dự án đó là một một kernel mà đã trở thành một cái tên không có một dev nào mà không biết: Linux.

## 2. GNU Linux hay Linux?

Tất cả những gì mình kể ở trên chỉ mới là kernel, tức chỉ mới là một thành phần trong rất nhiều thành phần cần có của một hệ điều hành. Bạn sẽ cần các công cụ như trình biên dịch, text editor, desktop environment ... Và tất cả những thứ ấy, Linus mượn từ GNU project và lắp vào, tạo nên một hệ điều hành hoàn chỉnh mang tên **Linux**

Bởi vậy hãy gọi kernel của Linus phát triển là Linux, còn hệ điều hành là GNU/Linux nha, không thể nào quên công sức của bác Stallman cùng các dev của dự án GNU được :D.

Trải qua một số phiên bản nữa tính từ lúc bắt đầu ra mắt, Linux kernel được phát dành dưới giấy phép GNU GPL và nhanh chóng được cộng đồng đón nhận. Mọi người dùng Linux kernel để build ra một hệ điều hành của riêng họ với các triết lí thiết kế và đối tượng người dùng khác nhau mà sau này mọi người gọi chung chúng dưới một cái tên:  **Linux Distribution** hay **Distro**.

## 3. Một số Distro phổ biến

Hiện nay có hàng nghìn Linux Distro khác nhau, một số đã ngừng support từ lâu, một số thì vẫn thịnh vượng và trở thành những cái tên rất quen như Ubuntu, Arch.

![[Pasted image 20251221215803.png]]
[Linux Distro](https://upload.wikimedia.org/wikipedia/commons/1/1b/Linux_Distribution_Timeline.svg)

Các bản phân phối Linux không tồn tại độc lập mà thường được tổ chức thành các nhóm phả hệ. Sự phân loại này chủ yếu dựa trên quan hệ kế thừa mã nguồn (upstream/downstream relationship) và cơ chế quản lý gói phần mềm (package management system). Dựa trên các tiêu chí kỹ thuật cốt lõi, cộng đồng Linux được chia thành ba nhánh chính: Debian, Red Hat và Arch

### 3.1. Nhánh Debian (Debian-based)

Nhánh Debian được đặc trưng bởi sự tuân thủ nghiêm ngặt các nguyên tắc phần mềm tự do và ưu tiên tính ổn định của hệ thống.

- **Đặc điểm kỹ thuật:** Sử dụng định dạng gói tin `.deb` và trình quản lý gói `APT` (Advanced Package Tool).
- **Các đại diện tiêu biểu:**
    - **Debian:** Đóng vai trò là bản phân phối gốc (upstream). Debian nổi tiếng với quy trình kiểm thử nghiêm ngặt, thường được triển khai trên các máy chủ yêu cầu độ tin cậy cao.
    - **Ubuntu:** Là bản phân phối phái sinh (derivative) từ Debian, được phát triển bởi Canonical Ltd. Ubuntu tập trung cải thiện trải nghiệm người dùng cuối (UX) và khả năng tương thích phần cứng, là cầu nối phổ biến cho người dùng chuyển đổi từ các hệ điều hành khác.
    - **Linux Mint:** Được phát triển dựa trên Ubuntu (hoặc Debian), Linux Mint tối ưu hóa giao diện người dùng đồ họa theo hướng truyền thống, giảm thiểu rào cản kỹ thuật cho người dùng mới.

### 3.2. Nhánh Red Hat (Red Hat-based)

Nhánh Red Hat định hướng tập trung vào thị trường doanh nghiệp, thiết lập các quy chuẩn công nghiệp về bảo mật và khả năng quản trị hệ thống.

- **Đặc điểm kỹ thuật:** Sử dụng định dạng gói tin `.rpm` và trình quản lý gói `YUM` hoặc `DNF`.
- **Các đại diện tiêu biểu:**
    - **Fedora:** Đóng vai trò là nền tảng thử nghiệm các công nghệ mới cho Red Hat Enterprise Linux. Fedora ưu tiên tính cập nhật và đổi mới công nghệ.
    - **Red Hat Enterprise Linux (RHEL):** Bản phân phối thương mại, cung cấp sự ổn định dài hạn và hỗ trợ kỹ thuật chuyên nghiệp cho doanh nghiệp.
    - **CentOS Stream / Rocky Linux:** Các bản phân phối mã nguồn mở tương thích nhị phân với RHEL. Trong đó, Rocky Linux ra đời nhằm thay thế vai trò của CentOS cũ (trước khi chuyển sang mô hình Stream), phục vụ nhu cầu máy chủ doanh nghiệp miễn phí.

### 3.3. Nhánh Arch (Arch-based)

Nhánh Arch Linux tuân thủ triết lý thiết kế tối giản (KISS principle) và trao quyền kiểm soát hoàn toàn cho người dùng (user-centric).

- **Đặc điểm kỹ thuật:** Sử dụng trình quản lý gói `pacman` và áp dụng mô hình phát hành cuốn chiếu (Rolling Release) - nghĩa là hệ thống được cập nhật liên tục thay vì theo các phiên bản cố định.
- **Các đại diện tiêu biểu:**
    - **Arch Linux:** Yêu cầu người dùng có kiến thức chuyên sâu để cài đặt và cấu hình thủ công từ giao diện dòng lệnh (CLI).
    - **Manjaro:** Là bản phân phối dựa trên Arch nhưng được tích hợp sẵn trình cài đặt đồ họa và các kho phần mềm được kiểm thử kỹ hơn, giúp người dùng phổ thông tiếp cận được sức mạnh của Arch Linux.


Ngoài những họ chính ra thì còn rất nhiều distro mà mình chưa nghe qua tên bao giờ, nếu cảm thấy thích làm việc với hệ điều hành thì bạn cũng có thể tự xây dựng cho bản thân một cái. 

Riêng mình thì khỏi=)))
Mình lười lắm xD

![[Pasted image 20251222001122.png | center]]