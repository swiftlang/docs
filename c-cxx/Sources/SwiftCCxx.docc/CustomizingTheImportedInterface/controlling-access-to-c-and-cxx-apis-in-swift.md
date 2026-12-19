# Controlling access to C and C++ APIs in Swift

Shape which C and C++ declarations Swift can see and call.

## Overview

Some declarations benefit from annotations that change their visibility. A C function might work but could benefit from a more ergonomic wrapper, a `private` or `protected` C++ member can become visible, and a declaration can become unavailable to Swift.

Use `swift_private` to keep a function reachable under a different name, so a more idiomatic Swift overlay can call it directly. The `availability(swift, unavailable)` attribute removes a function from Swift entirely, with a message pointing at its replacement. The `SWIFT_PRIVATE_FILEID` attribute opens a C++ type's `private` or `protected` members to a single named Swift file.

### Refine or hide a C function

Some functions have the wrong shape for idiomatic use, such as a function-pointer callback instead of a closure, but should still be visible to Swift. The `swift_private` attribute keeps a function reachable but renames it with a leading "`__`". After marking a function `swift_private`, write a Swift overlay function with the original name that calls the renamed function:

```c
__attribute__((swift_private))
void pinion_engine_set_error_callback(
    PinionEngine *engine, PinionErrorCallback callback, void *userdata);
```

```swift
extension PinionEngine {
    mutating func setErrorHandler(_ handler: @escaping (Int32, String) -> Void) {
        // bridge the closure, then call the renamed original
        __pinion_engine_set_error_callback(&self, nil, nil)
    }
}
```

For more information, see [swift_private](https://clang.llvm.org/docs/AttributeReference.html#swift-private).

The `availability(swift, unavailable)` attribute removes a function from Swift entirely, with a message that points the reader at a replacement:

```c
__attribute__((availability(swift, unavailable,
    message="Use setProgressHandler(_:) instead")))
void pinion_engine_set_progress_callback(
    PinionEngine *engine, PinionProgressCallback callback, void *userdata);
```

```swift
pinion_engine_set_progress_callback(&engine, nil, nil)
// ❌ 'pinion_engine_set_progress_callback' is unavailable in Swift: Use setProgressHandler(_:) instead
```

For more information, see [availability](https://clang.llvm.org/docs/AttributeReference.html#availability).

### Open private C++ members to a Swift file

Swift can't see a C++ type's `private` or `protected` members at all. This mirrors how a Swift class's `private` or `fileprivate` members stay accessible to extensions in the same file. The `SWIFT_PRIVATE_FILEID` attribute grants extensions in one named Swift file access to a C++ class's non-public members. The macro comes from `<swift/bridging>`; see <doc:enabling-c++-interoperability-in-your-project> for how to include it.

```cpp
class DataBuffer {
public:
    int size() const;
    DataBuffer() : count_(0) {}
private:
    int count_;
    void resize(int n);
} SWIFT_PRIVATE_FILEID("PinionApp/BufferExt.swift");
```

```swift
// PinionApp/BufferExt.swift
extension DataBuffer {
    mutating func grow() { resize(count_ * 2) }
}
```

The identifier has the form `"ModuleName/filename.swift"`. The directory the file actually lives in doesn't matter, only its module and filename. A type takes only one `SWIFT_PRIVATE_FILEID` annotation, and its non-public members stay unreachable everywhere else. A derived type can reach its base type's protected members the same way, if it carries the annotation too.
