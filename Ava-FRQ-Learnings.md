* FRQ 2
    * displaying sequences
    * creating sequences
    * changing sequences
       * inserting segments into sequences
       * removing segments from sequences
       * inserting at a certain index
<br>
`public String removeSegment(String segment){      
      this.sequence = sequence.replaceFirst(segment, "");
      return this.sequence;`


* FRQ 3
    * understanding the 'this' keyword 
    * practice with multiple if statements
    * comparing strings

<br>
`public void printFoodSelection() {
      if (selection == 1) {
        System.out.println("beef.");
      }else if (selection == 2) {
        System.out.println("chicken.");
      }else if (selection == 3) {
        System.out.println("pasta.");
      }else {
        System.out.println("fish.");
      }`
<br>

`public FRQ3(boolean rsvp, int selection, String option1, String option2){
      this.rsvp = rsvp;
      this.selection = selection;
      this.option1 = option1;
      this.option2 = option2;
    }`

* FRQ 4
    * finding repeating sequences within strings 
    * using nested loops
    * comparing integers
<br>
` public String lcp(String str) {   
        String lrs="";  
        int n = str.length();  
        for(int i = 0; i < n; i++){  
            for(int j = i+1; j < n; j++){  
                //Checks for the largest common factors in every substring  
                String x = lcp(str.substring(i,n),str.substring(j,n));  
                //If the current prefix is greater than previous one   
                //then it takes the current one as longest repeating sequence  
                if(x.length() > lrs.length()) lrs=x;    
            }  
        }  
        return lrs;   `

* FRQ 5
    * using random
    * using getters with inputs through the console 
    * using multiple variables within java with multiple getters to print a final statement after calling different methods
<br>
`public String getHostName(String hostName){
		System.out.println(hostName);
		return hostName;
	}`

* FRQ6 
    * using loops to iterate through arrays
    * using the 'lastIndexOf' method to return a specified value in the inputted string
    * creating a scanner object within the menu 
    * splitting items in an inputted list with commas to be inputted into an array
    * using inputted array to perform calculations

* FRQ7 
    * using setters
    * using getters for indexes 
    * using toArray()
    * using loops for ArrayLists

* FRQ8 
    * using 2D arrays 
    * using boolean variables for arrays 
    * continued use of getter
* FRQ9
    * using toString() method
    * understanding inheritance
       * extends 
       * parent class vs. child class
       * using variables and methods within a parent class 

* FRQ10 
    * using recursion for math operations
    * getting inputs to perform various math operations 