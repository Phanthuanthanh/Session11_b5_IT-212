## Bài 5: Bài Tập Sáng Tạo - Xây Dựng Workflow Tích Hợp

### 1. Thiết kế luồng (Workflow Design)

**Input (Dữ liệu đầu vào):**
*   `orderAmount` (double): Tổng giá trị đơn hàng hợp lệ.
*   `isWeekend` (boolean): Cờ xác định giao dịch có thực hiện vào Thứ 7 / Chủ Nhật hay không.
*   `isVip` (boolean): Cờ xác định khách hàng có phải là hạng VIP hay không.

**Output (Kết quả trả về):**
*   `int`: Số điểm thưởng cuối cùng mà khách hàng nhận được (làm tròn xuống thành số nguyên).

**Sơ đồ xử lý logic (ASCII Flowchart):**
```text
[Bắt đầu] 
   |
   v
[Kiểm tra valid Input] -- (Nếu orderAmount < 0) --> [Throw IllegalArgumentException]
   |
   v
[Tính điểm cơ bản] = orderAmount / 100,000
   |
   v
[Kiểm tra isWeekend?] 
   |-- (Đúng) --> [Điểm = Điểm cơ bản * 2]
   |-- (Sai) ---> [Giữ nguyên Điểm cơ bản]
   |
   v
[Kiểm tra isVip?]
   |-- (Đúng) --> [Điểm cuối = Điểm * 1.2 (Cộng thêm 20%)]
   |-- (Sai) ---> [Giữ nguyên Điểm]
   |
   v
[Làm tròn xuống (Integer) & Trả về Điểm cuối]
   |
[Kết thúc]

Đóng vai AI Solution Architect và Senior Java Developer.
Nhiệm vụ: Viết code logic, Javadoc và Unit Test cho tính năng "Tính điểm thưởng (Loyalty Points)" trong đợt Sale cuối tuần của hệ thống TechShop. Tích hợp hàm xử lý này vào class `QuanLyChinhSach`.
Ngữ cảnh nghiệp vụ (Business Rules):
- Cứ tiêu 100.000 VNĐ thì được 1 điểm thưởng. (ví dụ: 150k được 1 điểm, 200k được 2 điểm).
- Nếu mua hàng vào cuối tuần, tổng số điểm được nhân đôi (x2).
- Khách hàng hạng VIP được cộng thêm 20% vào số điểm cuối cùng (tính sau khi đã áp dụng các ưu đãi khác).
Ràng buộc:
1. Xử lý ngoại lệ (Edge Case): Nếu giá trị đơn hàng âm (< 0), ném ra `IllegalArgumentException`.
2. Kết quả điểm thưởng phải trả về số nguyên (int), làm tròn xuống.
3. Viết Unit Test bằng JUnit 5 bao phủ các trường hợp: Đơn bình thường, Đơn cuối tuần, Đơn VIP, Đơn VIP + cuối tuần, Đơn lẻ điểm (kiểm tra làm tròn), Đơn không đủ 100k, Đơn có giá trị âm.
Định dạng: Trả về chính xác 2 khối code block Java: 
- Khối 1: Code class `QuanLyChinhSach` chứa logic và Javadoc.
- Khối 2: Code class test `QuanLyChinhSachTest` chứa các Unit Test. 
Không giải thích gì thêm ở bên ngoài.

/**
 * Lớp quản lý các chính sách tính toán của hệ thống, bao gồm chiết khấu và điểm thưởng.
 */
public class QuanLyChinhSach {

    /**
     * Tính toán số điểm thưởng (Loyalty Points) khách hàng nhận được dựa trên giá trị đơn hàng.
     *
     * @param orderAmount Tổng giá trị đơn hàng (VNĐ). Phải >= 0.
     * @param isWeekend   Xác định giao dịch có diễn ra vào cuối tuần (Thứ 7, CN) hay không.
     * @param isVip       Xác định khách hàng có thuộc hạng VIP hay không.
     * @return Số điểm thưởng cuối cùng (đã làm tròn xuống thành số nguyên).
     * @throws IllegalArgumentException nếu giá trị đơn hàng nhỏ hơn 0.
     */
    public int calculateLoyaltyPoints(double orderAmount, boolean isWeekend, boolean isVip) {
        if (orderAmount < 0) {
            throw new IllegalArgumentException("Giá trị đơn hàng không được âm.");
        }

        // 1. Tính điểm cơ bản: 1 điểm cho mỗi 100.000 VNĐ
        double points = Math.floor(orderAmount / 100000.0);

        // 2. Nhân đôi điểm nếu mua vào cuối tuần
        if (isWeekend) {
            points *= 2;
        }

        // 3. Cộng thêm 20% nếu là khách hàng VIP
        if (isVip) {
            points *= 1.2;
        }

        // Làm tròn xuống thành số nguyên
        return (int) Math.floor(points);
    }
}

import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.DisplayName;
import org.junit.jupiter.api.Test;
import static org.junit.jupiter.api.Assertions.*;

public class QuanLyChinhSachTest {

    private QuanLyChinhSach quanLyChinhSach;

    @BeforeEach
    void setUp() {
        quanLyChinhSach = new QuanLyChinhSach();
    }

    @Test
    @DisplayName("Đơn hàng không đủ 100k -> 0 điểm")
    void testCalculate_LessThan100k_ReturnsZero() {
        int points = quanLyChinhSach.calculateLoyaltyPoints(99000, false, false);
        assertEquals(0, points);
    }

    @Test
    @DisplayName("Đơn hàng bình thường ngày thường, không VIP -> 1 điểm mỗi 100k")
    void testCalculate_NormalDay_NotVip() {
        int points = quanLyChinhSach.calculateLoyaltyPoints(250000, false, false);
        assertEquals(2, points); // 250k -> 2 điểm
    }

    @Test
    @DisplayName("Đơn hàng cuối tuần x2 điểm")
    void testCalculate_Weekend_NotVip() {
        int points = quanLyChinhSach.calculateLoyaltyPoints(300000, true, false);
        assertEquals(6, points); // 300k -> 3 điểm cơ bản * 2 = 6 điểm
    }

    @Test
    @DisplayName("Đơn hàng ngày thường, khách VIP -> Điểm + 20%")
    void testCalculate_NormalDay_Vip() {
        int points = quanLyChinhSach.calculateLoyaltyPoints(500000, false, true);
        assertEquals(6, points); // 500k -> 5 điểm cơ bản * 1.2 = 6 điểm
    }

    @Test
    @DisplayName("Đơn hàng cuối tuần + khách VIP -> (Điểm cơ bản * 2) * 1.2")
    void testCalculate_Weekend_Vip() {
        int points = quanLyChinhSach.calculateLoyaltyPoints(500000, true, true);
        // 500k -> 5 điểm. Cuối tuần: 5*2 = 10. VIP: 10 * 1.2 = 12 điểm
        assertEquals(12, points);
    }
    
    @Test
    @DisplayName("Đơn hàng cuối tuần + VIP có lẻ điểm -> Làm tròn xuống")
    void testCalculate_Weekend_Vip_Rounding() {
        int points = quanLyChinhSach.calculateLoyaltyPoints(400000, true, true);
        // 400k -> 4 điểm. Cuối tuần: 4*2 = 8. VIP: 8 * 1.2 = 9.6 -> Làm tròn xuống: 9
        assertEquals(9, points);
    }

    @Test
    @DisplayName("Ngoại lệ: Giá trị đơn hàng âm -> IllegalArgumentException")
    void testCalculate_NegativeAmount_ThrowsException() {
        IllegalArgumentException exception = assertThrows(IllegalArgumentException.class, () -> {
            quanLyChinhSach.calculateLoyaltyPoints(-50000, false, false);
        });
        assertEquals("Giá trị đơn hàng không được âm.", exception.getMessage());
    }
}