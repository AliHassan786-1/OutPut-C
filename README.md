# C Variables & Formatted Output (`out_put.c`)

A beginner C program demonstrating basic data types (`int`, `float`, `char`) and printing them with `printf` format specifiers (`%d`, `%f`, `%c`).

## Project Structure

- `out_put.c` — Source code demonstrating integer, floating-point, and character output.

## Concepts Covered

- Declaring and initializing `int`, `float`, and `char` variables
- Using `printf` format specifiers:
  - `%d` for integers (`int`)
  - `%f` for floating-point numbers (`float`)
  - `%c` for single characters (`char`)

## Prerequisites

- A C compiler (such as `gcc` / MinGW-w64)

## Build & Run

### Linux / macOS

```bash
gcc -Wall -Wextra -o out_put out_put.c
./out_put
```

### Windows (MinGW / GCC)

```powershell
gcc -Wall -Wextra -o out_put.exe out_put.c
.\out_put.exe
```

## Expected Output

```text
Ali your age is 22 
pi value is 3.140000 
My name First latter is A 
```

## GitHub Note

Do not commit compiled `.exe` binaries to the repository. Add a `.gitignore` file with:

```gitignore
*.exe
*.o
*.out
```
