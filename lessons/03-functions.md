---
title: "Module 3: Functions in Python"
parent: Lessons
nav_order: 3
---

# Lesson: Functions in Python for SkillsUSA Programmers

## What you'll be able to do
- Explain what a function is and why programmers use them.
- Define a function with `def` and call it.
- Describe the difference between defining and calling.
- Organize a SkillsUSA-style project with functions.

---

## 1. Why should you care?

Imagine you are competing in SkillsUSA. Your first project is the Calorie Calculator, which needs total calories, jogging hours, and running hours. A beginner might write:

```python
total_calories = big_mac + fries + shake

jog_hours = total_calories / 398
run_hours = total_calories / 557

print(jog_hours)
print(run_hours)
```

Then the same code appears again in the Grade Calculator, the Movie Theater project, and future projects. Professional programmers avoid repeating themselves by creating **functions**. A function is a reusable tool that solves one specific problem.

## 2. What is a function?

Think of a vending machine: Input (money, selection) → Process (machine works) → Output (snack).

A Python function works the same way: **Input → Process → Output**.

## 3. The first function you ever used

```python
print("Hello")
```

- `print` is a function.
- The parentheses `()` tell Python: "Run this function."
- `"Hello"` is the input, and `Hello` is the output.

## 4. Defining your own function

```python
def main():
    print("Hello, SkillsUSA!")
```

- `def` = define
- `main` = function name
- `()` = inputs go here
- `:` = start of the function block

Everything inside must be indented. Indentation tells Python which code belongs to the function.

```python
def main():
    print("Hello")
    print("Welcome")
```

## 5. The biggest beginner mistake

```python
def main():
    print("Hello")
```

Output: nothing. The function was **defined** but never **called**. Think of a microwave: building it is not enough, you must press START.

## 6. Defining vs. calling

**Step 1: Define** (teaches Python what the function does)

```python
def main():
    print("Hello")
```

**Step 2: Call** (runs it)

```python
main()
```

Full program:

```python
def main():
    print("Hello")

main()
```

Output: `Hello`

Defining vs. calling is a common interview question, and SkillsUSA judges often ask about code logic during presentations and interviews.

## 7. Why functions matter

Without a function:

```python
print("Welcome")
print("Welcome")
print("Welcome")
print("Welcome")
```

With a function:

```python
def welcome():
    print("Welcome")

welcome()
welcome()
welcome()
welcome()
```

Benefits: less code, easier maintenance, easier debugging, professional style. These are code-quality habits evaluated in programming competitions.

---

## Guided practice

1. ```python
   def greet():
       print("Hello, Alex!")

   greet()
   ```

   Output: `Hello, Alex!`

2. ```python
   def show_school():
       print("Example College")

   show_school()
   ```

   Output: `Example College`

3. ```python
   def dream_job():
       print("Software Engineer")

   dream_job()
   ```

   Output: `Software Engineer`

## Mini challenge

Create a function named `student_profile` that displays:

```text
Name: Alex
College: Example College
Goal: SkillsUSA Champion
```

Solution:

```python
def student_profile():
    print("Name: Alex")
    print("College: Example College")
    print("Goal: SkillsUSA Champion")

student_profile()
```

---

## SkillsUSA application

In the Calorie Calculator, organize code with functions instead of one giant program:

```python
get_input()
calculate_calories()
show_results()
```

Each function has one responsibility:

```python
def calculate_calories(big_mac, fries, shake):
    return big_mac * 563 + fries * 378 + shake * 530
```

This makes code cleaner and easier to explain to judges. The SkillsUSA contest evaluates program organization, correctness, documentation, and quality of work.

## Mock interview questions

1. **What is a function?** A reusable block of code that performs a specific task.
2. **What keyword creates a function?** `def`
3. **What is the difference between defining and calling a function?** Defining tells Python what the function does. Calling tells Python to run it.
4. **What built-in function have you already used?** `print()`

### What a SkillsUSA judge wants to hear

Don't say: "Functions are lines of code."

Say: "Functions allow programmers to organize code into reusable units, reducing duplication and improving maintainability."

This prepares you for the Calorie Calculator, Grade Calculator, and Movie Theater System projects, and for larger applications such as a future Financial Intelligence Platform.
