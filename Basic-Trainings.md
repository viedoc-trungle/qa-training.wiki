1. Write a console program to sum 2 integer numbers. The numbers can be input from commandline.

2. Improve the program above with the operator also passed from commandline. Supported operators: sum, subtract, multiply, divide.

3. Improve the program above to separate concerns to different methods/classes. The ideal flow of the program should looks like this(in pseudo code):
```
var input = ParseInput();
Console.WriteLine(input.Calculate());
```