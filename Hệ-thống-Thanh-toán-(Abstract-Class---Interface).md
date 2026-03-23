abstract class Payment {
    double amount;

    Payment(double amount) {
        this.amount = amount;
    }

    // phương thức trừu tượng
    abstract void pay();

    // phương thức thường
    void printAmount() {
        System.out.println("Số tiền: " + amount);
    }
}

interface Refundable {
    void refund();
}

class CashPayment extends Payment {

    CashPayment(double amount) {
        super(amount);
    }

    void pay() {
        System.out.println("Thanh toán bằng tiền mặt");
    }
}

class CreditCardPayment extends Payment implements Refundable {

    CreditCardPayment(double amount) {
        super(amount);
    }

    void pay() {
        System.out.println("Thanh toán bằng thẻ tín dụng");
    }

    public void refund() {
        System.out.println("Hoàn tiền qua thẻ tín dụng");
    }
}


class EWalletPayment extends Payment implements Refundable {

    EWalletPayment(double amount) {
        super(amount);
    }

    void pay() {
        System.out.println("Thanh toán bằng ví điện tử");
    }

    public void refund() {
        System.out.println("Hoàn tiền qua ví điện tử");
    }
}
