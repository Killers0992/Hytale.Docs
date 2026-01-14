# server/core/asset/type/blocktype/config/SoftBlockDropType.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/asset/type/blocktype/config/SoftBlockDropType.java`

## Types

### class `SoftBlockDropType`

```java
public class SoftBlockDropType implements NetworkSerializable<SoftBlock> /* */
```

#### Fields

- `BuilderCodec<SoftBlockDropType> CODEC`  
  _final_
- `String dropListId`  
  _protected_
- `boolean isWeaponBreakable`  
  _protected_
- `String itemId`  
  _protected_
- `SoftBlock packet`
- `return packet`

#### Methods / Constructors

- **ctor** `build()`
- **method** `String getDropListId()`  
  _public_
- **method** `String getItemId()`  
  _public_
- **method** `boolean isWeaponBreakable()`  
  _public_
- **method** `new SoftBlock()`
- **method** `public SoftBlockDropType(String itemId, String dropListId, boolean isWeaponBreakable)`
- **method** `new SoftBlockDropType(null, null, this.isWeaponBreakable)`
- **method** `protected SoftBlockDropType()`
- **method** `SoftBlock toPacket()`  
  _public_
- **ctor** `toString()`
- **method** `String toString()`  
  _public_
- **method** `SoftBlockDropType withoutDrops()`  
  _public_

