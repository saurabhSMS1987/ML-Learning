# Python Loops Cheatsheet

> An extra exercise for the DS and AI Bootcamp: every loop idea in plain words, with a short code snippet for each. Builds on Day 5 (`for` loops and `range`), Day 6 (`while` loops) and Day 9 (`break`, `continue`, `pass`).

## 1. What is a loop?

A **loop** repeats the same steps again and again, so you don't have to copy-paste code.

Think of a cashier scanning items: "for each item in the basket, scan it." That's a loop.

Python has two kinds:

| Loop | Plain meaning | Use it when |
| --- | --- | --- |
| `for` | "Do this **for each** item." | You have a collection, or know how many times. |
| `while` | "Keep doing this **while** something is True." | You don't know how many times in advance. |

## 2. The `for` loop

`for` picks up items **one at a time**, in order, and runs the indented block for each.

```python
basket = ["milk", "bread", "eggs"]

for item in basket:
    print("Scanning", item)

print("Done")
```

```
Scanning milk
Scanning bread
Scanning eggs
Done
```

- `item` is a name you choose. Each round it holds the next value.
- The **indented** lines are inside the loop. `print("Done")` is not indented, so it runs once at the end.

A running total (the "bucket" pattern: start empty, add each round):

```python
prices = [120, 45, 60]
total = 0

for price in prices:
    total = total + price

print("Bill:", total)
```

```
Bill: 225
```

## 3. `range()`: counting numbers

`range` makes a sequence of numbers on the fly. It's how you say "repeat N times".

| Call | Gives | Plain meaning |
| --- | --- | --- |
| `range(5)` | 0, 1, 2, 3, 4 | 0 up to 5, **5 not included** |
| `range(1, 6)` | 1, 2, 3, 4, 5 | start at 1, stop before 6 |
| `range(0, 20, 5)` | 0, 5, 10, 15 | jump by 5 |
| `range(5, 0, -1)` | 5, 4, 3, 2, 1 | count down |

```python
for i in range(3):
    print("Push-up", i + 1)

print(list(range(1, 6)))
print(list(range(0, 20, 5)))
print(list(range(5, 0, -1)))
```

```
Push-up 1
Push-up 2
Push-up 3
[1, 2, 3, 4, 5]
[0, 5, 10, 15]
[5, 4, 3, 2, 1]
```

A times table:

```python
for n in range(1, 6):
    print(f"7 x {n} = {7 * n}")
```

```
7 x 1 = 7
7 x 2 = 14
7 x 3 = 21
7 x 4 = 28
7 x 5 = 35
```

`range` does not build a full list in memory, so `range(1_000_000)` is cheap. Wrap it in `list()` only when you want to see the numbers.

## 4. Looping over different data types

### Strings: one character at a time

```python
pin = "4821"
for digit in pin:
    print(digit, end=" ")
print()

vowels = 0
for ch in "Data Science":
    if ch.lower() in "aeiou":
        vowels += 1
print("Vowels:", vowels)
```

```
4 8 2 1 
Vowels: 5
```

### Lists: one item at a time

```python
marks = [72, 35, 88, 40]
for m in marks:
    if m >= 40:
        print(m, "Pass")
    else:
        print(m, "Fail")
```

```
72 Pass
35 Fail
88 Pass
40 Pass
```

### Tuples: same as lists

```python
gps = (18.52, 73.85)
for value in gps:
    print(value)
```

```
18.52
73.85
```

### Dictionaries: keys, values, or both

Looping over a dict gives you its **keys** by default. Use `.values()` for values, and `.items()` for both.

```python
stock = {"apple": 50, "banana": 0, "mango": 12}

for fruit in stock:                  # keys
    print(fruit, end=" ")
print()

for qty in stock.values():           # values
    print(qty, end=" ")
print()

for fruit, qty in stock.items():     # both
    if qty == 0:
        print(fruit, "is out of stock")
```

```
apple banana mango 
50 0 12 
banana is out of stock
```

### Sets: no fixed order

A set has no positions, so the order you get back is **not guaranteed**. Use `sorted()` if order matters.

```python
tags = {"python", "sql", "excel"}
for tag in sorted(tags):
    print(tag)
```

```
excel
python
sql
```

## 5. `enumerate()`: get the position too

`enumerate` hands you **(position, item)** pairs, so you don't need a separate counter.

```python
queue = ["Asha", "Ravi", "Meena"]

for pos, name in enumerate(queue):
    print(pos, name)

for token, name in enumerate(queue, start=1):    # start counting at 1
    print(f"Token {token}: {name}")
```

```
0 Asha
1 Ravi
2 Meena
Token 1: Asha
Token 2: Ravi
Token 3: Meena
```

The old way (works, but `enumerate` is cleaner):

```python
queue = ["Asha", "Ravi", "Meena"]
for i in range(len(queue)):
    print(i, queue[i])
```

```
0 Asha
1 Ravi
2 Meena
```

## 6. `zip()`: walk two lists side by side

`zip` pairs up the 1st with the 1st, 2nd with the 2nd, and so on. It **stops at the shortest** list.

```python
students = ["Asha", "Ravi", "Meena"]
scores = [91, 78, 85]

for name, score in zip(students, scores):
    print(f"{name} scored {score}")

print(dict(zip(students, scores)))          # quick way to build a dict
print(list(zip([1, 2, 3], ["a", "b"])))     # shortest wins
```

```
Asha scored 91
Ravi scored 78
Meena scored 85
{'Asha': 91, 'Ravi': 78, 'Meena': 85}
[(1, 'a'), (2, 'b')]
```

## 7. The `while` loop

`while` keeps going **as long as the condition is True**. You must change something inside the loop, or it never stops.

Three parts: **start value**, **condition**, **update**.

```python
fuel = 3                       # start
while fuel > 0:                # condition
    print("Driving... fuel left:", fuel)
    fuel -= 1                  # update
print("Out of fuel")
```

```
Driving... fuel left: 3
Driving... fuel left: 2
Driving... fuel left: 1
Out of fuel
```

Real-world: how many years until savings double at 8% interest? We don't know the count in advance, so `while` fits.

```python
money = 10000
years = 0
while money < 20000:
    money = money * 1.08
    years += 1
print(years, "years, money =", round(money))
```

```
10 years, money = 21589
```

Login with 3 tries (user input faked with a list so the snippet runs on its own):

```python
attempts = ["1111", "2222", "4821"]   # pretend these were typed with input()
correct = "4821"
tries = 0

while tries < 3:
    guess = attempts[tries]
    tries += 1
    if guess == correct:
        print("Unlocked on try", tries)
        break
    print("Wrong PIN")
```

```
Wrong PIN
Wrong PIN
Unlocked on try 3
```

### `for` vs `while`

| | `for` | `while` |
| --- | --- | --- |
| Stops when | items run out | condition becomes False |
| Counter | handled for you | you update it yourself |
| Typical use | lists, strings, `range(n)` | menus, retries, "until done" |

## 8. `break`: leave the loop now

`break` stops the loop immediately and jumps to the first line after it.

```python
orders = [250, 400, 9999, 300]

for amount in orders:
    if amount > 5000:
        print("Suspicious order:", amount, "- stopping")
        break
    print("Processed", amount)
```

```
Processed 250
Processed 400
Suspicious order: 9999 - stopping
```

## 9. `continue`: skip this round

`continue` skips the rest of **this** round and moves to the next item. The loop keeps going.

```python
emails = ["a@x.com", "", "b@y.com", "   ", "c@z.com"]

for email in emails:
    if not email.strip():
        continue                 # skip blank entries
    print("Sending to", email)
```

```
Sending to a@x.com
Sending to b@y.com
Sending to c@z.com
```

## 10. `pass`: do nothing (placeholder)

`pass` does **nothing at all**. Python needs at least one line inside a block, so `pass` fills the gap while you're still writing code.

```python
for i in range(3):
    pass                         # TODO: write later
print("Loop ran, did nothing")
```

```
Loop ran, did nothing
```

`pass` vs `continue`: `pass` carries on with the **next line** in the same round; `continue` jumps to the **next round**.

```python
for n in [1, 2, 3]:
    if n == 2:
        pass
    print("pass:", n)

for n in [1, 2, 3]:
    if n == 2:
        continue
    print("continue:", n)
```

```
pass: 1
pass: 2
pass: 3
continue: 1
continue: 3
```

## 11. Loop `else`: "finished without a break"

A loop can have an `else`. It runs only if the loop finished **normally**, meaning **no `break`** happened. Think of it as "nothing found".

```python
def find_seat(seats):
    for seat in seats:
        if seat == "free":
            print("Found a free seat")
            break
    else:
        print("Sorry, house full")

find_seat(["taken", "free", "taken"])
find_seat(["taken", "taken"])
```

```
Found a free seat
Sorry, house full
```

Works with `while` too:

```python
n = 0
while n < 3:
    n += 1
else:
    print("while finished, n =", n)
```

```
while finished, n = 3
```

## 12. Nested loops: a loop inside a loop

The inner loop runs **completely** for every single round of the outer loop. 3 outer × 2 inner = 6 runs.

```python
sizes = ["S", "M", "L"]
colours = ["Red", "Blue"]

for size in sizes:
    for colour in colours:
        print(size, colour, end=" | ")
    print()
```

```
S Red | S Blue | 
M Red | M Blue | 
L Red | L Blue | 
```

A seating chart (rows and seats):

```python
for row in "AB":
    for seat in range(1, 4):
        print(f"{row}{seat}", end=" ")
    print()
```

```
A1 A2 A3 
B1 B2 B3 
```

`break` only leaves the **innermost** loop:

```python
for row in "AB":
    for seat in range(1, 4):
        if seat == 2:
            break
        print(f"{row}{seat}")
```

```
A1
B1
```

## 13. Infinite loops

A loop that **never ends**. Usually a bug, sometimes on purpose (menus, servers, games).

Accidental: forgetting the update.

```python
# DO NOT RUN: count never changes, so this prints forever
# count = 0
# while count < 5:
#     print(count)
```

On purpose: `while True` with a `break` as the exit door.

```python
commands = ["balance", "deposit", "exit", "withdraw"]   # pretend input()
i = 0

while True:
    choice = commands[i]
    i += 1
    if choice == "exit":
        print("Goodbye")
        break
    print("Running:", choice)
```

```
Running: balance
Running: deposit
Goodbye
```

Stuck in one? Press **Ctrl+C** in the terminal, or the **stop (■)** button in Jupyter.

## 14. Comprehensions: a loop in one line

A **comprehension** builds a new list (or dict or set) from a loop, in a single line.

Pattern: `[what_to_keep for item in collection if condition]`

```python
prices = [100, 250, 80, 400]

# the long way
with_gst = []
for p in prices:
    with_gst.append(p * 1.18)
print(with_gst)

# the comprehension way
print([p * 1.18 for p in prices])

# with a filter
print([p for p in prices if p >= 100])

# with if/else (note: goes BEFORE the for)
print(["costly" if p > 200 else "cheap" for p in prices])
```

```
[118.0, 295.0, 94.39999999999999, 472.0]
[118.0, 295.0, 94.39999999999999, 472.0]
[100, 250, 400]
['cheap', 'costly', 'cheap', 'costly']
```

(`94.39999999999999` is normal float rounding. Use `round(x, 2)` for money.)

Dict and set comprehensions:

```python
names = ["asha", "ravi", "meena"]

print({n: len(n) for n in names})              # dict: name -> length
print({n[0] for n in ["apple", "avocado", "banana"]} == {"a", "b"})   # set of first letters
```

```
{'asha': 4, 'ravi': 4, 'meena': 5}
True
```

A **generator expression** uses `()` instead of `[]`. It doesn't build a list, which saves memory. Great inside `sum`, `max`, `any`, `all`:

```python
orders = [250, 400, 9999, 300]
print(sum(o for o in orders if o < 5000))
print(any(o > 5000 for o in orders))
print(all(o > 0 for o in orders))
```

```
950
True
True
```

Rule of thumb: if it doesn't fit comfortably on one line, use a normal loop.

## 15. `reversed()` and `sorted()`

Both give you a new order **without changing** the original.

```python
playlist = ["Song A", "Song C", "Song B"]

for song in reversed(playlist):
    print(song, end=", ")
print()

for song in sorted(playlist):
    print(song, end=", ")
print()

print(sorted([30, 10, 20], reverse=True))
print(playlist)                               # unchanged
```

```
Song B, Song C, Song A, 
Song A, Song B, Song C, 
[30, 20, 10]
['Song A', 'Song C', 'Song B']
```

Sort by something specific with `key`:

```python
products = {"Laptop": 55000, "Mouse": 499, "Phone": 18000}
for name, price in sorted(products.items(), key=lambda kv: kv[1]):
    print(name, price)
```

```
Mouse 499
Phone 18000
Laptop 55000
```

## 16. Common mistakes

### Mistake 1: off-by-one with `range`

The stop number is **not included**.

```python
print(list(range(1, 5)))     # wanted 1 to 5?
print(list(range(1, 6)))     # use stop + 1
```

```
[1, 2, 3, 4]
[1, 2, 3, 4, 5]
```

### Mistake 2: changing a list while looping over it

Removing items while looping makes Python skip some.

```python
nums = [1, 2, 2, 3, 2]
for n in nums:
    if n == 2:
        nums.remove(n)
print(nums)                      # a 2 survived!

nums = [1, 2, 2, 3, 2]
nums = [n for n in nums if n != 2]   # fix: build a new list
print(nums)
```

```
[1, 3, 2]
[1, 3]
```

### Mistake 3: changing the loop variable doesn't change the list

```python
prices = [100, 200]
for p in prices:
    p = p * 2                    # only changes the temporary name
print(prices)

for i in range(len(prices)):
    prices[i] = prices[i] * 2    # fix: change by position
print(prices)
```

```
[100, 200]
[200, 400]
```

### Mistake 4: resetting the total inside the loop

```python
for p in [10, 20, 30]:
    total = 0                    # wrong place: resets every round
    total += p
print(total)

total = 0                        # right place: before the loop
for p in [10, 20, 30]:
    total += p
print(total)
```

```
30
60
```

### Mistake 5: wrong indentation

```python
for i in range(3):
    print("inside", i)
print("outside, runs once")
```

```
inside 0
inside 1
inside 2
outside, runs once
```

One indent level decides whether a line runs every round or just once.

### Mistake 6: forgetting `.items()` on a dict

```python
stock = {"apple": 50, "mango": 12}
try:
    for fruit, qty in stock:     # looping a dict gives keys only
        print(fruit, qty)
except ValueError as e:
    print("Error:", e)

for fruit, qty in stock.items():
    print(fruit, qty)
```

```
Error: too many values to unpack (expected 2)
apple 50
mango 12
```

### Mistake 7: `while` with no update

```python
# DO NOT RUN: i never grows, so i < 3 is always True
# i = 0
# while i < 3:
#     print(i)
```

Always ask: "what line makes the condition eventually False?"

## 17. Quick reference

| Concept | Syntax | Plain meaning |
| --- | --- | --- |
| For loop | `for x in items:` | Do this for each item. |
| While loop | `while cond:` | Keep going while True. |
| Range | `range(start, stop, step)` | Numbers up to (not incl.) `stop`. |
| Loop a string | `for ch in "abc":` | One character at a time. |
| Loop dict keys | `for k in d:` | Keys only. |
| Loop dict values | `for v in d.values():` | Values only. |
| Loop dict pairs | `for k, v in d.items():` | Key and value. |
| Position + item | `for i, x in enumerate(items):` | Index alongside value. |
| Two lists together | `for a, b in zip(l1, l2):` | Pairs, stops at shortest. |
| Stop the loop | `break` | Leave immediately. |
| Skip a round | `continue` | Jump to next item. |
| Placeholder | `pass` | Do nothing. |
| Loop else | `for ...: ... else:` | Runs if no `break` happened. |
| Nested loop | loop inside loop | Inner runs fully per outer round. |
| Infinite loop | `while True:` + `break` | Runs until you break out. |
| List comprehension | `[x*2 for x in items if x > 0]` | Build a list in one line. |
| Dict comprehension | `{k: v for k, v in pairs}` | Build a dict in one line. |
| Generator | `sum(x for x in items)` | Lazy, memory-friendly loop. |
| Backwards | `reversed(items)` | Loop from the end. |
| Sorted | `sorted(items, key=..., reverse=...)` | Loop in sorted order. |

## 18. Interview one-liners

- **`for` vs `while`?** `for` loops over a collection or a known count; `while` loops until a condition turns False.
- **Is the stop value in `range` included?** No. `range(1, 5)` gives 1, 2, 3, 4.
- **`break` vs `continue`?** `break` exits the whole loop; `continue` skips only the current round.
- **`pass` vs `continue`?** `pass` does nothing and carries on in the same round; `continue` jumps to the next round.
- **When does a loop's `else` run?** Only when the loop ends without hitting `break`.
- **In nested loops, what does `break` exit?** Only the innermost loop it's in.
- **How do you get index and value together?** `enumerate()`.
- **What does `zip` do with uneven lists?** Stops at the shortest one.
- **What does looping over a dict give?** Its keys. Use `.items()` for key-value pairs.
- **Why not remove items from a list while looping over it?** Positions shift and items get skipped; build a new list instead.
- **List comprehension vs generator expression?** `[...]` builds the whole list in memory; `(...)` produces values one at a time.
- **What causes an infinite loop?** A condition that never becomes False, usually a missing update or no `break` in `while True`.
- **How do you stop a runaway loop?** Ctrl+C in a terminal, or the stop button in Jupyter.
