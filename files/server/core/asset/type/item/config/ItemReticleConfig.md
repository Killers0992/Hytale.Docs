# server/core/asset/type/item/config/ItemReticleConfig.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/asset/type/item/config/ItemReticleConfig.java`

## Types

### class `ItemReticleConfig`

```java
public class ItemReticleConfig implements JsonAssetWithMap<String, IndexedLookupTableAssetMap<String, ItemReticleConfig>>, NetworkSerializable<ItemReticleConfig> /* */
```

#### Fields

- `ItemReticleConfig>> ASSET_STORE`
- `return ASSET_STORE`
- `String[] base`  
  _protected_
- `ItemReticleConfig cached`
- `return cached`
- `SoftReference<ItemReticleConfig> cachedPacket`  
  _private_
- `ItemReticle> clientEvents`
- `ItemReticleConfig> CODEC`
- `BuilderCodec<ItemReticle> CODEC`  
  _final_
- `BuilderCodec<ItemReticleWithDuration> CODEC`  
  _final_
- `AssetExtraInfo.Data data`  
  _protected_
- `ItemReticleConfig DEFAULT`  
  _final_
- `String DEFAULT_ID`  
  _final_
- `int DEFAULT_INDEX`  
  _final_
- `float duration`  
  _protected_
- `Int2ObjectMap.Entry<ItemReticleWithDuration> event`
- `boolean hideBase`  
  _protected_
- `String id`  
  _protected_
- `Int2ObjectMap<ItemReticleWithDuration> indexedServerEvents`  
  _protected_
- `ObjectIterator<Int2ObjectMap.Entry<ItemReticleWithDuration>> objectIterator`
- `ItemReticleConfig packet`
- `return packet`
- `com.hypixel.hytale.protocol.ItemReticle packet`
- `return packet`
- `com.hypixel.hytale.protocol.ItemReticle packet`
- `return packet`
- `String[] parts`  
  _protected_
- `ItemReticleWithDuration> serverEvents`
- `ValidatorCache<String> VALIDATOR_CACHE`  
  _final_

#### Methods / Constructors

- **ctor** `build()`
- **ctor** `build()`
- **ctor** `build()`
- **ctor** `get()`
- **method** `ItemReticleConfig> getAssetMap()`
- **ctor** `getAssetMap()`
- **method** `ItemReticleConfig>> getAssetStore()`
- **ctor** `getAssetStore(ItemReticleConfig.class)`
- **method** `String getId()`  
  _public_
- **ctor** `hasNext()`
- **ctor** `if(this.indexedServerEvents != null)`
- **ctor** `if(this.clientEvents != null)`
- **method** `new Int2ObjectOpenHashMap()`
- **method** `new Int2ObjectOpenHashMap()`
- **method** `public ItemReticle(boolean hideBase, String[] parts)`
- **method** `public ItemReticle()`
- **ctor** `ItemReticle()`
- **ctor** `ItemReticle()`
- **method** `protected ItemReticleConfig()`
- **method** `public ItemReticleConfig(String id)`
- **method** `new ItemReticleConfig()`
- **method** `public ItemReticleWithDuration(boolean hideBase, String[] parts, float duration)`
- **method** `public ItemReticleWithDuration()`
- **ctor** `iterator()`
- **ctor** `next()`
- **method** `void processConfig()`  
  _protected_
- **method** `ItemReticleConfig toPacket()`  
  _public_
- **method** `com.hypixel.hytale.protocol.ItemReticle toPacket()`  
  _public_
- **method** `com.hypixel.hytale.protocol.ItemReticle toPacket()`  
  _public_
- **method** `String toString()`  
  _public_
- **method** `String toString()`  
  _public_
- **method** `String toString()`  
  _public_
- **ctor** `toString()`

### class `ItemReticle`

```java
static class ItemReticle implements NetworkSerializable<com.hypixel.hytale.protocol.ItemReticle> /* */
```

#### Fields

- `BuilderCodec<ItemReticle> CODEC`  
  _final_
- `boolean hideBase`  
  _protected_
- `com.hypixel.hytale.protocol.ItemReticle packet`
- `return packet`
- `String[] parts`  
  _protected_

#### Methods / Constructors

- **ctor** `build()`
- **method** `public ItemReticle(boolean hideBase, String[] parts)`
- **method** `public ItemReticle()`
- **ctor** `ItemReticle()`
- **method** `com.hypixel.hytale.protocol.ItemReticle toPacket()`  
  _public_
- **method** `String toString()`  
  _public_

### class `ItemReticleWithDuration`

```java
static class ItemReticleWithDuration extends ItemReticle /* */
```

#### Fields

- `BuilderCodec<ItemReticleWithDuration> CODEC`  
  _final_
- `float duration`  
  _protected_
- `com.hypixel.hytale.protocol.ItemReticle packet`
- `return packet`

#### Methods / Constructors

- **ctor** `build()`
- **ctor** `ItemReticle()`
- **method** `public ItemReticleWithDuration(boolean hideBase, String[] parts, float duration)`
- **method** `public ItemReticleWithDuration()`
- **method** `com.hypixel.hytale.protocol.ItemReticle toPacket()`  
  _public_
- **method** `String toString()`  
  _public_
- **ctor** `toString()`

