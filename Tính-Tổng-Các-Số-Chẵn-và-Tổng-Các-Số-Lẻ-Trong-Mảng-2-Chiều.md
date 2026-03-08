import java.util.Scanner;

public class Main {

    public static void main(String[] args) {

        Scanner sc = new Scanner(System.in);

        System.out.println("Nhập số hàng của mảng:");
        int m = sc.nextInt();

        System.out.println("Nhập số cột của mảng:");
        int n = sc.nextInt();

        int[][] a = new int[m][n];

        int tongC = 0;
        int tongL = 0;

        System.out.println("Nhập các phần tử của mảng:");

        for(int i = 0; i < m; i++){
            for(int j = 0; j < n; j++){
                System.out.printf("Phần tử [%d][%d]: ", i, j);
                a[i][j] = sc.nextInt();
            }
        }

        for(int i = 0; i < m; i++){
            for(int j = 0; j < n; j++){
                if(a[i][j] % 2 == 0){
                    tongC += a[i][j];
                }else{
                    tongL += a[i][j];
                }
            }
        }

        System.out.println("Tổng các số chẵn: " + tongC);
        System.out.println("Tổng các số lẻ: " + tongL);
    }
}