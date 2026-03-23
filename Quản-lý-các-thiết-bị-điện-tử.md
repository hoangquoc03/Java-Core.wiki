abstract class Device {
    int id;
    String name;

    Device(int id, String name) {
        this.id = id;
        this.name = name;
    }

    abstract void turnOn();
    abstract void turnOff();
}
interface Connectable {
    void connectWifi();
}

class SmartPhone extends Device implements Connectable, Chargeable {

    SmartPhone(int id, String name) {
        super(id, name);
    }

    void turnOn() {
        System.out.println(name + " đã bật");
    }

    void turnOff() {
        System.out.println(name + " đã tắt");
    }

    public void connectWifi() {
        System.out.println(name + " kết nối WiFi");
    }

    public void charge() {
        System.out.println(name + " đang sạc");
    }
}

class Laptop extends Device implements Connectable, Chargeable {

    Laptop(int id, String name) {
        super(id, name);
    }

    void turnOn() {
        System.out.println(name + " đã bật");
    }

    void turnOff() {
        System.out.println(name + " đã tắt");
    }

    public void connectWifi() {
        System.out.println(name + " kết nối WiFi");
    }

    public void charge() {
        System.out.println(name + " đang sạc");
    }
}

class Television extends Device implements Connectable {

    Television(int id, String name) {
        super(id, name);
    }

    void turnOn() {
        System.out.println(name + " đã bật");
    }

    void turnOff() {
        System.out.println(name + " đã tắt");
    }

    public void connectWifi() {
        System.out.println(name + " kết nối WiFi");
    }
}