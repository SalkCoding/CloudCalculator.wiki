# Overview

+ A calculator program that uses multithreading to communicate simultaneously with multiple clients and use this to calculate the four mathematical arithmetic expressions.
+ Support positive and negative number!
Also, you can use double type number!
+ No maximum or minimum limit, no floating point error.

***
# Protocol explain
### Request format

[number] [operator] [number] <br>
E.g., 10 + 20, -0.7 / 1.681, 9681 SUB 1684, 9 mUL 74

Operator list
|Operate|Operator (ignore case)|
|---|:---:|
|Add|+, ADD|
|Subtract|-, SUB|
|Multiply|*, MUL|
|Divide|/, DIV|
***

### Response format

If it is a normal operation, the calculated value is returned. Otherwise, the message below is returned.
***

### Bad request response
<table>
    <tr>
        <td>Exception</td>
        <td>Reason</td>
        <td>Error Message</td>
    </tr>
    <tr>
        <td rowspan="5">IllegalArgumentException</td>
        <td>Requested too few arguments (args < 3)</td>
        <td>Too few arguments</td>
    </tr>
    <tr>
        <td>Requested too many arguments (args > 3)</td>
        <td>Too many arguments</td>
    </tr>
    <tr>
        <td>The first argument must be a numeric but the given argument aren't</td>
        <td>First argument must be a number</td>
    </tr>
    <tr>
        <td>The second argument must be an operator but the given argument aren't</td>
        <td>Second argument must be an arithmetic operator</td>
    </tr>
    <tr>
        <td>The Third argument must be a numeric but the given argument aren't</td>
        <td>Third argument must be a number</td>
    </tr>
    <tr>
        <td rowspan="2">ArithmeticException</td>
        <td>Tried to perform 0 / 0</td>
        <td>Division undefined</td>
    </tr>
    <tr>
        <td>Tried to perform a number divide by 0</td>
        <td>Division by zero</td>
    </tr>
</table>

***

# Class Diagram

### Server side
![image](https://github.com/SalkCoding/CloudCalculator/assets/27879670/38912760-8ea9-4b84-a040-10f7ffad741b)

### Client side
![image](https://github.com/SalkCoding/CloudCalculator/assets/27879670/78e672ce-ac01-4646-a984-73b99d92eb68)

***

# Sequence diagram

![image](https://github.com/SalkCoding/CloudCalculator/assets/27879670/c9c9def0-34a7-45fe-a30b-5e10868e060a)

