---
date: '2025-08-19'
icon: "/images/icons/python.svg"
---
# Python

Just some notes on how to use Python effectively. Python strives to be simple and concise and is a good choice for rapid software development. The average execution speed is rather slow, which is ok because it nicely interacts with C, [C++](/posts/c-plus-plus), Rust and [Mojo](https://mojolang.org/) which are fast. Another major selling point is the rich ecosystem of useful packages, spanning web development, data science and much more.

## General Tips

- Keep functions pure (no side effects) if possible
- Use early returns in functions to avoid deep nesting
- Use type hints and a type checker ([ty](https://github.com/astral-sh/ty)) with pre-commit hooks
- Use [ruff](https://github.com/astral-sh/ruff) - a fast linter / formatter
- Use [pathlib](https://docs.python.org/3/library/pathlib.html#basic-use) module for dealing with file system paths
- No magic numbers (use expressive variable names e.g. waiting_time_ms)
- Use [f-strings](https://docs.python.org/3/tutorial/inputoutput.html#formatted-string-literals) for formatting strings
- Validate and parse data at trust boundaries (HTTP requests, config files, deserialized data, etc.). [cattrs + attrs](https://threeofwands.com/why-i-use-attrs-instead-of-pydantic/) is a lightweight option; [Pydantic](https://pydantic.dev/docs/validation/latest/get-started/) is a popular alternative.
- Use caching for heavy computations
- Use [pytest](https://docs.pytest.org/en/stable/) for unit testing

## Package Management

Use [uv](https://github.com/astral-sh/uv) (preferred and popular) or [pixi](https://pixi.sh/latest/python/tutorial/) (can install conda packages - useful for GPU/CUDA stuff) for fast and sane package management.

## Interactive Notebook Development

Great for prototyping, one-off analysis scripts and literate programming.

[Jupyter Notebook](https://jupyter.org/) and [Marimo](https://marimo.io/). Prefer Marimo when possible: notebooks are plain Python files with clean Git diffs and reactive cells (cells automatically update when the variables they depend on change) help keep results consistent as code changes.

## Web Development

- Use [FastAPI](https://fastapi.tiangolo.com/) to create clean and simple REST API's supporting both synchronous and [asynchronous](https://fastapi.tiangolo.com/async/) routes
- Use [niquests](https://github.com/jawah/niquests) (the successor of requests) for network requests (being fast, supporting async, http/2 & much more)

## CLI

- For creating CLI: [cyclopts](https://github.com/BrianPugh/cyclopts)
- For formatting console output: [rich](https://github.com/Textualize/rich)
- Progress bar: [tqdm](https://github.com/tqdm/tqdm)

## Desktop GUI Apps

[PyTauri](https://github.com/pytauri/pytauri/) / [PyLoid](https://github.com/pyloid/pyloid) / [PyWebView](https://github.com/r0x0r/pywebview)

## Concurrency

Standard CPython traditionally uses a Global Interpreter Lock (GIL), which prevents multiple threads from executing CPU-bound Python code in parallel within a single interpreter. For CPU-bound Python code, multiprocessing is therefore commonly used for parallel execution. Threads and async are primarily used for concurrent I/O, such as network and filesystem operations.

CPython 3.13 introduced free-threaded builds that can run without the GIL, allowing Python threads to execute in parallel across CPU cores. Traditional GIL-enabled builds remain the default for now.

- On multi-threading: <https://glyph.twistedmatrix.com/2014/02/unyielding.html>
- Good ref on Python multiprocessing: <https://pythonspeed.com/articles/python-multiprocessing/>

### Multi-Processing

Use [joblib](https://joblib.readthedocs.io/en/stable/index.html) for sane multi-processing. Note that multi-processing should only be used to parallelize very CPU heavy tasks, since the overhead of starting processes is very high (always benchmark).

```python
from math import sqrt
from joblib import Parallel, delayed

# Runs in 4 processes in parallel, preserves input order
results = Parallel(n_jobs=4)(delayed(sqrt)(i ** 2) for i in range(16))
print(results)
```

### Async

I do not like async syntax wise (just personal preference) - I prefer multi-threading to speed up heavy IO tasks ([relevant HN thread](https://news.ycombinator.com/item?id=45106189)).

```python
import asyncio
import niquests

async def fetch_multiple_urls(urls):
    async with niquests.AsyncSession() as client:
        tasks = [client.get(url) for url in urls]
        responses = await asyncio.gather(*tasks)
        return responses
```

- <https://trio.readthedocs.io/en/stable/tutorial.html>
  - <https://vorpus.org/blog/notes-on-structured-concurrency-or-go-statement-considered-harmful/>
- <https://github.com/pomponchik/transfunctions>

## Generators

For efficient (lazy / easy on RAM) code

```python
# Loads entire file into RAM
def read_large_file_bad(filename):
    with open(filename) as f:
        return [int(line.strip()) for line in f]

# Only keeps one line in memory
def read_large_file_good(filename):
    with open(filename) as f:
        for line in f:
            yield int(line.strip())

# Memory efficient processing (file can be bigger than RAM)
total_sum = 0
for number in read_large_file_good("huge_file.txt"):
    total_sum += number
```

## SQLite

SQLite3 support is built into the Python standard lib and a simple option to embed, store and analyze relational data.

When creating tables always use the STRICT keyword, to enfore type consistency on INSERT and UPDATE operations. This prevents ugly typing bugs that are possible - as Python does not guarantee type consistency at runtime.

- <https://bigcodenerd.org/blog/sqlite-type-checking-gochas/>

## Postgres

Postgres is very versatile and powerful DBMS. Use it with [psycopg](https://github.com/psycopg/psycopg) and a docker image.

```python
from contextlib import asynccontextmanager
from fastapi import Depends, FastAPI
import psycopg_pool
import psycopg

conn_string = "postgres://postgres@localhost"

pool = psycopg_pool.AsyncConnectionPool(conn_string, open=False)

@asynccontextmanager
async def lifespan(app: FastAPI):
    await pool.open()
    yield
    await pool.close()

app = FastAPI(lifespan=lifespan)

async def get_conn():
    async with pool.connection() as conn:
	    yield conn

@app.get("/visit/")
async def add_visit(conn = Depends(get_conn)):
    async with conn.cursor() as cursor:
        # Run our queries
        await cursor.execute("insert into visits(timestamp) values (now())")

    return {"message": "Visit logged"}
```

- <https://blog.danielclayton.co.uk/posts/database-connections-with-fastapi/>
- <https://spwoodcock.dev/blog/2024-10-fastapi-pydantic-psycopg/>

## Docker

Bundle your apps and make them reproducible using docker (with uv or pixi).

- Uv: <https://docs.astral.sh/uv/guides/integration/docker/#getting-started>
- Pixi: <https://github.com/prefix-dev/pixi-docker/blob/main/README.md>

## Logging

Use [loguru](https://github.com/Delgan/loguru) (comes with a multi-processing queue that just works)

## Performance

Use a profiler ([pyinstrument](https://github.com/joerick/pyinstrument)) to find slow or RAM consuming code paths.

Use C / C++ / Rust / Zig / [Mojo](https://mojolang.org/) etc. for performance critical code or try [PyPy](https://pypy.org/) and [Cython](https://cython.org/) first. Or check out a transpiler <https://github.com/py2many/py2many> / <https://github.com/paiml/depyler>.

#coding
