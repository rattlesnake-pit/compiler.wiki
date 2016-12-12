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


