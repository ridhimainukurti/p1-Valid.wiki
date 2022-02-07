# Learnings from FRQS:

### [FRQS Link](https://replit.com/@ridhimainukurti/FRQs#Readme.MD) and [FRQ Run Guidelines](https://github.com/ridhimainukurti/p1-Valid/blob/master/RidhimaFRQFolder/FRQReadme.md)

### FRQ 2 Strings

* deals with the insertsegment method: essentially inserts a segment at the specified location (position) within the string 
* Also deals with the String Buffer which is appending certain characters to the end of the string 
* toString(): which is an in built method that returns the result as a String. Therefore can covert objects to a String object
```
public String insertSegment(String segment, int index){
      StringBuffer sb = new StringBuffer(this.sequence);
      sb.insert(index + 1, segment);
      this.sequence = sb.toString();
      return this.sequence;
```

### FRQ 3 If statements 

* deals with if statements which is a conditional where you pass a certain condition and only when that condition is true does it execute the following piece of code (implementation) underneath 
* Also deals with the equals() method which compares the objects actual content. So it sees if the information within the object1 and object2 are identical. 
* data type boolean: true or false. Generally is used when you want a this or that within the code as shown below. 
```
public void compareOptions(){
      if(option1.equals(option2)){
        System.out.println("true.");
      }else{
        System.out.println("false.");
      }
```

### FRQ 4 Loops 

* deals with loops which is another conditional where you satisify the condition that is statement and then execute a series of commands (implementation) up till a certain point
* Also deals with the two conditional statements in on line which is joined together with a logical operator which in this case in the && operator 
* Here we use the Math class specifically the Math.abs() method which finds the absolute value of the input you enter
```
while (round <= maxRounds && p1coins >= 3 && p2coins >= 3) {
            p1spend = getPlayer1Move(); // no parameter for this one
            p2spend = getPlayer2Move(round); // round number included
            p1coins -= p1spend; // coins spent in round
            p2coins -= p2spend; // coins spent in round
            System.out.println("Player 1 has:" + p1coins);
            System.out.println("Player 2 has:" + p2coins);
            if (p2spend == p1spend)
                p2coins++;
            else if (Math.abs(p2spend - p1spend) == 1) // difference is 1
                p2coins++;
            else
                p1coins += 2;
            round++; // increment round
            System.out.println("This is round" + round);
        }
```

### FRQ 5 Math class + Concatenations

* deals with concatenation which is just the adding of multiple strings together in order and adds variables along with the strings 
* Here we use the Math class specifically the Math.pow() method which finds the to the power of the input you enter
```
 public String pwdGen(){
    int m = (int) Math.pow(10, length - 1);
    int genlength = m + new Random().nextInt(9 * m);
    pwdCount++;
    return prefix + "." + genlength;
    
  }
```

### FRQ 6 For Loops 

* deals with for loops which are another conditional however they loop through a certain number of times based on the condition stated within the for loop
* Scanner which allows us to scan the users input and then register it within our code 
* Also see the use of lists which again store a particular objects with a certain data type which in our case was Strings again. Based on the list we can traverse through the elements using a for loop that looks at each element and then executes certain commands
```
for(int i=0; i < itemsList.length; i++){
      itemsSold [i] = Integer.parseInt(itemsList[i].strip()); 
    }
```

### FRQ 7 Array Lists

* deals with array lists which are a particular type of data collection that stores objects with a particular data type which in our case was a String of Array Lists 
* Also deals with toArray method which converts a String Array list to an array using the size of the arraylist in order to maintain the same size when converting to an array of strings 
```
public FRQ7(String firstName, String lastName){ 
  /* to be implemented in part (a) */ 
  possibleNames = new ArrayList<String>();

    for (int i=0; i < firstName.length(); i++){
      possibleNames.add(lastName + firstName.substring(0, i + 1));
    } 
  
  }
```


### FRQ 8 2D arrays 

* deals with nested for loops that have two for loops with one loop inside the other. The outside loop doesn't get executed until only the inner loop is executed. 
* Also deals with 2d Arrays which have the concept of rows and columns which have a sort of key and value pair to them. 
* Also see the use of lists which again store a particular objects with a certain data type which in our case was Strings again. Based on the list we can traverse through the elements using a for loop that looks at each element and then executes certain commands
```
public Plot getHighestYield(String c){
    Plot plot = null;
    int highest = this.farmPlots[0][0].getCropYield();
    for(int i=0;i<4;i++){
     for(int j=0;j<3;j++){
        if(farmPlots[i][j].getCropType().equalsIgnoreCase(c) && farmPlots[i][j].getCropYield()>highest){
           highest = farmPlots[i][j].getCropYield();
           plot = farmPlots[i][j];
          }
      }
    }
```


### FRQ 9 Inheritance

* deals with the parent class and child class where in our case the Book class was the parent class and the child class was the PictureBook class. 
* Also uses the super keyword which references to the parent class's instance variables and refers to those variables and executes the code for them
* Also see the uses of the extends keyword which allows the subclass to obtain the properties and behaviors of the parent class so the PictureBook subclass gets methods and instance variables from the FRQ9(parent) class. 
```
public class PictureBook extends FRQ9{
    private String illustrator;
    
    public PictureBook(String title, String author, String illustrator){
      super(title, author);
      this.illustrator = illustrator;
    }
```

### FRQ 10 Math operations

* deals with the compare operations such as having the < > or = sign which compare the values between each other. 
* Also uses the Mod function which divides the number by two in order to produce a reminder of 0. This is done to see whether the number is even or odd and to see where the number produces a reminder or not. 
```
public static int gcf(int a, int b){
    int gcf = 1;
    int smallNum = a < b ? a : b;
    for(int i = 1; i <= smallNum; i++){
        if( (a%i == 0) && (b%i == 0) ){
            gcf = i;
        }
    }
    return gcf;
  }
```