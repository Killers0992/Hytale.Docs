# server/core/modules/entity/damage/Damage$CommandSource.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/entity/damage/Damage$CommandSource.java`

## Types

### class `CommandSource`

```java
public class CommandSource implements Damage.Source /* */
```

#### Fields

- `String COMMAND_NAME_UNKNOWN`  
  _final_
- `String commandName`  
  _final_
- `CommandSender commandSender`  
  _final_

#### Methods / Constructors

- **method** `public CommandSource(@Nonnull CommandSender commandSender, @Nonnull AbstractCommand cmd)`
- **method** `public CommandSource(@Nonnull CommandSender commandSender, @Nullable String commandName)`
- **method** `Message getDeathMessage(@Nonnull Damage info, @Nonnull Ref<EntityStore> targetRef, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _public_

