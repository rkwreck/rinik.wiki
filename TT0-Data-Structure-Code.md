## Challenge 1: Menu

## Challenge 2: Pass-by-Value & Int-By-Value 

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