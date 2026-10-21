# cpersist

**Keep C++ values between program runs.** Store data under a string label, load it by name, and commit changes to a file.

`C++20` · `CMake ≥ 3.16` · `OpenSSL`

[First example](#first-example) · [CMake integration](#cmake-integration) · [Source](include/cpersist.h) · [Contributing](CONTRIBUTING.md)

> novadusk fork of [Mher-DeLight/cpersist](https://github.com/Mher-DeLight/cpersist). This is an early-stage library; upstream release downloads and development remain with the original project.

## First example

```cpp
#include <cpersist.h>

int main() {
    SaveManager save;
    save.open("playerdata");

    int high_score = 10;
    save.sync("highscore", high_score);
    save.commit();
}
```

`sync` reads an existing value into the variable or writes the variable when the label is absent. `commit` persists the stored values. Inspect [SaveManager](include/cpersist.h) for explicit `contains`, `read` and `write` operations and custom serialization.

## CMake integration

From your application's root, place the source under `vendor/cpersist`:

```bash
git clone https://github.com/novadusk/cpersist.git vendor/cpersist
```

After defining your application's target in `CMakeLists.txt`:

```cmake
add_subdirectory(vendor/cpersist)
target_link_libraries(your_cmake_target PRIVATE cpersist)
```

Replace `your_cmake_target` with the target you created using `add_executable` or `add_library`. The library's [CMake configuration](CMakeLists.txt) publishes its include directory, requests C++20 and links `OpenSSL::Crypto`. Install the OpenSSL development package for your environment before configuring.

## Source map

| Path | Contents |
| --- | --- |
| [include/](include/) | Public API, serialization and supporting headers |
| [src/](src/) | Persistence, error handling and cryptography implementation |
| [tests/](tests/) | GoogleTest-based test code |
| [CMakeLists.txt](CMakeLists.txt) | Library target and optional `BUILD_TESTS` configuration |

For packaged source, see [upstream releases](https://github.com/Mher-DeLight/cpersist/releases). For contributions, read [CONTRIBUTING.md](CONTRIBUTING.md). Licensing is in [LICENSE](LICENSE).
