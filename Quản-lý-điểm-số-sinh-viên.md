import java.util.Scanner;

public class Main {

    // hiển thị mảng
    public static void printArray(double[] arr){
        for(int i = 0; i < arr.length; i++){
            System.out.printf("%.2f ", arr[i]);
        }
        System.out.println();
    }

    // Bubble Sort tăng dần
    public static void bubbleSortAsc(double[] arr){
        int n = arr.length;

        for(int i = 0; i < n - 1; i++){
            for(int j = 0; j < n - 1 - i; j++){
                if(arr[j] > arr[j+1]){
                    double temp = arr[j];
                    arr[j] = arr[j+1];
                    arr[j+1] = temp;
                }
            }
        }
    }

    // Bubble Sort giảm dần
    public static void bubbleSortDesc(double[] arr){
        int n = arr.length;

        for(int i = 0; i < n - 1; i++){
            for(int j = 0; j < n - 1 - i; j++){
                if(arr[j] < arr[j+1]){
                    double temp = arr[j];
                    arr[j] = arr[j+1];
                    arr[j+1] = temp;
                }
            }
        }
    }

    // Linear Search
    public static int linearSearch(double[] arr, double key){
        for(int i = 0; i < arr.length; i++){
            if(arr[i] == key){
                return i;
            }
        }
        return -1;
    }

    // Binary Search (mảng tăng dần)
    public static int binarySearch(double[] arr, double key){
        int left = 0;
        int right = arr.length - 1;

        while(left <= right){
            int mid = (left + right) / 2;

            if(arr[mid] == key)
                return mid;

            if(arr[mid] < key)
                left = mid + 1;
            else
                right = mid - 1;
        }

        return -1;
    }

    // thống kê
    public static void statistics(double[] arr){
        double sum = 0;
        double max = arr[0];
        double min = arr[0];

        for(int i = 0; i < arr.length; i++){
            sum += arr[i];

            if(arr[i] > max)
                max = arr[i];

            if(arr[i] < min)
                min = arr[i];
        }

        double avg = sum / arr.length;

        int count = 0;
        for(int i = 0; i < arr.length; i++){
            if(arr[i] > avg)
                count++;
        }

        System.out.println("Điểm trung bình: " + avg);
        System.out.println("Điểm cao nhất: " + max);
        System.out.println("Điểm thấp nhất: " + min);
        System.out.println("Số sinh viên trên trung bình: " + count);
    }

    public static void main(String[] args){

        Scanner sc = new Scanner(System.in);

        System.out.print("Nhập số sinh viên: ");
        int n = sc.nextInt();

        double[] scores = new double[n];

        for(int i = 0; i < n; i++){
            System.out.print("Nhập điểm sinh viên " + (i+1) + ": ");
            scores[i] = sc.nextDouble();
        }

        int choice;

        do{
            System.out.println("\n===== MENU =====");
            System.out.println("1. Xem tất cả điểm");
            System.out.println("2. Sắp xếp điểm");
            System.out.println("3. Tìm kiếm điểm");
            System.out.println("4. Thống kê điểm");
            System.out.println("0. Thoát");

            System.out.print("Chọn: ");
            choice = sc.nextInt();

            switch(choice){

                case 1:
                    printArray(scores);
                    break;

                case 2:
                    System.out.println("1. Tăng dần");
                    System.out.println("2. Giảm dần");

                    int type = sc.nextInt();

                    if(type == 1)
                        bubbleSortAsc(scores);
                    else
                        bubbleSortDesc(scores);

                    printArray(scores);
                    break;

                case 3:
                    System.out.print("Nhập điểm cần tìm: ");
                    double key = sc.nextDouble();

                    int pos1 = linearSearch(scores, key);
                    System.out.println("Linear Search: " + pos1);

                    int pos2 = binarySearch(scores, key);
                    System.out.println("Binary Search: " + pos2);
                    break;

                case 4:
                    statistics(scores);
                    break;

                case 0:
                    System.out.println("Thoát chương trình");
                    break;

                default:
                    System.out.println("Lựa chọn không hợp lệ");
            }

        }while(choice != 0);
    }
}