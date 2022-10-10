In this header, the types and the states of the callstacks are defined.

### `enum callstack_type`
The enumeration containing all possible states of the callstack objects.

### `DYNAMIC_LINKER`
Indicates that the callstack has beengenerated using the dynamic linker informations.

### `DEBUG_SYMBOLS`
Indicates that the callstack has been generated using the debug symbols.

### `FAILED`
Indicates that an error happened during the translation of the backtrace.

### `NONE`
Indicates that the callstack is not translated in a human readable form.
