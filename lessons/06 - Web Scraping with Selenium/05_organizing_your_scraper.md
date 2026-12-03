# 6.5 Organizing Your Scraper

**Objective**: By the end of this module, you will be able to:

* Use a dataclass to represent one scraped record.
* Explain how a class bundles data with the behavior that belongs to it.
* Split a program into modules that import from each other, and protect the entry point with `if __name__ == "__main__":`.
* (Optional) Write a pytest test that checks a cleaning function.

---

By the end of Module 6.4, you have everything a working scraper needs. If you put it all in one file, though, that file becomes long. It sets up the browser, reads each book, follows the "next" links, cleans the prices, and saves the results. When something breaks, you have to search the whole file to find the problem.

This module shows how to organize the same code into clear pieces. You will describe each book with a **dataclass**, put related code into separate **modules** (files), and keep the code that cleans data apart from the code that controls the browser. These are the same habits you started in Module 1.5, and they become more important as programs grow.

---

## Representing a Record with a Dataclass

So far, each scraped book has been a dictionary:

```python
{"title": "A Light in the Attic", "price": "£51.77", "rating": "Three", "availability": "In stock"}
```

A dictionary works, but nothing in the code states which keys a book should have. If you type `book["prcie"]` by mistake, you find out only when the program crashes. Another reader of your code also has to search through the scraping logic to learn what a book contains.

A **class** lets you define a new type of object. A **dataclass** is a class whose main job is to hold data. You list its fields and their types, and Python writes the rest of the code for you:

```python
from dataclasses import dataclass


@dataclass
class Book:
    """One book listing, with each field as text exactly as it appears on the page."""

    title: str
    price: str
    rating: str
    availability: str | None
```

The `@dataclass` line above the class is called a **decorator**. It tells Python to generate the standard code for creating and printing a `Book`. You create a `Book` by calling it like a function, and you read its fields with a dot:

```python
book = Book(title="A Light in the Attic", price="£51.77", rating="Three", availability="In stock")

print(book.title)   # A Light in the Attic
print(book)         # Book(title='A Light in the Attic', price='£51.77', rating='Three', availability='In stock')
```

The class definition now states exactly what a book contains. Code editors read it too, so if you type `book.prcie`, your editor warns you before you run anything. As with function type hints (Module 1.5), Python does not enforce the field types when the program runs.

Notice that every field is a string, because this class holds the data **exactly as scraped**. Converting the price to a number is a cleaning step, and it happens later in a separate module. Keeping the raw text means you can always look back at what the page actually said.

---

## Adding Behavior to a Class

A class can also contain **methods**, which are functions that belong to the class. This is the main idea behind classes: a class bundles data together with the behavior that belongs to that data.

Reading a book from the page is behavior that belongs to `Book`. The method below takes one `<article>` element and returns a new `Book`:

```python
from selenium.common.exceptions import NoSuchElementException
from selenium.webdriver.common.by import By
from selenium.webdriver.remote.webelement import WebElement


@dataclass
class Book:
    """One book listing, with each field as text exactly as it appears on the page."""

    title: str
    price: str
    rating: str
    availability: str | None

    @classmethod
    def from_article(cls, article: WebElement) -> "Book":
        """Read one book's fields from its <article> element."""
        rating_class = article.find_element(By.CSS_SELECTOR, "p.star-rating").get_attribute("class")
        try:
            availability = article.find_element(By.CSS_SELECTOR, "p.availability").text
        except NoSuchElementException:
            availability = None
        return cls(
            title=article.find_element(By.CSS_SELECTOR, "h3 a").get_attribute("title"),
            price=article.find_element(By.CSS_SELECTOR, "p.price_color").text,
            rating=rating_class.split()[-1],
            availability=availability,
        )
```

The selectors are the same ones from Module 6.3, and the `try`/`except` is the missing-field guard from Module 6.4. The only new part is where the code lives.

`@classmethod` marks a method that you call on the class itself, as `Book.from_article(article)`. Inside the method, `cls` refers to the `Book` class, so `cls(...)` creates a new `Book`. A class method like this one is a common way to give a class a second way to create objects. Here, it gives the code that reads a book from the page a clear home.

The type hint `-> "Book"` is in quotes because the `Book` class is still being defined when Python reads that line.

---

## Converting Records for Pandas and JSON

Pandas and `json` understand dictionaries, not your `Book` class. The `asdict()` function from the `dataclasses` module converts a dataclass object to a dictionary:

```python
from dataclasses import asdict
import pandas as pd

raw = pd.DataFrame([asdict(book) for book in books])
```

The field names become the column names. Use the same `asdict()` call before you save records with `json.dump()`.

---

## Splitting a Program into Modules

Any Python file is a **module**, and one module can import code from another module in the same folder. A scraping project splits naturally into three modules, each with one job:

```text
assignment6/
├── scrape.py       # the Book class and scrape_books(): everything that uses Selenium
├── clean.py        # functions that convert and clean the scraped text
├── main.py         # runs the whole project: scrape, clean, save
└── test_clean.py   # (optional) pytest tests for clean.py
```

**`scrape.py`** holds the `Book` class from above and a function that collects books across pages. This function uses the "next" link loop from Module 6.4:

```python
from time import sleep

from selenium.webdriver.remote.webdriver import WebDriver

START_URL = "https://books.toscrape.com/"


def scrape_books(driver: WebDriver, max_pages: int) -> list[Book]:
    """Scrape up to max_pages pages of book listings, pausing between pages."""
    books = []
    driver.get(START_URL)
    for page in range(1, max_pages + 1):
        for article in driver.find_elements(By.CSS_SELECTOR, "article.product_pod"):
            books.append(Book.from_article(article))

        next_links = driver.find_elements(By.CSS_SELECTOR, "li.next a")
        if page == max_pages or not next_links:
            break
        next_url = next_links[0].get_attribute("href")
        sleep(2)
        driver.get(next_url)
    return books
```

Notice that `scrape_books` receives the `driver` as a parameter instead of creating it. The function does one job, which is scraping, and the code that calls it decides how to set up and close the browser.

**`clean.py`** holds small functions that convert one value at a time. They do not use Selenium at all:

```python
import pandas as pd

RATING_WORDS = {"One": 1, "Two": 2, "Three": 3, "Four": 4, "Five": 5}


def parse_price(text: str) -> float:
    """Convert a price such as "£51.77" to a float.

    Raise ValueError if the text is not a valid price.
    """
    return float(text.strip().replace("£", ""))


def parse_rating(word: str) -> int:
    """Convert a rating word such as "Three" to a number from 1 to 5.

    Raise ValueError if the word is not a known rating.
    """
    if word not in RATING_WORDS:
        raise ValueError(f"Unknown rating: {word!r}")
    return RATING_WORDS[word]


def clean_books(raw: pd.DataFrame) -> pd.DataFrame:
    """Return a cleaned copy of the raw books DataFrame."""
    books = raw.copy()
    books["price"] = books["price"].apply(parse_price)
    books["rating"] = books["rating"].apply(parse_rating)
    return books
```

`clean_books` uses `.apply()` from Week 3 to run each small function on a whole column. Your assignment adds more cleaning steps to this function.

**`main.py`** imports from the other two modules and runs the project from start to finish:

```python
from dataclasses import asdict

import pandas as pd
from selenium import webdriver
from selenium.webdriver.chrome.service import Service as ChromeService
from webdriver_manager.chrome import ChromeDriverManager

from clean import clean_books
from scrape import scrape_books


def main() -> None:
    """Run the whole scraping project from start to finish."""
    driver = webdriver.Chrome(service=ChromeService(ChromeDriverManager().install()))
    try:
        books = scrape_books(driver, max_pages=3)
    finally:
        driver.quit()

    raw = pd.DataFrame([asdict(book) for book in books])
    books_df = clean_books(raw)
    books_df.to_csv("books.csv", index=False)
    print(f"Saved {len(books_df)} books to books.csv")


if __name__ == "__main__":
    main()
```

The line `from clean import clean_books` tells Python to find `clean.py` and take the `clean_books` function from it. For this to work, run the program from inside the folder that holds all three files:

```bash
cd assignment6
python main.py
```

This structure has a practical benefit. The cleaning functions in `clean.py` do not need a browser, so you can check them in seconds, without loading a single web page. If prices come out wrong, you know to look in `clean.py`. If no books are found, you know to look in `scrape.py`.

---

## The `if __name__ == "__main__":` Guard

Look at the last two lines of `main.py`:

```python
if __name__ == "__main__":
    main()
```

Python gives every module a variable called `__name__`. When you run a file directly with `python main.py`, Python sets `__name__` to the string `"__main__"`. When another file imports it, `__name__` is set to the module's name, such as `"main"`.

This guard means "call `main()` only when this file is run directly." Without the guard, any file that imports `main.py` would launch a browser and start scraping as a side effect of the import. Put the code that starts your program inside this guard, and keep everything else in functions and classes.

---

## Optional: Your First pytest Test

In Module 1.5, you checked functions with `assert` statements. **pytest** is a tool that finds and runs checks like these automatically. Install it in your environment:

```bash
pip install pytest
```

pytest looks for files whose names start with `test_`, and runs every function in them whose name starts with `test_`. Each test function uses ordinary `assert` statements:

```python
# test_clean.py
import pytest

from clean import parse_price, parse_rating


def test_parse_price_valid():
    assert parse_price("£51.77") == 51.77


def test_parse_price_invalid():
    with pytest.raises(ValueError):
        parse_price("free")


def test_parse_rating_valid():
    assert parse_rating("Three") == 3


def test_parse_rating_invalid():
    with pytest.raises(ValueError):
        parse_rating("Six")
```

The `with pytest.raises(ValueError):` block checks the **failure path**. The test passes only if the code inside the block raises a `ValueError`. Run the tests from the same folder:

```bash
pytest
```

```text
....                                                                     [100%]
4 passed in 0.41s
```

Each dot is one passing test. When a test fails, pytest shows the failing `assert` and the values on each side, so you can see exactly what went wrong.

These tests could only be this simple because `clean.py` does not use Selenium. Code that takes input and returns output, without any other side effects, is the easiest code to test. That is one more reason to keep cleaning separate from scraping.

---

### AI Prompt: Predict-then-Check

Suppose you delete the guard from `main.py`, so the file ends with a plain call:

```python
main()
```

Then you add this line to the top of `test_clean.py`:

```python
from main import main
```

1. Predict what happens when you run `pytest`. Does a browser open? Why or why not?
2. Explain your prediction to an AI chatbot, including what `__name__` is set to in each file.
3. Ask: "Is my prediction about the `if __name__ == '__main__':` guard correct?"

> **Example prompt:** "I removed the `if __name__ == '__main__':` guard from my `main.py`, so it just calls `main()` at the end. Then I imported `main` in my test file. I predict that running `pytest` will [your prediction] because [your reasoning]. Am I correct?"

---

## Videos

* [Python Tutorial: if \_\_name\_\_ == '\_\_main\_\_'](https://www.youtube.com/watch?v=sugvnHA7ElY), Corey Schafer.
* [If You're Not Using Python DATA CLASSES Yet, You Should](https://www.youtube.com/watch?v=vRVVyl9uaZc), ArjanCodes. This video covers more dataclass features than this module needs.

---

## Check for Understanding

**1. What does the `@dataclass` decorator do for the `Book` class?**

* A) It saves each `Book` to a database
* B) It generates the code for creating and printing `Book` objects from the list of fields
* C) It forces each field to have the correct type when the program runs
* D) It converts each `Book` to a dictionary automatically

<details>
<summary>Answer</summary>

B) You list the fields and their types, and `@dataclass` writes the code to create and print objects. It does not enforce the types, and you still call `asdict()` to convert an object to a dictionary.

</details>

**2. Why does `clean.py` contain no Selenium code?**

* A) Selenium cannot be imported more than once
* B) So the cleaning functions can be run and tested quickly, without a browser
* C) Because Pandas and Selenium cannot be used in the same program
* D) Because cleaning must happen before scraping

<details>
<summary>Answer</summary>

B) Keeping the cleaning functions separate means each one only takes a value and returns a value. You can check them in seconds, and a cleaning problem cannot be confused with a scraping problem.

</details>

**3. You add the line `print(parse_price("£51.77"))` to the bottom of `clean.py`, with no `if __name__ == "__main__":` guard. What happens when `main.py` runs `from clean import clean_books`?**

* A) Nothing, because an import only reads function definitions
* B) `51.77` is printed during the import
* C) Python raises an `ImportError`
* D) `51.77` is printed only after `main()` finishes

<details>
<summary>Answer</summary>

B) Importing a module runs all of its top-level code, not only its definitions. Here, that is a harmless print, but at the bottom of `scrape.py` it could be a full scrape. Put top-level actions inside the guard.

</details>

---

## Further Reading

* [Python `dataclasses` documentation](https://docs.python.org/3/library/dataclasses.html)
* [Python Tutorial: Modules](https://docs.python.org/3/tutorial/modules.html)
* [Python: `__main__`, the top-level code environment](https://docs.python.org/3/library/__main__.html)
* [pytest: Get Started](https://docs.pytest.org/en/stable/getting-started.html)
