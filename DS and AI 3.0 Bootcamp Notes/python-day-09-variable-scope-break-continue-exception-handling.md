# Python Day 9: Variable Scope, break and continue, and Exception Handling

> Study notes from the DS and AI Bootcamp, Python Day 9 class (Saturday, 10 Oct 2026). Follows [Day 8: The OS Library and File Operations](python-day-8-os-library-file-operations.md).

## Overview

This class had three parts. The first was **variable scope**, held over from Day 7: why a function cannot change a variable defined outside it (**`UnboundLocalError`**), **local** and **global** variables, the **`global`** keyword, why you need `global` only to *change* a variable and not to *read* it, and why **mutable** data like a list can be changed inside a function without `global` while **immutable** data like a number or a string cannot.

The second part was **loop control statements**: **`continue`** (skip the rest of this round of the loop) and **`break`** (leave the loop completely), with **`pass`** used to show how "do nothing" differs from "skip".

The third part started **exception handling**: why a program that stops at the first error is not good enough, **`try` / `except`**, the full **`try` / `except` / `else` / `finally`** form, catching the error message with **`except Exception as e`**, the names of the exceptions met in class (`UnboundLocalError`, `ZeroDivisionError`, `TypeError`, `FileNotFoundError`), and **several `except` blocks** for different errors, built up step by step in a program that reads a number from a file and divides it by the user's input.

The agenda also listed **exit commands**. They were not reached. Raising your own exceptions ("throw") and more exception types were also moved to the next class, which will then start **object-oriented programming** (OOP), the last part of Python.

Topics already covered in earlier notes are not repeated; where this class extends one, the notes link back. Every code block is self-contained: you can paste it into its own notebook cell or `.py` file and run it. Blocks that crash on purpose show the last line of the error, as Python prints it. Blocks that read a file **create it first** (marked `# setup`), and blocks that call `input()` show what was typed.

## Contents

1. [A first surprise: UnboundLocalError](#1-a-first-surprise-unboundlocalerror)
2. [Local variables](#2-local-variables)
3. [Same name inside and outside: two different variables](#3-same-name-inside-and-outside-two-different-variables)
4. [Global variables and the global keyword](#4-global-variables-and-the-global-keyword)
5. [Reading a global does not need global](#5-reading-a-global-does-not-need-global)
6. [Parameters are local too](#6-parameters-are-local-too)
7. [Same name, different data type](#7-same-name-different-data-type)
8. [Mutable data: changing a list inside a function](#8-mutable-data-changing-a-list-inside-a-function)
9. [Immutable data: strings get a new memory location](#9-immutable-data-strings-get-a-new-memory-location)
10. [Scope rules in one table](#10-scope-rules-in-one-table)
11. [Loop control statements: break and continue](#11-loop-control-statements-break-and-continue)
12. [pass is not continue](#12-pass-is-not-continue)
13. [continue: skip one round of the loop](#13-continue-skip-one-round-of-the-loop)
14. [break: leave the loop early](#14-break-leave-the-loop-early)
15. [break and continue in the same loop](#15-break-and-continue-in-the-same-loop)
16. [Why exception handling? One error stops the whole program](#16-why-exception-handling-one-error-stops-the-whole-program)
17. [try and except](#17-try-and-except)
18. [The full form: try, except, else, finally](#18-the-full-form-try-except-else-finally)
19. [Seeing the error: except Exception as e](#19-seeing-the-error-except-exception-as-e)
20. [Exception names and messages](#20-exception-names-and-messages)
21. [Several except blocks: a different action for each error](#21-several-except-blocks-a-different-action-for-each-error)
22. [Worked example: read a number from a file and divide it](#22-worked-example-read-a-number-from-a-file-and-divide-it)
23. [Real-world applications](#23-real-world-applications)
24. [Important interview questions](#24-important-interview-questions)
25. [Q&A highlights](#25-qa-highlights)
26. [Key takeaways](#26-key-takeaways)

---

## 1. A first surprise: UnboundLocalError

A variable `a` is created outside a function. The function tries to add 1 to it.

```python
a = 0

def dummy():
    a += 1          # increment a
    print(a)

print(a)
dummy()
print(a)
```

```text
0
UnboundLocalError: cannot access local variable 'a' where it is not associated with a value
```

The first `print(a)` works and shows `0`. The crash happens inside `dummy()`, on the line `a += 1`. Python is saying: *inside this function I do not know any `a`*.

The reason is the topic of the day, the **scope of a variable**: **a function can only use the variables that belong to it.** The `a` written outside is not in the scope of `dummy`.

(The exact wording of the message depends on your Python version. Older versions say `local variable 'a' referenced before assignment`; it is the same error.)

## 2. Local variables

The fix: create the variable **inside** the function first, then use it.

```python
def dummy():
    a = 0           # first, define the variable inside the function
    a += 1          # now Python knows which a we mean
    print(a)

dummy()
```

```
1
```

**A variable defined inside a function is called a local variable of that function.** It lives only while the function runs: **once the function ends, the variable is erased** from memory.

This is not about `return`. `return` only sends a value back; the local variable still disappears when the function finishes.

The rule in this section is about primitive values (`int`, `float`, `bool`...). Lists and other mutable types behave differently ([section 8](#8-mutable-data-changing-a-list-inside-a-function)).

## 3. Same name inside and outside: two different variables

Now there is an `a` outside **and** an `a` inside the function. Dry-run it in your head before reading the output.

```python
a = 0

def dummy():
    a = 0           # a new, local a
    a += 1
    print(a)

print(a)    # the outside a
dummy()     # the local a
print(a)    # the outside a again
```

```
0
1
0
```

The function creates its **own** local `a`. It is only reachable inside the function, and the `a` outside is never touched, so the last `print` still shows `0`. Two variables, one name.

**Global variable:** a variable that is **not** local to any function, written at the top level of the file. It can be read everywhere, but (as section 1 showed) a function cannot change it unless you say so.

## 4. Global variables and the global keyword

To use the outside `a` inside a function, **tell Python** before using it, with the keyword **`global`**:

```python
a = 0

def dummy():
    global a        # "I mean the a that is outside this function"
    a += 1
    print(a)

print(a)
dummy()
print(a)
```

```
0
1
1
```

Dry run:

1. `print(a)` prints the global `a`: `0`.
2. `dummy()` says `global a`, so `a` *is* the outside variable. `0 + 1 = 1` is saved back into the global `a`, and the function prints `1`.
3. The last `print(a)` reads the global `a`, which is now `1`.

So the output is `0 1 1`, compared with `0 1 0` in section 3, where the function changed only its own local copy.

## 5. Reading a global does not need global

The instructor added this after the break: **use `global` only when you want to modify (reassign) the variable. To only read it, you do not need `global`.**

```python
a = 10

def show():
    print("Inside:", a)     # only reading: there is just one a, so Python finds it

show()
```

```
Inside: 10
```

As soon as the function tries to **change** `a`, Python needs to know which one you mean, local or global. Without `global` it assumes local, and the local `a` has no value yet:

```python
a = 10

def show():
    print("Inside:", a)
    a = a + 1               # a change: now a is treated as local in the WHOLE function

show()
```

```text
UnboundLocalError: cannot access local variable 'a' where it is not associated with a value
```

Note that even the `print` line fails now: because there is an assignment to `a` anywhere in the function, Python treats `a` as local for the whole function.

## 6. Parameters are local too

You have used local variables since Day 6 without the name: **parameters** are local variables of their function.

```python
def add(a, b):
    print(a + b)        # a and b here are local to add

a = 0
b = 0
add(a, b)               # Python passes the VALUES: add(0, 0)
add(5, 7)
```

```
0
12
```

The `a` and `b` outside are global. When you call `add(a, b)`, Python turns the call into `add(0, 0)` and copies those values into the function's own local `a` and `b`. Same names, different variables.

Now a global `total` (the class used the name `sum`; `total` avoids hiding Python's built-in `sum()` function). Can `add` print it?

```python
total = 100

def add(a, b):
    print(a + b)
    print("Total so far:", total)     # reading only: allowed

add(2, 3)
```

```
5
Total so far: 100
```

Reading works (section 5). If the function needs to **change** `total`, you have two options:

1. **Use the outside one:** write `global total` inside the function.
2. **Create a local one** inside the function, if it does not need the outside value.

```python
total = 100

def add(a, b):
    global total            # option 1: use and change the outside total
    total = total + a + b
    print("Total so far:", total)

add(2, 3)
add(10, 20)
print(total)
```

```
Total so far: 105
Total so far: 135
135
```

Which one you use is not a matter of preference: it depends on what the problem needs.

## 7. Same name, different data type

A local and a global variable with the same name can hold **different data types**. They are separate variables.

```python
a = "data"

def dummy():
    a = 0           # local a: an int
    print(a, type(a))

dummy()
print(a, type(a))   # global a: still a str
```

```
0 <class 'int'>
data <class 'str'>
```

With `global a` inside the function, there would be only **one** `a`, and `a = 0` would replace the string with the integer:

```python
a = "data"

def dummy():
    global a
    a = 0           # changes the global a itself
    print(a, type(a))

dummy()
print(a, type(a))
```

```
0 <class 'int'>
0 <class 'int'>
```

## 8. Mutable data: changing a list inside a function

**Mutable** means "can be changed in place". Lists, dictionaries and sets are mutable. Watch what happens with a list, **without** `global`:

```python
a = []

def dummy():
    a.append(123)
    print(a)

print(a)
dummy()
dummy()
print(a)
```

```
[]
[123]
[123, 123]
[123, 123]
```

No error, and the global list really changed. Why?

- When you create the empty list, it is stored somewhere in memory (RAM), and `a` holds a **reference** to it (Day 1's memory model: [the id() function](python-day-1-variables-memory-operators.md#7-the-id-function-and-the-memory-model)).
- `a.append(123)` does not ask for any new memory or a new variable. It says: *go to the list that `a` refers to, and add a value to it.*
- The reference in `a` never changes. You only **read** `a` (to find the list), then change the list itself. Reading needs no `global` (section 5).

So: **mutable data can be changed inside a function without `global`, because the reference stays the same.**

But if the function **creates a new list** with `a = ...`, that is an assignment, so `a` becomes a new, local variable with a new reference:

```python
a = []

def dummy():
    a = []              # a NEW list: a is now local
    a.append(123)
    print("Inside:", a)

dummy()
print("Outside:", a)
```

```
Inside: [123]
Outside: []
```

## 9. Immutable data: strings get a new memory location

**Immutable** means "cannot be changed in place". Numbers, strings, booleans and tuples are immutable. A string method never changes the string; it builds a **new** string at a **new** memory location, and you save that back into the variable if you want it.

```python
a = "data"
print(a, id(a))

a = a.capitalize()      # a new string "Data", stored somewhere else
print(a, id(a))
```

Sample output (the numbers differ on your computer; what matters is that they are different):

```text
data 140234559821744
Data 140234559826032
```

The same happens inside a function: the parameter starts with the same reference as the argument, but saving the new string back into it gives the parameter a **new** reference. The original is untouched.

```python
def change(s):
    print("Before:", s, id(s) == id(a))   # same object as a
    s = s.capitalize()
    print("After: ", s, id(s) == id(a))   # a new object
    return s

a = "data"
value = change(a)
print(a, value)
```

```
Before: data True
After:  Data False
data Data
```

It is the same idea as writing `a = 0` and then `a = 1`: two different values, so two different memory locations, and the `id` of `a` changes.

**Summary from class:** for primitive (immutable) data, a function must use `global` to change an outside variable. For mutable data like a list, a function can change the contents without `global`, because the reference is the same. But as soon as you create something **new** inside the function, it is local.

## 10. Scope rules in one table

| Inside the function you want to... | Do you need `global`? | Example |
| --- | --- | --- |
| Read an outside variable | No | `print(a)` |
| Reassign an outside variable (`=`, `+=`) | **Yes** | `global a` then `a += 1` |
| Change a mutable outside object in place | No | `a.append(1)`, `d["k"] = 2` |
| Work with a variable only inside the function | No: create it there (local) | `a = 0` then `a += 1` |

**Local variable:** created inside a function (including its parameters); exists only while the function runs.
**Global variable:** created outside any function; readable everywhere, changeable inside a function only with `global`.

## 11. Loop control statements: break and continue

**Control flow** statements control the flow of execution: `if` / `elif` / `else` decide *whether* code runs, and `for` / `while` decide *how many times* ([Day 5](python-day-5-string-methods-fstrings-for-loops-range.md#16-for-loop-vs-while-loop) and [Day 6](python-day-6-while-loops-functions.md)).

**Loop control statements** control the **loop itself**. There are two:

| Statement | What it does |
| --- | --- |
| **`break`** | Exits the loop **prematurely**: before the loop has finished. Nothing more of the loop runs. |
| **`continue`** | **Skips** the rest of the current round (iteration), based on a condition, and goes straight to the next value. |

They work only inside `for` and `while` loops. You can write them inside an `if`, but that `if` must itself be inside a loop.

## 12. pass is not continue

Start with a plain loop: `range(1, 11)` gives 1 to 10.

```python
for i in range(1, 11):
    print(i, end=" ")
```

```
1 2 3 4 5 6 7 8 9 10 
```

Goal: skip 5. A first attempt with **`pass`** ([Day 7, section 5](python-day-7-function-arguments-args-kwargs-pip-os.md#6-empty-functions-with-pass)):

```python
for i in range(1, 11):
    if i == 5:
        pass
    else:
        print(i, end=" ")
```

```
1 2 3 4 6 7 8 9 10 
```

It *looks* like 5 was skipped. But `pass` means **do nothing**, not "skip". For `i = 5`, the `if` is true, nothing happens, and then execution carries on with whatever comes **after** the `if` / `else`. Here nothing comes after, so the loop moves on to 6.

Add one line after the `if` / `else` and the difference shows:

```python
for i in range(1, 11):
    if i == 5:
        pass
    else:
        print(i, end=" ")
    print(i, end=" ")       # after the if/else, still inside the loop
```

```
1 1 2 2 3 3 4 4 5 6 6 7 7 8 8 9 9 10 10 
```

Every number is printed twice, except 5, which is printed once: it skipped the `else`, but **not** the line after.

## 13. continue: skip one round of the loop

Replace `pass` with **`continue`**:

```python
for i in range(1, 11):
    if i == 5:
        continue
    else:
        print(i, end=" ")
    print(i, end=" ")
```

```
1 1 2 2 3 3 4 4 6 6 7 7 8 8 9 9 10 10 
```

No 5 at all. Dry run for `i = 5`: the `if` is true, Python meets `continue`, and **ignores everything after it in the loop body**. It goes straight back to the top of the loop and fetches the next value, 6.

`continue` works the same way in a `while` loop.

To the `print` output, `pass` and `continue` can look the same (section 12's first example). The **execution** is different: `pass` carries on to the next line, `continue` jumps to the next round. Do not mix them up.

**Example: print only odd numbers.** Whenever the number is even, `continue` skips the two lines below, so no `else` is needed. (The class used `range(1, 31)`.)

```python
for i in range(1, 11):
    if i % 2 == 0:
        continue
    print(i, "is not an even number")
    print(i * 10)
```

```
1 is not an even number
10
3 is not an even number
30
5 is not an even number
50
7 is not an even number
70
9 is not an even number
90
```

For 2, 4, 6... neither `print` runs: the whole round is skipped.

## 14. break: leave the loop early

Same loop, with **`break`** instead of `continue`:

```python
for i in range(1, 11):
    if i % 2 == 0:
        break
    print(i, "is not an even number")
    print(i * 10)

print("After for loop")
```

```
1 is not an even number
10
After for loop
```

At `i = 2`, Python meets `break` and **leaves the loop completely**. It does not fetch another value. Execution continues with the first line **after** the loop.

**continue vs break:** `continue` skips one round and the loop goes on; `break` ends the loop.

## 15. break and continue in the same loop

Stop the loop at 5, skip 2, print everything else:

```python
for number in range(1, 10):
    if number == 5:
        print("Stopping at", number)
        break
    if number == 2:
        print("Skipping", number)
        continue
    print(number)

print("Loop finished")
```

```
1
Skipping 2
3
4
Stopping at 5
Loop finished
```

Dry run: 1 is printed. At 2, `continue` skips the last `print`. 3 and 4 are printed. At 5, `break` ends the loop, so 6 to 9 never happen.

The instructor said `continue` is used most often in `while` loops, and promised a better problem statement for practice. (A restaurant example, recommending food based on a customer's allergies and dislikes, was started in class but dropped as too complex to write live.)

## 16. Why exception handling? One error stops the whole program

A simple function that adds two values:

```python
def addition(value1, value2):
    return value1 + value2

print(addition(100, 200))
```

```
300
```

Called with a string, it fails. Put lines before and after the call, the way a real script would have them:

```python
def addition(value1, value2):
    return value1 + value2

print(addition(100, 200))
print(addition(100, "200"))
print("End of the Python script")
```

```text
300
TypeError: unsupported operand type(s) for +: 'int' and 'str'
```

`End of the Python script` is **never printed**. As soon as Python meets an error, **the program stops**. Nothing after the error runs.

Is that acceptable? Imagine you are the developer of Facebook. A user types a phone number where the email should go, or the wrong password. If the whole program stopped every time someone typed a wrong value, Facebook would go down for everyone. Real programs must **keep running** even when something goes wrong.

That is what **exception handling** is for. In programming, an error is called an **exception**. Exception handling is a way to say: *if this goes wrong, do this instead*, so the code carries on, even if it cannot give the real answer.

## 17. try and except

Dividing by zero is impossible, so Python raises an error and stops:

```python
value = 100
print(value / 0)
print("End of the Python script")
```

```text
ZeroDivisionError: division by zero
```

With **`try`** and **`except`**, written much like `if` and `else`:

```python
value = 100

try:
    print(value / 0)            # the original logic
except:
    print("Program failed")     # what to do if it fails

print("End of the Python script")
```

```
Program failed
End of the Python script
```

No error, and the last line ran. The program ended because all its lines were executed, **not** because of an error.

- **`try`**: your original logic. It can be one line or 2,000 lines.
- **`except`**: the "otherwise" case: what to do if anything in `try` fails. Here it just prints a message.

**How is this different from `if` / `else`?** `if` / `else` choose a path based on a condition. If an error happens inside an `if` block, the program still crashes. With `try`, an error inside the block sends execution to `except` instead.

`try` / `except` works the same in notebooks and in `.py` files. Real project code usually lives in `.py` files.

## 18. The full form: try, except, else, finally

```text
try:
    # actual logic
except:
    # runs only if the logic above fails
else:
    # runs only if there was NO exception in try
finally:
    # runs ALWAYS
```

- `try` and `except` are required together: you cannot have `try` alone or `except` alone.
- **`else`** and **`finally`** are **optional**.

**Why `else`?** If you print a value after the block, you cannot tell whether it came from the `try` path or the `except` path. `else` runs **only when `try` succeeded**, so it is a clear signal that the logic worked.

**Why `finally`?** It runs **regardless**: whether `try` worked or failed, whether `except` or `else` ran. Use it for **cleanup**: closing files, deleting variables you no longer need to free memory.

Success path (dividing by 4):

```python
value1 = 100
value2 = 4

try:
    print(value1 / value2)
except:
    print("Program failed")
else:
    print("Logic worked correctly")
finally:
    print("Program cleanup is done")

print("End of the Python program")
```

```
25.0
Logic worked correctly
Program cleanup is done
End of the Python program
```

Failure path (dividing by 0): `except` runs, `else` does not, `finally` still does:

```python
value1 = 100
value2 = 0

try:
    print(value1 / value2)
except:
    print("Program failed")
else:
    print("Logic worked correctly")
finally:
    print("Program cleanup is done")

print("End of the Python program")
```

```
Program failed
Program cleanup is done
End of the Python program
```

## 19. Seeing the error: except Exception as e

There is a problem with a bare `except`: the program no longer crashes, but you **do not know why it failed**. Python's own error said `ZeroDivisionError: division by zero`, which tells you exactly what to fix. Now imagine 1,000 lines of code with many `try` / `except` blocks and no error messages: you could not debug it.

The fix is to **catch what Python throws**. Every error in Python falls under one root name, **`Exception`**. Write:

```python
value1 = 100
value2 = 0

try:
    print(value1 / value2)
except Exception as e:
    print("Program failed:", e)

print("End of the Python program")
```

```
Program failed: division by zero
End of the Python program
```

`except Exception as e` means: *whatever error this code raises, catch it and give it the name `e`* (`as` creates an alias, a short name). Printing `e` shows the same message Python would have shown, but the program keeps running.

**Can it tell me which line failed?** Not on its own. In class: to know exactly which line failed, wrap each line in its own `try` / `except`, or use tracing, which was not covered.

## 20. Exception names and messages

Python's error line has two parts: `ExceptionName: message`. The **name** is the type of error; the **message** is the detail. One exception type can have many different messages.

```text
ZeroDivisionError: division by zero
^ exception name   ^ message
```

The exceptions met in this class:

| Exception | When you get it | Example message |
| --- | --- | --- |
| `UnboundLocalError` | A function changes a variable it treats as local before giving it a value (section 1) | `cannot access local variable 'a' where it is not associated with a value` |
| `ZeroDivisionError` | Dividing by zero | `division by zero` |
| `TypeError` | An operation on the wrong type, like `"100" / 2` or `100 + "200"` | `unsupported operand type(s) for /: 'str' and 'int'` |
| `FileNotFoundError` | Opening a file that does not exist in `"r"` mode | `[Errno 2] No such file or directory: '123.txt'` |

You will meet more as you write more code. Catching them by name is the next section.

## 21. Several except blocks: a different action for each error

So far every error runs the same `except` code. Often you want a **different action for each kind of error**: one thing for a `TypeError`, another for a `ZeroDivisionError`. Name the exception after `except`, and write as many `except` blocks as you need, just like `elif`:

```text
try:
    # actual logic
except ZeroDivisionError:
    # only for division by zero
except FileNotFoundError:
    # only for a missing file
except Exception as e:
    # any other error
else:
    # only if no exception
finally:
    # always
```

Python checks the `except` blocks from top to bottom and runs the **first one that matches** the error. There can be any number of `except` blocks, but only one `else` and one `finally`.

A **generic `except Exception as e`** at the end catches anything the named blocks did not ("something went wrong"), so an unexpected error still does not crash the program. Put it **last**: `Exception` matches every error, so any named block after it would never run.

```python
def divide(a, b):
    try:
        result = a / b
    except ZeroDivisionError:
        print("You cannot divide by zero")
    except TypeError as e:
        print("Wrong type:", e)
    except Exception as e:
        print("Something went wrong:", e)
    else:
        print("Result:", result)
    finally:
        print("Done")

divide(100, 4)
divide(100, 0)
divide("100", 4)
```

```
Result: 25.0
Done
You cannot divide by zero
Done
Wrong type: unsupported operand type(s) for /: 'str' and 'int'
Done
```

## 22. Worked example: read a number from a file and divide it

The class built this program step by step, improving it each time an error appeared. *"This is how we improve the code: by iterating."*

**The task:** a file `variables.txt` holds one number (100). Read it, ask the user for a number, divide the file's number by the user's number, and print the answer.

### Step 1: the plain code

```python
# setup: create variables.txt with a single number
f = open("variables.txt", "w")
f.write("100")
f.close()

def read_file(file_name):
    f = open(file_name, "r")
    content = f.read()
    f.close()
    return content

def main_code(file_name):
    data = float(read_file(file_name))
    number = float(input("Enter a number: "))
    print(data / number)

main_code("variables.txt")
```

```text
Enter a number: 4
25.0
```

`main_code` takes the file name as a parameter, because the function inside it, `read_file`, needs one. Two things can go wrong here:

- The **file name is wrong**: try `main_code("123.txt")` and you get `FileNotFoundError: [Errno 2] No such file or directory: '123.txt'`.
- The user types **0**: `ZeroDivisionError: float division by zero`.

### Step 2: handle both, with a fallback file

Plan: if the file is not found, fall back to a default file that we know exists, and run the logic again. If the user types 0, print a message. Anything else: a generic message.

The first version in class had two bugs, both worth learning from:

1. The `except FileNotFoundError` block called `main_code` again with the **same wrong file name**, so it failed again. The fallback must use the correct name.
2. Typing 0 while running the code **inside the `except` block** still crashed the program. **An `except` block cannot handle its own errors.** The outer `except ZeroDivisionError` only covers the outer `try`. Code inside an `except` block that can fail needs **its own** `try` / `except`.

The fixed program:

```python
# setup: create variables.txt with a single number
f = open("variables.txt", "w")
f.write("100")
f.close()

def read_file(file_name):
    f = open(file_name, "r")
    content = f.read()
    f.close()
    return content

def main_code(file_name):
    data = float(read_file(file_name))
    number = float(input("Enter a number: "))
    print(data / number)

file_name = "123.txt"           # a wrong file name, on purpose

try:
    main_code(file_name)
except FileNotFoundError:
    print("Handling by FileNotFoundError")
    try:
        main_code("variables.txt")          # the correct, default file
    except ZeroDivisionError as e:
        print(f"User is trying to divide by zero: {e}")
except ZeroDivisionError as e:
    print(f"User is trying to divide by zero: {e}")
except Exception as e:
    print("Something went wrong:", e)
else:
    print("Code executed successfully")
finally:
    print("Data cleaning done")
```

Run with the wrong file name, typing 0:

```text
Handling by FileNotFoundError
Enter a number: 0
User is trying to divide by zero: float division by zero
Data cleaning done
```

Run with the wrong file name, typing 4:

```text
Handling by FileNotFoundError
Enter a number: 4
25.0
Data cleaning done
```

Even in the second run, `else` does not print: the outer `try` **did** fail (file not found), so the outer `else` is skipped, even though the fallback worked.

Now set `file_name = "variables.txt"` (the correct name) and run again. `FileNotFoundError` never happens.

Typing 4:

```text
Enter a number: 4
25.0
Code executed successfully
Data cleaning done
```

Typing 0:

```text
Enter a number: 0
User is trying to divide by zero: float division by zero
Data cleaning done
```

### Reading the structure as boxes

The instructor drew boxes around the code to show the paths. Zoom into one box at a time:

```text
try: main_code(file_name)                   <- level 1: the main logic
│
├── except FileNotFoundError:               <- path 1: the file name is wrong
│       try: main_code("variables.txt")     <- inside path 1, this is now "the main code"
│       except ZeroDivisionError:           <- the user typed 0 on the fallback run
│
├── except ZeroDivisionError:               <- path 2: the file is right, the user typed 0
├── except Exception:                       <- anything else
├── else:                                   <- no error in the outer try
└── finally:                                <- always
```

- **Wrong file name** → path 1. Forget the rest of the code and look only inside that box: it has its own `try` with its own `except`, because the user can still type 0 there.
- **Right file name, user types 0** → path 2.
- **Right file name, valid number** → `else`.
- **`finally`** runs in every case.

*In production, no code is written without `try` / `except`.* A good developer knows the code can break, and decides in advance what should happen when it does.

## 23. Real-world applications

| Concept | Where it is used |
| --- | --- |
| Local variables | Keeping each function self-contained: its working variables cannot clash with the rest of the program. |
| `global` | Counters or settings shared across a small script (use sparingly; passing values as parameters and returning results is usually clearer). |
| Mutating a list in a function | Collecting results: a function that appends each processed record, log line or prediction to a shared list. |
| `continue` | Skipping bad or empty rows while processing a file or dataset, and moving on to the next. |
| `break` | Stopping a search once the item is found; stopping input after too many wrong PIN attempts. |
| `try` / `except` | Login forms, payment pages, any user input: a wrong value shows a message instead of crashing the app. |
| Named `except` blocks | Different responses for different failures: a missing file falls back to a default, a bad number asks again. |
| `except Exception as e` | Logging the real error message so developers can debug, while users see a friendly message. |
| `finally` | Cleanup that must always happen: closing files and database connections, freeing memory. |

## 24. Important interview questions

**1. What is the scope of a variable? What are local and global variables?**
Scope is where in the code a variable can be used. A **local** variable is created inside a function (parameters included) and exists only while that function runs. A **global** variable is created outside any function and can be read anywhere in the file.

**2. Why does this raise `UnboundLocalError`?**

```python
count = 0

def increment():
    count += 1

increment()
```

```text
UnboundLocalError: cannot access local variable 'count' where it is not associated with a value
```

Because the function assigns to `count`, Python treats `count` as local to the whole function. `count += 1` needs the local `count`'s current value, and it has none yet. Fix it with `global count` (or pass the value in and return the new one).

**3. When do you need the `global` keyword?**
Only to **reassign** a global variable inside a function (`=`, `+=` and so on). Reading it does not need `global`, and neither does changing a mutable object in place (like `append` on a global list).

**4. Why can a function append to a global list without `global`, but not add 1 to a global integer?**
`append` changes the list the variable refers to; the variable's reference never changes, so it is only read. `x += 1` on an integer creates a new integer object and reassigns the variable, which is an assignment and makes the name local.

**5. What does this print?**

```python
x = 5

def f():
    x = 10
    print(x)

f()
print(x)
```

```
10
5
```

The `x` inside `f` is a new local variable; the global `x` is unchanged.

**6. What is the difference between `break`, `continue` and `pass`?**
`break` exits the loop immediately. `continue` skips the rest of the current iteration and moves to the next one. `pass` does nothing; execution simply continues with the next line. `pass` is a placeholder; `break` and `continue` work only inside loops.

**7. What does this print?**

```python
for i in range(1, 8):
    if i == 3:
        continue
    if i == 6:
        break
    print(i, end=" ")
```

```
1 2 4 5 
```

**8. What is an exception? Is exception handling the same as error handling?**
An exception is Python's name for an error that happens while the program runs. Yes, the terms are used interchangeably. Without handling, an exception stops the program.

**9. Explain `try`, `except`, `else` and `finally`.**
`try` holds the code that might fail. `except` runs if it fails. `else` runs only if `try` raised no exception. `finally` always runs, and is used for cleanup. `try` must have at least one `except` (or a `finally`); `else` and `finally` are optional.

**10. Why is a bare `except:` a bad idea, and what is better?**
It hides the error, so you cannot debug. Catch specific exceptions (`except ZeroDivisionError:`), and use `except Exception as e:` with the message logged or printed when you need a catch-all.

**11. If an error happens inside an `except` block, will the other `except` blocks of the same `try` catch it?**
No. The `except` blocks only cover the code in their `try`. Code in an `except` block that can fail needs its own `try` / `except`.

**12. In what order should multiple `except` blocks be written?**
Most specific first, generic `except Exception` last. Python runs the first block that matches, and `Exception` matches everything.

**13. What does this print?**

```python
def check(b):
    try:
        r = 10 / b
    except ZeroDivisionError:
        print("zero")
    else:
        print("ok", r)
    finally:
        print("end")

check(0)
check(5)
```

```
zero
end
ok 2.0
end
```

**14. Name the exceptions you met in this class and when each happens.**
`UnboundLocalError` (a function changes a variable it treats as local before it has a value), `ZeroDivisionError` (dividing by zero), `TypeError` (an operation on the wrong type, like `100 + "200"`), `FileNotFoundError` (opening a missing file to read).

## 25. Q&A highlights

**Can a local and a global variable have the same name?** Yes. They are two different variables with different data (section 3).

**Can a local and a global variable have different data types?** Yes (section 7).

**Which is preferred, local or global?** Neither. It depends on what the solution needs.

**Why did the list example work without `global`?** A list is mutable. `append` changes the list at the same reference, so the variable itself is never reassigned. This does not apply to a variable holding a single (primitive) value.

**Did we cover the LEGB rule?** No. LEGB stands for Local, Enclosing, Global, Built-in: the order in which Python looks up a name. You already know L and G from today. B is the built-in names Python defines for you (like `print` and `len`). It will come up naturally with OOP and modules; it is not taught separately.

**Why compare `pass` with `continue` in the middle of teaching `break`?** Many people solve "skip 5" with either one, and the printed output can look the same. The point was that the execution is different (sections 12 and 13).

**Is `try` / `except` like try-catch in SQL (or other languages)?** Yes, the same idea.

**Does `try` / `except` work in notebooks, or only in `.py` files?** Both. Real project code is usually in `.py` files.

**Can I print which line the error is on?** Only by giving each line its own `try` / `except`, or with tracing, which was not covered.

**Is there a way to "throw" an error yourself?** Yes; it comes next class.

**Is exception the same as error?** Yes. "Exception" is the technical term. Python gives each error a name (`ZeroDivisionError`) and a message (`division by zero`), much like a key-value pair.


---

## 26. Key takeaways

1. **Scope:** a function can only use its own variables unless you tell it otherwise. Variables created inside a function, parameters included, are **local** and are erased when the function ends.
2. A variable created outside any function is **global**. A local variable with the same name is a different variable, and can even hold a different type.
3. To **reassign** a global inside a function, write **`global name`** first. Without it, any assignment makes the name local for the whole function, and using it before giving it a value raises **`UnboundLocalError`**.
4. **Reading** a global needs no `global`.
5. **Mutable** data (lists, dictionaries, sets) can be changed in place inside a function without `global`, because the reference does not change. Creating a new object with `=` makes it local.
6. **Immutable** data (numbers, strings, tuples) cannot change in place; every "change" creates a new object at a new memory location, so `id()` changes.
7. **Loop control statements** work only inside loops. **`continue`** skips the rest of the current round; **`break`** ends the loop. **`pass`** does nothing and lets execution carry on.
8. Without handling, the **first error stops the whole program**. Real programs must keep running.
9. **`try`** holds the logic; **`except`** runs if it fails; **`else`** runs only if it did not fail; **`finally`** always runs (cleanup). `else` and `finally` are optional.
10. Use **`except Exception as e`** to see the error message instead of hiding it.
11. An error has a **name** (`ZeroDivisionError`, `TypeError`, `FileNotFoundError`, `UnboundLocalError`) and a **message**.
12. Use **several named `except` blocks** for different actions, with a generic `except Exception` last.
13. An `except` block cannot handle its own errors: code inside it that can fail needs its **own** `try` / `except`.
14. In production, code is always written with exception handling.

**Before the next class:** practise all of this yourself; it cannot be learned without practice. Re-run the scope examples and predict each output before running it, especially `0 1 0` vs `0 1 1` and the list examples. Write small loops with `break` and `continue` and dry-run them. Rebuild the file-and-divide program from section 22 and try every path: wrong file name, right file name, 0, a valid number, and a word instead of a number (which `except` catches it?). The class zip and PDF were shared. Next class: the rest of exception handling (raising your own exceptions, more exception types), exit commands, a practice program combining scope and exceptions, and then **object-oriented programming**.
