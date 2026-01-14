# builtin/adventure/objectives/config/worldlocationproviders/CheckTagWorldHeightRadiusProvider.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/adventure/objectives/config/worldlocationproviders/CheckTagWorldHeightRadiusProvider.java`

## Types

### class `CheckTagWorldHeightRadiusProvider`

```java
public class CheckTagWorldHeightRadiusProvider extends WorldLocationProvider /* */
```

#### Fields

- `int blockId`
- `String blockTag`
- `String blockTag`
- `String[] blockTags`  
  _protected_
- `int[] blockTagsIndexes`  
  _private_
- `int blockX`
- `int blockY`
- `int blockZ`
- `WorldChunk chunk`
- `BuilderCodec<CheckTagWorldHeightRadiusProvider> CODEC`  
  _final_
- `return false`
- `return false`
- `int i`
- `int i`
- `int i`
- `SpiralIterator iterator`
- `return null`
- `long pos`
- `int radius`  
  _protected_
- `int result`
- `return result`
- `CheckTagWorldHeightRadiusProvider that`
- `return true`

#### Methods / Constructors

- **ctor** `build()`
- **method** `public CheckTagWorldHeightRadiusProvider(@Nonnull String[] blockTags, int radius)`
- **method** `protected CheckTagWorldHeightRadiusProvider()`
- **method** `boolean equals(@Nullable Object o)`  
  _public_
- **ctor** `for(int i = 0; i < checkTagWorldHeightRadiusCondition.blockTags.length; i++)`
- **ctor** `for(int i = 0; i < blockTags.length; i++)`
- **ctor** `for(int i = 0; i < this.blockTagsIndexes.length; i++)`
- **ctor** `getBlock(blockX, blockY, blockZ)`
- **ctor** `getHeight(blockX, blockZ)`
- **ctor** `getOrCreateTagIndex(blockTag)`
- **ctor** `getOrCreateTagIndex(blockTag)`
- **method** `int hashCode()`  
  _public_
- **ctor** `next()`
- **method** `Vector3i runCondition(@Nonnull World world, @Nonnull Vector3i position)`  
  _public_
- **method** `new SpiralIterator(position.x, position.z, this.radius)`
- **method** `String toString()`  
  _public_
- **ctor** `toString()`
- **ctor** `unpackLeft(pos)`
- **ctor** `unpackRight(pos)`
- **method** `new Vector3i(blockX, blockY + 1, blockZ)`

