# server/core/modules/entity/damage/event/KillFeedEvent$KillerMessage.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/entity/damage/event/KillFeedEvent$KillerMessage.java`

## Types

### class `KillerMessage`

```java
final class KillerMessage extends CancellableEcsEvent /* */
```

#### Fields

- `Damage damage`  
  _final_
- `Message message`  
  _private_
- `Ref<EntityStore> targetRef`  
  _final_

#### Methods / Constructors

- **method** `Damage getDamage()`  
  _public_
- **method** `Message getMessage()`  
  _public_
- **method** `Ref<EntityStore> getTargetRef()`  
  _public_
- **method** `public KillerMessage(@Nonnull Damage damage, @Nonnull Ref<EntityStore> targetRef)`
- **method** `void setMessage(@Nullable Message message)`  
  _public_

