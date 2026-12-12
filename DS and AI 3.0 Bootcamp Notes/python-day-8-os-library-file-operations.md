# Python Day 8: The OS Library and File Operations

> Study notes from the DS and AI Bootcamp, Python Day 8 class (Sunday, 4 Oct 2026). Follows [Day 7: Function Arguments, *args, **kwargs, pip and the OS Library](python-day-7-function-arguments-args-kwargs-pip-os.md).

## Overview

This class had two parts. The first finished the **OS library** basics started in Day 7: **`os.getcwd()`**, **`os.listdir()`**, why paths use **different slashes** on Windows and on Mac/Linux, and **`os.path.join()`**, which builds a correct path for whatever system the code runs on.

The second, bigger part was **file handling**: why programs read and write files, **`open()`** and the file object, the **pointer** (cursor) that every read and write moves, the reading functions **`read()`**, **`readline()`** and **`readlines()`**, **`close()`**, writing with **`"w"`** mode, the six **file modes** (`r`, `w`, `a`, `r+`, `w+`, `a+`), and the pointer tools **`tell()`**, **`seek()`** and **`truncate()`**, used together to modify text in the middle of a file. An in-class exercise pulled out the text between square brackets in each line, and the Q&A at the end explained where reading and writing files are used in real projects.

The agenda also listed **`continue` and `break`**, and **variable scope** was still pending from Day 7. Neither was reached: the instructor moved both to the next class.

At the start, the instructor answered a common question: *why are the class examples always simple functions like `add`?* Because the goal is to learn **concepts** (how a function behaves, how that behaviour changes), not formulas. A BMI function would pull your attention to the formula instead of the concept. Machine learning later will be a few lines of code; the concepts behind those lines are what this part of the course builds.

Topics already covered in earlier notes are not repeated; where this class extends one, the notes link back. Every code block is self-contained: you can paste it into its own notebook cell or `.py` file and run it. Blocks that need a sample file **create it first** (marked `# setup`), using the writing you will learn in [section 14](#14-writing-a-file-w-mode). Blocks that list folders or show full paths show a sample output, because yours depends on your computer.

## Contents

1. [Recap: libraries and import os](#1-recap-libraries-and-import-os)
2. [os.getcwd(): where am I?](#2-osgetcwd-where-am-i)
3. [Slashes: Windows vs Mac and Linux](#3-slashes-windows-vs-mac-and-linux)
4. [os.listdir(): what is in this folder?](#4-oslistdir-what-is-in-this-folder)
5. [Building a file path by hand: two problems](#5-building-a-file-path-by-hand-two-problems)
6. [os.path.join(): build paths the stable way](#6-ospathjoin-build-paths-the-stable-way)
7. [What is file handling, and why do we need it?](#7-what-is-file-handling-and-why-do-we-need-it)
8. [Opening a file: open() and the file object](#8-opening-a-file-open-and-the-file-object)
9. [f.read() and the pointer](#9-fread-and-the-pointer)
10. [f.close(): always close the file](#10-fclose-always-close-the-file)
11. [f.readline(): one line at a time](#11-freadline-one-line-at-a-time)
12. [f.readlines() and reading line by line with a loop](#12-freadlines-and-reading-line-by-line-with-a-loop)
13. [Exercise: print the text between square brackets](#13-exercise-print-the-text-between-square-brackets)
14. [Writing a file: "w" mode](#14-writing-a-file-w-mode)
15. [Writing a Python file from Python](#15-writing-a-python-file-from-python)
16. [The file modes table](#16-the-file-modes-table)
17. [a+ mode in practice: tell(), write() and writelines()](#17-a-mode-in-practice-tell-write-and-writelines)
18. [seek(): move the pointer](#18-seek-move-the-pointer)
19. [Modifying a file: r+ and overwriting](#19-modifying-a-file-r-and-overwriting)
20. [truncate(): replace text in the middle of a file](#20-truncate-replace-text-in-the-middle-of-a-file)
21. [Why read and write files? Real project examples](#21-why-read-and-write-files-real-project-examples)
22. [Real-world applications](#22-real-world-applications)
23. [Important interview questions](#23-important-interview-questions)
24. [Q&A highlights](#24-qa-highlights)
25. [Key takeaways](#25-key-takeaways)

---

## 1. Recap: libraries and import os

From [Day 7](python-day-7-function-arguments-args-kwargs-pip-os.md#17-libraries-pip-and-pypi): a **library** is code written by other developers, one or more `.py` files sitting on your hard drive. Some come with Python, others you install with `pip`.

Python does **not** load every installed library into every file. You may have hundreds installed, and loading them all when you only need one would be wasteful. So you tell Python which one you want:

```python
import os
```

`import os` asks Python: *is a library called `os` installed? If yes, link its files to my current file so I can use its functions.*

Why no `pip install os`? `os` is one of the **default libraries** that come with Python, however you installed it (uv or any other way).

**VS Code tip:** if the notebook takes too long to connect to the kernel, close and reopen VS Code (or restart the kernel).

## 2. os.getcwd(): where am I?

**`os.getcwd()`** = **get current working directory**: the **folder** your current file is in.

Careful with the difference: the full path of the notebook file ends in the file's name (`...\04-10-2026\day8.ipynb`). The **location where the file is present** is the folder: `...\04-10-2026`. That folder is what `getcwd()` returns.

```python
import os

print(os.getcwd())
```

Sample output (Windows), for a notebook in a folder called `04-10-2026`:

```
C:\Users\you\Bootcamp\04-10-2026
```

You must write `os.` in front. If you write only `getcwd()`, Python looks for a function with that name **in your file**, finds none, and fails:

```python
try:
    getcwd()
except NameError as e:
    print("NameError:", e)
```

```
NameError: name 'getcwd' is not defined
```

`os.getcwd()` reads as: *from the library called `os`, use the function called `getcwd`.*

## 3. Slashes: Windows vs Mac and Linux

Each operating system writes paths its own way:

| System | Separator | Example |
| --- | --- | --- |
| Windows | backward slash `\` | `C:\Users\you\Bootcamp\04-10-2026` |
| Mac and Linux | forward slash `/` | `/Users/you/Bootcamp/04-10-2026` |

In a Python **string**, a single backslash starts an escape sequence (like `\n` and `\t` from [Day 7](python-day-7-function-arguments-args-kwargs-pip-os.md#15-print-uses-keyword-arguments-sep-end-n-and-t)), so in Windows paths you write it **doubled**: `"C:\\Users\\you"`. When Python shows a Windows path inside a list or a string's repr, you will also see the doubled form.

On Windows, **both** of these work:

```text
"C:\\Users\\you\\Bootcamp"      double backward slash
"C:/Users/you/Bootcamp"         forward slash
```

On Mac and Linux, only the forward slash works.

**The problem.** You write your code on Windows with `\\` paths and send it to a teammate on a Mac. On their machine the paths fail: macOS does not understand `\\` as a separator.

**The fix.** Forward slash works on **all three** systems. So if you must write a path by hand, **use forward slashes, even on Windows**. It is the more stable choice. (Even better: let `os.path.join()` choose the slash, [section 6](#6-ospathjoin-build-paths-the-stable-way).)

## 4. os.listdir(): what is in this folder?

**`os.listdir()`** returns a **list** of the names of all files and folders in a location.

- With **no argument**, the location is the current folder. In other words, it uses `os.getcwd()` by default.
- With a **path** argument (a string), it lists that folder instead.

```python
import os

# setup: create a small file so the folder is not empty
f = open("a.txt", "w")
f.write("hello, this is a dummy file")
f.close()

print(os.listdir())              # the current folder
print(os.listdir(os.getcwd()))   # the same thing, written out
```

Sample output:

```
['a.txt', 'day8.ipynb']
['a.txt', 'day8.ipynb']
```

Listing another folder by passing its path (forward slashes, the stable way):

```python
import os

print(os.listdir("C:/Users/you/Bootcamp"))     # on Mac or Linux, e.g. "/Users/you"
```

Sample output:

```
['03-10-2026', '04-10-2026', 'notes.txt']
```

You get folders and files mixed together, by name.

**`getcwd()` vs `listdir()`**, two different jobs:

| Function | Answers | Returns |
| --- | --- | --- |
| `os.getcwd()` | *Where am I?* | the current folder's path, a string |
| `os.listdir(path)` | *What is in this folder?* | a list of names (current folder if no path) |

## 5. Building a file path by hand: two problems

Task from class: get the **full path** of `a.txt`, which sits in the current folder.

One way: copy the folder path from `os.getcwd()` and add the file name by hand:

```python
folder = "C:/Users/you/Bootcamp/04-10-2026"      # pasted by hand
full_path = folder + "/" + "a.txt"                # string concatenation
print(full_path)
```

```
C:/Users/you/Bootcamp/04-10-2026/a.txt
```

The folder path ends without a slash, so we add `"/"` before the file name. **A slash after a folder means "go inside" it**: `C:/Users/you` is "inside `C:`, inside `Users`, inside `you`".

Do we really want to write paths like this in every script and machine learning project? Two problems:

1. **Choosing the slashes is manual.** A Windows developer who forgets may use `\\`, which then breaks on Mac and Linux.
2. **Writing the path is manual.** Copy, paste, add a slash, remove a slash, type the file name. Lots of work, easy to get wrong.

## 6. os.path.join(): build paths the stable way

**`os.path.join()`** solves both problems. It **joins path parts** using the correct separator for the operating system the code is **running on**.

```python
import os

file1_path = os.path.join(os.getcwd(), "a.txt")
print(file1_path)
```

Sample output on Windows, then on Mac:

```
C:\Users\you\Bootcamp\04-10-2026\a.txt
/Users/you/Bootcamp/04-10-2026/a.txt
```

The same code gives the native path on each system: the library checks which OS it is on.

A cleaner habit from class: keep the file name in its own variable, so it is easy to change later.

```python
import os

file_name = "a.txt"
file1_path = os.path.join(os.getcwd(), file_name)
print(file1_path.endswith("a.txt"))
```

```
True
```

Three things to remember:

- **It is a fancy string concatenation.** Think of `"a" + "b"` from [Day 3](python-day-3-notebooks-keywords-strings-if-else.md), but for paths, with the right slashes added.
- **It does not check that the file exists.** Its only job is to build the string. You get a path even for a file that is not there.
- **It accepts any number of parts**, like `*args` from [Day 7](python-day-7-function-arguments-args-kwargs-pip-os.md#10-args-any-number-of-positional-arguments). It keeps joining them all.

```python
import os

print(os.path.join("data", "2026", "october", "missing_file.txt"))
```

Output on Mac/Linux (on Windows the slashes are `\`):

```
data/2026/october/missing_file.txt
```

(How to **check** whether a file exists comes later.)

So far, the OS library lets us **check where we are**, **see which files are there**, and **build a correct path** to a file. Moving between folders and more will come later. You never learn a whole library, only what you need: `os` is not part of daily coding, it is what you use when your code needs to **reach files**.

**Commenting tip from class:** in VS Code, select lines and press **Ctrl + /** to comment or uncomment them all.

---

## 7. What is file handling, and why do we need it?

**File handling** is not a library. It comes with Python. It is the ability to **read, create, edit (modify) and find** files **from your Python code**, instead of opening them in Notepad.

Why would code need to read files? Because **files hold data**:

- When you give ChatGPT a `.txt` file or an image, the AI first **reads** it, then uses the content to answer. No reading, no answer.
- Machine learning data comes as files: **`.csv`, `.json`, `.xlsx`**. If you cannot read a file, you have no dataset, and no machine learning.
- Reading `student_101_essay.txt` lets you analyse what the student wrote.

Uses written in class:

1. **Store and retrieve data.**
2. **Access files** like `.csv`, `.json`, `.xlsx`.
3. **Process large files efficiently** (see [`readline()`](#11-freadline-one-line-at-a-time)).
4. **Create files**, for example your own **config files** (settings kept outside the code) or even Python code.

Nobody will ask "do you know file handling?" in a job. Reaching a file, reading it and working with its content is simply **expected** of every developer.

## 8. Opening a file: open() and the file object

To open a file you need two things:

1. **The file must exist** (for reading).
2. **Its location**: the file path.

Then call **`open(path, mode)`**. The **mode** says what you want to do; `"r"` is **read**. There are many modes; this class covers six ([section 16](#16-the-file-modes-table)).

```python
import os

# setup: create a.txt
f = open("a.txt", "w")
f.write("hello, this is a dummy file")
f.close()

file_name = "a.txt"
file1_path = os.path.join(os.getcwd(), file_name)

f = open(file1_path, "r")
print(type(f))
print(f.name.endswith("a.txt"))   # f.name is the path you opened
print(f.mode)
print(f.closed)
f.close()
```

```
<class '_io.TextIOWrapper'>
True
r
False
```

`f` is **not the content**. It is a **file object**: think of it as the data type Python uses for an open file, like a dictionary with a lot inside. It holds information about the file:

| Attribute | Gives |
| --- | --- |
| `f.name` | the file name (the path you passed) |
| `f.mode` | the mode, e.g. `'r'` |
| `f.closed` | `True` if the file has been closed |

These are **variables** of the object (no brackets). To get the content you call its **functions** (with brackets): `f.read()`, `f.readline()`, `f.readlines()`.

The name `f` is just a variable. `file`, `abc`, anything works; `f` is short for "file".

If the path is wrong, `open` in read mode fails:

```python
try:
    open("does_not_exist.txt", "r")
except FileNotFoundError as e:
    print("FileNotFoundError:", e)
```

```
FileNotFoundError: [Errno 2] No such file or directory: 'does_not_exist.txt'
```

(In class this happened because the path variable had been set in a different cell, for a different file. Re-run the cell that builds the path.)

## 9. f.read() and the pointer

**`f.read()`** reads the **entire content** of the file and returns it as **one string**.

```python
# setup: create a.txt with the same sentence on three lines
f = open("a.txt", "w")
f.write("hello, this is a dummy file\nhello, this is a dummy file\nhello, this is a dummy file")
f.close()

f = open("a.txt", "r")
content = f.read()
print(content)
print(repr(content))
print("Words:", len(content.split()))
f.close()
```

```
hello, this is a dummy file
hello, this is a dummy file
hello, this is a dummy file
'hello, this is a dummy file\nhello, this is a dummy file\nhello, this is a dummy file'
Words: 18
```

Once the content is in a Python variable, you can do **anything Python can do** with a string: `content.split()` splits on spaces and new lines, and `len()` of the result **counts the words** (6 per line, 3 lines, 18).

`repr()` shows the hidden **`\n`** characters: the new lines are part of the content.

### Reading twice gives an empty string

```python
# setup
f = open("a.txt", "w")
f.write("hello, this is a dummy file")
f.close()

f = open("a.txt", "r")
first = f.read()
second = f.read()
print(repr(first))
print(repr(second))
f.close()
```

```
'hello, this is a dummy file'
''
```

The file was not changed or deleted. The reason is the **pointer**.

### The pointer (cursor)

In Notepad or a terminal you see a **blinking cursor**: the place where the next thing happens. Files opened from code have the same thing, called the **pointer** (or cursor).

- **`open()`** opens the file and puts the pointer at the **start**.
- **`f.read()`** works like a while loop: read `h`, move; read `e`, move; ... until it reaches the **end of file (EOF)**. The pointer is now at the end.
- The next `f.read()` reads **from where the pointer is**: the end. Nothing is left, so it returns an empty string `''`.

So `f.read()` reads everything **once**. To read again, close and reopen the file (or move the pointer back with `seek()`, [section 18](#18-seek-move-the-pointer)).

## 10. f.close(): always close the file

**`f.close()`** closes the file. No more input or output (I/O) is allowed on it.

```python
# setup
f = open("a.txt", "w")
f.write("hello")
f.close()

f = open("a.txt", "r")
print(f.read())
f.close()

print(f.name)       # still works: it is only a variable kept in the object
try:
    f.read()
except ValueError as e:
    print("ValueError:", e)
```

```
hello
a.txt
ValueError: I/O operation on closed file.
```

**Always close a file when you are done.** An open file holds memory (a 1 GB file being read occupies that space), and on Windows an open file is **locked**: in class, the instructor could not delete a file ("resource busy") until the code that had it open was finished with it.

## 11. f.readline(): one line at a time

**`f.readline()`** reads **one line** (up to and including its `\n`) and moves the pointer to the **start of the next line**. Each call gives the next line; at the end it returns `''`.

```python
# setup
f = open("a.txt", "w")
f.write("line one\nline two\nline three\n")
f.close()

f = open("a.txt", "r")
print(repr(f.readline()))
print(repr(f.readline()))
print(repr(f.readline()))
print(repr(f.readline()))    # no lines left
f.close()
```

```
'line one\n'
'line two\n'
'line three\n'
''
```

**Which is better for a 1 GB text file: `read()` or `readline()`?** `readline()`. `read()` loads the whole 1 GB into RAM at once. `readline()` keeps only **one line** in memory at a time, so you control how much is read. This is what "process large files efficiently" means.

## 12. f.readlines() and reading line by line with a loop

**`f.readlines()`** (with an **s**) reads **all** the lines and returns a **list**, one line per element.

```python
# setup
f = open("a.txt", "w")
f.write("line one\nline two\nline three\n")
f.close()

f = open("a.txt", "r")
content = f.readlines()
print(content)
f.close()
```

```
['line one\n', 'line two\n', 'line three\n']
```

| Function | Reads | Returns |
| --- | --- | --- |
| `f.read()` | the whole file | one string |
| `f.readline()` | one line | one string (`''` at the end) |
| `f.readlines()` | the whole file | a list of strings, one per line |

`readlines()` still reads the whole file, so it is not the memory-saving option.

### Reading line by line with a loop

To read a file of any size one line at a time, combine `readline()` with a `while` loop ([Day 6](python-day-6-while-loops-functions.md#1-while-loop-in-python)): stop when it returns the empty string.

```python
import os

# setup: create b.txt
f = open("b.txt", "w")
f.write("This is a dummy file [line 1]\nThis is a dummy file [line 2]\nThis is a dummy file [line 3]\n")
f.close()

file2_path = os.path.join(os.getcwd(), "b.txt")

f = open(file2_path, "r")
content = f.readline()
while content != "":
    print(content)
    content = f.readline()
f.close()
```

```
This is a dummy file [line 1]

This is a dummy file [line 2]

This is a dummy file [line 3]

```

**Dry run:** read the first line. Is it empty? No, so print it and read the next. Repeat. When `readline()` returns `''`, the loop stops. Only one line is ever in memory.

### Why the extra blank line between lines?

Two new lines are printed after each line:

1. the **`\n` at the end of the line itself**, read from the file, and
2. the **`\n` that `print` adds** with its default `end="\n"` ([Day 7](python-day-7-function-arguments-args-kwargs-pip-os.md#15-print-uses-keyword-arguments-sep-end-n-and-t)).

```python
s1 = "string 1\n"
s2 = "string 2\n"
print(s1)
print(s2)

s1 = "string 1"
s2 = "string 2"
print(s1)
print(s2)
```

```
string 1

string 2

string 1
string 2
```

`print` is just doing its normal job. To avoid the blank line, use `print(content, end="")`, or remove the `\n` first with `content.strip()` ([Day 5](python-day-5-string-methods-fstrings-for-loops-range.md)).

## 13. Exercise: print the text between square brackets

**Task:** read `b.txt` line by line, but instead of the whole line, print **only what is between the square brackets**. It must work for **any** text inside the brackets, not just `line 1`, `line 2`. Use what you already know (no regex needed, no AI).

Two solutions from class.

**Solution 1: `find()` and slicing.** `find` returns the **index** of a character ([Day 5](python-day-5-string-methods-fstrings-for-loops-range.md)).

```python
# setup
f = open("b.txt", "w")
f.write("This is a dummy file [line 1]\nThis is a dummy file [line 2]\n"
        "I am learning [data science] from Krish Naik Academy\n")
f.close()

f = open("b.txt", "r")
content = f.readline()
while content != "":
    start = content.find("[") + 1      # first index after "["
    end = content.find("]")            # index of "]", excluded by slicing
    print(content[start:end])
    content = f.readline()
f.close()
```

```
line 1
line 2
data science
```

`+ 1` skips the `[` itself. The slice `start:end` stops **before** `end`, so the `]` is left out.

**Solution 2: `split()` twice.**

```python
# setup
f = open("b.txt", "w")
f.write("This is a dummy file [line 1]\nThis is a dummy file [line 2]\n"
        "I am learning [data science] from Krish Naik Academy\n")
f.close()

f = open("b.txt", "r")
content = f.readline()
while content != "":
    after_open = content.split("[")[-1]     # everything after "["
    inside = after_open.split("]")[0]       # everything before "]"
    print(inside)
    content = f.readline()
f.close()
```

```
line 1
line 2
data science
```

**Dry run for `"I am learning [data science] from ...\n"`:**

| Step | Result |
| --- | --- |
| `content.split("[")` | `['I am learning ', 'data science] from Krish Naik Academy\n']` |
| `[-1]` (the last part) | `'data science] from Krish Naik Academy\n'` |
| `.split("]")` | `['data science', ' from Krish Naik Academy\n']` |
| `[0]` (the first part) | `'data science'` |

If the split version is not clear, run each step in its own cell and print it. This one small task uses file reading, a while loop, `if`-style checks, string methods and slicing together: that is how programming works, combining small things into something bigger.

## 14. Writing a file: "w" mode

**`"w"`** = **write** mode. If the file **does not exist, it is created**.

```python
import os

file3_path = os.path.join(os.getcwd(), "c.txt")
print("Before:", os.path.exists(file3_path))

f2 = open(file3_path, "w")             # c.txt is created right here
print("After open:", os.path.exists(file3_path))

f2.write("hello, this is file 2")
f2.close()                             # content is saved to disk

f2 = open(file3_path, "r")
print(f2.read())
f2.close()
```

```
Before: False
After open: True
hello, this is file 2
```

(`os.path.exists()` is only here to show the file appearing; checking files is covered properly later.)

**Why did `c.txt` look empty until `close()`?** In class, right after `f2.write(...)` the file still looked empty in VS Code. The written text sits in memory (RAM) first; **closing** the file saves it to the hard drive. One more reason to always close.

### "w" cannot read

```python
import io

f2 = open("c.txt", "w")
try:
    f2.read()
except io.UnsupportedOperation as e:
    print("UnsupportedOperation:", e)
f2.close()
```

```
UnsupportedOperation: not readable
```

Not every mode allows both reading and writing: `"r"` only reads, `"w"` only writes.

### Every new open with "w" wipes the file

```python
f2 = open("c.txt", "w")
f2.write("hello, this is file 2")
f2.close()

f2 = open("c.txt", "w")          # opening again with "w" empties the file
f2.write("writing mode")
f2.close()

f2 = open("c.txt", "r")
print(f2.read())
f2.close()
```

```
writing mode
```

The previous content was **replaced**, not added to.

### But several writes in one open session add up

```python
f2 = open("c.txt", "w")
f2.write("Hello line 1\n")
f2.write("Hello line 2\n")
f2.close()

f2 = open("c.txt", "r")
print(f2.read())
f2.close()
```

```
Hello line 1
Hello line 2

```

Why? It is the **pointer** again:

- **Opening** with `"w"` wipes the file and puts the pointer at the start.
- Each `write` writes from the pointer, **moving it** one character at a time: `H`, move, `e`, move ... so after `"Hello line 1\n"` the pointer is at the end of what was written.
- The next `write` **in the same session** (same `f2`, not closed) continues from there.
- After `close()` and a new `open(..., "w")`, the pointer is back at the start of a wiped file.

So **write everything you need within one open session**.

## 15. Writing a Python file from Python

Whatever you write is exactly what ends up in the file, so code can write **code**. Writing a `for` loop into `a.py`:

```python
import os

file4_path = os.path.join(os.getcwd(), "a.py")

f3 = open(file4_path, "w")
f3.write("for i in range(0, 10):\n")
f3.write("\tprint(i)\n")              # \t = Tab, the indentation
f3.close()

f3 = open(file4_path, "r")
print(f3.read())
f3.close()
```

```
for i in range(0, 10):
	print(i)

```

Then, in the terminal, inside that folder:

```text
python a.py
```

```
0
1
2
...
9
```

A working Python file, without ever typing it in VS Code. Two details:

- **`\n`** ends the `for` line, so `print` goes on the next line.
- **`\t`** (or typing the Tab key inside the string) gives the indentation. Without it, `print(i)` would start at the beginning of the line and the file would fail with an `IndentationError`.

**File operations are where many beginners get stuck, because they do not practise them.** You cannot learn this by watching; after class, open, read, write and close files yourself.

## 16. The file modes table

There are more than ten modes; these six are the ones you need, and the ones you will see in industry code. You do not need to memorise the table: with practice it becomes second nature.

| Mode | Meaning | Pointer starts at | Wipes the file on open? | Usage | Creates the file if missing? |
| --- | --- | --- | --- | --- | --- |
| `r` | read only | beginning | no | standard reading | no (error) |
| `w` | write only | beginning | **yes** | fresh start: delete old data and write new | yes |
| `a` | append (write only) | **end** | no | add more content at the end | yes |
| `r+` | read + write | beginning | no | **modify** existing content | no (error) |
| `w+` | write + read | beginning | **yes** | fresh start, but you can also read | yes |
| `a+` | append + read | **end** | no | add more content, and read | yes |

Notes from class:

- **"Wipe"** means the old data is **removed** the moment the file is opened, not replaced bit by bit.
- **`a` vs `w`:** append also creates a missing file, and for a new file the start **is** the end, so `a` can do everything `w` does without ever destroying data. `a` is the better default.
- **`r+` writes over what is there.** If the file contains `hello` and you write `abc` from the start, you get `abclo`: each character replaces the one under the pointer, and the rest stays ([section 19](#19-modifying-a-file-r-and-overwriting)).
- **`r+` and writing at the end:** first call `f.read()`. You do not need the content, but reading moves the pointer to the end of file, so the next `write` adds at the end. A function's side effect (moving the pointer) can be as useful as its main job.
- **`w+`** is `w` plus the ability to read (which plain `w` refused in [section 14](#14-writing-a-file-w-mode)). It still wipes the file, so `a+` is usually better.
- **`a+`** is the instructor's choice for most work: it creates the file, never wipes it, adds content, and can read.
- **`a` and `a+` cannot modify existing text.** Every write goes to the end, wherever you moved the pointer. To modify, use `r+` ([section 19](#19-modifying-a-file-r-and-overwriting)).

## 17. a+ mode in practice: tell(), write() and writelines()

With `a+` you can use all the reading functions (`read`, `readline`, `readlines`) and the writing functions (`write`, `writelines`).

### f.tell(): where is the pointer?

**`f.tell()`** returns an **integer** for the **current position of the pointer**.

```python
import os

file5_path = os.path.join(os.getcwd(), "d.txt")
if os.path.exists(file5_path):          # start fresh for this example
    os.remove(file5_path)

f5 = open(file5_path, "a+")             # d.txt does not exist yet: a+ creates it
print(f5.tell())                        # new file: start = end = 0

n = f5.write("hello\n")
print(n)                                # write() returns the number of characters written
print(f5.tell())
f5.close()
```

Output on Mac/Linux:

```
0
6
6
```

- A new file is empty, so the pointer is at 0 (start and end are the same place).
- **`f.write()` returns how many characters it wrote**: `hello` is 5, plus `\n` is 6.

### tell() counts bytes, not Python characters

In class (on Windows), after writing `"hell\n"` and then `"hello\n"`, `len()` of the text was 11 but `tell()` said **13**. `tell()` reports a position **in the file on disk**, counted in **bytes**, not Python string characters. On **Windows**, every `\n` is saved as two characters (`\r\n`, carriage return + new line), so each line adds one extra. On Mac and Linux the two numbers match.

Takeaway: use `tell()` to **remember** a position and pass it back to `seek()`, not to count characters in your text.

### f.writelines(): write a list of strings

**`f.writelines()`** is the opposite of `readlines()`: it takes a **list** of strings and writes them all.

```python
f5 = open("d.txt", "w")
f5.writelines(["line 3", "line 4", "line 5"])
f5.close()

f5 = open("d.txt", "r")
print(repr(f5.read()))
f5.close()
```

```
'line 3line 4line 5'
```

**`writelines()` does not add `\n` for you.** Everything ends up on one line. Put the `\n` in each string yourself:

```python
f5 = open("d.txt", "w")
f5.writelines(["line 3\n", "line 4\n", "line 5\n"])
f5.close()

f5 = open("d.txt", "r")
print(f5.read())
f5.close()
```

```
line 3
line 4
line 5

```

## 18. seek(): move the pointer

`a+` opens with the pointer at the **end**, so reading straight away gives nothing:

```python
# setup
f5 = open("d.txt", "w")
f5.write("hello\nline 2\nline 3\n")
f5.close()

f5 = open("d.txt", "a+")
print(f5.tell())              # end of file
print(repr(f5.read()))        # nothing after the end

f5.seek(0)                    # move the pointer to the beginning of file (BOF)
print(f5.tell())
print(f5.read())
f5.close()
```

Output on Mac/Linux (on Windows the first number is larger, see [section 17](#tell-counts-bytes-not-python-characters)):

```
20
''
0
hello
line 2
line 3

```

**`f.seek(offset)`** **shifts the pointer** to the given location. The location is called the **offset**: think of it as an index. `seek(0)` = go to the **beginning of file**. After that, reading works as usual.

`seek` and `tell` work in every mode. Pass `seek` either `0` or a number you got from `tell()`.

## 19. Modifying a file: r+ and overwriting

Task from class: the file starts with `hello`; make it start with `hey` instead.

First try was with `a+`: `seek(0)`, then `write("hey")`. It did **not** work: the text was added at the **end**. That is the rule from the table: **`a` / `a+` always write at the end**, no matter where the pointer was moved. To **modify**, open with **`r+`**:

```python
# setup
f = open("d.txt", "w")
f.write("hello\nline 2\nline 3\n")
f.close()

f = open("d.txt", "r+")
print(f.tell())          # r+ starts at the beginning
f.write("hey")           # overwrites the first 3 characters
f.write("")              # writing an empty string does nothing
f.close()

f = open("d.txt", "r")
print(f.read())
f.close()
```

```
0
heylo
line 2
line 3

```

`r+` **overwrites** character by character: `h e l` became `h e y`, and `lo` is still there. Writing `""` does not remove anything; an empty string means "write nothing".

So `r+` can **overwrite**, but it cannot **delete** characters on its own. To really replace `hello` with `hey`, two options.

**Option 1 (simple, not optimised):** read everything into Python, change it with string methods like `replace()`, then reopen with `"w"` (which wipes the file) and write the new content back.

```python
# setup
f = open("d.txt", "w")
f.write("hello\nline 2\nline 3\n")
f.close()

f = open("d.txt", "r")
content = f.read()
f.close()

content = content.replace("hello", "hey", 1)

f = open("d.txt", "w")
f.write(content)
f.close()

f = open("d.txt", "r")
print(f.read())
f.close()
```

```
hey
line 2
line 3

```

This is fine for small files, but for a 1 GB file, reading and rewriting everything to change one word is far too much work. Option 2 uses `truncate()`.

## 20. truncate(): replace text in the middle of a file

**`f.truncate()`** **deletes everything after the pointer**. All of it, to the end of the file.

```python
# setup: d_copy.txt
f6 = open("d_copy.txt", "w")
f6.write("hello\nline 2\nline 3\n")
f6.close()

f6 = open("d_copy.txt", "r+")
print(f6.tell())        # 0
f6.truncate()           # deletes everything after position 0
f6.close()

f6 = open("d_copy.txt", "r")
print(repr(f6.read()))
f6.close()
```

```
0
''
```

The whole file is gone. **Truncate is dangerous if you are not careful.** The trick: **save** what comes after the pointer first.

### The recipe: seek, read, slice, seek back, truncate, write

Worked example from the end of class: the file holds `Hello how are you` and we want to **remove `el`**.

```text
H  e  l  l  o     h  o  w ...
0  1  2  3  4  5  6  7  8
```

1. Open with **`r+`**. Pointer at 0.
2. `f.seek(1)`. We keep `H`, so go to index 1, where the change starts.
3. `content = f.read()`. Reads `ello how are you`. The pointer is now at the end.
4. `content = content[2:]`. Drop the 2 characters we do not want (`e`, `l`). Now `lo how are you`.
5. `f.seek(1)`. Back to where the writing should start.
6. `f.truncate()`. Delete everything from there. The file is now just `H`, but we have the rest in `content`.
7. `f.write(content)`. Write the kept part back.

```python
# setup
f = open("e.txt", "w")
f.write("Hello how are you")
f.close()

f = open("e.txt", "r+")
f.seek(1)
content = f.read()
content = content[2:]
f.seek(1)
f.truncate()
f.write(content)
f.close()

f = open("e.txt", "r")
print(f.read())
f.close()
```

```
Hlo how are you
```

In class the same recipe removed the leftover `l` after the `hey` overwrite (`seek(3)`, read, `content[1:]`, `seek(3)`, `truncate()`, `write(content)`). `content[1:]` is just **string slicing** (not `content + 1`): it keeps everything from index 1.

Why not skip the `read()`? Because without it there is nothing saved to write back after truncating, and no string to slice in Python.

This is **better than Option 1** when the change is near the end of a big file (only the part after the change is copied), but it is still copying. For large files you would read in pieces (for example with `readline()`), and real byte-level editing is more advanced. **Modifying files in place is hard.** To change the third or fourth line, you would `read()` everything, use `find()` to get the index of the text, account for every `\n`, then `seek`. Editors like Notepad do all that bookkeeping. In data science and AI work you will mostly **read** files and **append** new lines (logs), not edit in the middle.

The instructor's advice: this class had a lot of moving parts. **Revise it and practise it**, especially the pointer: dry-run every read, write and seek.

---

## 21. Why read and write files? Real project examples

From the questions after class.

### Reading: keep data and settings out of the code

**Prompts for an LLM.** In code you do not type into ChatGPT's or Gemini's UI; you call their functions from Python and pass the prompt as a **string**. Instead of a 100-line string in your `.py` file, keep it in `prompt.txt`, read it, and pass it on. To try a new prompt, a teammate just writes `prompt1.txt`; nobody touches the code, and the old prompts stay as history.

**Settings (configuration).** Say your project needs some numbers loaded at start. Put them in `variables.txt` and read them:

```python
# setup: the settings file a teammate can edit
f = open("variables.txt", "w")
f.write("5,7,0,0")
f.close()

def get_input_from_txt():
    f7 = open("variables.txt", "r")
    content = f7.read()
    f7.close()
    content = content.split(",")
    for i in range(len(content)):
        content[i] = int(content[i])       # text to integer
    return content

data = get_input_from_txt()
print(data)
print(len(data))
```

```
[5, 7, 0, 0]
4
```

In class this went into its own `final.py` and ran with `python final.py`. The `.py` file has **no visibility of the data**; it only knows how to load it. If a teammate adds more values to `variables.txt`, the code does not change at all. This is a **decoupled** solution.

**Real datasets.** Machine learning data is never inside a `.py` file. It comes as `.csv` or Excel files with thousands of rows, downloaded or given by a client. You **load** (read) them; you do not "run" a CSV. Later, libraries do it in one line, for example pandas `pd.read_csv("data.csv")`, and give summaries just as easily. Right now we are learning the bare-metal way, so you understand what those libraries do.

**Analysing text.** If an assignment is a `.txt` file, reading it into Python lets you count characters, count how often `def` appears, find or replace text.

### Writing: logs and generated files

**Logs.** A weather-prediction model runs in production. You want a record of every input it received and every prediction it made. Keeping that in RAM is not an option, so each prediction is written (appended) to a `.txt` log file, like a diary. A month later, when your team lead asks how the model behaved, you can analyse the log. Apps that offer to "send error logs" after a crash are doing the same thing.

**Tools that generate files.** Running `uv init` in an empty folder creates several files (`pyproject.toml`, `main.py`, `README.md` and so on) that nobody typed. A program wrote them, with the same `open` and `write` you learned today.

## 22. Real-world applications

| Concept | Where it is used |
| --- | --- |
| `os.getcwd()` | Finding where a script runs, so it can find its data files next to it. |
| `os.listdir()` | Processing every file in a folder: all CSVs in `data/`, all images in a dataset folder. |
| `os.path.join()` | Building paths that work on every teammate's machine and on Linux servers. |
| `read()` | Loading a prompt, a small config file, a document to analyse or send to an LLM. |
| `readline()` / line-by-line loop | Large log files and datasets that do not fit in memory. |
| `readlines()` | Small files where you want a list of lines to loop over. |
| `"w"` mode | Writing a fresh output or report each run, generating files (config, code). |
| `"a"` / `"a+"` mode | Logs: appending each event, error or model prediction. |
| `"r+"`, `seek()`, `truncate()` | Editing part of a file in place; how text editors work underneath. |
| `tell()` + `seek()` | Remembering a position in a large file and coming back to it. |

## 23. Important interview questions

**1. What do `os.getcwd()` and `os.listdir()` do?**
`os.getcwd()` returns the current working directory (a string). `os.listdir(path)` returns a list of file and folder names in `path`, or in the current directory if no path is given.

**2. Why use `os.path.join()` instead of joining strings with `"/"` or `"\\"`?**
It uses the correct separator for the operating system the code runs on, so the same code works on Windows, Mac and Linux, and you do not type separators by hand. It does not check whether the path exists.

**3. What does `open()` return?**
A file object, not the content. You call methods on it (`read`, `write`...) and it has attributes like `name`, `mode` and `closed`.

**4. What is the difference between `read()`, `readline()` and `readlines()`?**
`read()` returns the whole file as one string. `readline()` returns the next line. `readlines()` returns a list of all lines.

**5. Why does calling `f.read()` a second time return an empty string?**
The first `read()` moved the pointer to the end of the file. The second reads from there, and nothing is left. Use `f.seek(0)` to go back.

**6. How do you read a very large file without running out of memory?**
Read it line by line (`readline()` in a loop, or `for line in f`), so only one line is in memory at a time.

**7. Why close a file?**
To free resources, make sure written data is saved to disk, and release the lock on the file (on Windows an open file cannot be deleted).

**8. What is the difference between `"w"` and `"a"` modes?**
`"w"` wipes the file on open and writes from the start. `"a"` keeps the content and writes at the end. Both create the file if it does not exist.

**9. What is the difference between `"r+"` and `"w+"`?**
Both read and write, starting at the beginning. `"r+"` keeps the content (and needs the file to exist); `"w+"` wipes it (and creates it if missing).

**10. Can you modify the middle of a file with `"a+"`?**
No. In append modes every write goes to the end, wherever the pointer is. Use `"r+"`.

**11. What do `seek()`, `tell()` and `truncate()` do?**
`tell()` returns the current pointer position. `seek(offset)` moves the pointer. `truncate()` deletes everything after the current position.

**12. What does `writelines()` do? Does it add new lines?**
It writes each string from a list to the file. It does **not** add `\n`; include it in each string.

**13. Why does printing lines read from a file show blank lines between them?**
Each line already ends with `\n`, and `print` adds another. Use `print(line, end="")` or `line.strip()`.

**14. What does this print?**

```python
f = open("q.txt", "w")
f.write("abc")
f.close()

f = open("q.txt", "r+")
f.write("X")
f.close()

f = open("q.txt", "a")
f.write("Z")
f.close()

f = open("q.txt", "r")
print(f.read())
f.close()
```

```
XbcZ
```

`r+` overwrote `a` with `X`; `a` added `Z` at the end.

**15. Write a function that counts the words in a text file.**

```python
def count_words(path):
    f = open(path, "r")
    content = f.read()
    f.close()
    return len(content.split())

f = open("words.txt", "w")
f.write("one two three\nfour five")
f.close()

print(count_words("words.txt"))   # 5
```

## 24. Q&A highlights

**Can I write `getcwd()` without `os.`?** No. Python would look for `getcwd` in your own file. (`from os import getcwd` exists, but it was not covered.)

**Are the modes `r`, `w` and so on fixed?** Yes, they are defined by Python. You cannot invent your own.

**Why did the file look empty after `write()`?** The data was still in memory. It is saved to the hard drive when you `close()` the file.

**Will several `write()` calls in one line work?** Yes. What matters is that they happen before `close()`, in the same open session.

**Should the indentation in a written `.py` file be a Tab or spaces?** Either, as long as it is consistent. `\t` in the string gives a Tab.

**If I use `r+` with `readlines()` and then `write()`, does it update the content?** It writes from wherever the pointer is. After reading everything, the pointer is at the end, so the text is added at the end.

**Can't we just give an index to `truncate()`, the way we give text to `write()`?** In class the answer was to use `seek()` to place the pointer first, then call `truncate()`. (Python also accepts `f.truncate(size)`, which cuts the file to `size` bytes, but it was not used.)

**How did `content[1:]` work in the truncate example?** It is string slicing: keep everything from index 1 to the end. Dry-run it on paper.

**What if the word to change is on the third or fourth line?** Read everything, `find()` the index of the word, count the `\n`s and spaces, then `seek` there. Possible, but complicated; in practice you will mostly read and append.

**Why did the path variable work even though the file had not been created?** `os.path.join()` only builds a string. It is `open(..., "w")` that creates the file.

**Do we use all this file code for data science?** Not like this. Libraries like pandas load whole CSV files in one line. Right now we learn the manual way so the logic behind those libraries makes sense.

**Is DSA needed for data science jobs?** Only for certain companies. Prepare it if you target those.

**Where do we submit assignments?** Nowhere. They are for your own practice.

---

## 25. Key takeaways

1. `import os` links the built-in OS library. `os.getcwd()` tells you **where you are**; `os.listdir()` tells you **what is there** (current folder by default, or any path you pass).
2. Windows uses `\` (written `\\` in strings), Mac and Linux use `/`. Forward slash works everywhere, so it is the stable choice when you type a path.
3. **`os.path.join()`** builds paths with the right slash for the current OS. It is fancy string concatenation: it takes any number of parts and does not check that the file exists.
4. **File handling** lets code read, create and edit files. Without reading files there is no dataset, no config and no prompt file.
5. `open(path, mode)` returns a **file object**, not the content. It has `name`, `mode`, `closed`, and methods to read and write.
6. Every open file has a **pointer**. Reads and writes start where it is and move it forward. That is why a second `read()` returns `''`.
7. `read()` = whole file as one string; `readline()` = one line at a time (best for large files); `readlines()` = list of lines.
8. **Always `close()`** a file: it frees memory, saves what you wrote, and releases the file.
9. Lines read from a file keep their `\n`, so `print` shows a blank line between them; use `end=""` or `strip()`.
10. `"w"` creates the file, but **wipes it on every open**; writes in the same session continue from the pointer.
11. Six modes: `r`, `w`, `a`, `r+`, `w+`, `a+`. Only `r` and `r+` do not create a missing file; only `w` and `w+` wipe; `a` and `a+` start at the end and always write at the end.
12. `a+` is a good everyday choice (create, append, read with `seek(0)`). Use **`r+`** to modify existing content.
13. `write()` returns the number of characters written. `writelines()` writes a list but **does not add `\n`**.
14. `tell()` = where the pointer is (a byte position; on Windows each `\n` counts as 2). `seek(n)` = move the pointer. `truncate()` = delete everything after the pointer.
15. To replace text in place: `seek` to the spot, `read` the rest, slice it, `seek` back, `truncate`, `write`.

**Before the next class:** revise this class; it is a lot of new material. Practise every mode yourself: create files, write, append, read, `seek`, `tell` and `truncate`, and dry-run the pointer at each step. Re-do the square-bracket exercise with both solutions. **Assignment** (shared as a PDF with solutions in the class zip, for this week and next): 10 questions on functions, `*args`/`**kwargs`, dictionaries, loops, tuples, `if`/`elif`/`else`, sets and default values, with inputs and outputs described. Skip the **ATM PIN validator** (needs `break`) and the question that needs **`enumerate`** until they are taught. Try not to look at the solutions; if you do, dry-run them. Next class: **`continue` and `break`** and **variable scope**.
