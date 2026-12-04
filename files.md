# 📁 Working with Files in Python

Until now, everything your programs stored disappeared when they stopped. In this lesson you will learn to **save data to a file** and **load it back later**: plain text files, CSV files (spreadsheets) and JSON files (structured data).

> **Before you start:** this lesson builds on [error handling](error_handling.md), [lists](lists.md), [dictionaries](dictionaries_sets.md) and [modules](modules.md). The hands-on project adds saving and loading to the **student grade tracker**.

> **Tip for teachers:** run these examples on a computer with **VS Code**. Many online compilers do not let programs create or keep files.

## What You'll Learn

- Reading and writing text files
- Working with CSV files
- Introduction to the JSON data format
- Hands-on: build a program that saves and loads data from a file

## Table of Contents

1. [Why Work with Files?](#1-why-work-with-files)
2. [Opening Files: open() and with](#2-opening-files-open-and-with)
3. [Writing Text Files](#3-writing-text-files)
4. [Reading Text Files](#4-reading-text-files)
5. [When the File Is Missing](#5-when-the-file-is-missing)
6. [CSV Files](#6-csv-files)
7. [JSON Files](#7-json-files)
8. [Choosing a File Format](#8-choosing-a-file-format)
9. [Common Mistakes](#9-common-mistakes)
10. [Hands-On: Grade Tracker That Saves and Loads](#10-hands-on-grade-tracker-that-saves-and-loads)
11. [Practice Problems](#11-practice-problems)
12. [Summary](#12-summary)

---

# 1. Why Work with Files?

Variables live in **memory**. When the program ends, the memory is cleared and everything is lost. A **file** lives on the disk, so the data **survives** after the program stops.

> **Analogy: a whiteboard vs a notebook.** Variables are a whiteboard that gets wiped when you leave the room. A file is a notebook you can close and open again tomorrow.

| Where data lives | Lasts after the program ends? |
|---|:---:|
| Variables, lists, dictionaries | ❌ No |
| Files | ✅ Yes |

---

# 2. Opening Files: open() and with

Use `open(filename, mode)` to open a file. The **mode** says what you want to do.

| Mode | Meaning | If the file does not exist | Existing content |
|:---:|---|---|---|
| `"r"` | **Read** (the default) | `FileNotFoundError` | Kept |
| `"w"` | **Write** | Created | ⚠️ **Erased** |
| `"a"` | **Append** (add to the end) | Created | Kept |

### Always use `with`

```text
with open("notes.txt", "r") as file:
    <work with the file here>
```

`with` **closes the file automatically** when the indented block ends, even if an error happens. It is the safe, standard way to open files.

### Where is the file?

A name like `"notes.txt"` means "in the **current folder**", the same folder as your program. A longer path (like `"C:/Users/Ali/notes.txt"`) points to a file somewhere else.

---

# 3. Writing Text Files

`write()` puts text into the file. It does **not** add a new line for you, so add `"\n"` at the end of each line.

```python
with open("demo.txt", "w") as f:
    f.write("Line 1\n")

with open("demo.txt", "w") as f:
    f.write("Line 2\n")      # "w" erased Line 1!

with open("demo.txt", "a") as f:
    f.write("Line 3\n")      # "a" adds to the end

with open("demo.txt", "r") as f:
    print(f.read())
```

**Output:**

```text
Line 2
Line 3
```

| Method | What it does |
|---|---|
| `f.write(text)` | Writes one piece of text |
| `f.writelines(list)` | Writes every string in a list (add your own `\n`) |

> **Warning:** opening an existing file with `"w"` **deletes everything in it**. Use `"a"` when you want to keep the old content.

---

# 4. Reading Text Files

```python
with open("names.txt", "w") as f:
    f.writelines(["Ali\n", "Sara\n", "Bilal\n"])

with open("names.txt") as f:
    for line in f:
        print(line.strip())

with open("names.txt") as f:
    names = f.readlines()

print(names)
```

**Output:**

```text
Ali
Sara
Bilal
['Ali\n', 'Sara\n', 'Bilal\n']
```

Each line ends with `\n` (a new-line character), which is why the list shows `'Ali\n'`. `.strip()` removes that extra `\n` from the ends of a line.

| Method | What it gives |
|---|---|
| `f.read()` | The **whole file** as one string |
| `f.readline()` | **One line** (the next one each time) |
| `f.readlines()` | A **list** of all the lines |
| `for line in f:` | One line at a time. **Best for large files** |

---

# 5. When the File Is Missing

Opening a file that does not exist raises a `FileNotFoundError`. Handle it with `try` / `except`, as you learned in the error handling lesson.

```python
try:
    with open("missing.txt") as f:
        print(f.read())
except FileNotFoundError:
    print("That file does not exist.")
```

**Output:**

```text
That file does not exist.
```

You can also check first with the `os` module: `os.path.exists("missing.txt")` gives `True` or `False`.

---

# 6. CSV Files

A **CSV** (Comma-Separated Values) file is a table stored as plain text: one row per line, with the values separated by commas. Spreadsheet programs like **Excel and Google Sheets** can open and save CSV files.

```text
name,score
Ali,85
Sara,92
```

Python's built-in `csv` module handles the details for you.

### Writing and reading rows

```python
import csv

rows = [["name", "score"], ["Ali", 85], ["Sara", 92]]

with open("grades.csv", "w", newline="") as f:
    writer = csv.writer(f)
    writer.writerows(rows)

with open("grades.csv", newline="") as f:
    reader = csv.reader(f)
    for row in reader:
        print(row)
```

**Output:**

```text
['name', 'score']
['Ali', '85']
['Sara', '92']
```

> **Two things to notice:**
> 1. Use `newline=""` when opening CSV files. It prevents blank lines appearing on Windows.
> 2. Everything read from a CSV is a **string**, so `85` came back as `'85'`. Convert with `int()` or `float()` before calculating.

### Using the header row: `DictWriter` and `DictReader`

These treat each row as a **dictionary**, using the header names as keys. The code is easier to read.

```python
import csv

students = [{"name": "Ali", "score": 85}, {"name": "Sara", "score": 92}]

with open("grades.csv", "w", newline="") as f:
    writer = csv.DictWriter(f, fieldnames=["name", "score"])
    writer.writeheader()
    writer.writerows(students)

with open("grades.csv", newline="") as f:
    for row in csv.DictReader(f):
        print(row["name"], int(row["score"]) + 5)
```

**Output:**

```text
Ali 90
Sara 97
```

| Tool | Each row is a... | Header row |
|---|---|---|
| `csv.writer` / `csv.reader` | **List** | You handle it yourself |
| `csv.DictWriter` / `csv.DictReader` | **Dictionary** | Used for the keys |

---

# 7. JSON Files

**JSON** (JavaScript Object Notation) is a text format for storing structured data. It looks almost exactly like Python dictionaries and lists. Websites and apps use it to send data, and you met it in the modules lesson.

```text
{
    "name": "Ali",
    "age": 15,
    "marks": [85, 90],
    "passed": true,
    "address": null
}
```

### Python and JSON types

| Python | JSON |
|---|---|
| `dict` | object `{ }` |
| `list`, `tuple` | array `[ ]` |
| `str` | string |
| `int`, `float` | number |
| `True` / `False` | `true` / `false` |
| `None` | `null` |

### Strings: `dumps()` and `loads()`

The **s** stands for **string**. `dumps` turns Python data **into** JSON text. `loads` turns JSON text **back into** Python data.

```python
import json

student = {"name": "Ali", "age": 15, "marks": [85, 90], "passed": True, "address": None}

text = json.dumps(student, indent=4)
print(text)

back = json.loads(text)
print(back["marks"][0], type(back))
```

**Output:**

```text
{
    "name": "Ali",
    "age": 15,
    "marks": [
        85,
        90
    ],
    "passed": true,
    "address": null
}
85 <class 'dict'>
```

`indent=4` makes the text easy to read.

### Files: `dump()` and `load()`

Without the **s**, the functions work **directly with a file**.

```python
import json

grades = {"Ali": 85, "Sara": 92}

with open("grades.json", "w") as f:
    json.dump(grades, f, indent=4)

with open("grades.json") as f:
    loaded = json.load(f)

print(loaded)
print(loaded == grades)
```

**Output:**

```text
{'Ali': 85, 'Sara': 92}
True
```

| Function | Works with | Direction |
|---|---|---|
| `json.dumps(data)` | A **string** | Python → JSON text |
| `json.loads(text)` | A **string** | JSON text → Python |
| `json.dump(data, file)` | A **file** | Python → file |
| `json.load(file)` | A **file** | File → Python |

### JSON changes a few things

JSON only has string keys, and it has no tuples or sets.

```python
import json

data = {1: "one", "pos": (24.8, 67.0)}

text = json.dumps(data)
print(text)
print(json.loads(text))
```

**Output:**

```text
{"1": "one", "pos": [24.8, 67.0]}
{'1': 'one', 'pos': [24.8, 67.0]}
```

The number key `1` became the string `"1"`, and the tuple became a list. A **set** cannot be saved at all (convert it with `list(my_set)` first).

---

# 8. Choosing a File Format

| Format | Best for | Opens in | Example |
|---|---|---|---|
| **Text (`.txt`)** | Notes, logs, simple lines of text | Notepad, any editor | A diary, an error log |
| **CSV (`.csv`)** | Tables of rows and columns | Excel, Google Sheets | A class mark sheet |
| **JSON (`.json`)** | Nested data: dictionaries, lists inside dictionaries | Any editor, other programs | A grade tracker, app settings |

---

# 9. Common Mistakes

| Mistake | What goes wrong | Fix |
|---|---|---|
| Using `"w"` on a file you meant to keep | The old content is erased | Use `"a"` to add to the end |
| Forgetting `"\n"` when writing | All the text ends up on one line | Add `"\n"` after each line |
| Not using `with` | The file may stay open and data may not be saved | Always use `with open(...)` |
| Using the wrong file name or folder | `FileNotFoundError` | Check the spelling and where the program runs |
| Doing maths on CSV values | `TypeError`, or `"85" + "90"` joins the text | Convert with `int()` or `float()` |
| Saving a **set** to JSON | `TypeError: Object of type set is not JSON serializable` | Convert it to a list first |
| Loading a file that is empty or damaged | `json.JSONDecodeError` | Catch it with `try` / `except` |

---

# 10. Hands-On: Grade Tracker That Saves and Loads

Our grade tracker has one big problem: **close it and every student is gone**. We will fix that with a JSON file.

### The plan

1. `save_grades()` writes the dictionary to `grades.json`.
2. `load_grades()` reads it back when the program starts. If there is no file yet (the first run), start with an empty dictionary.
3. Save when the user quits.
4. Bonus: export the grades to a CSV file that opens in Excel.

### Step 1: The save and load functions

```python
import json

def save_grades(grades, filename):
    with open(filename, "w") as f:
        json.dump(grades, f, indent=4)

def load_grades(filename):
    try:
        with open(filename) as f:
            return json.load(f)
    except FileNotFoundError:
        return {}
    except json.JSONDecodeError:
        print("File is damaged, starting fresh.")
        return {}

grades = load_grades("grades.json")
print("Loaded:", grades)

grades["Ali"] = 85
grades["Sara"] = 92
save_grades(grades, "grades.json")

print("Saved. Loading again...")
print(load_grades("grades.json"))
```

**Output:**

```text
Loaded: {}
Saved. Loading again...
{'Ali': 85, 'Sara': 92}
```

Notice the error handling: a **missing** file (first run) and a **damaged** file are both handled, so the program never crashes on startup.

### Step 2: The complete program

This adds loading, saving and CSV export to the menu program from the earlier lessons. Run it **twice**: add students the first time, then run it again and check that they are still there.

```python
# ===== Student Grade Tracker (saves and loads) =====
import json
import csv

FILENAME = "grades.json"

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

def load_grades():
    try:
        with open(FILENAME) as f:
            return json.load(f)
    except FileNotFoundError:
        return {}
    except json.JSONDecodeError:
        print("Saved file was damaged. Starting with an empty list.")
        return {}

def save_grades(grades):
    with open(FILENAME, "w") as f:
        json.dump(grades, f, indent=4)

def export_csv(grades):
    with open("grades.csv", "w", newline="") as f:
        writer = csv.writer(f)
        writer.writerow(["name", "score", "grade"])
        for name, score in grades.items():
            writer.writerow([name, score, get_letter(score)])
    print("Exported to grades.csv")

def get_score(prompt):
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

def show_report(grades):
    if len(grades) == 0:
        print("No students yet.")
        return
    print("----- Grade Report -----")
    for name, score in grades.items():
        print(name, "|", score, "|", get_letter(score))
    print("Average:", sum(grades.values()) / len(grades))

grades = load_grades()
print("Loaded", len(grades), "students from", FILENAME)

while True:
    print()
    print("1. Add or update a student")
    print("2. Remove a student")
    print("3. Show report")
    print("4. Export to CSV")
    print("5. Save and quit")
    choice = input("Choose an option: ")

    if choice == "1":
        name = input("Student name: ")
        if name == "":
            print("Name cannot be empty.")
            continue
        grades[name] = get_score("Score (0-100): ")
        print("Saved in memory.")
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
        export_csv(grades)
    elif choice == "5":
        save_grades(grades)
        print("Saved to", FILENAME, "- Goodbye!")
        break
    else:
        print("Invalid option, try again.")
```

### What changed

| Feature | How |
|---|---|
| Load at start | `load_grades()` with `try` / `except` for a missing or damaged file |
| Save on quit | `save_grades()` uses `json.dump` |
| Export | `csv.writer` writes a header row, then one row per student |
| Safe first run | A missing file returns `{}` instead of crashing |

### Extension challenges

1. **Save after every change**, not only when quitting, so a crash cannot lose data.
2. **Load from CSV:** write `import_csv()` using `csv.DictReader`. Remember to convert the score with `int()`.
3. **Backup:** before saving, copy the old `grades.json` to `grades_backup.json`.
4. **Several subjects:** store `{"Ali": {"Math": 85, "Science": 90}}`. JSON handles nested data with no extra work.

---

# 11. Practice Problems

Try each one yourself first. Click **Solution** to check your answer.

### Q1. Write and read

Write the names `Ali`, `Sara` and `Bilal` to a file called `names.txt`, one per line. Then read the file and print each name.

<details>
<summary>Solution</summary>

```python
with open("names.txt", "w") as f:
    f.write("Ali\n")
    f.write("Sara\n")
    f.write("Bilal\n")

with open("names.txt") as f:
    for line in f:
        print(line.strip())
```

**Output:**

```text
Ali
Sara
Bilal
```

</details>

### Q2. Count the lines

Create a file with 4 lines of text, then count how many lines it has.

<details>
<summary>Solution</summary>

```python
with open("story.txt", "w") as f:
    f.write("Once upon a time\n")
    f.write("there was a program\n")
    f.write("that saved its data\n")
    f.write("and lived happily ever after\n")

count = 0
with open("story.txt") as f:
    for line in f:
        count += 1

print(count)
```

**Output:**

```text
4
```

</details>

### Q3. Append

A file `log.txt` contains `Start`. Add the line `End` **without erasing** the first line. Then print the file.

<details>
<summary>Solution</summary>

```python
with open("log.txt", "w") as f:
    f.write("Start\n")

with open("log.txt", "a") as f:
    f.write("End\n")

with open("log.txt") as f:
    print(f.read())
```

**Output:**

```text
Start
End
```

</details>

### Q4. Safe reading

Write a function `safe_read(filename)` that returns the file's contents, or the text `"File not found"` if it does not exist. Test it with a file that does not exist.

<details>
<summary>Solution</summary>

```python
def safe_read(filename):
    try:
        with open(filename) as f:
            return f.read()
    except FileNotFoundError:
        return "File not found"

print(safe_read("nothing_here.txt"))
```

**Output:**

```text
File not found
```

</details>

### Q5. CSV average

The file `marks.csv` has a header row `name,score` and three students. Read it with `DictReader` and print the average score.

<details>
<summary>Solution</summary>

```python
import csv

with open("marks.csv", "w", newline="") as f:
    f.write("name,score\n")
    f.write("Ali,80\n")
    f.write("Sara,90\n")
    f.write("Bilal,70\n")

total = 0
count = 0
with open("marks.csv", newline="") as f:
    for row in csv.DictReader(f):
        total += int(row["score"])
        count += 1

print(total / count)
```

**Output:**

```text
80.0
```

The scores are read as strings, so `int()` is needed before adding.

</details>

### Q6. Save and load JSON

Save the list `[{"name": "Ali", "score": 85}, {"name": "Sara", "score": 92}]` to `students.json`. Load it back and print each student's name.

<details>
<summary>Solution</summary>

```python
import json

students = [{"name": "Ali", "score": 85}, {"name": "Sara", "score": 92}]

with open("students.json", "w") as f:
    json.dump(students, f, indent=4)

with open("students.json") as f:
    loaded = json.load(f)

for student in loaded:
    print(student["name"])
```

**Output:**

```text
Ali
Sara
```

</details>

### Q7 (Challenge). Sum the numbers, skip the bad lines

A file has one value per line, but some lines are not numbers. Read the file and print the sum of the valid numbers only.

<details>
<summary>Solution</summary>

```python
with open("numbers.txt", "w") as f:
    f.write("10\nabc\n20\n\n30\n")

total = 0
with open("numbers.txt") as f:
    for line in f:
        try:
            total += int(line)
        except ValueError:
            pass

print(total)
```

**Output:**

```text
60
```

`int("abc")` and `int("\n")` both raise `ValueError`, so those lines are skipped.

</details>

---

# 12. Summary

| Idea | Remember |
|---|---|
| Open a file | `with open("file.txt", "r") as f:` |
| Modes | `"r"` read, `"w"` write (**erases**), `"a"` append |
| Write | `f.write("text\n")` (add your own `\n`) |
| Read | `f.read()`, `f.readline()`, `f.readlines()`, or `for line in f:` |
| Clean a line | `line.strip()` |
| Missing file | `try` / `except FileNotFoundError` |
| CSV | `import csv`, open with `newline=""`, values come back as **strings** |
| CSV with headers | `DictWriter` and `DictReader` |
| JSON to/from a file | `json.dump(data, f)` and `json.load(f)` |
| JSON to/from a string | `json.dumps(data)` and `json.loads(text)` |
| JSON limits | Keys become strings, tuples become lists, sets cannot be saved |

**Golden rules**

1. Always use `with`, so the file is closed for you.
2. Be careful with `"w"`. It erases the file.
3. Expect the file to be **missing** and handle it.
4. Remember that CSV values are strings.
5. Use JSON when your data is nested (dictionaries and lists together).
