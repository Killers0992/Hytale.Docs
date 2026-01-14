# server/core/asset/type/blocktype/config/bench/Bench.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/asset/type/blocktype/config/bench/Bench.java`

## Types

### class `Bench`

```java
abstract class Bench implements NetworkSerializable<Bench> /* */
```

#### Fields

- `BuilderCodec<Bench> BASE_CODEC`  
  _final_
- `Bench bench`
- `RootInteraction> BENCH_INTERACTIONS`
- `BenchSlot benchSlot`
- `String benchUpgradeCompletedSoundEventId`  
  _protected_
- `int benchUpgradeCompletedSoundEventIndex`  
  _transient_
- `String benchUpgradeSoundEventId`  
  _protected_
- `int benchUpgradeSoundEventIndex`  
  _transient_
- `Bench> CODEC`
- `BuilderCodec<BenchSlot> CODEC`  
  _final_
- `String completedSoundEventId`  
  _protected_
- `int completedSoundEventIndex`  
  _transient_
- `BenchTierLevel currentTierLevel`
- `String descriptiveLabel`  
  _protected_
- `String failedSoundEventId`  
  _protected_
- `int failedSoundEventIndex`  
  _transient_
- `return false`
- `return false`
- `int i`
- `String icon`  
  _protected_
- `String id`  
  _protected_
- `String localCloseSoundEventId`  
  _protected_
- `int localCloseSoundEventIndex`  
  _transient_
- `String localOpenSoundEventId`  
  _protected_
- `int localOpenSoundEventIndex`  
  _transient_
- `return null`
- `return null`
- `Bench packet`
- `return packet`
- `BenchTierLevel[] tierLevels`  
  _protected_
- `return true`
- `BenchType type`  
  _protected_

#### Methods / Constructors

- **method** `new Bench()`
- **ctor** `build()`
- **ctor** `build()`
- **method** `boolean equals(Object o)`  
  _public_
- **method** `boolean equals(@Nullable Object o)`  
  _public_
- **ctor** `for(int i = 0; i < this.tierLevels.length; i++)`
- **ctor** `get(this.type)`
- **method** `String getBenchUpgradeCompletedSoundEventId()`  
  _public_
- **method** `int getBenchUpgradeCompletedSoundEventIndex()`  
  _public_
- **method** `String getBenchUpgradeSoundEventId()`  
  _public_
- **method** `int getBenchUpgradeSoundEventIndex()`  
  _public_
- **method** `String getCompletedSoundEventId()`  
  _public_
- **method** `int getCompletedSoundEventIndex()`  
  _public_
- **method** `String getDescriptiveLabel()`  
  _public_
- **method** `String getFailedSoundEventId()`  
  _public_
- **method** `int getFailedSoundEventIndex()`  
  _public_
- **method** `String getIcon()`  
  _public_
- **method** `String getId()`  
  _public_
- **ctor** `getIndex(bench.localOpenSoundEventId)`
- **ctor** `getIndex(bench.localCloseSoundEventId)`
- **ctor** `getIndex(bench.completedSoundEventId)`
- **ctor** `getIndex(bench.benchUpgradeSoundEventId)`
- **ctor** `getIndex(bench.benchUpgradeCompletedSoundEventId)`
- **ctor** `getIndex(bench.failedSoundEventId)`
- **method** `String getLocalCloseSoundEventId()`  
  _public_
- **method** `int getLocalCloseSoundEventIndex()`  
  _public_
- **method** `String getLocalOpenSoundEventId()`  
  _public_
- **method** `int getLocalOpenSoundEventIndex()`  
  _public_
- **method** `RootInteraction getRootInteraction()`  
  _public_
- **method** `BenchTierLevel getTierLevel(int tierLevel)`  
  _public_
- **ctor** `getTierLevel(tierLevel)`
- **method** `BenchType getType()`  
  _public_
- **method** `BenchUpgradeRequirement getUpgradeRequirement(int tierLevel)`  
  _public_
- **method** `int hashCode()`  
  _public_
- **method** `int hashCode()`  
  _public_
- **ctor** `if(this.tierLevels != null && this.tierLevels.length > 0)`
- **ctor** `put(benchType, interaction)`
- **method** `void registerRootInteraction(BenchType benchType, RootInteraction interaction)`  
  _static_
- **method** `Bench toPacket()`  
  _public_
- **ctor** `toPacket()`
- **method** `String toString()`  
  _public_
- **method** `String toString()`  
  _public_

### class `BenchSlot`

```java
static class BenchSlot
```

#### Fields

- `BenchSlot benchSlot`
- `BuilderCodec<BenchSlot> CODEC`  
  _final_
- `return false`
- `String icon`  
  _protected_
- `return true`

#### Methods / Constructors

- **ctor** `build()`
- **method** `boolean equals(@Nullable Object o)`  
  _public_
- **method** `String getIcon()`  
  _public_
- **method** `int hashCode()`  
  _public_
- **method** `String toString()`  
  _public_

