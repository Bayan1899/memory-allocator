# Memory allocator in C++

A replacement for `malloc`, `calloc`, `free` and `realloc` on Linux, built in three stages for an Operating Systems course.

| File | What it does |
|---|---|
| `malloc_1.cpp` | Basic `smalloc` that grows the heap with `sbrk`; no freeing |
| `malloc_2.cpp` | Keeps a linked list of blocks and reuses freed ones; adds `scalloc`, `sfree`, `srealloc` and usage statistics |
| `malloc_3.cpp` | Buddy allocator (128 B to 128 KB blocks) with splitting and merging; larger requests use `mmap` |

## Compile
Each file is a separate implementation with no `main`, so compile one and link it with your own program:
```bash
g++ -std=c++11 -c malloc_3.cpp
g++ your_program.cpp malloc_3.o -o your_program
```

## Known issues
- In `malloc_3.cpp`, `srealloc` can crash or corrupt data under repeated use.
