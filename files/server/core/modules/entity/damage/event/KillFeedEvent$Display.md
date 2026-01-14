# server/core/modules/entity/damage/event/KillFeedEvent$Display.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/entity/damage/event/KillFeedEvent$Display.java`

## Types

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

