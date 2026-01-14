# builtin/adventure/objectives/config/worldlocationproviders/LookBlocksBelowProvider.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/adventure/objectives/config/worldlocationproviders/LookBlocksBelowProvider.java`

## Types

### class `LookBlocksBelowProvider`

```java
public class LookBlocksBelowProvider extends WorldLocationProvider /* */
```

#### Fields

- `int baseY`
- `String blockStateKey`
- `String blockTag`
- `String blockTag`
- `int blockTagId`
- `String[] blockTags`  
  _protected_
- `int[] blockTagsIndexes`  
  _private_
- `BuilderCodec<LookBlocksBelowProvider> CODEC`  
  _final_
- `int count`  
  _protected_
- `int currentCount`
- `return false`
- `return false`
- `return false`
- `return false`
- `boolean found`
- `int i`
- `int i`
- `int i`
- `int maxRange`  
  _protected_
- `int minRange`  
  _protected_
- `Vector3i newPosition`
- `int result`
- `return result`
- `LookBlocksBelowProvider that`
- `return true`
- `WorldChunk worldChunk`
- `int x`
- `int y`
- `int z`

#### Methods / Constructors

- **ctor** `build()`
- **ctor** `clone()`
- **method** `boolean equals(@Nullable Object o)`  
  _public_
- **ctor** `for(int i = 0; i < lookBlocksBelowCondition.blockTags.length; i++)`
- **ctor** `for(int i = 0; i < blockTags.length; i++)`
- **ctor** `for(int i = 0; i < this.blockTagsIndexes.length;)`
- **ctor** `getId()`
- **ctor** `getOrCreateTagIndex(blockTag)`
- **ctor** `getOrCreateTagIndex(blockTag)`
- **method** `int hashCode()`  
  _public_
- **method** `public LookBlocksBelowProvider(@Nonnull String[] blockTags, int count, int minRange, int maxRange)`
- **method** `protected LookBlocksBelowProvider()`
- **method** `Vector3i runCondition(@Nonnull World world, @Nonnull Vector3i position)`  
  _public_
- **method** `String toString()`  
  _public_
- **ctor** `toString()`
- **ctor** `while(y >= this.minRange && baseY - y <= this.maxRange)`

