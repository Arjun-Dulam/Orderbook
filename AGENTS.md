# AGENTS.md

## Cursor Cloud specific instructions

This is a C++20 CMake project (limit order matching engine). No external services, databases, or network dependencies are needed — only a C++20 compiler and CMake 3.21+.

### Build & Run

See `README.md` "Building & Running" section for standard commands. Key points:

- **Must use g++-12** (or another GCC version that works): the default Clang 18 on Ubuntu 24.04 fails to link against `libstdc++` unless a manual symlink is created. Configure with:
  ```
  CC=gcc-12 CXX=g++-12 cmake -B build
  cmake --build build -j$(nproc)
  ```
- Dependencies (Google Test v1.14.0, Google Benchmark v1.8.3) are fetched automatically via CMake `FetchContent` on first configure — internet access is required for the initial build.

### Gotchas

- The `build/` directory caches the compiler choice. If switching compilers, delete `build/` entirely first (`rm -rf build`).
- The `BM_RemoveOrder_VaryDepth/15000000` benchmark can take ~8+ seconds. The full OrderBook benchmark suite may take several minutes.
- `ExchangeTests` uses ThreadSanitizer (`-fsanitize=thread`); `OrderBookTests` uses AddressSanitizer + UBSan (`-fsanitize=address -fsanitize=undefined`). These sanitizers cannot be combined in a single binary.
- A `#include <algorithm>` was added to `include/orderbook.hpp` to fix a missing header that prevented compilation with modern GCC/Clang (needed for `std::remove_if`).
