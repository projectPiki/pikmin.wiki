## Discarded (and non-overloaded) pure operations are invisible (in `BaseShape::read`)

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

## CONST MEMES (in `getCameraSafeAngle` and `Navi::releasePikis`)

Yes, it's true.  MSVC and MWCC handle `const` in funny ways.  Furthermore, the behavior varies between primitive integers and primitive floating-point types.

First lets consider this named integer constant in `getCameraSafeAngle` (from "kmath.cpp"):

```cpp
int numPointsToCheck = 20;
...
f32 distanceInc = distanceToCheck / numPointsToCheck;
...
for (pointCount = 0; pointCount < numPointsToCheck; pointCount++) {
...
```

If I were to make `numPointsToCheck` a `const int`, then MSVC debug treats all uses of that variable as a constant expression and uses the *immediate* value stored within it instead of loading the stored value from the stack.  Furthermore, the presence of a const variable causes MSVC to inflate the stack as if there was an unused and uninitialized variable.

Next let's consider this named floating-point constant in `Navi::releasePikis`.  Unlike `const int`s, MSVC debug does not substitute access to this named constant with the immediate value.  This is in contrast to `MWCC` which is capable of doing so with optimizations turned on.  However, without the `const` type qualifier, `MWCC` will *inflate the stack* as if there was an unused and uninitialized variable.

```cpp
const f32 maxSepDist = 18.0f;
...	
if (dist < maxSepDist) {
	dist = maxSepDist - dist;
...
if (colorDist < maxSepDist) {
	colorDist = (maxSepDist - colorDist);
...
```

Be wary of these non-matching traps on both the MSVC and MWCC ends when implementing previously undiscovered named constants.  Final note: the topic discussed in this section likely applies to `Timers::draw` and `FastGrid::renderAIGrid2D`, as I have witnessed those functions having trouble with `const` in the past.

Addendum: As it would turn out, `getCameraSafeAngle` contains another `const` meme, this time a named floating-point constant that must **not** be made const, or else regswaps occur at the end of the function!  Const is super scary.

```cpp
f32 angleInc = TAU / 8;
...
f32 theta = angleInc * scoreIdx;
...
// Regswaps happen in this code if `angleInc` is made const.
PRINT("minIndex = %d ang = %.1f\n", minIndex, minIndex * angleInc / PI * 180.0f);
return minIndex * angleInc;
...
```

## Redundant Parenthesis Affect Matching (Many Examples)

It would appear that MSVC debug make no effort to eliminate redundant parenthesis in expressions, and this affects the order of operations in expressions and can even suppress a micro-optimization with floating-point values that MSVC does even with optimizations disabled.

### Copying Floats (in `Creature::moveRotation`)

Without parenthesis, MSVC will use a general-purpose register to copy a floating-point value from one memory location to another.
```cpp
mSRT.r.y = mFaceDirection;
```
```
mov   ecx, [ebp-0x4]
mov   edx, [ebp-0x4]
mov   eax, [edx+0xa0]
mov   [ecx+0x8c], eax
```

With parenthesis, MSVC will use the `ST0` register to copy a floating-point value from one memory location to another.
```cpp
mSRT.r.y = (mFaceDirection);
```
```
mov   ecx, [ebp-0x4]
fld   st, dword ptr [ecx+0xa0]
mov   edx, [ebp-0x4]
fstp  dword ptr [ecx+0x8c], st
```

### `Parms::operator()` Call-Sites

In nearly every place that the return value of `f32& Parm<f32>::operator()` is used, it would appear that the statement must be wrapped in redundant parenthesis for it to match in the DLL.  Why is that?  Well, it's obvious from the complexity of the interface to access these parameters in `CreatureProp` derivatives (and `AIConstant` as well) that a macro must have been used in the original source code.  It is good practice in C/C++ to wrap the contents of a macro in redundant parenthesis to ensure it behaves like an lvalue / callable regardless of operator precedence.  We too have written our own macros to make writing decompiled code easier, but it would appear that our initial design was slightly inaccurate.

For context, this is one of the macros that existed in the codebase before this issue was solved (for "Spider" aka Beady Long Legs):
```cpp
#define C_SPIDER_PROP(spider) (static_cast<SpiderProp*>((spider)->mProps)->mSpiderProps)
```
Example usage which expands to the following:
```cpp
C_SPIDER_PROP(mSpider).mDropTimer()
```
```cpp
(static_cast<SpiderProp*>((mSpider)->mProps)->mSpiderProps).mDropTimer()
```

While it was possible to fix matching by simply wrapping all statements utilizing the return value of `Parm::operator()` in parenthesis, it made more sense to revise our macros in an attempt to match how it was written in the original source code:
```cpp
#define C_SPIDER_PARM(spider, parm) (static_cast<SpiderProp*>((spider)->mProps)->mSpiderProps.parm())
```
Example usage which expands to the following:
```cpp
C_SPIDER_PARM(mSpider, mDropTimer)
```
```cpp
(static_cast<SpiderProp*>((mSpider)->mProps)->mSpiderProps.mDropTimer())
```

### Redundant Precision Cast (in `SpiderLeg::init`)

It was previously discovered that redundantly casting the `float&` return value of a `Parm::operator()` call to `double` only for it to be implicitly cast back to `float` also fixed matching in the DLL, however this broke matching in the DOL so it couldn't have been the true fix for this specific issue.

```cpp
mFootRaiseHeightList[i] = (double)C_SPIDER_PROP(mSpider)._264();
```

Still, because the symptoms in the DLL looked identical, this redundant precision cast permutation could be the fix for other trouble-spots if the redundant parenthesis permutation does not work.

### The `SQUARE` Macro (in `Quat::fromMat3f`)

Since properly-parenthesized macros change codegen, it's only natural that any macros we have fabricated could cause issues for matching the DLL.  Indeed, this was the case for the `SQUARE` macro from "sysMath.h".

When defined like this:
```cpp
#define SQUARE(v) ((v) * (v))
```
This statement from `Quat::fromMat3f` (expanded in the following code block) would break:
```cpp
f32 t = 1.0f / sqrtf(SQUARE(s) + SQUARE(v.x) + SQUARE(v.y) + SQUARE(v.z));
```
```cpp
f32 t = 1.0f / sqrtf(((s) * (s)) + ((v.x) * (v.x)) + ((v.y) * (v.y)) + ((v.z) * (v.z)));
```

Strangely, the redundantly parenthesized squaring of `v.x` does not break matching, but the other three squarings do.  For example, `((s) * (s))` compiles to this x86 assembly while `(s * s)` compiles to the following x86 assembly:
```
mov   eax, [ebp-0x4]
fld   st, dword ptr [eax+0xc]
mov   ecx, [ebp-0x4]
fmul  st, dword ptr [ecx+0xc]
```
```
mov   eax, [ebp-0x4]
mov   ecx, [ebp-0x4]
fld   st, dword ptr [eax+0xc]
fmul  st, dword ptr [ecx+0xc]
```

It was therefore necessary to redefine `SQUARE` to expand like this, leaving it up to the user to properly parenthesize the input when necessary.
```cpp
#define SQUARE(v) (v * v)
```
This does not matter to most places using the `SQUARE` macro, but did affect code in `Light::setLightSpot` which expanded to the following incorrect code:
```cpp
f32 tmp = SQUARE(1.0f - cosTheta);
```
```cpp
f32 tmp = (1.0f - cosTheta * 1.0f - cosTheta);
```
Be wary of this unfortunate forced design flaw of the `SQUARE` macro when using it for matching or modding purposes.

## Empty-Bodied If-Statements Cause Regswaps (Multiple Examples)

The x86 instruction set architecture has three general-purpose registers (`EAX`, `ECX`, and `EDX`) which MSVC debug cycles through when performing intermediate primitive operations.  This includes loading variables from the stack or loading member variables through a pointer to an object.  At the same time, empty-bodied (and pure) if-statements gets elided even by debug MSVC.  This means that the registers that would have been used to evaluate the condition still get skipped in regalloc.

- Loading a variable from the stack costs one (1) register in the cycle (the register that would have held the value).
- Loading a member variable from a pointer to an object costs two (2) registers in the cycle (one that would have held the pointer to the object, e.g. `this`, and one that would have held the value).

Interestingly, because MSVC debug [computes constant conditions at runtime](DLL-Decomp-Notes#cool-inaccessible-code-facts) (e.g. `if (false)`), constant value if-statements also cost one (1) register in the cycle (the register that would have held the constant value to compare against).  This fact enabled me to write the following situation-agnostic macro to assist with x86 regswaps caused by un-knowable missing code.  This macro should be used rather than guessing what invisible code is causing the regswap, because A) it's self-documenting in its purpose and B) there's no telling if this compiler bug is the only source of x86 regswaps.  Note that when I said "empty-bodied" if-statements, this also includes [statements with no side-effects](#discarded-and-non-overloaded-pure-operations-are-invisible-in-baseshaperead) (e.g. `((void)0)`).

```c
#define MSVC_CYCLE_REGISTERS(n) REPEAT(if (0)((void)0), n)
```

### Example: Likely Elided Member Variable Access In `Joint::Read`

```cpp
void Joint::read(RandomAccessStream& stream)
{
	...
	
	u16 flags      = stream.readInt();
	mUseVolume     = (flags & 0x0001) != 0;
	mUseLightGroup = (flags & 0x4000) != 0;

	MSVC_CYCLE_REGISTERS(2);

	mBounds.mMin.read(stream);
	mBounds.mMax.read(stream);
	float _ = stream.readFloat();

	...
}
```

```
mov   ecx, [ebp-0x10]      # Load `this` pointer
mov   [ecx+0xca], al       # Store result of `(flags & 0x4000) != 0` in `mUseLightGroup`

# Note 1

mov   ecx, [ebp+0x8]       # Load `stream` reference
push  ecx                  # Pass `stream` as parameter to `Vector3f::read`
mov   ecx, [ebp-0x10]      # Load `this` pointer
add   ecx, 0xcc            # Calculate effective address of `this->mBounds.mMin`
call  public: void __thiscall Vector3f::read(class Stream &)

# Note 2

mov   edx, [ebp+0x8]       # Load `stream` reference
push  edx                  # Pass `stream` as parameter to `Vector3f::read`
mov   ecx, [ebp-0x10]      # Load `this` pointer
add   ecx, 0xd8            # Calculate effective address of `this->mBounds.mMax`
call  public: void __thiscall Vector3f::read(class Stream &)

# Note 3

mov   eax, [ebp+0x8]       # Load `stream` reference
mov   edx, [eax]           # Load vftable from `stream` object
mov   esi, esp             # Backup ESP register for later `__chkesp` call
mov   ecx, [ebp+0x8]       # Load `stream` reference
call  dword ptr [edx+0xc]  # Call `Stream::readFloat` virtual member function
```

1. Note that even though `ECX` was just used to load a pointer, it is used again immediately following this note comment.  Prior to adding the `MSVC_CYCLE_REGISTERS(2)` macro for matching, the next register that was used here was `EDX` as expected.  Mind that while `ECX` is also required for the `__thiscall` calling convention, its usage there does *not* affect the register cycle.
2. Observe the usual cycle of register allocation here.  After `ECX`, `EDX` is used.
3. After `EDX`, the cycle restarts and `EAX` is used again.  As an aside; following this virtual member function call and the `__chkesp` call necessary to verify the integrity of the stack pointer, for some reason the register cycle starts anew at `EAX` with or without the `MSVC_CYCLE_REGISTERS(2)` macro.  I cannot currently explain this.

### Example: Hypothetical Occurrance In `ArrowCenterCallBack::ArrowCenterCallBack`

While I was searching the codebase a different purpose, I came across an empty-bodied if-statement at the end of `ArrowCenterCallBack::ArrowCenterCallBack`.  While this causes no x86 regswaps in the function, some quick testing shows that if there were any more statements following this if-statement, they would start cycling from `EAX` rather than `ECX` (equivalent to `MSVC_CYCLE_REGISTERS(2)`).

```cpp
ArrowCenterCallBack::ArrowCenterCallBack(P2DPane* pane, DrawContainer* container, f32 p3)
{
	...

	// This is just to spawn a random cmpwi that doesn't show up in the DLL.   The
	// second condition does not spawn but I assume it's the one from `setTexture`.
	if (mArrowType == ARROW_None || mArrowType == ARROW_Both) { }
}
```

The situation in the DOL is even more interesting and I have commented on it [here](MWCC-Decomp-Permutation-Notes#Orphaned-cmpwi-instruction-in-ArrowCenterCallBackArrowCenterCallBack).

### Example: Inadmissable Occurrance In `ActAttack::findTarget`

`ActAttack::findTarget` also requires a `MSVC_CYCLE_REGISTERS(2)` in order to match, but that function is already weird for reasons discussed [here](#Unreachable-Code-Acts-Weird-in-ActAttackfindTarget), so I wouldn't discount the possibility that the regswap is caused by other unreachable code weirdness and not necessarily an empty-bodied if-statement.

## Downcasting, Masking, and Converting To `bool` (in `Joint::read`)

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

## Experimenting with redundant AND operations in `Joint::read`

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

## For-Loop Iteration Statements Are Sensitive (from `AnimData::checkMask`)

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

## Chained assignment of primitive types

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

## `int` to `unsigned int` to floating-point (`double`) conversion (in `BaseShape::read`)

For context, `AyuStack::getFree` returns an `int`.

```cpp
int freeBefore = gsys->getHeap(SYSHEAP_App)->getFree();
... // Other code runs
PRINT("!!!!!!!!!!!!!!!!! COLLGRID USING %.2f kbytes\n",
      (static_cast<size_t>(freeBefore - gsys->getHeap(SYSHEAP_App)->getFree())) / 1024.0f);
```

The above code contains an explicit cast from `int` to `unsigned int` (the typedef for `size_t` on the 32-bit MSVC 6.0) followed by an implicit cast to a floating-point type.  Normally, `int` to floating-point casts generate a 32-bit temporary on the stack to store the integer in so it can use the `FILD  dword ptr [ebp-0x??]` instruction to perform the `int` to `float` conversion (where `ebp-0x??` is the location of the compiler-generated temporary on the stack).  However, casting a signed `int` to an `unsigned int` *before* the floating-point cast makes the compiler generate a **64-bit** temporary on the stack so it can use the `FILD  qword ptr [ebp-0x??]` (note **`qword`**) instruction to perform the `int` to **`double`** conversion.  Populating the **64-bit** compiler-generated stack temporary takes two instructions:
- First, the usual `mov  [ebp-0x??], eax` instruction (same as with normal `int` to `float` conversions).
- Second, a `mov  dword ptr [ebp-0x??+4], 0` instruction to **zero-extend** the compiler-generated **64-bit** stack temporary (as it is unsigned).

## Enums Affect Matching (in `Joint::render`)

For context, we are dealing with the following enum (which no longer exists in the codebase):

```cpp
class Joint {
public:
	enum VisibilityFlags {
		NotVisible = 0,
		Visible    = 1,
	};
	... // The rest of the class
}
```

`Joint::render` starts with a very cursed `if` statement (note the logical NOT being used in conjunction with bitwise AND).  This code snippet was able to match the following x86 instructions.

```cpp
if (!mVisibilityFlag & 1) {
	return;
}
```
```
xor   ecx, ecx
cmp   dword ptr [eax+0x20], 0x0
sete  cl
and   ecx, 0x1
test  ecx, ecx
...
```

Interestingly, this same mistake also appears in `DGXGraphics::drawSingleMatpoly`.  To match with how that function uses the `Joint::VisibilityFlags` enum, I tried replacing the magic number `1` with the enumerated value `Visible`.  To my horror, this change broke matching, now generating the following x86 instructions.

```cpp
if (!mVisibilityFlag & Visible) {
	return;
}
```
```
xor   ecx, ecx
cmp   dword ptr [eax+0x20], 0x0
sete  cl
and   ecx, 0xff
and   ecx, 0x1
test  ecx, ecx
...
```

An additional `and  ecx, 0xff` instruction appeared.  I was able to get this errant `and` instruction to go away by casting the enumerated `Visible` value to `int` before using it in the bitwise AND operation, but I guess that implies the devs didn't use an `enum` for this particular value.

## The strangest thing I've seen a ternary do (in `Joint::render`)

I don't know why, but this code snippet compiles to the following instructions.

```cpp
int normalStride = (mesh->mFeatureFlags & 0x10000) ? 3 : 1;
```
```
mov  eax, [ebp-0x80]  #                    (mesh
mov  ecx, [eax+0x2c]  #                    (mesh->mFeatureFlags
and  ecx, 0x10000     #                    (mesh->mFeatureFlags & 0x10000)
neg  ecx              # // Two's Complement Negation?
sbb  ecx, ecx         # // Integer Subtraction With Borrow?
and  ecx, 0x2         # // Logical AND?
and  ecx, 0x1         # // Logical AND again?
mov  [ebp-0xa4], ecx  # int normalStride = the result of all that
```

Ghidra interprets that x86 to mean this line of code.  However, compiling exactly that produces the following non-matching x86.

```cpp
int normalStride = (-(uint)((mesh->mFeatureFlags & 0x10000U) != 0) & 2) + 1;
```
```
mov  eax, [ebp-0x80]
mov  ecx, [eax+0x2c]
and  ecx, 0x10000
neg  ecx
sbb  ecx, ecx
neg  ecx              # Additional Two's Compliment Negation instruction
neg  ecx              # Additional Two's Compliment Negation instruction
and  ecx, 0x2
and  ecx, 0x1
mov  [ebp-0xa4], ecx
```

There does not appear to be a way to clean up Ghidra's pseudocode to match the x86 assembly without there being at least one unwanted NEG instruction.

Edit: this appears to be a common pattern for ternaries of integral value when either the true or false conditional value is `0`.

## CMP instruction "regswaps" with pure operations (in `Navi::releasePikis`)

The condition `colorIdx1 == pikiList[pikiIdx]->mColor` compiles to `cmp  [ebp-0x394], ecx`.

The condition `pikiList[pikiIdx]->mColor == colorIdx1` compiles to `cmp  ecx, [ebp-0x394]`.

## Post-Increment and Incrementing After Statement Can Look Identical (in `DynCollShape::createDupCollData`)

The following two code snippets compile to the *exact same* x86:

```cpp
mCollGroupList[room]->mTriangleList[trisInRoomCount] = &mCollTriList[j];
trisInRoomCount++;
```
```cpp
mCollGroupList[room]->mTriangleList[trisInRoomCount++] = &mCollTriList[j];
```

## Braced Initialization Of Primitive Type Arrays Looks Like Individual Initialization Of Elements (in `OGLGraphics::setClippingPlane`)

The following two code snippets generate the exact same x86 assembly.

```cpp
GLdouble glPlaneEquation[4] = {
	plane->mNormal.x,
	plane->mNormal.y,
	plane->mNormal.z,
	plane->mOffset,
};
```
```cpp
GLdouble glPlaneEquation[4];
glPlaneEquation[0] = plane->mNormal.x;
glPlaneEquation[1] = plane->mNormal.y;
glPlaneEquation[2] = plane->mNormal.z;
glPlaneEquation[3] = plane->mOffset;
```

## `CDQ`, `AND`, `ADD`, then `SAR` with no stack temporaries = signed division by power of 2.  (in `Texture::decodeData`)

- **CDQ**: Convert Doubleword to Quadword.  Doubles the size of the operand in register EAX by means of sign extension and stores the result in register EDX:EAX.
- **SAR**: Arithmetic Right-Shift.

This math operation compiles to the following x86 instructions:
```cpp
int gxOffset;
... gxOffset / 16 ...
```
```
mov  eax, [ebp-0xbc]
cdq
and  edx, 0xf
add  eax, edx
sar  eax, 0x4
```

## Unreachable Code Acts Weird (in `ActAttack::findTarget`)

Pure variable initialization and constructor calls seem to not exist in unreachable code following early return statements.

```cpp
Creature* ActAttack::findTarget()
{
	return nullptr;

	f32 minDist = 12800.0f;      // Variable goes uninitialized.
	Creature* target = nullptr;  // Same here.

	Iterator iter(mTargetObjectPool);  // `Iterator` doesn't have a default constructor, yet `iter` goes uninitialized.
	CI_LOOP(iter)
	{
		Creature* creature = *iter;  // This initialization DOES happen, because `Iterator::operator*` is not pure.
		if (roughCull(mPiki, creature, minDist)) {
			continue;
		}
		f32 dist = qdist2(creature, mPiki);  // Same here for the same reasons.
		if (creature->isAlive() && creature->isVisible() && !creature->isFlying() && dist < minDist) {
			minDist = dist;
			target  = creature;
		}
	}
	return target;
}
```

## The Curious Case Of The Switch Fakematch (in `DllMain`)

The following two implementations for `DllMain` compile to the exact same 100% matching x86 instructions.  This is because the line between named variables and compiler-generated temporaries (such as a switch case temporary) is blurry in functions as simple as this one.  Still, it's surprising to me that a switch with only one case exactly resembles a weirdly formatted if-statement.

```cpp
BOOL WINAPI DllMain(HINSTANCE hinstDLL, DWORD fdwReason, LPVOID lpvReserved)
{
    DWORD fdwReasonCopy = fdwReason;
    if (fdwReasonCopy != DLL_PROCESS_ATTACH) {
        // Do nothing
    } else {
        g_hInst = hinstDLL;
    }
    return TRUE;
}
```
```cpp
BOOL WINAPI DllMain(HINSTANCE hinstDLL, DWORD fdwReason, LPVOID lpvReserved)
{
	switch (fdwReason) {
	case DLL_PROCESS_ATTACH:
	{
		g_hInst = hinstDLL;
		break;
	}
	}
	return TRUE;
}
```

## Compiler-Generated Destructors Do Less Work (in `RenderWindow::~RenderWindow`)

In classes derived from a base containing virtual methods, it's possible to tell the difference between an compiler-generated destructor and an explicitly defined (and empty) destructor.  An explitly defined destructor will always re-set the virtual table member of the class.

```
mov   eax, [ebp-0x4]  # Load `this` pointer
mov   dword ptr [eax], const RenderWindow::`vftable`
...   # In destructors that actually do things, that code would go here.
mov   ecx, [ebp-0x4]  # Load `this` pointer
call  public: __thiscall UIWindow::~UIWindow(void)
```