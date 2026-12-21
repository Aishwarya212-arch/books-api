# books-api
basic REST API, built with FASTAPI
# Books API
A basic REST API, built with FastAPI while following COURSE NAME.
It stores a list of books in memory and lets you:
- get all books, or filter them by category or author
- get one book by its title
- add, update and delete books

## How to run
1. Create a virtual environment and activate it
2. `pip install -r requirements.txt`
3. `fastapi dev books.py`
4. Open http://127.0.0.1:8000/docs to try the endpoints

## What I learned
- The difference between path and query parameters
- How GET, POST, PUT and DELETE map to CRUD
- Why route order matters: I hit a bug where two routes with
  the same shape caught each other's requests, and fixed it
