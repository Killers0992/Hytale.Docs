# server/core/command/commands/debug/component/hitboxcollision/HitboxCollisionRemoveCommand$HitboxCollisionRemoveEntityCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/command/commands/debug/component/hitboxcollision/HitboxCollisionRemoveCommand$HitboxCollisionRemoveEntityCommand.java`

## Types

### class `HitboxCollisionRemoveEntityCommand`

```java
public class HitboxCollisionRemoveEntityCommand extends AbstractWorldCommand /* */
```

#### Fields

- `EntityWrappedArg entityArg`  
  _final_
- `Ref<EntityStore> entityRef`

#### Methods / Constructors

- **method** `void execute(@Nonnull CommandContext context, @Nonnull World world, @Nonnull Store<EntityStore> store)`  
  _protected_
- **method** `public HitboxCollisionRemoveEntityCommand()`
- **ctor** `sendMessage(HitboxCollisionRemoveCommand.MESSAGE_COMMANDS_ERRORS_TARGET_NOT_IN_WORLD)`
- **ctor** `super("entity", "server.commands.hitboxcollision.remove.entity.desc")`
- **ctor** `withRequiredArg("entity", "server.commands.hitboxcollision.remove.entity.desc", ArgTypes.ENTITY_ID)`

