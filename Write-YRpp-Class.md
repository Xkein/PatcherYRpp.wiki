
## First, you need a classes layout of YRPP.

### What is it?
It is something just like this:
```
class AbstractClass	size(36):
	+---
	| +--- (base class IPersistStream)
	| | +--- (base class IPersist)
	| | | +--- (base class IUnknown)
 0	| | | | {vfptr}
	| | | +---
	| | +---
	| +---
	| +--- (base class IRTTITypeInfo)
	| | +--- (base class IUnknown)
 4	| | | {vfptr}
	| | +---
	| +---
	| +--- (base class INoticeSink)
 8	| | {vfptr}
	| +---
	| +--- (base class INoticeSource)
12	| | {vfptr}
	| +---
16	| UniqueID
20	| AbstractFlags AbstractFlags
24	| unknown_18
28	| RefCount
32	| Dirty
33	| padding_21
	+---

AbstractClass::$vftable@IPersistStream@:
	| &AbstractClass_meta
	|  0
 0	| &AbstractClass::QueryInterface 
 1	| &AbstractClass::AddRef 
 2	| &AbstractClass::Release 
 3	| &AbstractClass::GetClassID 
 4	| &AbstractClass::IsDirty 
 5	| &AbstractClass::Load 
 6	| &AbstractClass::Save 
 7	| &AbstractClass::GetSizeMax 
 8	| &AbstractClass::{dtor} 
 9	| &AbstractClass::Init 
10	| &AbstractClass::PointerExpired 
11	| &AbstractClass::WhatAmI 
12	| &AbstractClass::Size 
13	| &AbstractClass::CalculateChecksum 
14	| &AbstractClass::GetOwningHouseIndex 
15	| &AbstractClass::GetOwningHouse 
16	| &AbstractClass::GetArrayIndex 
17	| &AbstractClass::IsDead 
18	| &AbstractClass::GetCoords 
19	| &AbstractClass::GetDestination 
20	| &AbstractClass::IsOnFloor 
21	| &AbstractClass::IsInAir 
22	| &AbstractClass::GetCoords__ 
23	| &AbstractClass::Update 

AbstractClass::$vftable@IRTTITypeInfo@:
	| -4
 0	| &thunk: this-=4; goto AbstractClass::QueryInterface 
 1	| &thunk: this-=4; goto AbstractClass::AddRef 
 2	| &thunk: this-=4; goto AbstractClass::Release 
 3	| &AbstractClass::What_Am_I 
 4	| &AbstractClass::Fetch_ID 
 5	| &AbstractClass::Create_ID 

AbstractClass::$vftable@INoticeSink@:
	| -8
 0	| &AbstractClass::INoticeSink_Unknown 

AbstractClass::$vftable@INoticeSource@:
	| -12
 0	| &AbstractClass::INoticeSource_Unknown 

AbstractClass::QueryInterface this adjustor: 0
AbstractClass::AddRef this adjustor: 0
AbstractClass::Release this adjustor: 0
AbstractClass::GetClassID this adjustor: 0
AbstractClass::IsDirty this adjustor: 0
AbstractClass::Load this adjustor: 0
AbstractClass::Save this adjustor: 0
AbstractClass::GetSizeMax this adjustor: 0
AbstractClass::What_Am_I this adjustor: 4
AbstractClass::Fetch_ID this adjustor: 4
AbstractClass::Create_ID this adjustor: 4
AbstractClass::INoticeSink_Unknown this adjustor: 8
AbstractClass::INoticeSource_Unknown this adjustor: 12
AbstractClass::{dtor} this adjustor: 0
AbstractClass::Init this adjustor: 0
AbstractClass::PointerExpired this adjustor: 0
AbstractClass::WhatAmI this adjustor: 0
AbstractClass::Size this adjustor: 0
AbstractClass::CalculateChecksum this adjustor: 0
AbstractClass::GetOwningHouseIndex this adjustor: 0
AbstractClass::GetOwningHouse this adjustor: 0
AbstractClass::GetArrayIndex this adjustor: 0
AbstractClass::IsDead this adjustor: 0
AbstractClass::GetCoords this adjustor: 0
AbstractClass::GetDestination this adjustor: 0
AbstractClass::IsOnFloor this adjustor: 0
AbstractClass::IsInAir this adjustor: 0
AbstractClass::GetCoords__ this adjustor: 0
AbstractClass::Update this adjustor: 0
AbstractClass::__delDtor this adjustor: 0
AbstractClass::__vecDelDtor this adjustor: 0
```

### How to get?
Compile your Phobos/Ares with option:
`-d1reportSingleClassLayout[class name]` or `-d1reportAllClassLayout`

## Principles
* Use same File Structure as Ares/Phobos 's YRPP.
* Don't write any [Non-Blittable Type](http://msdn.microsoft.com/en-us/library/75dwhxf7.aspx) member.
* Use `LayoutKind.Explicit` or `LayoutKind.Sequential` to decorate struct.
* Use `[FieldOffset(0)] public BaseClass Base` since struct can't be inherited

## Tips
See [README.md](https://github.com/Xkein/PatcherYRpp#how-to-add-class-content-i-want)

