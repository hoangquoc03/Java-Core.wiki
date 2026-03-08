import java.time.LocalDate;
import java.util.Scanner;

public class Main {
    public static void bubbleSort(int[] arr){
        int n = arr.length;
        boolean swapped;
        for(int i=0;i<n-1;i++){
            swapped = false;
            for (int j=0;j<n-1-i;j++){
                if(arr[j] < arr[j+1]){
                    int temp = arr[j];
                    arr[j] = arr[j+1];
                    arr[j+1] = temp;
                    swapped = true;
                }
            }
            if (!swapped) break;
        }
    }
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        System.out.println("Nhập số lượng phần tử của mảng:");
        int n = sc.nextInt();

        int [] m = new int[n];

        System.out.println("Phập các phẩn tử của mảng:\n");
        for(int i =0;i<n;i++){
            System.out.printf("Phân tử thứ %d:",i+1);
            m[i]= sc.nextInt();
        }
        bubbleSort(m);
        System.out.println("Mangr sau khi sắp xếp giảm dần:\n");
        for(int i =0;i<n;i++){
            System.out.printf(m[i] + " ");
        }
    }
}