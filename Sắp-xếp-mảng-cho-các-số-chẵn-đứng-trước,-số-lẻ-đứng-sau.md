import java.util.Scanner;

public class Main {

    public static int[] sortEvenOdd(int[] arr){
        int n = arr.length;
        int[] result = new int[n];
        int index = 0;

        // thêm số chẵn trước
        for(int i = 0; i < n; i++){
            if(arr[i] % 2 == 0){
                result[index++] = arr[i];
            }
        }

        // thêm số lẻ sau
        for(int i = 0; i < n; i++){
            if(arr[i] % 2 != 0){
                result[index++] = arr[i];
            }
        }

        return result;
    }

    public static void main(String[] args){

        Scanner sc = new Scanner(System.in);

        System.out.println("Nhập số phần tử của mảng:");
        int n = sc.nextInt();

        if(n == 0){
            System.out.println("Mảng không có phần tử");
            return;
        }

        int[] arr = new int[n];

        System.out.println("Nhập các phần tử:");

        for(int i = 0; i < n; i++){
            System.out.printf("Phần tử %d: ", i+1);
            arr[i] = sc.nextInt();
        }

        int[] result = sortEvenOdd(arr);

        System.out.println("Mảng sau khi sắp xếp:");

        for(int x : result){
            System.out.print(x + " ");
        }
    }
}