Quick Links:

Challenge 1 (attempted): [Link](https://github.com/rkwreck/rinik/wiki/TT0-Data-Structure-Code#challenge-1-menu)

Challenge 2 (complete): [Link](https://github.com/rkwreck/rinik/wiki/TT0-Data-Structure-Code#challenge-2-pass-by-value--int-by-value)

Challenge 3 (complete): [Link](https://github.com/rkwreck/rinik/wiki/TT0-Data-Structure-Code#challenge-3-print-matrix-keypad--number-systems)

## Challenge 1: Menu

**Challenge:** Write a new/alternative menu using Java with a data structure, try, and catch. Here is a sample in Python, that work off an options list. List is formatted as {0: ["Title", Method]}. Instead of Method you may want pass an object and have a standard method to be run, perhaps have a late binding Class that abstracts a required method. Use your learning to figure out a dynamic menu, versus fixed content menu illustrated above.

**Status:** Attempted


```java

import java.util.Scanner; //java library for user input
import java.util.*;
//hashmap;
//import java.util; 

/** Main - entry point class for this project
1.'C' and Java have a main function/method that is the ENTRY into code execution. Both languages need a file to contain that ENTRY method/function.  Common convention for 'C': main.c.  Convention for Java: Main.java.
2. Replit requires a "Main.java" file and a main class ("public Class Main").  Inside the class it expects a method named "public static void main(String[] args)"."
3. Conventions and structures are part of a programming language and the tools you use.  Python people like to pick on these Java conventions, saying they are difficult.  What do you think? 
*/
public class Main {   //Everything in Java is inside a class, Squigs, Squigalies, or Curly brackets denote a code block in Java.  This is the beginning of class code block.

    /** main - entry point method for this project
    main is the entry or pri·mor·di·al code block for Java
    */
   
   public static MyMethod[] methods() {
    return new MyMethod[]{
            new MyMethod_0(),
            new MyMethod_1(),
            new MyMethod_2(),
        new MyMethod_3(),
        new MyMethod_4(),
        new MyMethod_5(),
        new MyMethod_6(),
        new MyMethod_7(),

    };
    }
    
   
    static public void main(String[] args)  {  // open squig begins the method
        methods();
        menu(); // 'coder' defined method/function call to a different code block
    } // close squig ends the method.  What did this method do?

    /**
     * menu - method that is activated by main, this will perform Java code
     */
    public static void menu() {
        //Primitive types: AP CSA Unit 1 
        int selection;  //user selection variable of type Inteteger

        //Using a Class: AP CSA Unit 2
        //Scanner is well know Java class for text based input
        Scanner scan = new Scanner(System.in);  //defining an object to scan/get input from user, notice the use of "new", this means you are making an object of type Scanner.

        //System.out.println -  A Class or Static method call that is used to output a message to the terminal.  
        //The block of outputs below is used to present a menu to the user. 
        System.out.println("-------------------------\n");
        System.out.println("Choose from these choices");
        System.out.println("-------------------------\n");
        System.out.println("1 - Hello");
        System.out.println("2 - Printy");
        System.out.println("3 - Loopy");
        System.out.println("4 - Classy Print");
        System.out.println("5 - Classy Poem");
        System.out.println("6 - Binary");
        System.out.println("7 - Termy");
        System.out.println("0 - Quit");

        //Using Scanner Class to get integer as input
        selection = scan.nextInt();  //Using nextInt() method to get an integer value
        MyMethod[selection].run();

        //Control Statements: AP CSA Unit 3
        //Switch or Switch/Case is used to evaluate the input and execute the case that matches the selection.
        /*
        switch (selection) {
            case 0:
                return;
            case 1:
                //Prints message to console/terminal
                System.out.println("Hello, World of Monkeys!");
                break;
            case 2:
                //Using a Class: AP CSA Unit 2
                //Run Printy main method with null parameter
                Printy.main(null);
                break;
            case 3:
                //Using a Class: AP CSA Unit 2
                //Run MonkeyLoop() constructor and run a method from temporary object, defined in class
                new MonkeyLoop().printPoem();
                break;
            case 4:
                //Using a Class: AP CSA Unit 2
                //Run MonkeyList() constructor and run a method from temporary object, defined in class
                new MonkeyList().print();
                break;
            case 5:
                //Using a Class: AP CSA Unit 2
                //Create object to run methods from Classy.java
                MonkeyList ml = new MonkeyList();
                ml.print();
                ml.printPoem();
                break;

            case 6:
                //Using a Class: AP CSA Unit 2
                //Run Biny main method with null parameter
                Biny.main(null);
                break;

            case 7:
                //Run Termy main method with null parameter
                Termy.main(null);
                break;
                    
            default:
                //Prints error message from console
                System.out.println("Unexpected choice, try again.");
        }
        */

        //Recursion: AP CSA requirement 10 
        //Calling the menu() method inside of the menu() code block is called recursion.
        //Using recursion we provide the ability to stay in program and select and additional option.
        //Repeating an operation is often called iteration.  Recursion is a special form of iteration.
        menu();
    }

}

class MyMethod{
    public void run()
    { 
        return;
    }
}

class MyMethod_0 extends MyMethod
{
    public void run()
    {
        return;
    }
}

class MyMethod_1 extends MyMethod
{
    public void run()
    {
        System.out.println("Hello, World of Monkeys!");
    }
}

class MyMethod_2 extends MyMethod
{
    public void run()
    {
        Printy.main(null);
    }
}

class MyMethod_3 extends MyMethod
{
    public void run()
    {
        new MonkeyLoop().printPoem();
}


class MyMethod_4 extends MyMethod
{
    public void run()
    {
        new MonkeyList().print();
    }
}


class MyMethod_5 extends MyMethod
{
    public void run()
    {
        MonkeyList ml = new MonkeyList();
        ml.print();
        ml.printPoem();    
}


class MyMethod_6 extends MyMethod
{
    public void run()
    {
        Biny.main(null);

    }
}


class MyMethod_7 extends MyMethod
{
    public void run()
    {
        Termy.main(null);
    }
}

```


## Challenge 2: Pass-by-Value & Int-By-Value 

**Challenge**: Write a Java Class with Method(s) to swap two numbers and add to Menu. Key learning 1: Pass-by-Value and Pass-by-Reference are two key concepts when passing parameters through code, to do a Swap you will need to consider changing value in the referenced objects. Key learning 2: Swap is a fundamental concept when sorting data. Key learning 3: start working with toString method, this method is used to represent data in Class using a formatted String. Here is some starter code on creating a Class to swap values by reference by creating your own data type...

**Status:** Complete & running

```java

public class IntByReference {
    private int value;

    // Hack: create IntByReference, swapToLowHighOrder and toString methods
    public IntByReference(int num) {
        value = num; 
    }
    
    public String toString() {
        return ("" + value); 
    }
    
    public int getValue() { //value is a private variable, have to use get method 
        return value; 
    }
    
    //b is of type IntByReferece but value is of type int and is a private variable, so we can't directly assign b to value.
    //so...create a setValue method 
    public void setValue(int num) {  
        value = num;
    }
    
    public void swapToLowHighOrder(IntByReference b){
        int preserve = b.getValue(); //save the original value of b 
        if (value > b.getValue()) {  //check for greater value
            b.setValue(value);    
            value = preserve;    //swap values
        }
    }

    // static method that enables me to see numbers swapped by reference (before, after)
    public static void swapper(int n0, int n1) {
        IntByReference a = new IntByReference(n0);
        IntByReference b = new IntByReference(n1);
        
        System.out.println("Before: " + a + " " + b);
        
        a.swapToLowHighOrder(b);  // conditionally build swap method to change values of a, b
        System.out.println("After: " + a + " " + b);
        System.out.println();
    }

    // static main method that provides some simple test cases
    public static void main(String[] ags) {
        IntByReference.swapper(21, 16);
        IntByReference.swapper(16, 21);
        IntByReference.swapper(16, -1);
    }
}

```

## Challenge 3: Print Matrix (Keypad & Number Systems)

**Challenge:** Write a Java program to print a formatted matrix in ways shown below, add to menu. Arrays and nested loops are fundamental to data structures. Key learning 1: use the toString method to format and output String, using toString is a common way to see the data inside and object. Key learning 2: college board requires familiarity with 2D-arrays, accessing cells using nested for loops is standard way to extract data from a matrix.

**Status:** complete and running

```java
public class Matrix {
    private final int[][] matrix;

    // store matrix
    public Matrix(int[][] matrix) {
        this.matrix = matrix;
    }

    // Hack: create toString method using nested for loops to format output of a matrix
    //use hexadecimal so the output has letters in place of numbers greater than 9 

    public String toString() {
        String[] hexArray = {"0", "1", "2", "3", "4", "5", "6", "7", "8", "9",   
                            "a","b", "c","d", "e", "f",};
        String string = ""; 
        for (int[] innerMatrix : matrix)  //loop for keypad
        {
            for (int val : innerMatrix) 
            {
                //check if number falls within the hexadecimal array to assign it the corresponding number or letter 
                if (val >= 0 && val < 16) {
                    string += hexArray[val] + " "; 
                }
                
                else  //negative numbers are replaced with spaces  
                {
                    string += "  "; 
                }
            }
            string += "\n"; 
            //System.out.println(" ");
        }
        
        string += "\n"; 
        
        for (int i = matrix.length-1; i >= 0; i--)  //loop for number systems
        {
            for (int j = matrix[i].length-1; j >= 0; j--) 
            {
                if ((matrix[i][j] >= 0) && (matrix[i][j] < 16) ){
                    string += hexArray[matrix[i][j]] + " ";
                }
                
                else
                {
                    string += "  "; 
                }
            }
            string += "\n"; 
        }
        
        return string; 
    }

    // declare and initialize a matrix for a keypad
    static int[][] keypad() {
        return new int[][]{ { 1, 2, 3 }, { 4, 5, 6 }, { 7, 8, 9 }, {-1, 0, -1} };
    }

    // declare and initialize a random length arrays
    static int[][] numbers() {
        return new int[][]{ { 0, 1 },
                { 0, 1, 2, 3, 4, 5, 6, 7, 8, 9 },
                { 0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15 } };
    }

    // tester method for matrix formatting
    public static void main(String[] args) {
        Matrix m0 = new Matrix(keypad());
        System.out.println("Keypad:");
        //System.out.println(m0);
        System.out.println(m0.toString());

        Matrix m1 = new Matrix(numbers());
        System.out.println("Numbers Systems:");
        System.out.println(m1);
    }

}

```