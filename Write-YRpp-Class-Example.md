This page will introduce you how to write a YRPP's class and add something you need.

Use ObjectClass as example. You can see the result in [ObjectClass.cs](https://github.com/Xkein/PatcherYRpp/blob/main/ObjectClass.cs)
## Before you write
1. **First we need the layout of ObjectClass as the below.**
```
class ObjectClass	size(172):
	+---
	| +--- (base class AbstractClass)
	| | +--- (base class IPersistStream)
	| | | +--- (base class IPersist)
	| | | | +--- (base class IUnknown)
 0	| | | | | {vfptr}
	| | | | +---
	| | | +---
	| | +---
	| | +--- (base class IRTTITypeInfo)
	| | | +--- (base class IUnknown)
 4	| | | | {vfptr}
	| | | +---
	| | +---
	| | +--- (base class INoticeSink)
 8	| | | {vfptr}
	| | +---
	| | +--- (base class INoticeSource)
12	| | | {vfptr}
	| | +---
16	| | UniqueID
20	| | AbstractFlags AbstractFlags
24	| | unknown_18
28	| | RefCount
32	| | Dirty
33	| | padding_21
	| +---
36	| unknown_24
40	| unknown_28
44	| FallRate
48	| NextObject
52	| AttachedTag
56	| AttachedBomb
60	| AudioController AmbientSoundController
80	| AudioController CustomSoundController
100	| CustomSound
104	| BombVisible
105	| align_69
108	| Health
112	| EstimatedHealth
116	| IsOnMap
117	| align_75
120	| unknown_78
124	| unknown_7C
128	| NeedsRedraw
129	| InLimbo
130	| InOpenToppedTransport
131	| IsSelected
132	| HasParachute
133	| align_85
136	| Parachute
140	| OnBridge
141	| IsFallingDown
142	| WasFallingDown
143	| IsABomb
144	| IsAlive
145	| align_91
148	| Layer LastLayer
152	| IsInLogic
153	| IsVisible
154	| align_99
156	| ?$Vector3D@H Location
168	| LineTrailer
	+---

ObjectClass::$vftable@IPersistStream@:
	| &ObjectClass_meta
	|  0
 0	| &AbstractClass::QueryInterface 
 1	| &AbstractClass::AddRef 
 2	| &AbstractClass::Release 
 3	| &AbstractClass::GetClassID 
 4	| &AbstractClass::IsDirty 
 5	| &ObjectClass::Load 
 6	| &AbstractClass::Save 
 7	| &AbstractClass::GetSizeMax 
 8	| &ObjectClass::{dtor} 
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
24	| &ObjectClass::AnimPointerExpired 
25	| &ObjectClass::IsSelectable 
26	| &ObjectClass::VisualCharacter 
27	| &ObjectClass::GetImage 
28	| &ObjectClass::MouseOverCell 
29	| &ObjectClass::MouseOverObject 
30	| &ObjectClass::InWhichLayer 
31	| &ObjectClass::IsSurfaced 
32	| &ObjectClass::IsStrange 
33	| &ObjectClass::GetTechnoType 
34	| &ObjectClass::GetType 
35	| &ObjectClass::GetTypeOwners 
36	| &ObjectClass::GetUIName 
37	| &ObjectClass::CanBeRepaired 
38	| &ObjectClass::CanBeSold 
39	| &ObjectClass::IsActive 
40	| &ObjectClass::IsControllable 
41	| &ObjectClass::GetPosition_0 
42	| &ObjectClass::GetDockCoords 
43	| &ObjectClass::GetPosition_2 
44	| &ObjectClass::GetFLH 
45	| &ObjectClass::GetExitCoords 
46	| &ObjectClass::GetYSort 
47	| &ObjectClass::IsOnBridge 
48	| &ObjectClass::IsStandingStill 
49	| &ObjectClass::IsDisguised 
50	| &ObjectClass::IsDisguisedAs 
51	| &ObjectClass::GetDisguise 
52	| &ObjectClass::GetDisguiseHouse 
53	| &ObjectClass::Remove 
54	| &ObjectClass::Put 
55	| &ObjectClass::Disappear 
56	| &ObjectClass::RegisterDestruction 
57	| &ObjectClass::RegisterKill 
58	| &ObjectClass::SpawnParachuted 
59	| &ObjectClass::DropAsBomb 
60	| &ObjectClass::MarkAllOccupationBits 
61	| &ObjectClass::UnmarkAllOccupationBits 
62	| &ObjectClass::UnInit 
63	| &ObjectClass::Reveal 
64	| &ObjectClass::KickOutUnit 
65	| &ObjectClass::DrawIfVisible 
66	| &ObjectClass::GetFoundationData 
67	| &ObjectClass::DrawBehind 
68	| &ObjectClass::DrawExtras 
69	| &ObjectClass::Draw 
70	| &ObjectClass::DrawAgain 
71	| &ObjectClass::Undiscover 
72	| &ObjectClass::See 
73	| &ObjectClass::UpdatePlacement 
74	| &ObjectClass::vt_entry_128 
75	| &ObjectClass::vt_entry_12C 
76	| &ObjectClass::DrawRadialIndicator 
77	| &ObjectClass::MarkForRedraw 
78	| &ObjectClass::CanBeSelected 
79	| &ObjectClass::CanBeSelectedNow 
80	| &ObjectClass::vt_entry_140 
81	| &ObjectClass::ClickedAction 
82	| &ObjectClass::Flash 
83	| &ObjectClass::Select 
84	| &ObjectClass::Deselect 
85	| &ObjectClass::IronCurtain 
86	| &ObjectClass::StopAirstrikeTimer 
87	| &ObjectClass::StartAirstrikeTimer 
88	| &ObjectClass::IsIronCurtained 
89	| &ObjectClass::IsCloseEnough3D 
90	| &ObjectClass::GetWeaponRange 
91	| &ObjectClass::ReceiveDamage 
92	| &ObjectClass::Destroy 
93	| &ObjectClass::Scatter 
94	| &ObjectClass::Ignite 
95	| &ObjectClass::Extinguish 
96	| &ObjectClass::GetPointsValue 
97	| &ObjectClass::GetCurrentMission 
98	| &ObjectClass::RestoreMission 
99	| &ObjectClass::UpdatePosition 
100	| &ObjectClass::FindFactory 
101	| &ObjectClass::ReceiveCommand 
102	| &ObjectClass::DiscoveredBy 
103	| &ObjectClass::SetRepairState 
104	| &ObjectClass::Sell 
105	| &ObjectClass::AssignPlanningPath 
106	| &ObjectClass::vt_entry_1A8 
107	| &ObjectClass::IsCellOccupied 
108	| &ObjectClass::vt_entry_1B0 
109	| &ObjectClass::SetLocation 
110	| &ObjectClass::GetMapCoords 
111	| &ObjectClass::GetCell 
112	| &ObjectClass::GetMapCoordsAgain 
113	| &ObjectClass::GetCellAgain 
114	| &ObjectClass::GetHeight 
115	| &ObjectClass::SetHeight 
116	| &ObjectClass::GetZ 
117	| &ObjectClass::IsBeingWarpedOut 
118	| &ObjectClass::IsWarpingIn 
119	| &ObjectClass::IsWarpingSomethingOut 
120	| &ObjectClass::IsNotWarping 
121	| &ObjectClass::GetRemapColour 
```
2. **Open the header file `ObjectClass.h`**
## Write
We will see the below in `ObjectClass.h`.
``` cpp
class NOVTABLE ObjectClass : public AbstractClass
```
We will see the below in layout.
```
class ObjectClass	size(172):
```
We first write:
``` csharp
    [StructLayout(LayoutKind.Explicit, Size = 172)]
    public struct ObjectClass
    {
        [FieldOffset(0)] public AbstractClass Base;
    }
```

**Now we add something we need**

We want to add
``` cpp
	ObjectClass*       NextObject;	//Next Object in the same cell or transport. This is a linked list of Objects.
```
Then we find it at layout
```
48	| NextObject
```
We write
``` csharp

    [StructLayout(LayoutKind.Explicit, Size = 172)]
    public struct ObjectClass
    {
        // ...

        [FieldOffset(48)] public IntPtr nextObject;    //Next Object in the same cell or transport. This is a linked list of Objects.
        public Pointer<ObjectClass> NextObject { get => nextObject; set => nextObject = value; }
    }
```

***
We want to add
``` cpp
	// remove object from the map
	virtual bool Remove() R0;
```
Then we find it at layout
```
53	| &ObjectClass::Remove 
```
We write
``` csharp
    [StructLayout(LayoutKind.Explicit, Size = 172)]
    public struct ObjectClass
    {
        // ...

        public unsafe bool Remove()
        {
            var func = (delegate* unmanaged[Thiscall]<ref ObjectClass, Bool>)Helpers.GetVirtualFunctionPointer(Pointer<ObjectClass>.AsPointer(ref this), 53);
            return func(ref this);
        }
    }
```
