
We can make the functions of one program run in another program written in completely different program, by creating the shared object (.so) (Linux) or dynamic link library (.dll) (Windows) files from the first file.

It's like compiling the file as we always do but instead of creating `.exe` file, we are creating `.so` file this time and this `.so` file can be opened by any other program and it can access functions from that program.

You can create `.so` libraries from languages that compile to native code, such as:
- **C**
- **C++**
- **Rust**
- **Fortran**
- **Go** (with some limitations)

```cpp
// mylib.cpp
extern "C" {
    int add(int a, int b) {
        return a + b;
    }
}
```

make sure to add `extern "C"` block in cpp, so that the function inside it uses C linkage, which makes it easier to call from another language.

Can make it directly in C.

Just compile it as always with `--shared` flag in C and `-shared` and `-fPIC` flags in CPP.
- `-shared`: Creates a shared library.
- `-fPIC`: Generates position-independent code (required for shared libraries).

#### To call the functions in different languages

```python
from ctypes import CDLL

lib = CDLL("./libmylib.so")
result = lib.add(3, 4)
print(result)  # Output: 7
```

```C
#include <dlfcn.h>
#include <stdio.h>

int main() {
    void* handle = dlopen("./libmylib.so", RTLD_LAZY);
    if (!handle) {
        fprintf(stderr, "%s\n", dlerror());
        return 1;
    }

    int (*add)(int, int) = dlsym(handle, "add");
    if (!add) {
        fprintf(stderr, "%s\n", dlerror());
        return 1;
    }

    printf("Result: %d\n", add(3, 4));  // Output: 7
    dlclose(handle);
    return 0;
}
```

```CPP
#include <dlfcn.h>
#include <iostream>

int main() {
    void* handle = dlopen("./libmylib.so", RTLD_LAZY);
    if (!handle) {
        std::cerr << dlerror() << std::endl;
        return 1;
    }

    auto add = reinterpret_cast<int(*)(int, int)>(dlsym(handle, "add"));
    if (!add) {
        std::cerr << dlerror() << std::endl;
        return 1;
    }

    std::cout << "Result: " << add(3, 4) << std::endl;  // Output: 7
    dlclose(handle);
    return 0;
}
```
