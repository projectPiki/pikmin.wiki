### `mr` vs `addi` memes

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


### `FORCE_DONT_INLINE` memes and what commits fixed them

`FORCE_DONT_INLINE` is a macro found in "types.h" that spits out tons of spurious (yet discarded and without side-effects) type casting operations that somehow overwhelm the automatic inlining score of the function containing it, stopping unwanted function inlining.  It has a handful of uses across the codebase, and they always indicate a fakematch (as nice as the code may appear).  As we are forced to improve the accuracy of our decompiled code over the course of DLL decompilation, let us record the times we were able to remove a `FORCE_DONT_INLINE` hack.

- [Solve `FORCE_DONT_INLINE` meme in `GeneratorCache::dump`](https://github.com/projectPiki/pikmin/commit/b1eb98d96d144b576228ca5433ad2f871e53f6e3)
