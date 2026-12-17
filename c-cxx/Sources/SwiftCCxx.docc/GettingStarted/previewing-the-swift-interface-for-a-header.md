# Previewing the Swift interface for a header

Run `swift-synthesize-interface` to see the Swift interface the compiler generates for your header.

## Overview

After you enable C or C++ interoperability and expose your library through a module, you can customize how Swift imports your library using annotations. To know exactly what Swift sees, use the Swift tool `swift-synthesize-interface`. This tool prints the Swift interface the compiler generates for a module without requiring you to write or run any code.

### Run swift-synthesize-interface on your module

The `swift-synthesize-interface` tool loads your header through Clang's module system, so the header's directory needs a small `module.modulemap` file alongside the header — only for this standalone preview, not as a permanent addition to your package:

```nocopy
module Pinion {
    header "pinion.h"
    export *
}
```

Pass the module's name and the directory holding its public headers:

```bash
swift-synthesize-interface \
    -module-name Pinion \
    -I Sources/Pinion/include \
    -sdk "$(xcrun --show-sdk-path)"
```

Pass `-sdk` on macOS, as shown here — without it, the tool can produce incorrect output without reporting an error. On other platforms, you don't need `-sdk`; make sure `swift-synthesize-interface` is on your `PATH`.

### See how an unannotated declaration imports

Consider this unannotated C function:

```c
PinionBuffer pinion_engine_create_buffer(PinionEngine engine, uint64_t size);
```

In `swift-synthesize-interface` output, it appears as:

```swift
public func pinion_engine_create_buffer(_ engine: PinionEngine, _ size: UInt64) -> PinionBuffer
```

Without any annotations, the C function imports as a free function with two positional parameters.

### Recheck the interface after each change

Run this command before and after adding or changing an annotation to check whether the Swift interface matches what you expect. A header can compile cleanly with an annotation that has no effect, or a `SWIFT_NAME` with its arguments silently reordered — the only way to catch either is to look at what Swift actually generated.
