# Python Lists, Tuples, Dictionaries and Sets Cheatsheet

> An extra exercise for the DS and AI Bootcamp: the four built-in collections in plain words, with a short code snippet and its output for each idea. Builds on Day 4 (lists, dictionaries, sets, tuples) and Day 5 (string methods and `for` loops).

## 1. What is a collection?

A **collection** is one variable that holds many values. Instead of `item1`, `item2`, `item3`, you keep them all in one box.

Python has four built-in boxes, each with its own personality:

| Type | Brackets | Plain meaning | Real-world picture |
| --- | --- | --- | --- |
| List | `[ ]` | Ordered, changeable, duplicates OK | A shopping list you keep editing |
| Tuple | `( )` | Ordered, **locked**, duplicates OK | GPS coordinates or a date of birth |
| Dictionary | `{key: value}` | Look up a value by its label | A phone book: name -> number |
| Set | `{ }` | No order, **no duplicates** | A guest list where each name appears once |

```python
basket = ["milk", "bread", "milk"]
location = (18.52, 73.85)
phone_book = {"Asha": "98200", "Ravi": "98111"}
tags = {"python", "sql", "python"}

print(type(basket), basket)
print(type(location), location)
print(type(phone_book), phone_book)
print(type(tags), sorted(tags))
```

```
<class 'list'> ['milk', 'bread', 'milk']
<class 'tuple'> (18.52, 73.85)
<class 'dict'> {'Asha': '98200', 'Ravi': '98111'}
<class 'set'> ['python', 'sql']
```

Notice the set quietly dropped the second `"python"`. (We use `sorted()` on sets in this sheet because a set's printed order is not guaranteed.)

---

# Part A: Lists

## 2. Creating a list

A list keeps items **in the order you put them**. It can mix types and hold duplicates.

```python
groceries = ["rice", "dal", "oil"]
marks = [72, 88, 72, 95]
student = ["Asha", 101, "Data Science", 8.7]   # mixed types are fine
empty = []
letters = list("hello")                         # from a string
numbers = list(range(1, 6))                     # from a range

print(groceries)
print(marks)
print(student)
print(empty, len(empty))
print(letters)
print(numbers)
```

```
['rice', 'dal', 'oil']
[72, 88, 72, 95]
['Asha', 101, 'Data Science', 8.7]
[] 0
['h', 'e', 'l', 'l', 'o']
[1, 2, 3, 4, 5]
```

## 3. Indexing: picking one item

Each item has a **position number** (index). Counting starts at **0**. Negative numbers count from the end: `-1` is the last item.

```
playlist = ["Intro", "Song A", "Song B", "Song C", "Outro"]
              0         1         2         3         4
             -5        -4        -3        -2        -1
```

```python
playlist = ["Intro", "Song A", "Song B", "Song C", "Outro"]

print(playlist[0])     # first
print(playlist[2])     # third
print(playlist[-1])    # last
print(playlist[-2])    # second last
print(len(playlist))   # how many items
```

```
Intro
Song B
Outro
Song C
5
```

## 4. Slicing: picking a range

`list[start:stop:step]` gives a **new list**. The `stop` position is **not included** (same rule as `range`).

```python
week = ["Mon", "Tue", "Wed", "Thu", "Fri", "Sat", "Sun"]

print(week[0:5])     # weekdays: positions 0 to 4
print(week[5:])      # from 5 to the end: weekend
print(week[:3])      # start to 2
print(week[-2:])     # last two
print(week[::2])     # every second day
print(week[::-1])    # reversed copy
```

```
['Mon', 'Tue', 'Wed', 'Thu', 'Fri']
['Sat', 'Sun']
['Mon', 'Tue', 'Wed']
['Sat', 'Sun']
['Mon', 'Wed', 'Fri', 'Sun']
['Sun', 'Sat', 'Fri', 'Thu', 'Wed', 'Tue', 'Mon']
```

A slice never crashes for going too far; it just gives what's there:

```python
week = ["Mon", "Tue", "Wed"]
print(week[1:100])
print(week[10:])
```

```
['Tue', 'Wed']
[]
```

## 5. Changing a list (lists are mutable)

**Mutable** means "can be changed after it's made". You can replace, add and remove items in place.

### Replace an item

```python
todo = ["buy milk", "pay rent", "call mom"]
todo[1] = "pay electricity bill"
print(todo)
```

```
['buy milk', 'pay electricity bill', 'call mom']
```

### Add items: `append`, `insert`, `extend`

| Method | Plain meaning |
| --- | --- |
| `append(x)` | Add one item at the **end** |
| `insert(i, x)` | Squeeze an item in **at position i** |
| `extend(other)` | Add **every item** from another collection at the end |

```python
queue = ["Asha", "Ravi"]

queue.append("Meena")            # joins at the back
print(queue)

queue.insert(0, "Senior citizen")  # priority: goes to the front
print(queue)

queue.extend(["Kiran", "John"])  # a group joins
print(queue)
```

```
['Asha', 'Ravi', 'Meena']
['Senior citizen', 'Asha', 'Ravi', 'Meena']
['Senior citizen', 'Asha', 'Ravi', 'Meena', 'Kiran', 'John']
```

`append` vs `extend`, the classic trap:

```python
a = [1, 2]
a.append([3, 4])     # adds the whole list as ONE item
print(a)

b = [1, 2]
b.extend([3, 4])     # adds each item separately
print(b)
```

```
[1, 2, [3, 4]]
[1, 2, 3, 4]
```

### Remove items: `pop`, `remove`, `del`, `clear`

| Method | Plain meaning |
| --- | --- |
| `pop()` | Remove and **give back** the last item |
| `pop(i)` | Remove and give back the item at position `i` |
| `remove(x)` | Remove the **first** item equal to `x` |
| `del lst[i]` | Delete by position (gives nothing back) |
| `clear()` | Empty the whole list |

```python
cart = ["phone", "case", "charger", "case", "earphones"]

last = cart.pop()           # removes "earphones"
print(last, cart)

first = cart.pop(0)         # removes "phone"
print(first, cart)

cart.remove("case")         # only the FIRST "case" goes
print(cart)

del cart[0]
print(cart)

cart.clear()
print(cart)
```

```
earphones ['phone', 'case', 'charger', 'case']
phone ['case', 'charger', 'case']
['charger', 'case']
['case']
[]
```

## 6. Other useful list methods

```python
scores = [72, 95, 60, 88, 72]

print(scores.count(72))      # how many times 72 appears
print(scores.index(88))      # position of the first 88
print(max(scores), min(scores), sum(scores))
print(sum(scores) / len(scores))   # average

ranked = sorted(scores, reverse=True)   # NEW sorted list, original untouched
print(ranked, scores)

scores.sort()                # sorts IN PLACE, returns None
print(scores)

scores.reverse()             # flips IN PLACE
print(scores)

backup = scores.copy()       # independent copy
backup.append(100)
print(scores, backup)
```

```
2
3
95 60 387
77.4
[95, 88, 72, 72, 60] [72, 95, 60, 88, 72]
[60, 72, 72, 88, 95]
[95, 88, 72, 72, 60]
[95, 88, 72, 72, 60] [95, 88, 72, 72, 60, 100]
```

`sorted()` vs `.sort()`: `sorted(x)` works on any collection and **returns a new list**; `x.sort()` only works on lists and **changes the list itself**.

Sorting by a rule with `key`:

```python
names = ["meena", "Asha", "ravi", "Kiran"]
print(sorted(names))                    # capitals come first
print(sorted(names, key=str.lower))     # ignore case
print(sorted(names, key=len))           # shortest first
```

```
['Asha', 'Kiran', 'meena', 'ravi']
['Asha', 'Kiran', 'meena', 'ravi']
['Asha', 'ravi', 'meena', 'Kiran']
```

## 7. Membership and looping

`in` asks "is this item inside?" and gives `True` or `False`.

```python
banned = ["spam@x.com", "fraud@y.com"]
email = "fraud@y.com"

print(email in banned)
print("ok@z.com" not in banned)

for pos, item in enumerate(["rice", "dal", "oil"], start=1):
    print(pos, item)
```

```
True
True
1 rice
2 dal
3 oil
```

## 8. Nested lists: a list of lists

Think of a spreadsheet: a list of rows, each row a list.

```python
sheet = [
    ["Asha", 91],
    ["Ravi", 78],
    ["Meena", 85],
]
print(sheet[1])        # row 1
print(sheet[1][0])     # row 1, column 0
for name, score in sheet:
    print(f"{name}: {score}")
```

```
['Ravi', 78]
Ravi
Asha: 91
Ravi: 78
Meena: 85
```

## 9. List comprehension: build a list in one line

`[expression for item in collection if condition]`

```python
prices = [100, 250, 80, 400]

with_gst = [round(p * 1.18, 2) for p in prices]
expensive = [p for p in prices if p > 100]

print(with_gst)
print(expensive)
```

```
[118.0, 295.0, 94.4, 472.0]
[250, 400]
```

## 10. List mistakes

### Mistake 1: index out of range

```python
team = ["Asha", "Ravi", "Meena"]
try:
    print(team[3])          # positions are 0, 1, 2
except IndexError as e:
    print("Error:", e)
print(team[-1])             # safe way to get the last
```

```
Error: list index out of range
Meena
```

### Mistake 2: `b = a` is not a copy

`=` just gives the **same list** a second name. Change one, both change.

```python
original = ["milk", "bread"]
same = original           # same list, two names
copy = original.copy()    # a real copy

same.append("eggs")
print(original)
print(copy)
print(same is original, copy is original)
```

```
['milk', 'bread', 'eggs']
['milk', 'bread']
True False
```

### Mistake 3: saving the result of `.sort()` or `.append()`

These change the list in place and return `None`.

```python
marks = [72, 95, 60]
result = marks.sort()
print(result)       # None!
print(marks)        # the list itself is sorted
```

```
None
[60, 72, 95]
```

### Mistake 4: `remove` a value that isn't there

```python
cart = ["phone", "case"]
try:
    cart.remove("charger")
except ValueError as e:
    print("Error:", e)

if "charger" in cart:     # check first
    cart.remove("charger")
print(cart)
```

```
Error: list.remove(x): x not in list
['phone', 'case']
```

### Mistake 5: removing items while looping over the same list

```python
marks = [35, 30, 80, 25, 90]
for m in marks:
    if m < 40:
        marks.remove(m)
print(marks)              # 30 survived: positions shifted and it got skipped

marks = [35, 30, 80, 25, 90]
passed = [m for m in marks if m >= 40]   # build a new list instead
print(passed)
```

```
[30, 80, 90]
[80, 90]
```

### Mistake 6: `[[0] * 3] * 3` copies the same row

```python
grid = [[0] * 3] * 3      # three names for ONE row
grid[0][0] = 9
print(grid)

grid = [[0] * 3 for _ in range(3)]   # three separate rows
grid[0][0] = 9
print(grid)
```

```
[[9, 0, 0], [9, 0, 0], [9, 0, 0]]
[[9, 0, 0], [0, 0, 0], [0, 0, 0]]
```

### Mistake 7: `.copy()` is shallow for nested lists

```python
import copy

team = [["Asha", 91], ["Ravi", 78]]
shallow = team.copy()           # new outer list, SAME inner lists
deep = copy.deepcopy(team)      # everything copied

team[0][1] = 0
print(shallow)
print(deep)
```

```
[['Asha', 0], ['Ravi', 78]]
[['Asha', 91], ['Ravi', 78]]
```

---

# Part B: Tuples

## 11. Creating a tuple

A tuple is a list that's **locked**. Once made, you can't add, remove or change items. Use it for data that should never change: coordinates, a date, RGB colour, a database row.

```python
location = (18.52, 73.85)
dob = (15, "Aug", 1995)
red = (255, 0, 0)
no_brackets = 10, 20, 30        # the comma makes the tuple, not the brackets
from_list = tuple(["a", "b"])
empty = ()

print(location, dob, red)
print(no_brackets, type(no_brackets))
print(from_list, empty)
```

```
(18.52, 73.85) (15, 'Aug', 1995) (255, 0, 0)
(10, 20, 30) <class 'tuple'>
('a', 'b') ()
```

### The one-item tuple trap

```python
not_a_tuple = (5)
a_tuple = (5,)        # needs the trailing comma
print(type(not_a_tuple), type(a_tuple))
```

```
<class 'int'> <class 'tuple'>
```

## 12. Indexing and slicing a tuple

Exactly the same as lists.

```python
dob = (15, "Aug", 1995)
print(dob[0])
print(dob[-1])
print(dob[:2])
print(len(dob))
```

```
15
1995
(15, 'Aug')
3
```

## 13. Tuples are immutable

```python
red = (255, 0, 0)
try:
    red[0] = 200
except TypeError as e:
    print("Error:", e)

red = (200, 0, 0)     # you CAN point the name at a brand-new tuple
print(red)
```

```
Error: 'tuple' object does not support item assignment
(200, 0, 0)
```

Small print: a tuple holding a list can still have that list changed inside it. The tuple only locks **which** items it holds.

```python
order = ("ORD-1", ["pen", "book"])
order[1].append("bag")
print(order)
```

```
('ORD-1', ['pen', 'book', 'bag'])
```

## 14. Tuple methods (only two!)

Because tuples can't change, they only have `count` and `index`.

```python
rolls = (6, 2, 6, 4, 6)
print(rolls.count(6))    # how many sixes
print(rolls.index(4))    # position of the first 4
```

```
3
3
```

## 15. Membership, looping and unpacking

**Unpacking** splits a tuple into separate variables in one go.

```python
location = (18.52, 73.85)
lat, lon = location
print("Latitude:", lat, "Longitude:", lon)

print(73.85 in location)

for value in location:
    print(value)

a, b = 1, 2
a, b = b, a            # swap without a temp variable
print(a, b)

first, *rest = (1, 2, 3, 4)    # * collects the leftovers into a list
print(first, rest)
```

```
Latitude: 18.52 Longitude: 73.85
True
18.52
73.85
2 1
1 [2, 3, 4]
```

Functions that "return two things" are really returning one tuple:

```python
def min_max(nums):
    return min(nums), max(nums)

result = min_max([4, 9, 1])
print(result, type(result))
low, high = min_max([4, 9, 1])
print(low, high)
```

```
(1, 9) <class 'tuple'>
1 9
```

## 16. Why use a tuple instead of a list?

- **Safety:** nobody can change it by accident.
- **Can be a dict key or set item** (lists can't, because they can change).
- **Slightly faster and smaller** than a list.

```python
distances = {("Pune", "Mumbai"): 150, ("Pune", "Goa"): 450}
print(distances[("Pune", "Mumbai")])

try:
    bad = {["Pune", "Mumbai"]: 150}
except TypeError as e:
    print("Error:", e)
```

```
150
Error: unhashable type: 'list'
```

## 17. Tuple mistakes

### Mistake 1: trying to `append`

```python
dob = (15, "Aug", 1995)
try:
    dob.append("Tuesday")
except AttributeError as e:
    print("Error:", e)

as_list = list(dob)          # convert, change, convert back
as_list.append("Tuesday")
dob = tuple(as_list)
print(dob)
```

```
Error: 'tuple' object has no attribute 'append'
(15, 'Aug', 1995, 'Tuesday')
```

### Mistake 2: wrong number of variables when unpacking

```python
point = (3, 4, 5)
try:
    x, y = point
except ValueError as e:
    print("Error:", e)
```

```
Error: too many values to unpack (expected 2)
```

---

# Part C: Dictionaries

## 18. Creating a dictionary

A dictionary stores **key: value** pairs. You look things up by a **label** (key), not by position. Like a phone book, or a menu: dish -> price.

```python
menu = {"tea": 20, "coffee": 35, "samosa": 15}
student = {"name": "Asha", "roll": 101, "skills": ["python", "sql"]}
empty = {}                                   # {} is an empty DICT, not a set
from_pairs = dict([("a", 1), ("b", 2)])
from_keywords = dict(city="Pune", pin=411001)

print(menu)
print(student)
print(type(empty))
print(from_pairs, from_keywords)
```

```
{'tea': 20, 'coffee': 35, 'samosa': 15}
{'name': 'Asha', 'roll': 101, 'skills': ['python', 'sql']}
<class 'dict'>
{'a': 1, 'b': 2} {'city': 'Pune', 'pin': 411001}
```

Rules:
- **Keys must be unique.** Repeat a key and the last value wins.
- **Keys must be unchangeable** (strings, numbers, tuples). Values can be anything.
- Dicts **remember insertion order** (Python 3.7+).

```python
prices = {"tea": 20, "coffee": 35, "tea": 25}
print(prices)
```

```
{'tea': 25, 'coffee': 35}
```

## 19. Looking up values: `[]` vs `.get()`

```python
menu = {"tea": 20, "coffee": 35, "samosa": 15}

print(menu["tea"])                 # crashes if the key is missing
print(menu.get("coffee"))          # safe
print(menu.get("pizza"))           # missing -> None
print(menu.get("pizza", "Not on menu"))   # missing -> your default

try:
    print(menu["pizza"])
except KeyError as e:
    print("KeyError:", e)
```

```
20
35
None
Not on menu
KeyError: 'pizza'
```

Use `[]` when the key **must** be there; use `.get()` when it might not be.

## 20. Adding, updating and removing

Dicts are **mutable**.

```python
menu = {"tea": 20, "coffee": 35}

menu["samosa"] = 15           # new key -> added
menu["tea"] = 25              # existing key -> updated
print(menu)

menu.update({"coffee": 40, "vada pav": 20})   # many at once
print(menu)

removed = menu.pop("samosa")          # remove and give back the value
print(removed, menu)

print(menu.pop("pizza", "not found")) # pop with a default never crashes

del menu["vada pav"]
print(menu)

last = menu.popitem()                 # removes the LAST added pair
print(last, menu)

menu.clear()
print(menu)
```

```
{'tea': 25, 'coffee': 35, 'samosa': 15}
{'tea': 25, 'coffee': 40, 'samosa': 15, 'vada pav': 20}
15 {'tea': 25, 'coffee': 40, 'vada pav': 20}
not found
{'tea': 25, 'coffee': 40}
('coffee', 40) {'tea': 25}
{}
```

### `setdefault`: add only if missing

```python
stock = {"apple": 50}
stock.setdefault("apple", 0)    # already there, untouched
stock.setdefault("mango", 0)    # missing, so added with 0
print(stock)
```

```
{'apple': 50, 'mango': 0}
```

## 21. `keys()`, `values()`, `items()`

```python
marks = {"Asha": 91, "Ravi": 78, "Meena": 85}

print(marks.keys())
print(marks.values())
print(marks.items())

print(list(marks.keys()))
print(sum(marks.values()) / len(marks))   # class average
print(max(marks, key=marks.get))          # topper's name
```

```
dict_keys(['Asha', 'Ravi', 'Meena'])
dict_values([91, 78, 85])
dict_items([('Asha', 91), ('Ravi', 78), ('Meena', 85)])
['Asha', 'Ravi', 'Meena']
84.66666666666667
Asha
```

## 22. Membership and looping

`in` checks **keys**, not values.

```python
marks = {"Asha": 91, "Ravi": 78, "Meena": 85}

print("Ravi" in marks)        # key check
print(91 in marks)            # 91 is a value, not a key
print(91 in marks.values())   # check values explicitly

for name in marks:            # keys by default
    print(name, end=" ")
print()

for name, score in marks.items():
    grade = "A" if score >= 85 else "B"
    print(f"{name}: {score} ({grade})")
```

```
True
False
True
Asha Ravi Meena 
Asha: 91 (A)
Ravi: 78 (B)
Meena: 85 (A)
```

## 23. Counting with a dict (a classic)

Count how many times each word appears:

```python
words = "to be or not to be".split()
counts = {}
for w in words:
    counts[w] = counts.get(w, 0) + 1
print(counts)
```

```
{'to': 2, 'be': 2, 'or': 1, 'not': 1}
```

## 24. Nested dictionaries

Like a JSON record from an API: dicts inside dicts.

```python
employees = {
    "E01": {"name": "Asha", "dept": "Data", "salary": 90000},
    "E02": {"name": "Ravi", "dept": "Sales", "salary": 60000},
}
print(employees["E01"]["name"])
employees["E02"]["salary"] += 5000
for emp_id, info in employees.items():
    print(emp_id, info["name"], info["salary"])
```

```
Asha
E01 Asha 90000
E02 Ravi 65000
```

## 25. Dict comprehension

`{key_expr: value_expr for item in collection if condition}`

```python
prices = {"tea": 20, "coffee": 35, "cake": 120}

with_gst = {item: round(p * 1.18) for item, p in prices.items()}
cheap = {item: p for item, p in prices.items() if p < 50}
squares = {n: n * n for n in range(1, 5)}

print(with_gst)
print(cheap)
print(squares)
```

```
{'tea': 24, 'coffee': 41, 'cake': 142}
{'tea': 20, 'coffee': 35}
{1: 1, 2: 4, 3: 9, 4: 16}
```

## 26. Merging dicts and copying

```python
defaults = {"theme": "light", "font": 12}
user = {"font": 14}

settings = defaults | user       # Python 3.9+, right side wins
print(settings)

merged = {**defaults, **user}    # older way, same result
print(merged)
```

```
{'theme': 'light', 'font': 14}
{'theme': 'light', 'font': 14}
```

## 27. Dictionary mistakes

### Mistake 1: `KeyError` for a missing key

```python
stock = {"apple": 50}
try:
    stock["mango"] += 1
except KeyError as e:
    print("KeyError:", e)

stock["mango"] = stock.get("mango", 0) + 1   # safe
print(stock)
```

```
KeyError: 'mango'
{'apple': 50, 'mango': 1}
```

### Mistake 2: using a list as a key

```python
try:
    d = {[1, 2]: "point"}
except TypeError as e:
    print("Error:", e)

d = {(1, 2): "point"}     # use a tuple instead
print(d)
```

```
Error: unhashable type: 'list'
{(1, 2): 'point'}
```

### Mistake 3: changing a dict's size while looping over it

```python
stock = {"apple": 50, "banana": 0, "mango": 0}
try:
    for fruit in stock:
        if stock[fruit] == 0:
            del stock[fruit]
except RuntimeError as e:
    print("Error:", e)

stock = {"apple": 50, "banana": 0, "mango": 0}
for fruit in list(stock):        # loop over a copy of the keys
    if stock[fruit] == 0:
        del stock[fruit]
print(stock)
```

```
Error: dictionary changed size during iteration
{'apple': 50}
```

### Mistake 4: `{}` is an empty dict, not an empty set

```python
print(type({}))
print(type(set()))
```

```
<class 'dict'>
<class 'set'>
```

---

# Part D: Sets

## 28. Creating a set

A set is a bag of **unique** items with **no order**. Perfect for "who attended", "which tags", "remove duplicates".

```python
attendees = {"Asha", "Ravi", "Asha", "Meena"}
print(len(attendees))           # duplicate Asha dropped

emails = ["a@x.com", "b@x.com", "a@x.com", "c@x.com", "b@x.com"]
unique = set(emails)            # instant de-duplication
print(sorted(unique))

letters = set("banana")
print(sorted(letters))

empty = set()                   # NOT {}
print(empty, type(empty))
```

```
3
['a@x.com', 'b@x.com', 'c@x.com']
['a', 'b', 'n']
set() <class 'set'>
```

Rules:
- **No duplicates.**
- **No order, no indexing.** `myset[0]` doesn't work.
- Items must be unchangeable (numbers, strings, tuples), but the set itself can change.

## 29. No indexing; use membership instead

```python
attendees = {"Asha", "Ravi", "Meena"}
try:
    print(attendees[0])
except TypeError as e:
    print("Error:", e)

print("Ravi" in attendees)       # super fast check
print("John" not in attendees)
```

```
Error: 'set' object is not subscriptable
True
True
```

Checking `in` on a set is much faster than on a list for large data, because a set jumps straight to the item instead of scanning one by one.

## 30. Adding and removing

```python
skills = {"python", "sql"}

skills.add("excel")                 # one item
skills.add("python")                # already there: nothing happens
print(sorted(skills))

skills.update(["tableau", "git"])   # many items
print(sorted(skills))

skills.remove("git")                # crashes if missing
skills.discard("java")              # silent if missing
print(sorted(skills))

try:
    skills.remove("java")
except KeyError as e:
    print("KeyError:", e)
```

```
['excel', 'python', 'sql']
['excel', 'git', 'python', 'sql', 'tableau']
['excel', 'python', 'sql', 'tableau']
KeyError: 'java'
```

`remove` vs `discard`: use `discard` when you're not sure the item exists.

## 31. Set maths: union, intersection, difference

Picture two circles (a Venn diagram). Customers who bought from two shops:

```python
shop_a = {"Asha", "Ravi", "Meena", "John"}
shop_b = {"Ravi", "John", "Kiran"}

print(sorted(shop_a | shop_b))   # union: bought anywhere
print(sorted(shop_a & shop_b))   # intersection: bought from both
print(sorted(shop_a - shop_b))   # difference: only shop A
print(sorted(shop_a ^ shop_b))   # symmetric difference: only one shop
```

```
['Asha', 'John', 'Kiran', 'Meena', 'Ravi']
['John', 'Ravi']
['Asha', 'Meena']
['Asha', 'Kiran', 'Meena']
```

Method versions do the same thing (and accept lists too):

| Operator | Method | Plain meaning |
| --- | --- | --- |
| `a \| b` | `a.union(b)` | Everything in either |
| `a & b` | `a.intersection(b)` | Only in both |
| `a - b` | `a.difference(b)` | In `a` but not `b` |
| `a ^ b` | `a.symmetric_difference(b)` | In one but not both |

Subset and superset checks:

```python
required = {"python", "sql"}
candidate = {"python", "sql", "excel"}

print(required.issubset(candidate))     # has everything required?
print(required <= candidate)            # same, shorter
print(candidate.issuperset(required))
print(required.isdisjoint({"java"}))    # nothing in common?
```

```
True
True
True
True
```

## 32. Looping over a set

Order is **not guaranteed**, so sort when you need a fixed order.

```python
tags = {"ml", "ai", "python"}
for tag in sorted(tags):
    print("#" + tag)
```

```
#ai
#ml
#python
```

## 33. Set comprehension and `frozenset`

```python
emails = ["asha@gmail.com", "ravi@yahoo.com", "meena@gmail.com"]
domains = {e.split("@")[1] for e in emails}
print(sorted(domains))

locked = frozenset(["admin", "editor"])   # a set that can't change
try:
    locked.add("viewer")
except AttributeError as e:
    print("Error:", e)
```

```
['gmail.com', 'yahoo.com']
Error: 'frozenset' object has no attribute 'add'
```

## 34. Set mistakes

### Mistake 1: expecting order

```python
nums = [3, 1, 3, 2, 1]
print(sorted(set(nums)))              # unique AND sorted

# Keep the ORIGINAL order while removing duplicates:
print(list(dict.fromkeys(nums)))
```

```
[1, 2, 3]
[3, 1, 2]
```

### Mistake 2: putting a list inside a set

```python
try:
    s = {[1, 2], [3, 4]}
except TypeError as e:
    print("Error:", e)

s = {(1, 2), (3, 4)}         # tuples are fine
print(sorted(s))
```

```
Error: unhashable type: 'list'
[(1, 2), (3, 4)]
```

### Mistake 3: `True` and `1` count as the same item

```python
print({1, True, 1.0})
```

```
{1}
```

Python treats `1`, `1.0` and `True` as equal, so a set keeps only the first.

---

# Part E: Putting them together

## 35. Which one should I use?

| Question | List | Tuple | Dict | Set |
| --- | --- | --- | --- | --- |
| Keeps order? | Yes | Yes | Yes (insertion) | No |
| Can change? | Yes | No | Yes | Yes |
| Duplicates? | Yes | Yes | Keys no, values yes | No |
| Access by | Position `[0]` | Position `[0]` | Key `["name"]` | Only `in` |
| Can be a dict key? | No | Yes | No | No (`frozenset` yes) |
| Fast `in` check? | Slow on big data | Slow on big data | Fast (keys) | Fast |
| Real-world use | To-do list, marks, rows | Coordinates, dates, fixed records | Profile, menu, config, JSON | Unique visitors, tags, de-dup |

Rule of thumb:
- Need an **ordered, editable** sequence? **List.**
- Need it **fixed** (or as a dict key)? **Tuple.**
- Need to **look up by name**? **Dict.**
- Need **unique** items or **fast "is it there?"** checks? **Set.**

## 36. Converting between them

```python
marks = [72, 88, 72, 95]

print(tuple(marks))                 # list -> tuple
print(sorted(set(marks)))           # list -> set (duplicates gone)
print(list((1, 2, 3)))              # tuple -> list
print(sorted({"b", "a"}))           # set -> list (sorted for a fixed order)

menu = {"tea": 20, "coffee": 35}
print(list(menu))                   # dict -> list of keys
print(list(menu.values()))          # dict -> list of values
print(list(menu.items()))           # dict -> list of (key, value) tuples

names = ["Asha", "Ravi"]
scores = [91, 78]
print(dict(zip(names, scores)))     # two lists -> dict
print(dict([("x", 1), ("y", 2)]))   # list of pairs -> dict
print(dict.fromkeys(["a", "b"], 0)) # keys with the same starting value
```

```
(72, 88, 72, 95)
[72, 88, 95]
[1, 2, 3]
['a', 'b']
['tea', 'coffee']
[20, 35]
[('tea', 20), ('coffee', 35)]
{'Asha': 91, 'Ravi': 78}
{'x': 1, 'y': 2}
{'a': 0, 'b': 0}
```

What `len`, `in` and looping mean for each:

```python
data = {
    "list": [1, 2, 2],
    "tuple": (1, 2, 2),
    "dict": {"a": 1, "b": 2},
    "set": {1, 2, 2},
}
for kind, box in data.items():
    print(kind, "len =", len(box), "| 2 in it?", 2 in box)
```

```
list len = 3 | 2 in it? True
tuple len = 3 | 2 in it? True
dict len = 2 | 2 in it? False
set len = 2 | 2 in it? True
```

The dict says `False` because `in` checks keys (`"a"`, `"b"`), not values.

## 37. Quick reference

| Task | List | Tuple | Dict | Set |
| --- | --- | --- | --- | --- |
| Create | `[1, 2]` | `(1, 2)` / `(1,)` | `{"a": 1}` | `{1, 2}` |
| Empty | `[]` | `()` | `{}` | `set()` |
| Convert | `list(x)` | `tuple(x)` | `dict(pairs)` | `set(x)` |
| Read | `l[0]`, `l[-1]`, `l[1:3]` | `t[0]`, `t[1:3]` | `d["k"]`, `d.get("k", default)` | (no indexing) |
| Add one | `append(x)`, `insert(i, x)` | (can't) | `d["k"] = v` | `add(x)` |
| Add many | `extend(xs)` | (can't) | `update(other)` | `update(xs)` |
| Remove | `pop(i)`, `remove(x)`, `del l[i]` | (can't) | `pop(k)`, `del d[k]`, `popitem()` | `remove(x)`, `discard(x)`, `pop()` |
| Count/find | `count(x)`, `index(x)` | `count(x)`, `index(x)` | `k in d` | `x in s` |
| Sort | `l.sort()` / `sorted(l)` | `sorted(t)` | `sorted(d)` (keys) | `sorted(s)` |
| Copy | `l.copy()`, `l[:]` | (no need) | `d.copy()` | `s.copy()` |
| Empty it | `clear()` | (can't) | `clear()` | `clear()` |
| Loop | `for x in l` | `for x in t` | `for k, v in d.items()` | `for x in s` |
| Comprehension | `[x for x in ...]` | `tuple(x for x in ...)` | `{k: v for ...}` | `{x for x in ...}` |
| Set maths | | | | `\|`, `&`, `-`, `^` |

## 38. Interview one-liners

- **List vs tuple?** Lists can change; tuples can't. Tuples are a bit faster and can be dict keys.
- **How do you make a one-item tuple?** With a trailing comma: `(5,)`. `(5)` is just the number 5.
- **List vs set?** Lists keep order and duplicates; sets drop duplicates, have no order, and check `in` much faster.
- **How do you remove duplicates from a list?** `list(set(x))`, or `list(dict.fromkeys(x))` to keep the original order.
- **What can be a dict key?** Anything unchangeable (hashable): strings, numbers, tuples. Not lists, dicts or sets.
- **`d[key]` vs `d.get(key)`?** `[]` raises `KeyError` if missing; `.get()` returns `None` or your default.
- **Does `in` on a dict check keys or values?** Keys.
- **Are dicts ordered?** Yes, they keep insertion order since Python 3.7.
- **How do you create an empty set?** `set()`. `{}` makes an empty dict.
- **`remove` vs `discard` on a set?** `remove` raises `KeyError` if missing; `discard` stays silent.
- **`append` vs `extend`?** `append` adds one item (even a whole list as one item); `extend` adds each item separately.
- **`sort()` vs `sorted()`?** `sort()` changes the list and returns `None`; `sorted()` returns a new list from any collection.
- **`pop` vs `remove` on a list?** `pop` removes by position and returns the item; `remove` removes the first matching value.
- **Why does `b = a` cause surprises?** Both names point to the same list; use `a.copy()` for a separate one.
- **Shallow vs deep copy?** `.copy()` copies the outer box only; nested lists are still shared. Use `copy.deepcopy()` for a full copy.
- **How do you reverse a list?** `lst[::-1]` (new list) or `lst.reverse()` (in place).
- **How do you swap two variables?** `a, b = b, a` (tuple unpacking).
- **How do you find common items in two lists?** `set(a) & set(b)`.
- **What is a `frozenset`?** A set that can't be changed, so it can be a dict key or live inside another set.
