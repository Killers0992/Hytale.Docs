# server/core/event/events/ecs/DropItemEvent.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/event/events/ecs/DropItemEvent.java`

## Types

### class `DropItemEvent`

```java
public class DropItemEvent extends CancellableEcsEvent /* */
```

#### Fields

- `int inventorySectionId`  
  _final_
- `ItemStack itemStack`  
  _private_
- `short slotId`  
  _final_
- `float throwSpeed`  
  _private_

#### Methods / Constructors

- **method** `public Drop(@Nonnull ItemStack itemStack, float throwSpeed)`
- **method** `int getInventorySectionId()`  
  _public_
- **method** `ItemStack getItemStack()`  
  _public_
- **method** `short getSlotId()`  
  _public_
- **method** `float getThrowSpeed()`  
  _public_
- **method** `public PlayerRequest(int inventorySectionId, short slotId)`
- **method** `void setItemStack(@Nonnull ItemStack itemStack)`  
  _public_
- **method** `void setThrowSpeed(float throwSpeed)`  
  _public_

### class `PlayerRequest`

```java
final class PlayerRequest extends DropItemEvent /* */
```

#### Fields

- `int inventorySectionId`  
  _final_
- `short slotId`  
  _final_

#### Methods / Constructors

- **method** `int getInventorySectionId()`  
  _public_
- **method** `short getSlotId()`  
  _public_
- **method** `public PlayerRequest(int inventorySectionId, short slotId)`

### class `Drop`

```java
final class Drop extends DropItemEvent /* */
```

#### Fields

- `ItemStack itemStack`  
  _private_
- `float throwSpeed`  
  _private_

#### Methods / Constructors

- **method** `public Drop(@Nonnull ItemStack itemStack, float throwSpeed)`
- **method** `ItemStack getItemStack()`  
  _public_
- **method** `float getThrowSpeed()`  
  _public_
- **method** `void setItemStack(@Nonnull ItemStack itemStack)`  
  _public_
- **method** `void setThrowSpeed(float throwSpeed)`  
  _public_

