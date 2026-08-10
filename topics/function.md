# Function

1. [Function Introduction](#function-introduction)
2. [Function Declaration (Function Prototype)](#function-declaration-function-prototype)
3. [Function Definition](#function-definition)
4. [Invoking (Calling) a Function](#invoking-calling-a-function)
5. [Driver Function and Module Function](#driver-function-and-module-function)
6. [Types of Functions](#types-of-functions)
   - [Based on Source (Origin)](#based-on-source-origin)
   - [Based on Arguments and Return Value](#based-on-arguments-and-return-value)
7. [Classwork](#classwork)

## Function Introduction

In **C**, a function is a **block of code** that performs a **specific task**.

- It makes programs **modular** by **dividing a program into smaller functions**.
- It improves **readability** by **organizing code into meaningful parts**.
- Functions are executed only when they are **called (invoked)**.
- It follows **IPO [ Input → Processing → Output ]** principle.

    Here
    - **Input** = **Argument**
    - **Output** = **Return Value**

    ```mermaid
    flowchart LR
        A1["Argument 1"] --> F["Function (Processing)"]
        A2["Argument 2"] --> F
        A3["Argument (n)"] --> F
        F --> R["Return Value"]
    ```

## Function Declaration (Function Prototype)

A **function declaration** tells the compiler:

- The **function's name**
- Its **return type**
- The ``number`` and ``type`` of **parameters**

It does not contain the function body.

**Syntax:**

```c
return_type function_name(parameter_list);
```

**Example:**

```c
int add(int, int);
```

## Function Definition

A **function definition** provides the actual implementation (body) of the function.

**Syntax:**

A function follows the **Input → Processing → Output (IPO)** principle.

- **Input:** Receives data through ``parameters (arguments)``.
- **Processing:** Executes the ``statements`` inside the function body.
- **Output:** Returns a result using ``return``

```c
return_type function_name(parameter_list)
{
    // statements
    return value;   // if return_type is not void
}
```

**Example:**

```c
int add(int a, int b)
{
    return a + b;
}
```

## Invoking (Calling) a Function

**Invoking (or calling)** a function means executing the function by using its name followed by parentheses ``()``.

```c
int result;
result = add(10,20);
printf("%d",result);
```

## Driver Function and Module Function

- A **driver function** controls the program by calling other functions. In C, ``main()`` is usually the **driver function**.
- A **module function** is a function that performs a specific task and is called by the **driver function**.

```c
#include <stdio.h>

int add(int, int);   // Module function declaration

int main()            // Driver function
{
    int result = add(10, 20);
    printf("Sum = %d", result);
    return 0;
}

int add(int a, int b) // Module function
{
    return a + b;
}
```

## Types of Functions

### Based on Source (Origin)

- **Library (Built-in) functions** : e.g., ``printf()``, ``scanf()``, ``strlen()``, ``sqrt()``.
- **User-defined functions** : Functions created by the programmer to perform specific tasks.

### Based on Arguments and Return Value

| **Type**                         | **Arguments** | **Return Value** | **Example Declaration**   | **Description**                                                                 |
| -------------------------------- | ------------- | ---------------- | ------------------------- | ------------------------------------------------------------------------------- |
| 1. No arguments, No return value | No            | No               | `void display(void);`     | Performs a task without taking input or returning a result.                     |
| 2. Arguments, No return value    | Yes           | No               | `void add(int a, int b);` | Takes input from the caller but does not return a value.                        |
| 3. No arguments, Return value    | No            | Yes              | `int getNumber(void);`    | Does not take input but returns a value to the caller.                          |
| 4. Arguments, Return value       | Yes           | Yes              | `int add(int a, int b);`  | Takes input and returns a computed result. This is the most commonly used type. |


## Classwork

- Write a function ``printTable()`` that takes no arguments and prints the multiplication table of 5 from 1 to 10.

- Write a function ``printEvenNumbers(int start, int end)`` that accepts two integers and prints all even numbers between them.

- Write a function ``getNumber()`` that asks the user to enter an integer and returns that integer to ``main()``.

- Write a function ``findMax(int a, int b, int c)`` that accepts three integers and returns the largest value.

- Write a function ``sign()`` that takes an integer as an argument and returns:
    - ``1`` if the number is positive
    - ``-1`` if the number is negative
    - ``0`` if the number is zero

- Write a C function ``isEven()`` that takes an integer as an argument and returns:

    - ``1`` if the number is even
    - ``0`` if the number is odd
