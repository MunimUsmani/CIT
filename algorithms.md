# 🧮 Introduction to Algorithms and Problem Solving

An **algorithm** is a clear, step-by-step set of instructions for solving a problem. This short guide covers how to think in steps, how to break big problems into small ones, and the classic searching and sorting algorithms. **Every algorithm starts with why we use it**, then explains how it works.

> **Before you start:** this lesson uses functions, loops, [lists](lists.md), [sets](dictionaries_sets.md) and [recursion](recursions.md) (for merge sort).

## What You'll Learn

- What makes a good algorithm, and thinking step by step
- Searching and sorting basics (linear search, bubble sort, binary search, merge sort)
- Breaking down complex problems into smaller pieces
- Hands-on: solve a set of beginner algorithm challenges

## Table of Contents

1. [What Is an Algorithm?](#1-what-is-an-algorithm)
2. [Thinking Step by Step](#2-thinking-step-by-step)
3. [Breaking Down Problems](#3-breaking-down-problems)
4. [Comparing Algorithms: How Fast Is It?](#4-comparing-algorithms-how-fast-is-it)
5. [Searching Algorithms](#5-searching-algorithms)
6. [Sorting Algorithms](#6-sorting-algorithms)
7. [Choosing the Right Algorithm](#7-choosing-the-right-algorithm)
8. [Hands-On: Algorithm Challenges](#8-hands-on-algorithm-challenges)
9. [Summary](#9-summary)

---

# 1. What Is an Algorithm?

> **Analogy: a recipe.** A recipe lists exact steps in a fixed order to turn ingredients into a dish. An algorithm lists exact steps to turn **input** into **output**.

```text
INPUT  ->  [ step 1, step 2, step 3 ... ]  ->  OUTPUT
```

### What makes a good algorithm?

| Quality | Meaning |
|---|---|
| **Correct** | It gives the right answer for every valid input |
| **Clear** | Each step is precise, with no guessing |
| **Finite** | It always ends (no endless loop) |
| **Efficient** | It does not waste time or memory |
| **Handles edge cases** | It works for empty lists, one item, duplicates, negative numbers |

---

# 2. Thinking Step by Step

Before writing code, follow four steps:

1. **Understand** the problem. What is the input? What is the expected output?
2. **Plan** the steps in plain language (this is called **pseudocode**).
3. **Code** the plan.
4. **Test** with normal cases and edge cases, and **dry run** by hand if it fails.

### Example: find the largest number in a list

**Pseudocode:**

```text
1. Assume the first number is the largest so far
2. Look at each number in the list
3.     If it is bigger than the largest so far, it becomes the new largest
4. After the loop, the largest so far is the answer
```

**Code:**

```python
def find_largest(items):
    largest = items[0]
    for n in items:
        if n > largest:
            largest = n
    return largest

print(find_largest([4, 9, 2, 7]))
print(find_largest([-5, -2, -9]))
print(find_largest([8]))
```

**Output:**

```text
9
-2
8
```

The last two calls test **edge cases**: all negative numbers and a single item.

---

# 3. Breaking Down Problems

Big problems are easier when split into small pieces, each solved by **one small function**. This is called **decomposition**.

> **Analogy: building a house.** Nobody builds it in one step. You do the foundation, walls, roof and wiring separately, then put them together.

**Problem:** print a report for a list of test scores.

```text
Report
 ├── find the average
 ├── find the highest score
 ├── count how many passed
 └── print everything
```

```python
def average(scores):
    return sum(scores) / len(scores)

def highest(scores):
    return max(scores)

def count_passed(scores, pass_mark=50):
    count = 0
    for s in scores:
        if s >= pass_mark:
            count += 1
    return count

def print_report(scores):
    print("Average:", average(scores))
    print("Highest:", highest(scores))
    print("Passed:", count_passed(scores), "of", len(scores))

print_report([85, 42, 78, 35, 90])
```

**Output:**

```text
Average: 66.0
Highest: 90
Passed: 3 of 5
```

Each small function is easy to write, easy to test, and reusable.

---

# 4. Comparing Algorithms: How Fast Is It?

Two algorithms can both be correct, but one can be **much** faster. We compare them by how the number of steps **grows** as the input gets bigger (`n` is the number of items).

| Growth | Name | Feels like | Example |
|---|---|---|---|
| `n` | Linear | Double the data, double the time | Linear search |
| `log n` | Logarithmic | Double the data, **one** extra step | Binary search |
| `n²` | Quadratic | Double the data, **four times** the time | Bubble sort |
| `n log n` | Linearithmic | Slightly more than linear | Merge sort |

**Searching a sorted list (worst case):**

| Items | Linear search steps | Binary search steps |
|---:|---:|---:|
| 1,000 | 1,000 | 10 |
| 1,000,000 | 1,000,000 | 20 |
| 1,000,000,000 | 1,000,000,000 | 30 |

---

# 5. Searching Algorithms

## 5.1 Linear Search

**Why it is used**

- It is the **simplest** way to find an item, and it works on **any** list, sorted or not.
- Fine for **small lists** or when you will only search once.
- Example: finding a name in a short, unsorted attendance list.

**How it works:** check every item, one by one, from the start. Stop when you find it. If you reach the end, it is not there.

```python
def linear_search(items, target):
    for i in range(len(items)):
        if items[i] == target:
            return i
    return -1

numbers = [7, 3, 9, 1, 5]

print(linear_search(numbers, 9))
print(linear_search(numbers, 4))
```

**Output:**

```text
2
-1
```

It returns the **index**, or `-1` when the item is not found.

## 5.2 Binary Search

**Why it is used**

- It is **dramatically faster** than linear search on big lists: about 20 steps for a million items.
- It powers dictionary lookups, phone contact search, and finding a word in a sorted database.
- **The catch:** the list **must already be sorted**.

> **Analogy: the number guessing game.** "Guess a number from 1 to 100." If you always guess the middle and are told higher or lower, you find it in about 7 guesses.

**How it works:** look at the **middle** item. If it is the target, done. If the target is bigger, throw away the left half. If smaller, throw away the right half. Repeat on what remains.

```python
def binary_search(items, target):
    low = 0
    high = len(items) - 1

    while low <= high:
        mid = (low + high) // 2
        if items[mid] == target:
            return mid
        elif items[mid] < target:
            low = mid + 1
        else:
            high = mid - 1

    return -1

numbers = [1, 3, 5, 7, 9, 11, 13, 15]

print(binary_search(numbers, 11))
print(binary_search(numbers, 4))
```

**Output:**

```text
5
-1
```

**Trace for target `11` in `[1, 3, 5, 7, 9, 11, 13, 15]`:**

| Step | low | high | mid | `items[mid]` | Decision |
|:---:|:---:|:---:|:---:|:---:|---|
| 1 | 0 | 7 | 3 | 7 | 7 < 11, search the **right** half (`low = 4`) |
| 2 | 4 | 7 | 5 | 11 | **Found** at index 5 |

| | Linear search | Binary search |
|---|---|---|
| Needs a sorted list? | No | **Yes** |
| Speed | Slow on big lists | Very fast |
| Code | Very simple | A little trickier |

---

# 6. Sorting Algorithms

**Why sorting matters:** sorted data is easier to read (leaderboards, names A to Z), makes **binary search** possible, and makes duplicates and patterns easy to spot.

## 6.1 Bubble Sort

**Why it is used**

- It is the **easiest sorting algorithm to understand**, so it is the classic first one to learn.
- It is too slow for big lists, so it is mostly for **learning**.

**How it works:** compare each pair of neighbours and **swap** them if they are in the wrong order. After each pass, the biggest unsorted item has "bubbled up" to its place at the end. Repeat until a pass makes no swaps.

```python
def bubble_sort(items):
    n = len(items)
    for i in range(n - 1):
        swapped = False
        for j in range(n - 1 - i):
            if items[j] > items[j + 1]:
                items[j], items[j + 1] = items[j + 1], items[j]
                swapped = True
        print("After pass", i + 1, ":", items)
        if not swapped:
            break
    return items

print(bubble_sort([5, 1, 4, 2, 8]))
```

**Output:**

```text
After pass 1 : [1, 4, 2, 5, 8]
After pass 2 : [1, 2, 4, 5, 8]
After pass 3 : [1, 2, 4, 5, 8]
[1, 2, 4, 5, 8]
```

The `print` inside the loop is only to show each pass. The `swapped` flag stops early if the list is already sorted.

## 6.2 Merge Sort

**Why it is used**

- It is **fast and reliable** (`n log n`) even on large lists, unlike bubble sort.
- It is a classic example of **divide and conquer**, and it uses **recursion**.
- Sorting algorithms in real software (such as Python's own `sort()`) are built on similar ideas.

> **Analogy: sorting a pile of exam papers.** Split the pile in half again and again until each pile has one paper (a single paper is already sorted). Then merge the small sorted piles back together, always taking the smaller top paper first.

**How it works:**

1. **Split** the list into two halves.
2. **Sort** each half (by calling merge sort again, which is recursion).
3. **Merge** the two sorted halves into one sorted list.

```text
              [38, 27, 43, 3]
             /               \
        [38, 27]           [43, 3]          <- split
        /     \            /     \
     [38]    [27]       [43]     [3]        <- single items (the base case)
        \     /            \     /
        [27, 38]           [3, 43]          <- merge
             \               /
           [3, 27, 38, 43]                  <- merge
```

```python
def merge(left, right):
    result = []
    i = 0
    j = 0

    while i < len(left) and j < len(right):
        if left[i] <= right[j]:
            result.append(left[i])
            i += 1
        else:
            result.append(right[j])
            j += 1

    result.extend(left[i:])
    result.extend(right[j:])
    return result

def merge_sort(items):
    if len(items) <= 1:
        return items

    middle = len(items) // 2
    left = merge_sort(items[:middle])
    right = merge_sort(items[middle:])
    return merge(left, right)

print(merge([3, 27], [10, 43]))
print(merge_sort([38, 27, 43, 3, 9, 82, 10]))
```

**Output:**

```text
[3, 10, 27, 43]
[3, 9, 10, 27, 38, 43, 82]
```

`merge()` is where the sorting happens. It compares the **front** of each sorted list and takes the smaller one.

## 6.3 In real programs, use the built-in sort

```python
numbers = [5, 1, 4, 2, 8]

print(sorted(numbers))
print(sorted(numbers, reverse=True))
```

**Output:**

```text
[1, 2, 4, 5, 8]
[8, 5, 4, 2, 1]
```

Python's `sorted()` and `list.sort()` are faster than anything you will write by hand. Learn the algorithms to **understand** how sorting works and to solve interview and exam problems.

---

# 7. Choosing the Right Algorithm

| Algorithm | Type | Speed | Needs sorted input? | Why or when to use it |
|---|---|---|:---:|---|
| **Linear search** | Search | `n` | No | Small or unsorted data, one-time search |
| **Binary search** | Search | `log n` | **Yes** | Large sorted data, many searches |
| **Bubble sort** | Sort | `n²` | No | Learning and tiny lists |
| **Selection sort** | Sort | `n²` | No | Learning: repeatedly pick the smallest item and place it first |
| **Insertion sort** | Sort | `n²` | No | Small or nearly sorted lists: insert each item into its place, like sorting playing cards in your hand |
| **Merge sort** | Sort | `n log n` | No | Large lists, stable and predictable speed |
| **Quick sort** | Sort | `n log n` on average | No | Very fast in practice: pick a "pivot", put smaller items on its left and bigger on its right, repeat |

> **Rule of thumb:** small or unsorted data, keep it simple. Large and sorted, use binary search. Large and unsorted, sort it with a fast algorithm (or Python's `sorted()`) and then search.

---

# 8. Hands-On: Algorithm Challenges

For each challenge: **understand** the problem, write **pseudocode**, then code it, then test with edge cases. Click **Solution** to check.

### Challenge 1. Smallest and largest in one pass

Write `min_max(items)` that returns **both** the smallest and the largest number using a single loop (no `min()` or `max()`).

<details>
<summary>Solution</summary>

```python
def min_max(items):
    smallest = items[0]
    largest = items[0]
    for n in items:
        if n < smallest:
            smallest = n
        if n > largest:
            largest = n
    return smallest, largest

print(min_max([4, 9, 1, 7]))
```

**Output:**

```text
(1, 9)
```

</details>

### Challenge 2. Is the list sorted?

Write `is_sorted(items)` that returns `True` if the list is in ascending order. Test with `[1, 2, 2, 5]` and `[3, 1]`.

<details>
<summary>Solution</summary>

```python
def is_sorted(items):
    for i in range(len(items) - 1):
        if items[i] > items[i + 1]:
            return False
    return True

print(is_sorted([1, 2, 2, 5]))
print(is_sorted([3, 1]))
```

**Output:**

```text
True
False
```

</details>

### Challenge 3. Second largest

Write `second_largest(items)` that returns the second largest **different** value. Test with `[4, 9, 1, 7, 9]` (answer: `7`).

<details>
<summary>Solution</summary>

```python
def second_largest(items):
    largest = items[0]
    second = None
    for n in items:
        if n > largest:
            second = largest
            largest = n
        elif n != largest and (second is None or n > second):
            second = n
    return second

print(second_largest([4, 9, 1, 7, 9]))
```

**Output:**

```text
7
```

</details>

### Challenge 4. Reverse in place

Reverse a list **without** using `reverse()` or slicing. Use two positions, one at each end, swapping and moving towards the middle.

<details>
<summary>Solution</summary>

```python
def reverse_in_place(items):
    left = 0
    right = len(items) - 1
    while left < right:
        items[left], items[right] = items[right], items[left]
        left += 1
        right -= 1

numbers = [1, 2, 3, 4, 5]
reverse_in_place(numbers)
print(numbers)
```

**Output:**

```text
[5, 4, 3, 2, 1]
```

</details>

### Challenge 5. Pair with a given sum

Write `has_pair_with_sum(items, target)` that returns `True` if any **two** numbers in the list add up to `target`. Test with `[2, 7, 11, 15]` and targets `9` and `10`. *Hint: a set makes this fast.*

<details>
<summary>Solution</summary>

```python
def has_pair_with_sum(items, target):
    seen = set()
    for n in items:
        if target - n in seen:
            return True
        seen.add(n)
    return False

print(has_pair_with_sum([2, 7, 11, 15], 9))
print(has_pair_with_sum([2, 7, 11, 15], 10))
```

**Output:**

```text
True
False
```

For each number, we ask "have I already seen the partner that completes the sum?" Checking a set is fast.

</details>

### Challenge 6. Merge two sorted lists

Write `merge_sorted(a, b)` that merges two already-sorted lists into one sorted list **without** using `sort()`. (This is the heart of merge sort.)

<details>
<summary>Solution</summary>

```python
def merge_sorted(a, b):
    result = []
    i = 0
    j = 0
    while i < len(a) and j < len(b):
        if a[i] <= b[j]:
            result.append(a[i])
            i += 1
        else:
            result.append(b[j])
            j += 1
    result.extend(a[i:])
    result.extend(b[j:])
    return result

print(merge_sorted([1, 4, 9], [2, 3, 10]))
```

**Output:**

```text
[1, 2, 3, 4, 9, 10]
```

</details>

### Challenge 7 (Challenge). Count the steps

Change `binary_search` so that it returns **two** things: the index and the number of steps it took. Search for `73` in `list(range(1, 101))`, then compare with how many steps linear search needs.

<details>
<summary>Solution</summary>

```python
def binary_search_steps(items, target):
    low = 0
    high = len(items) - 1
    steps = 0

    while low <= high:
        steps += 1
        mid = (low + high) // 2
        if items[mid] == target:
            return mid, steps
        elif items[mid] < target:
            low = mid + 1
        else:
            high = mid - 1

    return -1, steps

numbers = list(range(1, 101))

index, steps = binary_search_steps(numbers, 73)
print("Binary search: index", index, "in", steps, "steps")
print("Linear search would need", numbers.index(73) + 1, "steps")
```

**Output:**

```text
Binary search: index 72 in 6 steps
Linear search would need 73 steps
```

Binary search needs a handful of steps, while linear search needs 73.

</details>

---

# 9. Summary

| Idea | Remember |
|---|---|
| Algorithm | Clear, finite, step-by-step instructions |
| Good algorithm | Correct, clear, finite, efficient, handles edge cases |
| Problem solving | Understand, plan (pseudocode), code, test |
| Decomposition | Split a big problem into small functions |
| Linear search | Check every item. Works on any list |
| Binary search | Halve a **sorted** list each step. Very fast |
| Bubble sort | Swap neighbours. Simple but slow |
| Merge sort | Split, sort each half, merge. Fast and uses recursion |
| In real code | Use `sorted()` and `list.sort()` |

**Golden rules**

1. Plan in plain language before you code.
2. Test the edge cases: empty, one item, duplicates, negatives.
3. Binary search only works on **sorted** data.
4. A correct algorithm is good. A correct **and efficient** algorithm is better.
