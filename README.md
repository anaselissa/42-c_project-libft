# Libft

## Overview
**Libft** is a custom C library developed as the foundational project in the 42 curriculum. It re-implements a subset of the standard C library (`libc`) along with additional utility functions and data structures. The primary objective is to establish a deep understanding of memory management, pointer manipulation, and algorithm efficiency without relying on built-in tools.

This library (`libft.a`) serves as the core dependency for all subsequent C projects.

## Technical Implementation (Under the Hood)
The library is built with strict adherence to memory safety and defensive programming principles:
* **Byte-Level Memory Operations:** Functions like `ft_memcpy` and `ft_memset` utilize `unsigned char *` typecasting to ensure precise, byte-by-byte memory manipulation regardless of the underlying data type.
* **Overlap Handling:** `ft_memmove` implements conditional directional copying to safely transfer data between overlapping memory blocks without corruption.
* **Leak Prevention:** Dynamic allocation functions (e.g., `ft_split`, `ft_lstmap`) include built-in rollback mechanisms. If a `malloc` fails during a multi-allocation process, all previously allocated nodes/strings are explicitly freed to prevent memory leaks.
* **Data Structures:** Includes a full implementation of a singly linked list (`t_list`) for dynamic data storage, handling memory allocation, iteration, and safe deletion.

## Function Categories

### 1. Libc Functions
Standard C library re-implementations.
* **Memory:** `ft_memset`, `ft_bzero`, `ft_memcpy`, `ft_memmove`, `ft_memchr`, `ft_memcmp`, `ft_calloc`
* **String:** `ft_strlen`, `ft_strlcpy`, `ft_strlcat`, `ft_strchr`, `ft_strrchr`, `ft_strncmp`, `ft_strnstr`, `ft_strdup`
* **Type/Check:** `ft_isalpha`, `ft_isdigit`, `ft_isalnum`, `ft_isascii`, `ft_isprint`, `ft_toupper`, `ft_tolower`, `ft_atoi`

### 2. Additional Utility Functions
Functions for advanced string and memory manipulation.
* **String Operations:** `ft_substr`, `ft_strjoin`, `ft_strtrim`, `ft_split`, `ft_itoa`
* **Function Application:** `ft_strmapi`, `ft_striteri`
* **File Descriptor (I/O):** `ft_putchar_fd`, `ft_putstr_fd`, `ft_putendl_fd`, `ft_putnbr_fd`

### 3. Linked List Functions
Custom implementation of a singly linked list structure.

**Structure:**
```c
typedef struct s_list
{
    void            *content;
    struct s_list   *next;
} t_list;
```

**Operations:** `ft_lstnew`, `ft_lstadd_front`, `ft_lstsize`, `ft_lstlast`, `ft_lstadd_back`, `ft_lstdelone`, `ft_lstclear`, `ft_lstiter`, `ft_lstmap`

## Compilation & Usage

**1. Build the Library**
Run the following command in the root of the repository:
```bash
make
```

**2. Usage in Projects**
Include the header file in your C source code:
```c
#include "libft.h"
```

Compile your project by linking the generated static library:
```bash
cc your_file.c -L. -lft -o your_program
