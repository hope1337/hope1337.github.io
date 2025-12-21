
Nếu bạn muốn làm nghiên cứu về Machine Learning thì tin mình đi, Ubuntu là lựa chọn sáng suốt, vì sao ư?
1. Hầu hết các nghiên cứu về Machine Learning và Deep Learning đều được setup môi trường trên Linux hoặc Debian-based, bạn mà dùng Window thì cài environment thôi nó conflict cũng ná thở rồi:D
2. Code Python chạy nhanh hơn trên Ubuntu (so với Window)
3. Window update

Bạn có thể chọn sử dụng hoàn toàn Ubuntu luôn cũng được, cơ mà có vài lí do khiến mình phải dính với Window có lẽ là một lúc rất lâu nữa (sound driver laptop của mình không hoạt động được trên Ubuntu, mình cần Word soạn vài tài liệu ...). Và nếu bạn vì lí do gì đó mà vẫn muốn dùng Ubuntu nhưng muốn không xóa hẳn Window đi thì hôm nay để mình chỉ bạn cách cài đặt Ubuntu song song với Window nhé!

==Prerequistes==:
1. Một phân vùng ổ cứng còn trống 
2. Một USB tầm 8GB

Những bước cài đặt bên dưới nó đơn thuần là nhớ rồi làm theo, mình cũng thuộc lòng y vậy (mình nghịch hỏng environment, cài đi cài lại chục lần rồi) nên cũng không biết giải thích gì mấy, mọi người cứ làm theo và đừng hỏi mình gì nhé

Minh khong biet dau :X

## 1. Chuẩn bị USB 

**Bước 1:** Bạn hãy vào app disk management trên Window, chọn một ổ đĩa không dùng, format và erase ổ đĩa đó để tạo phân vùng trống để cài Ubuntu vào.

![[Untitled.png | center]]

Như hình trên, `Disk 0` đang là ổ cứng `NVme` của mình, trong đó có nhiều phân vùng khác nhau, hãy chọn phân vùng (ổ đĩa) mà bạn muốn cài đặt (click chuột phải vào chỗ giống như mình khoanh đỏ) và bấm delete volume.

**Bước 2:** Tải file `.iso` của Ubuntu 24.04 LTS tại [đây](https://ubuntu.com/download/desktop), lưu tạm vào đâu đó để tí nữa dùng.

**Bước 3:** Tải rufus về, bật lên nó sẽ có giao diện kiểu như này:

![[Pasted image 20251222003131.png | center]]

Bạn chỉ cần làm 2 việc:
1. Chỗ "Device", chọn đúng USB của bạn
2. Chỗ "Boot selection", chọn file `.iso` mà bạn vừa tải lúc nãy
Lúc này nút "Start" ở phía bên dưới cuối đã sáng lên, bấm vào và đợi nó chạy xong là OK, lúc này USB của bạn đã sẵn sàng để dùng làm bộ cài Ubuntu rồi đó.
### 2. Boot vào USB

Ở bước này, bạn cần hiểu nôm na thế này: Lúc bạn mở máy lên, máy tính tự động tìm hệ điều hành Window trên máy bạn (cái nằm trong ổ cứng của máy) và hành vi này là mặc định. Tuy nhiên bước ở trên ta lại cài Ubuntu vào USB và do đó ta muốn bảo với PC của ta rằng: "Ê, hãy tìm trong USB trước". Muốn làm được điều này ta phải vào một thứ gọi là BIOS, thay đổi thứ tự ưu tiên thiết bị mà nó sẽ tìm hệ điều hành (hay còn gọi là boot). 

Phần này thì mình không hướng dẫn cụ thể được do phụ thuộc vào nhà sản xuất motherboard của bạn mà giao diện, cách làm và các phím tắt sẽ khác nhau. Mình sẽ nêu sơ lược các bước, còn lại các bạn có thể chụp màn hình mục này, cung cấp model PC của bạn cho AI chat bot và nhờ tụi nó hướng dẫn (hoặc kêu tụi nó tìm hẳn 1 video tutorial cho dễ hình dung). Các bước gồm:

**Bước 1**: Vào BIOS
**Bước 2**: Thay đổi thứ tự boot sao cho device USB là thứ được tìm đầu tiên
**Bước 3**: Reset máy và nó sẽ tự tìm vào USB trước

Nhớ là xuyên suốt quá trình, bạn phải cắm USB và không rút ra.

## 3. Cài đặt

Sau khi reset máy, bạn sẽ thấy 1 màn hình đen hiển thị ra trông như thế bên dưới, dùng phím mũi tên điều hướng và chọn Try or Install Ubuntu (nhấn Enter).
![[FrPDiFVo.png]]
Đợi một tí rồi màn hình cài đặt sẽ hiển thị ra.

Các tab trước khá đơn giản, chỉ cần chọn option rồi bấm Next là được, tới tab này thì bạn nhớ chọn Install Ubuntu rồi Next tiếp.

![[Pasted image 20251222005145.png]]


Tiếp đến nó sẽ hỏi bạn muốn cài đặt các app mặc định như thế nào, hãy chọn Default cho lẹ.

![[Pasted image 20251222005304.png]]

Tiếp theo, tick vào cả hai tùy chọn, nó sẽ tải cho bạn các driver và một vài phần mềm hỗ trợ kèm theo.
![[Pasted image 20251222005411.png]]

Tiếp đến (rất quan trọng), hãy tích vào mục Manual vì ta đang muốn dual boot.
![[Pasted image 20251222005507.png]]


OK tới bước này có lẽ bạn sẽ muốn xem [video này](https://www.youtube.com/watch?v=aUbHiKVRAAw) cho nó trực quan, cơ mà nói tóm lại thì gồm 3 bước như sau:
**Bước 1**: tạo phân vùng EPS, đây là nơi lưu các tệp tin khởi động của hệ thống (mình cũng đếch biết là gì đâu nhưng mà hiểu vậy đi), nó cần ít nhất là 100Mb, tui để 500Mb, và định dạng là VFAT.
**Bước 2:** tạo phân vùng Swap, tầm 8GB là đủ.
**Bước 3:** Cuối cùng là phân vùng mount, dùng tất cả bộ nhớ còn lại của free space, à ở mục mount point nhớ gõ `/`.

Sau bước này thì còn lại là thiết lập một vài thông tin cá nhân của bạn. Sau đó đợi nó install nữa là xong rồi đó. Reset máy lại và tận hưởng thôi:D

---
### GRUB theme

Cái này là optional, nếu bạn không biết thì hãy bỏ qua

Lúc dual boot và bật máy lên, một màn hình đen kiểu như này:

![[oJR4c.jpg || center]]

Nó cho phép bạn chọn giữa boot vào Win hay boot vào Ubuntu, cơ mà nhìn nó cứ đơn giảm sao sao ấy nhỉ, hay là bạn muốn biến nó thành như này không?

![[image.png | center]]


**Bước 1**: Tải các theme ở [đây](https://www.gnome-look.org/browse?cat=109&ord=latest)

**Bước 2**: 
```shell
sudo mkdir /boot/grub/themes/
sudo tar -xvf [Your Installed Tar File].tar -C /boot/grub/themes/
```

**Bước 3**: Chỉnh sửa file `/etc/default/grub`. Tìm dòng "#GRUB_THEME"  và đổi nó thành "GRUB_THEME=/boot/grub/themes/[Your extracted theme folder]/theme.txt", nếu chưa có dòng này thì bạn append thêm vào cũng được.

**Bước 4**: Chạy`sudo update-grub`

Rồi reset máy và xem thay đổi thôi