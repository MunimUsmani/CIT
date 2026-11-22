# 🐞 Error Handling and Debugging in Python

Every programmer gets errors, every day. This lesson teaches you how to **read** an error message, how to **handle** errors so your program does not crash, and how to **find and fix** bugs, including how to use AI to help you understand them.

> **Before you start:** this lesson builds on functions, loops, conditions, [lists](lists.md), [tuples](tuples.md) and [dictionaries](dictionaries_sets.md). The hands-on project improves the **student grade tracker** from the dictionaries lesson.

## What You'll Learn

- Common errors and how to read error messages
- `try` / `except` blocks and handling exceptions
- Debugging techniques and using AI to explain errors
- Hands-on: add error handling to a previous project

## Table of Contents

1. [Types of Errors](#1-types-of-errors)
2. [Reading an Error Message](#2-reading-an-error-message)
3. [Common Python Errors](#3-common-python-errors)
4. [try and except](#4-try-and-except)
5. [Catching Specific Errors](#5-catching-specific-errors)
6. [else and finally](#6-else-and-finally)
7. [Raising Your Own Errors](#7-raising-your-own-errors)
8. [Asking Again Until the Input Is Valid](#8-asking-again-until-the-input-is-valid)
9. [Debugging Techniques](#9-debugging-techniques)
10. [Using AI to Explain Errors](#10-using-ai-to-explain-errors)
11. [Hands-On: Add Error Handling to the Grade Tracker](#11-hands-on-add-error-handling-to-the-grade-tracker)
12. [Practice Problems](#12-practice-problems)
13. [Summary](#13-summary)

---

# 1. Types of Errors

There are three kinds of problems in a program:

| Type | When it appears | Example | Python tells you? |
|---|---|---|:---:|
| **Syntax error** | Before the program runs | Missing bracket or colon | Yes |
| **Runtime error** (exception) | While the program runs | Dividing by zero | Yes |
| **Logic error** (bug) | The program runs but gives the **wrong answer** | Using `+` instead of `*` | **No** |

> **Analogy: a recipe.** A *syntax error* is a sentence that does not make sense, so you cannot even start cooking. A *runtime error* is "add an egg" when you have none, so you stop halfway. A *logic error* is using salt instead of sugar. The dish gets made, but it is wrong.

Logic errors are the hardest, because nothing crashes. Section 9 covers how to hunt them.

---

# 2. Reading an Error Message

When a program crashes, Python prints a **traceback**. It looks scary, but it is a map that tells you exactly what went wrong.

```python
def divide(a, b):
    return a / b

def calculate():
    result = divide(10, 0)
    print(result)

calculate()
```

```text
Traceback (most recent call last):
  File "main.py", line 7, in <module>
    calculate()
  File "main.py", line 5, in calculate
    result = divide(10, 0)
  File "main.py", line 2, in divide
    return a / b
ZeroDivisionError: division by zero
```

### How to read it: start at the bottom

| Part | What it tells you |
|---|---|
| **Last line** | The **error type** and the **message**: `ZeroDivisionError: division by zero` |
| **Line just above it** | The exact line of code that failed (`return a / b`, line 2) |
| **Lines above that** | The chain of function calls that led there (`<module>` → `calculate` → `divide`) |

1. **Read the last line first.** What kind of error is it? What does the message say?
2. Find the **line number** where it happened.
3. Look at that line, and the lines just before it.

> Depending on your Python version you may also see little `^^^^` markers pointing at the exact part of the line that failed.

---

# 3. Common Python Errors

| Error | Usual cause | Typical message |
|---|---|---|
| `SyntaxError` | Missing `:`, bracket or quote | `'(' was never closed` |
| `IndentationError` | Wrong or missing indentation | `expected an indented block after 'if' statement` |
| `NameError` | Using a variable that does not exist (or a typo) | `name 'score' is not defined` |
| `TypeError` | Using the wrong type for an operation | `can only concatenate str (not "int") to str` |
| `ValueError` | Right type, but an unsuitable value | `invalid literal for int() with base 10: 'abc'` |
| `ZeroDivisionError` | Dividing by zero | `division by zero` |
| `IndexError` | List or tuple index out of range | `list index out of range` |
| `KeyError` | Dictionary key does not exist | `'phone'` |
| `AttributeError` | Calling a method that does not exist on that type | `'tuple' object has no attribute 'append'` |
| `UnboundLocalError` | Changing a global inside a function without `global` | `cannot access local variable 'points'...` |
| `RecursionError` | A function keeps calling itself forever | `maximum recursion depth exceeded` |

> **Tip:** Errors that end in `Error` are **exceptions**. We can catch them with `try` / `except`. Syntax errors happen before the program starts, so they cannot be caught. They must be fixed.

---

# 4. try and except

By default an exception **stops the whole program**. With `try` / `except` we can handle the problem and keep going.

```python
try:
    number = int("abc")
    print("You entered", number)
except ValueError:
    print("That was not a valid whole number.")

print("Program continues...")
```

**Output:**

```text
That was not a valid whole number.
Program continues...
```

```text
try:
    <code that might fail>
except SomeError:
    <what to do if it fails>
```

### How it works

1. Python runs the code inside `try`.
2. If **no error** happens, `except` is skipped.
3. If an error happens, Python jumps **straight** to the matching `except` block. The rest of the `try` block is skipped (notice that `"You entered"` was never printed).
4. The program carries on after the `try` / `except`.

> **Analogy: a safety net.** The acrobat (your code) tries a risky move. If they fall, the net (`except`) catches them and the show goes on.

---

# 5. Catching Specific Errors

Always name the error you expect. You can have several `except` blocks, and you can read the error message with `as e`.

```python
def safe_divide(a, b):
    try:
        return a / b
    except ZeroDivisionError:
        return "Cannot divide by zero"
    except TypeError:
        return "Both values must be numbers"

print(safe_divide(10, 2))
print(safe_divide(10, 0))
print(safe_divide(10, "2"))
```

**Output:**

```text
5.0
Cannot divide by zero
Both values must be numbers
```

```python
try:
    scores = [85, 90]
    print(scores[5])
except IndexError as e:
    print("Error caught:", e)
```

**Output:**

```text
Error caught: list index out of range
```

| Form | Meaning |
|---|---|
| `except ValueError:` | Catch only a `ValueError` |
| `except (ValueError, TypeError):` | Catch either of two errors |
| `except IndexError as e:` | Catch it and store the error in `e` so you can print it |
| `except Exception as e:` | Catch almost **any** error |

### Avoid a bare `except:`

```python
try:
    risky_code()
except:            # BAD: hides every error, even typos
    pass
```

Catching everything hides real bugs, including your own typos. **Catch the specific error you expect.**

---

# 6. else and finally

Two optional extras:

- **`else`** runs only if **no error** happened in `try`.
- **`finally`** runs **always**, whether there was an error or not.

```python
try:
    number = int("42")
except ValueError:
    print("Invalid")
else:
    print("Converted successfully:", number)
finally:
    print("Done (this always runs)")
```

**Output:**

```text
Converted successfully: 42
Done (this always runs)
```

| Block | Runs when |
|---|---|
| `try` | Always (first) |
| `except` | An error happened |
| `else` | **No** error happened |
| `finally` | **Always**, at the end |

`finally` is mostly used for cleanup, like closing a file. You will use it when you learn file handling.

---

# 7. Raising Your Own Errors

Sometimes the code is valid but the **value makes no sense**, like an age of `-5`. Use `raise` to trigger an error yourself.

```python
def set_age(age):
    if age < 0:
        raise ValueError("Age cannot be negative")
    return age

try:
    set_age(-5)
except ValueError as e:
    print("Error:", e)
```

**Output:**

```text
Error: Age cannot be negative
```

> `raise` lets a function say "I cannot do this with that input", and the caller decides how to deal with it.

---

# 8. Asking Again Until the Input Is Valid

The most common real use of `try` / `except` is checking what the user types. Combine it with a `while` loop and `return`:

```python
def get_number(prompt):
    while True:
        text = input(prompt)
        try:
            return int(text)
        except ValueError:
            print("Please enter a whole number.")

age = get_number("Enter your age: ")
print("Next year you will be", age + 1)
```

If the user types `abc`, `int()` raises a `ValueError`, the message is shown, and the loop asks again. A valid number is **returned**, which also ends the loop.

---

# 9. Debugging Techniques

**Debugging** means finding and fixing bugs. Follow a process instead of guessing.

### The debugging checklist

1. **Read** the error message, from the last line upward.
2. **Reproduce** the problem. Find the smallest input that causes it.
3. **Check your assumptions.** Print the values and types of your variables.
4. **Isolate** the problem. Comment out code or test one function by itself.
5. **Change one thing at a time**, then test again.
6. **Take a break** or explain the code out loud (this is called *rubber duck debugging*).

### Print debugging

For logic errors, add `print()` lines to watch what the code is really doing.

```python
def sum_list(numbers):
    total = 0
    for i in range(1, len(numbers)):
        total = total + numbers[i]
        print("DEBUG: i =", i, "total =", total)
    return total

print(sum_list([10, 20, 30]))
```

**Output:**

```text
DEBUG: i = 1 total = 20
DEBUG: i = 2 total = 50
50
```

We expected `60`, but got `50`. The debug lines show `i` starts at `1`, so the first item (index `0`) was skipped. The fix is `range(len(numbers))`.

### Other tools

| Technique | How it helps |
|---|---|
| **Dry run** | Trace the code by hand on paper, line by line, writing each variable's value |
| **`type(x)`** | Confirms whether a value is a string, int, list... (many bugs are type bugs) |
| **Small test cases** | Test with `0`, `1`, an empty list, a negative number |
| **Debugger** | In VS Code, click beside a line number to set a **breakpoint**, then run in debug mode and step through line by line |
| **Fix the first error first** | Later errors are often caused by the first one |

---

# 10. Using AI to Explain Errors

AI tools like Claude or ChatGPT are good at **explaining** error messages in plain language. Used well, they teach you. Used badly, they just hand you answers you do not understand.

### How to ask a good question

Include these four things:

```text
1. The full error message (copy the whole traceback)
2. The code that causes it (the relevant function, not just one line)
3. What you EXPECTED to happen
4. What you have already tried
```

### Example prompt

```text
I'm learning Python. This code gives an error. Please explain what the
error means and why it happens, and give me a hint before the full fix.

Code:
def average(numbers):
    return sum(numbers) / len(numbers)

print(average([]))

Error:
ZeroDivisionError: division by zero

I expected it to print 0 for an empty list.
```

### Do and don't

| Do | Don't |
|---|---|
| Ask it to **explain** the error and why it happened | Only paste the code and say "fix this" |
| Ask for a **hint first**, then the solution | Copy the answer without reading it |
| **Test** the suggested fix yourself | Assume the AI is always right |
| Ask "why does this work?" if you do not understand | Paste passwords, API keys or private data |
| Keep the code you ask about **small** | Submit AI-written code as your own homework |

> **Remember:** AI can be confidently wrong. Run the code and check it. And follow your teacher's rules on academic honesty. The goal is that **you** understand the fix.

---

# 11. Hands-On: Add Error Handling to the Grade Tracker

Here is the interactive grade tracker from the dictionaries lesson. It works, but it can **crash** in several ways. Can you spot them?

| What the user does | What happens |
|---|---|
| Types `abc` as a score | `int("abc")` raises a `ValueError` and the program crashes |
| Types `150` as a score | Accepted, but it is not a valid score |
| Looks up a student who does not exist | `KeyError` (if we did not check first) |
| Shows the average with no students | `ZeroDivisionError` |
| Presses Enter with an empty name | An empty name is stored |

### The plan

1. Write `get_score()`: keeps asking until the user enters a **whole number from 0 to 100**.
2. Make `class_average()` safe against an empty dictionary.
3. Use `try` / `except KeyError` for lookups and removals.
4. Reject an empty name.

### The improved program

```python
# ===== Student Grade Tracker (with error handling) =====

def get_letter(score):
    if score >= 90:
        return "A"
    elif score >= 80:
        return "B"
    elif score >= 70:
        return "C"
    elif score >= 60:
        return "D"
    else:
        return "F"

def get_score(prompt):
    """Keep asking until the user enters a whole number from 0 to 100."""
    while True:
        text = input(prompt)
        try:
            score = int(text)
        except ValueError:
            print("Please enter a whole number, like 85.")
            continue
        if score < 0 or score > 100:
            print("Score must be between 0 and 100.")
            continue
        return score

def class_average(grades):
    try:
        return sum(grades.values()) / len(grades)
    except ZeroDivisionError:
        return 0

def show_report(grades):
    if len(grades) == 0:
        print("No students yet.")
        return
    print("----- Grade Report -----")
    for name, score in grades.items():
        print(name, "|", score, "|", get_letter(score))
    print("Average:", class_average(grades))

grades = {}

while True:
    print()
    print("1. Add or update a student")
    print("2. Remove a student")
    print("3. Show report")
    print("4. Look up a student")
    print("5. Quit")
    choice = input("Choose an option: ")

    if choice == "1":
        name = input("Student name: ")
        if name == "":
            print("Name cannot be empty.")
            continue
        grades[name] = get_score("Score (0-100): ")
        print("Saved.")
    elif choice == "2":
        name = input("Student name: ")
        try:
            grades.pop(name)
            print("Removed.")
        except KeyError:
            print("Student not found.")
    elif choice == "3":
        show_report(grades)
    elif choice == "4":
        name = input("Student name: ")
        try:
            score = grades[name]
            print(name, "has", score, "->", get_letter(score))
        except KeyError:
            print("Student not found.")
    elif choice == "5":
        print("Goodbye!")
        break
    else:
        print("Invalid option, try again.")
```

### What changed

| Problem | Fix |
|---|---|
| `abc` as a score | `try` / `except ValueError` inside `get_score()`, then `continue` to ask again |
| Score out of range | An `if` check in `get_score()`, then `continue` |
| Missing student | `try` / `except KeyError` |
| Empty dictionary average | `try` / `except ZeroDivisionError` |
| Empty name | An `if` check before saving |

### Two ways to avoid an error

```text
Look before you leap:   if name in grades:  ...      (check first)
Ask forgiveness:        try: grades[name]  except KeyError: ...   (try, then handle)
```

Both are fine. Use `if` when the problem is easy to check beforehand. Use `try` / `except` when the check is awkward (like "is this text a valid number?").

### Extension challenges

1. Allow decimal scores such as `87.5` (catch the `ValueError` from `float()`).
2. Wrap the whole program so `Ctrl+C` prints a friendly goodbye (hint: catch `KeyboardInterrupt`).
3. Add error handling to **another** earlier project, such as the number guessing game.

---

# 12. Practice Problems

Try each one yourself first. Click **Solution** to check your answer.

### Q1. Name that error

Which exception does each line raise?

1. `int("hello")`
2. `10 / 0`
3. `[1, 2, 3][3]`
4. `{"a": 1}["b"]`
5. `print(missing_variable)`
6. `"5" + 5`

<details>
<summary>Solution</summary>

1. `ValueError`
2. `ZeroDivisionError`
3. `IndexError`
4. `KeyError`
5. `NameError`
6. `TypeError`

</details>

### Q2. Safe number conversion

Write a function `safe_int(text)` that returns the integer value of `text`, or `None` if it cannot be converted. Test with `"42"` and `"abc"`.

<details>
<summary>Solution</summary>

```python
def safe_int(text):
    try:
        return int(text)
    except ValueError:
        return None

print(safe_int("42"))
print(safe_int("abc"))
```

**Output:**

```text
42
None
```

</details>

### Q3. Average of an empty list

This function crashes for an empty list. Use `try` / `except` so it returns `0` instead.

```python
def average(numbers):
    return sum(numbers) / len(numbers)
```

<details>
<summary>Solution</summary>

```python
def average(numbers):
    try:
        return sum(numbers) / len(numbers)
    except ZeroDivisionError:
        return 0

print(average([10, 20, 30]))
print(average([]))
```

**Output:**

```text
20.0
0
```

</details>

### Q4. Clean up the scores

Write a function `parse_scores(texts)` that takes a list of strings and returns a list of integers, **skipping** anything that is not a valid whole number. For `["85", "abc", "90", "", "70"]` it should return `[85, 90, 70]`.

<details>
<summary>Solution</summary>

```python
def parse_scores(texts):
    scores = []
    for text in texts:
        try:
            scores.append(int(text))
        except ValueError:
            pass
    return scores

print(parse_scores(["85", "abc", "90", "", "70"]))
```

**Output:**

```text
[85, 90, 70]
```

`pass` means "do nothing", so invalid items are skipped.

</details>

### Q5. Find the bug

This function should count the even numbers from 1 to `n` (so `count_even(10)` should be `5`), but it gives the wrong answer. Use a `print` to find the bug, then fix it.

```python
def count_even(n):
    count = 0
    for i in range(1, n):
        if i % 2 == 0:
            count = count + 1
    return count

print(count_even(10))
```

<details>
<summary>Solution</summary>

```python
def count_even(n):
    count = 0
    for i in range(1, n + 1):
        if i % 2 == 0:
            count = count + 1
    return count

print(count_even(10))
```

**Output:**

```text
5
```

`range(1, n)` stops **before** `n`, so `10` was never checked. The fix is `range(1, n + 1)`.

</details>

### Q6 (Challenge). Safe lookup

Write a function `find_grade(grades, name)` that returns the student's score, or the text `"Not found"` if the name is missing. Use `try` / `except KeyError`.

<details>
<summary>Solution</summary>

```python
def find_grade(grades, name):
    try:
        return grades[name]
    except KeyError:
        return "Not found"

grades = {"Ali": 85, "Sara": 92}

print(find_grade(grades, "Sara"))
print(find_grade(grades, "Zain"))
```

**Output:**

```text
92
Not found
```

</details>

---

# 13. Summary

| Idea | Remember |
|---|---|
| Three kinds of errors | Syntax (before running), runtime (while running), logic (wrong answer) |
| Reading a traceback | **Start at the last line**, then find the line number |
| `try` / `except` | Handle an error so the program does not crash |
| Be specific | `except ValueError:`, not a bare `except:` |
| `as e` | Lets you print the error message |
| `else` | Runs if there was **no** error |
| `finally` | Runs **always** |
| `raise` | Trigger an error yourself for bad input |
| Valid input | `while True` + `try` / `except` + `continue` or `return` |
| Debugging | Read, reproduce, print, isolate, change one thing at a time |
| Using AI | Paste the full error and code, ask for an explanation, then test it yourself |

**Golden rules**

1. Read the error message. It is trying to help you.
2. Catch **specific** errors, not everything.
3. Never hide an error with an empty `except`.
4. Test your fix. Do not trust it blindly, even from AI.
