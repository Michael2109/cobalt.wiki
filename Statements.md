Logic for performing if or while loop statements   

if(x < 10): Compiles correctly      
   
if(10 + x < 10): Won't compile!     
   
##Current Method   
1. Split the string within the parenthesis     
2. Get the value of the variable   
3. Add both values to the stack and then compare   

##New Method!
1. Split into the operators, values and variables   
2. If more than 1 value/variable on the left side of the "<" loop through two values/variables at a time, generate a block for each type, add them to the stack and perform the operation to them by calling the openingCode/closingCode methods and storing it to a string.    
3. Store this value at the end and do the same for the right side   
4. Add both values to the stack and then compare   