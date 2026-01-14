# server/core/modules/entityui/asset/EntityUIComponent.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/entityui/asset/EntityUIComponent.java`

## Types

### class `EntityUIComponent`

```java
abstract class EntityUIComponent implements JsonAssetWithMap<String, IndexedLookupTableAssetMap<String, EntityUIComponent>>, NetworkSerializable<EntityUIComponent>
```

#### Fields

- `BuilderCodec<EntityUIComponent> ABSTRACT_CODEC`  
  _final_
- `EntityUIComponent>> ASSET_STORE`
- `return ASSET_STORE`
- `EntityUIComponent cached`
- `return cached`
- `SoftReference<EntityUIComponent> cachedPacket`  
  _transient_
- `EntityUIComponent> CODEC`
- `AssetExtraInfo.Data data`  
  _protected_
- `Vector2f hitboxOffset`  
  _private_
- `String id`  
  _protected_
- `EntityUIComponent packet`
- `return packet`
- `EntityUIComponent packet`
- `return packet`
- `EntityUIComponent packet`
- `return packet`

#### Methods / Constructors

- **ctor** `build()`
- **method** `new EntityUIComponent()`
- **ctor** `generatePacket()`
- **method** `EntityUIComponent generatePacket()`  
  _protected_
- **method** `EntityUIComponent generatePacket()`  
  _protected_
- **ctor** `generatePacket()`
- **ctor** `get()`
- **method** `EntityUIComponent> getAssetMap()`
- **ctor** `getAssetMap()`
- **method** `EntityUIComponent>> getAssetStore()`
- **ctor** `getAssetStore(EntityUIComponent.class)`
- **method** `String getId()`  
  _public_
- **method** `EntityUIComponent getUnknownFor(String id)`  
  _static_
- **method** `EntityUIComponent toPacket()`  
  _final_
- **method** `String toString()`  
  _public_
- **method** `new Unknown(id)`
- **method** `public Unknown(String id)`
- **method** `new Vector2f(0.0F, 0.0F)`

### class `Unknown`

```java
static class Unknown extends EntityUIComponent /* */
```

#### Fields

- `EntityUIComponent packet`
- `return packet`

#### Methods / Constructors

- **method** `EntityUIComponent generatePacket()`  
  _protected_
- **ctor** `generatePacket()`
- **method** `public Unknown(String id)`

