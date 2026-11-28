# 📦 Modules, Packages, venv and pip in Python

A **module** is a file that contains Python code. Functions, variables and classes can all live inside a module.

> **Analogy: a toolbox 🧰.** Each toolbox holds the tools for one kind of job. You open the toolbox you need instead of carrying every tool everywhere.

This guide covers using built-in modules, creating your own, packages, virtual environments, `pip`, and how to organize a reusable project.

## Table of Contents

**Part 1: Modules**

1. [Why Use Modules?](#1-why-use-modules)
2. [Using Built-in Modules](#2-using-built-in-modules)
3. [Creating Your Own Module](#3-creating-your-own-module)
4. [Importing Specific Functions](#4-importing-specific-functions)
5. [The `__name__ == "__main__"` Guard](#5-the-__name__--__main__-guard)
6. [Popular Built-in Modules](#6-popular-built-in-modules)
7. [Real-World Use Cases](#7-real-world-use-cases)
8. [Module Search Path](#8-module-search-path)
9. [Summary of Part 1](#9-summary-of-part-1)

**Part 2: Packages and Projects**

10. [Modules vs Packages](#10-modules-vs-packages)
11. [Virtual Environments (venv)](#11-virtual-environments-venv)
12. [pip: Installing Libraries](#12-pip-installing-libraries)
13. [Writing Reusable Python Projects](#13-writing-reusable-python-projects)
14. [Mini Project: Email Validator Package](#14-mini-project-email-validator-package)
15. [Final Summary](#15-final-summary)

---

# Part 1: Modules

# 1. Why Use Modules?

| Benefit | Meaning |
|---|---|
| ✅ **Code reusability** | Write a function once, use it in many programs |
| ✅ **Better organization** | Split a big program into small, focused files |
| ✅ **Easier maintenance** | Fix a bug in one place |
| ✅ **Cleaner, readable programs** | Each file does one job |

---

# 2. Using Built-in Modules

Python already comes with many useful modules. Use the `import` keyword to bring one in.

## 2.1 Example: the `math` module

```python
import math

print(math.sqrt(16))
print(math.pi)
```

**Output:**

```text
4.0
3.141592653589793
```

After `import math`, we reach its tools with a dot: `math.sqrt`, `math.pi`.

## 2.2 Import only what you need

```python
from math import sqrt, pi

print(sqrt(25))
print(pi)
```

**Output:**

```text
5.0
3.141592653589793
```

With `from ... import ...` we use the names **directly**, with no `math.` in front.

## 2.3 Rename a module (alias)

```python
import math as m

print(m.factorial(5))
```

**Output:**

```text
120
```

`as` gives the module a shorter name. This is common for long module names.

## The three import styles

| Style | How to use it | Good when |
|---|---|---|
| `import math` | `math.sqrt(16)` | You use several things from the module and want it clear where they come from |
| `from math import sqrt, pi` | `sqrt(16)` | You only need a few names |
| `import math as m` | `m.sqrt(16)` | The module name is long |

---

# 3. Creating Your Own Module

Any Python file is a module. You can import your own files just like built-in ones.

### Step 1: Create the module file

**📄 calculator.py**

```python
def add(a, b):
    return a + b

def sub(a, b):
    return a - b
```

### Step 2: Use it in another file

Both files must be in the **same folder**.

**📄 main.py**

```python
import calculator

print(calculator.add(5, 3))
print(calculator.sub(10, 4))
```

Output when you run `main.py`:

```text
8
6
```

```text
my_folder/
├── calculator.py     <- the module (your toolbox)
└── main.py           <- the program that uses it
```

---

# 4. Importing Specific Functions

```python
from calculator import add

print(add(2, 3))
```

```text
5
```

### Avoid importing everything

```python
from calculator import *   # ❌ Not recommended
```

| Why `import *` is a bad idea |
|---|
| You cannot tell where a name came from |
| Names from different modules can **overwrite each other** without warning |
| It makes bugs harder to find |

Import only the names you need, or import the whole module.

---

# 5. The `__name__ == "__main__"` Guard

> **Very important.** This stops code from running when a module is **imported**.

Every Python file has a built-in variable called `__name__`:

| How the file is used | Value of `__name__` |
|---|---|
| Run directly (`python greet.py`) | `"__main__"` |
| Imported by another file | The module's name (`"greet"`) |

**📄 greet.py**

```python
def greet():
    print("Hello!")

if __name__ == "__main__":
    greet()
```

| Situation | What happens |
|---|---|
| Run `python greet.py` | ✔ Prints `Hello!` |
| Another file runs `import greet` | ❌ Prints nothing (the functions are available, but not run) |

### Why it matters

Without the guard, importing a module would run its test or demo code every time. With the guard, a file can be **both** a reusable module and a runnable program.

---

# 6. Popular Built-in Modules

| Module | Use |
|---|---|
| `math` | Mathematical operations |
| `random` | Random numbers |
| `datetime` | Date and time |
| `os` | File and system operations |
| `sys` | Python system information |
| `json` | Work with JSON data |

---

# 7. Real-World Use Cases

## Use Case 1: Random OTP generator

```python
import random

otp = random.randint(1000, 9999)
print("Your OTP:", otp)
```

Example output (different every run):

```text
Your OTP: 4821
```

## Use Case 2: Working with dates

```python
from datetime import datetime

now = datetime.now()
print(now.strftime("%d-%m-%Y %H:%M"))
```

Example output (shows the current date and time):

```text
28-11-2026 14:30
```

`strftime` formats a date: `%d` is the day, `%m` the month, `%Y` the 4-digit year, `%H:%M` the hour and minute.

## Use Case 3: Checking files (the `os` module)

```python
import os

if os.path.exists("data.txt"):
    print("File exists")
```

This prints `File exists` only if a file called `data.txt` is in the current folder.

## Use Case 4: JSON (API responses)

JSON is a text format that websites and apps use to send data. `json.loads()` turns JSON text into a Python dictionary.

```python
import json

data = '{"name":"Ali","age":22}'
user = json.loads(data)

print(user["name"])
print(user)
```

**Output:**

```text
Ali
{'name': 'Ali', 'age': 22}
```

## Use Case 5: A custom utility module (best practice)

Put your own handy functions in a module and reuse them everywhere.

**📄 utils.py**

```python
def is_even(n):
    return n % 2 == 0
```

**📄 main.py**

```python
from utils import is_even

print(is_even(10))
```

```text
True
```

---

# 8. Module Search Path

When you write `import something`, Python looks for it in these places, **in order**:

1. 📁 The **current directory** (the folder of the script you are running)
2. 📚 The **standard library** (the built-in modules)
3. 📦 **site-packages** (libraries you installed with `pip`)

```python
import sys

print(sys.path)
```

`sys.path` is the list of folders Python searches.

> **Common bug:** if you name your own file `math.py` or `random.py`, Python finds **your file first** and the real module stops working. Never give a file the same name as a built-in module.

---

# 9. Summary of Part 1

| Concept | Example |
|---|---|
| Import a module | `import math` |
| Import a function | `from math import sqrt` |
| Alias | `import math as m` |
| Custom module | `calculator.py` |
| Main guard | `if __name__ == "__main__":` |

---

# Part 2: Packages and Projects

# 10. Modules vs Packages

## What is a module?

A **module** is **one Python file**.

```text
math.py
calculator.py
utils.py
```

```python
# calculator.py
def add(a, b):
    return a + b
```

## What is a package?

A **package** is a **folder** that contains multiple modules and a special file called `__init__.py`.

```text
my_package/
│
├── __init__.py
├── math_ops.py
└── string_ops.py
```

> `__init__.py` tells Python "this folder is a package". It can be empty. (Modern Python can work without it, but including it is the standard habit.)

### Example project structure

```text
project/
│
├── main.py
└── my_package/
    ├── __init__.py
    ├── calculator.py
    └── helpers.py
```

### Import from a package

```python
from my_package.calculator import add
```

Read it as: *from the package `my_package`, from the module `calculator`, import `add`.*

## Difference summary

| Module | Package |
|---|---|
| A single `.py` file | A folder of modules |
| Small functionality | Large projects |
| Easy | Organized |

---

# 11. Virtual Environments (venv)

## What is a virtual environment?

A **virtual environment** is an **isolated Python setup for one project**. It has its own copy of the installed libraries.

> **Analogy: a separate lunchbox for each project.** Project A's ingredients never mix with Project B's.

It prevents **library version conflicts**.

| Without venv | With venv |
|---|---|
| ❌ All projects share the same libraries | ✅ Each project has its own libraries |
| ❌ Version conflicts | ✅ Safe and professional |

## Create a virtual environment

```bash
python -m venv venv
```

This creates a folder named `venv` inside your project.

## Activate it

| System | Command |
|---|---|
| **Windows** | `venv\Scripts\activate` |
| **Linux / Mac** | `source venv/bin/activate` |

When it is active, you will see `(venv)` at the start of your terminal line.

## Deactivate it

```bash
deactivate
```

> **Tip:** do not upload the `venv` folder to GitHub. It is large and can be recreated. Share `requirements.txt` instead (see the next section).

---

# 12. pip: Installing Libraries

## What is pip?

**pip** is Python's **package manager**. It downloads and installs libraries written by other people.

## Common pip commands

| Task | Command |
|---|---|
| Install a library | `pip install requests` |
| Install a specific version | `pip install django==4.2` |
| Upgrade a library | `pip install --upgrade pip` |
| Uninstall a library | `pip uninstall requests` |
| List installed libraries | `pip list` |

## requirements.txt (very important)

`requirements.txt` is a file that lists every library your project needs, so anyone can install the same ones.

**Create the file:**

```bash
pip freeze > requirements.txt
```

**Install everything from the file:**

```bash
pip install -r requirements.txt
```

Used in:

- ✔ Team projects
- ✔ Deployment
- ✔ Production

> `pip freeze` lists the libraries installed in the **current environment**. That is one more reason to use a virtual environment: only your project's libraries appear in the list.

---

# 13. Writing Reusable Python Projects

## Recommended project structure

```text
my_project/
│
├── venv/
├── requirements.txt
├── README.md
│
└── src/
    ├── __init__.py
    ├── main.py
    ├── utils.py
    └── services/
        ├── __init__.py
        └── user_service.py
```

| Item | Purpose |
|---|---|
| `venv/` | The project's isolated environment |
| `requirements.txt` | The list of libraries to install |
| `README.md` | Explains what the project is and how to run it |
| `src/` | All your code |
| `main.py` | The starting point of the program |
| `utils.py` | Small reusable helper functions |
| `services/` | A package that groups related modules |

## Example: a reusable function

**📄 utils.py**

```python
def format_name(name):
    return name.title()
```

**📄 main.py**

```python
from utils import format_name

print(format_name("ali"))
```

```text
Ali
```

## Use the `__main__` guard

```python
def run():
    print("App running")

if __name__ == "__main__":
    run()
```

- ✔ Prevents automatic execution on import
- ✔ Makes the code reusable

---

# 14. Mini Project: Email Validator Package

Build a tiny package that checks whether an email looks valid.

```text
email_tool/
│
├── __init__.py
└── validator.py
```

**📄 email_tool/validator.py**

```python
def is_valid(email):
    return "@" in email and "." in email
```

**📄 main.py** (in the folder **next to** `email_tool/`)

```python
from email_tool.validator import is_valid

print(is_valid("test@gmail.com"))
print(is_valid("not-an-email"))
```

```text
True
False
```

> This is a **simple check only**. Real email validation is more complicated, but it is a good example of splitting code into a reusable package.

### Try it yourself

1. Make `is_valid` also require that `"@"` is **not** the first character.
2. Add a second function to `validator.py`, such as `get_domain(email)`.
3. Import both functions in `main.py`.

---

# 15. Final Summary

| Topic | Purpose |
|---|---|
| **Module** | A single file of reusable code |
| **Package** | A folder that groups modules |
| **venv** | An isolated environment for each project |
| **pip** | Installs libraries |
| **requirements.txt** | A list of the project's libraries |
| **Project structure** | Keeps code clean and reusable |

### Remember

1. A module is just a `.py` file. Import it with `import`.
2. Use `from module import name` for just a few names, and avoid `import *`.
3. Put demo or startup code under `if __name__ == "__main__":`.
4. Never name your own file after a built-in module (`math.py`, `random.py`).
5. Use a **virtual environment** for every project, and `pip freeze > requirements.txt` to record its libraries.
