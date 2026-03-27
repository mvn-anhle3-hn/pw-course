# Lesson 07: Selector advanced

## DOM: visualize (mô tả trên 1 cây)

- self: node hiện tại
- parent: cha - là node phía trên trực tiếp của node hiện tại
- children: con - là node phía dưới trực tiếp của node hiện tại
- ancestor: tổ tiên - là các node cha của XX
- descendant: hậu duệ - là các node con, cháu, chắt...
- sibling: anh em - là phần tử cùng cấp và cùng cha
- following: theo sau Gồm các node ở phía bên tay phải của node hiện tại.
  - NOTE: không lấy những thằng con của node hiện tại
- preceding: phía trước - Gồm các node ở phía bên tay trái của node hiện tại, trừ các node ancestor
- following-sibling: anh em phía sau = following + sibling
- preceding-sibling: anh em phía trước = preceding + sibling

## XPath (Advance methods)

- XPath **axes methods** (phương thức **trục XPath**) là các phương pháp để **điều hướng** và **chọn các node** trong cây DOM XML/HTML dựa trên **mối quan hệ** giữa các node với nhau.
- Công dụng
  - Tìm kiếm elements dựa trên **vị trí tương đối** (parent, child, sibling, ancestor...)
  - **Linh hoạt** hơn việc chỉ dùng đường dẫn tuyệt đối hoặc tương đối

1. Wildcard: \* Nghĩa là khớp tất cả

VD:

`//div -> khớp thẻ div`

`//* -> khớp tất cả các loại thẻ`

**Source test**

```js
<form id="test-form" action="/submit" method="post">
    <div class="form-group">
        <label for="testName">Test Case Name:</label>
        <input type="text" id="testName" name="testName" placeholder="Enter test name">
    </div>


    <div class="form-group">
        <label for="testType">Testing Type:</label>
        <select id="testType" name="testType">
            <option value="blackbox">Black Box Testing</option>
            <option value="whitebox">White Box Testing</option>
            <option value="integration">Integration Testing</option>
            <option value="regression">Regression Testing</option>
        </select>
    </div>


    <div class="form-group">
        <label for="priority">Priority:</label>
        <input type="text" id="priority" name="priority">
    </div>


    <button type="submit" class="btn-submit">Create Test Case</button>
    <button type="reset" class="btn-reset">Reset Form</button>
</form>
```

2. child - Con trực tiếp

- Tìm tất cả các button con trực tiếp của form `//form[@id='test-form']/child::button`

- Kết quả: `button "Create Test Case" và "Reset Form"`

3. descendant - Tất cả con cháu

- Tìm tất cả input bên trong form (mọi cấp)
  `//form[@id='test-form']/descendant::input`

- Kết quả: `input testName, priority (bên trong div.form-group`

4. parent - Tìm cha

- Tìm form cha của button "Create Test Case" `//button[text()='Create Test Case']/parent::form`
- Kết quả: `form#test-form`

5. ancestor - Tìm tổ tiên

- Từ button "Edit" trong table, tìm table tổ tiên `//button[@class='btn-edit']/ancestor::table`
- Kết quả: `table#test-table`

6. following-sibling - Anh em phía sau

- Từ label "Test Case Name", tìm input cùng cấp ngay sau nó
  `//label[@for='testName']/following-sibling::input`
- Kết quả: `input#testName`

7. preceding-sibling - Anh em đứng trước

- Từ button "Reset Form", tìm button đứng trước nó
  `//button[@class='btn-reset']/preceding-sibling::button`
- Kết quả: `button "Create Test Case"`

8. following - Tất cả node sau trong document

- Từ h2 "Test Cases List", tìm tất cả button "Run Test" phía sau
  `//h2[text()='Test Cases List']/following::button[@class='btn-run']`
- Kết quả: Tất cả 5 button `"Run Test"` trong bảng

9. ancestor-or-self - Tổ tiên hoặc chính nó

- Tìm tất cả span status trong table (bao gồm cả chính nó nếu là span)
  `//table[@id='test-table']/ancestor-or-self::span[contains(@class, 'status')]`
- Kết quả: Tất cả `span status-passed, status-running, status-failed, status-pending`

10. preceding - Tất cả node trước trong document

- Từ h2 "Test Execution Results", tìm tất cả td có text "High" phía trước
  `//h2[text()='Test Execution Results']/preceding::td[@class='priority-high']`
- Kết quả: TC001 và TC003 priority cells

11. descendant-or-self - Con cháu hoặc chính nó

- Tìm tất cả span status trong table (bao gồm cả chính nó nếu là span)
  `//table[@id='test-table']/descendant-or-self::span[contains(@class, 'status')]`
- Kết quả: Tất cả `span status-passed, status-running, status-failed, status-pending`

## XPath: axes

`//tag/relationship::tagname[@attr=’value’]`

## Chứa thuộc tính: @attribute

`//tagname[@attribute='value']`

## AND và OR operators

- AND - Tất cả điều kiện phải đúng
  `//element[@condition1 and @condition2]`

- OR - Một trong các điều kiện đúng
  `//element[@condition1 or @condition2]`

## Lấy text bên trong element

- text() lấy text node trực tiếp của element.
  `//element[text()='exact text']`

## normalize-space(): Chuẩn hóa khoảng trắng

- Loại bỏ khoảng trắng thừa ở đầu, cuối và giữa text.
  `normalize-space(string)`

## contains(): Kiểm tra chứa chuỗi con

- Tìm element có chứa một phần text, không cần khớp chính xác.
  `//element[contains(@attribute, 'substring')]`

      ```//element[contains(text(), 'substring')]```
