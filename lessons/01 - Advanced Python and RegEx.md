# Lesson 1 — Advanced Python and RegEx

Welcome to **Python for Data Analysis**!

**Lesson Overview**

In the Intro course, you learned the core of Python: data structures, functions, `try`/`except`, reading files, calling APIs, and the Git workflow. This course applies those skills to working with data. Over the term, you will load data, clean it, analyze it, and present what you find.

This first week has two goals. First, you set up the two environments you will use all term: **Kaggle notebooks**, where most of the course runs, and your local **`python_homework` repository**, where you run Python scripts. Second, you add the Python tools that data work depends on. You will use **regular expressions** to find and extract patterns in text, and **`pathlib`** to work with files and folders reliably. You will also use **dict comprehensions** and **lambdas** to turn messy text into a clean list of dictionaries. Finally, you will package that work as a **reusable function** with type hints and a docstring, and check that it works with `assert`.

By the end of the week, you will be able to take a block of messy text and turn it into data shaped like a table. In Week 2, you will load data of that shape into Pandas.

This week has two submissions. Part A is a short Kaggle notebook that confirms your notebook environment works. Part B is a pull request to your `python_homework` repository.

**Where this week fits:** This week builds Python tools for the **Get** and **Clean** steps of the [data analysis cycle](https://github.com/Code-the-Dream-School/python-for-data-analysis-v3/blob/main/lessons/02%20-%20Intro%20to%20Data%20Engineering%20with%20Pandas.md#the-data-analysis-cycle), which Week 2 introduces.

**Learning Objectives**

This week, I can...

* Set up and use a Kaggle notebook and the local `python_homework` environment.
* Find and extract patterns in text with regular expressions and the `re` module.
* Build reliable file paths with `pathlib`, and process a directory of files.
* Use dict comprehensions and lambdas, and parse semi-structured text into a list of dictionaries.
* Write reusable functions with type hints and docstrings, and check them with `assert`.

---

### How to Navigate this Course

Each week has a main landing page (like this one) that links to focused sub-pages, one per topic. Here is how to get the most out of each one:

1. **Start with the Objective.** Every sub-page opens with a short list of what you will be able to do by the end. Read it before you start, because it tells you what to pay attention to. When you finish, use it as a checklist: can you do each thing on the list?

2. **Read through the full page before doing anything else.** The content builds on itself, and the code examples are meant to be run as you go. Do not skip ahead to the assignment.

3. **Complete the AI prompts as you encounter them.** Each prompt gives you a specific task: explaining something you just learned, predicting what code will do, or writing a small piece of code on your own. Follow the instructions in each prompt before moving on.

4. **Attempt each Check for Understanding question before revealing the answer.** These appear at the end of most sub-pages. Try to answer from memory first, then click the dropdown arrow to check. If you got it wrong, re-read the relevant section before continuing.

5. **Use Further Reading to go deeper.** Each sub-page ends with a short list of links for topics you want to explore more. These are optional. Follow them when something interests you or did not fully make sense.

If you have questions at any point, ask in the `#[class_name]-discussion` Slack channel or contact your mentor!

**A note on videos:** Most sub-pages include one or two short videos. Many of them are from [Corey Schafer's Python tutorial series](https://www.youtube.com/watch?v=YYXdXT2l-Gg&list=PL-osiE80TeTskrapNbzXhwoFUiLCjGgY7), which is clear, well-paced, and consistent across the course. These videos are a good way to reinforce what you have read, or to hear a concept explained in a different way. However, **watching a video does not replace reading the lesson text.** The reading contains the exercises, AI prompts, and Check for Understanding questions that match the weekly assignments. Read the lesson first, and then use the video as reinforcement.

---

## Topics

1. **[Setting Up for Data Work](https://github.com/Code-the-Dream-School/python-for-data-analysis-v3/blob/main/lessons/01%20-%20Advanced%20Python%20and%20Regex/01_setting_up.md)**

   Creating and running Kaggle notebooks, why the order you run cells in matters, setting up the `python_homework` repository with a virtual environment, and the branch-and-pull-request workflow you will use for assignments.

2. **[Regular Expressions](https://github.com/Code-the-Dream-School/python-for-data-analysis-v3/blob/main/lessons/01%20-%20Advanced%20Python%20and%20Regex/02_regular_expressions.md)**

   Describing patterns in text with character classes, quantifiers, and anchors, extracting pieces with capture groups, and using `search`, `findall`, and `sub` from the `re` module.

3. **[Working with File Paths](https://github.com/Code-the-Dream-School/python-for-data-analysis-v3/blob/main/lessons/01%20-%20Advanced%20Python%20and%20Regex/03_file_paths.md)**

   Building paths with `pathlib` that work on any operating system, relative and absolute paths, and processing every file in a folder.

4. **[Comprehensions, Lambdas, and Parsing Messy Data](https://github.com/Code-the-Dream-School/python-for-data-analysis-v3/blob/main/lessons/01%20-%20Advanced%20Python%20and%20Regex/04_comprehensions_lambdas_messy_data.md)**

   Dict comprehensions and lambdas, and combining them with regex to turn messy text into a clean list of dictionaries.

5. **[Writing Reusable Functions](https://github.com/Code-the-Dream-School/python-for-data-analysis-v3/blob/main/lessons/01%20-%20Advanced%20Python%20and%20Regex/05_reusable_functions.md)**

   Turning your parsing code into a function with clear inputs and outputs, documenting it with type hints and a docstring, and using `assert` to check that it handles both good and bad input.

## Summary

This week prepared you for the rest of the course. You set up a Kaggle notebook and a local `python_homework` repository, and you practiced the branch-and-pull-request workflow you will use for every assignment. You learned to describe patterns in text with regular expressions, and to work with files and folders through `pathlib` so that your code runs on any computer. You combined regex, dict comprehensions, and lambdas to turn messy text into a list of dictionaries, skipping the lines that did not fit. Then you packaged that work as a documented, tested function that you can use again.

A list of dictionaries that all share the same keys is a table: each key is a column, and each dictionary is a row. In **Week 2: Intro to Data Engineering with Pandas**, you will load data like this into a Pandas DataFrame, the structure you will use for the rest of the course.
