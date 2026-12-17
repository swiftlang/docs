# Enabling C++ interoperability in your project

Expose a C++ library to Swift through a module.

## Overview
 
A module map tells the compiler which headers belong together so Swift can import C and C++ APIs through a module. Swift imports C headers automatically, but C++ interoperability is off by default. Turning it on tells the Swift compiler to read your C++ declarations and make them callable from Swift. 

The imported interface reflects the library directly, which can look different from idiomatic Swift. With annotations and API notes, you can refine the interface to look and act like native Swift without changing the library.

This article demonstrates how to enable C++ interoperability, expose a C++ class to Swift through a module, and use the `SWIFT_NAME` macro to give the class a Swift-friendly name. The Swift code to use a new class is identical whether you're working in Swift Package Manager, the command line, or Xcode. The workflow to expose your C++ to Swift is the same on macOS, Linux, and Windows.

### Enable C++ interoperability

If you're using Swift Package Manager, add `.interoperabilityMode(.Cxx)` to the `swiftSettings` of the Swift target that imports your C++ code rather than the C++ library target itself. You write the full `Package.swift` when you expose the module.

If you're using the command line, pass `-cxx-interoperability-mode=default` to `swiftc` when you compile the project.

If you're using Xcode, select your target and open the Build Settings tab. Search for the C++ and Objective-C Interoperability build setting, and set it to C++/Objective-C++.


### Create your C++ class

This example creates a C++ class called `Error`. Because Swift already has its own `Error`, rename it to `CxxErrorExample` as it crosses into Swift, and expose it through a module named `ErrorLib`. 

If you're using Swift Package Manager, put `Error.hpp` in your C++ target's public-headers directory, `Sources/ErrorLib/include/`, and `Error.cpp` in `Sources/ErrorLib/`. If you're building from the command line, create `Error.hpp` and `Error.cpp` in your project directory. In Xcode, create a new C++ file in your app target, along with its header. Xcode's file template can create both at once if you turn on that option, or you can add the header afterward if you skip it. If Xcode offers to create a bridging header, decline it.

> Note: The example in this article uses a module map instead of a bridging header. If a bridging header already exists, or you create one by accident, retain it. Deleting the file makes the build fail because Xcode looks for the bridging header after you remove it.

Define your class in `Error.hpp`, and add `#include <swift/bridging>` at the top. The `<swift/bridging>` header ships with the Swift toolchain and the compiler typically finds it automatically, but you might need to pass header search path flags (`-I`) to your C++ and Swift compiler invocations so both compilers can find it. The header supplies the bridging macros, including `SWIFT_NAME`, which controls how the class crosses over into Swift.

Place `SWIFT_NAME` at the end of the declaration you want to rename: for a class, after the closing brace and before the semicolon; for a function, at the end of the declaration. Here you rename the class to `CxxErrorExample` so it doesn't collide with Swift's own `Error`. The macro only changes the name Swift sees. The C++ name stays `Error` for your C++ code.

The completed `Error.hpp` looks like this:

```cpp
#ifndef Error_hpp
#define Error_hpp

#include <string>
#include <swift/bridging>

class Error {
public:
    std::string print() const;
} SWIFT_NAME(CxxErrorExample);

#endif /* Error_hpp */
```

The matching implementation in `Error.cpp` defines the method:

```cpp
#include "Error.hpp"

std::string Error::print() const {
    return "Error message!";
}
```

Notice that you declared `print()` as `const`. That matters on the Swift side, as the next section shows when you use the class.

### Expose the class through a module

This article exposes your C++ to Swift with a module map. It's the standard mechanism on macOS, Linux, and Windows, and it also works in Xcode.

Swift imports C++ as a _module_, the unit Swift brings in with `import`, and a module map is how you present a set of C++ headers to Swift as one importable unit.

The module name can't replicate an existing Swift import, type, or the name of your class. In this example, the class name is `Error`, so rename the module `ErrorLib` to keep it distinct from Swift's `Error`.

@TabNavigator {
    @Tab("Swift Package Manager") {
        You don't write `module.modulemap` by hand. Swift Package Manager generates the module from your C++ target's public headers in `Sources/ErrorLib/include/`. Lay the package out like this:

        ```
        ErrorLib/
        ├── Package.swift
        └── Sources/
            ├── ErrorLib/
            │   ├── include/Error.hpp
            │   └── Error.cpp
            └── ErrorExample/
                └── main.swift
        ```

        Declare a C++ library target for the header and source, as well as a Swift executable target that depends on it and turns on interoperability:

        ```swift
        // swift-tools-version: 6.0

        import PackageDescription

        let package = Package(
            name: "ErrorLib",
            products: [
                .library(
                    name: "ErrorLib",
                    targets: ["ErrorLib"]
                ),
            ],
            targets: [
                .target(
                    name: "ErrorLib",
                    path: "Sources/ErrorLib",
                    publicHeadersPath: "include",
                    cxxSettings: [
                        .headerSearchPath("include")
                    ]
                ),
                .executableTarget(
                    name: "ErrorExample",
                    dependencies: ["ErrorLib"],
                    swiftSettings: [
                        .interoperabilityMode(.Cxx)
                    ]
                ),
            ],
            cxxLanguageStandard: .cxx17
        )
        ```

        Because `ErrorExample` depends on `ErrorLib` and turns on interoperability, Swift finds the `ErrorLib` module through the package graph and imports your C++ class. There's no `-I` flag or Import Paths setting to add.
    }
    @Tab("Command line") {
        Create a new file named `module.modulemap` in the same directory as your header file. Next to `header`, give the name of your header file; since this is C++, it ends in `.hpp`. Point Swift at its directory with `-I` when you compile.

        ```
        module ErrorLib {
            header "Error.hpp"
            export *
        }
        ```
    }
    @Tab("Xcode") {
        Add a new empty file named `module.modulemap` in the same directory as your header file with File > New > File from Template… and add it to your target. Next to `header`, give the name of your header file; since this is C++, it ends in `.hpp`.

        ```
        module ErrorLib {
            header "Error.hpp"
            export *
        }
        ```

        In the target's build settings, add the directory that contains `module.modulemap`, such as `$(SRCROOT)/YourFolderName`, to Import Paths (the `SWIFT_INCLUDE_PATHS` build setting). This step is the Xcode equivalent of the command-line `-I` flag. Without it, Swift can't locate the module map that defines `ErrorLib`, and the build fails.
    }
}

### Use the C++ module from Swift

To use the C++ module, import it by name in a Swift file. Create an instance and call its method in `main.swift`:

```swift
import ErrorLib

let error = CxxErrorExample()
let message = String(error.print())

print(message)
```

Here you can use a `let` instead of a `var` because the `const` you wrote on `print()` makes Swift import it as a nonmutating method, and `error.print()` returns a C++ `std::string` that Swift's `String` initializer converts directly. For more information on C++ standard-library bridging, see [C++ Interoperability](https://docs.swift.org/latest/documentation/swift/cxx-interoperability).

Calling the method also looks like any other Swift type: `error.print()` is just a method call, exactly like calling a method on a native Swift value.

### Compile your code

If you're using Swift Package Manager, run the executable with `swift run ErrorExample` from the package's root directory, the one containing `Package.swift`. Here, `ErrorExample` is the name of the executable target rather than the package, which is `ErrorLib`. Swift resolves the `import` through the package graph, and `CxxErrorExample` is available throughout the target. This prints `Error message!`.

If you're using the command line, compile the Swift and C++ together and run the result. The `-I .` points Swift at the directory holding `module.modulemap`, and a single invocation compiles both languages.

```
swiftc -cxx-interoperability-mode=default -I . main.swift Error.cpp -o main

./main
```

This code prints `Error message!`.

If you're using Xcode, build and run. The `import` resolves through your module map, and `CxxErrorExample` is available throughout the target. The app prints `Error message!`.

### Manage the instance's lifetime

Swift imports a C++ class or struct as a value type by default, so `error` behaves like a Swift struct: there's no ARC (Automatic Reference Counting) and no manual `delete`, and Swift calls the C++ destructor when `error` goes out of scope.


