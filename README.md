# 📚 Library Book Management System

### C Programming Mini Hackathon — Problem 2

A simple **menu-driven Library Book Management System written in C**.  
The program maintains a collection of books and allows users to display, search, issue, and return books while keeping track of their availability.

---

## 👥 Team Details

| Details | Information |
|---|---|
| **Batch** | 30 |
| **Team No.** | 12 |
| **Team Name** | DEADC0DE.exe |
| **Language** | C |
| **Source File** | `Batch30_Team12_LibraryManagement.c` |

### Team Members

| # | Name | Roll No. | Responsibility |
|---|---|---|---|
| 1 | **Kanishk Garg** | **590037066** | Data structure, book initialization, display and search |
| 2 | **Aswmit Vats** | **590038155** | Issue/return operations and validation |
| 3 | **Vansh Brajpuriya** | **590031850** | Main menu, testing, documentation, GitHub and presentation |

All team members understand the complete program and its functionality.

---

# 1. Problem Statement

Create a C program to maintain a small collection of library books and track whether each book is **Available** or **Issued**.

### Requirements

- Store Book ID, title, author and availability status for at least 10 books.
- Display all books.
- Search for a book using its ID.
- Issue an available book.
- Return an issued book.
- Prevent a book from being issued more than once.
- Handle invalid operations safely.

---

# 2. Objectives

The main objectives of this project are:

- Apply fundamental C programming concepts to a real-world problem.
- Use **structures and arrays of structures** to organize data.
- Implement a menu-driven program using `switch` and `do-while`.
- Divide the program into separate functions.
- Handle valid and invalid user inputs.
- Understand how book availability can be updated during program execution.
- Test the program using normal and invalid test cases.

---

# 3. Features

| Feature | Description |
|---|---|
| 📖 Display All Books | Displays all 10 books with ID, title, author and status |
| 🔍 Search Book | Searches for a book using its Book ID |
| 📤 Issue Book | Issues a book only when it is available |
| 📥 Return Book | Returns a book only when it is currently issued |
| ⚠️ Duplicate Issue Prevention | Prevents an already issued book from being issued again |
| ⚠️ Invalid Return Prevention | Prevents returning a book that was not issued |
| ❌ Invalid ID Handling | Displays an appropriate message for an unknown Book ID |
| 🔢 Input Validation | Handles invalid menu/input values safely |
| 📊 Library Statistics | Displays total, available and issued book counts |

---

# 4. Program Design

## Book Structure

The information for each book is stored using a structure:

```c
struct Book
{
    int id;
    char title[50];
    char author[50];
    int available;
};
```

The `available` variable represents the current status:

```text
available = 1  →  Available
available = 0  →  Issued
```

The library contains an array of 10 books:

```c
struct Book books[MAX_BOOKS];
```

where:

```c
#define MAX_BOOKS 10
```

---

# 5. Functions Used

| Function | Purpose |
|---|---|
| `main()` | Controls the main menu and program execution |
| `initBooks()` | Initializes the 10 predefined books |
| `showMenu()` | Displays the main menu |
| `readInt()` | Reads integer input safely |
| `findBook()` | Searches for a Book ID and returns its array index |
| `displayBooks()` | Displays all books |
| `searchBook()` | Searches and displays a specific book |
| `issueBook()` | Issues an available book |
| `returnBook()` | Returns an issued book |
| `showStatistics()` | Displays total, available and issued book counts |

---

# 6. Program Algorithm

```text
START

Initialize 10 books

REPEAT

    Display Main Menu
    Read user's choice

    IF choice = 1
        Display all books

    ELSE IF choice = 2
        Read Book ID
        Search for the book
        Display book details if found

    ELSE IF choice = 3
        Read Book ID
        Search for the book

        IF book does not exist
            Display "Book not found"

        ELSE IF book is already issued
            Display "Book is already issued"

        ELSE
            Change status to Issued

    ELSE IF choice = 4
        Read Book ID
        Search for the book

        IF book does not exist
            Display "Book not found"

        ELSE IF book is already available
            Display "This book was not issued"

        ELSE
            Change status to Available

    ELSE IF choice = 5
        Display library statistics

    ELSE IF choice = 6
        Exit program

    ELSE
        Display invalid choice message

UNTIL choice = 6

STOP
```

---

# 7. Book Status Logic

### Issue Book

```text
Book found?
     |
     +---- No ----> Book not found
     |
    Yes
     |
Available?
     |
     +---- No ----> Book is already issued
     |
    Yes
     |
available = 0
     |
Issued Successfully
```

### Return Book

```text
Book found?
     |
     +---- No ----> Book not found
     |
    Yes
     |
Currently Issued?
     |
     +---- No ----> This book was not issued
     |
    Yes
     |
available = 1
     |
Returned Successfully
```

### State Changes

| Operation | Before | After |
|---|---|---|
| Issue | `available = 1` | `available = 0` |
| Return | `available = 0` | `available = 1` |

---

# 8. C Programming Concepts Used

| Concept | Usage |
|---|---|
| Variables | Menu choices, IDs, counters and indexes |
| Structures | Stores information about one book |
| Array of Structures | Stores all 10 book records |
| Strings | Stores book titles and authors |
| `for` Loop | Displaying, searching and counting books |
| `if / else` | Availability and validation checks |
| `switch` | Handles main menu choices |
| `do-while` | Repeats the menu until Exit |
| Functions | Separates different program operations |
| Conditional Operator | Displays Available/Issued status |
| `scanf()` | Reads user input |
| Input Validation | Prevents invalid input from causing an infinite loop |

---

# 9. How to Compile and Run

## Requirements

A C compiler such as **GCC** is required.

### Compile

```bash
gcc Batch30_Team12_LibraryManagement.c -o library
```

### Run on Linux/macOS

```bash
./library
```

### Run on Windows

```bash
gcc Batch30_Team12_LibraryManagement.c -o library.exe
.\library.exe
```

---

# 10. Program Screenshots

## 1. Display All Books

Displays all books currently stored in the library.

![Display All Books](screenshots/01_display_books.png)

---

## 2. Search Book

Searches for a book using its unique Book ID.

![Search Book](screenshots/02_search_book.png)

---

## 3. Issue Book

Issues Book ID `101` when it is available.

![Issue Book](screenshots/03_issue_book.png)

---

## 4. Issued Status Verification

After issuing Book ID `101`, its status changes from **Available** to **Issued**.

![Issued Status](screenshots/04_issued_status.png)

---

## 5. Duplicate Issue Prevention

Trying to issue the same book again is rejected.

![Duplicate Issue](screenshots/05_duplicate_issue.png)

---

## 6. Invalid Book ID

Searching for a Book ID that does not exist displays a **Book not found** message.

![Invalid Book ID](screenshots/06_invalid_book_id.png)

---

## 7. Return Book

An issued book can be returned successfully.

![Return Book](screenshots/07_return_book.png)

---

## 8. Invalid Return Prevention

Trying to return a book that is already available is rejected.

![Invalid Return](screenshots/08_invalid_return.png)

---

## 9. Library Statistics

Displays the total number of books and their current availability.

![Library Statistics](screenshots/09_statistics.png)

---

## 10. Exit Program

The program terminates normally when the user selects Exit.

![Exit Program](screenshots/10_exit.png)

---

# 11. Test Cases

| # | Test Case | Input | Expected Result |
|---|---|---|---|
| 1 | Display all books | `1` | All 10 books displayed |
| 2 | Valid search | `2 → 101` | Details of Book 101 displayed |
| 3 | Issue available book | `3 → 101` | Book issued successfully |
| 4 | Verify issue | `1` | Book 101 status shown as Issued |
| 5 | Duplicate issue | `3 → 101` again | Book is already issued |
| 6 | Invalid Book ID | `2 → 999` | Book not found |
| 7 | Return issued book | `4 → 101` | Book returned successfully |
| 8 | Invalid return | `4 → 101` again | Book was not issued |
| 9 | Library statistics | `5` | Correct book statistics displayed |
| 10 | Exit | `6` | Program exits successfully |

---

# 12. Sample Books

| ID | Title | Author | Initial Status |
|---|---|---|---|
| 101 | C Programming | Dennis Ritchie | Available |
| 102 | Let Us C | Yashavant Kanetkar | Available |
| 103 | Data Structures | Seymour Lipschutz | Issued |
| 104 | Programming in ANSI C | E. Balagurusamy | Available |
| 105 | The C Answer Book | Clovis Tondo | Available |
| 106 | Algorithms | Robert Sedgewick | Available |
| 107 | Digital Logic Design | M. Morris Mano | Available |
| 108 | Discrete Mathematics | Kenneth Rosen | Issued |
| 109 | Operating Systems | Abraham Silberschatz | Available |
| 110 | Computer Networks | Andrew Tanenbaum | Available |

---

# 13. Repository Structure

```text
Batch30_Team12_LibraryManagement/
│
├── README.md
├── Batch30_Team12_LibraryManagement.c
├── presentation.pptx
│
└── screenshots/
    ├── 01_display_books.png
    ├── 02_search_book.png
    ├── 03_issue_book.png
    ├── 04_issued_status.png
    ├── 05_duplicate_issue.png
    ├── 06_invalid_book_id.png
    ├── 07_return_book.png
    ├── 08_invalid_return.png
    ├── 09_statistics.png
    └── 10_exit.png
```

---

# 14. Limitations

- Book data is stored only in memory.
- Any status changes are lost when the program terminates.
- Books are predefined in the source code.
- New books cannot currently be added or deleted by the user.
- The program does not maintain library member records.
- There are no due dates or fine calculations.

---

# 15. Future Scope

The project can be extended with:

- File handling for permanent data storage.
- Add and delete book functionality.
- Search by book title or author.
- Student/member records.
- Book issue dates.
- Due dates.
- Fine calculation.
- Login system for administrators and students.
- Database integration.
- Graphical User Interface (GUI).

---

# 16. Conclusion

The **Library Book Management System** successfully implements the core requirements of the C Programming Mini Hackathon.

The program:

- Stores 10 books using an array of structures.
- Displays all books and their current status.
- Searches books using their IDs.
- Issues and returns books.
- Prevents duplicate issues and invalid returns.
- Handles invalid Book IDs and menu inputs.
- Calculates library statistics.

The use of structures, arrays, loops, conditional statements, functions, and a menu-driven design keeps the program simple, modular, easy to test, and easy to understand.

---

## 👨‍💻 Developed By — Team 12

**DEADC0DE.exe**

- **Kanishk Garg** — 590037066
- **Aswmit Vats** — 590038155
- **Vansh Brajpuriya** — 590031850

**Batch 30 | C Programming Mini Hackathon**