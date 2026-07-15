### Downcasting, Masking, and Converting To `bool` in `Joint::read`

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