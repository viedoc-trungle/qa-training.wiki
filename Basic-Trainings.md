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

5. Delacre 2 arrays:
- The first array contains random integer numbers.
- The second array contains random integer numbers not higher than the size of the first array
Example: 
int[] data = new int[12] { 1263, 345, 4596, 234, 456, 234, 456, 56, 324, 234, 456, 3234 };
int[] occurances = new int[45] { 11, 6, 8, 3, 7... };
Write a program to update the data for the first array based on the second array. The new value will be the sum of the original value and the position of all the iterators on the second array which have the value equal the the position of it.

6. Calculate long number strings
- Have an array with 10 elements, each element is a string that contains random number from 0-9 with length = 50
ex: 95004675748455292555875151599490838845054623777714
Using this online page to generate number string: http://www.unit-conversion.info/texttools/random-string-generator/
- Print first 10 numbers of total of 10 strings above


