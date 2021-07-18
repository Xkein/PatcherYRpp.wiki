[Bool](https://github.com/Xkein/PatcherYRpp/blob/main/Helpers/Bool.cs) is a struct represent a bool type by byte.

As [README.md](https://github.com/Xkein/PatcherYRpp#how-to-add-class-content-i-want) say:

`In general, you can not write any Non-Blittable Types in struct, or you will get many strange problem.`

`bool` is a [Non-Blittable Type](http://msdn.microsoft.com/en-us/library/75dwhxf7.aspx). Therefore, we can not put it in unmanaged struct.

Use `Bool` instead of `bool` in your unmanaged struct!