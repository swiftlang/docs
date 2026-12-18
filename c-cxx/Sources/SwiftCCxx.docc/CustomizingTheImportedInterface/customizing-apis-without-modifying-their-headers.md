# Customizing APIs without modifying their headers

Apply header-level annotations to a C or C++ library through a separate notes file.

## Overview

Using annotations to customize imported interfaces requires editing header files, but that isn't always an option. Modifying header files isn't viable when the header belongs to a third party, to a system library, or to a team that hasn't adopted these annotations yet.

API notes are YAML files that carry the same information as a header annotation, without touching the header itself. Use the name of the module and a `.apinotes` extension and place it next to the module map:

```nocopy
Sources/Pinion/include/
├── pinion.h
├── module.modulemap
└── Pinion.apinotes
```

An API notes file contains a top-level element `Name` that is the name of the module and an array of top-level declarations to annotate, such as `Functions`, `Enumerators`, or `Tags`. Each declaration is identified by a `Name` key and contains one or more annotations to apply.

This API notes file renames one function, the same way `SWIFT_NAME` would:

```yaml
---
Name: Pinion
Functions:
- Name: pinion_engine_create
  SwiftName: makeEngine(config:)
```

Without the API notes file, the call looks like this:

```swift
let engine = pinion_engine_create(&config)
```

With the API notes file, the same call becomes:

```swift
let engine = makeEngine(config: &config)
```

Customizing the imported interface without modifying headers is the right choice for some projects. The trade-off is that API notes files live apart from the header they describe and can drift out of sync if the library changes without a matching update to the notes.

> Note: You can use `swift-synthesize-interface` with API notes files the same way you do when using header annotations.

### Write API notes for types

Add annotations to structs, C++ classes, enums, and unions under `Tags` and typedefs under `Typedefs`.

Some annotations require specifying multiple values. `SwiftImportAs` can have the value `owned` or `reference`. To import a type as a Swift class, set the value of `SwiftImportAs` to `reference` and specify its retain and release lifecycle operations using `SwiftRetainOp` and `SwiftReleaseOp`.

```yaml
---
Name: Pinion
Tags:
- Name: PinionEngine
  SwiftImportAs: reference
  SwiftRetainOp: pinion_engine_retain
  SwiftReleaseOp: pinion_engine_release
- Name: PinionBuffer
  SwiftImportAs: reference
  SwiftRetainOp: pinion_buffer_retain
  SwiftReleaseOp: pinion_buffer_release
```

Use `EnumExtensibility` to add attributes to an enum.

```yaml
Tags:
- Name: PinionPriority
  EnumExtensibility: closed
```

Use `SwiftWrapper: struct` to import a typedef as a Swift `struct`.

```yaml
Typedefs:
- Name: PinionTimeout
  SwiftWrapper: struct
```

### Write API notes for functions

You can annotate a function and its parameters. The following example renames the function, declares that the caller receives an owned reference, and specifies that the `descriptor` parameter must be nonnull.

```yaml
Functions:
- Name: pinion_engine_create_buffer
  SwiftName: PinionEngine.makeBuffer(self:descriptor:)
  SwiftReturnOwnership: retained
  Parameters:
  - Position: 1
    Nullability: Nonnull
```

> Note: These same keys apply to C++ declarations too.

For more information, see [API Notes](https://clang.llvm.org/docs/APINotes.html).
