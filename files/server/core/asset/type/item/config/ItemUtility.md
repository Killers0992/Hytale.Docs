# server/core/asset/type/item/config/ItemUtility.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/asset/type/item/config/ItemUtility.java`

## Types

### class `ItemUtility`

```java
public class ItemUtility implements NetworkSerializable<ItemUtility>
```

#### Fields

- `BuilderCodec<ItemUtility> CODEC`  
  _final_
- `boolean compatible`  
  _protected_
- `ItemUtility DEFAULT`  
  _final_
- `int[] entityStatsToClear`  
  _protected_
- `String[] rawEntityStatsToClear`  
  _protected_
- `StaticModifier[]> rawStatModifiers`
- `Int2ObjectMap<StaticModifier[]> statModifiers`  
  _protected_
- `boolean usable`  
  _protected_

#### Methods / Constructors

- **ctor** `afterDecode(item -> { item.statModifiers = EntityStatsModule.resolveEntityStats(item.rawStatModifiers)`
- **ctor** `build()`
- **method** `int[] getEntityStatsToClear()`  
  _public_
- **method** `Int2ObjectMap<StaticModifier[]> getStatModifiers()`  
  _public_
- **method** `boolean isCompatible()`  
  _public_
- **method** `boolean isUsable()`  
  _public_
- **method** `new ItemUtility()`
- **ctor** `resolveEntityStats(item.rawEntityStatsToClear)`
- **method** `ItemUtility toPacket()`  
  _public_
- **method** `String toString()`  
  _public_

