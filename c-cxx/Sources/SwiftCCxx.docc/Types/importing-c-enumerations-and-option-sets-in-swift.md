# Importing C enumerations and option sets in Swift

Annotate a C enumeration to import it as an exhaustive enumeration or `OptionSet`.

## Overview

C expresses a fixed set of choices two ways: an enumeration of mutually exclusive cases, and a set of bit flags that combine. Without annotation, both import as an integer type with a global constant for each case. That also means Swift can't check a `switch` for completeness, and there's no `.shorthand` or `[.read, .write]` syntax.

This article shows how to annotate a C enumeration to be imported as either a Swift `enum` or `OptionSet`.

### Import a C enumeration as a Swift enumeration

A library sometimes expresses a fixed set of choices as a scalar typedef with `#define` constants:

```c
typedef uint32_t PinionBackend;
#define PINION_BACKEND_CPU     0x00000001
#define PINION_BACKEND_GPU     0x00000002
#define PINION_BACKEND_REMOTE  0x00000003
```

Nothing ties the constants to the typedef and Swift imports each `#define` as its own `Int32` global, disconnected from `PinionBackend` and from each other:

```swift
let backend = PINION_BACKEND_GPU   // type Int32, not PinionBackend
```

Rewrite the constants as cases of an `enum`:

```c
typedef enum PinionBackend {
    PinionBackendCPU    = 1,
    PinionBackendGPU    = 2,
    PinionBackendRemote = 3,
} PinionBackend;
```

Each case is now at least typed as `PinionBackend`, instead of an unrelated `Int32`, but there's still no dot-syntax and no exhaustiveness checking:

```swift
let backend = PinionBackendGPU   // type PinionBackend, but no .shorthand yet
```

Define it as a closed enumeration by adding `__attribute__((enum_extensibility(closed)))` right after `enum`:

```c
typedef enum __attribute__((enum_extensibility(closed))) PinionBackend {
    PinionBackendCPU    = 1,
    PinionBackendGPU    = 2,
    PinionBackendRemote = 3,
} PinionBackend;
```

Swift now imports it as an enumeration, with each case a short, type-checked member:

```swift
let backend: PinionBackend = .GPU
```

Now, you can use `switch` statements and the compiler verifies it is exhaustive:

```swift
let backend: PinionBackend = .GPU
switch backend {
case .CPU: print("cpu")
case .GPU: print("gpu")
case .remote: print("remote")
}
```

For more information, see [enum_extensibility](https://clang.llvm.org/docs/AttributeReference.html#enum-extensibility).

### Import C bit flags as an OptionSet

C bit flags are usually a scalar typedef with `static const` values combined by hand:

```c
typedef uint32_t PinionJobFlags;
static const PinionJobFlags PinionJobFlags_Read   = 0x00000001;
static const PinionJobFlags PinionJobFlags_Write  = 0x00000002;
static const PinionJobFlags PinionJobFlags_Shared = 0x00000004;
```

To import as a Swift `OptionSet`, rewrite the values as cases of an `enum` and add the `flag_enum` and `enum_extensibility` attributes:

```c
typedef enum __attribute__((flag_enum, enum_extensibility(open))) PinionJobFlags {
    PinionJobFlagsRead   = 1,
    PinionJobFlagsWrite  = 2,
    PinionJobFlagsShared = 4,
} PinionJobFlags;
```

Swift imports it as an `OptionSet`, with array-literal syntax:

```swift
let jobFlags: PinionJobFlags = [.read, .shared]
```

`contains`, `union`, `insert`, and the rest of `OptionSet`'s API all work:

```swift
let jobFlags: PinionJobFlags = [.read, .shared]
precondition(jobFlags.contains(.read))
precondition(!jobFlags.contains(.write))
```
