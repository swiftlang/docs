# Previewing the Swift interface for a header

Run `swift-synthesize-interface` to see the Swift interface the compiler generates for your header.

## Overview

Once you enable C or C++ interoperability and expose your library through a module, you can customize how your library is imported using annotations. To know exactly what Swift sees, use the Swift tool `swift-synthesize-interface`. This tool prints the Swift interface the compiler generates for a module, without writing or running any code of your own.

### Run swift-synthesize-interface on your module

`swift-synthesize-interface` loads your header through Clang's module system, so its directory needs a small `module.modulemap` file alongside the header — only for this standalone preview, not as a permanent addition to your package:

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

Pass `-sdk` on macOS, as shown here — without it, the tool can silently produce incorrect output, with no error telling you anything is wrong. On other platforms, `-sdk` isn't needed at all; just make sure `swift-synthesize-interface` is on your `PATH`.

### See how an unannotated declaration imports

This function, declared in C with no annotations:

```c
PinionBuffer pinion_engine_create_buffer(PinionEngine engine, uint64_t size);
```

appears in `swift-synthesize-interface`'s output as:

```swift
public func pinion_engine_create_buffer(_ engine: PinionEngine, _ size: UInt64) -> PinionBuffer
```

Without any annotations, the C function imports as a free function with two positional parameters.

### Re-check the interface after each change

It can be helpful to call this command before and after adding or changing an annotation, and seeing if the Swift interface is what you want. A header can compile cleanly with an annotation that has no effect, or a `SWIFT_NAME` with its arguments silently reordered — the only way to catch either is to look at what Swift actually generated.
