# Stock-of-goods-Checker-
It checks if you have the product in stock that you are about to sell ?

     import java.util.Scanner;
      public class Main {
       public static void main(String[]args){

        Scanner scanner = new Scanner(System.in);

        String customerName ;
        String productName ;
        int Stock ;
        boolean isMember ;
        double price = 100 ;

        System.out.print("Please Enter Your Name : ");
        customerName = scanner.nextLine();

        System.out.print("Hello " + customerName + " , What is the Product You wish to buy : ");
        productName = scanner.nextLine();

        System.out.print("How many " + productName + " Do you need :" );
        Stock = scanner.nextInt();

        System.out.print("Are you a member : (only true/false)");
        isMember = scanner.nextBoolean();


        if(Stock <= 5) {
            System.out.print("The product is in Stock and ");

            if (isMember == true){
                System.out.print("As You are a member so you are given a 10% discount which makes the price :$90");
            }
            else {
                System.out.print("As you are not a member . The price is :" + price );
            }
        }
        else {
            System.out.print("The product is not in Stock .");
        }


        scanner.close();
    }
}
