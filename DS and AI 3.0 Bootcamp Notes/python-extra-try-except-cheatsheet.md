# Python try / except Cheatsheet

> An extra exercise for the DS and AI Bootcamp: every exception idea in plain words, with a short code snippet for each.

## 1. What is an exception?

An **exception** is Python saying "I can't do this." If you don't handle it, the program **stops right there**.
`try` / `except` lets you catch the problem and decide what to do instead of crashing.

## 2. The four blocks

| Block | Plain meaning |
| --- | --- |
| `try` | "Try this risky code." |
| `except` | "If it breaks, do this instead." |
| `else` | "If nothing broke, also do this." |
| `finally` | "Do this no matter what" (cleanup). |

```python
try:
    result = 10 / 2
except ZeroDivisionError:
    print("Can't divide by zero")
else:
    print("Answer:", result)
finally:
    print("Done")
```

```
Answer: 5.0
Done
```

## 3. Catching the error message

`as e` gives the error a name so you can print it.

```python
try:
    int("abc")
except ValueError as e:
    print("Problem:", e)
```

```
Problem: invalid literal for int() with base 10: 'abc'
```

## 4. Several excepts (most specific first)

Python checks the `except` blocks top to bottom and runs the **first one that matches**.

```python
def safe_divide(a, b):
    try:
        return int(a) / int(b)
    except ZeroDivisionError:
        return "Can't divide by zero"
    except ValueError:
        return "Please enter numbers only"
    except Exception as e:          # catch-all, always last
        return f"Something else went wrong: {e}"

print(safe_divide("10", "2"))
print(safe_divide("10", "0"))
print(safe_divide("ten", "2"))
```

```
5.0
Can't divide by zero
Please enter numbers only
```

Catch two errors with one block by putting them in a tuple:

```python
try:
    int(None)
except (ValueError, TypeError) as e:
    print("Bad input:", type(e).__name__)
```

```
Bad input: TypeError
```

## 5. Raise your own error: `raise`

Use `raise` when **your** rule is broken, even if Python itself is fine.

```python
def withdraw(balance, amount):
    if amount > balance:
        raise ValueError("Not enough money")
    return balance - amount

try:
    withdraw(100, 500)
except ValueError as e:
    print("Blocked:", e)
```

```
Blocked: Not enough money
```

A plain `raise` inside `except` passes the same error on after you've logged it:

```python
try:
    try:
        1 / 0
    except ZeroDivisionError:
        print("Logging the error...")
        raise                      # send it up again
except ZeroDivisionError:
    print("Caught again outside")
```

```
Logging the error...
Caught again outside
```

`raise ... from e` swaps in a clearer error but keeps the original one attached:

```python
try:
    try:
        {"name": "Asha"}["age"]
    except KeyError as e:
        raise ValueError("User profile is missing 'age'") from e
except ValueError as e:
    print(e, "| caused by:", repr(e.__cause__))
```

```
User profile is missing 'age' | caused by: KeyError('age')
```

## 6. Custom exceptions

Make your own error type by building on `Exception`. It makes errors easy to recognise and catch.

```python
class InsufficientFundsError(Exception):
    pass

def pay(balance, price):
    if price > balance:
        raise InsufficientFundsError(f"Need {price - balance} more")
    return balance - price

try:
    pay(50, 80)
except InsufficientFundsError as e:
    print("Payment failed:", e)
```

```
Payment failed: Need 30 more
```

## 7. `assert`: a quick sanity check

`assert condition, "message"` raises `AssertionError` if the condition is False. Use it for checks while developing, not for user input (asserts can be turned off with `python -O`).

```python
prices = [10, 20, -5]
try:
    assert all(p >= 0 for p in prices), "Prices can't be negative"
except AssertionError as e:
    print(e)
```

```
Prices can't be negative
```

## 8. The family tree

Every exception belongs to a family. Catching a **parent** also catches all its **children**. For example `except LookupError` catches both `IndexError` and `KeyError`.

```text
BaseException                   <- the root of everything
 ├── KeyboardInterrupt          (Ctrl+C)
 ├── SystemExit                 (sys.exit())
 ├── GeneratorExit
 └── Exception                  <- catch this, not BaseException
      ├── ArithmeticError
      │    ├── ZeroDivisionError
      │    ├── OverflowError
      │    └── FloatingPointError
      ├── LookupError
      │    ├── IndexError
      │    └── KeyError
      ├── NameError
      │    └── UnboundLocalError
      ├── ImportError
      │    └── ModuleNotFoundError
      ├── OSError               (files, folders, network)
      │    ├── FileNotFoundError
      │    ├── FileExistsError
      │    ├── PermissionError
      │    ├── IsADirectoryError
      │    ├── NotADirectoryError
      │    ├── TimeoutError
      │    └── ConnectionError
      │         ├── ConnectionRefusedError
      │         ├── ConnectionResetError
      │         ├── ConnectionAbortedError
      │         └── BrokenPipeError
      ├── RuntimeError
      │    ├── RecursionError
      │    └── NotImplementedError
      ├── ValueError
      │    └── UnicodeError
      │         ├── UnicodeDecodeError
      │         └── UnicodeEncodeError
      ├── SyntaxError
      │    └── IndentationError
      │         └── TabError
      ├── TypeError
      ├── AttributeError
      ├── AssertionError
      ├── EOFError
      ├── StopIteration
      ├── MemoryError
      └── Warning               (warnings, not errors; see section 10)
```

```python
try:
    [1, 2, 3][10]
except LookupError as e:          # parent catches the child IndexError
    print(type(e).__name__, "caught by LookupError")
```

```
IndexError caught by LookupError
```

## 9. Every common exception, with a real-world example

### Maths errors

**`ZeroDivisionError`**: dividing by zero. *Real world: average order value when there are no orders.*

```python
total_sales, orders = 5000, 0
try:
    print(total_sales / orders)
except ZeroDivisionError:
    print("Average: 0 (no orders yet)")
```

```
Average: 0 (no orders yet)
```

**`OverflowError`**: a number is too big to handle. *Real world: compound-growth formula blowing up.*

```python
import math
try:
    math.exp(1000)
except OverflowError as e:
    print("Too big:", e)
```

```
Too big: math range error
```

**`FloatingPointError`**: a float maths problem, only raised when you switch it on (for example in NumPy).

```python
import numpy as np
np.seterr(all="raise")
try:
    np.float64(1.0) / np.float64(0.0)
except FloatingPointError as e:
    print("NumPy:", e)
```

```
NumPy: divide by zero encountered in scalar divide
```

### Looking things up

**`IndexError`**: list position doesn't exist. *Real world: reading the 5th row of a 3-row file.*

```python
rows = ["id,name", "1,Asha", "2,Ravi"]
try:
    print(rows[5])
except IndexError:
    print("That row doesn't exist")
```

```
That row doesn't exist
```

**`KeyError`**: dictionary key doesn't exist. *Real world: a field missing from API JSON.*

```python
user = {"name": "Asha", "email": "asha@example.com"}
try:
    print(user["phone"])
except KeyError as e:
    print("Missing field:", e)

print(user.get("phone", "not provided"))   # the no-error way
```

```
Missing field: 'phone'
not provided
```

### Wrong type or wrong value

**`TypeError`**: right idea, wrong *type*. *Real world: adding a number to text read from a form.*

```python
age = "25"            # input() always gives text
try:
    print(age + 1)
except TypeError as e:
    print("Type problem:", e)
```

```
Type problem: can only concatenate str (not "int") to str
```

**`ValueError`**: right type, wrong *value*. *Real world: user types "twenty" for age.*

```python
for text in ["30", "twenty"]:
    try:
        print(int(text) + 1)
    except ValueError:
        print(f"'{text}' is not a number")
```

```
31
'twenty' is not a number
```

**`UnicodeDecodeError`** / **`UnicodeEncodeError`**: text in the wrong encoding. *Real world: opening an Excel-exported CSV as UTF-8.*

```python
raw = "café".encode("latin-1")     # bytes saved by an old system
try:
    raw.decode("utf-8")
except UnicodeDecodeError:
    print("Wrong encoding, retrying:", raw.decode("latin-1"))

try:
    "café".encode("ascii")
except UnicodeEncodeError:
    print("ASCII can't store 'é'")
```

```
Wrong encoding, retrying: café
ASCII can't store 'é'
```

### Names and attributes

**`NameError`**: using a variable that was never created (often a typo).

```python
try:
    print(totl)
except NameError as e:
    print(e)
```

```
name 'totl' is not defined
```

**`UnboundLocalError`**: changing an outside variable inside a function without `global`.

```python
count = 0
def add_visit():
    count += 1

try:
    add_visit()
except UnboundLocalError:
    print("Use 'global count' inside the function")
```

```
Use 'global count' inside the function
```

**`AttributeError`**: the object doesn't have that method or property. *Real world: an API returned `None` instead of text.*

```python
email = None
try:
    print(email.lower())
except AttributeError as e:
    print(e)
```

```
'NoneType' object has no attribute 'lower'
```

### Imports

**`ModuleNotFoundError`** (child of `ImportError`): the library isn't installed. *Real world: a script that works with or without an optional library.*

```python
try:
    import fancy_charts_lib
except ModuleNotFoundError:
    print("Optional library missing; run: pip install fancy_charts_lib")
```

```
Optional library missing; run: pip install fancy_charts_lib
```

**`ImportError`**: the library exists but the name you asked for doesn't.

```python
try:
    from math import square_root
except ImportError as e:
    print(e)
```

```
cannot import name 'square_root' from 'math' (unknown location)
```

### Files and folders (the `OSError` family)

**`FileNotFoundError`**: file doesn't exist. *Real world: a config file that may not be there yet.*

```python
try:
    with open("config.json") as f:
        settings = f.read()
except FileNotFoundError:
    settings = "{}"
    print("No config found, using defaults")
```

```
No config found, using defaults
```

**`FileExistsError`**: creating something that's already there.

```python
import os
os.makedirs("reports", exist_ok=True)
try:
    os.mkdir("reports")
except FileExistsError:
    print("Folder already exists, carrying on")
```

```
Folder already exists, carrying on
```

**`IsADirectoryError`** / **`NotADirectoryError`**: you treated a folder as a file, or a file as a folder.

```python
import os
os.makedirs("data", exist_ok=True)
open("notes.txt", "w").close()

try:
    open("data")
except IsADirectoryError:
    print("'data' is a folder, not a file")

try:
    os.listdir("notes.txt")
except NotADirectoryError:
    print("'notes.txt' is a file, not a folder")
```

```
'data' is a folder, not a file
'notes.txt' is a file, not a folder
```

**`PermissionError`**: you're not allowed to read or write it. *Real world: writing to a system folder.*

```python
try:
    open("/etc/passwd", "a")
except PermissionError:
    print("No permission to write there")
```

```
No permission to write there
```

(If you run this as an administrator or root user, you *do* have permission, so no error appears.)

### Network

**`ConnectionRefusedError`**: nothing is listening at that address. *Real world: your database or local API server isn't running.*

```python
import socket
try:
    socket.create_connection(("127.0.0.1", 9), timeout=2)
except ConnectionRefusedError:
    print("Server is not running")
```

```
Server is not running
```

**`TimeoutError`**: waited too long. *Real world: a slow API.*

```python
import socket
server = socket.create_server(("127.0.0.1", 0))
server.settimeout(0.5)
try:
    server.accept()                 # waits for a client that never comes
except TimeoutError:
    print("Gave up after 0.5 seconds")
finally:
    server.close()
```

```
Gave up after 0.5 seconds
```

`ConnectionResetError`, `ConnectionAbortedError` and `BrokenPipeError` mean the other side hung up mid-conversation. Catch them all at once with their parent, `ConnectionError`.

### Program flow

**`RecursionError`**: a function calls itself too many times.

```python
def countdown(n):
    return countdown(n - 1)        # forgot to stop at 0

try:
    countdown(5)
except RecursionError:
    print("Infinite recursion: add a stopping condition")
```

```
Infinite recursion: add a stopping condition
```

**`NotImplementedError`**: "this part isn't written yet". Used in base classes for methods that child classes must fill in.

```python
class PaymentMethod:
    def pay(self, amount):
        raise NotImplementedError("Each payment type must define pay()")

try:
    PaymentMethod().pay(100)
except NotImplementedError as e:
    print(e)
```

```
Each payment type must define pay()
```

**`RuntimeError`**: a general "something went wrong while running" error.

```python
scores = {"a": 1, "b": 2}
try:
    for key in scores:
        scores["c"] = 3            # changing a dict while looping over it
except RuntimeError as e:
    print(e)
```

```
dictionary changed size during iteration
```

**`StopIteration`**: `next()` has nothing left to give.

```python
pages = iter(["page 1", "page 2"])
print(next(pages))
print(next(pages))
try:
    next(pages)
except StopIteration:
    print("No more pages")
```

```
page 1
page 2
No more pages
```

**`EOFError`**: `input()` reached the end with nothing to read (for example, a script run with no keyboard attached).

```python
import io, sys
sys.stdin = io.StringIO("")       # pretend nobody typed anything
try:
    name = input("Name: ")
except EOFError:
    print("\nNo input received")
```

```
Name: 
No input received
```

### Code that can't even be read

**`SyntaxError`**, **`IndentationError`**, **`TabError`**: the code is written wrongly, so Python can't run it at all. You normally fix these in the editor, not with `try`. You can only catch them when code is built from text, for example with `eval()`:

```python
try:
    eval("print('hi'")
except SyntaxError as e:
    print("SyntaxError:", e.msg)

try:
    exec("if True:\nprint('hi')")
except IndentationError as e:
    print("IndentationError:", e.msg)
```

```
SyntaxError: '(' was never closed
IndentationError: expected an indented block after 'if' statement on line 1
```

### Rare ones (good to recognise)

| Exception | Plain meaning |
| --- | --- |
| `MemoryError` | The computer ran out of RAM (for example, loading a giant dataset at once). |
| `BufferError` | A low-level memory buffer can't be changed right now. |
| `ReferenceError` | You used a "weak reference" to an object that's already deleted. |
| `SystemError` | A bug inside Python itself. Report it. |
| `StopAsyncIteration` | The `async` version of `StopIteration`. |

### Not really errors: the `BaseException` children

These sit **outside** `Exception` on purpose, so `except Exception` won't swallow them.

| Exception | When it happens |
| --- | --- |
| `KeyboardInterrupt` | You pressed **Ctrl+C**. |
| `SystemExit` | The code called `sys.exit()`. |
| `GeneratorExit` | A generator is being closed. |

```python
import sys
try:
    sys.exit("Stopping early")
except Exception:
    print("This line never runs")
except SystemExit as e:
    print("Exit requested:", e)
```

```
Exit requested: Stopping early
```

That's why a bare `except:` is a bad idea: it also catches Ctrl+C and `sys.exit()`, so you can't stop your own program.

## 10. Warnings

A **warning** is a "heads up", not a crash: the program keeps running. Common ones are `DeprecationWarning` (this will be removed in a future version), `UserWarning`, `RuntimeWarning` and `FutureWarning` (very common in pandas).

```python
import warnings

def old_function():
    warnings.warn("Use new_function() instead", DeprecationWarning)
    return "still works"

with warnings.catch_warnings(record=True) as caught:
    warnings.simplefilter("always")
    print(old_function())
    print("Warning:", caught[0].message)
```

```
still works
Warning: Use new_function() instead
```

Turn warnings into real errors with `warnings.simplefilter("error")`.

## 11. Several errors at once: `ExceptionGroup` and `except*` (Python 3.11+)

When many tasks run together (like checking every field of a form), you can report all failures together instead of stopping at the first one.

```python
def validate(form):
    errors = []
    if not form.get("email"):
        errors.append(ValueError("email is required"))
    if not isinstance(form.get("age"), int):
        errors.append(TypeError("age must be a number"))
    if errors:
        raise ExceptionGroup("Form has problems", errors)

try:
    validate({"email": "", "age": "twenty"})
except* ValueError as group:
    for e in group.exceptions:
        print("Value problem:", e)
except* TypeError as group:
    for e in group.exceptions:
        print("Type problem:", e)
```

```
Value problem: email is required
Type problem: age must be a number
```

## 12. Errors from popular libraries

Libraries define their own errors, usually as children of the built-in ones.

| Library | Exception | When |
| --- | --- | --- |
| `json` | `json.JSONDecodeError` (a `ValueError`) | The text isn't valid JSON. |
| `csv` | `csv.Error` | A badly formed CSV line. |
| `pandas` | `KeyError` | The column name doesn't exist. |
| `pandas` | `pd.errors.EmptyDataError` | The CSV file is empty. |
| `pandas` | `pd.errors.ParserError` | The CSV is badly formed. |
| `requests` | `requests.exceptions.ConnectionError` | Can't reach the server. |
| `requests` | `requests.exceptions.Timeout` | Server took too long. |
| `requests` | `requests.exceptions.HTTPError` | Server answered 404, 500, ... (after `raise_for_status()`). |

```python
import json
response_text = '{"name": "Asha", "age": }'      # broken JSON from an API
try:
    data = json.loads(response_text)
except json.JSONDecodeError as e:
    print("Bad JSON at position", e.pos)
```

```
Bad JSON at position 24
```

```python
import pandas as pd
df = pd.DataFrame({"name": ["Asha", "Ravi"], "salary": [50000, 60000]})
try:
    print(df["Salary"])            # wrong capital letter
except KeyError:
    print("Column not found. Available:", list(df.columns))
```

```
Column not found. Available: ['name', 'salary']
```

```python
import pandas as pd
open("empty.csv", "w").close()
try:
    pd.read_csv("empty.csv")
except pd.errors.EmptyDataError:
    print("The CSV file is empty")
```

```
The CSV file is empty
```

Calling an API safely with `requests` (the standard pattern):

```python
import requests

def get_json(url):
    try:
        response = requests.get(url, timeout=5)
        response.raise_for_status()           # turns 404/500 into HTTPError
        return response.json()
    except requests.exceptions.Timeout:
        print("Server too slow")
    except requests.exceptions.ConnectionError:
        print("Can't reach the server")
    except requests.exceptions.HTTPError as e:
        print("Server said:", e.response.status_code)
    except ValueError:
        print("Response wasn't JSON")
    return None

get_json("http://127.0.0.1:9/users")          # nothing running on this port
```

```
Can't reach the server
```

## 13. Real-world patterns

**Keep asking until the input is valid**

```python
def ask_age(answers):              # answers stand in for what the user types
    for text in answers:
        try:
            age = int(text)
            if age < 0:
                raise ValueError("negative")
            return age
        except ValueError:
            print(f"'{text}' is not a valid age, try again")

print("Age:", ask_age(["abc", "-4", "29"]))
```

```
'abc' is not a valid age, try again
'-4' is not a valid age, try again
Age: 29
```

In a real program replace the loop with `while True:` and `text = input("Age: ")`.

**Skip bad rows instead of stopping the whole file**

```python
rows = ["120", "95", "N/A", "", "130"]
clean, skipped = [], 0
for value in rows:
    try:
        clean.append(float(value))
    except ValueError:
        skipped += 1
print(clean, "| skipped:", skipped)
```

```
[120.0, 95.0, 130.0] | skipped: 2
```

**Retry a flaky operation**

```python
import time

attempts = {"count": 0}
def flaky_download():
    attempts["count"] += 1
    if attempts["count"] < 3:
        raise ConnectionError("network hiccup")
    return "file contents"

for attempt in range(1, 4):
    try:
        data = flaky_download()
        print("Success on attempt", attempt)
        break
    except ConnectionError as e:
        print(f"Attempt {attempt} failed: {e}")
        time.sleep(0.1 * attempt)       # wait a bit longer each time
```

```
Attempt 1 failed: network hiccup
Attempt 2 failed: network hiccup
Success on attempt 3
```

**Log the real error, show the user a friendly one**

```python
import logging
import sys
logging.basicConfig(level=logging.ERROR, format="%(levelname)s: %(message)s",
                    stream=sys.stdout)

try:
    1 / 0
except ZeroDivisionError as e:
    logging.error("Report calculation failed: %s", e)   # details for developers
    print("Sorry, the report couldn't be generated.")  # message for the user
```

```
ERROR: Report calculation failed: division by zero
Sorry, the report couldn't be generated.
```

**`with` = automatic `finally`**: a `with` block closes the file for you even if an error happens inside it.

```python
try:
    with open("sales.txt", "w") as f:
        f.write("100\n")
        raise ValueError("bad data halfway")
except ValueError:
    print("Error, but is the file closed?", f.closed)
```

```
Error, but is the file closed? True
```

## 14. Do and don't

| Do | Don't |
| --- | --- |
| Catch the **specific** error you expect (`except ValueError`). | Use a bare `except:` (it hides bugs and catches Ctrl+C). |
| Keep the `try` block **small**: only the risky line. | Wrap 200 lines in one `try`. |
| Print or log the message (`as e`). | Write `except: pass` and silently hide problems. |
| Put specific excepts **before** general ones. | Put `except Exception` first (nothing after it will ever run). |
| Use `finally` or `with` for cleanup. | Forget to close files and connections. |
| `raise` your own errors when business rules break. | Return weird values like `-1` to mean "error". |

**Two coding styles:**
- **LBYL** ("look before you leap"): check first. `if "phone" in user: ...`
- **EAFP** ("easier to ask forgiveness than permission"): just try it and catch the error. `try: user["phone"] except KeyError: ...`
Python usually prefers EAFP.

## 15. Quick reference: one line per exception

| Exception | In plain words |
| --- | --- |
| `ZeroDivisionError` | Divided by zero. |
| `OverflowError` | Number too big. |
| `FloatingPointError` | Float maths problem (when turned on). |
| `IndexError` | List position doesn't exist. |
| `KeyError` | Dictionary key doesn't exist. |
| `TypeError` | Wrong type for this operation. |
| `ValueError` | Right type, wrong value. |
| `UnicodeDecodeError` / `UnicodeEncodeError` | Text in the wrong encoding. |
| `NameError` | Variable never created. |
| `UnboundLocalError` | Changed an outside variable without `global`. |
| `AttributeError` | Object has no such method or property. |
| `ImportError` | Name not found inside a library. |
| `ModuleNotFoundError` | Library not installed. |
| `FileNotFoundError` | File doesn't exist. |
| `FileExistsError` | File or folder already exists. |
| `PermissionError` | Not allowed to access it. |
| `IsADirectoryError` | Expected a file, got a folder. |
| `NotADirectoryError` | Expected a folder, got a file. |
| `TimeoutError` | Waited too long. |
| `ConnectionError` (and children) | Network connection failed or was cut. |
| `RecursionError` | Function called itself too many times. |
| `NotImplementedError` | Feature not written yet. |
| `RuntimeError` | General error while running. |
| `StopIteration` | Nothing left to loop over. |
| `AssertionError` | An `assert` check failed. |
| `EOFError` | `input()` got nothing. |
| `SyntaxError` / `IndentationError` / `TabError` | Code is written wrongly. |
| `MemoryError` | Out of RAM. |
| `KeyboardInterrupt` | Ctrl+C pressed. |
| `SystemExit` | `sys.exit()` called. |
| `ExceptionGroup` | Several errors bundled together. |
| `Warning` (and children) | A heads-up, not a crash. |

## 16. Interview one-liners

- **Error vs exception?** Same thing in everyday Python talk; an exception is an error that happens while the program runs.
- **`else` vs `finally`?** `else` runs only if `try` succeeded; `finally` always runs.
- **Why avoid bare `except:`?** It catches everything, including Ctrl+C and `sys.exit()`, and hides bugs.
- **`Exception` vs `BaseException`?** Catch `Exception`. `BaseException` also includes exit signals you shouldn't block.
- **`raise` vs `raise from`?** `raise` re-throws the same error; `raise X from e` throws a new error and keeps the old one as its cause.
- **Why custom exceptions?** Clear names for your app's problems (`InsufficientFundsError`) that callers can catch on their own.
- **Does `finally` run if `try` has a `return`?** Yes, `finally` runs before the function actually returns.
