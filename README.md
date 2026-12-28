# Simple shell

A small Unix command-line shell in C. The goal is to read a command, find the program in `PATH` and run it in a new process.

Built for the ALX Software Engineering programme.

> **Status: unfinished.** The project does not compile yet. See [What is missing](#what-is-missing).

## Design

```mermaid
flowchart LR
    A[Show prompt] --> B[Read line]
    B --> C[Split into words]
    C --> D{Built-in?}
    D -->|yes| E[Run function]
    D -->|no| F[Search PATH]
    F --> G[fork and execve]
    E --> A
    G --> H[Wait for exit status]
    H --> A
```

- The prompt appears only when input comes from a terminal, so scripts can be piped in.
- A command that is not found sets the exit status to 127. One without permission sets it to 126.
- The planned built-ins are `exit`, `env`, `help`, `history`, `setenv`, `unsetenv`, `cd` and `alias`.

| File | Contents |
| --- | --- |
| `shell.h` | Types and prototypes |
| `hshs.c` | Main loop, built-in table and process creation |
| `pathh.c` | Searching `PATH` |
| `infoo.c` | Setting up and freeing the shell's state |
| `list_string.c`, `list_string1.c` | Linked lists, for history and aliases |
| `string.c` to `string3.c` | String helpers |
| `memory.c`, `memory1.c` | Memory helpers |
| `check.c`, `err.c` | Input checks and error messages |
| `main.c` | A practice program, not the shell's entry point yet |

## What is missing

- [ ] The `AWS` structure in `shell.h`, which every file needs. It refers to itself before it is defined, so nothing compiles.
- [ ] One `main` function that starts the shell. There are several practice ones now.
- [ ] The functions behind the built-ins
- [ ] Reading input: `g_input` is called but not written
- [ ] String helpers such as `_strlen` and `_strcmp`, which still hold practice code

## Author

[Marwan Mostafa](https://github.com/Marwan-Mostafa)
