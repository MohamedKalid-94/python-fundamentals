[![run-lessons](https://github.com/MohamedKalid-94/python-fundamentals/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/MohamedKalid-94/python-fundamentals/actions/workflows/ci.yml)

# Python Fundamentals

A complete, gap-free Python course in 24 modules, written from the point of view of an embedded-systems
engineer moving into AI engineering. Every module has runnable lesson files with the expected output in
comments, an `exercises.md` for practice, a `CONCEPTS.md` summary table, and a short `README.md`.
Modules 21 to 24 also have tests.

**Author:** Mohamed Kalid
**Status:** syllabus complete (Modules 01 to 24)

## Modules

| # | Module | Main topics | Status |
|---|--------|-------------|--------|
| 01 | [Python Basics](01_python_basics/) | Syntax, variables, types, casting, literals, input, numbers, booleans, floats | Done |
| 02 | [Operators](02_operators/) | Arithmetic, comparison, assignment, logical, bitwise, membership, identity, walrus, precedence | Done |
| 03 | [Control Flow](03_control_flow/) | `if`, `match`, `for`, `while`, `break`, `continue`, `pass`, nested loops | Done |
| 04 | [Functions & Modules](04_functions_and_modules/) | Arguments, scope, annotations, modules, unpacking, built-ins | Done |
| 05 | [Strings](05_strings/) | Slicing, formatting, escapes, methods | Done |
| 06 | [Lists](06_lists/) | Access, change, comprehension, sort, copy, methods | Done |
| 07 | [Tuples](07_tuples/) | Unpacking, namedtuple | Done |
| 08 | [Sets](08_sets/) | Set operators and methods | Done |
| 09 | [Dictionaries](09_dictionaries/) | Views, nesting, copying | Done |
| 10 | [Arrays](10_arrays/) | The `array` module, buffers, endianness, binary files | Done |
| 11 | [File Handling](11_file_handling/) | Reading, writing, directories, `os`, `os.path`, `pathlib` | Done |
| 12 | [OOP, Part 1](12_oop_part1/) | Classes, constructors, inheritance, polymorphism | Done |
| 13 | [OOP, Part 2](13_oop_part2/) | Abstraction, interfaces, packages, enums, reflection, data classes | Done |
| 14 | [Errors & Exceptions](14_errors_and_exceptions/) | `try`, custom exceptions, logging, assertions, warnings, `pdb` | Done |
| 15 | [Multithreading](15_multithreading/) | Threads, pools, locks, queues, deadlock, cancellation | Done |
| 16 | [Networking](16_networking/) | Sockets, URLs, HTTP, generics | Done |
| 17 | [Miscellaneous A](17_misc_a/) | Date and time, maths, iterators, generators, decorators, recursion, regex | Done |
| 18 | [Miscellaneous B](18_misc_b/) | pip, SQLite, JSON, XML, compression, GUI, CLI, email, `ctypes` | Done |
| 19 | [Advanced A](19_advanced_a/) | ABCs, metaclasses, memory management, higher-order functions | Done |
| 20 | [Advanced B](20_advanced_b/) | Mocking, signals, type hints, `asyncio`, descriptors, DSLs, the data model | Done |
| 21 | [pytest](21_pytest/) | Fixtures, parametrization, markers, mocking, async tests, coverage | Done |
| 22 | [FastAPI Basics](22_fastapi_basics/) | Path and query parameters, validation, Pydantic, request body, errors | Done |
| 23 | [FastAPI Requests and Responses](23_fastapi_requests_responses/) | Templates, forms, uploads, cookies, headers, response models, dependencies, CORS, async | Done |
| 24 | [FastAPI Data and Deployment](24_fastapi_data_deployment/) | CRUD, SQL, MongoDB, GraphQL, WebSockets, lifespan, routers, middleware, Flask, streaming, JWT, Docker | Done |

## How to run

```bash
git clone https://github.com/MohamedKalid-94/python-fundamentals.git
cd python-fundamentals
python run_all.py                       # run every lesson of Modules 01-20 and report failures
cd 05_strings
python 02_slicing_strings.py            # or run one lesson
```

Modules 21 to 24 are tested with pytest:

```bash
pip install -r 21_pytest/requirements.txt
cd 21_pytest && python -m pytest -q     # 68 passed, 4 skipped, 1 xfailed, 1 xpassed
# 22_fastapi_basics: 83 passed          23_fastapi_requests_responses: 75 passed
# 24_fastapi_data_deployment: 77 passed (each module has its own requirements.txt)
```

Requirements: **Python 3.12 recommended** (3.11 is enough for everything except one lesson in Module 16).
Modules 01 to 20 use only the standard library. Modules 21 to 24 need `pip install -r <module>/requirements.txt`.
The `humanize`, `requests` and similar packages appear in comments only.

## How each module is organised

| File | Purpose |
|------|---------|
| `NN_topic.py` | One lesson per topic, with the expected output in comments |
| `NN_..._examples.py` | Worked examples that combine the topics |
| `exercises.md` | Practice problems for you to solve |
| `CONCEPTS.md` | A one-page summary table of the module |
| `README.md` | The list of files and topics |

## Continuous integration

GitHub Actions runs every lesson (`run_all.py`) on Ubuntu and Windows with Python 3.11 and 3.12,
and the pytest suites of Modules 21 to 24 on Ubuntu with Python 3.12.

## Notes

- Lessons that need the keyboard (`input()`) or a desktop display say so at the top of the file.
- SQL lives in `.sql` files, Python in `.py` files (Module 18).
- Every lesson cleans up the files it creates.

## License

MIT, see [LICENSE](LICENSE).