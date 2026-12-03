# Python Functions: Parameters, Return Values & Scope

**Date:** 2026-12-04  
**Phase:** Phase 0 — Learning Infrastructure  
**Related Course:** Self-study  
**Duration:** 60–75 minutes  
**Status:** Completed

---

## 1. Learning Objectives

By the end of this session, I should be able to:

- Understand the purpose of Python functions.
- Distinguish between parameters and arguments.
- Work with positional and keyword arguments.
- Define functions with default parameters.
- Understand the difference between `print()` and `return`.
- Understand local and global variable scope.
- Write reusable and readable Python functions.

## 2. Prerequisites

- Python variables and data types
- Lists and basic operations
- Conditional statements
- Basic understanding of Python syntax

## 3. Core Concepts

### 3.1 What Is a Function?

A function is a reusable block of code designed to perform a specific task.

Instead of writing the same code repeatedly, we can define a function once and call it whenever needed.

**Basic Syntax:**

```python
def function_name(parameters):
    # Function body
    return result
```

**Example:**

```python
def greet():
    print("Hello, AI Engineer!")

greet()
```

**Output:**

```text
Hello, AI Engineer!
```

### 3.2 Parameters vs. Arguments

A parameter is a variable defined in a function declaration.

An argument is the actual value passed to the function when it is called.

```python
def greet(name):
    print(f"Hello, {name}!")

greet("Sadegh")
```

In this example:

- `name` is a parameter.
- `"Sadegh"` is an argument.

### 3.3 Positional Arguments

Positional arguments are assigned to parameters based on their position.

```python
def calculate_area(width, height):
    return width * height

area = calculate_area(5, 10)

print(area)
```

**Output:**

```text
50
```

The first argument is assigned to `width`, and the second to `height`.

### 3.4 Keyword Arguments

Keyword arguments specify parameter names explicitly.

```python
def introduce(name, age):
    return f"My name is {name} and I am {age} years old."

result = introduce(age=31, name="Sadegh")

print(result)
```

Keyword arguments make function calls more readable and allow arguments to be supplied by name.

### 3.5 Default Parameters

A default parameter has a predefined value that is used when no argument is provided for it.

```python
def greet(name, message="Welcome"):
    return f"{message}, {name}!"

print(greet("Sadegh"))
print(greet("Sadegh", "Good morning"))
```

**Output:**

```text
Welcome, Sadegh!
Good morning, Sadegh!
```

Default parameters are useful when a function has common or optional values.

### 3.6 Return Values vs. Print

`print()` displays information on the screen.

`return` sends a result back to the caller of the function.

```python
def calculate_sum(a, b):
    return a + b

result = calculate_sum(10, 20)

print(result)
```

**Output:**

```text
30
```

The returned value can be stored in a variable, passed to another function, or used in further calculations.

A function without an explicit return statement returns `None`.

### 3.7 Local and Global Scope

Scope determines where a variable can be accessed.

**Local Variable:**

A local variable is created inside a function and is normally accessible only within that function.

```python
def calculate():
    result = 100
    return result

print(calculate())
```

**Global Variable:**

A global variable is defined outside functions and can be accessed inside them.

```python
tax_rate = 0.1

def calculate_tax(price):
    return price * tax_rate

print(calculate_tax(100))
```

In general, prefer passing required values through parameters instead of relying heavily on global variables.

## 4. Practical Examples

### Example 1: Calculate Average

```python
def calculate_average(numbers):
    if not numbers:
        return None

    return sum(numbers) / len(numbers)


scores = [18, 15, 20, 17]

average = calculate_average(scores)

print(average)
```

**Output:**

```text
17.5
```

**Explanation:**

- `numbers` receives a list.
- `if not numbers` checks whether the list is empty.
- `sum()` calculates the total.
- `len()` returns the number of elements.
- `return` sends the calculated average back.

Returning `None` for an empty list makes it clear that an average could not be calculated.

### Example 2: Check Even or Odd

```python
def check_even_odd(number):
    if number % 2 == 0:
        return "Even"

    return "Odd"


print(check_even_odd(8))
print(check_even_odd(7))
```

**Output:**

```text
Even
Odd
```

### Example 3: Default Parameter

```python
def calculate_discount(price, discount=0.1):
    return price * (1 - discount)


print(calculate_discount(100))
print(calculate_discount(100, 0.2))
```

**Output:**

```text
90.0
80.0
```

## 5. Practical Exercises

- [x] Write a function to calculate the average of a list.
- [x] Write a function to check whether a number is even or odd.
- [x] Write a function with a default parameter.
- [x] Practice positional and keyword arguments.
- [x] Compare `print()` and `return`.
- [x] Review local and global scope.

## 6. Key Takeaways

- Functions make code reusable and easier to maintain.
- Parameters define the inputs a function accepts.
- Arguments provide actual values during function calls.
- Positional arguments depend on their order.
- Keyword arguments identify parameters by name.
- Default parameters provide fallback values.
- `return` provides a value to the caller, while `print()` displays output.
- Variable scope controls where variables can be accessed.
- Functions should generally perform one clear task.

## 7. Questions & Challenges

Questions to review:

1. What happens when a function has no explicit return statement?
2. Can a function return more than one value?
3. What is the difference between a local and global variable?
4. When should I use keyword arguments instead of positional arguments?
5. Why should functions avoid unnecessary global dependencies?

## 8. References

- [Python Official Documentation — Defining Functions](https://docs.python.org/3/tutorial/controlflow.html#defining-functions)
- [Python Official Documentation — More on Defining Functions](https://docs.python.org/3/tutorial/controlflow.html#more-on-defining-functions)

## 9. Personal Reflection

Today, I reviewed Python functions and focused on parameters, arguments, return values, default parameters, and variable scope.

I practiced writing reusable functions and learned why returning values is important when building larger applications.

These concepts will be useful throughout my AI Engineering journey, especially when developing data processing pipelines, machine learning utilities, and AI application components.