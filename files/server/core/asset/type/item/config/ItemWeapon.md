# server/core/asset/type/item/config/ItemWeapon.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/asset/type/item/config/ItemWeapon.java`

## Types

### class `ItemWeapon`

```java
public class ItemWeapon implements NetworkSerializable<ItemWeapon> /* */
```

#### Fields

- `BuilderCodec<ItemWeapon> CODEC`  
  _final_
- `int[] entityStatsToClear`  
  _protected_
- `String[] rawEntityStatsToClear`  
  _protected_
- `StaticModifier[]> rawStatModifiers`
- `boolean renderDualWielded`  
  _protected_
- `Int2ObjectMap<StaticModifier[]> statModifiers`  
  _protected_

#### Methods / Constructors

- **ctor** `afterDecode(item -> { item.statModifiers = EntityStatsModule.resolveEntityStats(item.rawStatModifiers)`
- **ctor** `build()`
- **method** `int[] getEntityStatsToClear()`  
  _public_
- **method** `Int2ObjectMap<StaticModifier[]> getStatModifiers()`  
  _public_
- **ctor** `resolveEntityStats(item.rawEntityStatsToClear)`
- **method** `ItemWeapon toPacket()`  
  _public_
- **method** `String toString()`  
  _public_

