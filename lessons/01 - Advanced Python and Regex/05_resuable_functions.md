# 1.5 Writing Reusable Functions

**Objective**: By the end of this module, you will be able to:

* Turn working code into a function with clear inputs and a return value.
* Add type hints to a function's parameters and return value.
* Write a docstring that explains what a function does.
* Use `assert` to check that a function handles both good input and bad input.

---

In Module 1.4, you wrote code that turns messy text into a list of dictionaries. That code works, but it runs only once, on one block of text, in one place. In this module, you turn it into **functions**: named, reusable pieces of code with clear inputs and outputs. Then you document those functions so other people can understand them, and you check them so you know they work.

You wrote functions in the Intro course. This module adds three habits that professional Python code uses: **type hints**, **docstrings**, and **checks with `assert`**. You will use these habits for the rest of the course. Your capstone projects are graded partly on whether you use functions to organize your code.

---

## From Code to Function

A good function does **one job**. It takes what it needs as **parameters** and gives back its result with `return`. The parsing code from Module 1.4 does two jobs. It parses a single line, and it loops over many lines. Each job becomes its own function.

The first function parses one line. It returns a dictionary when the line is valid, and `None` when it is not:

```python
import re

LINE_PATTERN = r"^(\w[\w ]*),\s*(\d+),\s*(.+)$"


def parse_line(line: str) -> dict | None:
    """Parse one "name, age, city" line into a dictionary.

    Return None if the line does not match the expected format.
    """
    match = re.match(LINE_PATTERN, line.strip())
    if not match:
        return None
    return {
        "name": match.group(1),
        "age": int(match.group(2)),
        "city": match.group(3),
    }
```

The second function uses the first one to parse a whole block of text:

```python
def parse_records(raw: str) -> list[dict]:
    """Parse a block of text into a list of record dictionaries.

    Skip any line that does not match the expected format, and print a message for it.
    """
    records = []
    for line in raw.strip().splitlines():
        record = parse_line(line)
        if record is None:
            print(f"Skipping malformed line: {line!r}")
        else:
            records.append(record)
    return records
```

Now you can parse any block of text with one line of code:

```python
records = parse_records(raw)
```

Notice that `parse_line` does not print anything. It only returns a result, and the code that calls it decides what to do with that result. A function that only takes input and returns output, without printing or changing anything else, is the easiest kind of function to reuse and to check.

---

## Type Hints

Look at the first line of each function. The parts after the colons and the arrow are **type hints**:

```python
def parse_line(line: str) -> dict | None:
```

* `line: str` means the `line` parameter should be a string.
* `-> dict | None` means the function returns either a dictionary or `None`. The `|` symbol means "or."

Here are some common type hints:

| Type hint | Meaning |
|---|---|
| `str`, `int`, `float`, `bool` | A single value of that type |
| `list[dict]` | A list whose items are dictionaries |
| `dict[str, int]` | A dictionary with string keys and integer values |
| `str \| None` | A string, or `None` |

Type hints are documentation. **Python does not enforce them.** If you call `parse_line(42)`, Python does not stop you. Instead, the function fails when it tries to call `.strip()` on a number:

```text
AttributeError: 'int' object has no attribute 'strip'
```

Type hints are still useful. A reader can see what a function expects and what it returns without reading the function body. Code editors such as VS Code also read type hints. They use them to suggest completions and to warn you when you pass the wrong type.

> [!Note]
> The `|` form of type hints, such as `dict | None`, requires Python 3.10 or newer. Kaggle and current Python installations support it.

---

## Docstrings

A **docstring** is a string in triple quotes on the first line inside a function. It explains what the function does:

```python
def parse_line(line: str) -> dict | None:
    """Parse one "name, age, city" line into a dictionary.

    Return None if the line does not match the expected format.
    """
```

Follow these conventions:

* Write the first line as a short summary that starts with a verb, such as "Parse," "Return," or "Calculate."
* If the function needs more explanation, leave a blank line, and then describe the important details. Explain what happens with unusual input, such as a malformed line.

Python stores the docstring with the function. You can read it with `help()`:

```python
help(parse_line)
```

```text
Help on function parse_line in module __main__:

parse_line(line: str) -> dict | None
    Parse one "name, age, city" line into a dictionary.

    Return None if the line does not match the expected format.
```

The type hints and the docstring together describe the function completely. Someone else can use your function correctly without reading its code.

---

## Checking Your Function with `assert`

You know your function works because you ran it and read the output. A **check** in code is better, because you can run it again every time you change the function.

The `assert` statement checks that a condition is `True`. If the condition is `True`, nothing happens. If the condition is `False`, Python raises an `AssertionError` and stops.

```python
# Success path: a valid line becomes a dictionary
assert parse_line("Alice, 30, New York") == {"name": "Alice", "age": 30, "city": "New York"}

# Success path: the age is converted to an integer
assert parse_line("Bob,25,Los Angeles")["age"] == 25

# Failure path: a malformed line returns None
assert parse_line("--- corrupted line ---") is None
assert parse_line("Dana, thirty, Boston") is None

# The whole block: three of the four lines are valid
assert len(parse_records(raw)) == 3
```

If all of these checks pass, the code runs and prints nothing.

Notice that these checks test two kinds of input:

* The **success path** checks that good input produces the correct result.
* The **failure path** checks that bad input is handled the way you planned. Here, a malformed line returns `None` and does not crash the program.

Both paths matter. Real data always contains bad input, so a function that works only on good input is not finished.

When a check fails, add a message after a comma to explain what went wrong. In this example, the expected result is wrong, because the age should be the integer `29` and not the string `"29"`:

```python
assert parse_line("Dana, 29, Boston") == {"name": "Dana", "age": "29", "city": "Boston"}, "parse_line should handle Dana's line"
```

```text
AssertionError: parse_line should handle Dana's line
```

A failing check means either the function or your expectation is wrong. Read both carefully before you change anything.

> [!Note]
> `assert` is the simplest way to check a function. Larger projects use a testing tool called **pytest**, which finds and runs many checks automatically and reports the results. If you continue to Code the Dream's Python for Cloud & AI course, you will learn pytest there. The habit you build now carries over directly: decide what a function should do with good input and with bad input, and write a check for each.

---

### AI Prompt: Predict-then-Check

Study this function and these checks without running them:

```python
def clean_price(text: str) -> float | None:
    """Convert a price such as "$4.50" to a float.

    Return None if the text is not a valid price.
    """
    text = text.strip().replace("$", "")
    try:
        return float(text)
    except ValueError:
        return None

assert clean_price("$4.50") == 4.5
assert clean_price(" 12 ") == 12.0
assert clean_price("free") is None
assert clean_price("$1,200.00") == 1200.0
```

1. Predict which checks pass and which (if any) fail. For any failure, explain why.
2. Explain your reasoning to an AI chatbot.
3. Ask: "Is my prediction correct? If a check fails, should I change the function or the check?"

> **Example prompt:** "Here is a Python function with type hints and four assert checks: [paste code]. I predict that [your prediction] because [your reasoning]. Am I correct? If a check fails, how do I decide whether the function or the check is wrong?"

---

## Videos

* [Python Tutorial for Beginners 8: Functions](https://www.youtube.com/watch?v=9Os0o3wzS_I), Corey Schafer. This video reviews parameters, return values, and docstrings.
* [Python Typing - Type Hints & Annotations](https://www.youtube.com/watch?v=QORvB-_mbZ0), Tech With Tim. This video covers type hints in more depth.

---

## Check for Understanding

**1. What does the type hint in `def average(values: list[float]) -> float:` tell you?**

* A) Python will raise an error if you pass anything other than a list of floats
* B) The function expects a list of floats and returns a float
* C) The function converts its input to floats
* D) The function can only be called once

<details>
<summary>Answer</summary>

B) Type hints describe what a function expects and returns. Python does not enforce them, so passing a different type does not cause an error until the function actually fails on that value.

</details>

**2. What happens when this line runs, if `parse_line("Bob, 25, Austin")` returns `{"name": "Bob", "age": 25, "city": "Austin"}`?**

```python
assert parse_line("Bob, 25, Austin")["age"] == 25
```

* A) It prints `True`
* B) Nothing happens, because the condition is true
* C) It raises an `AssertionError`
* D) It returns `25`

<details>
<summary>Answer</summary>

B) When the condition of an `assert` is true, nothing happens and the program continues. An `AssertionError` is raised only when the condition is false.

</details>

**3. You have written `assert` checks that a function correctly parses three valid lines. What is missing?**

* A) Nothing, because the function works
* B) A check that the function prints the correct output
* C) A check for the failure path, such as a malformed line
* D) A docstring for each `assert`

<details>
<summary>Answer</summary>

C) Your checks cover only the success path. Real data contains bad input, so you should also check that the function handles a malformed line the way you planned, for example by returning `None`.

</details>

---

## Further Reading

* [Python Tutorial: Defining Functions](https://docs.python.org/3/tutorial/controlflow.html#defining-functions)
* [Python `typing` module documentation](https://docs.python.org/3/library/typing.html): a reference for type hints.
* [PEP 257: Docstring Conventions](https://peps.python.org/pep-0257/)
* [Python: The `assert` statement](https://docs.python.org/3/reference/simple_stmts.html#the-assert-statement)
