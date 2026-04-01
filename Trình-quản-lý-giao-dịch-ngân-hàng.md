import java.util.ArrayList;
import java.util.List;

// Custom Exception
class InvalidAmountException extends Exception {
    public InvalidAmountException(String message) {
        super(message);
    }
}

class InsufficientBalanceException extends Exception {
    public InsufficientBalanceException(String message) {
        super(message);
    }
}

class AccountNotFoundException extends Exception {
    public AccountNotFoundException(String message) {
        super(message);
    }
}

// Lớp BankAccount
class BankAccount {
    private String accountId;
    private double balance;

    // Constructor rỗng
    public BankAccount() {}

    // Constructor đầy đủ
    public BankAccount(String accountId, double balance) {
        this.accountId = accountId;
        this.balance = balance;
    }

    // Getter & Setter
    public String getAccountId() {
        return accountId;
    }

    public void setAccountId(String accountId) {
        this.accountId = accountId;
    }

    public double getBalance() {
        return balance;
    }

    public void setBalance(double balance) {
        this.balance = balance;
    }

    // ===== Nghiệp vụ =====

    // Gửi tiền
    public void deposit(double amount) throws InvalidAmountException {
        if (amount <= 0) {
            throw new InvalidAmountException("Số tiền gửi không hợp lệ!");
        }
        balance += amount;
    }

    // Rút tiền
    public void withdraw(double amount)
            throws InvalidAmountException, InsufficientBalanceException {

        if (amount <= 0) {
            throw new InvalidAmountException("Số tiền rút không hợp lệ!");
        }

        if (amount > balance) {
            throw new InsufficientBalanceException("Không đủ số dư!");
        }

        balance -= amount;
    }

    // Chuyển tiền
    public void transfer(BankAccount target, double amount)
            throws InvalidAmountException, InsufficientBalanceException, AccountNotFoundException {

        if (target == null) {
            throw new AccountNotFoundException("Tài khoản đích không tồn tại!");
        }

        if (amount <= 0) {
            throw new InvalidAmountException("Số tiền chuyển không hợp lệ!");
        }

        if (amount > balance) {
            throw new InsufficientBalanceException("Không đủ số dư để chuyển!");
        }

        this.balance -= amount;
        target.balance += amount;
    }
}

// ===== MAIN =====
public class BankApp {

    public static void main(String[] args) {

        List<BankAccount> accounts = new ArrayList<>();

        // Tạo tài khoản mẫu
        accounts.add(new BankAccount("A01", 1_000_000));
        accounts.add(new BankAccount("A02", 500_000));
        accounts.add(new BankAccount("A03", 200_000));

        try {
            // ===== Gửi tiền =====
            System.out.println("=== GỬI TIỀN ===");
            BankAccount acc1 = findAccount(accounts, "A01");
            acc1.deposit(200_000);
            System.out.println("Số dư A01: " + acc1.getBalance());

            // ===== Rút tiền =====
            System.out.println("\n=== RÚT TIỀN ===");
            BankAccount acc2 = findAccount(accounts, "A02");
            acc2.withdraw(100_000);
            System.out.println("Số dư A02: " + acc2.getBalance());

            // ===== Chuyển tiền =====
            System.out.println("\n=== CHUYỂN TIỀN ===");
            BankAccount from = findAccount(accounts, "A01");
            BankAccount to = findAccount(accounts, "A03");

            from.transfer(to, 300_000);

            System.out.println("Số dư A01: " + from.getBalance());
            System.out.println("Số dư A03: " + to.getBalance());

        } catch (Exception e) {
            System.out.println("❌ Lỗi: " + e.getMessage());
        }
    }

    // Hàm tìm tài khoản
    public static BankAccount findAccount(List<BankAccount> accounts, String id) {
        for (BankAccount acc : accounts) {
            if (acc.getAccountId().equals(id)) {
                return acc;
            }
        }
        return null;
    }
}