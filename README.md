# MINISHELL

A **Minimum Viable Product (MVP)** Unix-style shell implementation written in C.  
This project demonstrates basic shell functionality, including command execution, pipes, redirections, and environment variable handling.

---

## 📌 Overview

MINISHELL is an MVP shell program designed to give hands-on experience with **core systems programming concepts**. It reads user input, parses command lines, and executes commands either as built-ins or external programs.  
As an MVP, it implements **essential shell features only**, providing a foundation to expand upon for more advanced shell functionality.

---

## 📂 Project Structure
MINISHELL/
├── includes/ # Header files
├── src/ # Source code files
├── Makefile # Build script
└── ... # Other source and config files

## ▶️ Usage (What It Does)

After building, MINISHELL provides an interactive prompt where users can type commands. The MVP version supports:

- Executing commands available in the system PATH
- Basic pipes (`|`) and input/output redirection (`<`, `>`, `>>`)
- Environment variable expansion (`$HOME`, `$?`)
- Simple built-in commands

An example implementation is provided in `main.c` to demonstrate how to use the shell interactively.

---

## 🛠 Tech Stack

- **Language:** C  
- **Build System:** GNU Make  
- **Concepts Practiced:**
  - Process creation and management
  - Pipes and I/O redirection
  - Environment variable handling
  - Signal handling
  - Tokenization and parsing

---

## 🚀 Build & Run

1. Clone the repository:
   ```bash
   git clone https://github.com/KKEEC/MINISHELL.git
   cd MINISHELL
   make
   ./minishell
