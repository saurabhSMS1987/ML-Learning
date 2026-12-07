# Python Day 3: Notebooks in VS Code, Keywords, String strip Methods and if / elif / else

> Study notes from the DS and AI Bootcamp, Python Day 3 class (20 Sep 2026). Follows [Day 2: Assignment and Identity Operators, print, Comments, input() and Typecasting](python-day-2-assignment-identity-input-typecasting.md).

## Overview

This class set up Jupyter notebooks inside VS Code (using the course's `uv` environment), listed Python's keywords, introduced string **methods** with `strip()`, `lstrip()` and `rstrip()`, and then started **control flow**: what it is, its two branches (conditional execution and iteration), and conditional execution with `if`, `else`, `elif` and nested `if`. Loops (iteration) were introduced only as an idea and move to the next class.

Topics already covered in earlier notes are not repeated; where this class extends one, the notes link back. Where the transcript was garbled or the instructor misspoke, the notes give the corrected Python and say so in a **Note**.

## Contents

1. [Prerequisites for this class](#1-prerequisites-for-this-class)
2. [Why notebooks: script (.py) vs notebook (.ipynb)](#2-why-notebooks-script-py-vs-notebook-ipynb)
3. [Setting up notebooks in VS Code](#3-setting-up-notebooks-in-vs-code)
4. [Working in a VS Code notebook](#4-working-in-a-vs-code-notebook)
5. [Python keywords](#5-python-keywords)
6. [String operations and methods](#6-string-operations-and-methods)
7. [strip(), lstrip() and rstrip()](#7-strip-lstrip-and-rstrip)
8. [In-class exercise: remove spaces without strip()](#8-in-class-exercise-remove-spaces-without-strip)
9. [What is control flow?](#9-what-is-control-flow)
10. [The if statement](#10-the-if-statement)
11. [if / else](#11-if--else)
12. [Several separate ifs vs if / elif / else](#12-several-separate-ifs-vs-if--elif--else)
13. [Nested if / else](#13-nested-if--else)
14. [Assignment: party check with if / else](#14-assignment-party-check-with-if--else)
15. [Q&A highlights](#15-qa-highlights)
16. [Key takeaways](#16-key-takeaways)

---

## 1. Prerequisites for this class

The instructor expects these to be revised before moving on (all covered in earlier classes):

- `uv` and virtual environments: creating and activating one.
- What a `.py` file (Python script) is, and running it from anywhere with `python file.py` plus basic OS commands such as `cd` ([Day 2, section 5](python-day-2-assignment-identity-input-typecasting.md#5-running-a-py-file-from-the-terminal)).
- Variables, data types, operators, comments, input/output ("I/O") and typecasting ([Day 1](python-day-1-variables-memory-operators.md), [Day 2](python-day-2-assignment-identity-input-typecasting.md)).
- `.ipynb` notebooks (used in Google Colab so far).

There was no Wednesday class that week; the next class was Saturday 26 Sep 2026. From then on the pace goes up.

## 2. Why notebooks: script (.py) vs notebook (.ipynb)

The basic comparison table is in [Day 2, section 4](python-day-2-assignment-identity-input-typecasting.md#4-notebook-ipynb-vs-script-py-and-vs-code). New in this class is **why** both exist.

**A `.py` script runs everything at once, top to bottom.** If line 4 has an error, Python stops there and none of the lines below it run. So a script is for code you already know works: the final program you deploy.

**A notebook is split into cells you run independently.** Change one cell and re-run only that cell. An error in one cell does not stop you running the others, unless another cell depends on it (for example, it uses a variable the broken cell was supposed to create). That makes a notebook a testing ground:

- Try three versions of, say, a BMI calculation in three cells, keep the best one, and copy only that into the final `.py` file.
- Each cell's output appears right under it, instead of a thousand lines of terminal output every time.

**Why data science needs this:** data work is experimentation. You run some code to get an insight, then more code for another insight, note down what you found, and only then turn the decision into final code, which lives in a `.py` file.

You *can* experiment in a `.py` file too; a notebook is just more convenient for it.

## 3. Setting up notebooks in VS Code

To run `.ipynb` files in VS Code with your own `uv` environment (instead of Google's Python in Colab), there are four steps. The commands are in `UV commands-1.txt` in the 13 Sep 2026 resources zip.

| Step | What you do | Why |
| --- | --- | --- |
| 1 | Activate your `uv` environment in the terminal | The next commands must run inside that environment |
| 2 | `uv pip install ipykernel` | Installs the package that lets this Python run notebook cells one at a time |
| 3 | `python -m ipykernel install --user --name <env-name> --display-name "<env-name>"` | Registers the environment as a Jupyter kernel in the usual place where VS Code looks |
| 4 | In VS Code's Extensions panel, install **Jupyter** (publisher: Microsoft) | Gives VS Code the notebook interface (cells, Run buttons, Markdown) |

```bash
# Step 1: activate (use your own environment folder)
.venv\Scripts\activate          # Windows
source .venv/bin/activate       # macOS / Linux

# Step 2: install ipykernel into the active environment
uv pip install ipykernel

# Step 3: register the environment as a kernel
python -m ipykernel install --user --name uds3-uv-venv --display-name "uds3-uv-venv"
```

Details for step 3:

- `--name` is your `uv` environment's name (the same name you see when you activate it). Replace `uds3-uv-venv` with yours.
- `--display-name` is the label shown in VS Code's kernel list. It can be anything, but keeping it the same as the environment name avoids confusion.
- `--user` is a flag, not a username: it registers the kernel for your user account. Do not type your name there.

Install only the extension called **Jupyter** from Microsoft. Similar-looking ones such as "Jupyter Keymap" are different extensions.

### What a kernel is

The **kernel** is the Python that actually runs your notebook's cells. The instructor's short version: "your kernel is your `python.exe`". Strictly, it is a process started from that Python (through `ipykernel`) that receives one cell at a time, runs it, and sends back the output. In Colab, Google connects you to its kernel when you click **Connect**; in VS Code, you pick one with **Select Kernel**.

### Why each step is needed

- **Python cannot run a notebook directly.** `python test.ipynb` does not work: Python runs code and `.py` files, while an `.ipynb` file is a JSON document full of separate cells. `ipykernel` (step 2) is what lets Python run those cells one by one.
- **Without step 3, VS Code may not find your environment.** VS Code searches the usual locations on your computer, not every folder. Registering the kernel puts your environment where VS Code looks.
- **Restart VS Code after the setup.** VS Code does not notice the new kernel while it is open. In class the environment only appeared in the list after a restart.

### Activate vs select (from the Q&A)

| Where you work | What you do | How |
| --- | --- | --- |
| Terminal (running `.py` files) | **Activate** the environment | Run the activate command |
| Notebook (`.ipynb`) | **Select** the environment as a kernel | Click **Select Kernel → Python Environments** and pick it |

A notebook has no terminal to run an activate command in, and a terminal has no button to select a kernel. You activate every time you open a new terminal, just as you open WhatsApp every time you want to send a message. In an interview, say "my `uv` environment is called XYZ", not "my activation is XYZ".

If the setup does not work for you, keep using Google Colab and fix it later from the class recording; the Python is the same.

## 4. Working in a VS Code notebook

Create a file with the `.ipynb` extension (for example `test.ipynb`) and VS Code opens it as a notebook automatically, with **+ Code** and **+ Markdown** buttons and **Select Kernel** at the top right. It works like Colab, with a slightly different look.

- **Markdown cells** are what Colab calls text cells. Markdown is a separate formatting language, not Python, so it cannot be run as code.
- **Change a cell's language** without deleting it: click the language label at the bottom right of the cell (`Markdown` or `Python`) and choose the other one. Colab does not have this.
- **`input()` in a VS Code notebook** opens a box at the top of the window, not in the terminal.

### A notebook displays the last line for you

In a notebook cell, if the **last line** is a bare value or variable (no `print`), the notebook shows its value. This is a notebook feature, not Python:

```python
12
print("Jello")
kn_academy_batch_name = "   Ultimate Data Science & AI Engineer Bootcamp 3.0 "
kn_academy_batch_name
```

```text
Jello
'   Ultimate Data Science & AI Engineer Bootcamp 3.0 '
```

- Only the last bare line is displayed. The `12` on the first line is evaluated but not shown.
- The displayed string has quotes around it, so you can see where it starts and ends, including any hidden spaces. `print()` shows the text without quotes, so leading and trailing spaces are hard to spot.
- In a `.py` file the same code shows only `Jello`. A bare `12` or a bare variable name on its own line does nothing in a script; you must use `print()`.

> **Note:** the instructor said "notebook only runs the last line". Every line in the cell runs; the notebook only *displays* the value of the last line automatically.

## 5. Python keywords

**Keywords** are special words that are part of the language itself, with a fixed meaning (every language, such as Java or C++, has its own). You cannot use them as variable names ([Day 1, naming conventions](python-day-1-variables-memory-operators.md#3-naming-conventions)).

Python keeps the list in its `keyword` module:

```python
import keyword          # bring the "keyword" book from the library
print(keyword.kwlist)   # kwlist = keyword list
```

```text
['False', 'None', 'True', 'and', 'as', 'assert', 'async', 'await', 'break', 'class', 'continue', 'def', 'del', 'elif', 'else', 'except', 'finally', 'for', 'from', 'global', 'if', 'import', 'in', 'is', 'lambda', 'nonlocal', 'not', 'or', 'pass', 'raise', 'return', 'try', 'while', 'with', 'yield']
```

- `import` will be explained properly later. For now: the file you are in is you, and `import keyword` brings a book called `keyword` from Python's library so you can read from it. Without importing it, `keyword.kwlist` fails with `NameError`, because you do not have the book.
- `keyword` itself is **not** a keyword (it is not in the list), but `import` is.
- Your editor colours keywords differently from ordinary names (try typing `global`, `in` and `abc`). That colouring is a quick way to spot one.
- You do not need to memorise this list; nobody asks it in interviews. You will learn what each keyword does as the course goes on.

> **Note:** the instructor listed `print`, `id` and `input` among the keywords seen so far. They are **built-in functions**, not keywords: they are not in `kwlist`, and `keyword.iskeyword("print")` returns `False`. The keywords seen so far are `True`, `False`, `and`, `or`, `not`, `is`, `del` and `import`, and now `if`, `elif` and `else`. (The exact list depends on the Python version. Python 3.10+ also has "soft keywords" such as `match` and `case`, listed in `keyword.softkwlist`.)

## 6. String operations and methods

A string (`str`) is a data type for text: a **sequence of characters**. The characters can be letters, digits, spaces and symbols.

Every data type in Python comes with rules and abilities that its developers built in. For example, `1 + 1` adds numbers but `"1" + "1"` joins strings ([Day 2, concatenation](python-day-2-assignment-identity-input-typecasting.md#11-string--string-is-concatenation)), and `1 + 1.0` gives the float `2.0`. Strings have many built-in abilities; using them is called **string operations**.

An ability that belongs to a data type is called a **method**. You call it with a dot after the value or variable:

```python
kn_academy_batch_name = "   Ultimate Data Science & AI Engineer Bootcamp 3.0 "
kn_academy_batch_name.strip()     # variable . method name ( )
```

- The dot means "use an ability of this value's data type". The method name comes after the dot, followed by brackets.
- Methods depend on the data type. An `int` has no `strip()`:

```python
a = 12
a.strip()   # AttributeError: 'int' object has no attribute 'strip'
```

- Method names are case sensitive: `kn_academy_batch_name.STRIP()` raises `AttributeError: 'str' object has no attribute 'STRIP'`.

More string methods (`capitalize()`, `title()`, slicing and others) will come together with the other data types: lists, tuples, dictionaries and sets. Slicing works on several of them, so it will be taught there once.

## 7. strip(), lstrip() and rstrip()

Spaces typed by mistake at the start or end of text are common in real data. Think of a Google Form where people type whatever they like; that text goes straight into a database, and cleaning it is your job.

| Method | Removes spaces from |
| --- | --- |
| `.strip()` | both ends (left and right) |
| `.lstrip()` | the left (start) only |
| `.rstrip()` | the right (end) only |

```python
kn_academy_batch_name = "   Ultimate Data Science & AI Engineer Bootcamp 3.0 "

kn_academy_batch_name.strip()    # 'Ultimate Data Science & AI Engineer Bootcamp 3.0'
kn_academy_batch_name.lstrip()   # 'Ultimate Data Science & AI Engineer Bootcamp 3.0 '
kn_academy_batch_name.rstrip()   # '   Ultimate Data Science & AI Engineer Bootcamp 3.0'
```

(Each line shows what a notebook displays when that line is the last one in its cell.)

`strip()` does the work of `lstrip()` and `rstrip()` together. None of them touch spaces **between** words; Python has no single method for that, and if you need it you sometimes write your own logic.

### A method does not change the variable

```python
kn_academy_batch_name.strip()   # notebook shows the stripped text...
kn_academy_batch_name           # ...but the variable still has its spaces
```

```text
'   Ultimate Data Science & AI Engineer Bootcamp 3.0 '
```

`strip()` returns a **new**, cleaned string. To keep it, assign it back: `kn_academy_batch_name = kn_academy_batch_name.strip()`. This is the same as with numbers: `a + 1` computes 2 but does not store it; `a = a + 1` does.

```python
a = 1
a + 1        # calculates 2, stores nothing
print(a)     # 1

a = a + 1    # calculate, then store back in a
print(a)     # 2
```

> **Note:** strings in Python are **immutable** (they can never be changed in place), so every string method returns a new string. This is why the assignment is always needed. Also, the strip methods remove all **whitespace** at the ends, not only spaces: tabs (`\t`) and newlines (`\n`) too. You can also pass the characters to remove, for example `"--hi--".strip("-")` gives `'hi'`.

## 8. In-class exercise: remove spaces without strip()

Task: remove the spaces from both ends of the batch name using only `lstrip()` and `rstrip()`. Expected output: `'Ultimate Data Science & AI Engineer Bootcamp 3.0'`.

**Technique 1: two steps, saving each time**

```python
kn_academy_batch_name = "   Ultimate Data Science & AI Engineer Bootcamp 3.0 "
kn_academy_batch_name = kn_academy_batch_name.lstrip()
kn_academy_batch_name = kn_academy_batch_name.rstrip()
kn_academy_batch_name   # 'Ultimate Data Science & AI Engineer Bootcamp 3.0'
```

**Technique 2: chain the methods (shorter)**

```python
kn_academy_batch_name = "   Ultimate Data Science & AI Engineer Bootcamp 3.0 "
kn_academy_batch_name = kn_academy_batch_name.lstrip().rstrip()
kn_academy_batch_name   # 'Ultimate Data Science & AI Engineer Bootcamp 3.0'
```

Chained methods run **left to right, one after the other**, not at the same time. Dry run:

1. `kn_academy_batch_name.lstrip()` returns `'Ultimate Data Science & AI Engineer Bootcamp 3.0 '` (left spaces gone).
2. That value replaces the first part, so the line is now `'Ultimate ... 3.0 '.rstrip()`, which returns `'Ultimate Data Science & AI Engineer Bootcamp 3.0'`.
3. The final value is stored back in `kn_academy_batch_name`.

**Does not work:**

```python
kn_academy_batch_name = "   Ultimate Data Science & AI Engineer Bootcamp 3.0 "
kn_academy_batch_name.lstrip()
kn_academy_batch_name.rstrip()
kn_academy_batch_name   # '   Ultimate Data Science & AI Engineer Bootcamp 3.0 '  (unchanged)
```

Both results were computed and thrown away, because nothing was assigned (section 7). Technique 2 is the better code: fewer lines, one assignment.

Rule: test your code by running it. "Coding does not work with our logic": an answer that looks right is only right once it runs and gives the expected output.

## 9. What is control flow?

**Control flow** decides the **order in which code runs**. It is a category of concepts, not a single concept.

So far, every program ran in sequence: top to bottom, line by line, with no way to skip a line or jump elsewhere. Control flow gives us that control. It has two branches:

| Branch | What it does | Built with |
| --- | --- | --- |
| **Conditional execution** | Runs some lines only when a condition is true | `if`, `elif`, `else` (this class) |
| **Iteration** | Runs the same lines several times | loops (next class) |

The conditions are written with the relational (comparison) and logical operators from [Day 1](python-day-1-variables-memory-operators.md#11-relational-comparison-operators), which already return `True` or `False`.

Iteration example: to print `hello` 5 times you would write `print("hello")` 5 times. With a loop you write it once and say how many times to run it; changing 5 to 500 is a one-character edit.

> **Note:** comments do not control the flow. Python skips a line that starts with `#` entirely; it never runs it.

## 10. The if statement

**Syntax** means the blueprint for writing something. For example, a variable's syntax is `name = value`, and following it you write `a = 2`.

The syntax of `if`:

```python
if condition:
    code to run when the condition is True
```

- Write `if`, a space, the condition, then a colon `:`.
- The lines that belong to the `if` are **indented**. That indented group is the **block**.
- If the condition is `True`, Python runs the block. If it is `False`, Python skips the whole block.
- After the block (or after skipping it), Python carries on with the next un-indented line, back in the normal sequence.
- Brackets around the condition, `if (a > 3):`, are optional. They do not change the result but can make the condition easier to read.

### Dry run

```python
a = 3
if a > 3:
    print(a)
    a = a + 1
    print(a)
print("Hello World")
```

| `a` | `a > 3` | What runs | Output |
| --- | --- | --- | --- |
| `3` | `False` | Block skipped, then the last line | `Hello World` |
| `5` | `True` | All 3 block lines, then the last line | `5`, `6`, `Hello World` |

With `a = 5`: print 5, then `a` becomes 6 (stored in memory, not printed), then print 6. The block is finished, so Python leaves it and prints `Hello World`.

### Indentation

Indentation is how Python knows which lines are inside the block. In VS Code, after you type the colon and press Enter, the next line is indented automatically. Use the Tab key rather than typing spaces by hand.

```python
a = 5
if a > 3:
print(a)    # IndentationError: expected an indented block after 'if' statement on line 2
```

> **Note:** in class the Tab key looked like 3 spaces and the instructor concluded "tab is 3 spaces". The standard for Python (PEP 8) is **4 spaces** per indentation level, and VS Code inserts 4 spaces when you press Tab in a Python file by default; the visible width depends on the editor's font and settings. What matters to Python is that every line in a block has **the same** indentation. Mixing different amounts raises `IndentationError`, and mixing tabs with spaces can raise `TabError`.

### Example: can you go to a party?

```python
# code that decides whether age is suitable for a party
age = float(input("Enter your age : "))
if (age >= 18):
    print("You can go for a party")
print("Decision made")
```

```text
Enter your age : 45
You can go for a party
Decision made
```

```text
Enter your age : 10
Decision made
```

- Without the `input()` line, `age` would not exist and the `if` would raise `NameError`.
- `float()` is used so ages like `17.5` work. Comparing a float with an int (`age >= 18`) is fine: `2.0 > 1` is just maths.

With age 10 the program says "Decision made", but no decision is shown. That is the gap `else` fills.

## 11. if / else

`else` is the **otherwise** case: what to do when the `if` condition is `False`.

```python
age = float(input("Enter your age : "))
if (age >= 18):
    print("You can go for a party")
else:
    print("You cannot go for a party")
print("Decision made")
```

```text
Enter your age : 10
You cannot go for a party
Decision made
```

```text
        age >= 18 ?
        /         \
     True         False
      |             |
  "You can go"   "You cannot go"
        \         /
      "Decision made"
```

- `else` has **no condition**. You do not write `else age < 18:`; everything that is not true for the `if` goes to `else` automatically.
- Exactly one of the two blocks runs, never both and never neither.
- A block can hold any amount of code: one line or a hundred lines, including other `if` statements.
- `if` can be used alone. `else` cannot: it needs an `if` before it, otherwise it is a `SyntaxError`.

Real-world example: Google Chrome checks whether the internet is connected. **If** it is, you can search. **Else**, it shows the offline dinosaur game. Some situations need only `if` (do something only when a condition holds); others need `if` and `else`.

## 12. Several separate ifs vs if / elif / else

**Problem:** a class has 100 students. Categorise them by marks:

| Category | Marks |
| --- | --- |
| Brilliant | 85 to 100 |
| Great | 75 to 84 |
| Good | 60 to 74 |

There is more than one "otherwise" here, so a single `if` / `else` is not enough.

### Attempt: three separate ifs

```python
marks = float(input("Enter student marks : "))
if marks >= 85 and marks <= 100:
    print("Brilliant")
if marks >= 75 and marks <= 84:
    print("Great")
if marks >= 60 and marks <= 74:
    print("Good")
```

This works, but these are **three separate blocks**. Python checks all three conditions every time, even after one has already matched. With marks 90 it prints `Brilliant`, then still checks the second and third conditions. With 3 categories that hardly matters; with 1,000 categories, Python would check all 1,000 conditions even though only one can ever be true. A human would stop at the first match.

### if / elif / else: one block, stop at the first match

`elif` ("else if") adds more conditions to the **same** block:

```python
if condition_1:
    code_1
elif condition_2:
    code_2
elif condition_3:
    code_3
else:
    code_when_nothing_matched
```

- Python checks the conditions from top to bottom. At the **first** `True` one it runs that block, then skips the rest and leaves the whole block.
- If none is true, `else` runs. Without an `else`, nothing in the block runs and Python simply moves on.
- `if` must come first and appears once per block. Any number of `elif`s may follow. `else` is optional and comes last.
- `elif` or `else` without an `if` before it is a `SyntaxError`.

### The class solution

```python
# Brilliant -> 85-100
# Great     -> 75-84
# Good      -> 60-74

marks = float(input("Enter student marks : "))
if (marks >= 85 and marks <= 100):
    print("Brilliant")
elif (marks >= 75 and marks < 85):
    print("Great")
elif (marks >= 60 and marks < 75):
    print("Good")
else:
    print("Please do better next time.")
```

| Input | Output |
| --- | --- |
| `90` | Brilliant |
| `80` | Great |
| `65` | Good |
| `23` | Please do better next time. |

- `float()` allows marks like `84.5`.
- The `else` shows an encouraging message instead of no output at all.
- The `marks <= 100` part stops a mark like 1000 from being called Brilliant.

**Fixing the gaps:** the first version used `marks <= 84` and `marks <= 74`. Then `84.5` fails every condition: it is not `>= 85` and not `<= 84`, so it lands in `else`. Writing `marks < 85` and `marks < 75` closes the gaps, because `84.9` is smaller than 85. Always ask "where can my program fail?" and test edge values like 84.5, 85, 100 and 0.

> **Note:** an input of `1000` (or `-5`) prints "Please do better next time.", which is misleading: it is an invalid mark, not a low one. One way to handle it is to check for invalid input first. Because `elif` only runs when everything above it was `False`, the later conditions can then be shorter:
>
> ```python
> marks = float(input("Enter student marks : "))
> if marks < 0 or marks > 100:
>     print("Invalid marks")
> elif marks >= 85:
>     print("Brilliant")
> elif marks >= 75:      # we only get here if marks < 85
>     print("Great")
> elif marks >= 60:      # we only get here if marks < 75
>     print("Good")
> else:
>     print("Please do better next time.")
> ```
>
> Python also allows chained comparisons: `85 <= marks <= 100` means the same as `marks >= 85 and marks <= 100`.

## 13. Nested if / else

Any code can go inside a block, including another `if` statement. An `if` inside another `if` is called a **nested if** (a block inside a block).

New requirement: among Brilliant students, those above 90 get "Brilliant ++".

```python
marks = float(input("Enter student marks : "))
if (marks >= 85 and marks <= 100):
    if marks > 90:
        print("Brilliant ++")
    else:
        print("Brilliant")
elif (marks >= 75 and marks < 85):
    print("Great")
elif (marks >= 60 and marks < 75):
    print("Good")
else:
    print("Please do better next time.")
```

| Input | Output |
| --- | --- |
| `93` | Brilliant ++ |
| `87` | Brilliant |
| `76` | Great |

How to read it:

- **Level 1** (outer block): three conditions and one otherwise.
- **Level 2** (inner block): `if marks > 90` / `else`. It is only checked when the level-1 condition `marks >= 85 and marks <= 100` is `True`.

Dry run for 93: the level-1 `if` is `True`, so go inside. Now focus only on the inner block and treat the rest as noise. `93 > 90` is `True`, so print `Brilliant ++`. The inner block is done, which completes the outer `if` branch, so the `elif`s and `else` are skipped.

When code looks big, "zoom in" in your head: follow only the branch that is true and ignore the others.

> **Note:** `marks > 90` means exactly 90 prints "Brilliant", not "Brilliant ++". Use `>=` if 90 should count.

## 14. Assignment: party check with if / else

Rewrite the party check from [Day 2, section 14](python-day-2-assignment-identity-input-typecasting.md#14-combining-relational-and-logical-operators-the-party-check) using `if` / `else`: take the person's age and the current hour (24-hour format), and print whether they can go to the party (age 18+ and time between 18 and 23).

Hint from class: if the age check already fails, there is no need to check the time at all. Only when the age is fine do you need the time check. Write meaningful messages for each case.

> **Note:** the class notebook has a cell with `check_age = (age >= 18)` and `check_current_time_condition = (current_time_24_hr >= 18) and (current_time_24_hr <= 23)` copied from Day 2 as a starting point. Run on its own it raises `NameError`, because `current_time_24_hr` is never given a value in that notebook.

<details>
<summary>One possible solution (try it yourself first)</summary>

```python
age = float(input("Enter your age : "))
current_time_24_hr = int(input("Enter the current hour (0-23) : "))

if age >= 18:
    if current_time_24_hr >= 18 and current_time_24_hr <= 23:
        print("You can go for a party")
    else:
        print("You are old enough, but it is not party time (18 to 23)")
else:
    print("You cannot go for a party: you must be 18 or older")
```

```text
Enter your age : 21
Enter the current hour (0-23) : 20
You can go for a party
```

```text
Enter your age : 21
Enter the current hour (0-23) : 16
You are old enough, but it is not party time (18 to 23)
```

</details>

A student's variation was discussed in the Q&A: anyone 21+ can go at any time, while 18 to 20-year-olds get a time check. The instructor said adding your own rules is fine, as long as the messages explain what the program decided and why.

---

## 15. Q&A highlights

**Float vs double:** a student asked about the difference. The instructor's answer: it is about precision; a double stores more digits than a float.

> **Note:** that describes languages like C and Java. Python has only one decimal type, `float`, and it is already double precision (64-bit), so there is no separate `double` in Python.

**Will interviews test Python?** For ML or AI engineer roles, Python is assumed. The problems you get are about AI; Python is just the language you solve them in, the same way a newspaper article is a writing problem, not an "English problem". Senior interviews may ask trickier Python (such as list comprehensions), not "create a variable".

**Code reviews:** if your code runs and gives the expected output for the problem, it is correct. To have it checked line by line, give an AI chatbot the problem statement and your code and ask whether it is correct.

**What to do with free time:** the instructor prefers learning something new over re-revising class material, since the classes already go into depth. Suggestions: basic definitions in cloud (what AWS is; GCP and Azure are the same ideas from different providers), system design, and hardware basics (CPU, GPU). DSA takes 6 to 12 months and is about thinking more than coding; do it if you have time, and it can be done in Python. Many SWE internship interviews do ask DSA.

**Next class:** loops (iteration), then functions and more data types.

---

## 16. Key takeaways

1. A `.py` script runs top to bottom and stops at the first error; it is for final, tested code. A notebook runs cells independently; it is for experimenting.
2. Notebook setup in VS Code: activate the `uv` environment, `uv pip install ipykernel`, register it with `python -m ipykernel install --user --name ... --display-name ...`, install Microsoft's Jupyter extension, restart VS Code, then **Select Kernel**.
3. Activate an environment in the terminal; select it as a kernel in a notebook.
4. A notebook automatically displays the value of a cell's last bare line (with quotes for strings). A script does not; use `print()`.
5. Keywords are words built into the language (`keyword.kwlist`). `print`, `input` and `id` are built-in functions, not keywords.
6. A **method** is an ability of a data type, called with a dot: `text.strip()`. Methods differ between types (`int` has no `strip`) and names are case sensitive.
7. `strip()` removes whitespace from both ends, `lstrip()` from the left, `rstrip()` from the right. They return a **new** string; assign it back to keep it.
8. Chained methods (`text.lstrip().rstrip()`) run left to right, one after the other.
9. Control flow decides the order code runs in: conditional execution (`if`) and iteration (loops).
10. The `if` block is the indented code after the colon. It runs only when the condition is `True`; then Python continues with the next un-indented line.
11. `else` has no condition and catches everything else. It cannot exist without an `if`.
12. Separate `if`s are separate blocks and are all checked. `if` / `elif` / `else` is one block that stops at the first true condition.
13. Write ranges without gaps (`< 85` rather than `<= 84` when decimals are possible) and test edge values.
14. An `if` can sit inside another block (nested if); read it by following only the true branch.

**Before the next class (26 Sep 2026):** set up notebooks in VS Code from the recording, finish the party-check assignment with `if` / `else`, and practise writing your own `if` / `elif` / `else` programs. Next class: loops.
