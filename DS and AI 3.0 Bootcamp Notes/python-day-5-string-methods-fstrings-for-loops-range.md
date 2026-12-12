# Python Day 5: String Methods, f-strings, for Loops and range()

> Study notes from the DS and AI Bootcamp, Python Day 5 class (27 Sep 2026). Follows [Day 4: Lists, Dictionaries, Sets and Tuples](python-day-4-lists-dictionaries-sets-tuples.md).

## Overview

This class had two halves. The first was **string operations part 2**: strings as sequences (`len()`, indexing, slicing, reversing), concatenation and repetition, the **membership** operators `in` / `not in`, case methods (`lower()`, `upper()`, `capitalize()`, `title()`), searching and counting (`count()`, `find()`, `startswith()`, `endswith()`), cleaning and replacing (`strip()`, `replace()`), `split()` and `join()`, and **string formatting** with f-strings and `format()`. The `isalpha()` / `isdigit()` / `isalnum()` / `isspace()` methods were set as a short assignment.

The second half started **loops**, the second part of control flow: why loops exist, `for` vs `while` (the idea; `while` syntax is next class), the `for` loop over a sequence with a full dry run, `range()`, and small logic programs (multiplication tables, even and odd numbers).

Topics already covered in earlier notes are not repeated; where this class extends one, the notes link back. Every code block is self-contained: you can paste it into its own notebook cell or `.py` file and run it.

## Contents

1. [Recap: data structures and how to practise them](#1-recap-data-structures-and-how-to-practise-them)
2. [Strings are sequences: len(), indexing, slicing, reversing](#2-strings-are-sequences-len-indexing-slicing-reversing)
3. [Concatenation and repetition (and saving the result)](#3-concatenation-and-repetition-and-saving-the-result)
4. [Membership operators: in and not in](#4-membership-operators-in-and-not-in)
5. [Changing case: lower(), upper(), capitalize(), title()](#5-changing-case-lower-upper-capitalize-title)
6. [count(): how many times?](#6-count-how-many-times)
7. [find(): where is it? (and why -1)](#7-find-where-is-it-and-why--1)
8. [startswith() and endswith()](#8-startswith-and-endswith)
9. [Cleaning and replacing: strip() and replace()](#9-cleaning-and-replacing-strip-and-replace)
10. [split(): string to list](#10-split-string-to-list)
11. [join(): list to string](#11-join-list-to-string)
12. [String formatting: concatenation, print, f-strings, format()](#12-string-formatting-concatenation-print-f-strings-format)
13. [Assignment: isalpha(), isdigit(), isalnum(), isspace()](#13-assignment-isalpha-isdigit-isalnum-isspace)
14. [String method cheat sheet](#14-string-method-cheat-sheet)
15. [Why loops? 50 lines vs 2 lines](#15-why-loops-50-lines-vs-2-lines)
16. [for loop vs while loop](#16-for-loop-vs-while-loop)
17. [What is a sequence?](#17-what-is-a-sequence)
18. [The for loop: syntax and a full dry run](#18-the-for-loop-syntax-and-a-full-dry-run)
19. [The loop body: indentation, before and after the loop](#19-the-loop-body-indentation-before-and-after-the-loop)
20. [range()](#20-range)
21. [for loop with range(): multiplication tables](#21-for-loop-with-range-multiplication-tables)
22. [Exercise: table of 2 for 1, 2, 4, 6, 8, 10](#22-exercise-table-of-2-for-1-2-4-6-8-10)
23. [Even and odd numbers](#23-even-and-odd-numbers)
24. [while loop (preview)](#24-while-loop-preview)
25. [Dry runs: the skill to practise](#25-dry-runs-the-skill-to-practise)
26. [Real-world applications](#26-real-world-applications)
27. [Important interview questions](#27-important-interview-questions)
28. [Q&A highlights](#28-qa-highlights)
29. [Key takeaways](#29-key-takeaways)

---

## 1. Recap: data structures and how to practise them

Day 4 covered the non-primitive types: **list**, **dictionary**, **set** and **tuple**. Each one is a different way, with different rules, to *hold* data. That is what a **data structure** is: a way to store data that suits a particular problem.

- **DSA** (Data Structures and Algorithms) is a separate subject. "Data structures" there means designing your own structure for a problem; "algorithms" means writing the most optimal code to solve it. It is not part of this course, but the idea starts here.
- Group the four types by purpose:
  - **Flexible, for storing your data:** list and dictionary.
  - **Special purpose:** set (unique values) and tuple (values that must never change).

**How to practise:** there is no single right choice between a list and a dictionary, but there is often a better one. For practice problems, solve the same problem **twice**, once with a list and once with a dictionary, then reason about which is easier to read, update and scale (100 people? 1,000?). A good prompt for ChatGPT or Claude: *"Give me simple problem statements that can be solved with both a list and a dictionary. I will solve each with both and decide myself which suits better."*

## 2. Strings are sequences: len(), indexing, slicing, reversing

A string is a **sequence of characters**, just like a list is a sequence of values. So everything from Day 4 that works on a sequence also works on a string.

**Character:** anything you can type as text: letters, digits, punctuation, and **space**. (Keys like F1 are shortcuts, not characters.)

```python
name = "Data Science"
print(len(name))     # 12   the space counts as a character
print(name[0])       # D
print(name[1])       # a
print(name[-1])      # e
print(name[0:5])     # 'Data '  (with the space; index 5 excluded)
print(name[:4])      # Data
print(name[5:])      # Science
print(name[::-1])    # ecneicS ataD   reversed
```

Slicing works exactly like list slicing ([Day 4, section 11](python-day-4-lists-dictionaries-sets-tuples.md#11-slicing-a-list)): `[start:end:step]`, `end` excluded, and `[::-1]` reverses. Reversing is fast, even if it looks odd.

## 3. Concatenation and repetition (and saving the result)

`+` joins strings and `*` repeats them (first seen in [Day 2](python-day-2-assignment-identity-input-typecasting.md#7-multiplying-a-string-by-a-number)).

```python
name = "Data Science"
print(name + name)         # Data ScienceData Science
print(name + " " + name)   # Data Science Data Science
print(name * 3)            # Data ScienceData ScienceData Science
print(name)                # Data Science   the variable is unchanged
```

These operations **do not change** the variable. Strings are immutable; you only get a new value. To keep it, assign it. There are two ways, each with a trade-off:

```python
name = "Data Science"

# Option 1: store in a new variable
new_name = name + name
print(name)       # Data Science
print(new_name)   # Data ScienceData Science

# Option 2: reassign the same variable
name = name + name
print(name)       # Data ScienceData Science
```

| | Advantage | Disadvantage |
| --- | --- | --- |
| New variable | original value is kept | one more variable to manage |
| Same variable | no extra variable | original value is lost |

Neither is "the right one". Know the trade-off and pick what the problem needs.

## 4. Membership operators: in and not in

Membership operators check whether a **substring** exists within a string. The result is always a boolean (`True` / `False`).

- **Substring:** any part of a string. In `"Data Science"`, `"ata"`, `"Sci"` and `"a S"` are all substrings.

```python
name = "Data Science"
print("ata" in name)        # True
print("ata" not in name)    # False
print("ATA" in name)        # False   case matters: "A" and "a" are different characters
print("ATA" not in name)    # True
print("Sci" in name)        # True
```

Compare with the **identity** operators `is` / `is not` ([Day 2](python-day-2-assignment-identity-input-typecasting.md#3-identity-operators-is-and-is-not)): identity asks "is it the same object?", membership asks "is it inside?". `in` also works on lists, tuples, sets and dictionary keys:

```python
print(3 in [1, 2, 3])                 # True
print("b" in {"a": 1, "b": 2})        # True   checks the keys
print(2 in {"a": 1, "b": 2})          # False  values are not checked
```

## 5. Changing case: lower(), upper(), capitalize(), title()

```python
name2 = "uLTimate daTA sCIENCE"
print(name2.lower())        # ultimate data science
print(name2.upper())        # ULTIMATE DATA SCIENCE
print(name2.capitalize())   # Ultimate data science
print(name2.title())        # Ultimate Data Science
print(name2)                # uLTimate daTA sCIENCE   unchanged
```

| Method | What it does | Typical use |
| --- | --- | --- |
| `lower()` | every letter to lowercase | comparing text without caring about case |
| `upper()` | every letter to uppercase | codes, headings, comparisons |
| `capitalize()` | first character of the string uppercase, the rest lowercase | the start of a sentence |
| `title()` | first letter of **each word** uppercase, the rest lowercase | names, titles |

Like `strip()` ([Day 3](python-day-3-notebooks-keywords-strings-if-else.md#a-method-does-not-change-the-variable)), these return a new string. Assign the result if you need to keep it.

## 6. count(): how many times?

`count(substring)` returns how many times a substring appears. It needs at least one argument; `name.count()` raises a `TypeError`.

```python
name = "Ultimate Data Science"
print(name.count("a"))      # 3   lowercase "a": one in "Ultimate", two in "Data"
print(name.count("A"))      # 0
print(name.count("e"))      # 3
print(name.count("at"))     # 2   "ultimATe", "dATa"
```

**Count a letter whatever its case, without changing the variable:** convert to one standard case first, then count the letter in that same case.

```python
name = "Ultimate DATA Science"
print(name.count("a"))              # 1   only the "a" in "Ultimate"
print(name.lower().count("a"))      # 3   lower first, then count lowercase "a"
print(name.upper().count("A"))      # 3   or upper first, then count uppercase "A"
print(name)                         # Ultimate DATA Science   unchanged
```

`name.lower().count("a")` is **method chaining**: `lower()` returns a new string, and `count()` runs on that new string. If you lowercase first, you must count `"a"`; if you uppercase first, count `"A"`.

## 7. find(): where is it? (and why -1)

To count, Python has to *search* first. `find(substring)` searches and returns the **index of the first match**.

```python
name = "Ultimate Data Science"
#       0         1         2
#       012345678901234567890
print(name.find("Ult"))    # 0
print(name.find("Sci"))    # 14
print(name.find("a"))      # 5    first match only ("ultimAte")
print(name.find("Forward Deployed Engineer"))   # -1   not found
```

**Why -1?** When a program must always return *something*, developers often return a value that can never be a real answer, to mean "not found". Think of a class register where the attendance count must never be left blank. If the person who counts is absent, writing 0 would wrongly mean "no students came", so you agree on an impossible number like -999 to mean "not counted". A position counted from the left can never be negative, so `find()` uses **-1** to mean "not found".

Two things to remember:

- Do not confuse this -1 with index -1 (the last character). Check for it: `if name.find(x) != -1:`.
- If you only need yes/no, `in` is simpler. `find()` is for when you need the position.
- `index()` is a sibling of `find()` that raises a `ValueError` instead of returning -1.

When you ask an AI tool for code, it helps to ask for a clear "not found" value like this, so you know what each output means.

## 8. startswith() and endswith()

```python
name = "Ultimate Data Science"
print(name.startswith("A"))      # False
print(name.startswith("u"))      # False   case matters
print(name.startswith("U"))      # True
print(name.startswith("ULT"))    # False
print(name.startswith("Ult"))    # True    works with several characters too
print(name.endswith("e"))        # True
print(name.endswith("Science"))  # True
```

Use these when text must begin or end in a known way: file extensions (`".csv"`), URLs (`"https://"`), ID prefixes.

## 9. Cleaning and replacing: strip() and replace()

Real text is messy. Extra spaces at the ends are "weird" data; punctuation like `!` is part of normal writing, but you may still want to change it.

```python
new_text1 = "   Hello! How are you?   "

# 1. Clean: strip() removes spaces from both ends
new_text1 = new_text1.strip()
print(new_text1)                      # Hello! How are you?

# 2. Replace: replace(old, new) swaps every occurrence of old with new
print(new_text1.replace("!", "?"))    # Hello? How are you?
print(new_text1.replace("!", ""))     # Hello How are you?   "" removes it
print(new_text1)                      # Hello! How are you?  unchanged until you assign
```

- `replace()` needs **two** arguments: what to replace, and what to replace it with.
- `""` is the **empty string**: a string with no characters. Replacing with it deletes the match.
- Both arguments must be strings. To put a number in, write it as text: `replace("!", "1")`, not `replace("!", 1)`.

## 10. split(): string to list

**Task:** take each word out of a sentence. Four words means four values. Storing them back in one string would just be the sentence again; four separate variables does not scale. One variable holding many values, with no key/value pairs needed, is a **list**. `split()` does exactly this.

```python
text2 = "Hello how are you"
word_list1 = text2.split()
print(word_list1)        # ['Hello', 'how', 'are', 'you']
print(type(word_list1))  # <class 'list'>
```

By default `split()` splits on whitespace (and removes it), so no word contains a space. You can pass a different separator, as a string:

```python
text3 = "apple, banana,cherry, mango"
print(text3.split(","))     # ['apple', ' banana', 'cherry', ' mango']   spaces kept
print(text3.split(", "))    # ['apple', 'banana,cherry', 'mango']        only ", " splits
```

The separator is matched **exactly**. `", "` (comma then space) is one separator, so `"banana,cherry"` with no space is not split. `split()` takes one separator string, not a list of them; splitting on several different separators at once needs other tools (for example regular expressions), which come later.

## 11. join(): list to string

`join()` is the reverse of `split()`: it stitches the **strings** in a list into one string. You write the separator first, then call `join()` on it with the list:

```python
word_list1 = ["Hello", "how", "are", "you"]
sentence = " ".join(word_list1)
print(sentence)                   # Hello how are you
print(",".join(word_list1))       # Hello,how,are,you
print(", ".join(word_list1))      # Hello, how, are, you
print("-".join(["2026", "09", "27"]))   # 2026-09-27
```

How it works: take `"Hello"`, add the separator, take `"how"`, add the separator, ... and at `"you"`, see that it is the last element and stop. The separator goes **only between** elements, never before the first or after the last.

`join()` only accepts strings:

```python
word_list3 = [1, 2, 3, "Hello"]
try:
    print(" ".join(word_list3))
except TypeError as e:
    print("TypeError:", e)   # TypeError: sequence item 0: expected str instance, int found
```

"Instance" here roughly means "a value of type" (it becomes clearer with classes and objects). Converting each number with `str()` first fixes it; doing that for every item is easiest with a loop or comprehension:

```python
word_list3 = [1, 2, 3, "Hello"]
print(" ".join(str(item) for item in word_list3))   # 1 2 3 Hello
```

## 12. String formatting: concatenation, print, f-strings, format()

**Task:** store `"2 x 3 = 6"` in a variable, built from variables, so it changes when the values change.

```python
table_of = 2
multiplied_by = 3
answer = table_of * multiplied_by
```

### Option 1: concatenation with str()

```python
table_of = 2
multiplied_by = 3
answer = table_of * multiplied_by

string_representation = str(table_of) + " x " + str(multiplied_by) + " = " + str(answer)
print(string_representation)    # 2 x 3 = 6
```

It works and it is dynamic, but you must convert every number with `str()` (`int + str` is a `TypeError`) and track every space yourself.

### Option 2: print with commas (display only)

```python
table_of = 2
multiplied_by = 3
answer = table_of * multiplied_by

print(table_of, "x", multiplied_by, "=", answer)    # 2 x 3 = 6
```

`print()` adds the spaces and accepts numbers directly. But nothing is **stored**: the text only appears in the terminal. If a front-end developer needs that text for a website, there is no variable to hand over. Use `print` for checking things yourself; build a string when the text must be used elsewhere.

### Option 3: f-strings (recommended)

Put `f` before the quotes, then write variables inside `{}`. Python evaluates each `{}`, converts it to a string and puts it in place. (Available from Python 3.6.)

```python
table_of = 2
multiplied_by = 3
answer = table_of * multiplied_by

string_representation = f"{table_of} x {multiplied_by} = {answer}"
print(string_representation)    # 2 x 3 = 6

string_representation2 = f"Hello, how are you?"   # no {} is fine too
print(string_representation2)   # Hello, how are you?
```

How to write one when you are starting out:

1. Write the exact output you want as a normal string: `"2 x 3 = 6"`.
2. Put `f` in front: `f"2 x 3 = 6"`.
3. Replace each value that should change with `{variable}`: `f"{table_of} x {multiplied_by} = {answer}"`.

Everything else (spaces, `x`, `=`) is written literally. The `x` is just a character for display; the actual multiplication is `*`. An f-string is still an ordinary `str`; it is just a more convenient way to build one. You can also put expressions inside the braces: `f"{table_of * multiplied_by}"`.

### Option 4: str.format() (older style)

Write a normal string with empty `{}` placeholders and fill them in order with `.format()`:

```python
table_of = 2
multiplied_by = 3
answer = table_of * multiplied_by

string_representation3 = "{} x {} = {}".format(table_of, multiplied_by, answer)
print(string_representation3)   # 2 x 3 = 6
```

You will meet `format()` in older code and some frameworks. For new code, f-strings are shorter and easier to read.

## 13. Assignment: isalpha(), isdigit(), isalnum(), isspace()

These four methods check **what kind of characters** a string contains and return a boolean. They return `True` only if the string is non-empty and **every** character passes.

| Method | `True` when every character is... |
| --- | --- |
| `isalpha()` | a letter |
| `isdigit()` | a digit |
| `isalnum()` | a letter or a digit |
| `isspace()` | whitespace (space, tab, newline) |

```python
print("Data".isalpha())       # True
print("Data Science".isalpha())  # False   the space is not a letter
print("2026".isdigit())       # True
print("20.5".isdigit())       # False   "." is not a digit
print("-5".isdigit())         # False   "-" is not a digit
print("Python3".isalnum())    # True
print("Python 3".isalnum())   # False   space
print("   ".isspace())        # True
print("".isspace())           # False   empty string
print("".isalpha())           # False   empty string
```

A common use is validating `input()` before typecasting ([Day 2](python-day-2-assignment-identity-input-typecasting.md#12-typecasting)):

```python
age_text = "25"    # imagine this came from input()
if age_text.isdigit():
    age = int(age_text)
    print(f"Next year you will be {age + 1}")   # Next year you will be 26
else:
    print("Please enter a whole number")
```

## 14. String method cheat sheet

Every method returns a **new** value; the original string never changes.

| Method / operator | Returns | Example | Result |
| --- | --- | --- | --- |
| `len(s)` | int | `len("Data")` | `4` |
| `s[i]`, `s[a:b:c]` | str | `"Data"[::-1]` | `'ataD'` |
| `+`, `*` | str | `"ab" * 2` | `'abab'` |
| `in`, `not in` | bool | `"at" in "Data"` | `True` |
| `lower()` / `upper()` | str | `"Data".upper()` | `'DATA'` |
| `capitalize()` | str | `"data science".capitalize()` | `'Data science'` |
| `title()` | str | `"data science".title()` | `'Data Science'` |
| `count(x)` | int | `"banana".count("a")` | `3` |
| `find(x)` | int (-1 if missing) | `"banana".find("n")` | `2` |
| `startswith(x)` / `endswith(x)` | bool | `"data.csv".endswith(".csv")` | `True` |
| `strip()` / `lstrip()` / `rstrip()` | str | `"  hi  ".strip()` | `'hi'` |
| `replace(old, new)` | str | `"a-b".replace("-", "")` | `'ab'` |
| `split(sep)` | list | `"a b".split()` | `['a', 'b']` |
| `sep.join(list)` | str | `"-".join(["a", "b"])` | `'a-b'` |
| `isalpha()` / `isdigit()` / `isalnum()` / `isspace()` | bool | `"42".isdigit()` | `True` |

There are many more string methods. You do not need all of them now; look them up when a problem needs one.

---

## 15. Why loops? 50 lines vs 2 lines

Write the multiplication table of 2 without a loop. Each line repeats the same code; only one value changes:

```python
table_of = 2

multiplied_by = 1
answer = table_of * multiplied_by
print(f"{table_of} x {multiplied_by} = {answer}")

multiplied_by += 1
answer = table_of * multiplied_by
print(f"{table_of} x {multiplied_by} = {answer}")

multiplied_by += 1
answer = table_of * multiplied_by
print(f"{table_of} x {multiplied_by} = {answer}")

# ... copy the same three lines 7 more times to reach 2 x 10
```

Up to `2 x 10` this is around 50 lines for one small table. The same result with a loop:

```python
for multiplied_by in range(1, 11):
    print(f"2 x {multiplied_by} = {2 * multiplied_by}")
```

```
2 x 1 = 2
2 x 2 = 4
...
2 x 10 = 20
```

Two lines, nothing lost. That is the power of a loop.

**Loop:** executes a block of code **repeatedly** (what to run) **until a condition is met** (when to stop).

Loops are the second part of **control flow**; `if` / `elif` / `else` was the first ([Day 3](python-day-3-notebooks-keywords-strings-if-else.md#9-what-is-control-flow)).

## 16. for loop vs while loop

Python has two loops. A good programmer can solve most problems with either; the difference is whether you know **in advance** when to stop.

| | `for` loop | `while` loop |
| --- | --- | --- |
| Stop condition | known at the start: go through these values | a condition that is checked each time |
| Example | "Bring me 4 glasses of water." | "Keep bringing water until everyone is satisfied." |
| Another | "Read chapters 1 to 10." | "Keep learning until you get a job." |
| Writing it | easier | needs more care (you control when it ends) |

Any `for` loop can be rewritten as a `while` loop, but not every `while` loop can be a `for` loop, because sometimes you do not know the number of repetitions in advance. In practice, use `for` when you are going through a known collection or range, and `while` when you are waiting for a condition. This class covered `for`; `while` syntax is next class (preview in section 24).

## 17. What is a sequence?

A `for` loop takes values from an **iterable**, something Python can hand out one value at a time. In class this was called a **sequence**:

- string (one character at a time)
- list, tuple
- set, dictionary (dictionary: one key at a time)
- `range()` (section 20)

Strictly, Python calls only ordered, indexable types "sequences" (`str`, `list`, `tuple`, `range`); sets and dictionaries are iterable but not sequences. All of them work in a `for` loop.

**Iteration** just means going through items one by one: book A, then book B, then book C. Each pass through the loop is one iteration.

## 18. The for loop: syntax and a full dry run

```text
for i in sequence:
    block of code: what to do with i
```

- `for` and `in` are keywords; the line ends with a **colon**.
- `i` is an ordinary **variable name**. It can be anything (`glass`, `number`, `word`); `i` is just a habit.
- The loop has "one hand": it holds **one value at a time** from the sequence in `i`, never the whole sequence.

**Task:** multiply each number in `[1, 2, 3]` by itself.

```python
for i in [1, 2, 3]:
    print(i * i)
```

```
1
4
9
```

**Dry run:**

1. Are there values left in `[1, 2, 3]`? Yes. Take the first: `i = 1`.
2. Go inside the block: `print(1 * 1)` prints `1`. No more lines in the block, so go back to the `for` line.
3. Values left? Yes. Take the next: `i = 2` (it no longer holds 1). Print `4`. Back to `for`.
4. Values left? Yes. `i = 3`. Print `9`. Back to `for`.
5. Values left? **No.** Do not go inside again. The loop is finished; Python continues with whatever comes after it.

## 19. The loop body: indentation, before and after the loop

As with `if`, **indentation** defines the block ([Day 3](python-day-3-notebooks-keywords-strings-if-else.md#indentation)). Every indented line under `for` repeats; the first line back at the outer level runs once, after the loop. (No curly braces as in Java or C++.)

```python
print("Before loop")
for glass in [1, 2, 3, 4]:
    print(f"Pouring water in glass number {glass}")
    print(f"{glass} x 5 = {glass * 5}")
print("After loop")
```

```
Before loop
Pouring water in glass number 1
1 x 5 = 5
Pouring water in glass number 2
2 x 5 = 10
Pouring water in glass number 3
3 x 5 = 15
Pouring water in glass number 4
4 x 5 = 20
After loop
```

- Lines 2 to 4 are the whole `for` statement; lines 3 and 4 are the block that **repeats**, 4 times, because there are 4 values.
- "Before loop" and "After loop" run once each. Control goes **into** the loop, repeats, and comes back **out** to the normal flow.

A list can hold any values, so the loop works on strings too, and on a string itself:

```python
for item in ["data", "science", "AI"]:
    print(f"Pouring water in glass {item}")

for ch in "Data":
    print(ch)
```

```
Pouring water in glass data
Pouring water in glass science
Pouring water in glass AI
D
a
t
a
```

## 20. range()

Writing `[1, 2, 3, ..., 1000]` by hand is not practical. `range()` generates the numbers for you.

**Syntax:** `range(start, end, step)`, the same rules as slicing:

- `start` is **included** (default `0`).
- `end` is **excluded**.
- `step` defaults to `1`.

```python
print(range(0, 10))          # range(0, 10)   not a list
print(type(range(0, 10)))    # <class 'range'>
print(list(range(0, 10)))    # [0, 1, 2, 3, 4, 5, 6, 7, 8, 9]
print(list(range(10)))       # [0, 1, 2, 3, 4, 5, 6, 7, 8, 9]   start defaults to 0
print(list(range(1, 11)))    # [1, 2, 3, 4, 5, 6, 7, 8, 9, 10]
print(list(range(2, 11, 2))) # [2, 4, 6, 8, 10]
print(list(range(1, 6, 2))) # [1, 3, 5]
print(list(range(10, 0, -1)))   # [10, 9, 8, 7, 6, 5, 4, 3, 2, 1]
print(list(range(-10, 0, 2)))   # [-10, -8, -6, -4, -2]
```

- `range(0, 10)` gives 0 to **9**: 10 is the end, and the end is excluded.
- A `range` is its **own type**, not a list. It holds the rule for producing the numbers and gives them one at a time. `list()` does not create the values; it only shows them in a familiar format. (`range` is an object; objects come later with classes.)
- Because a `range` gives values one at a time, a `for` loop can use it directly.
- Dry run of `range(2, 11, 2)`: 2, then 2 + 2 = 4, 6, 8, 10, then 12, but 12 is past the end (11), so stop. Result: 2, 4, 6, 8, 10.

## 21. for loop with range(): multiplication tables

With a list (works, but you must type every number):

```python
table_of = 2
for i in [1, 2, 3, 4, 5, 6, 7, 8, 9, 10]:
    print(f"{table_of} x {i} = {table_of * i}")
```

With `range()` (same output; to include 10, the end is 11):

```python
table_of = 2
for i in range(1, 11):
    print(f"{table_of} x {i} = {table_of * i}")
```

Without the f-string, the same line written with commas:

```python
table_of = 2
for i in range(1, 11):
    print(table_of, "x", i, "=", table_of * i)
```

**Tables for several numbers:** loop over the table numbers too. A loop inside a loop is a **nested loop**: for each `table_of`, the inner loop runs completely.

```python
for table_of in range(2, 11, 2):        # 2, 4, 6, 8, 10
    print(f"Table of {table_of}")
    for i in range(1, 6):               # 1 to 5
        print(f"{table_of} x {i} = {table_of * i}")
```

```
Table of 2
2 x 1 = 2
2 x 2 = 4
...
Table of 10
...
10 x 5 = 50
```

Change `range(2, 11, 2)` to `range(1, 100)` and Python prints 99 tables in a moment: something you could never write by hand.

## 22. Exercise: table of 2 for 1, 2, 4, 6, 8, 10

**Task:** print the table of 2 for the multipliers 1, 2, 4, 6, 8, 10 only. Use `range()` (not a hand-written list), and put all the logic inside loops.

`range(2, 11, 2)` gives 2, 4, 6, 8, 10, but 1 is not on that step pattern, so it needs separate handling.

### Method 1: two loops

```python
table_of = 2
for i in range(1, 2):          # just 1
    print(f"{table_of} x {i} = {table_of * i}")
for i in range(2, 11, 2):      # 2, 4, 6, 8, 10
    print(f"{table_of} x {i} = {table_of * i}")
```

It works, but needs two loops.

### Method 2: one loop with a condition

Go through 1 to 10 and print only when `i` is 1 **or** `i` is even:

```python
table_of = 2
for i in range(1, 11):
    if i == 1 or i % 2 == 0:
        print(f"{table_of} x {i} = {table_of * i}")
```

```
2 x 1 = 2
2 x 2 = 4
2 x 4 = 8
2 x 6 = 12
2 x 8 = 16
2 x 10 = 20
```

**Dry run:**

| `i` | `i == 1` | `i % 2 == 0` | `or` | Prints? |
| --- | --- | --- | --- | --- |
| 1 | True | False | True | 2 x 1 = 2 |
| 2 | False | True (2 % 2 = 0) | True | 2 x 2 = 4 |
| 3 | False | False (3 % 2 = 1) | False | no |
| 4 | False | True | True | 2 x 4 = 8 |
| 5 | False | False | False | no |
| ... | | | | |
| 10 | False | True | True | 2 x 10 = 20 |

**Even and odd with `%`:** `%` gives the remainder ([Day 1](python-day-1-variables-memory-operators.md)). A number is **even** when `n % 2 == 0` (divides by 2 exactly) and **odd** when `n % 2 != 0`. This trick appears constantly in coding interviews and competitive programming.

## 23. Even and odd numbers

Keep the limit in a variable, so changing one value changes the whole program:

```python
n = 10
for i in range(1, n + 1):
    if i % 2 == 0:
        print(f"{i} is even")
    else:
        print(f"{i} is odd")
```

```
1 is odd
2 is even
3 is odd
...
10 is even
```

### Storing instead of printing

A developer often cares more about having the results than how each line looks. Collect them in two lists with `append()` ([Day 4](python-day-4-lists-dictionaries-sets-tuples.md#7-append-add-at-the-end)), then print once at the end:

```python
n = 20
even_numbers = []
odd_numbers = []

for i in range(1, n + 1):
    if i % 2 == 0:
        even_numbers.append(i)
    else:
        odd_numbers.append(i)

print("Even numbers:", even_numbers)
print("Odd numbers:", odd_numbers)
```

```
Even numbers: [2, 4, 6, 8, 10, 12, 14, 16, 18, 20]
Odd numbers: [1, 3, 5, 7, 9, 11, 13, 15, 17, 19]
```

Nothing here is new: a list, `append()`, `range()`, `if` / `else` and `%`. If a line is unclear, dry run it with `n = 5` on paper.

`range()` can start below zero, too:

```python
print(list(range(-10, 1, 2)))   # [-10, -8, -6, -4, -2, 0]
```

## 24. while loop (preview)

The `while` loop syntax is next class. As a preview, it repeats **as long as** its condition is `True`, and you must change something inside the loop so the condition eventually becomes `False`:

```python
glasses_poured = 0
while glasses_poured < 4:
    glasses_poured += 1
    print(f"Pouring glass {glasses_poured}")
print("Everyone has water")
```

```
Pouring glass 1
Pouring glass 2
Pouring glass 3
Pouring glass 4
Everyone has water
```

If you forgot `glasses_poured += 1`, the condition would stay `True` forever: an **infinite loop**. (Stop a runaway program with Ctrl + C in the terminal, or the stop button in a notebook.)

## 25. Dry runs: the skill to practise

- A **dry run** is not running code in VS Code. It means tracing the code yourself, with pen and paper at first: what is the value of `i` now? What will Python do next?
- Goal: when you see a four-line loop, the dry run should happen in your head, fast. That only comes from practice.
- The hardest part of programming is **thinking**, not typing code. Logic comes from dry runs.
- No formal assignment this time: the assignment is to revise and dry run every loop from this class. If you want more problems, ask ChatGPT or Claude for beginner `for` loop exercises.

## 26. Real-world applications

| Concept | Where it is used |
| --- | --- |
| `strip()`, `lower()`, `replace()` | Cleaning text before analysis: user input, survey answers, scraped web data. The first step of most NLP pipelines. |
| `lower()` before comparing | Case-insensitive search and login usernames: `"Asha"` and `"asha"` should match. |
| `in` / `not in` | Keyword filters ("does this review mention 'refund'?"), spam detection, checking whether a value is in an allowed list. |
| `count()` | Word frequency, counting a character or keyword in a document. |
| `find()`, `startswith()`, `endswith()` | Checking file types (`.csv`, `.json`), URLs (`https://`), ID prefixes, locating a tag inside text. |
| `split()` | Breaking a sentence into words (tokenising), reading comma-separated values, splitting a full name into first and last. |
| `join()` | Building a CSV line, a file path, a sentence from tokens, a SQL column list. |
| f-strings | Log messages, report lines, labels on charts, file names like `f"report_{date}.csv"`, and **prompts for LLMs** built from variables. |
| `isdigit()` and friends | Validating form input (phone numbers, PIN codes, ages) before converting with `int()`. |
| `for` loops | Processing every row of a dataset, every file in a folder, every image in a batch; training a model for N epochs. |
| `range()` | Repeating something N times, generating indexes, pagination (page 1 to N). |
| `n % 2 == 0` | Even/odd checks, alternating row colours, splitting data into groups. |

## 27. Important interview questions

**1. Is a string mutable? What happens when you call `name.upper()`?**
Strings are immutable. `upper()` returns a **new** string; `name` is unchanged unless you assign the result back.

**2. How do you reverse a string?**
`s[::-1]`: blank start, blank end, step -1.

```python
s = "Python"
print(s[::-1])               # nohtyP
print(s == s[::-1])          # False
print("madam" == "madam"[::-1])   # True   a palindrome check
```

**3. What is the difference between `find()` and `index()`?**
Both return the index of the first match. If the substring is missing, `find()` returns `-1`; `index()` raises `ValueError`.

```python
print("banana".find("n"))    # 2
print("banana".index("n"))   # 2
print("banana".find("z"))    # -1
try:
    "banana".index("z")
except ValueError as e:
    print("ValueError:", e)  # ValueError: substring not found
```

**4. What is the difference between `in` and `is`?**
`in` is membership (is this value inside that collection or string?). `is` is identity (are these the same object in memory?).

**5. What is the difference between `capitalize()` and `title()`?**
`capitalize()` uppercases only the first character of the whole string; `title()` uppercases the first letter of every word.

**6. What do `split()` and `join()` return? Can `join()` join numbers?**
`split()` returns a list of strings; `join()` returns one string. `join()` needs every element to be a string, so numbers must be converted first: `" ".join(str(x) for x in nums)`.

**7. Why use an f-string instead of `+` concatenation?**
No manual `str()` conversion, no `TypeError` from `int + str`, fewer mistakes with spaces, and easier to read. f-strings also accept expressions: `f"{a * b}"`.

**8. What is the difference between `print(a, b)` and building a string?**
`print` only displays text in the terminal; nothing is stored. A string (for example an f-string) is a value you can store, return, save or send elsewhere.

**9. Count how many vowels are in a string.** (Combines a loop, `lower()` and `in`.)

```python
text = "Ultimate Data Science"
vowel_count = 0
for ch in text.lower():
    if ch in "aeiou":
        vowel_count += 1
print(vowel_count)   # 9
```

**10. What does `range(2, 11, 2)` produce? What about `range(5)`?**
`2, 4, 6, 8, 10` (11 is excluded). `range(5)` is `0, 1, 2, 3, 4`.

**11. Is `range()` a list?**
No. It is its own type, `range`, which produces numbers one at a time without storing them all in memory. `list(range(...))` shows them as a list.

**12. What is the difference between a `for` loop and a `while` loop?**
`for` goes through a known sequence or range, so the number of repetitions is fixed by the data. `while` repeats as long as a condition is true, useful when you do not know in advance how many times to repeat. A `while` loop can do anything a `for` loop can, but you must make sure it ends.

**13. How do you check if a number is even or odd?**
`n % 2 == 0` is even; otherwise it is odd.

**14. Print the even numbers from 1 to 20 in two different ways.**

```python
for i in range(2, 21, 2):
    print(i, end=" ")
print()

for i in range(1, 21):
    if i % 2 == 0:
        print(i, end=" ")
print()
```

```
2 4 6 8 10 12 14 16 18 20 
2 4 6 8 10 12 14 16 18 20 
```

(`end=" "` makes `print` end with a space instead of a new line.)

**15. Count words in a sentence and find the longest word.**

```python
sentence = "Python makes data science practical"
words = sentence.split()
print(len(words))            # 5

longest = ""
for word in words:
    if len(word) > len(longest):
        longest = word
print(longest)               # practical
```

## 28. Q&A highlights

**"I am confused by f-strings."** Build them in steps. Suppose `a = 2`, `b = 1`, `answer = a * b`. First write the exact text you want, with no variables: `"2 x 1 = 2"`. Then add `f` in front. Then replace each value that should change with its variable in braces: `f"{a} x {b} = {answer}"`. The `x` is only a display character; the multiplication already happened in `answer = a * b`. Dry run each step before running.

**Deleting a dictionary key gives `KeyError`.** `103` (an `int`) and `"103"` (a `str`) are **different keys**. `del students[103]` fails if the key was stored as `"103"`, and the other way round. Before deleting, `print(students)` and check how the key looks (quotes or no quotes). Also, cells in a notebook can run in a different order from top to bottom, so the dictionary may not be in the state you expect; re-run the cells in order.

```python
students = {101: "Asha", "103": "Ravi"}
print(103 in students)     # False   the key is the string "103"
print("103" in students)   # True
del students["103"]
print(students)            # {101: 'Asha'}
```

**What does "dry run" mean? Running the code to test it?** No. A dry run is tracing the code yourself, on paper or in your head, step by step.

**What is the hardest thing about programming?** Thinking through the logic, not writing the code.

**Are these topics enough for interviews?** They are the foundation; interviews will not even ask most of it directly, but everything later is built on it.

**`x` vs `*`:** in Python, multiplication is `*`. An `x` inside a string is just text so the output looks like a calculator.

**Energy and consistency:** focus on the goal rather than on how energetic you feel; commitment is what keeps you going. But never sacrifice health: if you are unwell, rest instead of attending with half your attention.

---

## 29. Key takeaways

1. A string is a sequence of characters, so `len()`, indexing, slicing and `[::-1]` work exactly as on lists. A space is a character.
2. `+` joins and `*` repeats strings, but nothing changes until you assign. New variable keeps the original; reassigning loses it.
3. `in` / `not in` check whether a substring (or value) is present and return a boolean. They are case-sensitive.
4. `lower()`, `upper()`, `capitalize()` and `title()` return new strings. Normalise case with `lower()` before counting or comparing.
5. `count(x)` counts occurrences. `find(x)` returns the first index, or **-1** when not found.
6. `startswith()` / `endswith()` check the beginning and end of a string.
7. `strip()` cleans the ends; `replace(old, new)` swaps every match, and `replace(x, "")` removes it.
8. `split()` turns a string into a list (whitespace by default; the separator is matched exactly). `sep.join(list)` turns a list of **strings** into one string, with `sep` only between items.
9. Prefer **f-strings**: `f"{a} x {b} = {a * b}"`. `print(a, b)` only displays; an f-string creates a value you can store and pass on.
10. `isalpha()`, `isdigit()`, `isalnum()`, `isspace()` check every character; useful for validating input.
11. A loop runs a block of code repeatedly until a condition is met. `for` loops over a known sequence; `while` repeats while a condition is true.
12. `for i in sequence:` takes one value at a time into `i`; the indented block repeats for each value, then the program continues after the loop.
13. `range(start, end, step)`: start included, end excluded, step default 1. It is its own type, not a list.
14. `n % 2 == 0` means even. Combine `for`, `range()`, `if` and `append()` to filter and collect values.
15. Dry run every loop until you can trace it in your head.

**Before the next class (Wednesday, 30 Sep 2026):** revise the string methods and do the `isalpha()` / `isdigit()` / `isalnum()` / `isspace()` assignment, then dry run every `for` loop from this class on paper. Try each list-vs-dictionary practice problem both ways. Next class: the `while` loop, then **functions**.
