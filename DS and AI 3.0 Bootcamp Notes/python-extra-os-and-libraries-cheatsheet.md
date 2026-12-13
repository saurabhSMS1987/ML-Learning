# Python OS and Libraries Cheatsheet

> An extra exercise for the DS and AI Bootcamp: modules, packages, libraries, `pip` and the `os` library in plain words, with a short code snippet and its output for each. Builds on Day 7 (`pip` and the OS library) and Day 8 (the OS library and file operations).

## 1. Module, package, library: what's the difference?

Think of a kitchen.

| Word | Plain meaning | Kitchen version | Example |
| --- | --- | --- | --- |
| **Module** | One `.py` file full of ready-made code. | One recipe card. | `math`, `random`, or your own `helpers.py` |
| **Package** | A folder of modules (with an `__init__.py`). | A recipe binder. | `os` has `os.path` inside it; `pandas` has many sub-folders |
| **Library** | A loose word for "code someone else wrote that you can reuse". Can be one module or many packages. | The whole cookbook shelf. | NumPy, pandas, scikit-learn |

Why use them? You don't write your own square root, CSV reader or chart drawer. Someone already did it, tested it and shared it. You just **import** it.

Your own file is a module too. If `helpers.py` holds this:

```python
# helpers.py
def add_gst(price):
    return round(price * 1.18, 2)
```

then any file in the same folder can use it:

```python
import helpers
print(helpers.add_gst(100))
```

```
118.0
```

## 2. Four ways to import

```python
import math                   # 1. whole module, use as math.sqrt
print(math.sqrt(81))

from math import sqrt, pi     # 2. only the parts you need, no prefix
print(sqrt(81), round(pi, 2))

import datetime as dt         # 3. a short nickname (alias)
print(dt.date(2026, 1, 26))

from math import floor as fl  # 4. nickname for one item
print(fl(9.99))
```

```
9.0
9.0 3.14
2026-01-26
9
```

| Style | When to use |
| --- | --- |
| `import math` | Default choice. `math.sqrt` tells the reader where `sqrt` came from. |
| `from math import sqrt` | You use one or two names many times. |
| `import pandas as pd` | Long names, or a nickname everyone uses (`np`, `pd`, `plt`). |
| `from math import *` | Avoid. See below. |

### Why avoid `from x import *`

`*` dumps **every** name from the module into your file. Some of them quietly replace Python's own built-ins.

```python
print(pow(2, 3))      # built-in pow gives a whole number

from math import *    # math has its own pow
print(pow(2, 3))      # now it's math.pow, which gives a float
```

```
8
8.0
```

`from os import *` is worse: it replaces the built-in `open()` with `os.open()`, which works completely differently, so your file-reading code breaks. And when something goes wrong, you can't tell which module a name came from.

### Python only imports once

Importing the same module twice is harmless. Python remembers it and skips the second load.

```python
import math
import math
import sys
print("math" in sys.modules)
```

```
True
```

## 3. Standard library vs third-party libraries

| | Standard library | Third-party library |
| --- | --- | --- |
| Plain meaning | Comes **free inside Python**. "Batteries included." | Made by others; you **download** it. |
| Install needed? | No, just `import`. | Yes, `pip install name` first. |
| Examples | `os`, `sys`, `math`, `random`, `datetime`, `json`, `shutil`, `csv` | `numpy`, `pandas`, `matplotlib`, `scikit-learn`, `requests` |
| Where it comes from | Shipped with Python. | PyPI (pypi.org), the Python "app store". |

Importing something that isn't installed gives a `ModuleNotFoundError`:

```python
try:
    import fancy_charts_xyz
except ModuleNotFoundError as e:
    print("Error:", e)
```

```
Error: No module named 'fancy_charts_xyz'
```

Fix: `pip install` it (if it really exists), or check the spelling.

## 4. `pip`: the app store for Python

`pip` downloads libraries from PyPI and installs them. You type these in a **terminal**, not inside Python. In Jupyter, put `!` or `%` in front: `%pip install pandas`.

| Command | Plain meaning |
| --- | --- |
| `pip install pandas` | Download and install the latest version. |
| `pip install pandas==2.2.3` | Install this exact version. |
| `pip install --upgrade pandas` | Update to the newest version. |
| `pip uninstall pandas` | Remove it (`-y` skips the "are you sure?"). |
| `pip list` | Show everything installed, with versions. |
| `pip show pandas` | Details about one library. |
| `pip freeze` | Same list, in `name==version` format, ready to save. |
| `pip freeze > requirements.txt` | Save that list to a file. |
| `pip install -r requirements.txt` | Install everything listed in the file. |

Example session (trimmed):

```bash
$ pip install requests
Collecting requests
...
Successfully installed certifi-2026.11.20 charset_normalizer-3.5.3 idna-3.22 requests-2.34.2 urllib3-2.8.0

$ pip show requests
Name: requests
Version: 2.34.2
Summary: Python HTTP for Humans.
...

$ pip uninstall -y requests
Found existing installation: requests 2.34.2
Uninstalling requests-2.34.2:
  Successfully uninstalled requests-2.34.2
```

Version numbers you see will be newer or older; that's normal.

### `requirements.txt`: the shopping list

A plain text file listing what your project needs. Send it with your code, and a teammate runs one command to get the same setup.

```
numpy==2.5.3
pandas==3.0.5
matplotlib==3.11.2
```

```bash
$ pip freeze > requirements.txt      # you: save your list
$ pip install -r requirements.txt    # teammate: install it all
```

Check a library's version from inside Python:

```python
import numpy, pandas
print(numpy.__version__)
print(pandas.__version__)
```

```
2.5.3
3.0.5
```

## 5. Virtual environments (briefly)

**Problem:** Project A needs pandas 1.5, Project B needs pandas 2.3. One computer can only have one "global" version.

**Fix:** a **virtual environment** (venv) is a private, separate box of libraries for each project. Like giving each project its own toolbox instead of sharing one messy drawer.

```bash
$ python -m venv .venv                 # create the box (a folder called .venv)
$ source .venv/bin/activate            # step into it (Mac/Linux)
$ .venv\Scripts\activate               # step into it (Windows)
(.venv) $ pip install pandas           # installs only inside this box
(.venv) $ pip freeze > requirements.txt
(.venv) $ deactivate                   # step out
```

The `(.venv)` at the start of the prompt tells you you're inside. Don't share the `.venv` folder itself; share `requirements.txt`. Anaconda users do the same thing with `conda create -n myproj python=3.12` and `conda activate myproj`.

## 6. Quick tour of useful standard-library modules

### `sys`: about Python itself

```python
import sys
print(sys.version_info[:2])        # which Python (major, minor)
print(sys.platform)                # 'win32', 'darwin' (Mac) or 'linux'
print(type(sys.path))              # folders Python searches for imports
```

```
(3, 13)
linux
<class 'list'>
```

`sys.path` is where Python looks when you `import`. If your own module "can't be found", it's not in one of those folders. `sys.exit()` stops the program.

### `math`: calculator functions

```python
import math
print(math.sqrt(144))       # square root
print(math.ceil(4.2))       # round up: pizzas needed for 4.2 pizzas' worth of people
print(math.floor(4.8))      # round down: full boxes you can fill
print(round(math.pi, 4))
print(math.factorial(5))    # 5 x 4 x 3 x 2 x 1
```

```
12.0
5
4
3.1416
120
```

### `random`: dice, lucky draws, shuffles

```python
import random
random.seed(42)                         # same "random" results every run (good for tests)
print(random.randint(1, 6))             # roll a die
print(random.choice(["Asha", "Ravi", "Meena"]))   # lucky draw winner
cards = [1, 2, 3, 4, 5]
random.shuffle(cards)                   # shuffles in place
print(cards)
print(round(random.random(), 3))        # a decimal between 0 and 1
```

```
6
Asha
[2, 4, 5, 3, 1]
0.14
```

Without `seed`, you get different results each run. In data science, fixing the seed makes experiments repeatable.

### `datetime`: dates and times

```python
from datetime import date, datetime, timedelta

order = date(2026, 12, 12)
print(order + timedelta(days=7))           # delivery date
print((date(2026, 12, 25) - order).days)   # days to Christmas

ts = datetime(2026, 12, 12, 18, 30)
print(ts.strftime("%d-%b-%Y %I:%M %p"))    # date -> text
print(datetime.strptime("05/01/2026", "%d/%m/%Y").date())   # text -> date
```

```
2026-12-19
13
12-Dec-2026 06:30 PM
2026-01-05
```

`date.today()` and `datetime.now()` give the current date and time.

### `json`: talk to web APIs and config files

JSON looks like a Python dict written as text. `dumps` turns Python into text, `loads` turns text back into Python.

```python
import json
order = {"id": 101, "items": ["tea", "samosa"], "paid": True}

text = json.dumps(order)
print(text)                         # note: True became true
back = json.loads(text)
print(back["items"][1])

with open("order.json", "w") as f:  # save to a file
    json.dump(order, f, indent=2)
with open("order.json") as f:       # read from a file
    print(json.load(f)["id"])
```

```
{"id": 101, "items": ["tea", "samosa"], "paid": true}
samosa
101
```

Easy to remember: the **`s`** in `dumps`/`loads` stands for **string**. Without `s`, they work with a file.

### `shutil`: copy, move and delete whole folders

`os` handles single files and empty folders; `shutil` ("shell utilities") does the heavy lifting.

```python
import os, shutil
os.makedirs("photos/2026")
with open("photos/2026/goa.jpg", "w") as f:
    f.write("pretend image")

shutil.copy("photos/2026/goa.jpg", "goa_copy.jpg")   # copy one file
shutil.copytree("photos", "photos_backup")           # copy a whole folder
shutil.move("goa_copy.jpg", "photos/goa_copy.jpg")   # move (or rename)
shutil.rmtree("photos_backup")                       # delete folder AND everything in it
print(sorted(os.listdir(".")))
print(sorted(os.listdir("photos")))
```

```
['photos']
['2026', 'goa_copy.jpg']
```

`shutil.rmtree` deletes everything with no Recycle Bin. Double-check the path first.

## 7. A quick look at data science libraries

You'll use these every day. Install with `pip install numpy pandas matplotlib`.

| Library | Nickname | What it does | Real-world use |
| --- | --- | --- | --- |
| NumPy | `np` | Fast maths on whole arrays of numbers at once. | Apply a discount to a million prices in one line. |
| pandas | `pd` | Tables (like Excel sheets) called DataFrames. | Load a sales CSV, filter, group, total. |
| Matplotlib | `plt` | Charts. | Line chart of monthly sales. |
| scikit-learn | `sklearn` | Machine learning models. | Predict house prices. |

### NumPy

```python
import numpy as np
prices = np.array([100, 250, 80, 40])
print(prices * 0.9)            # 10% off every item, no loop needed
print(prices.sum(), prices.mean())
print(prices[prices > 90])     # only the expensive ones
```

```
[ 90. 225.  72.  36.]
470 117.5
[100 250]
```

With a plain list, `[100, 250] * 0.9` is an error, and you'd need a loop. NumPy does the whole array at once, and much faster.

### pandas

```python
import pandas as pd
sales = pd.DataFrame({
    "city": ["Pune", "Mumbai", "Pune", "Delhi"],
    "amount": [500, 1200, 300, 800],
})
print(sales)
print(sales[sales["amount"] > 400])
print(sales.groupby("city")["amount"].sum())
```

```
     city  amount
0    Pune     500
1  Mumbai    1200
2    Pune     300
3   Delhi     800
     city  amount
0    Pune     500
1  Mumbai    1200
3   Delhi     800
city
Delhi      800
Mumbai    1200
Pune       800
Name: amount, dtype: int64
```

In real projects you'd start with `sales = pd.read_csv("sales.csv")` and save with `sales.to_csv("out.csv", index=False)`.

## 8. The `os` library: talk to your computer's files and folders

`os` lets Python do what you'd normally do by hand in File Explorer or Finder: see where you are, list files, make folders, rename, delete. It's built in, so just `import os`.

> All the examples below were run inside an empty practice folder. Try them in a fresh folder too, so you don't touch real files.

### `os.getcwd()`: where am I?

**cwd** = current working directory, the folder Python is "standing in". Relative paths like `"data.csv"` are looked up here.

```python
import os
print(os.getcwd())
```

```
/home/asha/bootcamp/practice
```

Your path will differ. On Windows it looks like `C:\Users\Asha\bootcamp\practice`.

### `os.chdir()`: move to another folder

```python
import os
os.mkdir("reports")
start = os.getcwd()

os.chdir("reports")                  # walk into reports
print(os.path.basename(os.getcwd()))
os.chdir("..")                       # ".." means one folder up
print(os.getcwd() == start)
```

```
reports
True
```

### `os.listdir()`: what's in this folder?

```python
import os
for name in ["jan.csv", "feb.csv", "notes.txt"]:
    open(name, "w").close()          # make some empty files
os.mkdir("images")

print(sorted(os.listdir()))          # no argument = current folder
print(sorted(os.listdir(".")))       # "." also means current folder
```

```
['feb.csv', 'images', 'jan.csv', 'notes.txt']
['feb.csv', 'images', 'jan.csv', 'notes.txt']
```

You get **names only**, files and folders mixed, in no guaranteed order (so we use `sorted`). Hidden files are included.

Real-world: list only the CSV files.

```python
import os
for name in ["jan.csv", "feb.csv", "notes.txt"]:
    open(name, "w").close()

csvs = [f for f in os.listdir() if f.endswith(".csv")]
print(sorted(csvs))
```

```
['feb.csv', 'jan.csv']
```

### `os.mkdir()` and `os.makedirs()`: make folders

| Function | Makes | If parent folders are missing | If it already exists |
| --- | --- | --- | --- |
| `os.mkdir("a")` | One folder | Error | Error |
| `os.makedirs("a/b/c")` | The whole chain | Creates them | Error, unless `exist_ok=True` |

```python
import os
os.mkdir("invoices")
print(os.path.isdir("invoices"))

try:
    os.mkdir("invoices")                 # second time
except FileExistsError as e:
    print("Error:", e)

try:
    os.mkdir("2026/dec/week1")           # parents don't exist yet
except FileNotFoundError as e:
    print("Error:", e)

os.makedirs("2026/dec/week1")            # builds all three levels
os.makedirs("2026/dec/week1", exist_ok=True)   # no error if already there
print(os.path.isdir("2026/dec/week1"))
```

```
True
Error: [Errno 17] File exists: 'invoices'
Error: [Errno 2] No such file or directory: '2026/dec/week1'
True
```

`os.makedirs(folder, exist_ok=True)` is the safe, everyday way to say "make sure this folder exists".

### `os.rename()`: rename or move

```python
import os
open("IMG_0042.jpg", "w").close()
os.rename("IMG_0042.jpg", "goa_beach.jpg")     # rename
print(os.listdir())

os.mkdir("trip")
os.rename("goa_beach.jpg", "trip/goa_beach.jpg")   # "rename" into a folder = move
print(os.listdir("trip"))
```

```
['goa_beach.jpg']
['goa_beach.jpg']
```

Real-world: add a prefix to every photo in a folder.

```python
import os
for n in ["a.jpg", "b.jpg", "c.txt"]:
    open(n, "w").close()

for name in os.listdir():
    if name.endswith(".jpg"):
        os.rename(name, "goa_" + name)
print(sorted(os.listdir()))
```

```
['c.txt', 'goa_a.jpg', 'goa_b.jpg']
```

### `os.remove()` and `os.rmdir()`: delete

| Function | Deletes | Note |
| --- | --- | --- |
| `os.remove("f.txt")` | One **file** | Error on a folder. |
| `os.rmdir("folder")` | One **empty folder** | Error if anything is inside. |
| `shutil.rmtree("folder")` | Folder **and everything inside** | Careful! |

```python
import os
open("old_log.txt", "w").close()
os.remove("old_log.txt")
print(os.path.exists("old_log.txt"))

os.mkdir("empty")
os.rmdir("empty")
print(os.path.exists("empty"))

os.mkdir("full")
open("full/a.txt", "w").close()
try:
    os.rmdir("full")
except OSError as e:
    print("Error:", e)
```

```
False
False
Error: [Errno 39] Directory not empty: 'full'
```

On Windows and Mac the "not empty" error number and wording are slightly different. These deletes skip the Recycle Bin; files are gone for good.

Safe delete, only if the file is there:

```python
import os
if os.path.exists("temp.csv"):
    os.remove("temp.csv")
    print("deleted")
else:
    print("nothing to delete")
```

```
nothing to delete
```

## 9. `os.path`: working with paths

`os.path` is a module inside `os` for building and checking paths. It **doesn't** create or change anything (except reading sizes).

### `os.path.join()`: build paths safely

Windows uses `\`, Mac and Linux use `/`. `join` picks the right one, so the same code works everywhere.

```python
import os
path = os.path.join("data", "2026", "sales.csv")
print(path)
```

```
data/2026/sales.csv
```

On Windows this prints `data\2026\sales.csv`. Never glue paths with `+` and hand-typed slashes.

### Checking: `exists`, `isfile`, `isdir`

```python
import os
os.mkdir("data")
open("data/sales.csv", "w").close()

for p in ["data", "data/sales.csv", "data/missing.csv"]:
    print(p, os.path.exists(p), os.path.isfile(p), os.path.isdir(p))
```

```
data True False True
data/sales.csv True True False
data/missing.csv False False False
```

| Check | True when |
| --- | --- |
| `exists(p)` | Anything is there, file or folder. |
| `isfile(p)` | It's a file. |
| `isdir(p)` | It's a folder. |

### `os.path.getsize()`: how big is the file?

```python
import os
with open("report.txt", "w") as f:
    f.write("Total sales: 4200")

size = os.path.getsize("report.txt")
print(size, "bytes")
```

```
17 bytes
```

Size is in **bytes**. Divide by `1024` for KB, `1024 * 1024` for MB.

### Splitting paths: `splitext`, `basename`, `dirname`, `split`, `abspath`

```python
import os
p = os.path.join("data", "2026", "sales_dec.csv")

print(os.path.splitext(p))     # (everything before the extension, extension)
print(os.path.basename(p))     # just the file name
print(os.path.dirname(p))      # just the folder part
print(os.path.split(p))        # (folder, file name)

name, ext = os.path.splitext("photo.final.JPG")
print(name, ext, ext.lower() == ".jpg")
```

```
('data/2026/sales_dec', '.csv')
sales_dec.csv
data/2026
('data/2026', 'sales_dec.csv')
photo.final .JPG True
```

`splitext` splits at the **last** dot. `os.path.abspath("data.csv")` turns a relative path into a full one starting from the cwd.

Real-world: group files by type.

```python
import os
files = ["a.csv", "b.CSV", "pic.png", "notes.txt", "c.csv"]
counts = {}
for f in files:
    ext = os.path.splitext(f)[1].lower()
    counts[ext] = counts.get(ext, 0) + 1
print(counts)
```

```
{'.csv': 3, '.png': 1, '.txt': 1}
```

## 10. `os.walk()`: visit every folder and sub-folder

`listdir` looks at one folder. `walk` goes **into every sub-folder too**, like opening every drawer in a cabinet. Each round it gives you three things: the folder it's in, the sub-folders there, and the files there.

```python
import os
os.makedirs("shop/2026/dec")
for p in ["shop/readme.txt", "shop/2026/nov.csv", "shop/2026/dec/week1.csv"]:
    open(p, "w").close()

for folder, subfolders, files in os.walk("shop"):
    print(folder, subfolders, files)
```

```
shop ['2026'] ['readme.txt']
shop/2026 ['dec'] ['nov.csv']
shop/2026/dec [] ['week1.csv']
```

Real-world: find every CSV anywhere inside a folder, and add up their sizes.

```python
import os
os.makedirs("shop/2026/dec")
for p, text in [("shop/readme.txt", "hi"), ("shop/2026/nov.csv", "a,b\n1,2"),
                ("shop/2026/dec/week1.csv", "a,b\n3,4\n5,6")]:
    with open(p, "w") as f:
        f.write(text)

total = 0
for folder, subfolders, files in os.walk("shop"):
    for f in files:
        if f.endswith(".csv"):
            full = os.path.join(folder, f)    # files are names only, so join!
            total += os.path.getsize(full)
            print(full)
print("Total CSV bytes:", total)
```

```
shop/2026/nov.csv
shop/2026/dec/week1.csv
Total CSV bytes: 18
```

## 11. `os.environ`: settings from outside the code

Environment variables are settings your computer keeps outside your code. They're how you keep **passwords and API keys out of your scripts**, so you don't accidentally share them on GitHub.

```python
import os
os.environ["SHOP_API_KEY"] = "abc123"      # normally set outside Python, not in code

print(os.environ["SHOP_API_KEY"])
print(os.environ.get("DB_PASSWORD"))                 # missing -> None, no crash
print(os.environ.get("APP_MODE", "development"))     # missing -> your default
print("HOME" in os.environ or "USERPROFILE" in os.environ)
```

```
abc123
None
development
True
```

`os.environ["NAME"]` crashes with `KeyError` if it's missing; `.get()` doesn't. Set one in the terminal with `export SHOP_API_KEY=abc123` (Mac/Linux) or `set SHOP_API_KEY=abc123` (Windows). Many projects keep them in a `.env` file loaded with the `python-dotenv` library.

## 12. Putting it together: tidy a Downloads folder

Sort a messy folder into sub-folders by file type.

```python
import os, shutil

for n in ["cv.pdf", "bill.pdf", "trip.jpg", "data.csv", "song.mp3"]:
    open(n, "w").close()

kinds = {".pdf": "Documents", ".jpg": "Images", ".csv": "Data"}

for name in os.listdir():
    if not os.path.isfile(name):
        continue
    ext = os.path.splitext(name)[1].lower()
    folder = kinds.get(ext, "Other")
    os.makedirs(folder, exist_ok=True)
    shutil.move(name, os.path.join(folder, name))

for folder in sorted(os.listdir()):
    print(folder, sorted(os.listdir(folder)))
```

```
Data ['data.csv']
Documents ['bill.pdf', 'cv.pdf']
Images ['trip.jpg']
Other ['song.mp3']
```

## 13. Bonus: `pathlib`, the modern way

`pathlib` (also built in) does the same jobs with objects and the `/` operator. You'll see it in newer code; `os` is still everywhere.

```python
from pathlib import Path
Path("data").mkdir(exist_ok=True)
p = Path("data") / "sales.csv"          # same as os.path.join
p.write_text("a,b\n1,2")
print(p, p.exists(), p.suffix, p.stem, p.stat().st_size)
print([f.name for f in Path("data").glob("*.csv")])
```

```
data/sales.csv True .csv sales 7
['sales.csv']
```

## 14. Common mistakes

### Mistake 1: naming your file after a library

If your own file is called `random.py` or `pandas.py`, Python imports **your** file instead of the real library.

```python
with open("random.py", "w") as f:        # oops: a file named like a library
    f.write("print('my own file, not the real random!')")

import subprocess, sys
r = subprocess.run([sys.executable, "-c", "import random; print(random.randint(1, 6))"],
                   capture_output=True, text=True)
print(r.stdout.strip())
print(r.stderr.strip().splitlines()[-1])
```

```
my own file, not the real random!
AttributeError: module 'random' has no attribute 'randint' (consider renaming '/home/asha/practice/random.py' since it has the same name as the standard library module named 'random' and prevents importing that standard library module)
```

Python 3.13 and newer even spell out the fix in the error. Fix: rename your file (and delete any `__pycache__` folder next to it).

### Mistake 2: installed it, but still `ModuleNotFoundError`

You ran `pip install` for a different Python (or outside your venv) than the one running your code. Use `python -m pip install pandas`, or `%pip install pandas` in Jupyter, so it goes to the right place.

### Mistake 3: the install name isn't the import name

| You install | You import |
| --- | --- |
| `pip install scikit-learn` | `import sklearn` |
| `pip install opencv-python` | `import cv2` |
| `pip install pillow` | `import PIL` |
| `pip install python-dotenv` | `import dotenv` |
| `pip install beautifulsoup4` | `import bs4` |

### Mistake 4: forgetting to join with the folder in `listdir` or `walk`

`listdir` gives names only. Using them as paths only works if you're standing in that folder.

```python
import os
os.mkdir("data")
open("data/sales.csv", "w").close()

for name in os.listdir("data"):
    print(name, os.path.exists(name))                         # wrong place
    print(name, os.path.exists(os.path.join("data", name)))   # right
```

```
sales.csv False
sales.csv True
```

### Mistake 5: `os.mkdir` for nested folders, or a folder that exists

Use `os.makedirs(path, exist_ok=True)` (see Section 8).

### Mistake 6: `os.remove` on a folder, `os.rmdir` on a full folder

```python
import os
os.mkdir("logs")
try:
    os.remove("logs")
except (IsADirectoryError, PermissionError) as e:
    print(type(e).__name__)
```

```
IsADirectoryError
```

On Windows this is a `PermissionError` instead. Files: `os.remove`. Empty folders: `os.rmdir`. Full folders: `shutil.rmtree`.

### Mistake 7: backslashes in Windows paths

`"C:\new\test.csv"` breaks because `\n` and `\t` are a newline and a tab.

```python
bad = "C:\new\test.csv"
print(bad)
good = r"C:\new\test.csv"            # r"..." = raw string, backslashes kept
print(good)
```

```
C:
ew	est.csv
C:\new\test.csv
```

Use a raw string, forward slashes (`"C:/new/test.csv"` works on Windows too), or `os.path.join`.

### Mistake 8: running notebook code from a different cwd

`pd.read_csv("data.csv")` fails with `FileNotFoundError` when the notebook isn't in the folder you think. Print `os.getcwd()` first, then fix the path.

## 15. Quick reference

| Task | Code | Plain meaning |
| --- | --- | --- |
| Import whole module | `import math` | Use as `math.sqrt`. |
| Import parts | `from math import sqrt` | Use as `sqrt`. |
| Nickname | `import pandas as pd` | Short name. |
| Install | `pip install pandas` | Download from PyPI. |
| Uninstall | `pip uninstall pandas` | Remove it. |
| See installed | `pip list` / `pip freeze` | List / list as `name==version`. |
| Save requirements | `pip freeze > requirements.txt` | Shopping list for the project. |
| Install requirements | `pip install -r requirements.txt` | Install the list. |
| Make a venv | `python -m venv .venv` | Private box of libraries. |
| Where am I | `os.getcwd()` | Current folder. |
| Move folder | `os.chdir(path)` | Change current folder. |
| What's here | `os.listdir(path)` | Names in a folder. |
| New folder | `os.mkdir(path)` | One folder. |
| New nested folders | `os.makedirs(path, exist_ok=True)` | Whole chain, no error if there. |
| Rename / move | `os.rename(old, new)` | Rename or move a file or folder. |
| Delete file | `os.remove(path)` | Files only. |
| Delete empty folder | `os.rmdir(path)` | Must be empty. |
| Delete full folder | `shutil.rmtree(path)` | Everything inside, gone. |
| Copy file / folder | `shutil.copy` / `shutil.copytree` | Duplicate. |
| Build a path | `os.path.join(a, b)` | Right slash for any OS. |
| Is it there | `os.path.exists(p)` | File or folder. |
| File? Folder? | `os.path.isfile(p)` / `os.path.isdir(p)` | Type check. |
| Size | `os.path.getsize(p)` | Bytes. |
| Name + extension | `os.path.splitext(p)` | `("report", ".csv")` |
| File name only | `os.path.basename(p)` | Last part. |
| Every sub-folder | `os.walk(top)` | `(folder, subfolders, files)` each round. |
| Env variable | `os.environ.get("KEY", default)` | Read a setting safely. |
| Python info | `sys.version_info`, `sys.path` | Version, import search folders. |
| JSON | `json.dumps` / `json.loads` | Python ↔ text. |

## 16. Interview one-liners

- **Module vs package vs library?** A module is one `.py` file; a package is a folder of modules; a library is a general name for reusable code, often several packages.
- **What does `__init__.py` do?** Marks a folder as a regular package and runs when the package is imported.
- **`import x` vs `from x import y`?** The first keeps the `x.` prefix; the second brings `y` in directly.
- **Why avoid `from x import *`?** It floods your namespace, can silently overwrite built-ins like `open` or `pow`, and hides where names came from.
- **What is `as` for?** Giving a module or name a shorter alias, like `np` or `pd`.
- **Standard library vs third-party?** The standard library ships with Python; third-party libraries are installed from PyPI with `pip`.
- **What is PyPI?** The Python Package Index, the public store `pip` downloads from.
- **`pip list` vs `pip freeze`?** Both show installed packages; `freeze` prints `name==version` lines ready for `requirements.txt`.
- **What is `requirements.txt` for?** Recording exact dependencies so anyone can recreate the environment with `pip install -r`.
- **Why use a virtual environment?** To keep each project's library versions separate and avoid conflicts.
- **Where does Python look for imports?** The folders in `sys.path`, starting with the script's own folder.
- **What happens if you import a module twice?** It loads once; later imports reuse it from `sys.modules`.
- **`os.mkdir` vs `os.makedirs`?** `mkdir` makes one folder; `makedirs` makes the whole chain and accepts `exist_ok=True`.
- **`os.remove` vs `os.rmdir` vs `shutil.rmtree`?** File; empty folder; folder with everything in it.
- **`os.listdir` vs `os.walk`?** `listdir` looks at one folder; `walk` goes through every sub-folder.
- **Why `os.path.join` instead of `+`?** It uses the correct separator for the operating system and avoids missing or doubled slashes.
- **`exists` vs `isfile` vs `isdir`?** Anything there; a file; a folder.
- **How do you get a file's extension?** `os.path.splitext(path)[1]`.
- **What unit does `getsize` return?** Bytes.
- **How do you keep secrets out of code?** Store them in environment variables and read them with `os.environ.get`.
- **`os.environ["K"]` vs `os.environ.get("K")`?** The first raises `KeyError` if missing; `.get` returns `None` or a default.
- **`json.dumps` vs `json.dump`?** `dumps` returns a string; `dump` writes to a file.
