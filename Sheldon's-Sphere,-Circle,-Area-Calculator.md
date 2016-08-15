
/*
 * To change this license header, choose License Headers in Project Properties.
 * To change this template file, choose Tools | Templates
 * and open the template in the editor.
 */
package javaapplication4;
import java.util.Scanner;

/**
 *
 * @author svaughn
 */
public class JavaApplication5 {
       
       
       
    /**
     * @param args the command line arguments
     */
    public static void main(String[] args) {
       String playAgain = "Y";
           
       while(playAgain.equals("Y") || playAgain.equals("y")){
      
            Scanner input = new Scanner(System.in);
            
            System.out.println("Welcome to the Circle and Volume calculator Program");
            System.out.println("The program can calculate the area of a circle or sphere");
            
            
            
            // System.out.println("You entered " + getRadius(0));
            System.out.println("Do you want to calculate for a circle or sphere?");
            System.out.print("Enter 'C' for circle or 'S' for sphere: ");
            String shape = input.nextLine();
            if (shape.equals("S") || shape.equals("s")){
                double s = sphereArea(0);
                System.out.println(giveAnswerSphere("") + String.format("%.3f", s));
                
            }
            
            else if (shape.equals("C") || shape.equals("c")){
                double c = circleArea(0);
                System.out.println(giveAnswerCircle("") + String.format("%.3f", c));
            }
            
            else {System.out.println("You entered an invalid choice! ");}
            
        System.out.println("Would you like to play again? Y or N?: ");
        playAgain = input.nextLine();
       while(playAgain.equals("N") || playAgain.equals("n"))
       { System.out.println(sayGoodbye(""));
           playAgain="T";
       }
       
       
               
               
       }
               
        
       }   
    public static Double getRadius(double radius){   
        System.out.print("Please enter the radius: ");
        Scanner input = new Scanner(System.in);
          radius = input.nextDouble();
          
        return radius;
    }
    
    public static Double sphereArea(double area){
        
        area = (1.333 * (Math.PI * Math.pow(getRadius(0), 3)));
        
        
        return area;
    }
    
    public static Double circleArea(double area){
        
        area = (Math.PI * Math.pow(getRadius(0), 2));
        
        
        return area;
    }
        
    public static String giveAnswerCircle(String answer){
        System.out.print("Your Circle has an area of: ");
        return "";
        
    }
    public static String giveAnswerSphere(String answer){
        System.out.print("Your Sphere has an area of: ");
        return "";
        
    }
            
   public static String sayGoodbye(String salutation){
        System.out.print("Thanks! Goodbye! See ya later Alligator!");
        return "";
        
    }
     
    
}
    
  

