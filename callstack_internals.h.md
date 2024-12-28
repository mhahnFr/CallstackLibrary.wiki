This header enables users to control the caching behaviour of the [CallstackLibrary][1].

### `extern bool callstack_rawNames`
Indicates to the symbolizer whether to make function names as human-readable as possible.

Defaults to `false`.

> [!NOTE]
> Added in version **2.1**.

### `extern bool callstack_autoClearCaches`
Indicates whether caches created by this library should be cleared automatically.  
If set to `false` caches need to be cleared using [`callstack_clearCaches(void)`][2].

Defaults to `true`.

> [!NOTE]
> Added in version **1.1**.

### `void callstack_clearCaches(void)`
Clears the caches created by this library.

> [!NOTE]
> Only needs to be called when [`callstack_autoClearCaches`][3] is set to `false`.

> [!NOTE]
> Added in version **1.1**.

[1]: https://github.com/mhahnFr/CallstackLibrary
[2]: #void-callstack_clearcachesvoid
[3]: #extern-bool-callstack_autoclearcaches