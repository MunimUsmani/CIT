# 🌐 APIs for Beginners, Part 1: Understanding and Fetching APIs

How programs talk to each other over the internet, explained **one small step at a time**. By the end you will know what an API is, what a request and a response contain, and how to **fetch data from an online API in Python**.

> **Series:** **Part 1: API basics and fetching** (this file) → [Part 2: Building a backend with FastAPI](fastapi_backend.md)
>
> **Before you start:** this lesson uses functions, dictionaries, lists, loops, [error handling](error_handling.md) and the [JSON](files.md) format.

## What You'll Learn

- What an API is and why it exists
- The parts of a request: URL, method, query parameters, headers and body
- The parts of a response: status code, headers and body
- How to read JSON data in Python
- How to fetch data from an online API and handle errors

## Where Can I Run the Code?

Most of this lesson runs **anywhere**. The "fetch from the internet" examples need a Python that is **allowed to use the internet**.

| Where | Offline examples | Internet examples |
|---|:---:|:---:|
| **VS Code on your computer** | ✅ | ✅ Best choice |
| **Google Colab** | ✅ | ✅ |
| **Basic online compilers** | ✅ | ⚠️ Many block internet access |

**Test your environment first:**

```python
import urllib.request

try:
    urllib.request.urlopen("https://example.com", timeout=5)
    print("Internet works here!")
except Exception as error:
    print("No internet access here:", error)
```

If it says `No internet access`, do the **offline examples and practice** in an online compiler, and run the internet examples in VS Code or Google Colab.

> **Why not `requests`?** Most examples online use the `requests` library, but it is **not built into Python**. Many online compilers do not have it installed. This lesson uses **`urllib`**, which comes with every Python, so there is nothing to install. Section 12 shows the `requests` version for when you work on your own computer.

## Table of Contents

1. [The Big Picture](#1-the-big-picture)
2. [What Is an API?](#2-what-is-an-api)
3. [The Request and the Response](#3-the-request-and-the-response)
4. [Part of a Request 1: The URL](#4-part-of-a-request-1-the-url)
5. [Part of a Request 2: The Method](#5-part-of-a-request-2-the-method)
6. [Part of a Request 3: Query Parameters](#6-part-of-a-request-3-query-parameters)
7. [Part of a Request 4: Headers](#7-part-of-a-request-4-headers)
8. [Part of a Request 5: The Body](#8-part-of-a-request-5-the-body)
9. [The Response: Status Code, Headers, Body](#9-the-response-status-code-headers-body)
10. [JSON: The Language of APIs](#10-json-the-language-of-apis)
11. [Fetching Your First API in Python](#11-fetching-your-first-api-in-python)
12. [The Same Thing with `requests`](#12-the-same-thing-with-requests)
13. [Handling Errors](#13-handling-errors)
14. [Reading API Documentation](#14-reading-api-documentation)
15. [Mini Project: User Directory](#15-mini-project-user-directory)
16. [Practice Problems](#16-practice-problems)
17. [Summary](#17-summary)

---

# 1. The Big Picture

When you open Instagram, check the weather or order food, **your phone does not hold all that information**. It asks a **server**, a computer somewhere on the internet, and the server sends the answer back.

```text
   YOU (the client)                          THE SERVER
  ┌──────────────┐    "Give me the weather"   ┌──────────────┐
  │ phone / app  │ ─────────────────────────► │  a computer  │
  │ browser      │ ◄───────────────────────── │  with data   │
  │ Python script│    "It is 31°C and sunny"  │              │
  └──────────────┘                            └──────────────┘
```

| Word | Meaning |
|---|---|
| **Client** | The one who **asks**: your browser, your phone app or your Python program |
| **Server** | The one who **answers**: a computer that holds data and rules |

> **Analogy: a restaurant.** You (the client) sit at the table. The **kitchen** (the server) has the food. You do not walk into the kitchen. You talk to the **waiter**. That waiter is the API.

---

# 2. What Is an API?

**API** stands for **Application Programming Interface**. Do not worry about the long name. The idea is simple:

> **An API is a set of rules that lets one program ask another program for something.**

Back to the restaurant:

| Restaurant | Web API |
|---|---|
| The menu lists what you may order | The API **documentation** lists what you may ask for |
| You tell the waiter your order | Your program sends a **request** |
| The waiter brings the dish | The server sends a **response** |
| You never see the kitchen | You never see how the server works inside |

### A web page vs an API

| When you open a website | When a program calls an API |
|---|---|
| The server sends a **pretty page** (HTML) made for **human eyes** | The server sends **plain data** (JSON) made for **programs** |

### Where do you meet APIs?

| What you do | The API behind it |
|---|---|
| Check the weather on your phone | A weather API gives the temperature |
| Pay online | A payment API handles the money |
| Log in with Google | Google's login API confirms who you are |
| See a map in a delivery app | A maps API draws the route |

---

# 3. The Request and the Response

Every API conversation has exactly two steps:

```text
1.  The client sends a REQUEST      ──►
2.  The server sends a RESPONSE     ◄──
```

> **Analogy: sending a letter and getting a reply.**

| | A letter | A request or response |
|---|---|---|
| **Where it goes** | The address on the envelope | The **URL** |
| **What you want** | "Please send me your brochure" | The **method** (such as GET) |
| **Notes on the outside** | "Urgent", "Fragile" | The **headers** |
| **The letter inside** | The message | The **body** |
| **The reply's stamp** | "Delivered" or "Address unknown" | The **status code** |

In the next sections we look at each part, **one at a time**.

---

# 4. Part of a Request 1: The URL

The **URL** is the **address** of the thing you want.

```text
https://jsonplaceholder.typicode.com/posts?userId=1&_limit=3
```

| Part | Example | Meaning |
|---|---|---|
| **Protocol** | `https://` | How to talk. `https` is the **secure** version |
| **Domain** | `jsonplaceholder.typicode.com` | **Which server** to talk to |
| **Endpoint (path)** | `/posts` | **Which thing** on that server |
| **Query string** | `?userId=1&_limit=3` | **Extra options** (section 6) |

An **endpoint** is one specific address on an API that gives you one kind of thing:

| Endpoint | What you get |
|---|---|
| `/posts` | A list of blog posts |
| `/posts/1` | Just post number 1 |
| `/users` | A list of users |

Python can split a URL into these parts for you:

```python
from urllib.parse import urlparse

url = "https://jsonplaceholder.typicode.com/posts?userId=1&_limit=3"
parts = urlparse(url)

print("Protocol:", parts.scheme)
print("Domain:", parts.netloc)
print("Endpoint:", parts.path)
print("Query:", parts.query)
```

**Output:**

```text
Protocol: https
Domain: jsonplaceholder.typicode.com
Endpoint: /posts
Query: userId=1&_limit=3
```

> **Pause and think:** in `https://api.school.com/students/Ali`, which part is the domain, and which part is the endpoint?
>
> *(Domain: `api.school.com`. Endpoint: `/students/Ali`.)*

---

# 5. Part of a Request 2: The Method

The **method** tells the server **what you want to do**. Think of a **library**:

| Method | What you want | Library example |
|---|---|---|
| **GET** | **Read** something | Look at a book |
| **POST** | **Create** something new | Donate a new book |
| **PUT** | **Replace or update** something | Swap a book for a newer edition |
| **DELETE** | **Remove** something | Take a book off the shelf |

The **same address** can be used with different methods:

```text
GET    /books/5     ->  show me book 5
PUT    /books/5     ->  update book 5
DELETE /books/5     ->  remove book 5
```

> **In this lesson we only use `GET`**, because we are **reading** data from someone else's API. In [Part 2](fastapi_backend.md) you will build your own API and use all four methods.

When you type a web address in your browser and press Enter, your browser sends a **GET** request.

---

# 6. Part of a Request 3: Query Parameters

**Query parameters** are **filters or options** that you add to the end of a URL. Think of ordering a pizza: *"a pizza (the endpoint), but with no onions, large size (the options)."*

```text
/posts?userId=1&_limit=3
       └──┬───┘ └───┬───┘
        1st       2nd
     parameter  parameter
```

| Rule | Example |
|---|---|
| A question mark `?` starts them | `/posts?userId=1` |
| Each one is `name=value` | `userId=1` |
| `&` joins several | `?userId=1&_limit=3` |

This request means: *"Give me the posts, but only those with `userId` equal to `1`, and only 3 of them."*

You can build the query string in Python instead of typing it by hand:

```python
from urllib.parse import urlencode

options = {"userId": 1, "_limit": 3}
query = urlencode(options)

print(query)
print("https://jsonplaceholder.typicode.com/posts?" + query)
```

**Output:**

```text
userId=1&_limit=3
https://jsonplaceholder.typicode.com/posts?userId=1&_limit=3
```

`urlencode` takes a **dictionary** and turns it into `name=value&name=value`. It also fixes special characters such as spaces for you.

---

# 7. Part of a Request 4: Headers

**Headers** are **extra notes** that travel with a request. They are like the writing on the **outside of an envelope**: "fragile", "urgent", "I can read English".

Each header is a **name and a value**, just like a dictionary entry.

```python
headers = {
    "Accept": "application/json",
    "User-Agent": "my-python-script",
}

for name, value in headers.items():
    print(name, "->", value)
```

**Output:**

```text
Accept -> application/json
User-Agent -> my-python-script
```

| Header | What it says | Example |
|---|---|---|
| `Accept` | "I would like the answer in this format" | `application/json` |
| `Content-Type` | "The data I am sending is in this format" | `application/json` |
| `User-Agent` | "This is who I am" | `my-python-script` |
| `Authorization` | "Here is my secret key or token" | `Bearer abc123` |

You do **not** need headers for most simple `GET` requests. You mainly meet them when an API asks for a **key** (`Authorization`) or when you **send data** (`Content-Type`).

---

# 8. Part of a Request 5: The Body

The **body** is the **letter inside the envelope**: the actual **data you are sending** to the server.

| Method | Has a body? | Why |
|---|:---:|---|
| **GET** | No | You are only asking |
| **POST** | **Yes** | You send the new thing to create |
| **PUT** | **Yes** | You send the new version |
| **DELETE** | No | You only say what to remove |

A body is usually written in **JSON**. For example, to create a new post you might send:

```python
import json

new_post = {"title": "My first post", "userId": 1}
body = json.dumps(new_post)

print(body)
print(type(body))
```

**Output:**

```text
{"title": "My first post", "userId": 1}
<class 'str'>
```

`json.dumps()` turns a Python dictionary **into JSON text**. Since this lesson only **reads** data (GET), you will not send bodies yet. In Part 2 you will.

---

# 9. The Response: Status Code, Headers, Body

The server answers with a **response**. It also has three parts:

| Part | Meaning | Letter analogy |
|---|---|---|
| **Status code** | A number saying **how it went** | The stamp: "Delivered" or "Address unknown" |
| **Headers** | Notes about the answer | The writing on the reply envelope |
| **Body** | The **data** you asked for | The reply letter itself |

A raw response looks like this:

```text
HTTP/1.1 200 OK
Content-Type: application/json

{
  "id": 1,
  "title": "sunt aut facere repellat provident occaecati excepturi optio reprehenderit"
}
```

| Line | Part |
|---|---|
| `200 OK` | The **status code** |
| `Content-Type: application/json` | A **header** (it says the body is JSON) |
| `{ ... }` | The **body** |

## Status codes

The **first digit** tells you the story:

| Starts with | Meaning | Think of it as |
|:---:|---|---|
| **2** | Success | ✅ "Done!" |
| **4** | **Your** mistake | ❌ "You asked wrongly" |
| **5** | **Server's** mistake | 💥 "We broke something" |

The ones you will see most:

| Code | Name | Meaning |
|:---:|---|---|
| **200** | OK | Everything worked |
| **201** | Created | A new item was created |
| **400** | Bad Request | The request was wrong or incomplete |
| **401** | Unauthorized | You need to log in or send a key |
| **403** | Forbidden | You are not allowed to do this |
| **404** | Not Found | That address or item does not exist |
| **500** | Server Error | The server has a bug |

> **Pause and think:** you request `/posts/99999` and the post does not exist. Which status code do you expect?
>
> *(404. The thing was not found.)*

---

# 10. JSON: The Language of APIs

APIs send their data as **JSON**. It looks very much like Python **dictionaries and lists**. You met JSON in the files lesson.

```text
{
  "name": "Ali",
  "age": 15,
  "scores": [85, 90, 78],
  "address": {"city": "Karachi"},
  "active": true
}
```

| JSON | Becomes this in Python |
|---|---|
| `{ ... }` (object) | `dict` |
| `[ ... ]` (array) | `list` |
| `"text"` | `str` |
| `15`, `3.5` | `int`, `float` |
| `true` / `false` | `True` / `False` |
| `null` | `None` |

## Turning JSON text into Python data

`json.loads()` (**l**oad **s**tring) converts JSON **text** into Python **data**.

```python
import json

text = '{"name": "Ali", "age": 15, "scores": [85, 90, 78], "address": {"city": "Karachi"}, "active": true}'

data = json.loads(text)

print(type(data))
print(data["name"])
print(data["scores"])
print(data["active"])
```

**Output:**

```text
<class 'dict'>
Ali
[85, 90, 78]
True
```

## Reading nested data

JSON can have **dictionaries inside dictionaries** and **lists inside dictionaries**. Take it **one step at a time**:

```python
import json

text = '{"name": "Ali", "scores": [85, 90, 78], "address": {"city": "Karachi"}}'
data = json.loads(text)

print(data["scores"][1])
print(data["address"]["city"])
```

**Output:**

```text
90
Karachi
```

| Code | Step by step |
|---|---|
| `data["scores"][1]` | Get `"scores"` (a list), then take the item at **index 1** → `90` |
| `data["address"]["city"]` | Get `"address"` (a dictionary), then get `"city"` from it → `"Karachi"` |

## A list of items

Many APIs return a **list of dictionaries**. Loop through it:

```python
import json

text = '[{"id": 1, "title": "First post"}, {"id": 2, "title": "Second post"}]'
posts = json.loads(text)

print(len(posts))
for post in posts:
    print(post["id"], post["title"])
```

**Output:**

```text
2
1 First post
2 Second post
```

> **Pause and think:** what would `posts[0]["title"]` give? *(`"First post"`: the first item, then its `"title"`.)*

---

# 11. Fetching Your First API in Python

Now we put it together. We will fetch a **real post** from **JSONPlaceholder**, a free practice API that needs no key and no sign-up.

```text
https://jsonplaceholder.typicode.com/posts/1
```

> **Tip:** paste that URL into your **browser**. You will see the JSON. A browser is just a client that sends a GET request.

## The code

```python
import json
import urllib.request

url = "https://jsonplaceholder.typicode.com/posts/1"

with urllib.request.urlopen(url, timeout=5) as response:
    print(response.status)
    body = response.read().decode("utf-8")

data = json.loads(body)
print(data)
```

Example output (the real text may differ slightly):

```text
200
{'userId': 1, 'id': 1, 'title': 'sunt aut facere repellat provident occaecati excepturi optio reprehenderit', 'body': 'quia et suscipit\nsuscipit recusandae consequuntur expedita et cum\nreprehenderit molestiae ut ut quas totam\nnostrum rerum est autem sunt rem eveniet architecto'}
```

## What each line does

| Line | What it does |
|---|---|
| `import json` | Lets us convert JSON text into Python data |
| `import urllib.request` | Python's **built-in** tool for requesting URLs (no install needed) |
| `url = "..."` | The address of the endpoint |
| `with urllib.request.urlopen(url, timeout=5) as response:` | **Sends the GET request** and gives us the `response`. `timeout=5` means "give up after 5 seconds". `with` closes the connection for us (like with files) |
| `print(response.status)` | The **status code**: `200` means success |
| `body = response.read().decode("utf-8")` | Reads the **body**. It arrives as raw **bytes**, so `.decode("utf-8")` turns it into normal **text** |
| `data = json.loads(body)` | Turns the JSON **text** into a Python **dictionary** |
| `print(data)` | Now `data` is an ordinary dictionary |

The journey of the data:

```text
server  ──►  raw bytes  ──decode──►  JSON text  ──json.loads──►  Python dict
```

## Using the data

Once it is a dictionary, you already know how to use it:

```python
import json
import urllib.request

url = "https://jsonplaceholder.typicode.com/posts/1"

with urllib.request.urlopen(url, timeout=5) as response:
    data = json.loads(response.read().decode("utf-8"))

print("Post number:", data["id"])
print("Written by user:", data["userId"])
print("Title:", data["title"])
```

```text
Post number: 1
Written by user: 1
Title: sunt aut facere repellat provident occaecati excepturi optio reprehenderit
```

## Peeking at the headers

The response has **headers** too:

```python
import urllib.request

url = "https://jsonplaceholder.typicode.com/posts/1"

with urllib.request.urlopen(url, timeout=5) as response:
    print("Status:", response.status)
    print("Content type:", response.getheader("Content-Type"))
```

```text
Status: 200
Content type: application/json; charset=utf-8
```

## Fetching a list with query parameters

Combine what you learned: an endpoint that returns a **list**, plus **query parameters** to filter it.

```python
import json
import urllib.request
from urllib.parse import urlencode

base_url = "https://jsonplaceholder.typicode.com/posts"
options = {"userId": 1, "_limit": 3}

url = base_url + "?" + urlencode(options)
print("Requesting:", url)

with urllib.request.urlopen(url, timeout=5) as response:
    posts = json.loads(response.read().decode("utf-8"))

print("Posts received:", len(posts))
for post in posts:
    print(post["id"], "-", post["title"])
```

```text
Requesting: https://jsonplaceholder.typicode.com/posts?userId=1&_limit=3
Posts received: 3
1 - sunt aut facere repellat provident occaecati excepturi optio reprehenderit
2 - qui est esse
3 - ea molestias quasi exercitationem repellat qui ipsa sit aut
```

> **`_limit`** is a feature of this practice API. Different APIs have different parameters. That is why you read the documentation (section 14).

## Sending a header with your request

To add headers, wrap the URL in a `Request` object:

```python
import json
import urllib.request

url = "https://jsonplaceholder.typicode.com/users/1"
request = urllib.request.Request(url, headers={"Accept": "application/json"})

with urllib.request.urlopen(request, timeout=5) as response:
    user = json.loads(response.read().decode("utf-8"))

print(user["name"])
print(user["address"]["city"])
print(user["company"]["name"])
```

```text
Leanne Graham
Gwenborough
Romaguera-Crona
```

---

# 12. The Same Thing with `requests`

Most tutorials use the **`requests`** library. It is shorter, but it is **not built in**, so you must install it first. Use it when you work on your own computer, in a virtual environment.

```bash
pip install requests
```

```python
import requests

response = requests.get("https://jsonplaceholder.typicode.com/posts/1", timeout=5)

print(response.status_code)
print(response.json())
```

| | `urllib` (built in) | `requests` (install it) |
|---|---|---|
| Install needed? | **No** | `pip install requests` |
| Works in every online compiler? | If internet is allowed | Often **not installed** |
| Get JSON | `json.loads(response.read().decode("utf-8"))` | `response.json()` |
| Status code | `response.status` | `response.status_code` |
| Add query parameters | `urlencode(...)` | `params={...}` |
| Best for | Learning, scripts with no installs | Real projects (Part 2 uses it) |

Both do the same job: send a request and give you the response.

---

# 13. Handling Errors

Things go wrong when you call an API: the **internet is down**, the **server is down**, or the **thing does not exist**. A good program handles it instead of crashing. This is the `try` / `except` you learned.

| Exception | When it happens |
|---|---|
| `urllib.error.HTTPError` | The server **answered**, but with an error status (such as **404**) |
| `urllib.error.URLError` | We could **not reach** the server at all (no internet, wrong domain) |

```python
import json
import urllib.request
import urllib.error

url = "https://jsonplaceholder.typicode.com/posts/99999"

try:
    with urllib.request.urlopen(url, timeout=5) as response:
        data = json.loads(response.read().decode("utf-8"))
        print(data)
except urllib.error.HTTPError as error:
    print("The server answered with an error:", error.code)
except urllib.error.URLError as error:
    print("Could not reach the server:", error.reason)
```

```text
The server answered with an error: 404
```

### A reusable helper function

Put the error handling inside a **function** and reuse it everywhere:

```python
import json
import urllib.request
import urllib.error

def fetch_json(url):
    try:
        with urllib.request.urlopen(url, timeout=5) as response:
            return json.loads(response.read().decode("utf-8"))
    except urllib.error.HTTPError as error:
        print("The server answered with an error:", error.code)
    except urllib.error.URLError as error:
        print("Could not reach the server:", error.reason)
    return None

user = fetch_json("https://jsonplaceholder.typicode.com/users/1")
if user is not None:
    print("Found:", user["name"])

missing = fetch_json("https://jsonplaceholder.typicode.com/users/9999")
print(missing)
```

```text
Found: Leanne Graham
The server answered with an error: 404
None
```

The function **returns the data**, or `None` if something went wrong. The caller checks `if user is not None`.

---

# 14. Reading API Documentation

Every API has **documentation** that tells you how to use it. When you meet a new API, look for these things:

| Look for | Example (JSONPlaceholder) |
|---|---|
| **Base URL** | `https://jsonplaceholder.typicode.com` |
| **Endpoints** | `/posts`, `/users`, `/todos`, `/comments`, `/albums`, `/photos` |
| **Methods allowed** | GET to read, plus POST, PUT, DELETE |
| **Parameters** | `?userId=1`, `?_limit=5` |
| **Authentication** | Does it need an API key? (this one does not) |
| **Example response** | What the JSON looks like, so you know the keys |
| **Limits** | Some APIs allow only a number of requests per minute |

> **Tip for any new API:** first open an example URL in your **browser** and look at the JSON. Find the keys you need *before* you write code.

---

# 15. Mini Project: User Directory

Fetch users from the API and print a small directory. It uses a **function**, a **loop**, **nested dictionaries** and **error handling**.

```python
import json
import urllib.request
import urllib.error

def fetch_json(url):
    try:
        with urllib.request.urlopen(url, timeout=5) as response:
            return json.loads(response.read().decode("utf-8"))
    except urllib.error.HTTPError as error:
        print("The server answered with an error:", error.code)
    except urllib.error.URLError as error:
        print("Could not reach the server:", error.reason)
    return None

users = fetch_json("https://jsonplaceholder.typicode.com/users?_limit=3")

if users is None:
    print("Could not load the users.")
else:
    print("===== User Directory =====")
    for user in users:
        print(user["id"], "|", user["name"], "|", user["address"]["city"])
    print("Total:", len(users))
```

```text
===== User Directory =====
1 | Leanne Graham | Gwenborough
2 | Ervin Howell | Wisokyburgh
3 | Clementine Bauch | McKenziehaven
Total: 3
```

**Extension ideas:**

1. Also print each user's email and company name.
2. Ask the user which `id` to look up, and fetch `/users/<id>`.
3. Fetch `/todos?userId=1` and count how many tasks are completed (`"completed": true`).

---

# 16. Practice Problems

Try each one yourself first. Click **Solution** to check your answer.

## Offline problems (work in any online compiler)

### Q1. Read a value

Given this JSON text, print the user's `name` and the **second** hobby.

```python
text = '{"name": "Sara", "age": 14, "hobbies": ["chess", "drawing", "coding"]}'
```

<details>
<summary>Solution</summary>

```python
import json

text = '{"name": "Sara", "age": 14, "hobbies": ["chess", "drawing", "coding"]}'
data = json.loads(text)

print(data["name"])
print(data["hobbies"][1])
```

**Output:**

```text
Sara
drawing
```

</details>

### Q2. Nested data

From this JSON text, print the **city** and the **number of items** in the `scores` list.

```python
text = '{"student": {"name": "Bilal", "city": "Lahore"}, "scores": [70, 80, 90, 100]}'
```

<details>
<summary>Solution</summary>

```python
import json

text = '{"student": {"name": "Bilal", "city": "Lahore"}, "scores": [70, 80, 90, 100]}'
data = json.loads(text)

print(data["student"]["city"])
print(len(data["scores"]))
```

**Output:**

```text
Lahore
4
```

</details>

### Q3. A list of items

This JSON text is a list of products. Print each product as `name costs price`, and then print the **total price** of all products.

```python
text = '[{"name": "pen", "price": 20}, {"name": "book", "price": 150}, {"name": "bag", "price": 900}]'
```

<details>
<summary>Solution</summary>

```python
import json

text = '[{"name": "pen", "price": 20}, {"name": "book", "price": 150}, {"name": "bag", "price": 900}]'
products = json.loads(text)

total = 0
for product in products:
    print(product["name"], "costs", product["price"])
    total += product["price"]

print("Total:", total)
```

**Output:**

```text
pen costs 20
book costs 150
bag costs 900
Total: 1070
```

</details>

### Q4. Build a URL

Use `urlencode` to build the URL for `https://jsonplaceholder.typicode.com/comments` with the query parameters `postId=2` and `_limit=5`.

<details>
<summary>Solution</summary>

```python
from urllib.parse import urlencode

base_url = "https://jsonplaceholder.typicode.com/comments"
query = urlencode({"postId": 2, "_limit": 5})

print(base_url + "?" + query)
```

**Output:**

```text
https://jsonplaceholder.typicode.com/comments?postId=2&_limit=5
```

</details>

### Q5. Which method and status code?

For each situation, which **method** and which **status code** would you expect?

1. Read the list of users.
2. Create a new post successfully.
3. Delete a post that does not exist.
4. Ask for a page that needs a login, without logging in.

<details>
<summary>Solution</summary>

1. `GET`, status **200**
2. `POST`, status **201**
3. `DELETE`, status **404**
4. Any method, status **401** (Unauthorized)

</details>

## Internet problems (need internet access)

### Q6. Fetch a todo

Fetch `https://jsonplaceholder.typicode.com/todos/1`, then print its `title` and whether it is `completed`.

<details>
<summary>Solution</summary>

```python
import json
import urllib.request

url = "https://jsonplaceholder.typicode.com/todos/1"

with urllib.request.urlopen(url, timeout=5) as response:
    todo = json.loads(response.read().decode("utf-8"))

print("Title:", todo["title"])
print("Completed:", todo["completed"])
```

```text
Title: delectus aut autem
Completed: False
```

</details>

### Q7. Count the results

Fetch `https://jsonplaceholder.typicode.com/posts?userId=2&_limit=5` and print **how many** posts came back.

<details>
<summary>Solution</summary>

```python
import json
import urllib.request

url = "https://jsonplaceholder.typicode.com/posts?userId=2&_limit=5"

with urllib.request.urlopen(url, timeout=5) as response:
    posts = json.loads(response.read().decode("utf-8"))

print(len(posts))
```

```text
5
```

</details>

### Q8. Friendly error message

Fetch `https://jsonplaceholder.typicode.com/posts/99999`. If the post does not exist, print `Sorry, that post was not found.` instead of crashing.

<details>
<summary>Solution</summary>

```python
import urllib.request
import urllib.error

url = "https://jsonplaceholder.typicode.com/posts/99999"

try:
    with urllib.request.urlopen(url, timeout=5) as response:
        print("Found it!")
except urllib.error.HTTPError as error:
    if error.code == 404:
        print("Sorry, that post was not found.")
    else:
        print("Server error:", error.code)
except urllib.error.URLError:
    print("Could not reach the server.")
```

```text
Sorry, that post was not found.
```

</details>

### Q9 (Challenge). Posts per user

Fetch **all** posts from `https://jsonplaceholder.typicode.com/posts`. Use a **dictionary** to count how many posts each `userId` wrote, then print the dictionary.

<details>
<summary>Solution</summary>

```python
import json
import urllib.request

url = "https://jsonplaceholder.typicode.com/posts"

with urllib.request.urlopen(url, timeout=5) as response:
    posts = json.loads(response.read().decode("utf-8"))

counts = {}
for post in posts:
    user = post["userId"]
    counts[user] = counts.get(user, 0) + 1

print(counts)
```

```text
{1: 10, 2: 10, 3: 10, 4: 10, 5: 10, 6: 10, 7: 10, 8: 10, 9: 10, 10: 10}
```

This is the counting pattern from the dictionaries lesson, now applied to real API data.

</details>

---

# 17. Summary

| Idea | Remember |
|---|---|
| **Client and server** | The client **asks**, the server **answers** |
| **API** | Rules that let one program ask another for something |
| **Request parts** | **URL**, **method**, **query parameters**, **headers**, **body** |
| **Response parts** | **Status code**, **headers**, **body** |
| **Methods** | `GET` read, `POST` create, `PUT` update, `DELETE` remove |
| **Status codes** | **2xx** success, **4xx** your mistake, **5xx** server's mistake |
| **JSON** | Text that becomes a Python dictionary or list with `json.loads()` |
| **Fetching** | `urllib.request.urlopen(url, timeout=5)`, then `.read().decode("utf-8")`, then `json.loads()` |
| **Errors** | Catch `HTTPError` (server said no) and `URLError` (could not reach it) |
| **Always** | Set a `timeout`, and read the API's documentation |

**Next:** [Part 2: Building a backend with FastAPI](fastapi_backend.md). Now that you know how to **call** an API, you will build **your own**.
