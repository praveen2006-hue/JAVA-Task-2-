import java.util.Scanner;
public class Prefixsum {
    public static void main(String[] args) {
        Scanner s = new Scanner(System.in);
        System.out.print("Enter the size of array: ");
        int n = s.nextInt();
        int arr[] = new int[n];
        int prefixSum[] = new int[n];
        System.out.println("Enter the elements of the array:");
        for (int i = 0; i < n; i++) {
            arr[i] = s.nextInt();   
        }
        prefixSum[0] = arr[0];
        for (int i = 1; i < n; i++) {
            prefixSum[i] = prefixSum[i - 1] + arr[i];
        }
        System.out.println("PREFIX SUM IS:");
        for (int i = 0; i < n; i++) {
            System.out.print(prefixSum[i] + " ");
        }

        s.close();
    }
}
