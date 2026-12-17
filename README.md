# Garbag1337Collector

A small C11/POSIX allocator wrapper that tracks allocations in a doubly linked
list. It supports bulk release, not tracing or automatic garbage collection.

- `ft_malloc(size)` allocates storage aligned for ordinary C types. It returns
  `NULL` on allocation failure or if the requested size plus metadata would
  overflow.
- `ft_free(ptr)` removes and releases one live allocation from `ft_malloc`.
  Passing `NULL` does nothing. Foreign pointers and double frees are invalid.
- `free_all()` releases every tracked allocation. Call it only after all
  threads have stopped using or freeing those allocations.

The mutex protects the allocation list, not reads and writes to caller data.
Callers are responsible for coordinating pointer lifetimes.

## Build and verify

```sh
cc -std=c11 -Wall -Wextra -Werror -pthread tests/main.c ft_malloc.c -o /tmp/gc-test
/tmp/gc-test
```

The test checks overflow rejection, alignment, bulk release, and five threads
performing 500 allocations in total. It is a stress check, not a proof of race
freedom or a performance benchmark.

## Example

```c
#include "ft_malloc.h"

int main(void)
{
    int *count = ft_malloc(sizeof(*count));

    if (!count)
        return 1;
    *count = 42;
    free_all();
    return 0;
}
```
