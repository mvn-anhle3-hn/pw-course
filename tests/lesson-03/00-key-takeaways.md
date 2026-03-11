# Buổi 02: Git & JavaScript Basic (continue)

## 1. Git

### Git Undo

- Thay đổi commit khi commit sai:
  ` git commit --amend -m "message mới"`
- Un-stage từ Staging Area => Working Directory
  - Un-stage 1 file cụ thể:
    `git restore --staged <tên file>`
  - Un-stage all file:
    ` git restore --staged .`
- Un-commit từ Repository => Staging Area:
  `git reset --soft HEAD~1`
- Un-commit từ Repository => Working Directory:
  `git reset HEAD~1`

  **Note:** Commit đầu tiên ko thể bị reset. Muốn reset thì phải xoá thư mục và git init lại folder mới

### Git Branching

- Mục đích của tạo branch
  - Project như một dòng thời gian
  - Branch cho phép tạo ra dòng thời gian //
    - Phát triển tính năng mới mà ko ảnh hưởng tới code chạy ổn định
    - Làm việc độc lập
    - Nếu có vấn đề dễ dàng xử lý (xoá branch)
  - Bản chất ko phải copy là pointer đến 1 commit
- Command
  - Chỉ tạo nhánh, chưa chuyển sang: `git branch feature/project`
  - Chuyển sang nhánh vừa tạo: `git checkout <branch_name>`
  - Vừa tạo, vừa chuyển nhánh: `git checkout -b feature/project`
  - Xoá nhánh: `git branch -D <tên nhánh>`
    - Note: trước khi xoá, checkout nhánh khác
  - Đưa nhánh lên online (remote): `git push origin <tên_nhánh>`
  - Xoá nhánh trên online (remote): `git push -D origin <tên_nhánh>`

### Git Ignore

- Tại sao cần?
  - Một số file ko cần thiết đưa vào git repository (VD: file tạm thời, dependencies folder, ...)
- Command
  - Ignore file cụ thể `secret.txt`
  - Ignore tất cả file có extension .log `*.log`
  - Ignore thư mục `node_modules/`, `build/`
  - Ignore file trong mọi thư mục con `**/*.tmp`
  - Ngoại lệ - KHÔNG ignore file này (dùng !) `!important.log`
  - Ignore file chỉ ở thư mục gốc `/TODO`
  - Ignore tất cả file .txt trong thư mục doc/ `doc/**/*.txt`

## 2. Javascript

### Câu điều kiện

- Nếu điều kiện đúng thì mới chạy
- Command

```javascript
if (<điều kiện>) {
  // code...
}
```

### Vòng lặp

- Vòng lặp dùng để lặp lại 1 đoạn logic.
- Có thể lặp một số lần nhất định, hoặc lặp vô hạn, tuỳ theo điều kiện
  dừng
- Command

```javascript
for (<điều kiện khởi tạo>; <điều kiện lặp>; <cập nhật>) {
// code
}
```

- Trong đó:
  - **Điều kiện khởi tạo**: chạy **một lần duy nhất**, khi **vòng lặp bắt đầu**.
  - **Điều kiện lặp**: nếu **đúng** thì **chạy tiếp**, **sai** thì **dừng**.
  - **Cập nhật**: chạy vào mỗi **cuối vòng lặp**, để thay đổi giá trị của biến đếm.

### JS Convention

- snake_case: trông giống con rắn; tất cả các chữ viết thường, cách nhau bởi dấu gạch dưới
- kebab-case: trông giống que xiên Hàn Quốc; tất cả các chữ viết thường, cách nhau bởi dấu gạch ngang
  - VD: mai-anh
  - Dùng để đặt tên file và folder
- camelCase: trông giống con lạc đà; chữ đầu viết thường, các chữ sau viết hoa chữ cái đầu tiên
  - VD: mai_anh, maiAnh
  - Đặt tên biến, hàm
- PascalCase: tên của nhà toán học Pascal; tất cả các chữ cái đầu viết hoa
  - VD: maiAnh
  - đặt tên class

### Console.log

- Sử dụng với nháy đơn, nháy kép

`console.log(‘Toi la Mai Anh);`

`console.log(“Toi la Nguyên Hà");`

- Sử dụng kèm với variable

```javascript
let name = “Linh”;
console.log(`Toi la ${name}`);
```

- Sử dụng cộng chuỗi
  ` console.log(“Toi ten la” + name + “”)`
