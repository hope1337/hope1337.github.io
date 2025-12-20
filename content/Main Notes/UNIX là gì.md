Trong quá trình tìm hiểu về [[Linux]], mình có thấy người ta nhắc rất nhiều về UNIX. Vậy UNIX là gì? Nó có liên quan gì tới Linux? Cùng mình tìm hiểu nhé.

## 1. Bối cảnh

Quay về thập niên 1960, máy tính khi ấy không phải là thứ chúng ta thường hay được thấy ngày nay, chúng đơn thuần chỉ là những cỗ máy dùng để tính toán không hơn không kém: không giao diện người dùng, không hệ điều hành xịn xò, chỉ đơn giản là một cái máy dùng để chạy code mà thôi. 

Hơn nữa khi ấy giá của những cỗ máy này đắt kinh khủng khiếp, lấy ví dụ về [PDP-7](https://gunkies.org/wiki/PDP-7) một "minicomputer" được cho là có giá thành rẻ thì vào thời đixểm đó cũng có giá 72 nghìn đô! 

![[375px-Pdp7-oslo-2005.jpeg | center]]
*PDP-7 được xem là cheap và powerful vào thời điểm được ra mắt*

Do tính đắt đỏ ấy mà người ta phải tận dụng nguồn tài nguyên này từng chút một. Các lập trình viên khi ấy không được trực tiếp ngồi trên máy mà gõ code rồi run đâu các bạn, họ viết mã lệnh lên giấy, chuyển sang những tấm thẻ đục lỗ gọi là *punched cards*, như kiểu mã hóa code thành một ngôn ngữ vậy, và đưa xấp thẻ đó cho một người vận hành máy tính (operator). Sau khi lập trình xong thì code không được thực thi ngay mà các cards này phải được **sắp xếp theo đúng trình tự** và được đưa vào một máy đọc để chuyển các lỗ này thành code thực thi trên máy tính. Và tất nhiên quá trình này rất tốn thời gian, dễ xảy ra sai sót. Thử tưởng tượng trong lúc vác đống cards đi run mà bạn lỡ làm rớt và chúng lộn xộn lên xem? Hay bạn tối đó, vừa code xong thì sáng hôm sau khi đợi cả trăm code của các đồng nghiệp khác run xong thì tới lượt bạn nhận được tin tức là: code của anh thiếu một dấu chấm phẩy! Cảm giác sẽ như thế nào nhỉ? Khó tả lắm:D.

![[woman-and-ibm-cards.jpg | center]]
*Người phụ nữ bên cạnh 62,500 chiếc punched cards chỉ để lưu trữ instruction cho một chương trình nặng chỉ 5MB, [nguồn](https://craigball.net/2019/04/20/storage-media-long-past-herman-hollerith/)*

## 2. 1964 - 1969: Dự án MULTICS

Vào năm 1964, nhận thấy được những khó khăn tồn tại ở thời điểm đó, một nhóm các nhà khoa học tại Bell Labs của AT&T, Viện Công nghệ Massachusetts (MIT) và General Electric (GE) đã tập hợp với nhau và khởi động dự án **Multiplexed Information and Computing Service** (Multics) mang tầm nhìn to lớn: tạo ra một tiện ích **time-sharing, multi-user**, giúp người dùng có thể dùng terminal mà code trực tiếp trực tiếp trên thiết bị của họ, sau đó gửi thông tin để tính toán trên máy tính, chia sẻ tài nguyên với nhau thay vì phải code bằng đống punched cards kia. Nhóm phát triển dự án này dựa trên máy GE-635 mainframe được tài trợ bởi GE với mục đích phát triển sản phẩm phần mềm thương mại cho họ.

![[ge635-2x.jpg | center]]
*[GE-635 mainframe](https://www.multicians.org/ge635.html)*

Nói qua một chút về các tổ chức này:
- AT&T: tập đoàn viễn thông khổng lồ của Mỹ
- Bell Labs: bộ phận nghiên cứu trực thuộc AT&T
- MIT: trường đại học công nghệ danh giá nhất thế giới 
- GE: Tập đoàn công nghiệp đa ngành

Tuy nhiên do quá tham vọng, dự án đã trở nên cực kì phức tạp. Multics tồn tại các vấn đề cốt lõi sau đây:
- **Sự phức tạp quá mức**: Mutlics muốn làm quá nhiều việc cùng một lúc.
- **[Vấn đề tổ chức](https://www.tuhs.org/Mirror/Hauben/unix-Part_I.html)**: Với ba tổ chức lớn cùng tham gia, mục tiêu của họ thường xuyên xung đột. Bell Labs muốn công cụ nghiên cứu, GE muốn bán máy mainframe, và MIT muốn tiến bộ học thuật.

Đến năm 1969, do số tiền lớn đã đổ vào dự án này nhưng không thấy được kết quả, ban lãnh đạo Bell Labs đã quyết định rút khỏi dự án, ít lâu sau đó thì GE quyết định rời khỏi thị trường máy tính.

## 3. 1969-1971: Sự ra đời của UNIX trên PDP-7

Tuy vậy, vẫn còn đó một nhóm các nhà khoa học tại Bell Labs tiếp tục làm việc với dự án này (code bằng multics xong thì ai mà lại muốn quay về đống thẻ đục lỗ kia đúng không:D). Một trong những giai thoại thú vị nhất và mang tính biểu tượng nhất về nguồn gốc của UNIX là việc nó không bắt đầu như một dự án hệ điều hành nghiêm túc, mà bắt nguồn từ nhu cầu chơi game. Ken Thompson đã viết một trò chơi tên là "Space Travel" mô phỏng chuyển động của các hành tinh trong hệ mặt trời. Trò chơi này ban đầu chạy trên máy mainframe GE-635 (sử dụng hệ điều hành GECOS), nhưng chi phí chạy máy quá đắt (khoảng 75 USD cho mỗi lần chơi) và hiệu năng điều khiển con tàu rất giật cục.

![[Pasted image 20251221002413.png]]
[5 nhà khoa học tại Bell Labs](https://www.youtube.com/watch?v=HADp3emVABg&t=302s)

Thompson tìm thấy một chiếc máy tính minicomputer PDP-7 cũ kỹ, ít được sử dụng tại Bell Labs. Chiếc máy này có cấu hình cực kỳ khiêm tốn: bộ nhớ chỉ khoảng 8K từ (18-bit words). Để chơi được Space Travel trên PDP-7, Thompson không chỉ phải viết lại trò chơi mà còn phải viết các công cụ hỗ trợ để quản lý phần cứng, hiển thị đồ họa và xử lý tệp tin. Chính những công cụ hỗ trợ này đã trở thành hạt nhân của UNIX. Việc buộc phải làm việc trên một chiếc máy tính yếu như PDP-7 đã định hình triết lý thiết kế của UNIX: **Sự tinh giản tối đa**. Không có tài nguyên cho sự phức tạp của Multics, mọi thứ phải nhỏ gọn, hiệu quả và trực diện.

Trong suốt mùa hè năm 1969, tận dụng lúc vợ con đi vắng, Ken Thompson đã dành trọn vẹn thời gian để viết nên "hệ sinh thái" cho chiếc PDP-7 này. Ông nhận ra rằng những công cụ ông đang viết không chỉ phục vụ cho trò chơi, mà chính là nền móng của một hệ điều hành đa năng. Chỉ trong vài tuần, ba thành phần cốt lõi đã ra đời:

1. **Hệ thống tệp tin (File System):** Để lưu trữ dữ liệu.
2. **Bộ lập lịch tiến trình (Process Scheduler):** Để điều khiển tác vụ.
3. **Trình thông dịch lệnh (Shell):** Để tương tác với máy.

Khi ba mảnh ghép này kết hợp lại, một hệ điều hành mới chính thức hình thành. Ban đầu nó chưa có tên, nhưng chính sự nhỏ gọn và khả năng hoạt động độc lập trên phần cứng yếu đã bắt đầu cho sự ra đời của một huyền thoại: **UNIX**. Cái tên **UNIX** (ban đầu là Unics) được đề xuất bởi Peter Neumann hoặc Brian Kernighan (tùy theo nguồn), như một cách chơi chữ đối lập với Multics:

- **Multics:** Multiplexed Information and Computing Service (Dịch vụ Thông tin và Tính toán Đa luồng).
- **Unics:** Uniplexed Information and Computing Service (Dịch vụ Thông tin và Tính toán Đơn luồng).

Hàm ý ở đây rất rõ ràng: UNIX từ chối sự phức tạp của Multics để tập trung làm tốt một việc. Thậm chí có ý kiến cho rằng cái tên này phát âm giống "Eunuchs" (thái giám), ám chỉ đây là một phiên bản "bị thiến" (loại bỏ chức năng) của Multics.   

**Đổi mới quan trọng: Hệ thống tệp (File System)** Một trong những đóng góp lớn của giai đoạn này là cấu trúc hệ thống tệp. Trên Multics và các hệ thống trước đó, tệp tin có cấu trúc rất phức tạp (có loại dành cho dữ liệu, loại cho mã nguồn, loại cho văn bản có định dạng, v.v.). Thompson và Ritchie đã đơn giản hóa triệt để: **Mọi tệp tin chỉ là một luồng byte (stream of bytes)**. Hệ điều hành không quan tâm nội dung bên trong là gì, đó là việc của ứng dụng. Đồng thời, họ giới thiệu khái niệm **"Mọi thứ đều là tệp" (Everything is a file)**. Bàn phím, màn hình, máy in đều được đại diện bằng các tệp tin đặc biệt trong hệ thống tệp. Điều này cho phép lập trình viên sử dụng cùng một bộ công cụ (đọc, ghi) cho cả tệp tin trên đĩa và thiết bị ngoại vi, giảm thiểu đáng kể sự phức tạp của việc viết driver.

## 4. 1971-1973: Cuộc Cách mạng Ngôn ngữ C và Sự Di động hóa

Vào đầu thập niên 1970, DEC giới thiệu dòng máy **PDP-11**. Đây là dòng máy tính thành công rực rỡ với kiến trúc 16-bit. Mặc dù trước đó đã nhiều lần đề xuất Nhóm nghiên cứu UNIX tại Bell Labs đã thuyết phục ban lãnh đạo mua máy PDP-11 với lời hứa tạo ra một hệ thống soạn thảo văn bản để phục vụ bộ phận bằng sáng chế (Patent Department) của công ty.

![[Pdp-11-40.jpg | center]]
[PDP-11](https://en.wikipedia.org/wiki/PDP-11)

Tuy nhiên, việc chuyển hệ điều hành từ PDP-7 sang PDP-11 đặt ra một vấn đề nan giải: **Viết lại mã nguồn**. Thời đó, hệ điều hành được viết bằng hợp ngữ (Assembly Language) đặc thù cho từng loại vi xử lý. Mỗi khi đổi máy, toàn bộ hệ điều hành phải viết lại từ con số không. Điều này khiến phần mềm bị trói chặt vào phần cứng.   

Ken Thompson ban đầu thử tạo ra ngôn ngữ **B** để viết hệ thống, nhưng B là ngôn ngữ không định kiểu (typeless) và hoạt động kém hiệu quả trên kiến trúc PDP-11 vốn dựa trên byte (byte-oriented).   

### 4.1 Sự ra đời của Ngôn ngữ C và Mối liên hệ với PDP-11

Dennis Ritchie đã cải tiến ngôn ngữ B để tạo ra ngôn ngữ **C**. C là một sự cân bằng tuyệt diệu: nó đủ cao cấp để cung cấp cấu trúc dữ liệu, vòng lặp, và tính trừu tượng, nhưng cũng đủ thấp cấp để thao tác trực tiếp với bộ nhớ và thanh ghi.   

**Tác động của kiến trúc PDP-11 lên C:** Nhiều tính năng của ngôn ngữ C phản ánh trực tiếp các đặc điểm phần cứng của PDP-11:
- **Byte Addressing:** PDP-11 là một trong những máy tính đầu tiên hỗ trợ đánh địa chỉ theo byte (thay vì theo từ - word). Điều này dẫn đến sự ra đời của kiểu dữ liệu `char` trong C và khả năng xử lý chuỗi ký tự linh hoạt.   
- **Auto-increment/decrement:** PDP-11 có chế độ địa chỉ phần cứng cho phép tự động tăng hoặc giảm con trỏ khi truy cập mảng. Điều này là nguồn gốc của các toán tử `++` và `--` nổi tiếng trong C. Ritchie đã thiết kế C để tận dụng tối đa các lệnh máy này, giúp mã C chạy nhanh gần bằng Assembly.   

Dễ dàng nhận thấy sự ra đời của C là một bước tiến quan trọng. Nếu chúng ta nhìn từ góc nhìn hiện đại, việc tồn tại một "trung gian" có thể port code chạy trên bất kì hệ máy nào thực sự là một công cụ rất mạnh. Do đó không nghi ngờ gì khi vào năm 1973, Thompson và Ritchie quyết định viết lại toàn bộ nhân (kernel) của UNIX bằng ngôn ngữ C. Vào thời điểm đó, đây là một ý tưởng điên rồ vì người ta tin rằng hệ điều hành phải được viết bằng Assembly để đảm bảo hiệu năng.   

**Kết quả:** UNIX trở thành hệ điều hành **di động (portable)** đầu tiên trên thế giới. Giờ đây, để đưa UNIX sang một máy tính mới, người ta chỉ cần viết trình biên dịch C cho máy đó và biên dịch lại mã nguồn UNIX (với một số chỉnh sửa nhỏ ở tầng thấp). Sự phụ thuộc vào phần cứng đã bị phá vỡ. Nếu không có bước đi này, UNIX có lẽ đã chết cùng với dòng máy PDP-11 (có port được qua máy khác đâu mà sống :D).

## 5. 1974-1983: System V và BSD

### 5.1. Thế độc quyền của AT&T và sắc lệnh năm 1956

Vào những năm 1940-1950, AT&T là một đế chế khổng lồ: họ sở hoặc lưới dây cáp toàn nước Mỹ, các công ty điện thoại, dây chuyền sản xuất mọi thứ từ điện thoại cho tới bóng đèn, các bằng sáng chế. Với lợi thế cực kì lớn này, Bộ Tư pháp Mỹ (DOJ) cảm thấy AT&T đang dùng lợi nhuận độc quyền từ mảng điện thoại để bóp chết sự cạnh tranh ở các mảng sản xuất thiết bị. Do đó - **Năm 1949:** [DOJ kiện AT&T vi phạm luật chống độc quyền (Antitrust)](https://law.justia.com/cases/federal/appellate-courts/F2/409/1377/120411/). **Mục tiêu của chính phủ:** Muốn xé lẻ AT&T, tách hoàn toàn mảng sản xuất (**Western Electric**) ra khỏi mảng dịch vụ mạng.

Sau 7 năm kiện tụng dai dẳng, AT&T và chính phủ Mỹ đạt được một thỏa thuận dàn xếp (Consent Decree). Nội dung của bản "hợp đồng" đó bao gồm:

- **AT&T được giữ lại tất cả:** Chính phủ đồng ý **KHÔNG** chia tách AT&T. Họ vẫn được giữ lại Western Electric và Bell Labs.
- **Đổi lại:**
    1. **Chỉ làm viễn thông:** AT&T chỉ được phép kinh doanh các dịch vụ "hàng vận chuyển chung" (common carrier communication services). Tức là chỉ được làm điện thoại, **CẤM** nhảy sang các ngành khác (như bán máy tính, bán phần mềm, bán đồ gia dụng) để tránh dùng tiền đè chết đối thủ.
    2. **Mở kho bằng sáng chế (Quan trọng nhất):** AT&T bắt buộc phải cấp phép (license) tất cả các bằng sáng chế của họ cho bất kỳ ai muốn dùng, với mức phí tượng trưng hoặc miễn phí.

### 5.2. Biến UNIX thành các bản phân phối lưu hành rộng rãi

Tại Berkeley (University of California, Berkeley), Ken Thompson (trong kỳ nghỉ phép năm 1975) đã mang UNIX đến và cài đặt lên hệ thống của trường. Một sinh viên cao học tên là **Bill Joy** (sau này là đồng sáng lập Sun Microsystems, tập đoàn công nghệ máy tính, sau này bị Oracle mua lại) đã trở thành linh hồn của sự phát triển UNIX tại đây.   

Bill Joy và nhóm CSRG (Computer Systems Research Group) tại Berkeley bắt đầu tung ra các bản phân phối phần mềm của riêng họ, gọi là **BSD** (Berkeley Software Distribution). Những đóng góp của BSD là nền tảng cho hệ điều hành hiện đại:

- **Trình soạn thảo vi:** Joy viết `vi` vì các trình soạn thảo cũ (như `ed`) quá khó dùng trên các terminal video mới.   
- **C Shell (csh):** Một shell mới với cú pháp giống C, hỗ trợ lịch sử lệnh và kiểm soát công việc (job control).
- **Bộ nhớ ảo (Virtual Memory):** Khi chuyển sang máy VAX-11/780, nhóm Berkeley đã thêm khả năng quản lý bộ nhớ ảo, cho phép chạy các chương trình lớn hơn bộ nhớ vật lý—điều mà bản UNIX gốc của Bell Labs chưa làm được.   

### 5.3. AT&T System V và Sự Thương mại hóa

Năm 1982, một vụ kiện chống độc quyền khác buộc AT&T phải chia tách, bị xé nhỏ thành các công ty con. Tuy nhiên nếu bạn còn nhớ sắc lệnh từ vụ kiện trước đó: họ được giải phóng khỏi sắc lệnh năm 1956 và được phép kinh doanh máy tính. Điều này đồng nghĩa với việc giấy phép UNIX sẽ không còn được mở nữa.

Nhận thấy mỏ vàng UNIX, AT&T nhanh chóng thương mại hóa nó. Họ phát hành **UNIX System V** vào năm 1983 và tuyên bố đây là tiêu chuẩn công nghiệp. Họ bắt đầu thu phí bản quyền cao và hạn chế quyền truy cập mã nguồn. Điều này dẫn đến sự phân hóa sâu sắc trong cộng đồng:

- **Phe System V (AT&T):** Hướng đến doanh nghiệp, ổn định, hỗ trợ chính hãng.
- **Phe BSD (Berkeley):** Hướng đến học thuật, nghiên cứu, tính năng mới và miễn phí (với giấy phép cởi mở).

==Một câu chuyên bên lền khác (mà cũng rất quan trong về mặt lịch sử)==: đó là vào năm 1980, bắt đầu từ một huyền thoại có tên là Richard Stallman làm việc tại Phòng thí nghiệm Trí tuệ nhân tạo (AI Lab) của MIT. Lúc đó, văn hóa "hacker" ở đây rất cởi mở: mọi người chia sẻ mã nguồn phần mềm, cùng nhau sửa lỗi và cải tiến hệ thống. Và trong Lab có một máy in cũ thường xuyên bị kẹt giấy.
Vì có mã nguồn của driver máy in, Stallman đã viết thêm một đoạn code nhỏ: khi máy in bị kẹt, nó sẽ gửi thông báo đến màn hình của mọi người. Ai rảnh sẽ chạy ra sửa ngay. Nhờ đó, công việc luôn trôi chảy.

Lab cũng có được tặng được Xerox tặng một chiếc máy in laser 9700 hiện đại hơn. Nhưng nó cũng hay bị kẹt giấy. Stallman muốn áp dụng giải pháp cũ (thêm tính năng thông báo kẹt giấy), cơ mà lần này, phần mềm điều khiển máy in là **mã nguồn đóng** (proprietary). Xerox không cung cấp mã nguồn, chỉ đưa file nhị phân (binary) mà đọc cái binary thì hết cứu:D. Ông nhận ra rằng nếu phần mềm tiếp tục bị đóng kín, người dùng sẽ mất quyền kiểm soát công cụ của chính mình, và cộng đồng lập trình viên sẽ bị chia rẽ. Từ đó dự án GNU rất nổi tiếng được ra đời (mình cũng sẽ làm một bài viết về dự án GNU này)

## 6. Cuộc chiến UNIX (The UNIX Wars)

Giai đoạn cuối thập niên 1980 chứng kiến một cuộc khủng hoảng xuất phát từ chính trong cộng đồng UNIX khi các lợi ích thương mại bắt đầu lấn át tính thống nhất kỹ thuật. Từ đó các phe phái khác nhau đã được hình hành mà nguyên nhân sâu xa là sự sợ hãi **Vendor Lock-in**:

- Năm 1987, AT&T và Sun Microsystems liên minh để hợp nhất System V và BSD thành một phiên bản chuẩn. Các đối thủ cạnh tranh như DEC, IBM, HP lo sợ rằng liên minh này sẽ ưu tiên phần cứng của Sun (chip SPARC) và đẩy họ ra rìa.   
- Để đáp trả, các hãng này thành lập **Open Software Foundation (OSF)** và phát triển hệ điều hành riêng là OSF/1 (dựa trên nhân Mach và AIX của IBM).
- Phe AT&T/Sun đáp lại bằng việc thành lập **UNIX International (UI)**.


Cuộc chiến không chỉ diễn ra ở tầng nhân (Kernel) mà còn lan sang giao diện đồ họa (GUI).

- **OpenLook:** Do Sun và AT&T phát triển. Có thiết kế thanh thoát, nút bấm bo tròn.
- **Motif:** Do OSF phát triển. Có thiết kế khối nổi 3D, mô phỏng giao diện của Microsoft Windows và IBM OS/2.   

![[Unix_timeline.en.svg.png | center]]
[UNIX wars](https://en.wikipedia.org/wiki/Unix_wars)

Lập trình viên bị kẹt ở giữa. Viết ứng dụng cho Motif thì khó chạy trên OpenLook và ngược lại. Sự phân mảnh API (Application Programming Interface) khiến việc phát triển phần mềm trên UNIX trở nên đắt đỏ và rủi ro.

**Hậu quả:** Trong khi cộng đồng UNIX bận rộn đấu đá, Microsoft đã âm thầm phát triển **Windows NT**. Windows NT cung cấp một giao diện thống nhất, chạy trên phần cứng PC giá rẻ, và hỗ trợ phần cứng phong phú. Khách hàng doanh nghiệp, mệt mỏi vì sự không tương thích giữa AIX, HP-UX, Solaris, đã bắt đầu chuyển sang Windows NT. Cuộc chiến UNIX đã dâng thị trường Desktop và Server tầm trung cho Microsoft.

Đấy xuất hiện trước mà lại bị mấy đứa em đá vào đầu cơ. Từ đây các bạn thấy rõ bài học của sự đoàn kết rồi chứ=)))))

## 7. Hồi kết

Nếu nhìn lại chặng đường hơn 50 năm phát triển, chúng ta có thể thấy lịch sử UNIX không chỉ là chuyện của các dòng lệnh, mà là cuộc đấu tranh sinh tồn giữa hai tư tưởng đối lập: **Đóng (Proprietary)** và **Mở (Free/Open)**. Lúc này chỉ còn rõ ràng hai nhánh đó là UNIX độc quyền và UNXI opensource mà thôi.
#### 7.1. Nhánh UNIX Độc quyền (Proprietary UNIX): "Những gã khổng lồ cô đơn"

Nhánh này bao gồm những cái tên lừng lẫy một thời như **System V (AT&T)**, **AIX (IBM)**, **HP-UX (HP)** hay **Solaris (Sun Microsystems)**. Từng được coi là tiêu chuẩn vàng cho doanh nghiệp, giờ đây số phận của chúng khá ảm đạm.

- **Trạng thái: Thoái trào.** Thực tế cho thấy, các hệ điều hành này đã đánh mất vị thế "nền tảng phổ quát". Chúng không còn là lựa chọn cho các dự án khởi nghiệp hay công nghệ mới. Hiện nay, chúng chủ yếu tồn tại dưới dạng các **hệ thống di sản (Legacy Systems)**-tức là những hệ thống cũ kỹ vận hành sâu trong lòng các ngân hàng, tập đoàn viễn thông hay cơ quan chính phủ, nơi mà chi phí thay thế quá lớn nên người ta buộc phải duy trì .
- **Nguyên nhân sụp đổ:** Sự thất bại này đến từ chính tư duy đóng. Việc phân mảnh tiêu chuẩn (mỗi ông lớn làm một kiểu), chi phí bản quyền đắt đỏ và rủi ro bị "khóa chân" (Vendor Lock-in) đã khiến giới công nghệ quay lưng lại với họ .


#### 7.2. Nhánh UNIX Tự do (Free/BSD & GNU)

Ngược lại với sự ảm đạm của phe độc quyền, nhánh UNIX phát triển dựa trên tinh thần chia sẻ (bắt nguồn từ văn hóa BSD tại Berkeley và tư tưởng của dự án GNU) lại đang có một sức sống mãnh liệt, dù đôi khi người dùng không hề nhận ra sự hiện diện của nó.

- **Trạng thái: phổ biến rộng rãi.** Thay vì cố gắng bán những chiếc hộp phần mềm đắt tiền, nhánh này đã len lỏi vào hạ tầng của thế giới số theo hai cách:
    
    - **Thành công rực rỡ trên thị trường tiêu dùng (Case Study: Apple):** Đây là ví dụ điển hình nhất cho sự thắng thế của kiến trúc UNIX. Apple đã khôn ngoan sử dụng nhân **Darwin** (một sự kết hợp giữa vi nhân Mach và BSD UNIX) để làm nền tảng cho macOS và iOS . Hàng tỷ người dùng iPhone và MacBook ngày nay đang tận hưởng sự ổn định và bảo mật của UNIX BSD dưới lớp giao diện bóng bẩy, chứng minh rằng UNIX hoàn toàn có thể thân thiện và thương mại hóa thành công .
    - **Trở thành xương sống của Internet (Hệ sinh thái Mở):** Ở tầng hạ tầng, các công cụ của dự án GNU và các nguyên lý cốt lõi của UNIX (như `chroot`, namespaces) đã tiến hóa thành công nghệ **Container** và **Điện toán đám mây (Cloud Computing)** . Gần như mọi giao dịch web, mọi dịch vụ streaming bạn sử dụng đều đang chạy trên nền tảng tư tưởng mà nhánh Tự do này đã dày công xây dựng.


## Lời kết

**Bài học rút ra**: Dù là ở đâu hay bất kì thứ gì thì **Đoàn kết luôn luôn là sức mạnh**. 

> Tại sao các sản phẩm mã nguồn mở lại gánh cả thế giới phần mềm còng lưng?

Đơn giản là vì sức mạnh của cộng đồng các devs là quá lớn. Các tập đoàn có thể rất giàu, rất mạnh, nhưng lúc nào cũng sẽ tốn rất nhiều tiền để đầu tư, phát triển và vì vậy họ sẽ có xu hướng chỉ muốn bảo vệ lợi ích của họ. Và nếu có một đối thủ đối đầu thì càng ngày các tiêu chuẩn sẽ lại càng trái ngược nhau, gây trở ngại rất lớn cho tiến trình phát triển chung. 

Qua những câu chuyện, giai thoại bên trên, mình rất quý trọng công sức của tất cả mọi người trước đó đã chung tay lại với nhau xây dựng nên thế giới công nghệ như ngày hôm nay mà mình được sống. Mình sinh ra quá trễ để khám phá thế giới, quá sớm để khám phá vũ trụ, nhưng có lẽ lại đúng lúc để được đắm chìm và dành trọn tình yêu cho máy tính và những vẻ đẹp ẩn sau nó mà chắc sẽ có nhiều người tin rằng nó nhạt nhẽo và phức tạp.

![[GRJw756bwAANKnz.jpg | center]]