# EX-05 Program to Perform Basic Left Shift Operation

## AIM:
To write a C program that performs a bitwise left shift operation on the integer number 44 by 3 positions.

## ALGORITHM:

1. Start
2. Declare an integer variable num and assign the value 44 to it.
3. Perform a left shift operation on num by 3 positions using the operator <<:

    a. num << 3
5. Print the result of the left shift operation using printf().
6. Stop

## PROGRAM:
```
#include <stdio.h>

int main()
{
    int num = 44;
    printf("After Left Shift Operation value of a is: %d",num<<3);
}
```

## OUTPUT:
<img width="690" height="102" alt="image" src="https://github.com/user-attachments/assets/4337a609-6809-4071-864d-cd042209dd1f" />


## RESULT:
The program successfully performs a bitwise left shift on the number 44 by 3 positions, resulting in 352.
