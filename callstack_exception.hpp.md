This header defines an exception capable to print its construction stacktrace using the [CallstackLibrary][1].

## Definitions
### `LCS_NOEXCEPT`
Defines that a function must not throw any exception - `throw()` in C++98 and `noexcept` in C++11 and newer.

> [!NOTE]
> Added in version **1.1**.

### `LCS_CONSTEXPR`
Defines that a function creates a constant expression - not used prior to C++11, where the macro becomes `constexpr`.

> [!NOTE]
> Added in version **1.1**.

### `LCS_OVERRIDE`
Marks methods that override a method from a parent class - not used prior to C++11, where the macro becomes `override`.

> [!NOTE]
> Added in version **1.1**.

### `LCS_NULL`
Defines a pointer to nothing - `NULL` in C++98 and `nullptr` in C++11 and newer.

> [!NOTE]
> Added in version **1.1**.

# `namespace lcs`
The namespace all C++ classes of this library can be found in.

## `class exception: public std::exception`
This class defines an exception capable to create and print the callstack where it initially has been constructed -
usually where it was thrown.

> [!NOTE]
> Added in version **1.1**.

### Constructors
#### `explicit exception(const bool printStacktrace = true)` [`LCS_NOEXCEPT`][3]
Trivial default constructor. The passed boolean value indicates whether to automatically append the stacktrace to the
exception message.

#### `explicit exception(const char* message, const bool printStacktrace = true)` [`LCS_NOEXCEPT`][3]
Constructs an exception with the given message. The passed boolean value indicates whether to automatically append the
stacktrace to the exception message.

The passed message is copied.

#### `explicit exception(const std::string& message, const bool printStacktrace = true)` [`LCS_NOEXCEPT`][3]
Constructs an exception with the given message. The passed boolean value indicates whether to automatically append the
stacktrace to the exception message.

#### `exception(`[`const exception&`][4] `other)`
Trivial copy constructor.

#### `exception(`[`exception&&`][4]`)`
Trivial move constructor.

Only available if a compiler supporting C++11 is used.

### Destructor
#### `virtual ~exception()` [`LCS_NOEXCEPT`][3]
Trivial virtual destructor.

### Methods
#### `virtual const char* what() const` [`LCS_NOEXCEPT`][3] [`LCS_OVERRIDE`][5]
Returns the exception message.

If [`shouldPrintStacktrace`][6] is set to `true` the stacktrace of the construction of this exception object is appended 
to the returned string.

#### `void printStacktrace(std::ostream& out, const bool printMessage = true) const`
Prints the stacktrace where this exception object has been constructed to the given output stream. The passed boolean
value indicates whether to print the exception message as well.

#### `void setPrintStacktrace(const bool printStacktrace)` [`LCS_NOEXCEPT`][3]
Sets whether to automatically append the stacktrace to the exception message.

#### [`LCS_CONSTEXPR`][7] `bool getPrintStacktrace() const` [`LCS_NOEXCEPT`][3]
Returns whether the stacktrace is automatically appended to the exception message.

#### [`LCS_CONSTEXPR`][7] [`callstack&`][2] `getCallstack() const` [`LCS_NOEXCEPT`][3]
Returns the callstack object of where this exception object has been constructed.

#### [`LCS_CONSTEXPR`][7] `const std::string& getMessage() const` [`LCS_NOEXCEPT`][3]
Returns the message of this exception.

### Variables
#### `const std::string message`
The message that can be optionally be thrown.

#### `bool shouldPrintStacktrace`
Indicates whether to automatically translate and add the callstack to the exception message.

#### `mutable` [`callstack`][2] `cs`
The callstack where this exception object was constructed.

#### `mutable std::string messageBuffer`
The message buffer.

[1]: https://github.com/mhahnFr/CallstackLibrary
[2]: https://github.com/mhahnFr/CallstackLibrary/wiki/callstack.hpp#class-callstack
[3]: #lcs_noexcept
[4]: #class-exception-public-stdexception
[5]: #lcs_override
[6]: #bool-shouldprintstacktrace
[7]: #lcs_constexpr