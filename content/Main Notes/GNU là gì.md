
Hồi xưa lúc học lập trình thi đấu, mình thường phải cài compiler và rất hay bắt gặp tên của ba trình biên dịch sau đây:
- `GCC`
- `Clang`
- `MinGW`
Trong đó mỗi khi cài `GCC` và `MinGW`, mình luôn để ý thấy có tiền tố GNU phía trước ở các file cài đặt. Bên cạnh đó mỗi khi setup hoặc có vấn đề gì đó với debugger, mình luôn nhận được thông báo là lúc nào cũng có từ `GDB`. 

Lúc đấy thú thật mình cũng chả hiểu mấy cái này là gì lắm, nhưng cho tới khi lên đại học, hiểu hơn về môi trường, nghịch linux, đọc và xem nhiều tài liệu thì minh mới biết: Chúng đều là những sản phẩm của một dự án mang tên GNU.

## 1. Bối cảnh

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

1. **GNU Compiler Collection (GCC):** Trình biên dịch (ban đầu chỉ biên dịch cho C, về sau được mở rộng ra thành collection)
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



## 2. Các thành phần chính trong GNU

Trong mục này, chúng ta sẽ đi qua tìm hiểu xem các thành phần chính trong GNU gồm những gì và nó đóng vai trò gì.

### 2.1 GNU Compiler Collection (GNU)

Ban đầu, các trình biên dịch thời đó đều có bản quyền đắt đỏ và bị khóa mã nguồn. Richard Stallman cần một trình biên dịch miễn phí để có thể tạo ra các phần mềm miễn phí khác (khái niệm "bootstrapping" - dùng công cụ để tạo ra công cụ). Ban đầu nó tên là _GNU C Compiler_ (chỉ hỗ trợ C), nhưng sau đó mở rộng quá nhanh nên đổi tên thành _Collection_.

GCC là trái tim của việc phát triển phần mềm mã nguồn mở. Nó dịch mã nguồn (high-level) sang mã máy (low-level). Nó không chỉ dịch mà còn tối ưu hóa mã để chạy nhanh hơn trên từng loại CPU cụ thể.

### 2.2 GNU Core Utilities (coreutils)

Khi sử dụng Unix, người dùng cần các lệnh cơ bản để thao tác như xem file, copy, xóa. Dự án GNU cần viết lại toàn bộ các công cụ này từ đầu để không dính líu đến bản quyền của Unix gốc (vốn thuộc sở hữu của tập đoàn AT&T). Coreutils thực chất là sự sáp nhập của 3 gói cũ: _fileutils_ (quản lý file), _textutils_ (xử lý văn bản), và _shellutils_ (tiện ích shell). Đây là "ngôn ngữ" giao tiếp hàng ngày của quản trị viên hệ thống. Bao gồm các lệnh kinh điển: `ls` (liệt kê), `cp` (copy), `rm` (xóa), `cat` (xem nội dung), `chmod` (phân quyền) (`kill`, `whoami`... và còn rất nhiều nữa), chúng tuân thủ triết lý Unix: "Làm một việc và làm thật tốt". 

### 2.3 GNU Debugger (GDB)

Viết code xong thì chắc chắn sẽ có bug rồi. Nếu không có công cụ gỡ lỗi mạnh mẽ và tự do, lập trình viên sẽ không thể kiểm soát phần mềm mình viết ra. GDB ra đời để đảm bảo "quyền tự do nghiên cứu cách chương trình hoạt động" - một trong 4 quyền tự do cốt lõi của phần mềm nguồn mở. Nó bao gồm các chức năng:
- Cho phép dừng chương trình tại một dòng code bất kỳ (breakpoint).
- Soi từng ô nhớ (memory inspection), xem giá trị biến đang thay đổi thế nào khi chạy.
- Phân tích "Core dump" (file ghi lại trạng thái khi phần mềm bị crash) để tìm nguyên nhân sập hệ thống.

### 2.4 Bash (Bourne Again Shell)

Unix gốc sử dụng `sh` (được viết bởi Stephen Bourne). Khi dự án GNU cần một shell miễn phí thay thế, Brian Fox đã viết Bash. Tên gọi là một cách chơi chữ: "Bourne Again" (đồng âm với "Born Again" - tái sinh), hàm ý là sự tái sinh của Bourne shell dưới dạng phần mềm tự do. `bassh` đóng vai trò là thông dịch viên giữa người dùng và nhân hệ điều hành (Kernel).

### 2.5 GNU Binutils (Binary Utilities)

Có trình biên dịch (GCC) là chưa đủ. Bạn cần các công cụ để xử lý các file nhị phân (binary) sau khi biên dịch (file .o, file thực thi), do đó Binutils và GCC thường đi đôi với nhau, tạo thành "GNU Toolchain". Một số thành phần chủ yếu:
- **`ld` (Linker):** Sau khi GCC dịch từng file code lẻ tẻ (.c) thành file đối tượng (.o), `ld` sẽ liên kết chúng lại với nhau và với các thư viện hệ thống để tạo thành một file chạy được (.exe trên Windows hoặc ELF trên Linux).
- **`as` (Assembler):** Dịch hợp ngữ (Assembly) sang mã máy.
- **`strip`, `objdump`:** Giúp giảm dung lượng file hoặc "mổ xẻ" file nhị phân để xem mã assembly bên trong (reverse engineering).

### 2.6 GNU C Library

 Kernel cung cấp các system calls rất thô sơ và phức tạp để thao tác phần cứng, mà muốn code chạy được thì bạn phải gọi system calls liên tục, làm cho việc code trở nên rất nhức đầu. Glibc bọc các system calls này thành các hàm API dễ sử dụng hơn cho lập trình viên (ví dụ: `open`, `read`, `write`, `malloc`, `printf`). Do vậy `glibc` đóng vai trò như một lớp trung gian để giao tiếp với kernel, giúp việc lập trình trở nên dễ dàng hơn
 
### 2.7 Emacs

Emacs là một trình soạn thảo văn bản mã nguồn mở, mạnh mẽ và linh hoạt, được phát triển từ những năm 1970. Nó không chỉ dùng để chỉnh sửa code mà còn có thể mở rộng để làm nhiều việc khác như quản lý file, duyệt web, chơi game, hoặc thậm chí quản lý email. Emacs được viết chủ yếu bằng Lisp, cho phép người dùng tùy chỉnh hầu như mọi thứ qua các script. Người ta nói đùa rằng "Emacs là một hệ điều hành tuyệt vời, chỉ thiếu mỗi cái text editor tốt".

Mình thì thích VSCode hơn vì nó đẹp, trực quan, nhiều plugin. Với cả mình dùng cũng quen rồi:D
### 2.8 GNU desktop (GNOME)

Môi trường desktop (Desktop Environment, viết tắt là DE) là lớp giao diện đồ họa (GUI) trên hệ điều hành, giúp người dùng tương tác với máy tính một cách trực quan thay vì chỉ dùng lệnh văn bản. Nó bao gồm các yếu tố như:
- **Trình quản lý cửa sổ (Window Manager):** Chịu trách nhiệm vẽ cái khung cửa sổ, nút phóng to/thu nhỏ, và sắp xếp các cửa sổ chồng lên nhau (Trong GNOME, cái này tên là _Mutter_).
- **Không gian làm việc (Workspace):** Thanh Taskbar, Menu ứng dụng (nơi bạn bấm nút Start/Activities), hình nền, khay hệ thống (đồng hồ, pin).
- **Bộ ứng dụng cốt lõi:** Để được gọi là một "Môi trường", nó phải đi kèm sẵn các app "chính chủ" để bạn dùng luôn mà không cần cài thêm, ví dụ:
    - Trình duyệt file (Files/Nautilus)
    - Trình xem ảnh (Eye of GNOME)
    - Trình gõ lệnh (GNOME Terminal)
    - Trình cài đặt (Settings)

## 3. Hiện tại và tương lai

GNU đã và vẫn đang là ngọn hải đăng dẫn lối cho tư duy tự do trong phần mềm, nơi người dùng phải được tự do thực thi, nghiên cứu sửa đổi, chia sẻ và đóng góp. GNU GCC và các sản phẩm của dự án cho tới giờ vẫn là một người khổng lồ trong thế giới phần mềm. 

Tương lai, có thể Rust (ngôn ngữ lập trình) sẽ thay thế C++ với vai trò ngôn ngữ lập trình trái tim của linux: kernel, nhưng đó chỉ là sự thay đổi về mặt công cụ. Cộng đồng vẫn tiếp tục gìn giữ và phát triển dựa trên tinh thần của GNU và tiếp tục duy trì vị thế của mình như một pháo đài bất hoại cho tư duy *Free software* của Stallman.