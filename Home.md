Here you can find all informations about the CallstackLibrary as well as the documentation of the source code.

## The features
This library can translate backtraces obtained by the function `backtrace` into a human readable format.
It will use the debug symbols of the application, in case they are not available, the informations obtained
by the dynamic linker are used.  
Additionally, the name demangler for C++ names can be enabled.

## How to use
- Using the function [`callstack_new()`](https://www.github.com/mhahnFr/CallstackLibrary/wiki/callstack.h#struct-callstack--callstack_newvoid)
a callstack can be generated.
- The getter functions [`callstack_toArray()`](https://www.github.com/mhahnFr/CallstackLibrary/wiki/callstack.h#char--callstack_toArraystruct-callstack-) and [`callstack_toString()`](https://www.github.com/mhahnFr/CallstackLibrary/wiki/callstack.h#const-char--callstack_toStringstruct-callstack--char)
provide simple access to the translated callstack.
- The callstack struct can also be placed anywhere and filled using the functions [`callstack_emplace()`](https://www.github.com/mhahnFr/CallstackLibrary/wiki/callstack.h#void-callstack_emplacestruct-callstack-)
and [`callstack_emplaceWithBacktrace()`](https://www.github.com/mhahnFr/CallstackLibrary/wiki/callstack.h#void-callstack_emplaceWithBacktracestruct-callstack--void--size_t).

**Example**:
```C
#include <callstack.h>

#include <stdio.h>

int main() {
    struct callstack * callstack = callstack_new();
    char ** frames = callstack_toArray(callstack);
    
    printf("The current callstack:\n");
    for (size_t i = 0; i < callstack_getFrameCount(); ++i) {
        printf("In: %s\n", frames[i]);
    }
    
    callstack_delete(callstack);
}
```
