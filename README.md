*This activity has been created as part of the 42 curriculum by aaleassa.*

# Libft

## Description
**Libft** is the very first project in the 42 curriculum. The goal of this activity is to recode a set of standard C library functions (libc) as well as other utility functions that are not part of the standard C library but are extremely useful.

This project allows us to understand the inner workings of low-level programming, memory management, and pointer manipulation. The resulting library (`libft.a`) will serve as a toolbox for future projects within the 42 curriculum.

## Library Description
The library is written in **C** and includes custom implementations of various standard functions. It focuses on stability, memory safety, and strict adherence to the **42 Norm**.

The library covers the following categories:
* **Libc Functions:** Re-implementation of standard functions like `memset`, `memcpy`, `strlen`, `isalpha`, `atoi`, `calloc`, `strdup`, etc.
* **Additional Functions:** String manipulation tools such as `ft_substr`, `ft_strjoin`, `ft_strtrim`, `ft_split`, `ft_itoa`, and `ft_strmapi`.
* **(Linked Lists):** A set of functions to manipulate linked lists (`t_list`), including creation, addition, iteration, deletion, and mapping (`ft_lstnew`, `ft_lstadd_back`, `ft_lstmap`, etc.).

## Instructions

### 1. Compilation
To compile the library, run the following command in the root of the repository:

```bash
make
