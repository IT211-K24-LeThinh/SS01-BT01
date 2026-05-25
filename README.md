Phần 1 - Phân tích logic: Tại sao các ứng dụng client không thể phân tích cú pháp dữ liệu nhận được từ Web Service 'getHotProducts' của bạn, mặc dù bạn đã thêm các sản phẩm vào danh sách? Hãy giải thích rõ ràng nguyên nhân gốc rễ của vấn đề.

Code cũ:
```java
@RestController
public class ProductController {
static class Product {
private String id; private String name; private double price;
public Product(String id, String name, double price) { this.id = id; this.name = name; this.price = price; }
public String getId() { return id; }
public void setId(String id) { this.id = id; }
public String getName() { return name; }
public void setName(String name) { this.name = name; }
public double getPrice() { return price; }
public void setPrice(double price) { this.price = price; }
}

    @GetMapping("/hot-products")
    public String getHotProducts() {
        List<Product> products = new ArrayList<>();
        products.add(new Product("HP001", "Áo thun 'Code is Life'", 199.000));
        products.add(new Product("HP002", "Móc khóa 'Bug Free'", 99.000));
        // Giả sử muốn trả về JSON nhưng lại quên chuyển đổi
        return products.toString(); // <--- Lỗi logic ở đây
    }
}
```
Thử gọi và trả về [com.re.ss01.controller.ProductController$Product@13d3e9a6, com.re.ss01.controller.ProductController$Product@6fb24ac0]
Vì: - Vì chưa có phương thức toString
    - Nên trả về json hay thì chỉ toString
