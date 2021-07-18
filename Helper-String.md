[String.cs](https://github.com/Xkein/PatcherYRpp/blob/main/Helpers/String.cs) has many unmanaged string wrapper.

## AnsiString
`public AnsiString(string str)`

Allocate block and copy str to block.

`public AnsiString(IntPtr buffer, bool allocate = false)`

If allocate set true, Allocate block and copy buffer to block.

If allocate set false, use the buffer directly.

## UniString 
The same as AnsiString.

## AnsiStringPointer/UniStringPointer
The struct represent a unmanaged string pointer.