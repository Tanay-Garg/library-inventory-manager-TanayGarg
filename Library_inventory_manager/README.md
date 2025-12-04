# Library Inventory CLI

A small Python project to manage a library of books.

## Features

- `Book` class with title, author, ISBN and status (available / issued)
- `LibraryInventory` class to manage a list of `Book` objects
- Save and load catalog as JSON (`data/library.json`)
- Menu-driven command line interface (CLI)
- Proper exception handling and logging (`logs/library.log`)

## Run

```bash
python -m cli.main