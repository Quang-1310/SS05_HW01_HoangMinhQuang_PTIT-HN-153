1. Đáp án lựa chọn
Chọn Phương án B.

2. Tại sao Phương án B tối ưu nhất?
Phương án B tối ưu vượt trội nhờ việc áp dụng hoàn hảo kỹ thuật Chain-of-Thought (CoT) kết hợp với Cấu trúc 5 thành phần:

Vai trò (Role): "Java Developer chuyên nghiệp kiêm chuyên gia tài chính" — giúp AI vừa vững tư duy cấu trúc code, vừa hiểu bản chất nghiệp vụ kế toán.

Ngữ cảnh (Context): Bài toán tính thuế TNCN lũy tiến phức tạp cho hệ thống Core HR.

Ràng buộc kỹ thuật nghiêm ngặt (Constraints): Sử dụng Java 17, bắt buộc dùng BigDecimal để triệt tiêu hoàn toàn sai số làm tròn khi tính tiền (điều mà kiểu double hay float thường gặp phải). Đồng thời cung cấp sẵn biểu thuế cụ thể làm dữ liệu đầu vào.

Quy trình suy luận (CoT): Yêu cầu "Đừng viết code ngay" mà phải phân tích từng bước, liệt kê công thức, và thực hiện Dry-run (chạy thử bằng tay) trước khi lập trình. Điều này giúp AI tự kiểm tra tính logic của chính nó, tránh thuật toán bị nhảy sai bậc thuế ở các điểm ranh giới (ví dụ: đúng 5 triệu hay đúng 10 triệu).

Định dạng (Format): Văn bản phân tích rõ ràng đi kèm mã nguồn hoàn chỉnh ở cuối.

3. Lý do loại trừ các phương án còn lại
Phương án A
Nhược điểm: Quá chung chung. Khái niệm "biểu thuế hiện hành" bắt AI phải tự tìm kiếm dữ liệu quá khứ, dễ dẫn đến hiện tượng "ảo tưởng" (hallucination) ra các con số sai lệch nếu dữ liệu huấn luyện bị cũ.

Nguy cơ: Việc yêu cầu chung chung "hãy tối ưu nhất" mà không ràng buộc kiểu dữ liệu sẽ khiến AI dùng double, dẫn đến việc làm tròn số bị lệch một vài đồng so với thực tế, gây lỗi kiểm toán tài chính.

Phương án C
Nhược điểm: Lạm dụng công nghệ sai ngữ cảnh.

Nguy cơ lỗi logic: Bản chất của biểu thuế lũy tiến từng phần là tính toán tuần tự (bậc sau phụ thuộc vào số tiền còn dư của bậc trước). Việc ép AI sử dụng Stream API song song (parallel) không những không tăng hiệu năng mà còn làm phức tạp hóa mã nguồn, dễ gây lỗi đồng bộ dữ liệu và tính toán sai lệch ranh giới giữa các bậc.

import java.math.BigDecimal;
import java.math.RoundingMode;

4. Mã nguồn Java hoàn chỉnh

public class PersonalIncomeTaxCalculator {

    // Khai báo các hằng số giảm trừ gia cảnh cố định
    private static final BigDecimal PERSONAL_DEDUCTION = new BigDecimal("11000000");
    private static final BigDecimal DEPENDENT_DEDUCTION = new BigDecimal("4400000");
    private static final BigDecimal INSURANCE_RATE = new BigDecimal("0.105");

    // Định nghĩa cấu trúc các bậc thuế lũy tiến
    private static final BigDecimal[] TAX_BRACKETS = {
        new BigDecimal("5000000"),  // Bậc 1
        new BigDecimal("10000000"), // Bậc 2
        new BigDecimal("18000000"), // Bậc 3
        new BigDecimal("32000000"), // Bậc 4
        new BigDecimal("52000000"), // Bậc 5
        new BigDecimal("80000000")  // Bậc 6
    };

    private static final BigDecimal[] TAX_RATES = {
        new BigDecimal("0.05"), // 5%
        new BigDecimal("0.10"), // 10%
        new BigDecimal("0.15"), // 15%
        new BigDecimal("0.20"), // 20%
        new BigDecimal("0.25"), // 25%
        new BigDecimal("0.30"), // 30%
        new BigDecimal("0.35")  // 35%
    };

    public static BigDecimal calculatePIT(BigDecimal grossIncome, int dependents, boolean hasInsurance) {
        if (grossIncome == null || grossIncome.compareTo(BigDecimal.ZERO) <= 0) {
            return BigDecimal.ZERO.setScale(2, RoundingMode.HALF_UP);
        }

        // 1. Tính toán các khoản giảm trừ
        BigDecimal insuranceDeduction = hasInsurance 
                ? grossIncome.multiply(INSURANCE_RATE) 
                : BigDecimal.ZERO;
        
        BigDecimal dependentDeductionTotal = DEPENDENT_DEDUCTION.multiply(new BigDecimal(dependents));
        
        BigDecimal totalDeductions = PERSONAL_DEDUCTION
                .add(dependentDeductionTotal)
                .add(insuranceDeduction);

        // 2. Tính thu nhập tính thuế (Taxable Income)
        BigDecimal taxableIncome = grossIncome.subtract(totalDeductions);
        if (taxableIncome.compareTo(BigDecimal.ZERO) <= 0) {
            return BigDecimal.ZERO.setScale(2, RoundingMode.HALF_UP);
        }

        // 3. Tính thuế lũy tiến từng phần
        BigDecimal totalTax = BigDecimal.ZERO;
        BigDecimal previousBracketLimit = BigDecimal.ZERO;

        for (int i = 0; i < TAX_BRACKETS.length; i++) {
            BigDecimal currentBracketLimit = TAX_BRACKETS[i];

            if (taxableIncome.compareTo(currentBracketLimit) > 0) {
                // Thu nhập vượt quá bậc hiện tại, tính trọn vẹn khung của bậc này
                BigDecimal taxedAmountInBracket = currentBracketLimit.subtract(previousBracketLimit);
                totalTax = totalTax.add(taxedAmountInBracket.multiply(TAX_RATES[i]));
                previousBracketLimit = currentBracketLimit;
            } else {
                // Thu nhập rơi vào giữa bậc hiện tại, tính trên phần thặng dư rồi dừng vòng lặp
                BigDecimal taxedAmountInBracket = taxableIncome.subtract(previousBracketLimit);
                totalTax = totalTax.add(taxedAmountInBracket.multiply(TAX_RATES[i]));
                return totalTax.setScale(2, RoundingMode.HALF_UP);
            }
        }

        // Bậc cuối cùng (Bậc 7: Trên 80 triệu VND)
        if (taxableIncome.compareTo(previousBracketLimit) > 0) {
            BigDecimal taxedAmountInBracket = taxableIncome.subtract(previousBracketLimit);
            totalTax = totalTax.add(taxedAmountInBracket.multiply(TAX_RATES[TAX_RATES.length - 1]));
        }

        return totalTax.setScale(2, RoundingMode.HALF_UP);
    }

    public static void main(String[] args) {
        // Chạy thử Test Case từ đề bài: 30M, 1 người phụ thuộc, không bảo hiểm
        BigDecimal gross = new BigDecimal("30000000");
        int dependents = 1;
        boolean insurance = false;

        BigDecimal taxToPay = calculatePIT(gross, dependents, insurance);
        System.out.println("Thuế TNCN phải nộp: " + taxToPay + " VND"); 
        // Kết quả in ra sẽ là chính xác: 1440000.00 VND
    }
}