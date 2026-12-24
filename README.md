# Python Learning Exercises

Python practice covering fundamentals, data structures, searching and sorting, object-oriented programming, file handling, decorators, and PostgreSQL CRUD.

Originally named **Python_In_15Days**, this repository began as a fifteen-day learning plan. The committed lessons currently cover **two five-day weeks**, with additional database exercises and challenges. There is no documented third week or complete fifteen-day sequence.

## Learning path

Each directory contains independent scripts. Follow the lessons in order, or open a topic directly.

| Lesson | Examples included |
| --- | --- |
| [Week 1 · Day 1](./Week%201%3A%20Python%20Foundations%2C%20Data%20Structures%20and%20Algorithms/Day%201%3A%20Python%20%20basic%20andControl%20Structures) | Variables, data types, formatted output, conditions, loops, and match statements |
| [Week 1 · Day 2](./Week%201%3A%20Python%20Foundations%2C%20Data%20Structures%20and%20Algorithms/Day%202%3A%20Functions) | Functions, Fibonacci, and math, datetime, os, and JSON modules |
| [Week 1 · Day 3](./Week%201%3A%20Python%20Foundations%2C%20Data%20Structures%20and%20Algorithms/Day%203%3A%20Lists%2C%20Tuples%2C%20Dictionaries%20%2CSets%20and%20String) | Lists, tuples, dictionaries, comprehensions, and strings |
| [Week 1 · Day 4](./Week%201%3A%20Python%20Foundations%2C%20Data%20Structures%20and%20Algorithms/Day%204%20%28searching%20%26%20sorting%29) | Linear and binary search; bubble, insertion, and selection sort |
| [Week 1 · Day 5](./Week%201%3A%20Python%20Foundations%2C%20Data%20Structures%20and%20Algorithms/Day%205%20exercise) | Calculator, leap-year check, list merging, and character frequencies |
| [Week 2 · Day 1](./Week%202%3A%20%28OOP%29%20and%20Advanced%20Concepts/Day%201%3A%20Classes%2C%20Objects%2C%20Inheritance) | Classes, instance/class/static methods, inheritance, overriding, and super() |
| [Week 2 · Day 2](./Week%202%3A%20%28OOP%29%20and%20Advanced%20Concepts/Day%202%3A%20Polymorphism%2C%20Encapsulation%20and%20Abstraction) | Polymorphism, encapsulation, abstract classes, and operator overloading |
| [Week 2 · Day 3](./Week%202%3A%20%28OOP%29%20and%20Advanced%20Concepts/Day%203%3A%20Exception%20Handling%20and%20File%20Handling) | Exceptions, custom exceptions, and CSV reading and writing |
| [Week 2 · Day 4](./Week%202%3A%20%28OOP%29%20and%20Advanced%20Concepts/Day%204%3A%20Iterators%2C%20Generators%20and%20Decorators) | Iterators, generators, decorators, map, reduce, filter, lambda, and zip |
| [Week 2 · Day 5](./Week%202%3A%20%28OOP%29%20and%20Advanced%20Concepts/Day%205%20%28exercise%29) | Bank-account exercise, vehicle hierarchy, CSV processing, and timing decorator |

The original learning goals also include set operations and file handling with JSON. JSON examples are in Week 1, Day 2; the Week 1, Day 5 list-merging exercise demonstrates duplicate removal and sorting.

### Additional exercises

| Directory | Contents |
| --- | --- |
| [Connecting DB](./Connecting%20DB%20) | PostgreSQL connection examples and a CRUD wrapper using `psycopg2` |
| [random_task](./random_task) | Tuple-search practice and list deduplication |
| [surprise_test](./surprise_test) | Random-number analysis, palindrome/string exercises, and constrained integer input |
| [temp1.py](./temp1.py) | A small even/odd input exercise with exception handling |

## Requirements

- **Python 3.10 or later**: several examples use `match` statements. The tracked IDE configuration also references Python 3.10.
- A terminal and an editor of your choice. VS Code or PyCharm can be used, but neither is required.
- **PostgreSQL and the `psycopg2` driver** only for the database exercises.

The core lessons otherwise use Python's standard library. This repository has no dependency manifest or automated test suite.

## Get started

Clone the repository:

```bash
git clone https://github.com/Abdullah-shahzad/python-learning-exercises.git
cd python-learning-exercises
```

Check your interpreter:

```bash
python3 --version
```

The commands below use `python3`; use the equivalent Python 3.10+ command available on your system. Paths contain spaces and punctuation, so keep the quotation marks in command examples.

### Run a standalone example

From the repository root:

```bash
python3 "Week 1: Python Foundations, Data Structures and Algorithms/Day 4 (searching & sorting)/sorting/bubble_sorting.py"
```

This example prints the sorted list:

```text
[1, 3, 4, 5, 6, 19, 23]
```

For an interactive exercise:

```bash
python3 "Week 1: Python Foundations, Data Structures and Algorithms/Day 5 exercise/Simple Calculator.py"
```

Choose an operation from the menu and enter the requested values. Scripts are individual learning examples; there is no single application entry point.

### File-handling examples

Some scripts resolve data paths relative to the **current working directory**, rather than their own file location.

For the Week 2 CSV exercise, start from the repository root and enter the lesson directory:

```bash
cd "Week 2: (OOP) and Advanced Concepts/Day 3: Exception Handling and File Handling"
python3 file_handling_csv.py
```

This reads and overwrites the neighboring `../Day 5 (exercise)/vehicles.csv` sample. To explore it without changing your original sample data, use a disposable copy of the repository.

Similarly:

- [module_json.py](./Week%201%3A%20Python%20Foundations%2C%20Data%20Structures%20and%20Algorithms/Day%202%3A%20Functions/module_json.py) writes and then reads `data.json` in the current directory. Run it from its lesson directory to use the adjacent sample file.
- [Task_3_CSVfile_read.py](./Week%202%3A%20%28OOP%29%20and%20Advanced%20Concepts/Day%205%20%28exercise%29/Task_3_CSVfile_read.py) creates or overwrites `vehicles.csv` in the current directory. Run it from its own lesson directory to keep that output with the exercise.

### PostgreSQL exercises

The database examples are separate from the core lessons. For local practice, create a virtual environment and install the driver:

```bash
python3 -m venv .venv
```

Activate it in bash or zsh, then install the driver:

```bash
source .venv/bin/activate
python -m pip install psycopg2-binary
```

For local learning, `psycopg2-binary` supplies the `psycopg2` import used by the scripts; see the [Psycopg installation guide](https://www.psycopg.org/docs/install.html). The repository does not pin a driver version.

A running PostgreSQL server and a database matching the scripts' connection configuration are also required. The code contains hardcoded connection settings, including password literals; no environment-variable configuration is implemented. Review those settings before running anything, and use a disposable local database because these scripts execute SQL and commit changes.

The directory is named `Connecting DB ` with a trailing space. From the repository root, the connection example is:

```bash
cd "Connecting DB "
python main.py
```

This is an example invocation after preparing the database and reviewing the connection settings, rather than an automatic database setup command.

## Known limitations

These notes come from source inspection. The repository has not been verified as a fully tested course or application.

- [module.py](./Week%201%3A%20Python%20Foundations%2C%20Data%20Structures%20and%20Algorithms/Day%202%3A%20Functions/module.py) imports `addition`, but the committed neighboring module is named `additon.py`; the import needs correction before that example can run.
- [Leap year.py](./Week%201%3A%20Python%20Foundations%2C%20Data%20Structures%20and%20Algorithms/Day%205%20exercise/Leap%20year.py) produces no result for century years divisible by 100 but not 400, such as 1900.
- [keyfinding_tuple.py](./random_task/keyfinding_tuple.py) compares an integer with whole tuples, so its current example does not find matching elements within those tuples.
- Some interactive examples assume valid input. The bank-account examples are OOP exercises, with incomplete transaction validation.
- CSV and JSON exercises can overwrite sample data, as described above.
- The database exercises require separate setup and contain hardcoded credentials. Their validity has not been checked; this README does not reproduce the values.
- The repository retains its original directory names, script names, and IDE configuration. Some names contain spelling inconsistencies.

## Credits and reuse

Author and task comments remain in the source files. Preserve existing credits when adapting examples. No license file is currently included.
