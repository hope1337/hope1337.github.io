
Hồi xưa lúc học lập trình thi đấu, mình thường phải cài compiler và rất hay bắt gặp tên của ba trình biên dịch sau đây:
- `GCC`
- `Clang`
- `MinGW`
Trong đó mỗi khi cài `GCC` và `MinGW`, mình luôn để ý thấy có tiền tố GNU phía trước ở các file cài đặt. Bên cạnh đó mỗi khi setup hoặc có vấn đề gì đó với debugger, mình luôn nhận được thông báo là lúc nào cũng có từ `GDB`. 

Lúc đấy thú thật mình cũng chả hiểu mấy cái này là gì lắm, nhưng cho tới khi lên đại học, hiểu hơn về môi trường, nghịch linux, đọc và xem nhiều tài liệu thì minh mới biết: Chúng đều là những sản phẩm của một dự án mang tên GNU.

## Bối cảnh

Vào đầu những năm 1970, Phòng thí nghiệm Trí tuệ Nhân tạo (AI Lab) tại Viện Công nghệ Massachusetts (MIT) là thánh địa của tin học thế giới. Có một sinh viên trẻ tên là Richard Stallman gia nhập Lab vào năm 1971, bước vào một cộng đồng mà ông mô tả là có văn hóa chia sẻ mã nguồn "như chia sẻ công thức nấu ăn".

Hệ thống máy tính chủ lực tại đây là PDP-10 của Digital Equipment Corporation (DEC). Các hacker tại AI Lab không sử dụng phần mềm tiêu chuẩn của DEC mà tự viết một hệ điều hành riêng có tên là **ITS (Incompatible Timesharing System)**. Bối cảnh kỹ thuật lúc đó rất khác biệt: phần cứng cực kỳ đắt đỏ và khan hiếm, trong khi phần mềm chỉ được xem là công cụ đi kèm để phần cứng hoạt động. Do đó, không ai nghĩ đến việc giấu giếm mã nguồn. Nếu một lập trình viên tại Lab viết một trình điều khiển (driver) cho thiết bị mới, họ sẽ để mã nguồn đó trong thư mục công cộng để người khác có thể sửa lỗi hoặc cải tiến.   

Khái niệm "hacker" trong giai đoạn này mang ý nghĩa tích cực: đó là những người đam mê sự hoàn hảo kỹ thuật, thích khám phá giới hạn của hệ thống và tin rằng thông tin nên được tự do. Không có mật khẩu, không có quyền truy cập bị giới hạn. Khi Lab cài đặt hệ thống mật khẩu vào năm 1977, Stallman đã giải mã tất cả và gửi tin nhắn cho từng người dùng, khuyên họ nên đặt mật khẩu là chuỗi rỗng để duy trì sự mở cửa (được đề cập trong [wikipedia tiểu sử Richard Stallman](https://en.wikipedia.org/wiki/Richard_Stallman)và [bài phỏng vấn của ông](https://www.mondo2000.com/richard-stallman-last-true-hackers-mondo-2000-flashback-1989/)).


![[Pasted image 20251221063455.png | center]]
[Young Richard Stallman](https://www.youtube.com/watch?v=y1DFwtR755IT)

Đến năm 1980, trước đó AI Lab sử dụng một máy in Xerox cũ (XGP). Stallman và các đồng nghiệp đã sửa đổi mã nguồn của trình điều khiển máy in này để thêm các tính năng tiện ích: thông báo cho người dùng khi in xong và gửi cảnh báo toàn mạng khi máy in bị kẹt giấy. Điều này rất quan trọng vì máy in nằm ở tầng khác của tòa nhà; không ai muốn chạy xuống cầu thang chỉ để thấy máy in đang kẹt giấy.   

Năm 1980, Lab nhận được máy in laser mới hiện đại hơn: Xerox 9700. Stallman dự định cài đặt lại các tính năng thông báo cũ. Tuy nhiên, ông phát hiện ra rằng mã nguồn điều khiển máy in đã bị khóa và là tài sản độc quyền của Xerox. Ông không thể sửa đổi nó. Chuyện này khiến Stallman nhận ra sự độc quyền đang bó buộc người dùng khỏi sự tự do để nghiên cứu, sửa đổi và chia sẻ phần mềm. Anh ấy thấy xu hướng này đang ngày một gia tăng, tạo nên một mối đe dọa tới môi trường làm việc hợp tác đã tồn tại trong cộng đồng suốt hàng năm qua.

## Dự án GNU

Vào ngày 27 tháng 9 năm 1983, trên các nhóm tin `net.unix-wizards` và `net.usoft`, Richard Stallman gửi đi thông báo lịch sử: _"Free Unix!"_. Ông công bố dự án phát triển một hệ điều hành tương thích với Unix nhưng hoàn toàn miễn phí, mang tên **GNU**. ([Bản lưu trữ gốc trên Google Groups (net.unix-wizards)](https://groups.google.com/g/net.unix-wizards/c/8twfRPM79u0))

![[Heckert_GNU_white 1.svg | center]]
*Logo của GNU*

> UNIX là gì và tại sao lại là UNIX?

Đọc thêm [[UNIX là gì]]

Để quản lý dự án, nhận quyên góp và cung cấp cơ sở pháp lý, Stallman thành lập **Free Software Foundation (FSF)** vào tháng 10 năm 1985. FSF không hoạt động như một công ty phần mềm thông thường mà như một tổ chức từ thiện, thuê các lập trình viên để viết các thành phần còn thiếu của GNU.

> Phát triển một hệ điều hành tức là phát triển cái gì?

Để một hệ điều hành hoạt động được, nó không chỉ là một chương trình đơn lẻ mà là một **tập hợp các công cụ**. Richard Stallman và dự án GNU đã phải viết lại từ đầu rất nhiều thành phần để thay thế cho UNIX, một số có thể kể đến như:

1. **GNU Compiler Collection (GCC):** Trình biên dịch (ban đầu là C, về sau được mở rộng ra thành collection)
2. **GNU C Library (glibc):** Giao diện lập trình ứng dụng (API) kết nối với hạt nhân.
3. **GNU Binutils:** Bộ công cụ xử lý tệp nhị phân (assembler, linker).
4. **GNU Debugger (GDB):** Công cụ kiểm soát và sửa lỗi.
5. **Bash (Shell):** Môi trường tương tác dòng lệnh.
6. **GNU Coreutils:** Các tiện ích thao tác hệ thống cơ bản.
7. **GNU Emacs:** Môi trường soạn thảo và lập trình khả trình.
8. **GNOME:** Môi trường desktop và giao diện đồ họa.

Cho tới nay, các thành quả của dự án GNU đã góp phần không nhỏ vào việc định hình thế giới phần mềm mà chúng ta có ngày nay, ảnh hưởng sâu rộng của GNU là minh chứng không thể chối cãi được cho ý chí tự do của Stallman (respect him:D). Một số thành tựu của GNU có thể được kể đến như:
1. **Bộ công cụ GNU (GNU Toolchain):** Các thành phần như **GCC** (GNU Compiler Collection), **GDB** (GNU Debugger) và **glibc** (GNU C Library) là những nền tảng để xây dựng nên hầu hết phần mềm thế giới hiện nay, bao gồm cả nhân Linux và các hệ thống nhúng (embedded systems).
2. **GNU Coreutils:** Bao gồm các lệnh cơ bản mà mọi kỹ sư hệ thống sử dụng hàng ngày (ls, cp, mv, cat, v.v.).
3. **Linux**: Nhớ hệ điều hành Linux chứ? Nó là GNU gắn thêm nhân của Linus vào đấy
4. **Giấy phép GNU GPL**: Thành quả lớn nhất của GNU không nằm ở mã code, mà ở giấy phép **GNU General Public License (GPL)**. Đây là "hiến pháp" của thế giới mã nguồn mở, đảm bảo phần mềm luôn tự do. GPL đã bảo vệ hàng triệu dự án khỏi việc bị biến thành phần mềm độc quyền. Nó là nền tảng cho sự thành công của Linux, WordPress, và nhiều công nghệ Web hiện nay.



## Các thành phần chính trong GNU

Trong mục này, chúng ta sẽ đi qua tìm hiểu xem các thành phần chính trong GNU gồm những gì và nó đóng vai trò gì.