# Python Day 11: Object-Oriented Programming 1 (Class, Object, __init__ and self)

> Study notes from the DS and AI Bootcamp, Python Day 11 class (Wednesday, 14 Oct 2026). Follows [Day 10: Exception Handling 2, Custom Exceptions, Exit Commands and a Book Inventory Program](python-day-10-custom-exceptions-exit-commands-book-inventory.md).

## Overview

This was a short, slow introduction to **object-oriented programming (OOP)**. The class first wrote a tiny game in the old style (**procedural programming**) and saw why it gets messy as it grows. Then it rewrote the same game with a **class** and saw how much cleaner it is. After that came the definitions: **class** (the blueprint), **object** (the thing built from the blueprint), the **`__init__`** constructor, and **`self`**, the "connection" that ties a class's data and functions together.

Every code block is self-contained: paste it into its own notebook cell or `.py` file and run it. Blocks that crash on purpose show the last line of the error, as Python prints it.

## Contents

1. [The problem: a small game, written the procedural way](#1-the-problem-a-small-game-written-the-procedural-way)
2. [Why procedural code gets messy](#2-why-procedural-code-gets-messy)
3. [The same game with a class](#3-the-same-game-with-a-class)
4. [What is object-oriented programming?](#4-what-is-object-oriented-programming)
5. [What is a class? (the blueprint)](#5-what-is-a-class-the-blueprint)
6. [What is an object? (the house built from it)](#6-what-is-an-object-the-house-built-from-it)
7. [Level 0: an empty class and its objects](#7-level-0-an-empty-class-and-its-objects)
8. [Everything in Python is already a class](#8-everything-in-python-is-already-a-class)
9. [Level 1: methods, and the missing connection](#9-level-1-methods-and-the-missing-connection)
10. [What is self?](#10-what-is-self)
11. [What is __init__? (the constructor)](#11-what-is-__init__-the-constructor)
12. [Reading the __init__ errors](#12-reading-the-__init__-errors)
13. [The full smartphone example](#13-the-full-smartphone-example)
14. [Important interview questions](#14-important-interview-questions)
15. [Q&A highlights](#15-qa-highlights)
16. [Key takeaways](#16-key-takeaways)

## 1. The problem: a small game, written the procedural way

Every player in a game has a **name** and a **health** (HP: how much life or energy is left). When someone hits a player, their health goes down. The class wrote this in `game_traditional.py`:

```python
# Data for each character
character1_name = "Sagar"
character1_health = 100

character2_name = "Likitha"
character2_health = 90

# A generic function: takes a health and an amount, returns the new health
def take_damage(health, amount):
    new_health = health - amount
    return new_health

# Use the function to update each player's health
character1_health = take_damage(character1_health, 20)
character2_health = take_damage(character2_health, 30)

print(f"{character1_name} has {character1_health} HP left")
print(f"{character2_name} has {character2_health} HP left")
```

```text
Sagar has 80 HP left
Likitha has 60 HP left
```

It works. The function is not tied to any player; it is a general function we pass each player's health into.

## 2. Why procedural code gets messy

This style is called **procedural programming**. Its features:

| | Procedural programming |
| --- | --- |
| Data and code | **Separate.** Variables hold the data; functions hold the logic. |
| How it works | Functions **manipulate** the variables you pass in. |
| Data access | **Open.** Data moves freely; any function can change any variable. |
| Main issue | **Harder to scale.** |

Now imagine **50 more players**, 10 or 20 functions and hundreds of users:

- **Hectic to maintain:** two variables per player, and you must remember every variable name.
- **Easy to make mistakes:** nothing stops you from passing player 2's health while thinking it is player 1's, saving the result into the wrong variable, or printing player B's name next to player A's health. The function has no idea *whose* health it got.
- **Disorganized:** as the code grows, keeping track of what belongs to whom becomes very hard.

A dictionary per player tidies the data, but it does not solve this. You still pass things into a separate function and still have to pick the right variable every time.

## 3. The same game with a class

The class then wrote `game_oop.py`. *"Don't worry about the syntax yet,"* just look at how it is **used**:

```python
class Character:
    def __init__(self, name, health):
        self.name = name
        self.health = health

    def take_damage(self, amount):
        self.health -= amount      # same as: self.health = self.health - amount

    def stats(self):
        print(f"{self.name} has {self.health} HP left")


player1 = Character("Sagar", 100)
player2 = Character("Likitha", 90)
player3 = Character("Anushka", 100)

player1.take_damage(20)
player2.take_damage(30)
player3.take_damage(10)

player1.stats()
player2.stats()
player3.stats()
```

```text
Sagar has 80 HP left
Likitha has 60 HP left
Anushka has 90 HP left
```

(`-=` is the subtraction assignment operator from earlier classes: `x -= 5` means `x = x - 5`.)

Read the bottom part like a story: *create Sagar with 100 health, create Likitha with 90, player 1 took 20 damage, show player 1's stats.* Compare it to section 1:

- **No separate variables to remember.** Every player has `.name` and `.health` in the same format.
- **No separate function to pass things into.** `take_damage` and `stats` belong to the player. `player1.stats()` passes nothing, yet it knows the name and health.
- **No mix-ups.** Player 2 cannot take player 1's damage or show player 1's name. There is simply no way to write that.
- **A new player is one line:** `player3 = Character("Anushka", 100)`.

The data and the code are now **one entity**. That is object-oriented programming.

## 4. What is object-oriented programming?

> **OOP is a software design model that organizes programs around objects, which bundle data and behavior together.**

In plain words:

- **Data** = the variables (name, health).
- **Behavior** = the functions (take damage, show stats).
- OOP puts both into **one package** (an object), instead of keeping them apart like procedural code does.

The two **core building blocks** of OOP are the **class** and the **object**.

## 5. What is a class? (the blueprint)

Think of building a house. Before anything is built, an architect draws a **blueprint**: where the doors go, where the kitchen and bedroom are, which way the doors open. It has all the information, but it is **only paper**. You cannot live in it.

**A class is that blueprint.** In a class you define *what* you want and *how it should work*. It is not a real thing yet.

## 6. What is an object? (the house built from it)

Give the blueprint to a builder and they build a **real house**: it exists in the physical world, has an address, and its doors and rooms actually work.

The real house is an **instance** of the blueprint. In programming:

> **An object is an instance of a class.**

And just like one blueprint can be used to build **hundreds of houses**, one class can create **any number of objects**. In section 3, `Character` is the blueprint; `player1`, `player2` and `player3` are three objects built from it.

## 7. Level 0: an empty class and its objects

**Step 1: create the class.** A function starts with `def`; a class starts with the keyword **`class`**, then the name and a colon. An empty class needs `pass`:

```python
class Demo:
    pass        # an empty canvas: a blueprint with nothing in it
```

**Naming convention:** functions and variables are all lowercase with underscores (`bmi_calculation`, `var_1`). **Class names start with a capital letter** (`Demo`), and for two words each word starts with a capital (`Smartphone`, `BaseTensor`). Python accepts other names too, but following this lets anyone tell a class from a function at a glance.

**Step 2: create objects.** Write the class name **with brackets**. Python gives you back a new instance:

```python
class Demo:
    pass

instance_1 = Demo()
instance_2 = Demo()

print(type(instance_1))
print(type(instance_2))
print(type(Demo))
```

```text
<class '__main__.Demo'>
<class '__main__.Demo'>
<class 'type'>
```

- `instance_1` and `instance_2` are both **objects of the class `Demo`** (ignore the `__main__` part for now).
- The blueprint is empty, so the objects have nothing in them either: no doors, no functionality.
- **Always use the brackets.** `instance_1 = Demo` (no brackets) runs without an error, but it does not create an object; it just gives the blueprint another name.
- The type of a class itself is just `type`.

## 8. Everything in Python is already a class

```python
print(type(1))
print(type([1, 2, 3]))

class Character:
    pass

player1 = Character()
print(type(player1))
```

```text
<class 'int'>
<class 'list'>
<class '__main__.Character'>
```

Look closely: it says **`class` int**, **`class` list**. The data types we have used since day 1 are classes that Python's developers wrote. That is why we could do `my_list.append(5)` the same way we did `player1.take_damage(20)`: `append` belongs to the `list` class. Now we are learning how those were built.

## 9. Level 1: methods, and the missing connection

A class can have functions inside it. **A function inside a class is called a method.** From now on, "method" always means a function that belongs to some class (`.append()` is a method of `list`, not a plain function).

The class added two methods to `Demo`: a special one called `__init__` (explained in section 11) and a normal one. Then it tried to create a variable in `__init__` and use it in the other method:

```python
class Demo:
    def __init__(self):
        variable = 123                      # local to __init__ only

    def print_demo_detail(self):
        print("This is a function inside class Demo")
        print(variable)                     # not visible here

instance_1 = Demo()
instance_1.print_demo_detail()
```

```text
This is a function inside class Demo
NameError: name 'variable' is not defined
```

Why? Indentation tells us `__init__` and `print_demo_detail` both belong to `Demo`. But `variable` was created **inside** `__init__`, so it is a **local variable** of `__init__` (Day 9: variable scope). `print_demo_detail` has no connection to it. The method is part of the class, yet it is cut off from the class's data. We need a link. That link is `self`.

## 10. What is self?

When you talk about yourself, you do not say your own name; you say *"myself"*. Inside a class, the class does the same: it calls itself **`self`**.

**`self` is the connection (the shared "network") that links everything inside a class.** Picture the class as a circle: methods and variables around the edge, and `self` in the middle connecting them all.

Two rules:

| To connect a... | Write | Example |
| --- | --- | --- |
| **method** | `self` as its **first argument** | `def print_demo_detail(self):` |
| **variable** | **`self.`** before its name | `self.variable = 123` |

Fixing the code above:

```python
class Demo:
    def __init__(self):
        self.variable = 123                 # now on the connection

    def print_demo_detail(self):
        print("This is a function inside class Demo")
        print(self.variable)                # reached through self

instance_1 = Demo()
instance_1.print_demo_detail()
```

```text
This is a function inside class Demo
123
```

`print_demo_detail` has no `123` of its own, but it reaches the value through `self`.

Two names to remember:

- A **variable inside a class** (like `self.variable`) is called an **attribute**.
- A **function inside a class** is called a **method**.
- You use the **dot** on an object to reach them: `instance_1.print_demo_detail()`.

## 11. What is __init__? (the constructor)

**Analogy:** when you switch on a new phone for the first time, it asks for your SIM, email, login and so on. You enter them **once**. After that, Mail and Chrome just use those saved details; they never ask again, even after a restart.

That **first-time setup that saves your information** is the **constructor**. In Python it is the special method **`__init__`** (two underscores on each side; any other spelling does not work).

- It **runs automatically, once**, at the moment an object is created.
- Its job is to **store the initial data** of the object.
- Whatever you put in the brackets when creating the object is passed to `__init__`.

```python
class Smartphone:
    def __init__(self, var):
        self.var = var          # copy the value from the local variable onto the connection

    def abc(self):
        print(self.var)

obj1 = Smartphone(12)          # 12 goes to __init__, which saves it as self.var
obj1.abc()                     # abc() takes nothing, but reaches self.var
```

```text
12
```

Note that `var` and `self.var` are **two different variables** even though the names match: `var` is local to `__init__` and disappears when it ends, while `self.var` is an attribute that stays with the object.

## 12. Reading the __init__ errors

**The class always passes the connection as the first argument, automatically.** You never pass it yourself, but you must leave a slot for it. The class saw this through errors.

**Forgetting `self`:**

```python
class Smartphone:
    def __init__(email, phone_number, name):
        pass

obj1 = Smartphone("monal@gmail.com", "+1 0000000000", "Monal")
```

```text
TypeError: Smartphone.__init__() takes 3 positional arguments but 4 were given
```

We passed 3 values, but the class added the connection in front, making 4. Here the connection landed in `email`, so `email` became the connection's name. Whatever the first parameter is called, it is the connection.

**Only `self`, nothing passed: works.**

```python
class Smartphone:
    def __init__(self):
        pass

obj1 = Smartphone()
print("created")
```

```text
created
```

**One extra parameter, nothing passed:**

```python
class Smartphone:
    def __init__(self, a):
        pass

obj1 = Smartphone()
```

```text
TypeError: Smartphone.__init__() missing 1 required positional argument: 'a'
```

**One extra parameter, two values passed:**

```python
class Smartphone:
    def __init__(self, a):
        pass

obj1 = Smartphone(12, 13)
```

```text
TypeError: Smartphone.__init__() takes 2 positional arguments but 3 were given
```

The count is: 1 (the connection) + 2 (yours) = 3, but `__init__` only has room for 2 (`self` and `a`).

**Does it have to be called `self`?** No. Any name works, as long as you use the same name everywhere in the class:

```python
class Smartphone:
    def __init__(connection, var):
        connection.var = var

    def abc(connection):
        print(connection.var)

Smartphone(12).abc()
```

```text
12
```

But **always use `self`**. Every tutorial and every library does, which makes other people's code easy to read. The class looked at the code of the Ultralytics computer vision library: `self` everywhere, and class names like `BaseTensor` with each word capitalized.

## 13. The full smartphone example

```python
class Smartphone:
    def __init__(self, email, phone_number, name):
        # first-time setup: move values from local variables onto self
        self.email = email
        self.phone_number = phone_number
        self.name = name

    def open_chrome(self):
        print(f"Opening Chrome using {self.email} as login ID")

    def open_facebook(self):
        print(f"Opening Facebook using {self.phone_number} as login ID")

    def welcome_user(self):
        print(f"Hello, {self.name}")


obj1 = Smartphone("monal@gmail.com", "+1 1234567890", "Monal")
obj1.open_chrome()
obj1.open_facebook()
obj1.welcome_user()

obj2 = Smartphone("rishabh@gmail.com", "+91 9876543210", "Rishabh")
obj2.open_chrome()
obj2.open_facebook()
obj2.welcome_user()
```

```text
Opening Chrome using monal@gmail.com as login ID
Opening Facebook using +1 1234567890 as login ID
Hello, Monal
Opening Chrome using rishabh@gmail.com as login ID
Opening Facebook using +91 9876543210 as login ID
Hello, Rishabh
```

What happens, step by step:

1. `Smartphone(...)` asks Python for a new object from the blueprint.
2. Python runs `__init__` **once**, passing the connection first, then your three values.
3. `__init__` copies them onto `self`, so they become the object's attributes.
4. Each method gets the same `self`, so `obj1.open_chrome()` needs no arguments.
5. `obj2` is a second phone from the same blueprint, with its own data. How Python keeps `obj1`'s `self` and `obj2`'s `self` apart is the topic of the next class.

## 14. Important interview questions

**1. What is object-oriented programming?**
A design model that organizes programs around objects, which bundle data (variables / attributes) and behavior (functions / methods) together.

**2. How is it different from procedural programming?**
In procedural code, data and functions are separate, data is open to any function, and it gets harder to scale. In OOP, data and code live together in one object.

**3. What is a class? What is an object?**
A class is a blueprint. An object is an instance of a class, the real thing built from the blueprint. One class can create many objects.

**4. What is the difference between a function and a method?**
A method is a function defined inside a class. `.append()` is a method of `list`.

**5. What is an attribute?**
A variable that belongs to an object, written as `self.name` inside the class.

**6. What is `__init__`?**
The constructor: a special method that runs automatically, once, when an object is created, to store its initial data.

**7. What is `self`?**
The object itself. Python passes it automatically as the first argument of every method, and it is how methods reach the object's attributes.

**8. Why does this fail?**

```python
class Car:
    def __init__(brand):
        pass

c = Car("Tata")
```

`TypeError: Car.__init__() takes 1 positional argument but 2 were given`. Python passes the object first, so `brand` receives the object and there is no slot for `"Tata"`. Fix: `def __init__(self, brand):`.

## 15. Q&A highlights

**Can't a dictionary per player fix the procedural problem?** It tidies the data, but you still pass it to a separate function and still have to pick the right variable each time. The mix-up risk stays.

**Shouldn't the procedural `take_damage` update the health itself?** It was deliberately written as a generic function, not tied to any player, to show the procedural style: it returns a new value and you store it yourself.

**Can I change a value set in `__init__` later?** Yes. `__init__` sets the values for the first time; you can change them afterwards.

**Do I have to use a constructor?** Only if you want values filled in automatically when the object is created.

**My notebook printed an old value when I expected an error.** Notebook cells share variables, so an old value from an earlier run can leak in. For experimenting with classes, a `.py` file (or restarting the kernel) avoids this.

**If a variable is created in one method, can another method use it?** Only if it is saved on `self` (section 10). More on this in the next class.

## 16. Key takeaways

1. **Procedural programming:** data and functions are separate, data is open to everyone, and it gets messy and error-prone as it scales.
2. **OOP** bundles data and behavior into **objects**. Code reads like a story: `player1.take_damage(20)`, `player1.stats()`.
3. **Class = blueprint** (only defines things). **Object = instance** of a class (the real thing). One class, many objects.
4. Create a class with `class Name:`, and an object with `Name()`. **Always use brackets.** Class names start with a capital letter.
5. Python's own types (`int`, `list`, `dict`) are classes. That is why they have methods like `.append()`.
6. A function in a class is a **method**; a variable on `self` is an **attribute**.
7. **`self`** is the connection inside a class: **`self` as the first argument** for methods, **`self.`** in front of variables. Python passes it automatically, so it counts in the error messages.
8. **`__init__`** is the **constructor**: it runs once when the object is created and stores its starting data.

**Before the next class (Saturday):** practice these examples yourself and get comfortable with moving values from `__init__`'s local variables onto `self`. Next: how Python keeps each object's `self` separate, and more OOP concepts.
