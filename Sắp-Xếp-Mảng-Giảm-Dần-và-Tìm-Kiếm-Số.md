import java.util.Scanner;

public class Main {

    // Selection Sort giảm dần
    public static void selectionSort(int[] arr){
        int n = arr.length;

        for(int i = 0; i < n - 1; i++){
            int maxIndex = i;

            for(int j = i + 1; j < n; j++){
                if(arr[j] > arr[maxIndex]){
                    maxIndex = j;
                }
            }

            int temp = arr[i];
            arr[i] = arr[maxIndex];
            arr[maxIndex] = temp;
        }
    }

    // Linear Search
    public static int linearSearch(int[] arr, int key){
        for(int i = 0; i < arr.length; i++){
            if(arr[i] == key){
                return i;
            }
        }
        return -1;
    }

    // Binary Search cho mảng giảm dần
    public static int binarySearch(int[] arr, int key){
        int left = 0;
        int right = arr.length - 1;

        while(left <= right){
            int mid = (left + right) / 2;

            if(arr[mid] == key){
                return mid;
            }

            if(arr[mid] > key){
                left = mid + 1;
            }else{
                right = mid - 1;
            }
        }

        return -1;
    }

    public static void main(String[] args){

        Scanner sc = new Scanner(System.in);

        System.out.println("Nhập số lượng phần tử:");
        int n = sc.nextInt();

        int[] arr = new int[n];

        for(int i = 0; i < n; i++){
            System.out.printf("Phần tử %d: ", i+1);
            arr[i] = sc.nextInt();
        }

        // sắp xếp
        selectionSort(arr);

        System.out.println("Mảng sau khi sắp xếp giảm dần:");
        for(int x : arr){
            System.out.print(x + " ");
        }

        // tìm kiếm
        System.out.println("\nNhập số cần tìm:");
        int key = sc.nextInt();

        int linear = linearSearch(arr,key);
        int binary = binarySearch(arr,key);

        System.out.println("Linear Search: " + linear);
        System.out.println("Binary Search: " + binary);
    }
}