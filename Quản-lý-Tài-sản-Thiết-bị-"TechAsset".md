abstract class Asset {
    protected String assetCode;
    protected String name;
    protected double purchasePrice;

    public Asset() {}

    public Asset(String assetCode, String name, double purchasePrice) {
        this.assetCode = assetCode;
        this.name = name;
        this.purchasePrice = purchasePrice;
    }

    public abstract double getMarketValue();

    public void display() {
        System.out.println(assetCode + " | " + name + " | Giá mua: " + purchasePrice);
    }

    public String getAssetCode() {
        return assetCode;
    }

    public double getPurchasePrice() {
        return purchasePrice;
    }

    public void setPurchasePrice(double price) {
        this.purchasePrice = price;
    }
}
class Computer extends Asset {
    private int ram;
    private String cpu;

    public Computer(String code, String name, double price, int ram, String cpu) {
        super(code, name, price);
        this.ram = ram;
        this.cpu = cpu;
    }

    @Override
    public double getMarketValue() {
        return purchasePrice * 0.8; // khấu hao 20%
    }

    @Override
    public void display() {
        super.display();
        System.out.println("Computer | RAM: " + ram + "GB | CPU: " + cpu);
    }
}
class NetworkDevice extends Asset {
    private int numberOfPorts;

    public NetworkDevice(String code, String name, double price, int ports) {
        super(code, name, price);
        this.numberOfPorts = ports;
    }

    @Override
    public double getMarketValue() {
        return purchasePrice * 0.9; // khấu hao 10%
    }

    @Override
    public void display() {
        super.display();
        System.out.println("Network Device | Ports: " + numberOfPorts);
    }
}
static void showValue(Asset a) {
    a.display();
    System.out.println("Giá trị hiện tại: " + a.getMarketValue());
    System.out.println("-------------------");
}

import java.util.*;

public class Main {
    static Scanner sc = new Scanner(System.in);
    static ArrayList<Asset> list = new ArrayList<>();

    public static void main(String[] args) {
        while (true) {
            System.out.println("\n===== MENU =====");
            System.out.println("1. Nhập tài sản");
            System.out.println("2. Xuất báo cáo");
            System.out.println("3. Tìm kiếm");
            System.out.println("4. Sửa giá mua");
            System.out.println("0. Thoát");

            int choice = Integer.parseInt(sc.nextLine());

            switch (choice) {
                case 1 -> addAsset();
                case 2 -> report();
                case 3 -> searchMenu();
                case 4 -> updatePrice();
                case 0 -> System.exit(0);
            }
        }
    }