# server/worldgen/prefab/BlockPlacementMask.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/worldgen/prefab/BlockPlacementMask.java`

## Types

### class `BlockPlacementMask`

```java
public class BlockPlacementMask implements BlockMaskCondition /* */
```

#### Fields

- `ResolvedBlockArray blocks`  
  _private_
- `IMask DEFAULT_MASK`  
  _final_
- `IMask defaultMask`  
  _private_
- `instanceof DefaultMask`
- `BlockPlacementMask.IEntry[] entries`  
  _final_
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `IMask mask`
- `Mask mask`
- `boolean replace`  
  _final_
- `boolean replace`  
  _private_
- `int result`
- `return result`
- `int result`
- `return result`
- `Long2ObjectMap<Mask> specificMasks`  
  _private_
- `BlockPlacementMask that`
- `WildcardEntry that`
- `BlockArrayEntry that`
- `return true`
- `return true`
- `return true`
- `return true`
- `return true`

#### Methods / Constructors

- **ctor** `contains(current, fluid)`
- **method** `new DefaultMask()`
- **method** `boolean equals(@Nullable Object o)`  
  _public_
- **ctor** `equals(this.specificMasks, that.specificMasks)`
- **method** `boolean equals(@Nullable Object o)`  
  _public_
- **method** `boolean equals(Object o)`  
  _public_
- **method** `boolean equals(@Nullable Object o)`  
  _public_
- **method** `boolean equals(@Nullable Object o)`  
  _public_
- **ctor** `equals(that.blocks)`
- **method** `boolean eval(int currentBlock, int currentFluid, @Nonnull BlockFluidEntry entry)`  
  _public_
- **ctor** `for(BlockPlacementMask.IEntry entry : this.entries)`
- **method** `int hashCode()`  
  _public_
- **ctor** `hashCode()`
- **method** `int hashCode()`  
  _public_
- **method** `int hashCode()`  
  _public_
- **method** `int hashCode()`  
  _public_
- **method** `int hashCode()`  
  _public_
- **ctor** `hashCode()`
- **ctor** `if(mask == null)`
- **method** `public Mask(BlockPlacementMask.IEntry[] entries)`
- **ctor** `return(block == 0 && fluid == 0)`
- **ctor** `return(this.replace == that.replace)`
- **method** `void set(IMask defaultMask, Long2ObjectMap<Mask> specificMasks)`  
  _public_
- **method** `void set(ResolvedBlockArray blocks, boolean replace)`  
  _public_
- **method** `boolean shouldHandle(int block, int fluid)`  
  _public_
- **method** `boolean shouldHandle(int current, int fluid)`  
  _public_
- **method** `boolean shouldHandle(int param1Int1, int param1Int2)`
- **ctor** `shouldReplace(currentBlock, currentFluid)`
- **method** `boolean shouldReplace(int current, int fluid)`  
  _public_
- **ctor** `shouldReplace()`
- **method** `boolean shouldReplace(int block, int fluid)`  
  _public_
- **method** `boolean shouldReplace()`  
  _public_
- **method** `boolean shouldReplace()`  
  _public_
- **method** `boolean shouldReplace(int param1Int1, int param1Int2)`
- **method** `boolean shouldReplace()`
- **method** `String toString()`  
  _public_
- **method** `String toString()`  
  _public_
- **method** `String toString()`  
  _public_
- **method** `String toString()`  
  _public_
- **method** `String toString()`  
  _public_
- **method** `public WildcardEntry(boolean replace)`

### class `Mask`

```java
static class Mask implements IMask /* */
```

#### Fields

- `BlockPlacementMask.IEntry[] entries`  
  _final_
- `return false`
- `return false`
- `Mask mask`
- `return true`

#### Methods / Constructors

- **method** `boolean equals(@Nullable Object o)`  
  _public_
- **ctor** `for(BlockPlacementMask.IEntry entry : this.entries)`
- **method** `int hashCode()`  
  _public_
- **method** `public Mask(BlockPlacementMask.IEntry[] entries)`
- **method** `boolean shouldReplace(int current, int fluid)`  
  _public_
- **ctor** `shouldReplace()`
- **method** `String toString()`  
  _public_

### class `DefaultMask`

```java
static class DefaultMask implements IMask /* */
```

#### Fields

- `instanceof DefaultMask`

#### Methods / Constructors

- **method** `boolean equals(Object o)`  
  _public_
- **method** `int hashCode()`  
  _public_
- **ctor** `return(block == 0 && fluid == 0)`
- **method** `boolean shouldReplace(int block, int fluid)`  
  _public_
- **method** `String toString()`  
  _public_

### class `WildcardEntry`

```java
static class WildcardEntry implements IEntry /* */
```

#### Fields

- `return false`
- `boolean replace`  
  _final_
- `WildcardEntry that`
- `return true`
- `return true`

#### Methods / Constructors

- **method** `boolean equals(@Nullable Object o)`  
  _public_
- **method** `int hashCode()`  
  _public_
- **ctor** `return(this.replace == that.replace)`
- **method** `boolean shouldHandle(int block, int fluid)`  
  _public_
- **method** `boolean shouldReplace()`  
  _public_
- **method** `String toString()`  
  _public_
- **method** `public WildcardEntry(boolean replace)`

### class `BlockArrayEntry`

```java
static class BlockArrayEntry implements IEntry /* */
```

#### Fields

- `ResolvedBlockArray blocks`  
  _private_
- `return false`
- `return false`
- `boolean replace`  
  _private_
- `int result`
- `return result`
- `BlockArrayEntry that`
- `return true`

#### Methods / Constructors

- **ctor** `contains(current, fluid)`
- **method** `boolean equals(@Nullable Object o)`  
  _public_
- **ctor** `equals(that.blocks)`
- **method** `int hashCode()`  
  _public_
- **ctor** `hashCode()`
- **method** `void set(ResolvedBlockArray blocks, boolean replace)`  
  _public_
- **method** `boolean shouldHandle(int current, int fluid)`  
  _public_
- **method** `boolean shouldReplace()`  
  _public_
- **method** `String toString()`  
  _public_

### interface `IMask`

```java
static interface IMask
```

#### Methods / Constructors

- **method** `boolean shouldReplace(int param1Int1, int param1Int2)`

### interface `IEntry`

```java
static interface IEntry
```

#### Methods / Constructors

- **method** `boolean shouldHandle(int param1Int1, int param1Int2)`
- **method** `boolean shouldReplace()`

