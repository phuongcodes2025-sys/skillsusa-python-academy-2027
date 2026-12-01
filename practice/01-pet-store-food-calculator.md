---
title: "Practice #1: Pet Store Food Calculator"
parent: Practice
nav_order: 1
---

# Practice #1: Pet Store Food Calculator

Practice for [Variables in Python](../lessons/02-variables.md).

## Goal
Use variables, user input, and one simple calculation.

## The story
A dog eats **2 cups of food per day**. The pet store wants to know how much food a customer needs.

## Requirements
1. Ask: `How many dogs do you have?`
2. Store the answer in a variable.
3. Calculate the total cups of food per day.
4. Display the number of dogs and the food needed.

## Example
Input: `3`

```text
Number of Dogs: 3
Food Needed: 6 cups
```

## Step by step
1. **Fixed value:** `food_per_dog = 2` (this never changes while the program runs).
2. **Input:** `input()` always returns *text*, so wrap it in `int()` to get a whole number.
3. **Calculate:** multiply dogs by food per dog and store it in `total_food`.
4. **Print:** show both results.

## Starter solution
Try it yourself first, then compare.

```python
dogs = int(input("How many dogs do you have? "))

food_per_dog = 2

total_food = dogs * food_per_dog

print("Number of Dogs:", dogs)
print("Food Needed:", total_food, "cups")
```

## Test it
| Input | Expected output |
| --- | --- |
| `3` | `Number of Dogs: 3` / `Food Needed: 6 cups` |
| `1` | `Number of Dogs: 1` / `Food Needed: 2 cups` |
| `0` | `Number of Dogs: 0` / `Food Needed: 0 cups` |

## Checklist
- [ ] Asks how many dogs the user has.
- [ ] Dogs and cups per dog are stored in variables.
- [ ] Total is calculated, not hardcoded.
- [ ] Input `3` prints the expected output.

## Challenge
Change `food_per_dog` to `3` by editing only **one line**. Did the total update correctly? That's the benefit of variables.
