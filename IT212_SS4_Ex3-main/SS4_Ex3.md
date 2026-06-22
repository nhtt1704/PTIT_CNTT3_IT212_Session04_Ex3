# BÀI 3: Đọc hiểu & Dò lỗi qua Prompt (Phát hiện lỗi logic lặp)

### 1. Phân tích lý do prompt thô dễ bỏ sót lỗi

Một prompt chung chung như *"Mã này bị lỗi gì?"* rất dễ khiến AI bỏ sót lỗi logic biên vì những lý do sau:
* **Thiếu kiểm thử thực thi (Dry-run Context):** Bản chất các mô hình AI ngôn ngữ là dự đoán từ tiếp theo, chúng không thực sự "chạy" mã nguồn trong một môi trường máy ảo ở lượt chat đầu tiên. Đoạn code trên hoàn toàn đúng về mặt cú pháp (Syntax), không có cảnh báo lỗi biên dịch (Compile Error). Nếu không bị ép buộc phải duyệt qua một bộ dữ liệu đầu vào cụ thể, AI thường mặc định giả định logic vòng lặp đã được người viết chủ đích thiết kế như vậy.
* **Không phản ánh đúng nghiệp vụ:** AI không biết mục tiêu cuối cùng của bạn là gì nếu bạn không nói rõ. Có thể nó sẽ chỉ nhận xét về cách thụt lề, tên biến, hoặc trả lời rằng "Đoạn code này hợp lệ và chạy bình thường", hoàn toàn bỏ qua việc tại sao thuật toán lại sai lệch so với mong đợi thực tế.

---

### 2. Nội dung Prompt tối ưu mới thiết kế

Để ép AI tìm ra lỗi logic ẩn và tối ưu hóa thuật toán, ta áp dụng cấu trúc Prompt chi tiết như sau:

**Prompt:**
> **[Role]** Hãy đóng vai trò là một Kiểm toán viên Mã nguồn (Senior Code Auditor).
> **[Context]** Tôi có một hàm `findDuplicate` dùng để tìm phần tử trùng lặp đầu tiên trong mảng. Tuy nhiên, nó đang bị lỗi logic. Ví dụ: Khi tôi truyền vào mảng không có phần tử trùng lặp là `{1, 2, 3, 4}`, thay vì trả về `null`, hàm lại luôn trả về `1` (phần tử đầu tiên).
> Dưới đây là mã nguồn:
> `public static Integer findDuplicate(int[] arr) { for (int i = 0; i < arr.length; i++) { for (int j = i; j < arr.length; j++) { if (arr[i] == arr[j]) { return arr[i]; } } } return null; }`
> **[Goal]** Phân tích nhanh nguyên nhân gây lỗi dựa trên test case trên.
> **[Constraint]** Viết lại mã nguồn hoàn chỉnh. Để nâng cao hiệu năng, hãy loại bỏ 2 vòng lặp lồng nhau (đang có độ phức tạp $O(N^2)$) và sử dụng cấu trúc dữ liệu `HashSet` để tối ưu thuật toán xuống độ phức tạp $O(N)$. Nhớ xử lý trường hợp mảng `null`.
> **[Format]** Giải thích ngắn gọn và cung cấp khối mã nguồn Java.

---

### 3. Phản hồi của AI (Mã nguồn Java đã sửa với HashSet)

**Nguyên nhân gây lỗi (Root Cause):**
Lỗi nằm ở điều kiện khởi tạo vòng lặp bên trong: `int j = i`. 
Khi vòng lặp ngoài bắt đầu với `i = 0` (phần tử đầu tiên, ví dụ `1`), vòng lặp trong cũng chạy ngay giá trị `j = 0`. Ngay tại bước đầu tiên, lệnh `if (arr[0] == arr[0])` được thực thi. Một phần tử tự so sánh với chính nó luôn luôn trả về `true`, dẫn đến hàm lập tức kết thúc và trả về `arr[0]` bất kể mảng có thực sự chứa phần tử trùng lặp hay không. Nếu dùng 2 vòng lặp, `j` phải bắt đầu từ `i + 1`.

**Mã nguồn Java tối ưu (Độ phức tạp $O(N)$):**

Sử dụng `HashSet` là giải pháp tối ưu nhất. Ta chỉ cần duyệt qua mảng đúng 1 lần. Tập hợp `HashSet` có tính chất không lưu các phần tử trùng lặp và tốc độ tra cứu (lookup) là $O(1)$. 

```java
import java.util.HashSet;

public class DuplicateFinder {
    
    /**
     * Tìm phần tử trùng lặp đầu tiên trong mảng
     * Thuật toán tối ưu: Sử dụng HashSet, độ phức tạp thời gian O(N), không gian O(N)
     */
    public static Integer findDuplicate(int[] arr) {
        // Xử lý trường hợp biên: mảng bị null hoặc trống
        if (arr == null || arr.length == 0) {
            return null;
        }

        HashSet<Integer> seenNumbers = new HashSet<>();

        for (int num : arr) {
            // Nếu HashSet đã chứa phần tử này, đây chính là phần tử trùng lặp đầu tiên
            if (seenNumbers.contains(num)) {
                return num;
            }
            // Nếu chưa có, thêm vào HashSet để đối chiếu cho các vòng lặp sau
            seenNumbers.add(num);
        }

        // Nếu duyệt hết mảng mà không phát hiện trùng lặp, trả về null
        return null;
    }
}