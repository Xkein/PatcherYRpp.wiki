[Pointer Handle](https://github.com/Xkein/PatcherYRpp/blob/main/Helpers/PointerHandle.cs) is a class represent the Pointer<T> safely.

In some case, we should send the address of pointer to some unmanaged code, which the actual address of pointer may be moved by GC(Garbage Collect).

You should use PointerHandle<T> to avoid this.

See the usage in [SwizzleablePointer](https://github.com/Xkein/PatcherExtension/blob/main/Utilities/SwizzleablePointer.cs) and [ExtensionReference](https://github.com/Xkein/PatcherExtension/blob/main/Utilities/ExtensionReference.cs).