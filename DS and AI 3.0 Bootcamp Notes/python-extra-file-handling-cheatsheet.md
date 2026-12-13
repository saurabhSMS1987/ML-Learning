# Python File Handling Cheatsheet

> An extra exercise for the DS and AI Bootcamp: reading and writing files in plain words, with a short code snippet and its output for each. Builds on Day 8 (the OS library and file operations). For folders and paths with `os`, see the OS and Libraries cheatsheet.

Every snippet below creates the files it needs, so you can paste it into an empty folder and run it.

## 1. What is file handling?

Variables live in RAM and vanish when the program stops. A **file** lives on disk and stays.
File handling is how Python **saves** data (logs, reports, results) and **loads** data (settings, CSVs, datasets).

Think of a file like a notebook:

| Step | Notebook | Python |
| --- | --- | --- |
| 1 | Open the notebook | `f = open("notes.txt", "w")` |
| 2 | Read or write | `f.write(...)` / `f.read()` |
| 3 | Close it | `f.close()` |

## 2. `open()` and `close()`

`open(name, mode)` gives you a **file object** (a handle to the file). `close()` saves everything and lets go of the file.

```python
f = open("shopping.txt", "w")     # open for writing (creates the file)
f.write("milk\nbread\neggs\n")
f.close()                          # always close

f = open("shopping.txt", "r")     # open for reading
print(f.read())
f.close()
print("Closed?", f.closed)
```

```
milk
bread
eggs

Closed? True
```

Why close? Until you close, written text may sit in a memory buffer and not reach the disk yet. Open files also use up system resources, and on Windows another program can't delete a file you still have open.

## 3. `with`: closes the file for you

`with` opens the file and **closes it automatically** when the indented block ends, even if an error happens inside. This is the way to write file code.

```python
with open("diary.txt", "w") as f:
    f.write("Dear diary, I learned file handling today.\n")
    print("Inside with, closed?", f.closed)

print("After with, closed?", f.closed)

with open("diary.txt") as f:          # mode "r" is the default
    print(f.read())
```

```
Inside with, closed? False
After with, closed? True
Dear diary, I learned file handling today.

```

Open two files at once (for example, copy one into another):

```python
with open("diary.txt", "w") as f:
    f.write("Page 1\n")

with open("diary.txt") as src, open("backup.txt", "w") as dst:
    dst.write(src.read())

with open("backup.txt") as f:
    print(f.read())
```

```
Page 1

```

## 4. File modes

The mode is the second argument to `open()`. It tells Python **what you plan to do**.

| Mode | Plain meaning | File missing? | Wipes old data? | Pointer starts at |
| --- | --- | --- | --- | --- |
| `r` | read only (default) | error | no | start |
| `w` | write only, fresh start | creates it | **yes** | start |
| `a` | append: add to the end | creates it | no | end |
| `x` | create new only | creates it | file must **not** exist | start |
| `r+` | read and write (edit in place) | error | no | start |
| `w+` | write and read, fresh start | creates it | **yes** | start |
| `a+` | append and read | creates it | no | end |
| `b` | add-on: **binary** (bytes, for images, PDFs) | | | |
| `t` | add-on: **text** (default) | | | |

`b` and `t` are combined with the others: `"rb"`, `"wb"`, `"ab"`, `"rt"` (same as `"r"`).

### `r`: read

```python
with open("menu.txt", "w") as f:
    f.write("Idli\nDosa\n")

with open("menu.txt", "r") as f:
    print(f.read())

try:
    open("no_such_file.txt", "r")
except FileNotFoundError as e:
    print("Error:", e)
```

```
Idli
Dosa

Error: [Errno 2] No such file or directory: 'no_such_file.txt'
```

### `w`: write (wipes old content)

```python
with open("score.txt", "w") as f:
    f.write("Score: 10")

with open("score.txt", "w") as f:     # opening with "w" again erases it
    f.write("Score: 99")

with open("score.txt") as f:
    print(f.read())
```

```
Score: 99
```

### `a`: append (adds to the end)

Perfect for logs: old lines are kept, new lines go at the bottom.

```python
with open("log.txt", "w") as f:
    f.write("09:00 app started\n")

with open("log.txt", "a") as f:
    f.write("09:05 user logged in\n")

with open("log.txt", "a") as f:
    f.write("09:10 user logged out\n")

with open("log.txt") as f:
    print(f.read())
```

```
09:00 app started
09:05 user logged in
09:10 user logged out

```

### `x`: create, but never overwrite

Use it when overwriting would be a disaster, such as an invoice or a report that must not be replaced.

```python
with open("invoice_001.txt", "x") as f:
    f.write("Amount: 500")
print("Created invoice_001.txt")

try:
    with open("invoice_001.txt", "x") as f:
        f.write("Amount: 0")
except FileExistsError:
    print("Invoice already exists, not overwriting")
```

```
Created invoice_001.txt
Invoice already exists, not overwriting
```

### `r+`: read and edit in place

`r+` writes **over** the characters under the pointer. It doesn't insert, and it doesn't wipe the rest.

```python
with open("status.txt", "w") as f:
    f.write("hello world")

with open("status.txt", "r+") as f:
    print("Before:", f.read())
    f.seek(0)                  # go back to the start
    f.write("HELLO")           # overwrites the first 5 characters

with open("status.txt") as f:
    print("After: ", f.read())
```

```
Before: hello world
After:  HELLO world
```

### `w+`: wipe, write, then read back

```python
with open("temp.txt", "w") as f:
    f.write("old stuff")

with open("temp.txt", "w+") as f:     # "old stuff" is gone right here
    f.write("new stuff")
    f.seek(0)                          # pointer is at the end after writing
    print(f.read())
```

```
new stuff
```

### `a+`: append and read

The pointer starts at the **end**, so seek to 0 before reading. Writes always go to the end, wherever the pointer is.

```python
with open("guestbook.txt", "w") as f:
    f.write("Asha\n")

with open("guestbook.txt", "a+") as f:
    print("Read at the end:", repr(f.read()))
    f.write("Ravi\n")
    f.seek(0)
    print(f.read())
```

```
Read at the end: ''
Asha
Ravi

```

### `t` and `b`: text vs binary

Text mode (the default) gives you `str`. Binary mode gives you raw `bytes`.

```python
with open("hi.txt", "w") as f:
    f.write("Hi")

with open("hi.txt", "rt") as f:
    print(repr(f.read()))
with open("hi.txt", "rb") as f:
    print(repr(f.read()))
```

```
'Hi'
b'Hi'
```

## 5. Reading a file

| Method | Gives you | Use when |
| --- | --- | --- |
| `f.read()` | the whole file as one string | small files |
| `f.read(n)` | the next `n` characters | reading in chunks |
| `f.readline()` | the next line (with its `\n`) | one line at a time |
| `f.readlines()` | a list of all lines | you need a list |
| `for line in f:` | one line per loop | **big files** (best choice) |

All the snippets in this section use the same `marks.txt`, created first:

```python
with open("marks.txt", "w") as f:
    f.write("Asha,91\nRavi,78\nMeera,85\n")

with open("marks.txt") as f:
    print(repr(f.read()))
```

```
'Asha,91\nRavi,78\nMeera,85\n'
```

### `read(n)`: a few characters at a time

```python
with open("marks.txt", "w") as f:
    f.write("Asha,91\nRavi,78\nMeera,85\n")

with open("marks.txt") as f:
    print(f.read(4))
    print(f.read(3))
```

```
Asha
,91
```

### `readline()`: one line per call

```python
with open("marks.txt", "w") as f:
    f.write("Asha,91\nRavi,78\nMeera,85\n")

with open("marks.txt") as f:
    print(repr(f.readline()))
    print(repr(f.readline()))
    print(repr(f.readline()))
    print(repr(f.readline()))     # empty string = end of file
```

```
'Asha,91\n'
'Ravi,78\n'
'Meera,85\n'
''
```

### `readlines()`: a list of lines

```python
with open("marks.txt", "w") as f:
    f.write("Asha,91\nRavi,78\nMeera,85\n")

with open("marks.txt") as f:
    print(f.readlines())
```

```
['Asha,91\n', 'Ravi,78\n', 'Meera,85\n']
```

Want the lines without `\n`? Use `f.read().splitlines()`.

### Looping over lines (the best way)

Python reads one line at a time, so even a 10 GB log file won't fill your RAM. Use `.strip()` to remove the `\n`, otherwise `print` adds a blank line after each one.

```python
with open("marks.txt", "w") as f:
    f.write("Asha,91\nRavi,78\nMeera,85\n")

total = 0
with open("marks.txt") as f:
    for line in f:
        name, mark = line.strip().split(",")
        total += int(mark)
        print(f"{name:<6} {mark}")
print("Class total:", total)
```

```
Asha   91
Ravi   78
Meera  85
Class total: 254
```

Add line numbers with `enumerate`:

```python
with open("marks.txt", "w") as f:
    f.write("Asha,91\nRavi,78\nMeera,85\n")

with open("marks.txt") as f:
    for num, line in enumerate(f, start=1):
        print(num, line.strip())
```

```
1 Asha,91
2 Ravi,78
3 Meera,85
```

### Reading twice gives nothing

After `read()`, the pointer sits at the end. Reading again returns `""` until you `seek(0)`.

```python
with open("marks.txt", "w") as f:
    f.write("Asha,91\n")

with open("marks.txt") as f:
    print(repr(f.read()))
    print(repr(f.read()))
    f.seek(0)
    print(repr(f.read()))
```

```
'Asha,91\n'
''
'Asha,91\n'
```

## 6. Writing a file

| Method | Takes | Adds newlines? |
| --- | --- | --- |
| `f.write(text)` | one string | **no**, add `\n` yourself |
| `f.writelines(list)` | a list of strings | **no**, add `\n` yourself |
| `print(..., file=f)` | anything | yes |

`write()` only accepts strings and returns how many characters it wrote.

```python
with open("todo.txt", "w") as f:
    n = f.write("Buy milk\n")
    print("Characters written:", n)
    f.writelines(["Pay rent\n", "Call mom\n"])
    print("Water plants", file=f)       # print adds the \n for you
    f.write(str(42) + "\n")             # numbers must become strings

with open("todo.txt") as f:
    print(f.read())
```

```
Characters written: 9
Buy milk
Pay rent
Call mom
Water plants
42

```

Writing a list with one item per line:

```python
cities = ["Pune", "Mumbai", "Delhi"]
with open("cities.txt", "w") as f:
    f.write("\n".join(cities) + "\n")

with open("cities.txt") as f:
    print(f.read().splitlines())
```

```
['Pune', 'Mumbai', 'Delhi']
```

## 7. Encoding: `encoding="utf-8"`

A file stores **bytes**. The encoding is the rule that turns characters into bytes. Different computers have different defaults (Windows often isn't UTF-8), so **always pass `encoding="utf-8"`** for text with anything beyond plain English.

```python
text = "Café ₹500 नमस्ते"
with open("unicode.txt", "w", encoding="utf-8") as f:
    f.write(text)

with open("unicode.txt", encoding="utf-8") as f:
    print(f.read())

print("Characters:", len(text))
print("Bytes:     ", len(text.encode("utf-8")))
```

```
Café ₹500 नमस्ते
Characters: 16
Bytes:      31
```

Reading with the wrong encoding gives garbage or an error:

```python
with open("unicode.txt", "w", encoding="utf-8") as f:
    f.write("Café")

with open("unicode.txt", encoding="latin-1") as f:
    print(f.read())                      # wrong decoding: garbage

with open("unicode.txt", "rb") as f:
    data = f.read()
try:
    data.decode("ascii")
except UnicodeDecodeError as e:
    print("UnicodeDecodeError:", e.reason)

with open("unicode.txt", encoding="ascii", errors="replace") as f:
    print(f.read())                      # replace bad bytes with ?
```

```
CafÃ©
UnicodeDecodeError: ordinal not in range(128)
Caf��
```

## 8. `seek()` and `tell()`: the pointer

Every open file has an invisible **pointer** (a cursor). Reading and writing start at the pointer and move it forward.

- `f.tell()` says where the pointer is (counted in bytes from the start).
- `f.seek(n)` jumps to position `n`. `f.seek(0)` = back to the start.

```python
with open("alphabet.txt", "w") as f:
    f.write("ABCDEFGHIJ")

with open("alphabet.txt") as f:
    print(f.tell())          # 0: at the start
    print(f.read(3))         # ABC
    print(f.tell())          # 3
    f.seek(7)
    print(f.read())          # HIJ
    print(f.tell())          # 10: end of file
```

```
0
ABC
3
HIJ
10
```

`tell()` counts **bytes**, so a non-English character can move it by more than 1:

```python
with open("price.txt", "w", encoding="utf-8") as f:
    f.write("₹5")

with open("price.txt", encoding="utf-8") as f:
    f.read(1)
    print(f.tell())          # ₹ takes 3 bytes in UTF-8
```

```
3
```

In text mode, only `seek(0)` or a number you got from `tell()` is safe. In binary mode you can also seek from the end with `seek(offset, 2)`:

```python
with open("alphabet.txt", "wb") as f:
    f.write(b"ABCDEFGHIJ")

with open("alphabet.txt", "rb") as f:
    f.seek(-3, 2)            # 3 bytes before the end
    print(f.read())
```

```
b'HIJ'
```

Real-world use: replace a word in the middle of a file with `seek` + `truncate`.

```python
with open("greeting.txt", "w") as f:
    f.write("Hello Ravi, welcome!")

with open("greeting.txt", "r+") as f:
    text = f.read()
    pos = text.index("Ravi")
    rest = text[pos + len("Ravi"):]
    f.seek(pos)
    f.truncate()             # cut everything after the pointer
    f.write("Meera" + rest)

with open("greeting.txt") as f:
    print(f.read())
```

```
Hello Meera, welcome!
```

The simpler way for small files is read everything, change the string, write it all back:

```python
with open("greeting.txt", "w") as f:
    f.write("Hello Ravi, welcome!")

with open("greeting.txt") as f:
    text = f.read()
with open("greeting.txt", "w") as f:
    f.write(text.replace("Ravi", "Meera"))

with open("greeting.txt") as f:
    print(f.read())
```

```
Hello Meera, welcome!
```

## 9. Binary files: images, PDFs, anything not text

Use `"rb"` / `"wb"`. You work with `bytes`, and there's no encoding.

```python
# make a tiny fake "image": 3 bytes of data
with open("photo.jpg", "wb") as f:
    f.write(bytes([255, 216, 255]))

with open("photo.jpg", "rb") as f:
    data = f.read()
print(data)
print(list(data))
print(type(data).__name__)
```

```
b'\xff\xd8\xff'
[255, 216, 255]
bytes
```

Copy a big file in chunks so it never has to fit in RAM all at once:

```python
with open("video.mp4", "wb") as f:
    f.write(b"x" * 10_000)              # pretend 10 KB video

with open("video.mp4", "rb") as src, open("video_copy.mp4", "wb") as dst:
    while True:
        chunk = src.read(4096)          # 4 KB at a time
        if not chunk:                   # b"" means end of file
            break
        dst.write(chunk)

import os
print(os.path.getsize("video_copy.mp4"), "bytes copied")
```

```
10000 bytes copied
```

(For real copies, `shutil.copy("a", "b")` does this for you.)

## 10. CSV files

CSV = "comma-separated values", the plain-text spreadsheet. The `csv` module handles commas inside quotes for you. Always open with `newline=""` so you don't get blank rows on Windows.

### Write and read rows as lists

```python
import csv

rows = [["name", "city", "salary"],
        ["Asha", "Pune", 50000],
        ["Ravi", "Delhi, NCR", 62000]]   # comma inside a value

with open("employees.csv", "w", newline="", encoding="utf-8") as f:
    csv.writer(f).writerows(rows)

with open("employees.csv", encoding="utf-8") as f:
    print(f.read())

with open("employees.csv", newline="", encoding="utf-8") as f:
    for row in csv.reader(f):
        print(row)
```

```
name,city,salary
Asha,Pune,50000
Ravi,"Delhi, NCR",62000

['name', 'city', 'salary']
['Asha', 'Pune', '50000']
['Ravi', 'Delhi, NCR', '62000']
```

Notice everything comes back as a **string**: `'50000'`, not `50000`.

### Rows as dictionaries: `DictWriter` and `DictReader`

```python
import csv

employees = [{"name": "Asha", "salary": 50000},
             {"name": "Ravi", "salary": 62000}]

with open("pay.csv", "w", newline="", encoding="utf-8") as f:
    writer = csv.DictWriter(f, fieldnames=["name", "salary"])
    writer.writeheader()
    writer.writerows(employees)

total = 0
with open("pay.csv", newline="", encoding="utf-8") as f:
    for row in csv.DictReader(f):
        print(row)
        total += int(row["salary"])
print("Payroll:", total)
```

```
{'name': 'Asha', 'salary': '50000'}
{'name': 'Ravi', 'salary': '62000'}
Payroll: 112000
```

In data science you'll usually use `pandas.read_csv("file.csv")` instead, but the `csv` module needs no install.

## 11. JSON files

JSON is how web APIs and config files store data. It maps almost one-to-one to Python dicts and lists.

| Function | Does |
| --- | --- |
| `json.dump(obj, f)` | Python object to a **file** |
| `json.load(f)` | **file** to Python object |
| `json.dumps(obj)` | Python object to a **string** (the `s` = string) |
| `json.loads(text)` | **string** to Python object |

```python
import json

settings = {"theme": "dark", "font_size": 14, "plugins": ["git", "python"], "autosave": True}

with open("settings.json", "w", encoding="utf-8") as f:
    json.dump(settings, f, indent=2)

with open("settings.json", encoding="utf-8") as f:
    print(f.read())

with open("settings.json", encoding="utf-8") as f:
    loaded = json.load(f)
print(loaded["plugins"][0], loaded["font_size"] + 2)
```

```
{
  "theme": "dark",
  "font_size": 14,
  "plugins": [
    "git",
    "python"
  ],
  "autosave": true
}
git 16
```

Note `True` became `true`: JSON has its own spelling (`true`, `false`, `null`). Use `ensure_ascii=False` to keep non-English text readable:

```python
import json
print(json.dumps({"city": "पुणे"}))
print(json.dumps({"city": "पुणे"}, ensure_ascii=False))
```

```
{"city": "\u092a\u0941\u0923\u0947"}
{"city": "पुणे"}
```

Bad JSON raises `json.JSONDecodeError` (a child of `ValueError`):

```python
import json
try:
    json.loads("{'name': 'Asha'}")      # JSON needs double quotes
except json.JSONDecodeError as e:
    print("Bad JSON:", e.msg)
```

```
Bad JSON: Expecting property name enclosed in double quotes
```

## 12. `pathlib`: the modern, shorter way

`pathlib.Path` treats a path as an object. It has one-line read and write helpers and builds paths with `/`.

```python
from pathlib import Path

folder = Path("reports")
folder.mkdir(exist_ok=True)

report = folder / "march.txt"            # joins paths, works on every OS
report.write_text("Sales: 1200\n", encoding="utf-8")

print(report.read_text(encoding="utf-8").strip())
print(report.exists(), report.is_file())
print(report.name, report.stem, report.suffix)
print(report.parent)
print([p.name for p in folder.glob("*.txt")])
```

```
Sales: 1200
True True
march.txt march .txt
reports
['march.txt']
```

`Path` objects work with `open()` too: `with open(report) as f: ...`. Use `read_bytes()` / `write_bytes()` for binary files.

## 13. File errors and `try` / `except`

| Error | When |
| --- | --- |
| `FileNotFoundError` | Reading a file that isn't there. |
| `FileExistsError` | Mode `"x"` on a file that already exists. |
| `PermissionError` | Not allowed (read-only file, locked by Excel, system folder). |
| `IsADirectoryError` | You passed a folder where a file was expected. |
| `UnicodeDecodeError` | Wrong encoding. |
| `io.UnsupportedOperation` | Reading a `"w"` file, or writing an `"r"` file. |
| `ValueError` | Using a file after it was closed. |
| `OSError` | The parent of most file errors: catches them all. |

```python
import os

os.mkdir("data")

def read_file(name):
    try:
        with open(name, encoding="utf-8") as f:
            return f.read()
    except FileNotFoundError:
        return f"'{name}' not found"
    except IsADirectoryError:
        return f"'{name}' is a folder, not a file"
    except PermissionError:
        return f"No permission to read '{name}'"

print(read_file("missing.txt"))
print(read_file("data"))
```

```
'missing.txt' not found
'data' is a folder, not a file
```

Using a file the wrong way:

```python
with open("notes.txt", "w") as f:
    f.write("hi")
    try:
        f.read()
    except Exception as e:
        print(type(e).__name__, "-", e)

try:
    f.write("again")                  # f is closed now
except ValueError as e:
    print("ValueError -", e)
```

```
UnsupportedOperation - not readable
ValueError - I/O operation on closed file.
```

Real-world pattern: load settings, fall back to defaults if the file is missing or broken.

```python
import json

DEFAULTS = {"theme": "light", "font_size": 12}

def load_settings(path):
    try:
        with open(path, encoding="utf-8") as f:
            return json.load(f)
    except FileNotFoundError:
        print("No settings file, using defaults")
        return DEFAULTS
    except json.JSONDecodeError:
        print("Settings file is broken, using defaults")
        return DEFAULTS

print(load_settings("settings.json"))

with open("settings.json", "w") as f:
    f.write("{oops")
print(load_settings("settings.json"))
```

```
No settings file, using defaults
{'theme': 'light', 'font_size': 12}
Settings file is broken, using defaults
{'theme': 'light', 'font_size': 12}
```

Check first with `os.path.exists()` ("look before you leap"), or just try and catch the error (Python's usual style). Catching is safer, since the file can vanish between the check and the open.

## 14. Common mistakes

### Mistake 1: opening with `"w"` when you meant `"a"`

`"w"` erases the file the moment it opens. A log written with `"w"` only ever holds the last line. Use `"a"` to add.

### Mistake 2: forgetting to close (no `with`)

```python
f = open("unsaved.txt", "w")
f.write("important data")
with open("unsaved.txt") as g:
    print(repr(g.read()))      # not on disk yet: still in the buffer
f.close()
with open("unsaved.txt") as g:
    print(repr(g.read()))      # now it is
```

```
''
'important data'
```

### Mistake 3: writing a number

```python
with open("count.txt", "w") as f:
    try:
        f.write(100)
    except TypeError as e:
        print("TypeError:", e)
    f.write(str(100))          # fix: convert to a string
```

```
TypeError: write() argument must be str, not int
```

### Mistake 4: forgetting the `\n`

```python
with open("names.txt", "w") as f:
    f.write("Asha")
    f.write("Ravi")
with open("names.txt") as f:
    print(f.read())
```

```
AshaRavi
```

### Mistake 5: extra blank lines when printing lines

Each line already ends with `\n`, and `print` adds another. Use `line.strip()` or `print(line, end="")`.

### Mistake 6: backslashes in Windows paths

`"C:\new\test.txt"` contains `\n` (newline) and `\t` (tab)! Use a raw string `r"C:\new\test.txt"`, forward slashes `"C:/new/test.txt"`, or `pathlib`.

```python
print(len("C:\new"), len(r"C:\new"))
```

```
5 6
```

### Mistake 7: relative path, wrong folder

`open("data.csv")` looks in the **current working directory** (`os.getcwd()`), not the folder your script is in. If a file "isn't found" but you can see it, print `os.getcwd()`.

### Mistake 8: reading a huge file with `read()`

`read()` loads the whole file into RAM. For big files loop line by line, or read in chunks.

### Mistake 9: no encoding

Code that works on your Mac can crash on a Windows laptop with `UnicodeDecodeError`. Always pass `encoding="utf-8"` for text.

## 15. Quick reference

| Task | Code |
| --- | --- |
| Read whole file | `with open(p, encoding="utf-8") as f: text = f.read()` |
| Read lines without `\n` | `f.read().splitlines()` |
| Loop over lines | `for line in f: line.strip()` |
| Read one line | `f.readline()` |
| Read `n` characters | `f.read(n)` |
| Overwrite file | `open(p, "w")` + `f.write(s)` |
| Add to end | `open(p, "a")` + `f.write(s)` |
| Create only if new | `open(p, "x")` |
| Edit in place | `open(p, "r+")` + `seek` + `write` |
| Write a list | `f.writelines(lst)` or `f.write("\n".join(lst))` |
| Where's the pointer? | `f.tell()` |
| Back to the start | `f.seek(0)` |
| Cut the rest off | `f.truncate()` |
| Is it closed? | `f.closed` |
| Binary read/write | `"rb"` / `"wb"`, work with `bytes` |
| CSV read | `csv.reader(f)` / `csv.DictReader(f)` |
| CSV write | `csv.writer(f).writerows(rows)`, open with `newline=""` |
| JSON file | `json.load(f)` / `json.dump(obj, f, indent=2)` |
| JSON string | `json.loads(s)` / `json.dumps(obj)` |
| pathlib one-liners | `Path(p).read_text()` / `Path(p).write_text(s)` |
| Does it exist? | `os.path.exists(p)` / `Path(p).exists()` |
| Missing file | `except FileNotFoundError:` |

## 16. Interview one-liners

- **Why use `with`?** It closes the file automatically, even if an error happens. That's a "context manager".
- **`w` vs `a`?** `w` erases then writes; `a` keeps the old content and adds to the end. Both create a missing file.
- **`w` vs `x`?** `w` overwrites an existing file; `x` refuses with `FileExistsError`.
- **`r+` vs `w+`?** `r+` keeps the content and needs the file to exist; `w+` wipes it and creates it if missing.
- **`read()` vs `readline()` vs `readlines()`?** Whole file as a string; one line; a list of all lines.
- **Best way to read a huge file?** `for line in f:`, which reads one line at a time.
- **What do `seek()` and `tell()` do?** `tell()` reports the pointer position in bytes; `seek(n)` moves it.
- **Why does a second `read()` return `""`?** The pointer is at the end; `seek(0)` to read again.
- **Text vs binary mode?** Text gives `str` and uses an encoding; binary (`"b"`) gives raw `bytes`, for images, PDFs and so on.
- **Does `write()` add a newline?** No, and neither does `writelines()`. Add `\n` yourself.
- **Why `newline=""` with `csv`?** So the `csv` module controls line endings and you don't get blank rows on Windows.
- **`json.load` vs `json.loads`?** `load` reads from a file; `loads` reads from a string.
- **Why pass `encoding="utf-8"`?** The default differs between computers, so the same code can break on another machine.
- **Which error for a missing file?** `FileNotFoundError`, a child of `OSError`.
