# Python Day 10: Exception Handling 2, Custom Exceptions, Exit Commands and a Book Inventory Program

> Study notes from the DS and AI Bootcamp, Python Day 10 class (Sunday, 11 Oct 2026). Follows [Day 9: Variable Scope, break and continue, and Exception Handling](python-day-9-variable-scope-break-continue-exception-handling.md).

## Overview

This class had three parts. The first **finished exception handling**: a recap of `try` / `except` / `else` / `finally`, the idea that every error is a child of one parent called **`Exception`**, why the **order of `except` blocks** matters (specific first, `Exception` last), a dry run of how Python **creates an error and matches it** to an `except` block, what the **`e` in `except Exception as e`** really holds, and how to **create your own error** with **`raise`** and a **custom exception class**.

The second part was **exit commands**: how to close a Python program *gracefully*, with **`exit()`** in the terminal, **`os._exit(0)`** and **`sys.exit()`** in `.py` files, how they differ from **`break`**, and what the **exit code** (0 or 1 to 255) means.

The third part was **logic building**: the class wrote a **book inventory management system** in a `.py` file from scratch, using a menu inside a `while True` loop, functions, a dictionary, `try` / `except`, `raise ValueError(...)`, `break`, `continue` and `sys.exit()`. It ended with an assignment: give the program **permanent storage** using file handling.

**Object-oriented programming** (OOP) was planned to start today but was moved to the next class (Wednesday). Lambda and `map` were also asked about; they will be covered later.

Topics already covered in earlier notes are not repeated; where this class extends one, the notes link back. Every code block is self-contained: you can paste it into its own notebook cell or `.py` file and run it. Blocks that crash on purpose show the last line of the error, as Python prints it. Blocks that call `input()` show what was typed. Blocks that use `os._exit()` or `sys.exit()` must be run as **`.py` files** in a terminal, not in a notebook (section 11).

## Contents

1. [Recap: try, except, else, finally](#1-recap-try-except-else-finally)
2. [Exception is the parent of every error](#2-exception-is-the-parent-of-every-error)
3. [Catching a specific error, with Exception as the fallback](#3-catching-a-specific-error-with-exception-as-the-fallback)
4. [Order matters: specific except blocks first, Exception last](#4-order-matters-specific-except-blocks-first-exception-last)
5. [Why return and not print in an except block](#5-why-return-and-not-print-in-an-except-block)
6. [Dry run: how Python creates an error and matches it](#6-dry-run-how-python-creates-an-error-and-matches-it)
7. [What e holds in except Exception as e](#7-what-e-holds-in-except-exception-as-e)
8. [Python's rules vs your rules: raise](#8-pythons-rules-vs-your-rules-raise)
9. [Custom exceptions](#9-custom-exceptions)
10. [Handling your custom exception with try / except](#10-handling-your-custom-exception-with-try--except)
11. [Exit commands: closing a program gracefully](#11-exit-commands-closing-a-program-gracefully)
12. [exit() in the Python terminal](#12-exit-in-the-python-terminal)
13. [os._exit(): exit from a .py file](#13-os_exit-exit-from-a-py-file)
14. [break vs os._exit()](#14-break-vs-os_exit)
15. [sys.exit()](#15-sysexit)
16. [Exit codes: 0 and 1 to 255](#16-exit-codes-0-and-1-to-255)
17. [Logic building: the book inventory management system](#17-logic-building-the-book-inventory-management-system)
18. [Step 1: the structure first](#18-step-1-the-structure-first)
19. [Step 2: the menu and safe option input](#19-step-2-the-menu-and-safe-option-input)
20. [Step 3: count and show the books](#20-step-3-count-and-show-the-books)
21. [Step 4: add a book, with exit, raise and a retry loop](#21-step-4-add-a-book-with-exit-raise-and-a-retry-loop)
22. [The full class code: book_data_collection.py](#22-the-full-class-code-book_data_collectionpy)
23. [Running the program](#23-running-the-program)
24. [Assignment: permanent storage](#24-assignment-permanent-storage)
25. [Why learn programming when AI can write code?](#25-why-learn-programming-when-ai-can-write-code)
26. [Real-world applications](#26-real-world-applications)
27. [Important interview questions](#27-important-interview-questions)
28. [Q&A highlights](#28-qa-highlights)
29. [Key takeaways](#29-key-takeaways)

---

## 1. Recap: try, except, else, finally

From [Day 9, sections 17 to 21](python-day-9-variable-scope-break-continue-exception-handling.md#17-try-and-except):

```text
try:
    # the actual code you want to run          (required)
except ZeroDivisionError:
    # only for this error                      (at least one except is required)
except Exception:
    # any other error: the generic block
else:
    # runs only if try worked                  (optional)
finally:
    # always runs: cleanup, closing files      (optional)
```

| Part | Required? | Runs when |
| --- | --- | --- |
| `try` | Yes | Always: it holds the real logic |
| `except` | Yes, **at least one** | The `try` code raised an error. You can have many. |
| `else` | Optional | The `try` code raised **no** error |
| `finally` | Optional | Always, error or not. Used for cleanup, like closing a file. |

A **generic** `except` (one that names no error, or names `Exception`) catches *every* kind of error: `ZeroDivisionError`, `TypeError`, `FileNotFoundError`, all of them. So whatever you write in it must make sense for *any* failure. Usually that means printing a message, or **returning a value that is clearly not a real answer**, such as `None`, `-1`, `-999`, or a string or dictionary saying it failed. You are the programmer; you decide.

You cannot write `try` without an `except`:

```python
try:
    print(10 / 2)

print("after")
```

```text
SyntaxError: expected 'except' or 'finally' block
```

## 2. Exception is the parent of every error

So far we have met `ZeroDivisionError`, `TypeError`, `FileNotFoundError` and `UnboundLocalError`. There are many more that we have not met yet but could hit at any time. **All of them belong to one bigger, parent exception called `Exception`** (capital E). Every specific error is a **sub-exception** (a **subclass**) of it.

Think of the word *fruit*: apple and banana are fruits; *fruit* is their parent. Or *berry*: blueberry and strawberry come under it. In the same way:

```text
Exception                  <- the parent (base / root) exception
├── ZeroDivisionError
├── TypeError
├── FileNotFoundError
├── ValueError
└── ... many more
```

You can check this yourself with `issubclass(child, parent)`:

```python
print(issubclass(ZeroDivisionError, Exception))
print(issubclass(TypeError, Exception))
print(issubclass(FileNotFoundError, Exception))
print(issubclass(ValueError, Exception))
```

```
True
True
True
True
```

This is why `except Exception` catches every error: every error *is* an `Exception`.

## 3. Catching a specific error, with Exception as the fallback

The class wrote a function that divides 10 by a value the caller passes in. The `print` lines are only there so you can see **which `except` block ran**.

```python
def function1(divide_by):
    try:
        return 10 / divide_by
    except ZeroDivisionError:
        print("Inside zero division error except block")
        return 0
    except Exception:
        print("Inside base exception except block")
        return "default behaviour string"

print(function1(10))
print(function1(0))
print(function1("hello"))
```

```
1.0
Inside zero division error except block
0
Inside base exception except block
default behaviour string
```

- `function1(10)`: no error, returns `1.0`.
- `function1(0)`: you **knew** your code could divide by zero, so you wrote a block for exactly that error. No crash.
- `function1("hello")`: dividing by a string raises a `TypeError`. There is no `except TypeError` block, but it still does not crash, because the **base `Exception` block** catches it.

**Why both?** You cannot remember all the hundreds of exception types in Python. For the few errors you *know* your code can raise, write a specific block with the logic that fixes that case (for example, for `FileNotFoundError`, load a different file you know exists). For everything you *cannot* predict, catch it in the parent, `Exception`, with a generic return.

In real projects, developers do not write a block for every error. They handle the few they expect and catch the rest in the base. If your code does not need any special handling, a single `except Exception` is also fine.

## 4. Order matters: specific except blocks first, Exception last

Now move the `Exception` block to the **top**:

```python
def function1(divide_by):
    try:
        return 10 / divide_by
    except Exception:
        print("Inside base exception except block")
        return "default behaviour string"
    except ZeroDivisionError:
        print("Inside zero division error except block")
        return 0

print(function1(0))
```

```
Inside base exception except block
default behaviour string
```

Dividing by 0 raised a `ZeroDivisionError`, but it **did not reach** the `ZeroDivisionError` block. Python checks the `except` blocks **in order, top to bottom**, and runs only the **first one that matches**. Can `Exception` catch a `ZeroDivisionError`? Yes, it is the parent. So it matches first, and the other blocks are never checked.

It works exactly like `if` / `elif` / `else`: only one branch runs. So:

```text
try:
    ...
except ZeroDivisionError:     # like if
    ...
except FileNotFoundError:     # like elif
    ...
except Exception:             # like else: always last
    ...
```

Putting `Exception` first is not a syntax error, but it makes every specific block after it useless. **The base `Exception` always goes at the end.**

## 5. Why return and not print in an except block

A student asked: why `return 0` and not `print(0)`?

`print` only shows something on the screen. `return` **gives a value back** to whoever called the function. If an `except` block only prints, the function hands back `None`:

```python
def with_print(divide_by):
    try:
        return 10 / divide_by
    except ZeroDivisionError:
        print(0)

def with_return(divide_by):
    try:
        return 10 / divide_by
    except ZeroDivisionError:
        return 0

a = with_print(0)
b = with_return(0)
print("with_print gave back:", a)
print("with_return gave back:", b)
```

```
0
with_print gave back: None
with_return gave back: 0
```

The goal is a **standard behaviour**: whatever happens, error or not, the function **always returns a value**. In `function1` the `print` lines are extra, only so you can see which block ran.

## 6. Dry run: how Python creates an error and matches it

What happens, step by step, when you call `function1(0)` from section 3?

1. `divide_by` is set to `0`.
2. Python runs the code in the `try` block: `10 / 0`.
3. That code cannot run, so **Python creates an error object** of the kind `ZeroDivisionError`. (Just like `list`, `tuple` and `dict` are types, `ZeroDivisionError` is a *type* of error.)
4. Python **sends the error back** out of the `try` block. This is called **raising** (or throwing) the error.
5. Python **checks each `except` block, in order**, to see if there is one for this error. It finds `except ZeroDivisionError`, and runs that block.

The error Python creates is an object that **carries information**, the same way a string `"hello"` carries information (its length, its characters and so on). The next section shows how to read it.

## 7. What e holds in except Exception as e

When an error falls through to `except Exception`, you know it failed, but **not which error it was**. Python knows: the information is inside the error object. To get it, give the caught error a name with **`as`**:

```text
except Exception as e:
```

This means: *whatever error you caught here, I want to call it `e`*. `as` creates an **alias**, a new short name. You can name it anything (`err`, `error`), but **`e` is the standard**, and other developers will recognise it.

You cannot get the message from the word `Exception` itself: that is the class (the general kind of thing, like `int`), not the error that actually happened. `e` is the actual error.

Suppose your code raised an error you had never seen (the class imagined one called `UDSTypeError`). It does not match any named block, so it reaches `except Exception as e`, and `e` **is** that error.

You can print `e`, or even **return it**:

```python
def function1(divide_by):
    try:
        return 10 / divide_by
    except ZeroDivisionError:
        print("Inside zero division error except block")
        return 0
    except Exception as e:
        print("Inside base exception except block")
        print(e)
        return e

value = function1("hello")
print(value)
print(type(value))
```

```
Inside base exception except block
unsupported operand type(s) for /: 'int' and 'str'
unsupported operand type(s) for /: 'int' and 'str'
<class 'TypeError'>
```

The error that happened is a **`TypeError`** (that is its type, the exception name), and its **message** is `unsupported operand type(s) for /: 'int' and 'str'`. Name plus message, the same two parts you see when Python crashes.

**Summary:** without `as e`, Python catches the error in the base block but does not tell you what it was. With `as e`, you can see it.

## 8. Python's rules vs your rules: raise

Every error so far was **created by Python** because one of **Python's rules** was broken: you cannot divide by zero, you cannot divide by a string, you cannot open a file that does not exist. These are predefined errors.

Sometimes **you** want to make the rule. The class wrote a function that decides whether a person can enter a club:

```python
def go_to_club(age=18, has_id=False):
    if age >= 18:
        if has_id:
            return True
        else:
            return False
    else:
        return False

print(go_to_club(25, True))
print(go_to_club(25, False))
print(go_to_club(10, True))
```

```
True
False
False
```

(The parameters have default values, from [Day 7](python-day-7-function-arguments-args-kwargs-pip-os.md), used when nothing is passed. It is still better to always get the value from the user.)

What if someone passes the age as a **string**, like `"25"`? Then `age >= 18` breaks one of Python's rules, and **Python decides** which error to throw (`TypeError: '>=' not supported between instances of 'str' and 'int'`).

This time, *you* want to decide. **Your rule: age must be an integer; a string, a float or any other type is not allowed.** So check the type first with `if` / `else`, and if the rule is broken, **create the error yourself** with the keyword **`raise`**:

```text
if type(age) == int:
    # the normal logic
else:
    raise SomeErrorName("your message")
```

`raise` means: *create this error now and throw it*, exactly like Python does with its own errors. You can raise one of Python's existing errors with your own message, for example:

```python
age = "25"

if type(age) == int:
    print("Age is fine")
else:
    raise TypeError("Age should be a number")
```

```text
TypeError: Age should be a number
```

Or you can raise an error with **a name you make up**, which is the next section.

**Note:** if Python itself hits an error inside the `try` block, it raises it automatically and jumps straight to the `except` blocks; the `else` of an `if` (or the `else` of a `try`) is never reached. You use `raise` mostly for your own custom exceptions, when Python would not see anything wrong.

## 9. Custom exceptions

The class wanted to raise an error called *age value should be number*. Writing that name after `raise` straight away gives an error (VS Code underlines it), because Python does not know that name yet. You have to **create it first**.

**Bare minimum to create a custom exception:**

1. Write the keyword **`class`**.
2. Write the **name** of your exception.
3. In brackets, write the parent of every exception: **`Exception`**.
4. Write **`pass`** in the body. Nothing else.

```python
class AgeValueShouldBeNumber(Exception):
    pass
```

That is all. When you run this cell, Python **registers** the name as a new exception, a child of `Exception`. The underline goes away. This is a fixed recipe, not a concept to learn yet: classes are part of object-oriented programming, and a more advanced version of custom exceptions comes at the end of OOP. **Do not put anything else in it for now.**

Now use it in `go_to_club`. Just as Python's errors have a name and a message (`TypeError: unsupported operand...`), you give yours a message in the brackets:

```python
class AgeValueShouldBeNumber(Exception):
    pass

def go_to_club(age=18, has_id=False):
    if type(age) == int:
        if age >= 18:
            if has_id:
                return True
            else:
                return False
        else:
            return False
    else:
        raise AgeValueShouldBeNumber(
            "Age should be a number. A string or float or any other data type is not allowed."
        )

print(go_to_club(10, True))
print(go_to_club("10", True))
```

```text
False
AgeValueShouldBeNumber: Age should be a number. A string or float or any other data type is not allowed.
```

The second call crashes with **your exception name and your message**, the same way Python's own errors look:

```text
ZeroDivisionError: division by zero                               <- Python's rule
AgeValueShouldBeNumber: Age should be a number. A string or ...   <- your rule
```

Note that a **float** like `25.0` is also refused, because the rule is `type(age) == int`. *"We are the developers, we are defining the rules."*

## 10. Handling your custom exception with try / except

`raise` only **creates** the error. Your function now produces errors just like Python does. But nobody is **handling** them yet, so the program still crashes. Handling is still the job of `try` / `except`.

Because **you know exactly** which error your function can raise, you can target it by name. The class took the age from the user with `input()`, which always gives a **string**, so the first call is guaranteed to raise `AgeValueShouldBeNumber`. The `except` block **fixes** the problem (converts the age to `int`) and calls the function again:

```python
class AgeValueShouldBeNumber(Exception):
    pass

def go_to_club(age=18, has_id=False):
    if type(age) == int:
        if age >= 18:
            if has_id:
                return True
            else:
                return False
        else:
            return False
    else:
        raise AgeValueShouldBeNumber(
            "Age should be a number. A string or float or any other data type is not allowed."
        )

age = input("Enter your age: ")        # input() always returns a string

try:
    value = go_to_club(age, True)
except AgeValueShouldBeNumber as e:
    print(e)                           # see the message: same concept as before
    age = int(age)
    value = go_to_club(age, True)
except Exception as e:
    print("Default exception:", e)
    value = 0                          # a default, so the print below cannot break

print("Value we received:", value)
```

```text
Enter your age: 10
Age should be a number. A string or float or any other data type is not allowed.
Value we received: False
```

```text
Enter your age: 25
Age should be a number. A string or float or any other data type is not allowed.
Value we received: True
```

Even though the wrong type was passed in, the program still works. *"Great use of try / except, creating our own error."*

**Why can the `except` block call `go_to_club` again?** Handling means you either **fix** the code or **return a value**. Here the block chooses to fix it. You can write any code you want in an `except` block.

**Why `value = 0` in the last block?** If some *other* error happened, it would land in `except Exception`, and `value` would never be created. Then `print(value)` would crash with `NameError: name 'value' is not defined`. Setting a default value means the line after the `try` / `except` always works. (`go_to_club` is simple, so in practice nothing else can go wrong here, but bigger functions can.)

Note the `int(age)` inside the `except` block can itself fail if the user types something like `abc`. From [Day 9](python-day-9-variable-scope-break-continue-exception-handling.md#22-worked-example-read-a-number-from-a-file-and-divide-it): the other `except` blocks of the same `try` will **not** catch it. Code in an `except` block that can fail needs its own `try` / `except`.

**This completes exception handling.**

## 11. Exit commands: closing a program gracefully

**Exit commands are Python commands used to exit (close) a program or application gracefully.**

*Gracefully* means the program closes the way it is meant to. Compare:

- Windows: clicking **Shut down**, or the **X** button to close a program. **Graceful.**
- A program that gets overloaded and closes because of an error. **Not graceful**: that is a **crash**.
- Killing the terminal while something is running. **Not graceful.**

There are three exit commands:

| Command | Where it works | Argument |
| --- | --- | --- |
| `exit()` | The Python **terminal** (interactive prompt) | None needed |
| `os._exit(0)` | `.py` files | **Required**: the exit code |
| `sys.exit()` | `.py` files | Optional |

**Run `os._exit()` and `sys.exit()` in `.py` files, not in a notebook.** In a `.ipynb` notebook, `os._exit()` kills the kernel (*"my kernel got crashed"*). Notebooks are only for practice; a real application is a `.py` file.

## 12. exit() in the Python terminal

Type `python` in a terminal and you get the interactive Python prompt, where you can run code line by line (nobody writes real code here, but it works):

```text
>>> a = 2
>>> b = 5
>>> print(a + b)
7
```

How do you close it? Pressing **Ctrl + C** does not close it; it only prints `KeyboardInterrupt`, as many times as you press it. Killing the terminal window is not graceful. The terminal's own "close button" is the function **`exit()`**:

```text
>>> exit()
```

The Python prompt closes cleanly and you are back in your normal terminal, which you can keep using. **`exit()` is used only in the terminal.**

## 13. os._exit(): exit from a .py file

Normally a `.py` file **exits automatically** once every line has run:

```python
for i in range(0, 100):
    print(i)
```

This prints 0 to 99, and then the program ends, because there is nothing else to run.

But what if you want to close the program **based on a condition**, for example when `i` reaches 50, or when the user types something? Import the **`os`** library and call **`os._exit(0)`** (note the underscore before `exit`, and the `0` inside the brackets):

```python
# exit_commands.py   (run it in a terminal: python exit_commands.py)
import os

for i in range(0, 100):
    print(i)
    if i == 50:
        os._exit(0)

print("After loop")
```

```text
0
1
...
49
50
```

As soon as Python reads `os._exit(0)`, it **closes the Python program itself**. Nothing after it runs: `"After loop"` is never printed.

`os._exit()` needs exactly one value. Leave it out and you get:

```text
TypeError: _exit() missing required argument 'status' (pos 1)
```

(The exact wording varies by Python version.) What the value means is section 16.

## 14. break vs os._exit()

Replace `os._exit(0)` with `break`:

```python
for i in range(0, 100):
    print(i)
    if i == 50:
        break

print("After loop")
```

```text
0
1
...
50
After loop
```

`"After loop"` is printed. **`break` only leaves the loop**; the program is still running and carries on with the next line. Coming out of the loop is still part of your Python program.

| | `break` | `os._exit(0)` / `sys.exit()` |
| --- | --- | --- |
| Stops | The current **loop** only | The whole **program** |
| Code after the loop | Runs | Does not run |
| Works outside a loop | No | Yes |
| Like | Leaving a room | Closing the app (like closing VS Code) |

## 15. sys.exit()

Python often has more than one library for the same job. The **`sys`** library also has an exit command, **`sys.exit()`**. The internal task is the same:

```python
# exit_commands_2.py   (run it in a terminal: python exit_commands_2.py)
import sys

for i in range(0, 100):
    print(i)
    if i == 50:
        sys.exit()

print("After loop")
```

```text
0
1
...
50
```

The output is the same as with `os._exit(0)`. Two libraries, same job, different names: with `os` it is **`_exit`** (with an underscore, value required), with `sys` it is **`exit`** (no value needed). *"Different libraries, different implementation, task is done."* It is like drinking water from a metal glass or a glass glass: the task does not change.

In class it was said that `sys.exit` "does not require a bracket"; what that means is it does not require a **value** inside the bracket. You still write the brackets to call it: `sys.exit()`.

`sys.exit()` is used in real products to close things gracefully, like a **logout** that closes a session. The class used it in the book program (section 21).

## 16. Exit codes: 0 and 1 to 255

The number you pass to `os._exit()` is **not for you**; it is for the **operating system** (whoever started the program). It tells it how the program ended:

| Exit code | Meaning |
| --- | --- |
| `0` | The program **finished successfully** |
| `1` to `255` | The program **exited because something went wrong** |

Passing `os._exit(1)` instead of `os._exit(0)` looks exactly the same on screen. The difference is only visible to whatever started the program. You can see it in a terminal right after the program ends (Mac / Linux: `echo $?`; Windows PowerShell: `$LASTEXITCODE`):

```python
# exit_code_demo.py
import os

print("Something went wrong, closing")
os._exit(1)
```

```text
$ python exit_code_demo.py
Something went wrong, closing
$ echo $?
1
```

`sys.exit()` with no value means `0`. You *can* pass one, for example `sys.exit(1)`, but it is not required.

## 17. Logic building: the book inventory management system

With exception handling and exit commands done, the class used **only the concepts learned so far** (variables, dictionaries, functions, loops, `break`, `continue`, scope, `try` / `except`, `raise`, exit commands) to build one small program, in a `.py` file named `book_data_collection.py`, run in the terminal.

**Problem statement** (written as a comment at the top of the file):

```text
# We want to create Book inventory management system
# Functionality (Ability to add a book info + Ability to see total number of book +
# Ability to see full data)
```

1. Ability to **add a book** (title and price).
2. Ability to see the **total number of books**.
3. Ability to see the **full data**.
4. (Added along the way) Ability to **close the application**.

The lesson was as much about **how to build** a program as about the code: *structure first, logic later.*

## 18. Step 1: the structure first

Before writing any logic, decide **what the user will see** and **which function each option will call**. At the start, the functions were empty, with only `pass`:

```python
import sys

book_storage = {}

def add_book():
    pass

def count_of_book():
    pass

def show_all_books():
    pass

print("Welcome to the BookStore Inventory Management System.")
```

- **`book_storage = {}`**: the storage. An empty dictionary, with the book **title as the key** and its **price as the value**.
- **Functions are defined at the top**, because a function must be defined before it is called.
- The **welcome message** is printed **once**, outside the loop. Everything else (the menu) repeats.

**Does `add_book` need `global book_storage`?** No. A dictionary is **mutable**; adding a key changes it at the same reference, and the variable itself is never reassigned. The other two functions only **read** it, which never needs `global`. (From [Day 9, sections 5 and 8](python-day-9-variable-scope-break-continue-exception-handling.md#8-mutable-data-changing-a-list-inside-a-function).) *"We have the understanding, so we don't write `global` unless it is required."*

*"At the start I only added `pass`. I don't know what I want to implement, but I do know I want to call this function. That does not require logic. That only requires how I want to do the coding."*

## 19. Step 2: the menu and safe option input

The menu must keep coming back after every action, so it goes in a **`while True`** loop (an infinite loop that we control from inside).

```python
import sys

def add_book():
    print("(add a book)")

def count_of_book():
    print("(count books)")

def show_all_books():
    print("(show books)")

print("Welcome to the BookStore Inventory Management System.")

while True:
    print("Press 1 > Add a Book")
    print("Press 2 > Check total number of entries")
    print("Press 3 > See full book inventory data")
    print("Press 4 > Close the application")

    try:
        option = int(input("Enter the option (1,2,3,4) : "))
    except Exception:
        print("Entered wrong value, going with default option (2)")
        option = 2

    if option == 1:
        add_book()
    elif option == 2:
        count_of_book()
    elif option == 3:
        show_all_books()
    elif option == 4:
        print("--- Closing the application ---")
        sys.exit()
    else:
        print("--- Closing the application (Entered incorrect value) ---")
        sys.exit()
```

```text
Welcome to the BookStore Inventory Management System.
Press 1 > Add a Book
Press 2 > Check total number of entries
Press 3 > See full book inventory data
Press 4 > Close the application
Enter the option (1,2,3,4) : abc
Entered wrong value, going with default option (2)
(count books)
Press 1 > Add a Book
Press 2 > Check total number of entries
Press 3 > See full book inventory data
Press 4 > Close the application
Enter the option (1,2,3,4) : 4
--- Closing the application ---
```

Design decisions from class:

- **`try` / `except` around `int(input(...))`.** The user can type anything ("users can do weird things"). If they type a word, `int()` fails. Instead of crashing, the program picks a **default option**. Option 2 (show the count) was chosen as a safe default; closing the app would also work, but it would end everything.
- **Two different checks.** The `except` handles input that is **not a number at all** (a string). The final `else` handles a **number that is not a choice** (like `7`): it closes the app with a clearer message.
- **Give the user a good experience**: tell them what is happening ("Closing the application") before calling `sys.exit()`, even before the logic is written.
- Option 4 uses **`sys.exit()`** to leave the infinite loop and close the program. (`os._exit(0)` would also work; the class picked `sys`.)
- Python also has a `match` statement (a "switch"), but the class chose the simpler `if` / `elif` / `else`.

## 20. Step 3: count and show the books

**Option 2: count.** The number of books is the number of keys in the dictionary: `len()`.

```python
book_storage = {"Data Science with ML": 120.0, "Agentic AI by XYZ": 100.0}

def count_of_book():
    print(f"Total books added so far : {len(book_storage)}")

count_of_book()
```

```
Total books added so far : 2
```

It **prints** and does not return. *"We should return values from a function when we want to use that value."* This one is only for the user to see.

**Option 3: show all books.** The first idea was just `print(f"Here is your full data : {book_storage}")`. It works, but shows a raw Python dictionary in one line, which does not look good for a user. So the class wrote a function that loops over the dictionary with **`.items()`**, which gives each **key-value pair**, unpacked into `title, price`. A counter numbers the books (`enumerate` has not been taught yet, so it is done by hand):

```python
book_storage = {"Data Science with ML": 120.0, "Agentic AI by XYZ": 100.0}

print(f"Here is your full data : {book_storage}")     # first idea

def show_all_books():
    book_show_count = 1
    for title, price in book_storage.items():
        print(f"Book-No({book_show_count}). Title : {title}, Book-Price : {price}")
        book_show_count += 1

show_all_books()
```

```
Here is your full data : {'Data Science with ML': 120.0, 'Agentic AI by XYZ': 100.0}
Book-No(1). Title : Data Science with ML, Book-Price : 120.0
Book-No(2). Title : Agentic AI by XYZ, Book-Price : 100.0
```

## 21. Step 4: add a book, with exit, raise and a retry loop

`add_book` is where most of the logic is.

**a) A heading**, so the user knows they picked the right option: `==== New Book Entry ====`.

**b) The title, with a way out.** Without this, a user who picks option 1 *must* add a book before they can choose option 4. So the prompt also offers **`exit` or `quit`**:

```text
title = input("Enter book title (or type exit or quit):").strip()

if title.lower() in ['exit', 'quit']:
    print("Exiting the system")
    sys.exit()
```

- `.strip()` removes extra spaces around what the user typed.
- `.lower()` makes `EXIT`, `Exit` and `exit` all match.
- `in [...]` checks against both allowed words in one line.
- **The title is checked before the price is asked.** If the user wants to exit, it makes no sense to ask them for a price first.

**c) The price, as a float.** A price like `99.5` is not an integer, and `int("99.5")` raises an error, so convert with **`float()`**.

**d) Your own rule with a built-in error.** A price of 0 or less must not be accepted. Here the class did **not** create a custom exception; it raised Python's own **`ValueError`**, with **its own message**:

```text
raise ValueError("Price must be a positive number.")
```

Then the same `try` catches it with `except ValueError as e`, and so does a failed `float("abc")`, since that is also a `ValueError`. The user sees the price they typed, the message, and `Entry is not successful. Try again.`

**e) The retry loop.** First attempt: after the `except`, the code still went on to `book_storage[title] = price`, saving a **wrong price**. We must not decide a price for the user, so on a wrong price **no entry should happen**. `continue` and `break` only work inside a loop, so the price input is wrapped in its **own `while True`** loop:

- Wrong price: the `except` block runs and **`continue`** asks for the price again.
- Correct price (greater than 0): the `else` runs **`break`**, leaving the loop with a good price.
- Only **after** the loop does the book get saved.

The loop was first put around the whole function, then **moved to wrap only the price input**, so the user is not asked for the title again.

```python
import sys

book_storage = {}

def add_book():
    print("==== New Book Entry ====")

    title = input("Enter book title (or type exit or quit):").strip()

    if title.lower() in ['exit', 'quit']:
        print("Exiting the system")
        sys.exit()

    while True:
        price = input("Enter book price: ").strip()
        try:
            price = float(price)
            if price <= 0:
                raise ValueError("Price must be a positive number.")
            else:
                break
        except ValueError as e:
            print(f"User entered price {price}. EXCEPTION : {e}")
            print("Entry is not successful. Try again.")
            continue

    book_storage[title] = price

add_book()
print(book_storage)
```

```text
==== New Book Entry ====
Enter book title (or type exit or quit):Agentic AI by XYZ
Enter book price: 0
User entered price 0.0. EXCEPTION : Price must be a positive number.
Entry is not successful. Try again.
Enter book price: abc
User entered price abc. EXCEPTION : could not convert string to float: 'abc'
Entry is not successful. Try again.
Enter book price: 100
{'Agentic AI by XYZ': 100.0}
```

Note the two kinds of `ValueError` message: one is **yours** (`Price must be a positive number.`), the other is **Python's** (`could not convert string to float: 'abc'`). Both are caught by the same block.

## 22. The full class code: book_data_collection.py

This is the class file exactly as written (spelling slips in strings included, like "Invetory" and "byfeault"). Run it in a terminal: `python book_data_collection.py`.

```python
# We want to create Book inventory management system
# Functionality (Ability to add a book info + Ability to see total number of book + 
# Ability to see full data)

import sys

book_storage = {}

def count_of_book():
    print(f"Total books added so far : {len(book_storage)}")

def add_book():
    print("==== New Book Entry ====")

    title = input("Enter book title (or type exit or quit):").strip()
    
    if title.lower() in ['exit', 'quit']:
        print("Exiting the system")
        sys.exit()

    while True:
        price = input("Enter book price: ").strip()
        try :
            price = float(price)
            if price <=0 :
                raise ValueError("Price must be a positive number.")
            else :
                break
        except ValueError as e:
            print(f"User entered price {price}. EXCEPTION : {e}")
            print("Entery is not successfully. Try again.")
            continue

    book_storage[title] = price
    

def show_all_books():
    book_show_count = 1
    for title, price in book_storage.items():
        print(f"Book-No({book_show_count}). Title : {title}, Book-Price : {price}")
        book_show_count+=1


print("Welcome to the BookStore Invetory Management System.")

while True:
    print("Press 1 > Add a Book")
    print("Press 2 > Check total number of entries")
    print("Press 3 > See full book invetory data")
    print("Press 4 > Close the application")

    try : 
        option = int(input("Enter the option (1,2,3,4) : "))
    except Exception:
        print("Entered wrong value, going with byfeault option (2)")
        option = 2

    if option == 1:
        add_book()
    elif option == 2:
        count_of_book()
    elif option == 3:
        show_all_books()
        # print(f"Here is your full data : {book_storage}")
    elif option == 4:
        print("--- Closing the application ---")
        sys.exit()
    else :
        print("--- Closing the application (Entered incorrect value) ---")
        sys.exit()
```

**Every concept used, and where:**

| Concept | Where in the program |
| --- | --- |
| Dictionary | `book_storage`: title as key, price as value |
| Functions | One function per menu option |
| Scope (no `global` needed) | The dictionary is changed in place in `add_book` and only read elsewhere |
| `while True` | The menu loop, and the price retry loop |
| `if` / `elif` / `else` | Choosing the option; checking the price |
| `try` / `except Exception` | A non-number menu option falls back to option 2 |
| `raise ValueError(...)` | Your own rule: price must be positive |
| `except ValueError as e` | Showing the error message to the user |
| `continue` / `break` | Ask for the price again / leave once it is right |
| `sys.exit()` | Option 4, an invalid option, or typing `exit` / `quit` as the title |
| `.strip()`, `.lower()`, `in` | Cleaning and checking the title |
| f-strings, `len()`, `.items()` | Messages, the count, and listing the books |

## 23. Running the program

The session from class, with the menu lines (`Press 1 > ...` to `Press 4 > ...`) shortened to `[menu]` after the first time:

```text
$ python book_data_collection.py
Welcome to the BookStore Invetory Management System.
Press 1 > Add a Book
Press 2 > Check total number of entries
Press 3 > See full book invetory data
Press 4 > Close the application
Enter the option (1,2,3,4) : 2
Total books added so far : 0
[menu]
Enter the option (1,2,3,4) : 1
==== New Book Entry ====
Enter book title (or type exit or quit):Data science with ML
Enter book price: 120
[menu]
Enter the option (1,2,3,4) : 2
Total books added so far : 1
[menu]
Enter the option (1,2,3,4) : 1
==== New Book Entry ====
Enter book title (or type exit or quit):Agentic AI by XYZ
Enter book price: 0
User entered price 0.0. EXCEPTION : Price must be a positive number.
Entery is not successfully. Try again.
Enter book price: 100
[menu]
Enter the option (1,2,3,4) : 1
==== New Book Entry ====
Enter book title (or type exit or quit):Computer vision by Krishna
Enter book price: 100
[menu]
Enter the option (1,2,3,4) : 3
Book-No(1). Title : Data science with ML, Book-Price : 120.0
Book-No(2). Title : Agentic AI by XYZ, Book-Price : 100.0
Book-No(3). Title : Computer vision by Krishna, Book-Price : 100.0
[menu]
Enter the option (1,2,3,4) : 1
==== New Book Entry ====
Enter book title (or type exit or quit):exit
Exiting the system
```

Things to notice:

- A wrong price shows a clear message and asks again; **the application does not close**. *"As a user, you now have a clear instruction of what not to do."*
- Adding a book prints nothing to confirm it. You can check with option 2 or 3. (A good first improvement.)
- Run the program again and the books are **gone**. Everything lived in a variable, in memory. That is the assignment.

## 24. Assignment: permanent storage

> Take the base code of `book_data_collection.py` and **add permanent storage** to the application.

- Use **file handling** ([Day 8](python-day-8-os-library-file-operations.md)). A `.txt` or `.csv` file is fine.
- Use lists, dictionaries, or whatever you feel like; you can change the whole program.
- The program must **save** the data to the file and **read** all of it back when it starts, so books are still there after closing and reopening.
- Hint from class: the earlier example stored one value in a `.txt` file. You can store many values separated by commas, then `read()` the file, `split()` the data by comma to get each value, and convert the values back (for example the price to `float`).

Nothing in it is new: it only combines what has been taught. Discuss your logic in the community and help others.

## 25. Why learn programming when AI can write code?

The class gave ChatGPT a short prompt: *create a book inventory system with the ability to add a book, see the total, see the full data and exit, without using OOP.* The result:

- One big block of code in a `while` loop, **no functions**.
- **No error handling**: no `try` / `except`.
- When asked to use functions, it added them, but **still no `try` / `except`**.

The class version is more **robust** and **user-friendly**. AI can produce the same, but only if you ask for exactly that: four options, functions per option, exiting from the title prompt, `try` / `except`, a custom message. *"If you don't know that you can exit from it, if you don't know you want try and accept, you cannot write those things to an AI."* You need to know programming to tell AI what you want.

## 26. Real-world applications

| Concept | Where it is used |
| --- | --- |
| Specific `except` + base `Exception` last | Handling the errors you expect (missing file, bad input) with real fixes, while anything unexpected still gets a safe default instead of a crash |
| `except Exception as e` | Logging the actual error type and message so developers can debug |
| Returning a default from `except` | Functions that always return something (`None`, `-1`, a "failed" status), so the calling code never breaks |
| `raise` with a built-in error | Validating input: a negative price, an empty name, an age out of range |
| Custom exceptions | Making your own rules visible with clear names; libraries like LangChain use `try` / `except` and raise their own errors throughout their code |
| `sys.exit()` | Closing an app or a session gracefully, like a **logout**; ending a script when required input is missing |
| Exit codes | Scripts run by other programs or schedulers: `0` tells them the job succeeded, non-zero that it failed |
| Menu in `while True` | Command-line tools and simple terminal apps that keep running until the user chooses to quit |
| Retry loop with `continue` / `break` | Forms that keep asking until the value is valid: PIN entry, prices, dates |

## 27. Important interview questions

**1. What is the parent of all exceptions in Python that you catch in an `except` block?**
`Exception`. Every built-in error such as `ZeroDivisionError`, `TypeError`, `ValueError` and `FileNotFoundError` is a subclass of it, so `except Exception` catches all of them.

**2. Why must `except Exception` be the last `except` block?**
Python checks `except` blocks top to bottom and runs only the first match. `Exception` matches every error, so any more specific block after it would never run.

**3. What does this print?**

```python
try:
    x = int("abc")
except Exception:
    print("A")
except ValueError:
    print("B")
```

```
A
```

`int("abc")` raises a `ValueError`, but `Exception` comes first and matches it.

**4. What is `e` in `except Exception as e`?**
The actual error object that was raised. `as` gives it a name (an alias). `print(e)` shows its message, and `type(e)` shows its exception type, for example `<class 'TypeError'>`.

**5. Can you have `try` without `except`?**
Not in the form used in class: `try` needs at least one `except` (Python's own error says `expected 'except' or 'finally' block`). `else` and `finally` are optional.

**6. What does `raise` do?**
It creates an error and throws it, exactly like Python does for its own errors. Execution stops at that line and jumps to a matching `except` block, or the program crashes if there is none.

**7. How do you create a custom exception?**

```python
class InvalidPriceError(Exception):
    pass

try:
    raise InvalidPriceError("Price must be positive")
except InvalidPriceError as e:
    print("Caught:", e)
```

```
Caught: Price must be positive
```

A class with your exception's name, `Exception` as the parent in brackets, and `pass` in the body.

**8. When would you raise a built-in error instead of a custom one?**
When a built-in one already describes the problem, like `ValueError` for a bad value (the book program's negative price). Create a custom exception when you want your own name for your own rule.

**9. What is the difference between `break` and `sys.exit()`?**
`break` leaves only the current loop; the program keeps running after it. `sys.exit()` ends the whole program, so nothing after it runs.

**10. What is the difference between `exit()`, `os._exit()` and `sys.exit()`?**
`exit()` is for the interactive Python terminal. `os._exit(code)` and `sys.exit()` are for `.py` files and do the same job; `os._exit` needs an exit code, `sys.exit` does not. Do not use `os._exit` in a notebook: it kills the kernel.

**11. What do exit codes 0 and 1 mean?**
They are for the operating system (whoever started the program). `0` means the program finished successfully; any number from 1 to 255 means it exited because something went wrong.

**12. Why `return` a value from an `except` block instead of only printing it?**
`print` only shows text; the function would return `None`. Returning a value keeps the function's behaviour standard: the caller always gets something back.

**13. In a menu program, why put `int(input(...))` inside `try` / `except`?**
The user may type something that is not a number. `int()` would raise a `ValueError` and crash the program. With `try` / `except`, you show a message and fall back to a default option instead.

**14. Why does `add_book` not need `global book_storage`?**
It only adds a key to the dictionary, changing it in place. The variable is never reassigned, and a dictionary is mutable, so `global` is not needed.

## 28. Q&A highlights

**Why use specific `except` blocks if `Exception` catches everything?** Because for errors you expect, you can write real logic: for `FileNotFoundError`, maybe load another file you have. For errors you do not know about, you cannot write specific logic, so they get a generic return in the base block.

**Can I cover every possible exception?** No, and no one does. You learn more of them as you write more code.

**Why not use `if` / `else` instead of `try` / `except`?** You could check one specific problem with `if`, for example whether a file exists with `os.path.exists(...)` before opening it. But that handles only that one problem, and in the `else` you cannot be sure *why* it failed. A big program can raise hundreds of different exceptions that you do not even know about; an `if` check for each one would make the code complex and easy to get wrong. `try` / `except` is the stable, straightforward way.

**My `except FileNotFoundError` block still showed a traceback ("During handling of the above exception, another exception occurred").** The code *inside* the `except` block raised an error again (the file still did not exist). Python does not go back up to the other `except` blocks; it needs its own nested `try` / `except`.

**Is my error a "runtime error"?** Errors that happen while the program runs, like a user typing a wrong value, are runtime errors; that is what `try` / `except` handles. Errors found before running, like a `SyntaxError`, are a different kind. And if the program runs but the output is not what you expected, that is not an exception: it is the developer's logic. *"Python will only do what the developer has written."*

**What if Python does not know my error at all?** That is where custom exceptions come in: you create your own.

**Why not write more in the custom exception class, like functions?** Not now. Defining a class is part of object-oriented programming; the advanced version of custom exceptions comes at the end of OOP.

**Is there a `quit()` function too?** The instructor was not familiar with one. (For reference: in the Python terminal, `quit()` works the same as `exit()`.) *"Learn things based on what you are going to use."*

**`os._exit()` crashes my kernel.** You are running it in a `.ipynb` notebook. Run it in a `.py` file.

**What is the difference between a module, a package and a library?** A **module** is a single `.py` file (`os` is a module: there is an `os.py`). A **package** is a folder of modules; when you `pip install` something, that folder appears in your virtual environment under `site-packages`. A **library** is a collection of code written by other developers, usually used interchangeably with *package*. Think of a real library: the library is the collection, each book is a package, and each chapter is a module. You will create your own modules and packages once OOP starts.

**Do I need to write code from scratch after Python, or is understanding enough?** If you understand it, you do not have to write everything from scratch; you can use AI. But you need the understanding to guide it (section 25).

**Did we cover lambda and `map`?** Not yet; they come later.

**When do we learn Git?** After Python is completed.

**How do I call one `.py` file from another?** Later.

**Will CSV files be covered?** Yes, later, with NumPy and related libraries.

---

## 29. Key takeaways

1. `try` and at least one `except` are **required**; `else` and `finally` are **optional**.
2. **`Exception`** is the parent of every error. Every specific error (`ZeroDivisionError`, `TypeError`, `FileNotFoundError`, `ValueError`) is its child, so `except Exception` catches them all.
3. Write **specific `except` blocks first** for the errors you know your code can raise, and **`except Exception` last** for everything else. Only the **first matching** block runs, like `if` / `elif` / `else`.
4. **Return** a value from `except` blocks (not just print), so the function always gives something back.
5. When an error happens, Python **creates an error object**, **raises** it, then **matches** it against the `except` blocks in order.
6. **`except Exception as e`**: `e` is the actual error; `print(e)` gives the message, `type(e)` the exception name. `e` is the standard name.
7. Python raises errors for **Python's rules**. Use **`raise`** to create errors for **your own rules**, either with a built-in error and your message (`raise ValueError("...")`) or with a custom one.
8. **Custom exception, bare minimum:** `class YourErrorName(Exception):` then `pass`. Run it once so Python registers the name.
9. `raise` only creates the error; you still **handle** it with `try` / `except`, catching it by name.
10. Always set a **default value** in a generic `except` block, so code after the `try` does not break.
11. **Exit commands** close a program **gracefully**: `exit()` in the Python terminal, `os._exit(0)` and `sys.exit()` in `.py` files. Never use `os._exit` in a notebook.
12. **`break`** leaves the loop; **`os._exit()` / `sys.exit()`** leave the whole program.
13. **Exit code** `0` = success, `1` to `255` = something went wrong. It is for the operating system. `os._exit` requires it; `sys.exit` does not.
14. **Build structure first, logic later:** the menu, the options and empty functions with `pass`, then fill in each function.
15. Validate user input: `try` / `except` around conversions, a default option, an `exit` / `quit` escape, and a `while True` retry loop with `continue` and `break`.

**Before the next class:** dry-run the book program yourself, then do the **assignment** (permanent storage with file handling). Try to break the program and see which `except` catches it. Next class (Wednesday): **object-oriented programming**, a different way to structure code, not new logic. Watch the recording if you cannot attend.
