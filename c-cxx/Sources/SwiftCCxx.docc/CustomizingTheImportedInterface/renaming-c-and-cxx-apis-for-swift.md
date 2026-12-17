# Renaming C and C++ APIs for Swift

Choose the Swift name and declaration form for a C or C++ API.

## Overview

Swift can use an imported C or C++ library without any extra steps, but the result often doesn't read like idiomatic Swift: a function keeps its C prefix, its parameters have no labels, and an operation on a type is a free function instead of a method.

The `SWIFT_NAME` macro lets you choose the Swift name for a C or C++ declaration. Write it as an attribute on the declaration, with the Swift name in parentheses — before the declaration in C, after it in C++:

```c
SWIFT_NAME(decryptData(_:))
void decrypt(const uint8_t *data);
```

```cpp
void sendCopy(const std::string &) SWIFT_NAME(send(_:));
```

The macro comes from `<swift/bridging>`; see <doc:enabling-c++-interoperability-in-your-project> for how to include it.

Beyond a plain rename, `SWIFT_NAME` can add argument labels or change the form of a declaration. Label a parameter `self:` and a free function becomes a method. Give it an `init` name, and it becomes an initializer. Pair a `getter:` name with a `setter:` name, and the two functions become one property.

This article shows how to use `SWIFT_NAME` to add argument labels and to turn a function into a method, an initializer, or a property. C++ classes get the same property treatment through a second macro, `SWIFT_COMPUTED_PROPERTY`, covered at the end.

### Add argument labels to C functions

An imported C function has no argument labels by default, so a call site depends on the reader remembering the order of its parameters:

```c
void encryptData(const uint8_t *data, const uint8_t *key, const uint8_t *iv);
```

```swift
let data: [UInt8] = [0x01, 0x02]
let key: [UInt8] = [0x03, 0x04]
let iv: [UInt8] = [0x05, 0x06]
encryptData(data, key, iv)
```

Add a label for each parameter in the custom name:

```c
SWIFT_NAME(encryptData(_:using:iv:))
void encryptData(const uint8_t *data, const uint8_t *key, const uint8_t *iv);
```

The call site now says what each argument is:

```swift
encryptData(data, using: key, iv: iv)
```

Adding argument labels is often the smallest change you can make to a header for the biggest gain in readability at the call site.

### Import C functions as Swift methods

A C library models an object as a handle type plus a family of functions that take the handle as their first argument:

```c
typedef struct PinionEngine {
    uint32_t worker_count;
} PinionEngine;

typedef struct PinionBuffer {
    uint64_t size;
} PinionBuffer;

PinionBuffer pinion_engine_create_buffer(PinionEngine engine, uint64_t size);
```

When you call it this way, the function reads like any other free function, with nothing at the call site showing that it belongs to `PinionEngine` in particular:

```swift
var engine = PinionEngine(worker_count: 0)
let buffer = pinion_engine_create_buffer(engine, 1024)
```

Label one of a function's parameters `self:` to move the function onto that parameter's type as an instance method:

```c
SWIFT_NAME(PinionEngine.makeBuffer(self:size:))
PinionBuffer pinion_engine_create_buffer(
    PinionEngine engine,
    uint64_t size
);
```

The receiver's type must already be a type Swift imports as a class or a structure — here, `PinionEngine`. The receiver parameter disappears from the Swift signature, and calling the method looks like any other Swift method call:

```swift
var engine = PinionEngine(worker_count: 0)
let buffer = engine.makeBuffer(size: 1024)
```

> Important: `self:` has to occupy the same position in the custom name as the receiver's parameter in the C declaration. The compiler gives no warning if you get this wrong — if the generated API doesn't look right, <doc:previewing-the-swift-interface-for-a-header> can show you what Swift actually produced.

### Import C functions as Swift initializers

A C factory function such as `pinion_buffer_descriptor_make` returns a new value, but calling it looks like any other function call:

```c
typedef enum {
    PinionBufferFlagsNone   = 0,
    PinionBufferFlagsShared = 1 << 0,
} PinionBufferFlags;

typedef struct PinionBufferDescriptor {
    uint64_t size;
    PinionBufferFlags flags;
} PinionBufferDescriptor;

PinionBufferDescriptor pinion_buffer_descriptor_make(uint64_t size, PinionBufferFlags flags);
```

```swift
let desc = pinion_buffer_descriptor_make(1024, PinionBufferFlagsShared)
```

In Swift, a function that creates an instance of a type reads better as an initializer. Give it an `init` name to make it one:

```c
SWIFT_NAME(PinionBufferDescriptor.init(size:flags:))
PinionBufferDescriptor pinion_buffer_descriptor_make(uint64_t size, PinionBufferFlags flags);
```

The call now reads like any other initializer call:

```swift
let desc = PinionBufferDescriptor(size: 1024, flags: PinionBufferFlagsShared)
```

### Import C functions as Swift properties

Swift imports C functions that act like properties as regular functions, so they lack the advantages that properties provide:

```c
typedef struct PinionQueue {
    uint32_t base_priority;
    uint32_t jobs_pending;
} PinionQueue;

uint32_t pinion_queue_get_priority(PinionQueue queue);
void pinion_queue_set_priority(PinionQueue *queue, uint32_t priority);
uint32_t pinion_queue_get_pending_count(PinionQueue queue);
```

```swift
var queue = PinionQueue(base_priority: 0, jobs_pending: 0)
let priority = pinion_queue_get_priority(queue)
pinion_queue_set_priority(&queue, priority + 1)
let pending = pinion_queue_get_pending_count(queue)
```

Use the `getter:` and `setter:` forms of `SWIFT_NAME` to turn a pair, or a lone getter, into a property:

```c
SWIFT_NAME(getter:PinionQueue.priority(self:))
uint32_t pinion_queue_get_priority(PinionQueue queue);

SWIFT_NAME(setter:PinionQueue.priority(self:newValue:))
void pinion_queue_set_priority(PinionQueue *queue, uint32_t priority);

SWIFT_NAME(getter:PinionQueue.pendingCount(self:))
uint32_t pinion_queue_get_pending_count(PinionQueue queue);
```

A getter with no matching setter becomes a read-only property. A getter and setter pair becomes a read-write property:

```swift
var queue = PinionQueue(base_priority: 0, jobs_pending: 0)
queue.priority += 1
let pending = queue.pendingCount
```

### Map C++ getters and setters to Swift properties

C++ classes follow the same getter and setter convention, but as member functions instead of free functions:

```cpp
class Gauge {
public:
    uint32_t getLevel() const { return level_; }
    void setLevel(uint32_t v) { level_ = v; }
    uint32_t getReading() const { return level_; }
private:
    uint32_t level_ = 0;
};
```

```swift
var gauge = Gauge()
gauge.setLevel(3)
print(gauge.getReading())
```

Mark a getter and setter pair with `SWIFT_COMPUTED_PROPERTY` to map them to one Swift computed property. The data member behind the property needs a different name from the property, or Swift reports it as inaccessible:

```cpp
class Gauge {
public:
    uint32_t getLevel() const SWIFT_COMPUTED_PROPERTY { return level_; }
    void setLevel(uint32_t v) SWIFT_COMPUTED_PROPERTY { level_ = v; }
    uint32_t getReading() const SWIFT_COMPUTED_PROPERTY { return level_; }
private:
    uint32_t level_ = 0;
};
```

As with a C accessor pair, a getter alone becomes read-only, and a getter and setter pair becomes read-write:

```swift
var gauge = Gauge()
gauge.level = 3        // read-write
print(gauge.reading)   // read-only
```
