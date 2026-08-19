# Fast I/O in Competitive C++

By default, `std::cin` and `std::cout` synchronize their internal streams with the C standard library (`stdio`). Disabling this synchronization eliminates significant I/O overhead.

```cpp linenums="1"
#include <iostream>

inline void fast_io() {
    std::ios_base::sync_with_stdio(false);
    std::cin.tie(nullptr);
}
```

!!! warning "Safety Rule"
    Never mix `printf`/`scanf` with `std::cout`/`std::cin` after invoking `sync_with_stdio(false)`.