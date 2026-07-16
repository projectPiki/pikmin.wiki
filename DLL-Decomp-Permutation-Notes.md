### Discarded (and non-overloaded) operations are invisible (in `BaseShape::read`)

Unfortunately, it would appear that MSVC does not emit any code for primitive calculations that are discarded (not stored in a named temporary or passed as a parameter to a function).  This means that the following two code examples will emit the **exact same** x86 instructions:

```cpp
freeBefore = gsys->getHeap(SYSHEAP_App)->getFree();
...  // Other operations happen in-between, including calls to other functions
(freeBefore - gsys->getHeap(SYSHEAP_App)->getFree()) / 1024.0f;
```

```cpp
freeBefore = gsys->getHeap(SYSHEAP_App)->getFree();
...  // Other operations happen in-between, including calls to other functions
gsys->getHeap(SYSHEAP_App)->getFree();
```

This is devastating, as changing the former code example into the latter code example has several observable effects when compiling under MWCC:

- The inlined code from `AyuStack::getFree` goes missing in both places.
- The subtraction `freeBefore - gsys->getHeap(SYSHEAP_App)->getFree()` goes missing.
  - The floating-point division by `1024.0f` was never present to begin with, but it seems to be the crux for why this discarded calculation survived under MWCC.
- The stack gets inflated to the next multiple of 8.

The implications this has for matching both the DOL and DLL are grim.

### Downcasting, Masking, and Converting To `bool` (in `Joint::read`)

`Joint::mUseVolume` and `Joint::mUseLightGroup` are booleans.

The following two code snippets emit the same instructions:

```cpp
u16 flags      = stream.readInt();
mUseVolume     = (flags & 0x0001) != 0;
mUseLightGroup = (flags & 0x4000) != 0;
```
```cpp
u16 flags      = stream.readInt();
mUseVolume     = !!(flags & 0x0001);
mUseLightGroup = !!(flags & 0x4000);
```

The following two code snippets emit a convincing near-match, however the size of the named variable on the stack is incorrect.

```cpp
int flags      = stream.readInt();
mUseVolume     = ((u16)flags & 0x0001) != 0;
mUseLightGroup = ((u16)flags & 0x4000) != 0;
```
```cpp
int flags      = stream.readInt();
mUseVolume     = (flags & 0xffff & 0x0001) != 0;
mUseLightGroup = (flags & 0xffff & 0x4000) != 0;
```

When `flags` is a `u16`, `mov [ebp-0x14], ax` is emitted.  When `flags` is an `int`, `mov [ebp-0x14], eax` is emitted.

### Experimenting with redundant AND operations in `Joint::read`

The following combination of prior permutations generates two `and eax, 0xffff` instructions in a row:

```cpp
u16 flags      = stream.readInt();
mUseVolume     = (flags & 0xffff & 0x0001) != 0;
mUseLightGroup = (flags & 0xffff & 0x4000) != 0;
```

You can continue adding redundant AND operations and the compiler will dutifully emit them all.

```cpp
u16 flags      = stream.readInt();
mUseVolume     = (flags & 0xffff & 0xffff & 0xffff & 0xffff & 0x0001) != 0;
mUseLightGroup = (flags & 0xffff & 0xffff & 0xffff & 0xffff & 0x4000) != 0;
```

The same is not true for redundant downcasts to u16.

```cpp
int flags      = stream.readInt();
mUseVolume     = ((u16)(u16)(u16)flags & 0x0001) != 0;
mUseLightGroup = ((u16)(u16)(u16)flags & 0x4000) != 0;
```

### For-Loop Iteration Statements Are Sensitive (from `AnimData::checkMask`)

```cpp
int bit = 0;
for (int j = 0; j < 3; j++) {
	if (mAnimInfo[i].mScale[j].mEntryNum == 1) {
		mAnimInfo[i].mFlags |= (1 << bit);
	}
	bit++;
}
```

The above for-loop is not codegen-equivalent to either of the below for-loops which are functionally equivalent in non-matching contexts.

```cpp
int bit = 0;
for (int j = 0; j < 3; bit++, j++) {
	if (mAnimInfo[i].mScale[j].mEntryNum == 1) {
		mAnimInfo[i].mFlags |= (1 << bit);
	}
}
```

```cpp
int bit = 0;
for (int j = 0; j < 3; j++, bit++) {
	if (mAnimInfo[i].mScale[j].mEntryNum == 1) {
		mAnimInfo[i].mFlags |= (1 << bit);
	}
}
```

### Chained assignment of primitive types

Assigning one variable and then another with the same value generates the following two x86 instructions:
```cpp
void MyTestFunction()
{
	int a, b;

	a = 1;
	b = 1;
}
```
```
mov  dword ptr [ebp-0x4], 0x1
mov  dword ptr [ebp-0x8], 0x1
```

While the following code is functionally equivalent, it is not codegen-equivalent as it generates the following three x86 instructions:
```cpp
void MyTestFunction()
{
	int a, b;

	b = a = 1;
}
```
```
mov  dword ptr [ebp-0x4], 0x1
mov  eax, [ebp-0x4]
mov  [ebp-0x8], eax
```