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
|Integer   | int foo     | foo = 5 \| foo = bar|
|String    | string foo(5) | foo = "hi" \| foo = bar| 
|Float     | float foo | foo = 5.5 \| foo = bar|
|Integer Array| int[10] foo| foo[0] = bar \| foo[1] = 0|
|String Array| string[10] foo(5)| foo[0] = "hi" \| foo[0] = foo[1] \| foo[0] = bar|
|Float Array| float[5] foo| foo[0] = 5.5 \| foo[1] = foo[0] \| foo[0] = bar|

## Conditions and loops

### if  
if statement is defined by the reserved word **if** followed by a parenthesis, boolean expression, then a closing parenthesis, after that a block of code enclosed in brackets defines the instructions that will be executed if the statement is true.  

Example:  
```
{
  int x
  int y
  x = 2
  y = x
  if(x == y)
  {
    print(x)
  }
}
```

This will print x since y and x are the same. Anything that's inside of the matching brackets after the if is to be executed if the boolean expression is true

### else

The else statement is executed when the if the boolean expression in the if is false
Example: 
```
{
  int x
  int y 
  x = 2
  y = 5
  if(x == y)
  {
    print(x)
  }
  else
  {
    print(y)
  }

}
```
The result of running this program would be to print the number 5

### While loop
While works very similar to other languages like java/C/C++, it starts with the keyword while, followed by parentesis, a conditional statement and closed by parenthesis, then followed by open brackets a code block and matching brackets.  
Example:

```
{
  int x
  x = 0
  while(x < 10)
  {
    print(x)
    x = x + 1
  }
}
```

### For loop
The for loop is very similar to languages like java/C/C++ with one difference, you can't declare new variables inside the for loop function. Example:

```
{
  int x
  for(x = 0; x < 1; x = x + 1)
  {
    print(x)
  }
}
```
This is completely acceptable rattlesnake syntax  


```
{
  for(int i = 0; i < 1; i = i + 1)
  {
    print(i)
  }
}
```
This is **not** acceptable rattlesnake syntax


## Other

Most of these things have been shown in our code examples, but in case they were not exactly clear they will be added in here.  

* Read and Print
  * read(word)
  * read(integer)
  * read(double)
  * print(word)
  * print(variables)

Read and print accept any kind of variable, print let's you print constants as well.

For example with arrays:

```
{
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
}
```
