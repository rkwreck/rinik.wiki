## Challenge 1: Menu
**Challenge:** Write a new/alternative menu using Java with a data structure, try, and catch. Here is a sample in Python, that work off an options list. List is formatted as {0: ["Title", Method]}. Instead of Method you may want pass an object and have a standard method to be run, perhaps have a late binding Class that abstracts a required method. Use your learning to figure out a dynamic menu, versus fixed content menu illustrated above.


## Challenge 2: Pass-by-Value & Int-By-Value 
**Challenge**: Write a Java Class with Method(s) to swap two numbers and add to Menu. Key learning 1: Pass-by-Value and Pass-by-Reference are two key concepts when passing parameters through code, to do a Swap you will need to consider changing value in the referenced objects. Key learning 2: Swap is a fundamental concept when sorting data. Key learning 3: start working with toString method, this method is used to represent data in Class using a formatted String. Here is some starter code on creating a Class to swap values by reference by creating your own data type...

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
    
    //b is of type IntByReferece but value is of type int, so we can't assign b the value of value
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