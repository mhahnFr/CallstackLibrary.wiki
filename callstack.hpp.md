This header defines the C++ wrapper class for the [callstack structure][1].  
It's _not_ necessary to include this header on its own, this is automatically done by [`callstack.h`][2].

# `namespace lcs`
The namespace used to separate the wrapper class from the [`struct callstack`][1], declared in
[`callstack.h`][2].

## `class callstack`
The actual wrapper class, consisting of all necessary operators and constructors for
seamlessly integration into C++ code.

### Typedefs

#### `typedef` [`::callstack`][1] `struct_callstack`
A `typedef` to improve the readability of the code.

### Variables

#### [`struct_callstack`][3] `self`
A private variable containing the underlying [`struct callstack`][1].
> [!NOTE]
> The underlying callstack object is managed by this class.

### Constructors

#### `callstack::callstack(const bool emplace = true)`
The default constructor. Creates a new backtrace unless `emplace` is set to `false`.
In either case, the underlying [`struct callstack`][1] is properly initialized.  
If the backtrace could not be created a `runtime_error` or a `system_error` if compiled using C++11 or newer is thrown.

#### `callstack::callstack(void* address)`
Initializes the underlying [`struct callstack`][1] creating a backtrace of the calling function,
ignoring all frames after the given address.  
If the backtrace could not be created a `runtime_error` or a `system_error` if compiled using C++11 or newer is thrown.

#### `callstack::callstack(void** trace, const int length)`
Constructs the underlying [`struct callstack`][1] using the given trace.  
If the length of the trace is smaller than `0` a `runtime_error` or a `system_error` if compiled using C++11 or newer
is thrown.

#### `callstack::callstack(`[`const callstack&`][4]`other)`
Trivial copy constructor.

#### `explicit callstack::callstack(`[`const struct_callstack*`][3] `other)`
Constructs a callstack object using the given [`struct callstack`][1].

#### `callstack::callstack(`[`callstack&&`][4] `other)`
Trivial move constructor. Only available when compiled using a compiler supporting C++11 or newer.

### Destructor

#### `callstack::~callstack()`
Trivial destructor.

### Operators

#### [`callstack&`][4] `operator=(`[`const callstack&`][4] `other)`
Trivial copy assignment operator.

#### [`callstack&`][4] `operator=(`[`callstack&&`][4] `other)`
Trivial move assignment operator. Only available when compiled using a compiler supporting C++11 or newer.

#### `operator` [`struct_callstack*`][3]`()`
Implicit casting operator. Returns a pointer to the underlying [`struct callstack`][1].

#### `operator` [`const struct_callstack*`][3]`() const`
Implicit casting operator. Returns a pointer to the underlying [`struct callstack`][1].

#### [`struct_callstack*`][3] `operator->()`
Dereferencing operator. Returns a pointer to the underlying [`struct callstack`][1].

> [!NOTE]
> Added in version **1.1**.

#### [`const struct_callstack*`][3] `operator->() const`
Dereferencing operator. Returns a pointer to the underlying [`struct callstack`][1].

> [!NOTE]
> Added in version **1.1**.

### Methods

#### `void error()`
Private helper function used to throw either a `system_error` if compiled using C++11
or newer or to throw a `runtime_error` otherwise.

#### [`callstack&`][4] `translate(const bool onlyBinaries = false)`
Translates the callstack object.  
If desired, only the runtime image names are deducted.

Throws an exception if the translation failed.

> [!NOTE]
> Added in version **2.1**.

#### `void relativize(const char* binaryNames[`[`CALLSTACK_BACKTRACE_SIZE`][7]`])`
Relativizes the callstack object. For each frame, the name of the binary file is placed into the given array, and the
address of the callstack frame is relative to its binary file.  
This operation can be undone by using the method [`absolutize()`][6].

> [!NOTE]
> Added in version **2.3**.

#### `std::array<const char*, `[`CALLSTACK_BACKTRACE_SIZE`][7]`> relativize()`
Relativizes the callstack object. For each frame, the name of the binary file is placed into an array, which is
then returned. Afterward, the address of each callstack frame is relative to its binary file.  
This operation can be undone by using the method [`absolutize()`][6].

This method is only available when using a compiler compatible with C++11 or newer.

> [!NOTE]
> Added in version **2.3**.

#### [`callstack_frame*`][5] `absolutize(const char** binaryNames)`
Absolutizes and translates the callstack object. Each frame is absolutized by using the indicated binary file name. The
given array of binary file names must at least contain as much file names as callstack frames of the callstack object.  
The translated callstack frame array is returned.

> [!NOTE]
> Added in version **2.3**.

#### [`const callstack_frame*`][5] `begin()`
Returns a pointer to the first callstack frame in the translated callstack frame array.  
This pointer can be used as begin iterator.

> [!NOTE]
> Added in version **2.1**.

#### [`const callstack_frame*`][5] `end()`
Returns a pointer past the last callstack frame in the translated callstack frame array.  
This pointer can be used as (past the) end iterator.

> [!NOTE]
> Added in version **2.1**.

[1]: https://github.com/mhahnFr/CallstackLibrary/wiki/callstack.h#struct-callstack
[2]: callstack.h
[3]: #typedef-callstack1-struct_callstack
[4]: #class-callstack
[5]: callstack_frame.h
[6]: #callstack_frame5-absolutizeconst-char-binarynames
[7]: https://github.com/mhahnFr/CallstackLibrary/wiki/callstack.h#callstack_backtrace_size