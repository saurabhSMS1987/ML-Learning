# Python Day 4: Lists, Dictionaries, Sets and Tuples

> Study notes from the DS and AI Bootcamp, Python Day 4 class (26 Sep 2026). Follows [Day 3: Notebooks in VS Code, Keywords, String strip Methods and if / elif / else](python-day-3-notebooks-keywords-strings-if-else.md).

## Overview

This class introduced Python's **non-primitive** (collection) data types: **lists** (storing, indexing, `len()`, `append()`, `pop()`, `remove()`, `insert()`, modifying values, slicing with steps, nested lists), **dictionaries** (key/value pairs, unique keys, `get()`, `keys()` / `values()` / `items()`, adding, updating and removing), **sets** (unique values only) and **tuples** (data that cannot change). Most of the time went on lists and slicing, because the same ideas come back in strings, NumPy and Pandas.

The agenda also listed "string operations part 2" and loops; both move to the next class.

Topics already covered in earlier notes are not repeated; where this class extends one, the notes link back. Every code block is self-contained: you can paste it into its own notebook cell and run it.

## Contents

1. [Recap and agenda](#1-recap-and-agenda)
2. [Primitive vs non-primitive data types](#2-primitive-vs-non-primitive-data-types)
3. [Why lists? One variable, many values](#3-why-lists-one-variable-many-values)
4. [Creating a list](#4-creating-a-list)
5. [List indexing: positive and negative](#5-list-indexing-positive-and-negative)
6. [type() and len() with lists](#6-type-and-len-with-lists)
7. [append(): add at the end](#7-append-add-at-the-end)
8. [pop() and remove(): taking values out](#8-pop-and-remove-taking-values-out)
9. [insert(): add in between](#9-insert-add-in-between)
10. [Modifying a value in a list](#10-modifying-a-value-in-a-list)
11. [Slicing a list](#11-slicing-a-list)
12. [Steps in slicing (and reversing a list)](#12-steps-in-slicing-and-reversing-a-list)
13. [Nested lists](#13-nested-lists)
14. [What is a dictionary?](#14-what-is-a-dictionary)
15. [Creating a dictionary: keys must be unique](#15-creating-a-dictionary-keys-must-be-unique)
16. [Reading values: square brackets vs get()](#16-reading-values-square-brackets-vs-get)
17. [keys(), values() and items()](#17-keys-values-and-items)
18. [Adding, updating and removing entries](#18-adding-updating-and-removing-entries)
19. [Assignment: student register](#19-assignment-student-register)
20. [What is a set?](#20-what-is-a-set)
21. [What is a tuple?](#21-what-is-a-tuple)
22. [Method cheat sheet](#22-method-cheat-sheet)
23. [List comprehension (preview)](#23-list-comprehension-preview)
24. [Q&A highlights](#24-qa-highlights)
25. [Key takeaways](#25-key-takeaways)

---

## 1. Recap and agenda

Everything so far, by topic:

- **Variables**: names that point to data in memory.
- **Data types**: the type (format) of the data a variable refers to in RAM: `int`, `float`, `bool`, `str`.
- **Basic string operations**: concatenation, `strip()`, `lstrip()`, `rstrip()` ([Day 3](python-day-3-notebooks-keywords-strings-if-else.md#7-strip-lstrip-and-rstrip)).
- **Operators** ([Day 1](python-day-1-variables-memory-operators.md), [Day 2](python-day-2-assignment-identity-input-typecasting.md)).
- **Conditional statements** (`if` / `elif` / `else`), the first part of control flow ([Day 3](python-day-3-notebooks-keywords-strings-if-else.md#9-what-is-control-flow)).

Agenda for this class: primitive vs non-primitive data types, string operations part 2, loops. The first took the whole class. String slicing will be quick next time, since it works exactly like list slicing (section 11).

Advice from the start of class:

- **New joiners:** watch all previous recordings first (at 2x if needed), otherwise you will feel lost in live classes.
- **Notes:** do not worry about writing notes during class. Notes you write *after* understanding something, for example when revising for an interview, are the ones that help.
- **Assignments are for you,** not for the instructor. Note down what you know today and compare in 6 months.

## 2. Primitive vs non-primitive data types

| | Primitive | Non-primitive (complex) |
| --- | --- | --- |
| Holds | one value at a time | many values |
| Examples | `int`, `float`, `bool` | `str`, `list`, `tuple`, `set`, `dict` |

- `str` is a **sequence type**: a sequence of characters. Because it holds more than one value, it counts as non-primitive.
- The non-primitive types covered in this course: string, **list**, **tuple**, **set**, **dictionary** (Python has others, such as enums, but these are the main ones).
- These terms come from languages like C++ and Java. Python does not officially use them (in Python every value, even `5`, is an object), and no one will ask "what is a primitive data type?" in an AI engineering interview. They are a handy way to group things. A more Python-like name for the second group is **collection** or **container** types.

**What is a data type?** (asked in class as an interview question): it defines the type, or format, of the data a variable refers to in memory, which also decides its size and what you can do with it.

## 3. Why lists? One variable, many values

To store marks for students so far, you would write one variable per student:

```python
student_1_marks = 80
student_2_marks = 90
student_3_marks = 100
```

For 1,000 students that is 1,000 variables, before writing any logic at all. A variable of type `int`, `float` or `bool` holds only one value. We need one variable that holds **many** values. That data type is the **list**.

## 4. Creating a list

**Syntax:** square brackets, values separated by commas.

```python
student_marks = [80, 90, 100]
dummy = [80, 80.9, "Data"]      # mixed types are allowed
print(student_marks)            # [80, 90, 100]
print(dummy)                    # [80, 80.9, 'Data']
```

- The square brackets are the syntax for a list; that is simply how Python's developers defined it.
- A list keeps its values **in order** and allows **duplicates**.
- A list can hold values of **different types** in the same list. That is why the second one is called `dummy`: it no longer looks like marks.

**List vs array:** Java and C++ have **arrays**, which hold only one data type (all ints, say). Python's built-in type is called a **list**, not an array, so do not call it an array. Arrays come later with NumPy.

### A list as a record

Mixed types make a list useful for keeping everything about one thing together:

```python
patient_1 = ["Asha", 101, 98.6, "+91 98765 43210"]    # name, id, temperature, phone
patient_2 = ["Ravi", 102, 99.1, "+91 91234 56789"]
print(patient_1[2])    # 98.6
```

Instead of `patient_1_name`, `patient_1_id`, `patient_1_temp`, `patient_1_phone` and so on, there is one variable per patient. (Section 14 shows why a dictionary is even better for this.)

## 5. List indexing: positive and negative

Each value in a list has a position called its **index**. Say "index", not "position".

```text
a =    [ v1,  v2,  v3,  v4,  v5 ]
         0    1    2    3    4      left to right: starts at 0
        -5   -4   -3   -2   -1      right to left: starts at -1
```

- **Left to right**, indexes start at **0**. Programming languages do not waste a number, so the first value is index 0 and the last is "length minus 1".
- **Right to left**, indexes start at **-1** (not 0) and go -2, -3, ...
- An index that does not exist (such as 10 in a 4-item list) is an error: `IndexError: list index out of range`.

**Access a value:** variable name, then the index in square brackets.

```python
student_info = ["abhinandan", 101, "Data science", "3.0"]
print(student_info[0])     # abhinandan
print(student_info[3])     # 3.0
print(student_info[-1])    # 3.0
print(student_info[-2])    # Data science
```

### Why negative indexes exist

"Give me the first student" is `student_names[0]`. "Give me the second" is `student_names[1]`. But "give me the second-to-last student"? Going left to right you do not know where the list ends, so you would first have to count it. With negative indexes you jump straight there: `student_names[-2]`. Nothing in programming exists just because a developer felt like it; each feature solves a problem.

## 6. type() and len() with lists

```python
student_info = ["abhinandan", 101, "Data science", "3.0"]
print(type(student_info))       # <class 'list'>
print(type(student_info[0]))    # <class 'str'>
print(type(student_info[1]))    # <class 'int'>
print(len(student_info))        # 4
```

- `type(value)` gives the data type of the whole list, or of one value inside it.
- `len(value)` gives the **size**: how many items there are. It works on anything that is a sequence or countable (lists, strings, and so on), not on a single number.
- **Counting starts from 1**, positions start from 0. A list of 5 values has `len` 5 and its last index is 4.

In a notebook, a bare `student_info` on the last line of a cell displays the value too ([Day 3, section 4](python-day-3-notebooks-keywords-strings-if-else.md#a-notebook-displays-the-last-line-for-you)); in a `.py` file use `print()`.

### Three ways to get the last value

```python
student_info = ["abhinandan", 101, "Data science", "3.0"]

print(student_info[-1])                    # 1. negative index
print(student_info[3])                     # 2. positive index (you counted)

target_index = len(student_info) - 1       # 3. length minus 1
print(student_info[target_index])
```

All three print `3.0`. For "second-to-last" the third way becomes `len(a) - 2`. In a class of 100 students, `len` is 100, the last index is 99 (`100 - 1`), the second-to-last is 98 (`100 - 2`).

The third way is correct but has one extra step: count the size first. If you can solve it with one step fewer, prefer that; interviewers notice.

## 7. append(): add at the end

So far the list is fixed: we can store and read, but a class does not always have 30 students. Lists have **methods** (like `strip()` for strings) to change them.

`list.append(value)` adds **one value at the end** of the list. You pass a value (or a variable), not an index.

```python
student_info = ["abhinandan", 101, "Data science", "3.0"]

student_info.append("phone-number")
print(student_info)
# ['abhinandan', 101, 'Data science', '3.0', 'phone-number']

student_info.append("phone-number")   # the same value again
print(student_info)
# ['abhinandan', 101, 'Data science', '3.0', 'phone-number', 'phone-number']
```

Lists allow duplicates; Python does not care whether the value is already there. It just does the job you asked for.

Methods belong to their data type: an `int` has no `append`, so `append` only works on lists.

## 8. pop() and remove(): taking values out

### pop(index): remove by position

```python
student_info = ["abhinandan", 101, "Data science", "3.0", "phone-number"]

removed = student_info.pop(1)     # remove the value at index 1
print(removed)                    # 101
print(student_info)               # ['abhinandan', 'Data science', '3.0', 'phone-number']

student_info.pop()                # no index: removes the last value
print(student_info)               # ['abhinandan', 'Data science', '3.0']
```

- `pop()` takes an **index** and **returns** the value it removed.
- `pop()` with **no index** removes the last value. Describe it precisely: pop removes the value at the index you give, and its **default behaviour**, when you give none, is to remove from the end.
- `append()` has no "default": adding at the end is the only thing it does.

### remove(value): remove by value

```python
student_info = ["abhinandan", 101, "Data science", "3.0", "phone-number"]

student_info.remove("3.0")
print(student_info)    # ['abhinandan', 101, 'Data science', 'phone-number']

student_info.remove("Data science")
print(student_info)    # ['abhinandan', 101, 'phone-number']
```

- `remove()` takes a **value**, not an index.
- The value must match **exactly**, including case and type: `"3.0"` (a string) is not `3.0` (a float), and `"data science"` is not `"Data science"`. A value that is not in the list raises `ValueError`.
- It removes only the **first occurrence**:

```python
a = [2, 2, 1, 2]
a.remove(2)
print(a)    # [2, 1, 2]
```

### pop vs remove

| | `pop()` | `remove()` |
| --- | --- | --- |
| You pass | an **index** | a **value** |
| Use it when | you know *where* it is ("the student at the third-to-last position") | you know *what* it is ("the student named Monal") |
| With nothing passed | removes the last item | needs a value |
| Not found | `IndexError` | `ValueError` |

## 9. insert(): add in between

**Syntax:** `list.insert(index, value)`. The value is placed **at** that index, and everything from that index onwards **shifts one place to the right**.

```python
student_info = ["abhinandan", 101, "phone-number"]
# goal: ['abhinandan', 101, 'Data science', '4.0', 'phone-number']

student_info.insert(2, "Data science")
print(student_info)    # ['abhinandan', 101, 'Data science', 'phone-number']

student_info.insert(3, "4.0")
print(student_info)    # ['abhinandan', 101, 'Data science', '4.0', 'phone-number']
```

At index 2, `'Data science'` went in and `'phone-number'` moved right to index 3.

```python
a = [1, 2]
a.insert(10, "X")      # index bigger than the list: goes at the end
print(a)               # [1, 2, 'X']

b = [0, 4, 10, 5, 4]
b.insert(-1, "X")      # negative index: lands just before that item
print(b)               # [0, 4, 10, 5, 'X', 4]
```

- An index **bigger than the list** puts the value at the end, with no error.
- A **negative** index follows the same rule: the value goes at that index and the old item shifts right, so `insert(-1, ...)` puts it just *before* the last item, never at the very end.
- Use `insert()` to put something **in between**. To add at the end, use `append()`. Pick the method that says what you mean.

## 10. Modifying a value in a list

Pick the location with its index and assign a new value, just like assigning a variable:

```python
a = [1, 2, 3, 4, 5]
a[4] = "Hello"
print(a)    # [1, 2, 3, 4, 'Hello']
```

`a[4]` on its own reads the value (5). With `=` after it, Python stores the new value at that location. Everything else stays the same.

```python
student_info = ["abhinandan", 101, "Data science", "4.0", "phone-number"]
student_info[-1] = "+1 515-67-890"
print(student_info)
# ['abhinandan', 101, 'Data science', '4.0', '+1 515-67-890']
```

Being able to change a list in place (append, pop, insert, assign) is what **mutable** means. Strings are immutable ([Day 3, section 7](python-day-3-notebooks-keywords-strings-if-else.md#a-method-does-not-change-the-variable)), and so are tuples (section 21).

## 11. Slicing a list

"Give me the first 3 students" or "the last 3 students" needs several values at once. Indexing gives one. **Slicing** gives a range. (It works the same on strings, and later in NumPy and Pandas.)

**Syntax:** `variable[start : end]`, with a **colon**.

- `start` is included.
- `end` is **excluded**. Python stops *before* it. So to include index 2, write 3: think of it as `[start_index : end_index + 1]`.

```python
students = ["student_1", "student_2", "student_3", "student_4", "student_5"]
#              0            1            2            3            4
#             -5           -4           -3           -2           -1

print(students[0:3])     # ['student_1', 'student_2', 'student_3']   first 3
print(students[0:2])     # ['student_1', 'student_2']                index 2 excluded
print(students[-3:-1])   # ['student_3', 'student_4']                -1 excluded
print(students[-3:])     # ['student_3', 'student_4', 'student_5']   last 3
```

### Slices also have a direction

By default a slice goes **left to right**. If `end` is not to the right of `start`, you get an empty list:

```python
students = ["student_1", "student_2", "student_3", "student_4", "student_5"]
print(students[-1:3])    # []   from the last item, moving right, there is nothing
print(students[-1:-3])   # []   same: -3 is to the left of -1
```

To go right to left you need a **step** (next section).

## 12. Steps in slicing (and reversing a list)

**Full syntax:** `variable[start : end : step]`

- `end` is still excluded.
- `step` defaults to `+1`: move one place to the right each time.
- A **positive** step moves left to right; `+2` jumps two places at a time.
- A **negative** step moves right to left; `-1` moves one place left each time, `-2` two.

```python
a = [1, 2, 3, 4, 5]
#    0  1  2  3  4
#   -5 -4 -3 -2 -1

print(a[0:3])       # [1, 2, 3]      a[0], a[1], a[2]
print(a[0:3:2])     # [1, 3]         a[0], then +2 -> a[2], then +2 -> past the end, stop
print(a[1:4])       # [2, 3, 4]      to include index 3, end at 4
print(a[-1:3:-1])   # [5]            start at -1, step left; index 3 (= -2) is excluded
print(a[-1:2:-1])   # [5, 4]
print(a[-1:1:-1])   # [5, 4, 3]      stop before index 1
print(a[-1:1:-2])   # [5, 3]         every second value, right to left
```

Dry run for `a[-1:3:-1]`: start at index -1 (value 5). Step -1 moves to index -2, which is the same position as index 3. Index 3 is the end and is excluded, so the result is just `[5]`.

The sign of the step is not magic: think of a number line. From -1, adding +1 moves right toward 0, and there is nothing to the right of the last item, so `students[-1:3]` is empty. Adding -1 moves left to -2, -3, and so on. Do not memorise shortcuts; picture the moves.

### Leaving start or end blank

If you leave `start` or `end` empty, Python fills it in for you: the beginning or the end of the list, **in the direction of the step**. A blank end is not "exclusive"; it means "go all the way".

```python
a = [1, 2, 3, 4, 5]
print(a[::1])       # [1, 2, 3, 4, 5]   whole list
print(a[::-1])      # [5, 4, 3, 2, 1]   whole list, reversed
print(a[-1::-1])    # [5, 4, 3, 2, 1]   same thing, written differently
print(a[2:])        # [3, 4, 5]         from index 2 to the end
print(a[:2])        # [1, 2]            from the start, up to index 2
```

Slicing always returns a **new** list, and an `end` past the end of the list is fine: `[1, 2][1:100]` gives `[2]`.

### Interview question: reverse a list

```python
a = [1, 2, 3, 4, 5]
print(a[-1:0:-1])   # [5, 4, 3, 2]       index 0 (the 1) is excluded, so this is incomplete
print(a[::-1])      # [5, 4, 3, 2, 1]    the full reverse
```

`a[::-1]` is not a special "double colon" operator: it is `start` blank, `end` blank, `step = -1`. Prefer this form and normal left-to-right indexes, because they are easier for others to read than starting from `-1`. Lists also have `a.reverse()`, which reverses the list itself in place.

## 13. Nested lists

A list can hold any value, including another list:

```python
a = [1, 2, 3, 4, [1, 2, 3]]
print(a[-1])      # [1, 2, 3]
print(a[-2])      # 4
print(a[-1][2])   # 3
```

Read `a[-1][2]` in two steps: `a[-1]` gives the inner list. Treat that as a variable, say `x = [1, 2, 3]`, then `x[2]` is `3`. So `a[-1][2]` means "index 2 of the list at index -1".

## 14. What is a dictionary?

Storing student data in lists gets messy:

```python
students = ["name_1", 80, "name_2", 90]     # names and marks mixed together

students_name = ["name_1", "name_2"]        # better: two lists...
students_marks = [80, 90]                   # ...matched by index
print(students_name[1], students_marks[1])  # name_2 90
```

The two-list version works: student 2 is index 1 in both. But every new attribute (phone, email, address, parent's name) means another list to keep in step, and if someone deletes one student's marks but not their name, every later student's marks shift by one and the data is wrong.

Think of a **register** or an Excel sheet instead: each row is one student, with a **unique ID** (a serial number, because names like "Gautam" can repeat), and the columns hold that student's attributes (name, email, phone, ...).

A **dictionary** stores data that way: a unique **key** mapped to a **value**.

```text
 key (unique ID) | value (everything about that student)
-----------------+--------------------------------------
      101        | name, phone, email, marks
      102        | name, phone, email, marks
```

Use a dictionary whenever the data has a stable structure with a unique key for each entry. Dictionaries look exactly like JSON, which you will meet everywhere.

## 15. Creating a dictionary: keys must be unique

**Syntax:** curly brackets, `key: value` pairs separated by commas: `{key_1: value_1, key_2: value_2}`.

- **Key:** must be **unique** and **immutable** (strictly, *hashable*): usually an `int` or `str`. Python computes a unique identifier (a **hash**) for each key, which it can do for ints, strings and tuples, but not for lists, dictionaries or sets, so those cannot be keys.
- **Value:** anything: `int`, `float`, `str`, `bool`, list, dictionary, set, tuple. Like the block of an `if`, there is no restriction on what goes inside.
- Values can repeat; keys cannot.
- Line breaks and indentation inside the brackets do not matter, so format it to be readable.

Two ways to shape a student record:

```python
# Value as a list
students_v1 = {
    101: ["Monal", "+1 515-67-890", "monal@example.com", 80],
    102: ["Richard", "+1 515-67-891", "richard@example.com", 85],
}

# Value as another dictionary (nested): easier to read
students_v2 = {
    101: {"name": "Monal", "phone": "+1 515-67-890", "email": "monal@example.com", "marks": [80, 90]},
    102: {"name": "Richard", "phone": "+1 515-67-891", "email": "richard@example.com", "marks": [70, 85]},
}

print(students_v1[101][0])         # Monal
print(students_v2[102]["marks"])   # [70, 85]
```

Python does not force every inner dictionary to have the same keys, but a real register should.

The example used for the rest of the dictionary sections:

```python
students = {
    101: ["Monal", "abc@gmail.com", 80],
    102: ["Richard", "abc@gmail.com", 80],
    "103": ["Rishabh", "abc@gmail.com", 80],
}
print(students)
```

- **Keys of different types are fine.** `"103"` is a string, the others are ints. Only uniqueness matters. But `"103"` and `103` are **different** keys.
- **One key, one value.** If the same key is written twice, Python keeps a single key and the later value replaces the earlier one, so you silently lose data. Never repeat a key on purpose; to change a value, assign to it (section 18).

## 16. Reading values: square brackets vs get()

**Solution 1: list-style syntax**, `dict[key]`. The key must match exactly (type and value). A key that does not exist raises `KeyError`.

```python
students = {
    101: ["Monal", "abc@gmail.com", 80],
    102: ["Richard", "abc@gmail.com", 80],
    "103": ["Rishabh", "abc@gmail.com", 80],
}
print(students[102])      # ['Richard', 'abc@gmail.com', 80]
print(students["103"])    # ['Rishabh', 'abc@gmail.com', 80]
```

**Solution 2: `get(key, default)`**

```python
students = {
    101: ["Monal", "abc@gmail.com", 80],
    102: ["Richard", "abc@gmail.com", 80],
}
print(students.get(102, "Value not present"))    # ['Richard', 'abc@gmail.com', 80]
print(students.get(105, "Value not present"))    # Value not present
print(students.get(105))                         # None
```

- `get()` returns the value if the key exists, otherwise the **second argument** (any value you like: a message, an empty list, a dummy value), or `None` if you give no second argument.
- **Why it matters:** in a `.py` file with a thousand lines after this one, a `KeyError` stops the program. `get()` never raises an error for a missing key, so the program keeps running and you get a meaningful value instead.

## 17. keys(), values() and items()

```python
students = {
    101: ["Monal", "abc@gmail.com", 80],
    102: ["Richard", "abc@gmail.com", 80],
    "103": ["Rishabh", "abc@gmail.com", 80],
}

print(students.keys())
# dict_keys([101, 102, '103'])

print(students.values())
# dict_values([['Monal', 'abc@gmail.com', 80], ['Richard', 'abc@gmail.com', 80], ['Rishabh', 'abc@gmail.com', 80]])

print(students.items())
# dict_items([(101, ['Monal', 'abc@gmail.com', 80]), (102, ['Richard', 'abc@gmail.com', 80]), ('103', ['Rishabh', 'abc@gmail.com', 80])])

print(list(students.keys()))
# [101, 102, '103']
```

| Method | Gives you |
| --- | --- |
| `.keys()` | all the keys |
| `.values()` | all the values |
| `.items()` | all `(key, value)` pairs |

- They look like lists but are **not** lists: their types are `dict_keys`, `dict_values` and `dict_items`, special types that belong to dictionaries. Typecast with `list()` to get a familiar list.
- Their real use comes with **loops** (next class), for example going through every student.
- Dictionaries remember the order in which keys were added.

## 18. Adding, updating and removing entries

### Add or update: `dict[key] = value`

```python
students = {
    101: ["Monal", "abc@gmail.com", 80],
    102: ["Richard", "abc@gmail.com", 80],
}

students[104] = ["shyamu", "abc@gmail.com", 80]    # 104 did not exist: added
print(students[104])                               # ['shyamu', 'abc@gmail.com', 80]

students[104] = []                                 # 104 exists: value replaced
print(students[104])                               # []

students[101][1] = "monal@example.com"             # update one field inside a value
print(students[101])                               # ['Monal', 'monal@example.com', 80]
```

How Python decides:

```text
dict[key] = value
   is the key already there?
      yes -> replace its value
      no  -> create the new key with this value
```

Updating one field, as in the last line, is dictionary access followed by list access, just like nested lists in section 13.

### Remove: `pop(key)` and `del`

```python
students = {
    101: ["Monal", "abc@gmail.com", 80],
    102: ["Richard", "abc@gmail.com", 80],
    "103": ["Rishabh", "abc@gmail.com", 80],
    104: ["shyamu", "abc@gmail.com", 80],
}

removed = students.pop(104)    # removes key 104 and returns its value
print(removed)                 # ['shyamu', 'abc@gmail.com', 80]

del students["103"]            # removes key "103" (list-style syntax)
print(students)
# {101: ['Monal', 'abc@gmail.com', 80], 102: ['Richard', 'abc@gmail.com', 80]}

print(students.pop(999, "Not found"))    # Not found  (default instead of an error)
```

- Dictionary `pop()` takes a **key** (list `pop()` takes an index). Like `get()`, it accepts a default for a missing key.
- `del` is the keyword from Day 1 that removes a variable from memory. It also removes a key from a dictionary, and an item from a list (`del a[0]`).

### Add many at once: `update()`

```python
students = {
    101: ["Monal", "abc@gmail.com", 80],
    102: ["Richard", "abc@gmail.com", 80],
}

students.update({
    103: ["Rishabh", "abc@gmail.com", 80],
    104: ["shyamu", "abc@gmail.com", 80],
})
print(list(students.keys()))    # [101, 102, 103, 104]
```

Pass a dictionary in the same format as the existing one. Every pair is added (or, if the key exists, updated), so you can add multiple entries in one go.

## 19. Assignment: student register

Create a student register as a dictionary:

- The **student ID** is the key.
- The value holds the student's **name**, **date of birth**, **phone number** and **marks**.
- The name itself has a **first name** and a **last name**, so the name is a key too, with its own values.

How to structure the values (lists, nested dictionaries, or a mix) is up to you. Think like the headmaster handing this register to teachers: what information do they need, and in what shape? You may add more, such as subject-wise marks or a parent's phone number. Try it yourself rather than asking AI (the instructor can tell: AI always names students Alice, Bob and Charlie).

<details>
<summary>One possible solution (try it yourself first)</summary>

```python
student_register = {
    101: {
        "name": {"first_name": "Abhinandan", "last_name": "Sharma"},
        "dob": "2001-04-15",
        "phone": "+91 98765 43210",
        "marks": {"maths": 80, "science": 90, "english": 85},
    },
    102: {
        "name": {"first_name": "Richa", "last_name": "Patel"},
        "dob": "2000-11-02",
        "phone": "+91 91234 56789",
        "marks": {"maths": 75, "science": 88, "english": 92},
    },
}

print(student_register[101]["name"]["first_name"])    # Abhinandan
print(student_register[102]["marks"]["science"])      # 88
student_register[102]["phone"] = "+91 90000 00000"    # update one field
print(student_register[102]["phone"])                 # +91 90000 00000
```

Nested dictionaries make each field self-describing: `["marks"]["science"]` is clearer than remembering that marks are at index 3.

</details>

## 20. What is a set?

A **set** is like a list, with two differences:

1. It holds only **unique** values. Duplicates are dropped automatically: adding 1, 2, 2, 1, 3, 4 stores 1, 2, 3, 4.
2. It is **unordered**: there is no guarantee you get the values back in the order you added them (you might see 1, 2, 4, 3). Do not use a set when order matters. For the same reason a set has no indexes, so you cannot use `[0]` or slicing on it.

**Why it is useful:** ask 50 students their favourite fruit. With a list, you store all 50 answers and then write your own logic to remove duplicates. Put the answers in a set and the unique fruits are all that remain, with no extra code.

### Creating a set

```python
colors = set()           # empty set
print(type(colors))      # <class 'set'>
colors.add("blue")
colors.add("blue")       # duplicate: ignored
colors.add("green")
print(len(colors))       # 2   (blue and green)

num = {1, 2, 3, 4, 5, 5, 5, 5, 5, 6}    # curly brackets, no key: value pairs
print(num)               # {1, 2, 3, 4, 5, 6}
print(type(num))         # <class 'set'>
```

- Add one value with `.add(value)` (a list uses `append`).
- Curly brackets **with values but without** `key: value` pairs make a set; with pairs, a dictionary.
- Empty curly brackets `{}` make an empty **dictionary**, so an empty set is always written `set()`.

### Removing duplicates from a list (interview favourite)

```python
ids = [1, 1, 2, 3, 4, 5, 6, 6, 12, 2, 3, 4, 5, 6, 6, 4, 3, 3, 45, 45, 3, 6, 7, 7, 5, 89, 8, 9]
unique_ids = set(ids)            # typecast list -> set
print(len(ids), len(unique_ids)) # 28 12
print(sorted(unique_ids))        # [1, 2, 3, 4, 5, 6, 7, 8, 9, 12, 45, 89]
```

Interviewers sometimes ask "remove the duplicates from this list" to see whether you think of the simple answer. Many people never consider `set()` because it seems too easy. Use `list(set(ids))` if you need a list back, or `sorted(set(ids))` for a sorted list.

## 21. What is a tuple?

A **tuple** is **immutable**: once created, its data cannot change. No adding, removing or editing; tuples have no `append`, `add`, `pop` or item assignment.

**Why would you want that?** Some data should never change in a program: the months of the year, the days of the week. Nobody should be able to append a 13th month. Put fixed data in a tuple.

```python
empty_1 = ()             # method 1: empty brackets
empty_2 = tuple()        # method 2: easier to remember
print(type(empty_1), type(empty_2))    # <class 'tuple'> <class 'tuple'>

week_days = ("M", "Tu", "Wed")
print(type(week_days))   # <class 'tuple'>

test_tuple = (1, "two", {"three": 3})  # any types are allowed
print(len(test_tuple))   # 3

single = ("M",)          # one-item tuple: the trailing comma makes it a tuple
print(type(single))      # <class 'tuple'>
```

Reading works the same as a list: indexing, `len()` and slicing (which returns a new tuple).

```python
week_days = ("M", "Tu", "Wed", "Th", "F")
print(week_days[0])      # M
print(week_days[-1])     # F
print(week_days[1:3])    # ('Tu', 'Wed')
```

You can point the same name at a **new** tuple, but that creates a different object (check with `id()`); the original tuple itself never changes:

```python
week_days = ("M", "Tu")
print(id(week_days))
week_days = ("Su", "M", "Tu")    # a new tuple, not a change to the old one
print(id(week_days))             # a different id
```

## 22. Method cheat sheet

From the end-of-class recap:

| list | set | dict | tuple |
| --- | --- | --- | --- |
| `append(value)` | `add(value)` | `d[key] = value` | nothing: read-only |
| `pop(index)` | | `get(key, default)` | |
| `insert(index, value)` | | `update({...})` | |
| `remove(value)` | | `keys()`, `values()`, `items()` | |
| | | `pop(key)`, `del d[key]` | |

`len()` works on all four. Slicing works on lists, tuples and strings.

| | list | tuple | set | dict |
| --- | --- | --- | --- | --- |
| Brackets | `[1, 2]` | `(1, 2)` | `{1, 2}` | `{k: v}` |
| Ordered | yes | yes | no | yes (insertion order) |
| Duplicates | allowed | allowed | removed | keys unique, values may repeat |
| Can change | yes | **no** | yes (add / remove) | yes |
| Access by | index | index | none (no index) | key |

## 23. List comprehension (preview)

List comprehension builds on loops, which start next class. As a preview, it is a one-line way to build a new list from another:

```python
marks = [80, 45, 90, 60]
bonus = [m + 5 for m in marks]
passed = [m for m in marks if m >= 60]
print(bonus)     # [85, 50, 95, 65]
print(passed)    # [80, 90, 60]
```

Read it as "for each `m` in `marks`, put `m + 5` in the new list". Come back to this after loops; the Day 3 Q&A mentioned it as a common "trickier Python" interview topic.

---

## 24. Q&A highlights

**"Please give industry examples":** the instructor's answer to a question that comes up every batch. When you learned the English alphabet, "A" was not "for healthcare" and "Z" not "for mathematics"; grammar is grammar. Python, NumPy and Pandas are **tools**, like a hammer and nails. Learn how the tools work first; the projects are where you combine them to solve a domain's problems. Data science is about finding what the data says, whatever field it comes from. The examples in class are there to help you understand, not to tie you to a domain.

**Can you slice tuples, sets and dictionaries?** "Try it." Tuples yes (same as lists); sets and dictionaries no, because they have no index positions.

**Can a tuple be overwritten?** You can assign a new tuple to the same name, but that creates a new object with a new `id()`; the original tuple never changes (section 21). Later, in object-oriented programming, this immutability matters more.

**What do companies mean by "communication"?** Being able to explain the problem and your solution so that teammates understand it, technically. Not fluency, accent or perfect grammar.

**If AI can write everything, what do companies want?** Everyone has AI. What makes one engineer better is the decisions: which technology, how to test, how to deploy, and judging when an AI answer is wrong and asking for something better. You can only guide AI that well if you are an expert in your field. "Vibe coding is not a bad thing. Vibe coding in the hands of someone who does not know coding is a bad thing."

**What do interviews ask?** Not a full ML model in one hour. Expect scenario questions and smaller, framework-based questions (for example, "what happens if I use one-hot encoding?" or "write a data loader in PyTorch"), and sometimes a take-home assignment. Detailed interview prep comes later in the course.

**Stuck in "learning mode"?** Do not keep collecting more courses (do not attend both the 2.0 and 3.0 batches). Digest what you have and build projects.

**Community chat:** share your assignment solutions in the course community (Courses → Messages, "Ultimate Data Science 3.0") and look at others'. The same problem can be solved in ten different ways.

**Quizzes?** The instructor prefers not to: if you are responsible for your own future, you should be checking yourself. Hackathons and other activities may come later.

**GPU?** You do not need to buy one now. Use Google Colab if you ever need a GPU.

---

## 25. Key takeaways

1. Primitive types hold one value (`int`, `float`, `bool`); non-primitive types hold many (`str`, `list`, `tuple`, `set`, `dict`).
2. A list `[...]` stores many values of any types, in order, duplicates allowed. In Python it is a list, not an array.
3. Indexes start at 0 from the left and at -1 from the right. Negative indexes save you from counting the length first.
4. `len()` counts from 1; the last index is `len(a) - 1`.
5. `append(value)` adds at the end. `insert(index, value)` adds at an index and shifts the rest right.
6. `pop(index)` removes by position (default: the last item) and returns it. `remove(value)` removes the first matching value.
7. Change a value with `a[index] = new_value`.
8. Slicing is `a[start:end:step]`; `end` is excluded and `step` defaults to +1. A negative step goes right to left. `a[::-1]` reverses a list.
9. Lists can be nested: `a[-1][2]` reads index 2 of the inner list.
10. A dictionary `{key: value}` maps unique, immutable keys to any values. One key holds exactly one value.
11. `d[key]` raises `KeyError` for a missing key; `d.get(key, default)` does not.
12. `keys()`, `values()` and `items()` return special views, not lists; their main use comes with loops.
13. `d[key] = value` adds or replaces. `pop(key)` and `del d[key]` remove. `update({...})` adds or replaces several at once.
14. A set holds unique values in no guaranteed order. Create an empty one with `set()`. `set(a_list)` removes duplicates.
15. A tuple `(...)` is immutable: use it for data that must never change, such as weekdays or months.

**Before the next class (27 Sep 2026):** practise every list, dictionary, set and tuple method from this class in your own notebook, try your own "what if" combinations, do dry runs of the slicing examples on paper, and finish the student register assignment. Next class: string operations part 2 (slicing applies directly) and loops.
