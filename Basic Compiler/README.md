# CSE420 Lab 1: Lexical Analyzer & Syntax Analyzer

## BRAC University — CSE420: Compiler Design

This project implements a **Lexical Analyzer (Scanner)** and **Syntax Analyzer (Parser)** for a subset of the C programming language using **Flex (Lex)** and **Bison (Yacc)**.

The lexical analyzer identifies tokens from a C source program, while the syntax analyzer checks whether the source code follows the specified grammar rules and logs the matched productions.

## Features

### Lexical Analysis
- Identifies keywords such as `if`, `else`, `while`, `for`, `int`, `float`, `return`, and others.
- Recognizes identifiers.
- Detects integer and floating-point constants.
- Identifies operators and punctuators.
- Handles whitespace and newlines.
- Tracks source code line numbers.

### Syntax Analysis
- Parses a subset of the C programming language using grammar rules.
- Uses Bison (Yacc) to implement the parser.
- Handles grammar ambiguities, including the dangling-else problem.
- Uses `SymbolInfo` to pass information between the lexer and parser.
- Logs matched grammar productions along with corresponding source code segments.

### Logging
- Generates a log file containing:
  - Recognized tokens and their associated symbols.
  - Line numbers.
  - Matched grammar rules.
  - Corresponding source code segments.
  - Total line count of the input source file.

## Technologies Used

- C/C++
- Flex (Lex)
- Bison (Yacc)
- Bash Shell Script

## Project Structure

```text
Student_ID/
├── Student_ID.l
├── Student_ID.y
├── symbol_info.h
├── script.sh
└── input.txt
```

## Requirements

Make sure the following tools are installed:

- GCC/G++
- Flex
- Bison

On Ubuntu or Debian-based Linux:

```bash
sudo apt install gcc g++ flex bison
```

## How to Run

### 1. Clone the Repository

```bash
git clone <repository-url>
cd <repository-name>
```

### 2. Navigate to the Project Directory

```bash
cd Student_ID
```

### 3. Run the Script

```bash
chmod +x script.sh
./script.sh input.txt
```

The script compiles the lexical analyzer and syntax analyzer and processes the provided C source file.

### 4. Check the Output

The generated log file will contain the token information, matched grammar rules, and line count.

```text
Student_ID_log.txt
```

## Input

The program accepts a C source code file as input through the command line.

Example:

```bash
./script.sh input.txt
```

## Output

The output is written to a log file named according to the student ID:

```text
Student_ID_log.txt
```

The log file includes lexical tokens, syntax rule matches, source code segments, and the total number of lines.

## Supported Language

The analyzer supports a subset of C, including:

- Function definitions
- Variable declarations
- Global and local variables
- Conditional statements
- Loop statements
- Expressions
- Operators and punctuators
- Function-related grammar constructs

The supported syntax is defined by the grammar provided in the lab specification.

## Course Information

- **Course:** CSE420 – Compiler Design
- **Institution:** BRAC University
- **Experiment:** Lab 1 – Constructing a Lexical Analyzer & Syntax Analyzer

---


