# Buổi 02: Git & JavaScript Basic 
## 1. Git 
**Git >< GitHub** 
- Git 
    + phần mềm, cài trên máy 
    + command line tool
    + công cụ quản lý phiên bản, đưa file vào Git repository
    + có tính năng của version control system 
- Github 
    + dịch vụ web, host trên website 
    + công cụ có giao diện 
    + là nơi để upload git repository lên 
    + Có các tính năng của Version Control System & một số tính năng khác (GitHub Actions, GitHub, Co-pilot)

**Git three-states** 
- Working directory: các file mới || file có thay đổi 
- Staging area: các file đưa vào vùng chuẩn bị commit (tạo ra các version)
- Repository: commit version 

**Git cấu hình**
- ```git config --global user.name/email ""``` config cho toàn bộ repo trên device đó 
- ```git config user.name/email ""``` config cho từng repo tại terminal của repo đó
- ```git config --list``` hiển thị toàn bộ danh sách các config
- ```git status``` xem trạng thái file 
    + xanh: staging 
    + đỏ: working dir 
- ```git log``` check commit list 

**Commit convention**
- ``` <type>: <short_description>```
    + ```chore```: sửa nhỏ lẻ, chính tả, xóa file không dùng tới,...
    + ```feat```: thêm tính năng mới, test case mới
    + ```fix```: sửa lỗi 1 test trước đó
## 2. JavaScript - Ngôn ngữ lập trình 

**JS HelloWorld**
-  ```console.log("Hello World!");```
-  run command ```node tên file/ đường dẫn file```

**JS comment**
- ```//``` thêm vào trc đoạn code muốn comment 
- ```/*  */``` comment nhiều dòng

**JS Biến/ Hằng**
- Biến: thay đổi được
    - ```let <tên biến> = <giá trị>;```
- Hằng: ko thay đổi được (keyword: const)
    - ```<từ khoá> <tên hằng> = <giá trị>```
- Khi nào dùng? 
    + dùng ```const``` khi mặc định 
    + dùng ```let``` khi cần gán 

**JS Variables**
- Một biến/ hằng luôn có kiểu dữ liệu 
- Trong JavaScript, có 8 kiểu dữ liệu, chia làm 2 nhóm chính:
    + **Kiểu nguyên thuỷ (primitive types)**: Number, String, Boolean, Undefined, Null, Symbol, BigInt
    + **Kiểu tham chiếu (reference types)**: Object
- Muốn biết biến có kiểu dữ liệu gì ```typeof <variable> ```

**Toán tử so sánh**
- ```== , ===``` so sánh bằng 
- ```!``` so sánh ko bằng 
- ```<, >, <=, >=``` nhỏ hơn, lớn hơn 

**Toán tử logic**
- ```&&``` AND 
- ```||``` OR 

**Toán tử 1 ngôi**
- Prefix: toán tử nằm ở phía trước - tăng trước, trả về sau: ```++x, --x```
- Postfix: toán tử nằm ở phía sau - trả về trước, tăng sau: ```x++, x--```

**Toán tử toán học** 
- ```+, -, *, /```: cộng, trừ, nhân, chia




