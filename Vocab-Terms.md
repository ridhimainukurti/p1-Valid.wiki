**List of tech terms required to show FRQ year-to-date competency** - [QUIZLET](https://quizlet.com/_ay9blo?x=1qqt&i=3uxgv1)
* **Casting, specifically for Division**
     - Casting lets you change variables into different types
     - When dividing, you need to cast one of the variables into a double for it to return a double
```
int currResidents = 50;
int floorTotal = 56;

double average = (double)floorTotal / currResidents;
```

* **Casting, specifically for Truncating or Rounding**
     - Casting lets you change variables into different types
     - To truncate to the nearest decimal, change the result to an integer using (int)
```
double doubleVal = 7.4;

// Our 'intVal' variable is now '7'
int intVal = (int)doubleVal;
```

* **Wrapper Classes, why wrap int, double**
     - A wrapper is a built-in object type that exists for every built-in object type. These allow you to specify the specific object type that you’ll be working with.Specify what variable is going to before primitive data types like ____. For lists and arrays, they store only objects. 
 
     - You need to wrap classes because when doing math operations with integers and doubles, it will round/truncate or be accurate depending on what type of object is passed in
```
public class Main {
  public static void main(String[] args) {
    Integer myInt = 5;
    Double myDouble = 5.99;
    Character myChar = 'A';
    System.out.println(myInt);
    System.out.println(myDouble);
    System.out.println(myChar);
  }
}
```

* **Concatenation, rules on mixed type Concatenation**
     - In java, you can concatenate strings with the “+” or using String.concat. 
     - The concat() method only accepts strings, while the “+” operator converts any given arguments to strings using the built in toString() method

```
String firstName = "Fred";
String lastName = "Flinstone";
String fullName = firstName + " " + lastName;
```

* **Math class, specifically Random usage**
     - The java math class allows you to perform lots of math tasks on numbers
     - Random allows you to generate random numbers.
`int randomNum = (int)(Math.random() * 101);  // generates a random number between 0 and 100`

* _Compound Boolean Expression:_ used to check multiple values in a single statement and resolved to a single true or false
     - Compound boolean expressions allow you to join multiple expressions using the And(&&), Or(||) and Not(!) Operators
     - And returns True if both values are true
     - Or returns True if one of the values are true
     - Not returns True if the value is False
     - Compound boolean expressions can be evaluated using truth tables
```
if (x > 0 && (y / x) == 3)
{
   System.out.println("first case");
}
else
{
   System.out.println("second case");
}
```
What is printed when the following code executes and x has been set to 3 and y has been set to 9? A: "first case"

* _Truth Tables:_ used to determine if a propositional expression is true or false for all input values that are logically void, one is yes, zero is no.

![](http://ntci.on.ca/compsci/java/ch3/106.JPG)

* _De Morgan's Law:_ states the following: !(A & B) = !A | !B   
!(A | B) = !A & !B!
![](https://runestone.academy/ns/books/published//csjava/_images/demorgan.png)
* _Comparing Numbers:_ When comparing integer values in java, we use the equals() method or == (equals operator). The equals() method checks the integer values only and if it is primitive or non-primitive. The == operator checks reference equality of two integer objects. 
```
import java.util.Scanner;
public class VocabEx {
 public static void main( String args[] )    
    {
        // create Scanner to obtain input from command window       
        Scanner input = new Scanner(System.in);
        int number1; // first number to compare       
        int number2; // second number to compare  
      
        System.out.print( "Input first integer: " ); // prompt        
        number1 = input.nextInt(); // read first number from user   
 
        System.out.print( "Input second integer: " ); // prompt        
        number2 = input.nextInt(); // read second number from user               
        
        if ( number1 == number2 )           
            System.out.printf( "%d == %d\n", number1, number2 );  
        if ( number1 != number2 )          
            System.out.printf( "%d != %d\n", number1, number2 );  
        if ( number1 < number2 )          
            System.out.printf( "%d < %d\n", number1, number2 );  
        if ( number1 > number2 )          
            System.out.printf( "%d > %d\n", number1, number2 );  
        if ( number1 <= number2 )          
            System.out.printf( "%d <= %d\n", number1, number2 );  
        if ( number1 >= number2 )          
            System.out.printf( "%d >= %d\n", number1, number2 );  
    }
  }
```
* _Comparing Strings:_ If you want to test if two strings have the same value, you should use the == method. It checks for null before calling .equals() so you don't have to 
   - Code Example: 
```
public class CompareStrings {

    public static void main(String[] args) {

        String style = "Bold";
        String style2 = "Bold";

        if(style.equals(style2))
            System.out.println("Equal");
        else
            System.out.println("Not Equal");
    }
}
```
* _Comparing Objects:_ In Java, the == operator compares that two references are identical or not. Whereas the equals() method compares two objects. Objects are equal when they have the same state (usually comparing variables). Objects are identical when they share the class identity.

* **for loop, enhanced for loop**
   - for loops run a statement until the condition is no longer true 
   - an enhanced for loop iterates through an array or an arraylist
      - format: `for(dataType item : array) {command}`
   - Code: [FRQ6](https://replit.com/@ridhimainukurti/Unit6Frqnew#Main.java)
   - Code Example: 
```
for(String word : words){
   //lastIndexOf method allows to search for strings in array that have the last 3 letters as "ing" to be printed
   if(word.lastIndexOf("ing") == word.length() - 3){
        System.out.println(word);
     }
  }
```
* **while loop versus do while loop**
    - A while loop repeats a certain set of commands assuming the one condition it is based upon is true
    - A do while loop the condition that is checked comes after the set of commands, thus the iteration occurs at least once
    - Code: [FRQ6 Question 2](https://replit.com/@avabrooks/APCSA-FRQs#com/Payroll.java)
    - Code Example: 
```
public static void main(String[] args) {    
    int i=1;    
    do{    
        System.out.println(i);    
    i++;    
    }while(i<=10);    
}    
```
* **nested loops**
     - nested loops are loops that are located within another 
     - Code: [FRQ 6](https://replit.com/@avabrooks/APCSA-FRQs#com/Payroll.java)
     - Code Example: 
```
for (int i = 1; i < itemsSold.length ; i++){
      sumOfItemsSold += itemsSold[i];
      if(itemsSold[i] > highest)
      highest = itemsSold[i];
      if(itemsSold[i] < lowest )
        lowest = itemsSold[i];
      }

    bonusThreshold = (sumOfItemsSold - lowest - highest ) / (itemsSold.length -2.0);
    return bonusThreshold;
  }
```

* **Creating a Class, describe Naming Conventions**
     - A class is an object constructor, thus why practically everything in Java is associated with classes as it is an object-oriented language 
     - Classes must be given a name
     - Classes can be declared as public, private, or neither, which can affect which classes can be used/accessed outside/inside the class
     - Code: [FRQ 6](https://replit.com/@avabrooks/APCSA-FRQs#com/Payroll.java)
     - Code Example: 
```
public class Main {
    public static void main(String[] args) {
        SpringApplication.run(Main.class, args);
    }

}
```

* **Constructor, describe why there is no return**
     - The purpose of the constructor is to initialize new objects before they are used, thus there is no return
     - Code: [FRQ 5](https://replit.com/@avabrooks/APCSA-FRQs#com/Invitation.java)
     - Code Example: 
      
```
public class Dinner {
    private boolean rsvp;
    private int selection;
    private String option1;
    private String option2;
    private String finalString;
}
``` 
* **Accessor methods, relationship to getter**
     - Accessor methods allow a way to get the values of each instance variable from outside the class 
     - Sometimes labeled as GetValue()
     - Code: [FRQ 5](https://replit.com/@avabrooks/APCSA-FRQs#com/Invitation.java)
          - Code Example: 
``` 
public String getHostName(){
  return hostName;
}
```  
* **Mutator methods, relationship to setter, describe void return type**
      - Mutator methods change the values of instance variables by changing the values of instance variables
     - The setter sets all the variables of an instance of a class. The mutator method allows changes to the variables after the class is initialized with the setter.
     - If a class has no mutator methods, then it’s immutable & void return type means that no value is passed back.

     - Code Example: 
```
class ExampleTemplate {

    //Instance variable declaration
    private typeOfVar varName;

    // Mutator (setter) method template
    public void setVarName(typeOfVar newValue)
    {
       varName = newValue;
    }
}
```

 * **Big O notation (Hash map, Binary Search, Single loop, Nested Loop)**
![o notation graph](https://github.com/ridhimainukurti/p1-Valid/blob/99c31c82e94bcb9e5952c8a80e7e2a5374eb0793/src/main/resources/static/images/oNotation.PNG)
     - Big O notation helps organize the efficiency of sorting algorithms. O(n) means that the time it takes for the algorithm to execute will increase proportionally to the size of the dataset. When the number is lower, it means the algorithm is more efficient (especially with larger datasets). When the number is higher, it means that it will slow as the data gets larger, and that the algorithm shouldn’t be used when you know there’s going to be lots of data
     - Hashmaps store data in key/value pairs. It’s an object that can be imported. Notation: O(1)
     - Binary Search. In a sorted list, divide the search interval in half until the value is found. Notation: O(log n)
     - Single Loop. This is essentially a for or a while loop. These run a finite (n) number of times, so they’re O(n)
     - Nested Loop. Since this is a loop within a loop, it’s O(n^2)
     - Code: [link](https://github.com/ridhimainukurti/p1-Valid/blob/master/src/main/java/com/nighthawk/csa/data/ValidUserSqlMvcController.java#:~:text=%40GetMapping(%22/hashmap%22),%7D)

* **Static variables, Class variables**
     - static variable synonymously known as class variables are values that will be consistent for all objects within the class. They belong to the class not a particular instance.  
     - Code: [FRQ 5](https://replit.com/@MistyLavender/Natasha-FRQs#PasswordGenerator.java)
     - Code Example: 
``` 
public class StaticVariableDemo {  
    public static int i;
    public static int j = 20;

    public StaticVariableDemo() {}
}
``` 
* **Static methods, Class methods**
     - methods that can be called without having to create an object of the class. Instead they reference directly to the class name.  
     - Code: [FRQ 5](https://replit.com/@MistyLavender/Natasha-FRQs#PasswordGenerator.java)
     - Code Example: 
```
public static void geek(String name)
{
 // code to be executed....
}
```
* **this Keyword**
     - refers to the current object or constructor within a class   
     - Code Example: 
```
public class Main {
  int x;

  public Main(int x) {
    this.x = x;
  }
```

* ** main method, tester methods**
     - The main method is the entry point that runs in order from top to bottom
     - Depending on the context, there’s lots of different definitions of a tester method
          - A tester method is a method that starts with @Test and tests to see if the other methods of the class create desired outcomes
          - A tester class contains the main function from where the program starts running
     - Code: [link](https://github.com/ridhimainukurti/p1-Valid/blob/master/src/main/java/com/nighthawk/csa/Main.java)

* **Inheritance, extends**
     - Inheritance is when there are classes that share the properties of another class
     - The “extends” keyword is used to create a subclass. All subclasses share variables and methods of the superclass class. 
     - Uses the @Override keyword

     - code: [link](https://github.com/ridhimainukurti/p1-Valid/blob/master/src/main/java/com/nighthawk/csa/data/SQL/UserJpaRepository.java)
```
public class A {
// this is the superclass
}

public class B extends A {
// this is the subclass
}
```

* **Subclass constructor, super Keyword**
     - super calls to the parent class constructor (super within child class calls to parent class) 
     - Code: [Project](https://github.com/ridhimainukurti/p1-Valid/blob/master/src/main/java/com/nighthawk/csa/data/DataOps/genericDataModel/Animal.java#L20)

* **Overloading a method, same name different parameters**
     - having one method from a class with the same name that has different argument lists (different parameters passed)  
     - Code: [FRQ 5](https://replit.com/@MistyLavender/Natasha-FRQs#PasswordGenerator.java)
     - Code Example: 
``` 
class DisplayOverloading
{
    public void disp(char c)
    {
         System.out.println(c);
    }
    public void disp(char c, int num)  
    {
         System.out.println(c + " "+num);
    }
}
``` 

* **Overriding a method, same signature of a method**
     - The opposite of overloading
     - Overriding is when the method will have the same parameters, but the implementations are different
```
@Override
  public double Area() {
    return sideOne * sideTwo; // from the constructor length is sideOne and width is sideTwo
  }
```

* **Abstract Class, Abstract Method**
     - can't be instantiated but can be subclassed (or extended to a subclass). There is no implementation within the class just the method signature.
     - Code: [Project](https://github.com/ridhimainukurti/p1-Valid/blob/master/src/main/java/com/nighthawk/csa/data/DataOps/genericDataModel/Generics.java)
     - Code Example: 
``` 
abstract class Animal {
  public abstract void animalSound();
  public void sleep() {
    System.out.println("Zzz");
  }
}
``` 

* **Object superclass methods: toString(), compare(), clone()**
     - The object class is the superclass of all other classes in java, and is part of the built in java.land package. 
     - All classes will inherit from Object if a parent class isn’t specified. Object has the following build in methods:
          - toString() converts the object into a string (it’s commonly overridden to be more helpful)
          - The compare(object1, object 2) method takes you objects. It returns 0 if they’re equal, -1 if object 2 is larger than object 1 and -1 if object 1 is larger than object 2
          - clone() creates an exact copy of an object with the same fields and contents. 

* Late binding of object, referencing superclass object, ie Animal a = new Chicken(); Animal b = new Goat();
     - In Dynamic binding compiler doesn’t decide the method to be called. Another example is dynamic binding
     - In the given examples, the superclass is set as the object type when initializing the subclass. 
     - ![](https://javaconceptoftheday.com/wp-content/uploads/2014/11/Binding.png)
* Polymorphism: any of overloading, overriding, late binding
     - Polymorphism means when the same object can take multiple forms
     - Overloading is when the parameters are different but the methods for the subclass and superclass do the same thing. 
     - Overriding is when the same method can be used across multiple objects with different actions
     - Dynamic, also known as late binding is when the proper method implementation is chosen when the program is running instead of when the program is being compiled


**List of tech terms required to show PBL year-to-date competency**
* Web API, REST, FETCH, Async, Request, Response
     - A web api is an API that can be accessed using the HTTP Protocol
     - REST api is an API that conforms to the architecture of RESTful services. They follow the following architecture:
          - GET to retrieve a record
          - POST to create one
          - PUT to update a record
          - DELETE to request to delete one
     - Link to code in PBL: [link](https://github.com/ridhimainukurti/p1-Valid/blob/master/src/main/java/com/nighthawk/csa/data/ValidUserSqlMvcController.java#:~:text=%40RequestMapping(value%20%3D%20%22/api/user_search,%7D) )

* CRUD
     - CRUD operations are the four functions that are needed to implement a storage application (in our case a database): Create, Read, Update, and Delete
     - Link to code in PBL: [link](https://github.com/ridhimainukurti/p1-Valid/blob/master/src/main/java/com/nighthawk/csa/data/ValidUserSqlMvcController.java#:~:text=//%20CRUD%20OPERATIONS-,//%20Create,%7D,-//%20CRUD%20OPERATIONS%20END)