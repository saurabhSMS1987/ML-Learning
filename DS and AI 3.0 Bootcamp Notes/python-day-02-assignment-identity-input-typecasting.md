# Python Day 2: Assignment and Identity Operators, print, Comments, input() and Typecasting

> Study notes from the DS and AI Bootcamp, Python Day 2 class (19 Sep 2026). Follows [Day 1: Variables, Memory and Operators](python-day-1-variables-memory-operators.md).

## Overview

This class finished the operators (assignment and identity), then moved from Google Colab to a `.py` file in VS Code to cover output with `print()`, running a file from the terminal, string repetition, comments, user input with `input()`, and typecasting. It ended by combining relational and logical operators to solve a small real-world problem ("can this person go to a party?"). String operations and control flow (if/else) were moved to the next class.

Where the transcript was garbled or the instructor misspoke, the notes give the corrected Python and say so in a **Note**.

## Contents

1. [Assignment operators](#1-assignment-operators)
2. [Dry run: running code on paper](#2-dry-run-running-code-on-paper)
3. [Identity operators: is and is not](#3-identity-operators-is-and-is-not)
4. [Notebook (.ipynb) vs script (.py) and VS Code](#4-notebook-ipynb-vs-script-py-and-vs-code)
5. [Running a .py file from the terminal](#5-running-a-py-file-from-the-terminal)
6. [print() for readable output](#6-print-for-readable-output)
7. [Multiplying a string by a number](#7-multiplying-a-string-by-a-number)
8. [Comments: single-line and multi-line](#8-comments-single-line-and-multi-line)
9. [In-class exercise: static vs dynamic print](#9-in-class-exercise-static-vs-dynamic-print)
10. [Taking user input with input()](#10-taking-user-input-with-input)
11. [String + string is concatenation](#11-string--string-is-concatenation)
12. [Typecasting](#12-typecasting)
13. [Building a simple calculator](#13-building-a-simple-calculator)
14. [Combining relational and logical operators: the party check](#14-combining-relational-and-logical-operators-the-party-check)
15. [Q&A highlights](#15-qa-highlights)
16. [Key takeaways](#16-key-takeaways)

---

## 1. Assignment operators

The basics (`b += 2` means `b = b + 2`, and the same for `-=`, `*=`, `/=`, `%=`) are in [Day 1: Assignment shortcuts](python-day-1-variables-memory-operators.md#assignment-shortcuts). New in this class, two more members of the same family:

```python
b = 3
b //= 2     # b = b // 2
print(b)    # 1

b = 3
b **= 2     # b = b ** 2
print(b)    # 9
```

- The variable must already exist. Running `b += 2` before `b` has a value raises `NameError: name 'b' is not defined`, because Python cannot add 2 to something it does not know.
- In a notebook, re-running the same `b /= 2` cell keeps changing `b` (3, then 1.5, then 0.75, ...). Reset `b = 3` in the same cell, as above, when experimenting.
- In practice you will mostly use `+=`, `-=` and `*=`.

## 2. Dry run: running code on paper

A **dry run** means doing what Python would do, line by line, with pen and paper, without running the code. The instructor recommended it for every beginner and for any code you do not understand.

Dry run of `b = 1`, `b += 2`, `print(b)`:

| Line | What Python does | `b` after the line |
| --- | --- | --- |
| `b = 1` | Store 1, point `b` at it | `1` |
| `b += 2` | Read `b` (1), add 2, store 3 back in `b` | `3` |
| `print(b)` | Show the value of `b` | `3` (printed) |

The goal: "your code should run in your head" before Python runs it.

## 3. Identity operators: is and is not

Identity operators check whether two names point to the **same object in memory** (the same `id`), not just whether the values are equal. They return `True` or `False`.

| Operator | Meaning |
| --- | --- |
| `is` | Both names point to the same object in memory |
| `is not` | The names point to different objects in memory |

```python
a = 10
b = 11
c = a           # c gets the same address that a holds

print(a is not b)   # True   (10 and 11 are different objects)
print(a is not c)   # False  (a and c point to the same object)
print(a is c)       # True
```

Read `a is not b` aloud as "a is not in the same memory location as b". Is that true? Yes, so the answer is `True`.

The instructor's advice: you will rarely need this in data science, because libraries such as NumPy handle memory for you. It is "good to know".

> **Note:** for comparing **values**, always use `==`. `is` compares identity, and because CPython reuses small integers ([Day 1, multiple assignment](python-day-1-variables-memory-operators.md#multiple-assignment)) the result can surprise you:
>
> ```python
> p = 1000
> q = int("1000")
> print(p is q, p == q)      # False True  (equal values, different objects)
>
> list_1 = [1, 2]
> list_2 = [1, 2]
> print(list_1 == list_2, list_1 is list_2)   # True False
> ```
>
> The one common real use of `is` is checking for `None`: `if value is None:`.

## 4. Notebook (.ipynb) vs script (.py) and VS Code

From this class the code is written both in Colab and in a `.py` file in VS Code. A few ideas to keep straight:

| | `.ipynb` (Jupyter / Colab notebook) | `.py` (Python script) |
| --- | --- | --- |
| Full name | Interactive Python Notebook | Python source file |
| How you use it | Run small cells one at a time, see output under each cell, mix in Markdown text | Plain text file; Python runs it top to bottom in one go |
| Typical use | Experiments, exploring data, learning | Final, deployable code |
| Output | Under each cell | In the terminal |

- **VS Code is not Python.** It is an editor: a tool to open, write and edit files. The Python software (the interpreter) is what actually runs your code.
- Data scientists experiment in notebooks, then convert working code to `.py` files for deployment.
- Both are "just environments". Focus on learning Python; the environment can change.
- A VS Code extension (such as a PDF viewer) can be installed from the Extensions panel, which works like an app store.

## 5. Running a .py file from the terminal

Create a file, for example `file1.py`:

```python
a = 2
print(a)
```

Run it from the terminal with `python file1.py`. The operating system (OS) must be able to find the file from the terminal's **current location** (the folder the terminal is in). There are three ways:

```bash
# 1. Go (cd) to the folder that contains the file, then run it
cd my_folder
python file1.py

# 2. Stay where you are and give the RELATIVE path (from the current folder)
python my_folder/file1.py

# 3. Give the ABSOLUTE (full) path from the drive root; works from anywhere
python "C:\Users\me\bootcamp\my_folder\file1.py"
```

If the path is wrong, Python reports that the file does not exist (`can't open file ... No such file or directory`).

Worked example from class. Folder tree on the C drive:

```text
C:\
├── A\
├── B\
└── C\
    └── C1\
        └── a.py
```

| Terminal is in | Command | Works? | Why |
| --- | --- | --- | --- |
| `C:\C\C1` | `python a.py` | Yes | `a.py` is in this folder |
| `C:\C` | `python a.py` | No | `a.py` is not directly in `C:\C` |
| `C:\C` | `cd C1` then `python a.py` | Yes | Moved into the right folder first |
| `C:\C` | `python C1\a.py` | Yes | Relative path from `C:\C` |
| `D:\` | `python C1\a.py` | No | There is no `C1\a.py` on the D drive |
| `D:\` | `python C:\C\C1\a.py` | Yes | Full path; the current folder does not matter |

Real-world example: a desktop **shortcut** to a file on the C drive can sit on the D drive. It is not the file, just a reference to its location, the same idea as a Python variable holding an address.

The instructor's advice: run files from the terminal rather than an editor's "Run" button, and practise basic OS skills (creating folders, `cd`, paths). This has nothing to do with Python itself.

## 6. print() for readable output

How `print()` works and printing several values with commas are in [Day 1: The print() function](python-day-1-variables-memory-operators.md#2-the-print-function). New in this class: label every value (`print("a value is", a)`, not just `print(a)`), and remember that commas already add one space, so a trailing space inside the text gives a double space:

```python
a = 2
print("a value is ", a)  # a value is  2   (two spaces)
```

A `.py` file has no Markdown cells, so use `print()` to mark sections in the terminal output:

```python
print("### TOPIC : output function ###")
a = 2
print("a value is", a)
print("---" * 10)         # a separator line, see the next section
```

Output:

```text
### TOPIC : output function ###
a value is 2
------------------------------
```

On a cloud server (for example an AWS EC2 instance) there is often no editor at all, only the terminal, so good print messages are how you follow what a script is doing.

## 7. Multiplying a string by a number

```python
b = 2
print("b value is", b * 2)   # b value is 4   (number * number = number)

c = "data"
print(c * 2)                 # datadata       (string * int = repetition)
print("---" * 10)            # ------------------------------
```

String multiplied by an integer `n` repeats the string `n` times, with no space in between. This is a Python feature, not maths.

A string can only be multiplied by a whole number:

```python
print("data" * 2.5)   # TypeError: can't multiply sequence by non-int of type 'float'
print("data" / 2)     # TypeError: unsupported operand type(s) for /: 'str' and 'int'
```

> **Note:** the instructor asked the class to try `c / 2` at home; it raises the `TypeError` shown above.

## 8. Comments: single-line and multi-line

`#` comments and triple-quoted multi-line notes are in [Day 1: Comments](python-day-1-variables-memory-operators.md#4-comments). New in this class:

- Use comments for notes to yourself and other developers: why a line exists, what a variable means, who should work on it. Comments never appear in the output, unlike `print()`.
- Triple quotes can be `"""` or `'''`, but the opening and closing quotes must match. Mixing them causes `SyntaxError: unterminated triple-quoted string literal`. Pick one style and use it consistently.
- In Java, comments are written `//` (one line) and `/* ... */` (several lines).

## 9. In-class exercise: static vs dynamic print

Task: using the variables `table_of` and `multiplied_by`, print one line of a multiplication table, in 4 lines of code.

Two answers from the class:

```python
table_of = 2
multiplied_by = 55
answer = table_of * multiplied_by

# Answer A: the numbers are typed into the text (static)
print("2 x 50 = ", answer)                          # 2 x 50 =  110   (wrong!)

# Answer B: every part comes from a variable (dynamic)
print(table_of, "x", multiplied_by, "=", answer)    # 2 x 55 = 110
```

Answer A was written when `multiplied_by` was 50. After changing it to 55, the printed text still says "2 x 50" but the answer is 110, which is wrong for a customer reading it. Answer B prints each part separately (variable, text, variable, text, variable), so it updates automatically when a value changes.

**Dynamic** means: when the input changes, the output changes with it. Prefer dynamic code.

> **Note:** in the class notebook the second answer used the misspelled names `mulitplied_by` (both lines spelled the same way, so it still ran). A misspelling only breaks code when the spellings do not match, for example defining `mulitplied_by` and then using `multiplied_by`, which raises `NameError`. Some students used f-strings (`f"{table_of} x {multiplied_by} = {answer}"`); they work but had not been taught yet.

## 10. Taking user input with input()

So far every value was typed into the code (static). Real programs ask the user: a login page gives you a box for your email, a calculator waits for you to type numbers. `input()` does this.

```python
user_input = input()
print("user input:", user_input)
```

What happens:

1. Python reaches `input()` and **waits**. The program does not end; a cursor blinks in the terminal.
2. The user types something, for example `ABCD`. Nothing happens until they press **Enter**.
3. `input()` returns the typed text, which is stored in `user_input`.
4. Python moves to the next line and prints it.

If you do not store the result in a variable, the typed value is lost.

### Give the user a prompt message

A user running your program does not know what to type. Pass a message to `input()`; it is shown before the cursor:

```python
num_1 = input("Enter a number: ")
num_2 = input("Enter another number: ")
```

```text
Enter a number: 12
Enter another number: 10
```

The space at the end of `"Enter a number: "` separates the message from what the user types. Without it, the cursor sits right after the colon (`Enter a number:12`). The program works either way, but the user experience is better with the space.

> **Note:** a student asked how `print` works inside `input`. It does not: `input()` itself displays the prompt message, then waits.

## 11. String + string is concatenation

```python
user_input_1 = input()   # user types 12
user_input_2 = input()   # user types 10
print("sum:", user_input_1 + user_input_2)
```

```text
sum: 1210
```

Two important rules:

1. **`input()` always returns a string**, even if the user types digits. `12` arrives as `"12"`.
2. `+` between two strings is **concatenation** (joining), not addition. `"12" + "10"` is `"1210"`; `12 + 10` is `22`.

Check it instead of trusting it ("in programming, we should not trust anyone"):

```python
print(type(user_input_1), type(user_input_2))   # <class 'str'> <class 'str'>
```

Mixing a string and a number with `+` is an error:

```python
print("12" + 10)   # TypeError: can only concatenate str (not "int") to str
```

## 12. Typecasting

**Typecasting** converts a value from one data type to another, using the type's name as a function: `int()`, `float()`, `str()`. It only works when the conversion makes sense.

```python
print(int("12"))        # 12      string -> int     (works: "12" is a whole number)
print(float("12"))      # 12.0    string -> float
print(float("12.90"))   # 12.9    string -> float   (trailing zero is not kept)
print(int(12.90))       # 12      float  -> int     (decimal part is dropped)
print(str(12.90))       # 12.9    float  -> string  (prints without quotes)
print(float(12))        # 12.0    int    -> float   (adds .0)
```

These fail:

```python
int("12.90")    # ValueError: invalid literal for int() with base 10: '12.90'
int("hello")    # ValueError: invalid literal for int() with base 10: 'hello'
float("hello")  # ValueError: could not convert string to float: 'hello'
```

| Conversion | Example | Result |
| --- | --- | --- |
| whole-number string to `int` | `int("12")` | `12` |
| decimal string to `int` | `int("12.90")` | `ValueError` |
| any number string to `float` | `float("12.90")` | `12.9` |
| `float` to `int` | `int(12.9)` | `12` (decimal dropped) |
| `int` to `float` | `float(12)` | `12.0` |
| number to `str` | `str(12.9)` | `"12.9"` |
| text to a number | `int("hello")` | `ValueError` |

Why does `int("12.90")` fail when `int(12.90)` works? Converting a **string** that has a decimal point straight to `int` would silently throw away part of its content, so Python refuses. Converting a **float** number to `int` is a normal number-to-number conversion that drops the decimal part.

### Converting a decimal string to int in two steps

Goal: turn `"12.7"` into `12`. Go string → float → int:

```python
value = "12.7"
print(int(float(value)))   # 12
```

`float("12.7")` gives `12.7`, then `int(12.7)` gives `12`.

### How reassignment works during a cast

```python
a = "10"
a = int(a)
```

Python first replaces `a` on the right with `"10"`, so the line becomes `a = int("10")`. `int()` creates a new integer 10 in memory, and `a` now points there. The link to the old string `"10"` is dropped (same idea as Day 1: a new value means a new location).

> **Note:** for a computer, `12.90` and `12.9` are the same number; trailing zeros after the decimal point are not stored. A student expected `float("12.90")` to print `12.90`. It prints `12.9`.

> **Note:** the instructor said `int(10.88)` gives "10.10". It gives `10`. `int()` simply drops the decimal part. It does not round: `int(12.7)` is `12`, not `13` (use `round(12.7)` to get `13`). For negative numbers it moves toward zero: `int(-12.7)` is `-12`.

### Choose the type that fits the goal

- Need whole numbers only and the input is always whole? `int()`.
- Input may contain decimals and you need the precision (prices, temperatures)? `float()`.
- Need the whole-number part of a decimal string? `int(float(value))`.

## 13. Building a simple calculator

### Version 1: convert after reading the input

```python
user_input_1 = input("Enter a number: ")
user_input_2 = input("Enter another number: ")
print("Inputs:", user_input_1, user_input_2)
print("Types:", type(user_input_1), type(user_input_2))

print("### Typecasting to integers ###")
user_input_1 = int(user_input_1)
user_input_2 = int(user_input_2)
print("Inputs:", user_input_1, user_input_2)
print("Types:", type(user_input_1), type(user_input_2))

print("Sum:", user_input_1 + user_input_2)
```

With inputs `12` and `10`:

```text
Enter a number: 12
Enter another number: 10
Inputs: 12 10
Types: <class 'str'> <class 'str'>
### Typecasting to integers ###
Inputs: 12 10
Types: <class 'int'> <class 'int'>
Sum: 22
```

This was the class dry-run exercise: predict every printed line before running it.

With inputs `12.6` and `17.8`, the `int()` line fails with `ValueError: invalid literal for int() with base 10: '12.6'`. Switching both `int()` calls to `float()` fixes it: the sum is `30.4`, and `12` + `10` still works, giving `22.0`. The `float` version is more **stable**: it does not break for either kind of number.

### Version 2: convert while reading the input (shorter)

If you know the input is a number, convert it straight away:

```python
num_1 = float(input("Enter a number: "))
num_2 = float(input("Enter another number: "))
print("Sum:", num_1 + num_2)
```

```text
Enter a number: 12.6
Enter another number: 17.8
Sum: 30.4
```

**Nested functions run from the inside out.** Python first runs `input(...)`, which shows the prompt and returns, say, `"12.6"`. The line then becomes `float("12.6")`, which returns `12.6`, and that is stored in `num_1`. No separate typecasting lines or type checks are needed.

If the user types `hello` when asked for a number, `float("hello")` raises `ValueError`. That is a user mistake, not a bug in the code. Handling it gracefully (try/except) comes later.

> **Note:** during class the program still showed `str` types after the code was changed. The file had not been saved. Always save (Ctrl+S) before running a `.py` file.

## 14. Combining relational and logical operators: the party check

**Scenario:** take a person's age and the current time (24-hour format) and decide whether they can go out to a party.

**Think and design before coding:**

1. Variables: `age` and `current_time_24_hr`.
2. Age rule: `age >= 18` (`>=` rather than `>`, so 18-year-olds are allowed).
3. Time rule: party time is 6 pm to 11 pm, which is 18 to 23 in 24-hour format, so `current_time_24_hr >= 18` **and** `current_time_24_hr <= 23`.
4. Both the age rule and the time rule must be true, like a security guard who needs both your ID and the right time. That calls for `and`, not `or` (`or` would let someone in with only one condition met).

```python
print("### TOPIC : complex logical + relational operator code ###")
age = 18
current_time_24_hr = 16

# Option 1: break the logic into named steps (more readable)
check_age = (age >= 18)
check_current_time_condition = (current_time_24_hr >= 18) and (current_time_24_hr <= 23)

print("---" * 10)
can_they_party = check_age and check_current_time_condition
print("Allow in club?", can_they_party)

print("---" * 10)
print("Allow in club?", check_age and check_current_time_condition)

# Option 2: one combined expression
# can_they_party = (age >= 18) and (current_time_24_hr >= 18) and (current_time_24_hr <= 23)
```

Output:

```text
### TOPIC : complex logical + relational operator code ###
------------------------------
Allow in club? False
------------------------------
Allow in club? False
```

Dry run with `age = 18`, `current_time_24_hr = 16`:

| Expression | Value |
| --- | --- |
| `age >= 18` | `True` |
| `current_time_24_hr >= 18` | `False` |
| `current_time_24_hr <= 23` | `True` |
| `False and True` (time check) | `False` |
| `True and False` (final) | `False` |

The age is fine, but 4 pm is not party time, so the answer is `False`.

- A relational expression already returns a boolean, so there is no need to convert `check_age` to `bool`.
- Option 1 is easier to read. When logic gets complex, break it into named steps.

### Brackets and priority (BODMAS)

Brackets tell Python what to solve first, just as in maths:

```python
print(1 + 2 * 3)     # 7   (multiplication first: 1 + 6)
print((1 + 2) * 3)   # 9   (bracket first: 3 * 3)
```

In the party check, the brackets around each comparison do not change the result (comparisons are already evaluated before `and`), but they make the intent clearer. Keep them as good practice.

### Making it dynamic

The values above are hard-coded for testing. Taking them from the user makes the program dynamic:

```python
age = int(input("Enter your age: "))
current_time_24_hr = int(input("Enter the current hour (0-23): "))

check_age = (age >= 18)
check_current_time_condition = (current_time_24_hr >= 18) and (current_time_24_hr <= 23)
print("Allow in club?", check_age and check_current_time_condition)
```

```text
Enter your age: 21
Enter the current hour (0-23): 20
Allow in club? True
```

> **Note:** the class notebook cell starts with `from ast import And`. That line is not needed (Colab's autocomplete probably added it) and does nothing here. Python's logical operator is the lowercase keyword `and`.

---

## 15. Q&A highlights

**How to practise:** describe your current level to an AI chatbot ("I know variables, operators, print, input and typecasting") and ask for 10 practice scenarios with expected answers. Solve them yourself first, then compare your output (not just the code) with the expected answer. Interview-style problems (Fibonacci series, prime numbers) will be shared after the main Python module.

**Virtual environments:** a project should run in a virtual environment. You can create one with Python's built-in `python -m venv` or with the `uv` tool (`uv venv`). `uv` is not Python; it is a tool that can install and manage several Python versions. Homework for students who use plain `venv`: find out what it does and how it compares with `uv`.

**Running code from VS Code:** you can point VS Code at a Python interpreter and use its Run button, but the instructor recommends running from the terminal, because editor buttons can break and developers should be comfortable with the terminal.

---

## 16. Key takeaways

1. `//=` and `**=` join the assignment shortcuts from Day 1. The variable must already exist before you use any of them.
2. Do a **dry run**: trace each line on paper and predict the output before running the code.
3. `is` / `is not` check whether two names point to the same object in memory. Use `==` to compare values; use `is` mainly for `None`.
4. VS Code is an editor; the Python interpreter runs the code. `.ipynb` notebooks are for experiments, `.py` scripts for final code.
5. Run a script with `python file.py`, either from the file's folder, with a relative path, or with the full path.
6. Label printed values and add section headers so terminal output is readable.
7. `"text" * n` repeats a string `n` times (`n` must be an integer); `"---" * 10` makes a separator line.
8. Triple-quoted notes must open and close with the same kind of quotes.
9. Write dynamic code: print values from variables, not typed-in numbers, so the output stays correct when inputs change.
10. `input("message: ")` shows the message, waits for Enter, and **always returns a string**.
11. `"12" + "10"` is `"1210"` (concatenation). Convert with `int()` or `float()` before doing maths.
12. Typecasting rules: `int("12")` works, `int("12.9")` fails, `int(12.9)` is `12` (truncated, not rounded), `int(float("12.9"))` is `12`. `float()` is the safer choice for numeric input.
13. Nested calls like `float(input("..."))` run from the inside out.
14. Combine conditions with `and` when all must be true; break complex logic into named boolean variables for readability.

**Before the next class:** revise this session, practise running `.py` files from the terminal and the typecasting combinations above. Next class: string operations and control flow (if/else), then loops.
