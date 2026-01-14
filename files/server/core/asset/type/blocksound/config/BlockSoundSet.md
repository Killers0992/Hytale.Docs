# server/core/asset/type/blocksound/config/BlockSoundSet.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/asset/type/blocksound/config/BlockSoundSet.java`

## Types

### class `BlockSoundSet`

```java
public class BlockSoundSet implements JsonAssetWithMap<String, IndexedLookupTableAssetMap<String, BlockSoundSet>>, NetworkSerializable<BlockSoundSet>
```

#### Fields

- `BlockSoundSet>> ASSET_STORE`
- `return ASSET_STORE`
- `BlockSoundSet cached`
- `return cached`
- `SoftReference<BlockSoundSet> cachedPacket`  
  _private_
- `BlockSoundSet> CODEC`
- `AssetExtraInfo.Data data`  
  _protected_
- `FloatRange DEFAULT_MOVE_IN_REPEAT_RANGE`  
  _final_
- `String EMPTY`  
  _final_
- `BlockSoundSet EMPTY_BLOCK_SOUND_SET`  
  _final_
- `int EMPTY_ID`  
  _final_
- `String id`  
  _protected_
- `FloatRange moveInRepeatRange`  
  _protected_
- `BlockSoundSet packet`
- `return packet`
- `String> soundEventIds`
- `Object2IntMap<BlockSoundEvent> soundEventIndices`  
  _transient_
- `ValidatorCache<String> VALIDATOR_CACHE`  
  _final_

#### Methods / Constructors

- **method** `new BlockSoundSet("EMPTY")`
- **method** `public BlockSoundSet(String id, Map<BlockSoundEvent, String> soundEventIds)`
- **method** `public BlockSoundSet(String id)`
- **method** `new BlockSoundSet()`
- **method** `protected BlockSoundSet()`
- **ctor** `build()`
- **ctor** `emptyMap()`
- **ctor** `emptyMap()`
- **method** `new FloatRange(0.5F, 1.5F)`
- **ctor** `get()`
- **method** `BlockSoundSet> getAssetMap()`
- **ctor** `getAssetMap()`
- **method** `BlockSoundSet>> getAssetStore()`
- **ctor** `getAssetStore(BlockSoundSet.class)`
- **method** `String getId()`  
  _public_
- **method** `FloatRange getMoveInRepeatRange()`  
  _public_
- **method** `String> getSoundEventIds()`
- **method** `Object2IntMap<BlockSoundEvent> getSoundEventIndices()`  
  _public_
- **method** `new Object2IntOpenHashMap()`
- **method** `void processConfig()`  
  _protected_
- **method** `BlockSoundSet toPacket()`  
  _public_
- **method** `String toString()`  
  _public_

