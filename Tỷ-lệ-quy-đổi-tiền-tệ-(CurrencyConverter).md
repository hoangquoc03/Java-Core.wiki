import java.text.NumberFormat;
import java.util.Locale;

class CurrencyConverter {

    // Tỉ giá VND → USD (ví dụ: 1 USD = 24000 VND)
    private static double rate;

    // Set tỉ giá
    public static void setRate(double r) {
        if (r <= 0) {
            System.out.println("Tỉ giá không hợp lệ!");
            return;
        }
        rate = r;
    }

    // Get tỉ giá (optional)
    public static double getRate() {
        return rate;
    }

    // Chuyển VND → USD
    public static double toUSD(int vnd) {
        if (vnd < 0) {
            System.out.println("Số tiền không hợp lệ!");
            return 0;
        }
        return vnd / rate;
    }

    // Format USD (2 chữ số thập phân)
    public static String formatUSD(double usd) {
        NumberFormat formatter = NumberFormat.getCurrencyInstance(Locale.US);
        return formatter.format(usd);
    }
}

public class Main {
    public static void main(String[] args) {

        // Đặt tỉ giá
        CurrencyConverter.setRate(24000);

        // Số tiền VND
        int vnd = 120000;

        // Chuyển đổi
        double usd = CurrencyConverter.toUSD(vnd);

        // In kết quả
        System.out.println("VND: " + vnd);
        System.out.println("USD: " + CurrencyConverter.formatUSD(usd));
    }
}