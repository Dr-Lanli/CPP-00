# C++ Module 00

Introduction to Object-Oriented Programming in **C++98** (42 Common Core).  
This module covers namespaces, classes, member functions, `stdio` streams, `const`, and basic C++ project structure.

All exercises compile with `c++` using `-Wall -Wextra -Werror -std=c++98`.

---

## Project Structure

```text
CPP-00/
├── en.subject.pdf
├── ex00/
│   ├── Makefile
│   └── megaphone.cpp
└── ex01/
    ├── Makefile
    ├── Contact.hpp
    ├── Contact.cpp
    ├── PhoneBook.hpp
    ├── PhoneBook.cpp
    └── main.cpp
```

> **Note:** Exercise 02 (*The Job Of Your Dreams*) is optional in the subject and is not included here.

---

## Exercises

### ex00: Megaphone

Converts command-line arguments to uppercase and prints them to standard output. If no arguments are provided, it outputs `* LOUD AND UNBEARABLE FEEDBACK NOISE *`.

**Build & Run:**
```bash
cd ex00
make
./megaphone "shhhhh... I think the students are asleep..."
./megaphone Damnit " ! " "Sorry students, I thought this thing was off."
./megaphone
```

---

### ex01: My Awesome PhoneBook

An interactive command-line phonebook storing up to **8 contacts** in a fixed-size array (no dynamic allocation). When adding a 9th contact, it wraps around and overwrites the oldest entry starting at index `0`.

Implemented with two classes:
- `Contact`: holds private fields (`_first_name`, `_last_name`, `_nick_name`, `_phone_number`, `_dark_secret`) with getters and setters.
- `PhoneBook`: handles command parsing and contact lookup.

**Supported commands:**
- `ADD`: prompts for all 5 contact fields. Empty fields are rejected, and the phone number only accepts digits and `+`.
- `SEARCH`: displays a 4-column table (`INDEX | FIRST NAME | LAST NAME | NICKNAME`), right-aligned and 10 characters wide (truncating longer text with `.`), then prompts for an index (`0`–`7`) to print the full contact details.
- `EXIT`: quits the program.

**Build & Run:**
```bash
cd ex01
make
./PhoneBook
```

---

## Makefile Targets

Both `ex00` and `ex01` provide standard Makefile rules:
- `make` / `make all`: builds the executable
- `make clean`: removes object files
- `make fclean`: removes object files and the executable
- `make re`: rebuilds from scratch

## Author
Lilian Monsat

[LinkedIn](https://www.linkedin.com/in/lilian-monsat)

## 42 School

This project was developed as part of the school's curriculum (https://42luxembourg.lu/).