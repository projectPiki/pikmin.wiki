## `mr` vs `addi` memes

This is a deep topic with many examples, but basically there are two ways to copy a value from one GPR to another: `or rD, rS, r0` (aka `mr rD, rS`) and `add rD, rS, r0` (aka `addi rD, rS, 0`).  Both work because GPR0 is treated as the literal value zero in certain contexts.  Which one does MetroWerks use?  It depends!

Regretfully, we have reached 100% matching in the DOL without well-documenting the `mr` vs `addi` memes we fought along the way, but today I revisted one in `UfoItem::StartAI` during DLL decompilation whose history was indicated with a comment (see commit [0a9f9e9](https://github.com/projectPiki/pikmin/commit/0a9f9e95b62cf39ad63e8ab1edb87636e005fd18)).  For context, `UfoItem::mEngineParticleGenList` is a `zen::particleGenerator* [4][4]`.

```cpp
// This is an incredibly dumb thing for them to do, but I SAW THAT THEY DID THIS!!!
// I COULD SEEEEE THEY WROTE THIS INSTEAD OF TWO FOR LOOPS!!!
zen::particleGenerator** ptclGen = reinterpret_cast<zen::particleGenerator**>(mEngineParticleGenList);
for (int i = 0; i < 16; i++) {
	ptclGen[i] = nullptr;
}

// NONMATCHING HERE - addi vs mr memes :')

setJetEffect(0, false);
...
```

Glancing at the DLL in Ghidra, this is clearly not what was done, but it was also not the only thing wrong with `UfoItem::StartAI`.  Down lower in the function, this other code was non-matching in the DLL.  Note that while the `PRINT` macro is obviously wrong (missing arguments), that is a red-herring and does not affect matching in the DOL.

```cpp
u8 level = playerState->mShipUpgradeLevel;
lightLevelFlag(playerState->mShipUpgradeLevel);
PRINT("** start AI (%.1f %.1f %.1f) : routeIndex = %d\n");
mAnimator.initFlagMotions(level);
```

It turns out that we were using the wrong DLL inline at this location.  Instead of `UfoItem::lightLevelFlag` followed by a call to `UfoAnimator::initFlagMotions`, we were supposed to be calling `UfoItem::initLevelFlag` like so:

```cpp
initLevelFlag(playerState->mShipUpgradeLevel);
PRINT("** start AI (%.1f %.1f %.1f) : routeIndex = %d\n", mSRT.t.x, mSRT.t.y, mSRT.t.z, mWaypointID);
```

For further context, this is the definition for the `UfoItem::initLevelFlag` inline:

```cpp
void UfoItem::initLevelFlag(int level)
{
	lightLevelFlag(level);
	mAnimator.initFlagMotions(level);
}
```

So what can we learn from this?  Let's look again at the incorrect decompilation to see:

```cpp
u8 level = playerState->mShipUpgradeLevel;
lightLevelFlag(playerState->mShipUpgradeLevel);
PRINT("** start AI (%.1f %.1f %.1f) : routeIndex = %d\n");
mAnimator.initFlagMotions(level);  // HERE
```

The compilation of the line I have marked with the comment `HERE` is what causes the unrolled for-loop earlier in the function to switch from using `mr r3, r31` to using `addi r3, r31, 0x0`.  But why is that?  I... really don't know.  My best guess is that named variables (using `u8 level` was necessary to match instruction ordering) behave differently from named parameters to inlined function bodies.


## Compiler memes and what commits fixed them

As we are forced to improve the accuracy of our decompiled code over the course of DLL decompilation, let us record the times we were able to remove a significant and/or unusual fakematching macro from our "types.h" header.

### FORCE_DONT_INLINE

`FORCE_DONT_INLINE` is a macro that spits out tons of spurious (yet discarded and without side-effects) type casting operations that somehow overwhelm the automatic inlining score of the function containing it, stopping unwanted function inlining.  It has a handful of uses across the codebase, and they always indicate a fakematch (as nice as the code may appear).

```c
#define FORCE_DONT_INLINE REPEAT16(REPEAT10((void*)0))
```

- [Solve `FORCE_DONT_INLINE` meme in `GeneratorCache::dump`](https://github.com/projectPiki/pikmin/commit/b1eb98d96d144b576228ca5433ad2f871e53f6e3)

### BUMP_REGISTER

`BUMP_REGISTER` is a macro containing an abuse of inline PowerPC assembly which, while the compiler is able to optimize it away, also makes the compiler averse to using the given register for the entire function.  It has very few uses across the codebase.

```c
#define BUMP_REGISTER(reg) { asm { mr reg, reg } }((void)0)
```

- [Solve `BUMP_REGISTER` meme in `StageInf::saveCard`](https://github.com/projectPiki/pikmin/commit/8ef3c91f3bd783ce094367d0d3c61bef596ffa75)

There was also this fakematch for `System::findAddress` from while I was decompiling it:
```cpp
immut char* System::findAddress(u32 address)
{
    BUMP_REGISTER(r6); // Man idk anymore.
    SymbolInfo *next, *curr = mBuildMapFuncList;
    while (curr != nullptr) {
        next        = curr->mNext;
        u32 minAddr = curr->mVirtualAddress;
        u32 maxAddr = next->mVirtualAddress;
        if (address >= minAddr && address < maxAddr)
            return curr->mDemangledName;
        curr = next;
    }
    return nullptr;
}
```

## Orphaned `cmpwi` instruction (in `ArrowCenterCallBack::ArrowCenterCallBack`)

As the comment in this function says, the instructions necessary to evaluate `mArrowType == 3` for the empty-bodied if-statement spawn in and achieve nothing, yet the instructions necessary to evaluate `mArrowType == 2` are completely absent.

```cpp
ArrowCenterCallBack::ArrowCenterCallBack(P2DPane* pane, DrawContainer* container, f32 p3)
{
	...

	// This is just to spawn a random cmpwi that doesn't show up in the DLL.   The
	// second condition does not spawn but I assume it's the one from `setTexture`.
	if (mArrowType == 3 || mArrowType == 2) { }
}
```
```
lwz    r0, 0x001c (r29)
cmpwi  r0, 0x3
```

This is because the orphaned `cmpwi` instruction stem from an apparent bug in the optimizer for MWCC.  Whenever an if-statement has no purpose, only the **final condition** of a compound condition is actually removed from the code (when applicable e.g. a pure operation).  For example, this other if-statement leaves behind two out of three conditions.

```cpp
if (mArrowType == 3 || mArrowType == 2 || mArrowType == 1) { }
```
```
lwz    r0, 0x001c (r29)
cmpwi  r0, 0x3
beq    +8
cmpwi  r0, 0x2
```

Also note that the same principle applies to compound statements using logical AND.  In this example, the only difference is that the `beq` instruction changes into a `bne` instruction.

```cpp
if (mArrowType == 3 && mArrowType == 2 && mArrowType == 1) { }
```
```
lwz    r0, 0x001c (r29)
cmpwi  r0, 0x3
bne    +8
cmpwi  r0, 0x2
```

The situation in the DLL is also interesting and I have commented on it [here](MSVC-Decomp-Permutation-Notes#Example-Hypothetical-Occurrance-In-ArrowCenterCallBackArrowCenterCallBack).

### An additional wrinkle: corrupting the compound logical OR optimization for contiguous comparisons

While I was writing this article, I thought I might try writing a minimal reproducible example to include as a portable example.  Instead, I discovered another variant of orphaned comparison code based on an optimization MWCC does when the compound logical OR of a series of comparisons against a contiguous sequence of integers is performed.  In all below examples, `r31` contains `value`, and the functions `void Barrier()` and `void CallMe()` exist but are not inlinable.

When looking at the instructions generated by the same if-statement with and without a meaningful body (calling `CallMe` is not a pure operation), the comparison differs.

```cpp
void MyTestFunction(int value)
{
	Barrier();
	if (value == 3 || value == 2 || value == 1) { }
	Barrier();
}
```
```
subi    r0, r31, 0x2
cmplwi  r0, 0x1
```
```cpp
void MyTestFunction(int value)
{
	Barrier();
	if (value == 3 || value == 2 || value == 1) { 
		CallMe();
	}
	Barrier();
}
```
```
subi    r0, r31, 0x1
cmplwi  r0, 0x2
bgt     +8
bl      CallMe()
```

This is because (as was discussed before), only the final condition of the compound logical OR condition is removed by the optimizer.  It would seem that occurs before the optimization which transforms the compound logical OR of contiguous integer comparisons into a single comparison.  We can simulate this corruption of the condition by removing the final condition while leaving in the call to `CallMe`.

```cpp
void MyTestFunction(int value)
{
	Barrier();
	if (value == 3 || value == 2) {
		CallMe();
	}
	Barrier();
}
```
```
subi    r0, r31, 0x2
cmplwi  r0, 0x1
bgt     +8
bl      CallMe()
```

Now this `cmplwi` instruction is now the same as the corrupted orphaned `cmplwi` instruction.  Note that this MWCC optimization for the compound logical **OR** of conditions does not apply to the compound logical **AND** of conditions.

## 32-bit comparison optimization (In `__DSPCheckMXICBoot2`)

These two if-statements compile to identical instructions, though the former is definitely a fakematch.

```cpp
if ((mail + 0x7F8F0000) == 0xFEED)
```
```cpp
if (mail == 0x8071FEED)
```

So do these two if-statements.  This is also an example of the logical OR compound condition optimization for contiguous comparisons.

```cpp
if ((mail + 0x3F010000) <= 1)
```
```cpp
if (mail == 0xC0FF0000 || mail == 0xC0FF0001)
```