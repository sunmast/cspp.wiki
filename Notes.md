## Semantics Conversion
### Classes and Structs

For declarations, classes are compiled to classes, and structs are compiled to structs.

For instances, classes are wrapped with a shared pointer (sys::sptr, shorted to _). E.g. string s = "123" will be compiled to _< string > s = "123" because string is a reference type (class).

Reference type instances are all on heap. Value type instances are all on stack. It's same as C#.

### Interfaces

Interfaces are compiled to abstract classes with pure virtual methods. It's following the common practice in C++.

## Memory Management
### GC Algorithm

It's almost same as what Apple's Obj-C or Swift does, it uses reference counters to manage memory. It's different from what C# does, which uses a "mark-sweep" like algorithm. Both algorithms have their advantages and disadvantages. In general, a "mark-sweep" GC usually occupies much more memory, sometimes freezes the program when it's collecting garbage, but provides better overall throughput (suitable for servers). While a reference counter based GC usually takes much lesser memory, and the program is running more smoothly and predictable (suitable for clients, especially for portable devices like phones).

### GC Overhead

In terms of space, the overhead is 8 bytes for each object on heap (4 bytes for strong reference counter, 4 bytes for weak reference counter). There is no space overhead on stack.
In terms of time, the overhead is reference counter operations when objects are created, copied, and deleted.

This implementation has lesser overhead than std::shared_ptr which needs two heap allocations for each object and twice space on stack.

### Reference Cycles

We use sys:wptr template class to break reference cycles. In C#, you only need to apply [WeakRef] attribute to the class field to mark it as a weak reference. E.g. class Node { [WeakRef] ParentNode Parent; }

This problem only exists on reference types (classes) through.

### Reference Cycles Detection

1. This problem should be best avoided by system design
2. We will implement some kinds of detection at compile time to detect most obvious reference cycles
3. At runtime, most C++ memory leak detection tools can be used to detect this problem
4. Use C# IDisposable design pattern to release resources (e.g. file handles) instead of destructors (which is recommend by C++ but not here). Thus even when memory leak occurs, the resources are still released properly. Yes we support C# using blocks

## Further Optimization (not implemented yet)

Escape Analysis (to put more objects on stack)