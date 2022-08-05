1. Write a console program to sum 2 integer numbers. The numbers can be input from commandline.

2. Improve the program above with the operator also passed from commandline. Supported operators: sum, subtract, multiply, divide.

3. Improve the program above to separate concerns to different methods/classes. The ideal flow of the program should looks like this(in pseudo code):
```
var input = ParseInput();
Console.WriteLine(input.Calculate());
```

4. Write a program to input 2 strings. Without using any library functions provided by C#, return the following information:
- Is string #2 a substring of #1.
- If string #2 a substring of #1, how many time it appear in #1.