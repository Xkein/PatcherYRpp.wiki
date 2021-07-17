[Pointer](https://github.com/Xkein/PatcherYRpp/blob/main/Helpers/Helpers.cs) is a class represent the address of class or struct.

## The reason we need such class are:
1. We can not use T* to describe a member in class or struct unless use IntPtr Vaguely.
2. We must write `unsafe` before using pointer.
3. In many case we need to get an reference by address or pointer.

## Functions
`public Pointer<TTo> Convert<TTo>()`

Convert to other type pointer.

`public static Pointer<T> AsPointer(ref T obj)`

Get pointer by reference.

## Properties
`public ref T Ref`

Get reference from pointer.

`public T Data`

Get data from pointer like `*ptr or ptr[0]`. To avoid unnecessary confusion, it is recommended to use Ref.

`public ref T this[int index]`

Get data from pointer like `*(ptr + index) or ptr[index]`.
        
