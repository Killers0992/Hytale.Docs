# server/core/modules/entity/damage/event/KillFeedEvent.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/entity/damage/event/KillFeedEvent.java`

## Types

### class `KillFeedEvent`

```java
public class KillFeedEvent
```

#### Fields

- `List<PlayerRef> broadcastTargets`  
  _final_
- `Damage damage`  
  _final_
- `Damage damage`  
  _final_
- `Damage damage`  
  _final_
- `String icon`  
  _private_
- `Message message`  
  _private_
- `Message message`  
  _private_
- `Ref<EntityStore> targetRef`  
  _final_

#### Methods / Constructors

- **method** `public DecedentMessage(@Nonnull Damage damage)`
- **method** `public Display(@Nonnull Damage damage, @Nullable String icon, @Nonnull List<PlayerRef> broadcastTargets)`
- **method** `List<PlayerRef> getBroadcastTargets()`  
  _public_
- **method** `Damage getDamage()`  
  _public_
- **method** `Damage getDamage()`  
  _public_
- **method** `Damage getDamage()`  
  _public_
- **method** `String getIcon()`  
  _public_
- **method** `Message getMessage()`  
  _public_
- **method** `Message getMessage()`  
  _public_
- **method** `Ref<EntityStore> getTargetRef()`  
  _public_
- **method** `public KillerMessage(@Nonnull Damage damage, @Nonnull Ref<EntityStore> targetRef)`
- **method** `void setIcon(@Nullable String icon)`  
  _public_
- **method** `void setMessage(@Nullable Message message)`  
  _public_
- **method** `void setMessage(@Nullable Message message)`  
  _public_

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

### class `DecedentMessage`

```java
final class DecedentMessage extends CancellableEcsEvent /* */
```

#### Fields

- `Damage damage`  
  _final_
- `Message message`  
  _private_

#### Methods / Constructors

- **method** `public DecedentMessage(@Nonnull Damage damage)`
- **method** `Damage getDamage()`  
  _public_
- **method** `Message getMessage()`  
  _public_
- **method** `void setMessage(@Nullable Message message)`  
  _public_

### class `Display`

```java
final class Display extends CancellableEcsEvent /* */
```

#### Fields

- `List<PlayerRef> broadcastTargets`  
  _final_
- `Damage damage`  
  _final_
- `String icon`  
  _private_

#### Methods / Constructors

- **method** `public Display(@Nonnull Damage damage, @Nullable String icon, @Nonnull List<PlayerRef> broadcastTargets)`
- **method** `List<PlayerRef> getBroadcastTargets()`  
  _public_
- **method** `Damage getDamage()`  
  _public_
- **method** `String getIcon()`  
  _public_
- **method** `void setIcon(@Nullable String icon)`  
  _public_

