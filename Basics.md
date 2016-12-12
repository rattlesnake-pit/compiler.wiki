## Language Basics
Through some examples, we will show the basic syntax for the rattlesnake language. Let's start with a simple hello world  
```
{
  string b(11)
  b = "hello world"
  print(b)
}
```  
So the first thing you'll notice is that our program start with a bracket and end with a bracket, every segment of code is divided by brackets, so they are the ones that define the scope of the program, make sure you have a closing bracket for every opening bracket.

After that we have our string declaration, string size needs to be defined when declaring the variable, this is followed by the variable assignment and the print function. As you can see rattlesnake does not require semi-colons to know when a statement ends. Nevertheless semi-colons are used when you want to do multiple statements in one line for example

```
{
  string b(5); int x
}
```  

## Variable declarations
In our hello world and general structure of the program explanations we showed how to declare a string and an integer, here we'll show and explain all the data types that are used in rattlesnake and how to declare each type.


***
|Data Type | Declaration | Assignment|
|----------|-------------|-----------|
|Integer   | int foo     | foo = 5   |
|----------|-------------|-----------|




 --- NOTES --------------------------                
    Always start with: {                      
    And end with: }     
                      
    --- Declarations -------------------                     
    int a                                 
    double b                               
    string (varname)(length)                                       
    float d                                                       
    int [arraysize] e                               
    string [arraysize] f (length)                   
    int a; double b; String c   
                                       
    --- Variable assignment ------------                                 
    int a                                                           
    a = 3                                                           
    String b                                                       
    b (5) = "hello"                                                     
                                                           
    float c                                                        
    c = 5.5                                                        
                                                          
    int [2] array                                                  
    array [0] = 3                          
    array [1]= array [0]      
                                         
    --- Read and print  -----------------                               
    read(word)                                                     
    read(integer)                                                  
    read(double)                                                 
    print(word)                                       
    print(variables)                             
    :) be happy and enjoy!       
                                       
    --- Loops  and conditionals ---------                                    
    1)for                                                           
    
    int y; int z                                                  
    z = 3                                                         
    string word(10)                                               
    string[5] words(10)                          
    for (y =0; y <= z; y=y+1)                     
    { 
       read(word)
       words[y] = word                                            
    }   
    print(word)                                                   
    print(y)                                                       
    
   
    2)while                             
  
    int y; int z                            
    z = 3                                                         
    y = 0                                                          
    while(y <= z)                                                  
    {
       read(word)
       words[y] = word                            
       y = y + 1                                                  
    } 
    print(word)                                                     
    print(y)                                      
   
    3)if                              
    
    int a;int b
    a = 0
    if(a=0)
    {
      a=a+1
      print(a)
    }
    
    4)else                              
    
    int a;int b
    a = 0
    if(a=0)
    {
      a=a+1
      print(a)
    }
    else
    {
      a=a+2
        print(a)
    }