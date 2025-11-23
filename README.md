# Library Inventory Manager

This project is a console-based Library Inventory Manager application designed for managing book records in a library. It provides efficient functions for adding, issuing, returning, searching, and displaying books, using a structured Python class-based implementation.

## Features

- Add new books to the inventory
- Issue books by ISBN (mark as issued)
- Return books by ISBN (mark as available)
- View all available books in the library
- Search for books by title
- Search for books by ISBN
- Persistent data storage in a JSON file (catalog.json)
- Activity logging for all major operations (library.log)

## Requirements

- Python 3.13.5 or higher
- No third-party libraries are required; uses standard Python libraries: json, logging, pathlib

## Setup

1. Clone/download the project files.
2. Ensure Python is installed and available in your system PATH.
3. Place the notebook/project file (Libraryassignment.ipynb) in your working directory.
4. On first run, a catalog.json file will be created for storing book information and a library.log file for logging actions.

## How to Run

1. Open the notebook and run the complete code, or export the code cells to a .py script and run it using:
     2. The program displays a menu with options:

- 1. Add Book
- 2. Issue Book
- 3. Return Book
- 4. View All Books
- 5. Search by Title
- 6. Search by ISBN
- 7. Exit

3. Enter the corresponding number to perform an operation. Follow the onscreen prompts for additional information like book title, author, and ISBN.

## Data Storage

- Book data is saved in catalog.json; each operation updates this file automatically.
- Program actions and errors are recorded in library.log for auditing and troubleshooting.

## Author

- Name: Pawan Kumar Singh
- Roll No.: 2501730252
- Section: E
- Class: B.Tech CSE AI ML
