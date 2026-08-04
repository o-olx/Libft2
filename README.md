# Libft - 42 | [FRENCH VERSION] _english below_

## 📚 Description

Libft est le premier projet de l'école 42.
L'objectif est de recréer un ensemble de fonctions de la bibliothèque standard C, ainsi que quelques fonctions supplémentaires utiles pour les futurs projets.
Ce dépôt contient la libft originale, enrichie au fil du cursus à 42 avec des fonctions additionnelles, ainsi que les projets `ft_printf` et `get_next_line` intégrés à la bibliothèque.

---

## 🛠️ Fonctions implémentées

### Partie 1 - Fonctions de la libc
- `ft_isalpha`  
- `ft_isdigit`  
- `ft_isalnum`  
- `ft_isascii`  
- `ft_isprint`  
- `ft_strlen`  
- `ft_memset`  
- `ft_bzero`  
- `ft_memcpy`  
- `ft_memmove`  
- `ft_strlcpy`  
- `ft_strlcat`  
- `ft_toupper`  
- `ft_tolower`  
- `ft_strchr`  
- `ft_strrchr`  
- `ft_strncmp`  
- `ft_memchr`  
- `ft_memcmp`  
- `ft_strnstr`  
- `ft_atoi`  
- `ft_calloc`  
- `ft_strdup`  

### Partie 2 - Fonctions supplémentaires
- `ft_substr`  
- `ft_strjoin`  
- `ft_strtrim`  
- `ft_split`  
- `ft_itoa`  
- `ft_strmapi`  
- `ft_striteri`  
- `ft_putchar_fd`  
- `ft_putstr_fd`  
- `ft_putendl_fd`  
- `ft_putnbr_fd`  

### Partie bonus (gestion des listes chaînées)
- `ft_lstnew`  
- `ft_lstadd_front`  
- `ft_lstsize`  
- `ft_lstlast`  
- `ft_lstadd_back`  
- `ft_lstdelone`  
- `ft_lstclear`  
- `ft_lstiter`  
- `ft_lstmap`

### Ajout de ft_printf et get_next_line

---

## ⚙️ Compilation

| Commande      | Description                                   |
| ------------- | --------------------------------------------- |
| `make`        | Compile la bibliothèque et génère `libft.a`   |
| `make clean`  | Supprime les fichiers objets (`.o`)           |
| `make fclean` | Supprime les fichiers objets **et** `libft.a` |
| `make bonus` | Compile les exercices bonus                   |
| `make re`     | Supprime les fichiers ojets, la lib, puis recompile tout |

---

## 🫐 Auteur

* Océane (ocviller)
* Piscine de Mars 2025
* Projet réalisé à 42 Paris, 2025

-------------------------------------------------------------------------------------------------------------------------------------------

# Libft - 42 | [ENGLISH VERSION]

## 📚 Description

Libft is the first project at 42 School.
Its goal is to recreate a set of functions from the C standard library, along with several additional utility functions that will be useful for future projects.

This repository contains the original **libft**, which has been expanded throughout the 42 curriculum with additional utility functions, as well as the **ft_printf** and **get_next_line** projects integrated directly into the library.

---

## 🛠️ Implemented Functions

### Part 1 - Libc Functions
- `ft_isalpha`
- `ft_isdigit`
- `ft_isalnum`
- `ft_isascii`
- `ft_isprint`
- `ft_strlen`
- `ft_memset`
- `ft_bzero`
- `ft_memcpy`
- `ft_memmove`
- `ft_strlcpy`
- `ft_strlcat`
- `ft_toupper`
- `ft_tolower`
- `ft_strchr`
- `ft_strrchr`
- `ft_strncmp`
- `ft_memchr`
- `ft_memcmp`
- `ft_strnstr`
- `ft_atoi`
- `ft_calloc`
- `ft_strdup`

### Part 2 - Additional Functions
- `ft_substr`
- `ft_strjoin`
- `ft_strtrim`
- `ft_split`
- `ft_itoa`
- `ft_strmapi`
- `ft_striteri`
- `ft_putchar_fd`
- `ft_putstr_fd`
- `ft_putendl_fd`
- `ft_putnbr_fd`

### Bonus Part (Linked List Functions)
- `ft_lstnew`
- `ft_lstadd_front`
- `ft_lstsize`
- `ft_lstlast`
- `ft_lstadd_back`
- `ft_lstdelone`
- `ft_lstclear`
- `ft_lstiter`
- `ft_lstmap`

### Additional Modules
- `ft_printf`
- `get_next_line`

---

## ⚙️ Compilation

| Command | Description |
| ------- | ----------- |
| `make` | Compiles the library and generates `libft.a` |
| `make clean` | Removes object files (`.o`) |
| `make fclean` | Removes object files and `libft.a` |
| `make bonus` | Compiles the bonus functions |
| `make re` | Removes the object files and the library, then recompiles everything |

---

## 🫐 Author

- Océane (`ocviller`)
- March 2025 Piscine
- Completed at 42 Paris in 2025
