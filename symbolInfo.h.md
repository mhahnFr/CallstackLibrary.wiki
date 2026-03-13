This header defines the functionality to query the debug information of other symbols present in loaded binary files.

### `SymbolInfo`
The data structure used to carry the deducted information of a symbol.

Currently, the [`struct callstack_frame`][1] is used, therefore, in order to access the data, its header must be included.

> [!NOTE]
> Added in version **2.3**.

### `bool symbols_getInfo(const void* address,` [`SymbolInfo`][2]`* info)`
Attempts to deduct the debug information for the symbol that includes the given address. Fills the given [`SymbolInfo`][2] data structure with the deducted information, it must not be `NULL`.  
Returns whether some debug information could be deducted.

> [!NOTE]
> Added in version **2.3**.

### `void symbols_destroyInfo(const` [`SymbolInfo`][2]`* info)`
Destroys the given [`SymbolInfo`][2] data structure. It must not be `NULL`.

> [!NOTE]
> Added in version **2.3**.

[1]: https://github.com/mhahnFr/CallstackLibrary/wiki/callstack_frame.h#struct-callstack_frame
[2]: #symbolinfo