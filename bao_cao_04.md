1. Tại sao Line Coverage cao (90%) vẫn tiềm ẩn nhiều bug logic?
- Line Coverage (Độ phủ dòng) chỉ đo lường việc một dòng code có được chạy qua ít nhất một lần hay không. Nó không quan tâm dòng code đó chạy trong bối cảnh điều kiện nào.
- Một dòng lệnh chứa logic phức tạp (ví dụ: kết hợp nhiều toán tử AND/OR) chỉ cần chạy qua một lần là được tính 100% Line Coverage cho dòng đó, nhưng các kịch bản kiểm thử (Test Cases) đã bỏ sót hàng loạt tổ hợp điều kiện sai lệch bên trong, dẫn đến bug lọt lưới vào Staging.

2. Phân biệt Line Coverage và Branch Coverage:
- Line Coverage: Tính toán tỷ lệ phần trăm số dòng mã nguồn được thực thi bởi bộ test trên tổng số dòng mã của hệ thống.
- Branch Coverage (Độ phủ nhánh): Tính toán tỷ lệ phần trăm các nhánh quyết định (tất cả các đường rẽ nhánh True/False của if, switch-case, các điểm bắt catch) được thực thi. Nó đảm bảo mọi con đường quyết định logic đều phải được kiểm tra độc lập.

3. Tại sao Branch Coverage quan trọng hơn trong việc tìm lỗi logic?
- Hệ thống quản lý đơn hàng chứa rất nhiều quy tắc nghiệp vụ lồng nhau. Branch Coverage ép buộc QA/Developer phải viết test cho cả trường hợp điều kiện Thỏa mãn (True) và Không thỏa mãn (False).
- Việc theo dõi Branch Coverage giúp phát hiện ra các "nhánh chết" (nhánh không bao giờ được thực thi do logic viết sai) hoặc các kịch bản biên bị bỏ sót mà Line Coverage vô tình che giấu khi chỉ cần chạy lướt qua nhánh True.

--------------------------------------------------------------------------------

VÍ DỤ MINH HỌA 1: Câu lệnh điều kiện thiếu nhánh Else

```java
public double calculateDiscount(double orderAmount, boolean isVip) {
    double discount = 0;
    if (orderAmount > 1000000 || isVip) {
        discount = 0.1; // Dòng 4
    }
    return orderAmount * discount; // Dòng 6
}