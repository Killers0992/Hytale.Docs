# server/worldgen/loader/prefab/BlockPlacementMaskRegistry.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/worldgen/loader/prefab/BlockPlacementMaskRegistry.java`

## Types

### class `BlockPlacementMaskRegistry`

```java
public class BlockPlacementMaskRegistry extends FileMaskCache<BlockPlacementMask> /* */
```

#### Fields

- `BlockPlacementMask.BlockArrayEntry> entries`
- `BlockPlacementMask.BlockArrayEntry entry`
- `return entry`
- `BlockPlacementMask mask`
- `return mask`
- `BlockPlacementMask> masks`
- `BlockPlacementMask old`
- `return old`
- `BlockPlacementMask.BlockArrayEntry old`
- `return old`
- `BlockPlacementMask.BlockArrayEntry tempEntry`  
  _private_
- `BlockPlacementMask tempMask`  
  _private_

#### Methods / Constructors

- **ctor** `BlockArrayEntry()`
- **ctor** `BlockArrayEntry()`
- **method** `new BlockPlacementMask()`
- **method** `new BlockPlacementMask()`
- **ctor** `putIfAbsent(mask, mask)`
- **ctor** `putIfAbsent(entry, entry)`
- **method** `BlockPlacementMask.BlockArrayEntry retainOrAllocateEntry(ResolvedBlockArray blocks, boolean replace)`  
  _public_
- **method** `BlockPlacementMask retainOrAllocateMask(BlockPlacementMask.IMask defaultMask, Long2ObjectMap<BlockPlacementMask.Mask> specificMasks)`  
  _public_
- **ctor** `set(defaultMask, specificMasks)`
- **ctor** `set(blocks, replace)`

