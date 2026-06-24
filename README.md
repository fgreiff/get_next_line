*This project has been created as part of the 42 curriculum by fgreiff.*

# get_next_line — Reading a File Descriptor, One Line at a Time

![C](https://img.shields.io/badge/language-C-blue.svg)
![Norm](https://img.shields.io/badge/norminette-passing-brightgreen)
![Score](https://img.shields.io/badge/score-125%2F100-success)

## Description

**get_next_line** implements a function that reads and returns one line at a time from a file descriptor, handling successive calls correctly across any `BUFFER_SIZE`. It works on regular files, standard input, and — in the bonus — multiple file descriptors simultaneously.

The key concept introduced by this project is the **static variable**: a local variable that retains its value between function calls, used here to carry unprocessed data from one call to the next without relying on global state.

```c
char *get_next_line(int fd);
```

**Return value:** the line just read (including the trailing `\n`), or `NULL` when there is nothing left to read or an error occurs. The last line of a file is returned without `\n` if the file does not end with one.

---

## Algorithm & Design

Each call to `get_next_line` follows three steps:

1. **Read into a buffer** — `read()` fills a stack-allocated buffer of `BUFFER_SIZE` bytes. The result is appended to a `static char *` that acts as a persistent accumulator for the current file descriptor.

2. **Search for a newline** — once `read()` returns, the accumulator is scanned for `\n`. If one is found, everything up to and including it is extracted as the line to return.

3. **Trim the accumulator** — the portion after the newline is kept in the static variable for the next call; the rest is freed.

This approach reads only as much as necessary per call and never loads the entire file into memory, which is exactly what the subject requires. The `BUFFER_SIZE` is a compile-time define (`-D BUFFER_SIZE=n`), so the function must work correctly for any value — including 1 and very large numbers — without changing logic.

**Bonus — multiple file descriptors:** instead of a single `static char *`, a `static char *stash[OPEN_MAX]` array is used, indexed by `fd`. Each descriptor gets its own independent accumulator, implemented with a single static variable as required.

---

## Instructions

### Requirements

- `cc` compiler with flags `-Wall -Wextra -Werror`
- `make` (optional — this project has no Makefile requirement, files compile directly)

### Compilation

```bash
# Mandatory — single file descriptor
cc -Wall -Wextra -Werror -D BUFFER_SIZE=42 get_next_line.c get_next_line_utils.c main.c -o gnl

# Bonus — multiple file descriptors
cc -Wall -Wextra -Werror -D BUFFER_SIZE=42 get_next_line_bonus.c get_next_line_utils_bonus.c main.c -o gnl_bonus
```

The project must also compile **without** the `-D BUFFER_SIZE` flag; a sensible default is defined in the header.

### Usage

```c
#include "get_next_line.h"
#include <fcntl.h>
#include <stdio.h>

int main(void)
{
    int     fd;
    char    *line;

    fd = open("file.txt", O_RDONLY);
    while ((line = get_next_line(fd)) != NULL)
    {
        printf("%s", line);
        free(line);
    }
    close(fd);
    return (0);
}
```

---

## Bonus Features

- Implemented using **a single static variable** (an array indexed by file descriptor).
- Supports **multiple concurrent file descriptors** — each `fd` maintains its own independent reading state across interleaved calls.

---

## Resources

- [`man 2 read` — Linux manual page](https://man7.org/linux/man-pages/man2/read.2.html)
- [`man 2 open` — Linux manual page](https://man7.org/linux/man-pages/man2/open.2.html)
- [Static variables in C — GeeksforGeeks](https://www.geeksforgeeks.org/static-variables-in-c/)
- [File descriptors explained — GNU libc manual](https://www.gnu.org/software/libc/manual/html_node/File-Descriptors.html)
