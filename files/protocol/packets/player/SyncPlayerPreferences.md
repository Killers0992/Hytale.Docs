# protocol/packets/player/SyncPlayerPreferences.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/player/SyncPlayerPreferences.java`

## Types

### class `SyncPlayerPreferences`

```java
public class SyncPlayerPreferences implements Packet /* */
```

#### Fields

- `boolean allowNPCDetection`  
  _public_
- `PickupLocation armorItemsPreferredPickupLocation`  
  _public_
- `SyncPlayerPreferences copy`
- `return copy`
- `return false`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `boolean IS_COMPRESSED`  
  _final_
- `int MAX_SIZE`  
  _final_
- `PickupLocation miscItemsPreferredPickupLocation`  
  _public_
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `SyncPlayerPreferences obj`
- `return obj`
- `SyncPlayerPreferences other`
- `int PACKET_ID`  
  _final_
- `boolean respondToHit`  
  _public_
- `boolean showEntityMarkers`  
  _public_
- `PickupLocation solidBlockItemsPreferredPickupLocation`  
  _public_
- `return true`
- `PickupLocation usableItemsItemsPreferredPickupLocation`  
  _public_
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_
- `PickupLocation weaponAndToolItemsPreferredPickupLocation`  
  _public_

#### Methods / Constructors

- **method** `SyncPlayerPreferences clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `SyncPlayerPreferences deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 8 bytes")`
- **method** `int getId()`  
  _public_
- **method** `int hashCode()`  
  _public_
- **ctor** `if(obj instanceof SyncPlayerPreferences)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **method** `public SyncPlayerPreferences(boolean showEntityMarkers, @Nonnull PickupLocation armorItemsPreferredPickupLocation, @Nonnull PickupLocation weaponAndToolItemsPreferredPickupLocation, @Nonnull PickupLocation usableItemsItemsPreferredPickupLocation, @Nonnull PickupLocation solidBlockItemsPreferredPickupLocation, @Nonnull PickupLocation miscItemsPreferredPickupLocation, boolean allowNPCDetection, boolean respondToHit)`
- **method** `public SyncPlayerPreferences(@Nonnull SyncPlayerPreferences other)`
- **method** `new SyncPlayerPreferences()`
- **method** `new SyncPlayerPreferences()`
- **method** `public SyncPlayerPreferences()`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeByte(this.showEntityMarkers ? 1 : 0)`
- **ctor** `writeByte(this.allowNPCDetection ? 1 : 0)`
- **ctor** `writeByte(this.respondToHit ? 1 : 0)`

