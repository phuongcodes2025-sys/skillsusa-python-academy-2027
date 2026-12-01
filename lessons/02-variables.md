---
title: "Module 2: Variables in Python"
parent: Lessons
nav_order: 2
---

# Lesson: Variables in Python

**Time:** 45–60 minutes · **Level:** Absolute beginner · **You need:** Python 3 installed

## What you'll be able to do
- Explain what a variable is in your own words.
- Create variables that hold text and numbers.
- Show them with `print()`.
- Pick clear variable names.

---

## 1. The big idea: a labeled box

Imagine a box with a sticky note on it that says `name`. Inside the box is the word `Maya`.

```text
┌─────────┐
│  Maya   │   ← the value (what is inside)
└─────────┘
   name       ← the label (the variable's name)
```

A **variable** is a labeled box that holds one value. The label lets you find the value again later, and you can swap what's inside whenever you like.

> **Why do programmers care?** Competition programs (like the Calorie Calculator) must remember many values: calories, prices, scores. Variables are how a program remembers.

### Activity A: Sticky notes (no computer, 5 minutes)
Draw three boxes. Label them **Name**, **Age**, **Favorite Food**. Write a value for each (use pretend values, not private information). You just modeled three variables.

---

## 2. Your first variables

```python
name = "Maya"
age = 12
dream_job = "Software Engineer"
```

Read each line from **right to left**: *"Put `"Maya"` into the box labeled `name`."*

- The `=` sign here does **not** mean "equals" like in math. It means **"put this value in this box."** This is called **assignment**.
- Text goes in quotes: `"Maya"`. Text is called a **string**.
- Whole numbers have no quotes: `12`. This is called an **integer**.

| Value | Type | Looks like |
| --- | --- | --- |
| Text | string (`str`) | `"Maya"` |
| Whole number | integer (`int`) | `12` |

**Common mistake:** `"12"` (with quotes) is *text that looks like a number*, not a number. You can't do math with it yet.

---

## 3. Showing a variable with `print()`

```python
name = "Maya"
age = 12

print(name)
print(age)
print("Name:", name)
print("Age:", age)
```

Output:

```text
Maya
12
Name: Maya
Age: 12
```

Notice `print("name")` (with quotes) prints the word *name*, but `print(name)` prints what is **inside** the box.

---

## 4. Changing what's inside

```python
score = 10
print(score)   # 10

score = 15
print(score)   # 15
```

The old value is replaced. That's why it's called a *variable*: it can **vary**.

---

## 5. Naming rules and good habits

**Rules (Python will error if you break them):**
- Use letters, numbers, and `_` only. No spaces.
- Don't start with a number.
- Capital letters matter: `Name` and `name` are different boxes.

**Good habits (graders and teammates will thank you):**

| Hard to read | Easy to read |
| --- | --- |
| `x = 12` | `age = 12` |
| `p = 4.5` | `book_price = 4.5` |
| `favoritefood` | `favorite_food` |

Use lowercase words joined by underscores (`snake_case`).

---

## 6. Try it with Python Tutor
Paste the code from section 4 into [Python Tutor](https://pythontutor.com/) and click **Next**. You can watch the box's value change line by line.

---

## 7. Practice challenges

Write each program yourself first. Answers are in the answer key below.

1. **About me:** Create variables for a name, an age, and a school or college. Print all three. (Use made-up values.)
2. **Snack time:** Store a favorite food and a favorite drink. Print one sentence about each, e.g. `My favorite food is pizza.`
3. **Bookstore receipt:** Store a book title and its price. Print a simple receipt:
   ```text
   Receipt
   Book: Python Basics
   Price: $15
   ```

### Activity B: Backpack
Name five things in your backpack. For each, write one line such as `item_1 = "notebook"`. Then rename `item_1` to something more descriptive. Which names are clearer?

---

## 8. Knowledge check

1. In `city = "Austin"`, which part is the label and which is the value?
2. What is the difference between `print(city)` and `print("city")`?
3. Is `my age = 12` valid? Why or why not?
4. After this code runs, what does it print?
   ```python
   points = 5
   points = 8
   print(points)
   ```
5. Which is the better variable name for a book's price: `p` or `book_price`? Why?

### Answer key
1. Label: `city`. Value: `"Austin"`.
2. `print(city)` prints `Austin`. `print("city")` prints the word `city`.
3. No. Variable names can't contain spaces. Use `my_age`.
4. `8`. The second assignment replaces the first.
5. `book_price`. It tells the reader what the value means.

### Practice answers
```python
# 1
name = "Maya"
age = 12
school = "Lincoln High"
print("Name:", name)
print("Age:", age)
print("School:", school)

# 2
favorite_food = "pizza"
favorite_drink = "lemonade"
print("My favorite food is", favorite_food + ".")
print("My favorite drink is", favorite_drink + ".")

# 3
book_title = "Python Basics"
book_price = 15
print("Receipt")
print("Book:", book_title)
print("Price: $" + str(book_price))
```

---

## 9. Bridge to the Calorie Calculator

In the SkillsUSA-style Calorie Calculator, you will store the calories for each food item first:

```python
burger_calories = 354
fries_calories = 365
drink_calories = 150
```

In a later lesson you will add these together and print a meal summary. Today's skill, storing values with clear names, is the foundation.

**Next:** do [Practice #1: Pet Store Food Calculator](../practice/01-pet-store-food-calculator.md).

---

## More resources (in suggested order)
1. Scratch: search "Scratch Variables for Beginners" for a visual introduction.
2. Code.org: search "Code.org Variables".
3. [W3Schools: Python Variables](https://www.w3schools.com/python/python_variables.asp)
4. [Python Tutor](https://pythontutor.com/)
5. A beginner Python video (Mosh or Bro Code), then [CS50P](https://cs50.harvard.edu/python/) when you want more depth.
