Here you can find all information about the [CallstackLibrary][1] as well as the documentation of the source code.

## The features
This library can translate backtraces obtained by the function `backtrace` into a human-readable format.
It will use the debug symbols of the application, in case they are not available, the information obtained
by the dynamic linker is used.  
Additional **C++** functionality and optimizations can be enabled while compiling the library.

There is also a [wrapper class][7] for simplified usage of this library in C++ code.

Additionally, there is an [exception class capable of printing its construction stacktrace][6].

## How to use
- Using the function [`callstack_new()`][2] a callstack can be generated.
- The getter functions [`callstack_toArray()`][3] provides simple access to the translated callstack.
- The callstack structure can also be placed anywhere and filled using the functions [`callstack_emplace()`][4] and
[`callstack_emplaceWithBacktrace()`][5].

> [!TIP]
> **Example**:
> ```C
> #include <stdio.h> // For printf(...)
> 
> #include <callstack.h>
> 
> int main(void) {
>     struct callstack* callstack = callstack_new();
>     struct callstack_frame* frames = callstack_toArray(callstack);
>     
>     printf("The current callstack:\n");
>     for (size_t i = 0; i < callstack_getFrameCount(callstack); ++i) {
>         printf("In: (%s) %s (%s:%ld)\n", callstack_frame_getShortestName(&frames[i]), 
>                                          frames[i].function == NULL ? "???" : frames[i].function,
>                                          callstack_frame_getShortestSourceFileOr(&frames[i], "???"),
>                                          frames[i].sourceLine);
>     }
>     
>     callstack_delete(callstack);
> }
> ```

### C++ support
With the [C++ wrapper class][7] the lifecycle management of callstack objects is simplified.  
To use it, you need to do nothing - it is automatically included if you compile your code with a C++ compiler.

The move semantic is also supported by the wrapper if compiled using a compiler supporting C++11.

In order to get demangled C++ function names, the library needs to be compiled with the **C++** exclusive functions
enabled, [see below][8].

> [!TIP]
> **Example**:
> ```C++
> #include <iostream>
> 
> #include <callstack.h>
> 
> int main() {
>     lcs::callstack callstack;
>     callstack_frame* frames = callstack_toArray(callstack);
>     
>     std::cout << "The current callstack:" << std::endl;
>     for (size_t i = 0; i < callstack_getFrameCount(callstack); ++i) {
>         std::cout << "In: (" << callstack_frame_getShortestName(&frames[i])
>                   << ") "    << (frames[i].function == NULL ? "???" : frames[i].function)
>                   << " ("    << callstack_frame_getShortestSourceFileOr(&frames[i], "???")
>                   << ":"     << frames[i].sourceLine
>                   << ")"     << std::endl;
>     }
> }
> ```

### Callstack exceptions
With the [callstack exception][6] an exception capable of creating and printing its construction stacktrace is available.

It can be thrown directly:
```C++
// main.cpp

#include <iostream>

#include <callstack_exception.hpp>

void bar() {
    throw lcs::exception("Callstack exception with a message");
}

void foo() { bar(); }

int main() {
    try {
        foo();
    } catch (std::exception& e) {
        std::cerr << e.what() << std::endl;
    }
}
```
Compiled and linked on macOS using `c++ -g main.cpp -I<path/to/library>/include -L<path/to/library> -lcallstack` and after
[enabling **C++** functions][8] of the library creates the following output:
```
lcs::exception: "Callstack exception with a message", stacktrace:
At: (a.out) lcs::callstack::callstack(bool) (include/callstack.hpp:81)
in: (a.out) lcs::callstack::callstack(bool) (include/callstack.hpp:79)
in: (a.out) lcs::exception::exception(char const*, bool) (include/callstack_exception.hpp:126)
in: (a.out) lcs::exception::exception(char const*, bool) (include/callstack_exception.hpp:127)
in: (a.out) bar() (main.cpp:8)
in: (a.out) foo() (main.cpp:11)
in: (a.out) main (main.cpp:15)
in: (/usr/lib/dyld) start + 1903
```

#### Extending the callstack exception
The [callstack exception][6] can easily serve as base class for other exceptions:

```C++
// main.cpp

#include <iostream>

#include <callstack_exception.hpp>

class CustomStacktraceException: public lcs::exception {};

void foo() {
    throw CustomStacktraceException();
}

void bar() { foo(); }

int main() {
    try {
        bar();
    } catch (std::exception& e) {
        std::cerr << e.what() << std::endl;
    }
}
```
Compiled and linked on Debian using `g++ -g main.cpp -I<path/to/library>/include -L<path/to/library> -lcallstack` and after
[enabling **C++** functions][8] of the library creates the following output:
```
CustomStacktraceException, stacktrace:
At: (a.out) lcs::callstack::callstack(bool) (include/callstack.hpp:81)
in: (a.out) lcs::exception::exception(bool) (include/callstack_exception.hpp:116)
in: (a.out) CustomStacktraceException::CustomStacktraceException() (main.cpp:7)
in: (a.out) foo() (main.cpp:10)
in: (a.out) bar() (main.cpp:13)
in: (a.out) main (main.cpp:17)
in: (/usr/lib/x86_64-linux-gnu/libc.so.6) << Unknown >>
in: (/usr/lib/x86_64-linux-gnu/libc.so.6) __libc_start_main + 133
in: (a.out) _start + 33
```

### Enabling additional C++ exclusive functions
The C++ name demangler and a few other optional functions are disabled by default. To enable them while compiling the
library, pass `CXX_FUNCTIONS=true` to `make`:
```shell
make CXX_FUNCTIONS=true
```

The C++ optimizations can be enabled by passing `CXX_OPTIMIZED=true` the same way:
```shell
make CXX_OPTIMIZED=true
```

The two flags can be combined:
```shell
make CXX_FUNCTIONS=true CXX_OPTIMIZED=true
```

When linking statically against the [CallstackLibrary][1] with C++ functions and / or optimizations enabled the application
additionally needs to be linked against the C++ standard library of your compiler (this is usually already the case when
linking C++ code).

[1]: https://github.com/mhahnFr/CallstackLibrary
[2]: https://github.com/mhahnFr/CallstackLibrary/wiki/callstack.h#struct-callstack-6-callstack_newvoid
[3]: https://github.com/mhahnFr/CallstackLibrary/wiki/callstack.h#struct-callstack_frame-3-callstack_toarraystruct-callstack-6
[4]: https://github.com/mhahnFr/CallstackLibrary/wiki/callstack.h#bool-callstack_emplacestruct-callstack-6
[5]: https://github.com/mhahnFr/CallstackLibrary/wiki/callstack.h#bool-callstack_emplacewithbacktracestruct-callstack-6-void--int
[6]: https://github.com/mhahnFr/CallstackLibrary/wiki/callstack_exception.hpp
[7]: https://github.com/mhahnFr/CallstackLibrary/wiki/callstack.hpp#class-callstack
[8]: #enabling-additional-c-exclusive-functions
