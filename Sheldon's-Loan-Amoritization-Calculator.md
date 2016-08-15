/*
 * To change this license header, choose License Headers in Project Properties.
 * To change this template file, choose Tools | Templates
 * and open the template in the editor.
 */
package loancalc;
import java.util.Scanner;
/**
 *
 * @author svaughn
 */
public class LoanCalc {

    /**
     * @param args the command line arguments
     */
    public static void main(String[] args) {
       //declare vars
        double balance, interestRateAnnual, interestRateMonth, principle, loanAmt, interestPaymentMonth, totalPaymentMonth;
        int noOfMonths, currentMonth;
        boolean playAgain = true;
        //explain program and get total loan, noOfMonths, and interest rate
        Scanner input = new Scanner(System.in);
        System.out.println
        ("Welcome to the Loan Amortization program of Sheldon's bank" );
        System.out.println
        ("This program will calculate the payment structure of your loan" );
        System.out.println
        ("Enter your information below as prompted, please:" );
       while(playAgain){
        System.out.println
      
         ("Enter the loan amount you are requesting: $" );
        loanAmt = input.nextDouble();
        System.out.println
        ("Enter the interest rate you have been quoted or estimated" );
        interestRateAnnual = input.nextDouble();
        System.out.println
        ("Enter the re-payment period in months" );
        noOfMonths = input.nextInt();
        //sets monthly interest rate
        interestRateMonth = interestRateAnnual/1200;
        
        //calculates monthly payment
            totalPaymentMonth = loanAmt * interestRateMonth/ (1 - (1 / Math.pow(1 + interestRateMonth, noOfMonths)));
        //calculates 1st months balance
        balance = (loanAmt + (loanAmt * interestRateMonth)) - totalPaymentMonth;
        
        //first months interest
       //interestPaymentMonth = loanAmt * interestRateMonth;
        //first months principle
        //principle = totalPaymentMonth - interestPaymentMonth;
        
        System.out.println("You will pay " + String.format("%.2f", totalPaymentMonth) + " Each month.");
         
         double total = noOfMonths * totalPaymentMonth;
         System.out.println("For a total of: " + String.format("%.2f",  total));
            
        System.out.println
        ("Your amortization schedule: " );
        //heading
        System.out.println
        ("Payment           Interest         Principal          Balance" );
          
        currentMonth = 0;
      
      
      while(noOfMonths > 0)
      {  //first column is just a counter
          currentMonth++;
                  //first months interest
        
        interestPaymentMonth = loanAmt * interestRateMonth;
        //first months principle
        principle = totalPaymentMonth - interestPaymentMonth;
          System.out.println
        
        //sets table up with two decimals
        (currentMonth + "               " + String.format("%.2f", interestPaymentMonth)   + "               "  +    String.format("%.2f", principle) + "         "     +   String.format("%.2f", balance));
          
         
         
         
         
         
          //makes cycle run the number of times per months
          noOfMonths--;
          //formula to calculate balances
          balance += (balance * interestRateMonth) - totalPaymentMonth;
          //allows principle and interest payment to recalculate
          loanAmt = balance + (balance * interestRateMonth) + totalPaymentMonth;
        }
      //loop to run again
      System.out.println("Calculate another loan? true for yes false for no: ");
      playAgain = input.nextBoolean();
      
      }
    }
    }


