In this header the general access to the library can be found.

The wrapper class declared in [`callstack.hpp`](https://www.github.com/mhahnFr/CallstackLibrary/wiki/callstack.hpp)
is automatically included by this header when compiled using a C++ compiler.

### `struct callstack`
The structure of a callstack. It consists of the translation type and status, the backtrace and the
translated callstack.

### `struct callstack * callstack_new(void)`
Creates a callstack of the calling function. The backtrace of the calling function is created.
The `struct` is allocated and needs to be freed using the function [`callstack_delete(struct callstack *)`](#void-callstack_deletestruct-callstack).
In case of an error, `NULL` is returned.

### `struct callstack * callstack_newWithAddress(void *)`
Creates a callstack of the calling function, ignoring all frames after the given stack address.
The `struct` is allocated and needs to be freed using the function [`callstack_delete(struct callstack *)`](#void-callstack_deletestruct-callstack).
In case of an error, `NULL` is returned.

### `bool callstack_emplace(struct callstack *)`
Constructs the given callstack object. Stores the backtrace of the calling function. The callstack object
needs to be destructed using the function [`callstack_destroy(struct callstack *)`](#void-callstack_destroystruct-callstack) after use.  
Returns `false` if an error occured during the initialization of the given callstack object.

### `bool callstack_emplaceWithAddress(struct callstack *, void *)`
Constructs the given callstack object. Stores the backtrace of the calling function, ignoring
all frames after the given stack address. The callstack object needs to be destructed using the function
[`callstack_destroy(struct callstack *)`](#void-callstack_destroystruct-callstack) upon successfull
construction and use.

### `bool callstack_emplaceWithBacktrace(struct callstack *, void *[], int)`
Constructs the given callstack object. Copies the given callstack into the given object. If the trace
is longer than
[`CALLSTACK_BACKTRACE_SIZE`](https://www.github.com/mhahnFr/CallstackLibrary/wiki/callstack_defs.h#CALLSTACK_BACKTRACE_SIZE),
only the first addresses are copied. The callstack object needs to be destructed using the function
[`callstack_destroy(struct callstack *)`](#void-callstack_destroystruct-callstack) after use.  
Returns `false` if the given trace length is smaller than zero.

### `void callstack_copy(struct callstack *, const struct callstack *)`
Copies the given callstack. The given callstack is destroyed before the contents of the other one copied.

### `char ** callstack_toArray(struct callstack *)`
Creates an array of strings out of the backtrace and returns it. The backtrace is only constructed
if it has not already been created. Returns `NULL` if an error happens.  
_The returned string array must not be freed._

### `const char * callstack_toString(struct callstack *, char)`
Creates a single string out of the backtrace and returns it. The given separator character is used to
separate the lines. The string is allocated and needs to be `free`d. Returns `NULL` if an error happens.

### `size_t callstack_getFrameCount(struct callstack *)`
Returns the number of frames stored in the given callstack.

### `enum callstack_type callstack_getType(struct callstack *)`
Returns the type of the given callstack. See
[callstack_type.h](https://www.github.com/mhahnFr/CallstackLibrary/wiki/callstack_type.h)
for more information about the possible values.

### `bool callstack_isTranslated(struct callstack *)`
Returns whether the given callstack is already translated.

### `void callstack_destroy(struct callstack *)`
Destroys the contents of the given callstack object.

### `void callstack_delete(struct callstack *)`
Destroys and deallocates the given callstack object.
