# Python Assignment 1 – Data Structures: Strings and Tuples

## Introduction

This assignment focuses on understanding Python fundamentals through practical exercises involving strings and tuples.

## 1. String Concatenation

### Objective

Write a Python program that takes a name as input from the user and concatenates it with an existing string.

### Explanation

- The `input()` function is used to receive input dynamically from the user.
- The input is stored in a variable called `name`.
- The `+` operator is used to concatenate multiple strings.
- The `print()` function is used to display the result.

### Python Code

```python
name = input("Enter the name: ")
course = "Python programming"
msg = "Hello" + " " + name + " " + "Welcome" + " to " + course
print(msg)
```

### Output

```text
Enter the name: Zara
Hello Zara Welcome to Python programming
```

---

## 2. String Indexing and Slicing

String indexing is used to access individual characters from a string, while string slicing is used to extract a portion of a string.

### Slicing Syntax

```python
string[start:stop:step]
```

- `start` represents the starting index.
- `stop` represents the ending index, which is excluded.
- `step` represents the interval and direction.

### Operations Performed

| Operation | Python Code | Output |
|---|---|---|
| First character | `msg[0]` | H |
| Last character | `msg[len(msg)-1]` | g |
| First 5 characters | `msg[0:5]` | Hello |
| Last 11 characters | `msg[-11:]` | programming |
| Reverse string | `msg[-1::-1]` | gnimmargorp nohtyP ot emocleW araZ olleH |
| Extract Python | `msg[-18:-12]` | Python |

Negative indexing is used to extract characters from the end of the string. A negative step value is used to reverse the string.

---

## 3. String Methods

String methods are built-in methods used to perform different operations on strings.

### Input String

```python
strM = "Python beginner tutorial"
```

### Methods Used

| Method | Description |
|---|---|
| `upper()` | Converts the string to uppercase. |
| `lower()` | Converts the string to lowercase. |
| `capitalize()` | Converts the first character to uppercase and the remaining characters to lowercase. |
| `count()` | Counts occurrences of a specified value. |
| `replace()` | Replaces specified text with new text. |

### Python Code

```python
print(strM.upper())
print(strM.lower())
print(strM.capitalize())

count = 0

for i in strM:
    if i == "t":
        count += 1

print("Total occurrences of t:", count)

replaced_msg = strM.replace("Python", "Machine Learning")
print(replaced_msg)
```

### Output

```text
PYTHON BEGINNER TUTORIAL
python beginner tutorial
Python beginner tutorial
Total occurrences of t: 3
Machine Learning beginner tutorial
```

Strings are immutable in Python. String methods return results without modifying the original string.

---

## 4. Tuples – Creation, Modification and Access

A tuple is an ordered and immutable collection of elements in Python.

### Tuple Creation

```python
t1 = (10, 20, 30)
t2 = (40, 50, 60)
```

### Tuple Concatenation

The `+` operator is used to combine two tuples.

```python
t_combine = t1 + t2
print(t_combine)
```

Output:

```text
(10, 20, 30, 40, 50, 60)
```

### Tuple Repetition

The `*` operator is used to repeat the elements of a tuple.

```python
print(t_combine * 3)
```

Output:

```text
(10, 20, 30, 40, 50, 60, 10, 20, 30, 40, 50, 60, 10, 20, 30, 40, 50, 60)
```

### Tuple Indexing and Slicing

| Operation | Python Code | Output |
|---|---|---|
| Third element | `t_combine[2]` | 30 |
| First three elements | `t_combine[0:3]` | (10, 20, 30) |
| Last three elements | `t_combine[-3:]` | (40, 50, 60) |

Tuples are immutable. Concatenation and repetition create new tuples instead of modifying the original tuples.

---

## Concepts Learned

- Dynamic user input
- Variable assignment
- String concatenation
- Positive and negative indexing
- String slicing and reversing
- Built-in string methods
- For loops and conditional statements
- Tuple creation
- Tuple concatenation and repetition
- Tuple indexing and slicing
- Immutability in Python

## Technologies Used

- Python 3
- Git
- GitHub

## Conclusion

Through this assignment, I learned how to perform various operations on strings and tuples and improved my understanding of fundamental Python programming concepts.
