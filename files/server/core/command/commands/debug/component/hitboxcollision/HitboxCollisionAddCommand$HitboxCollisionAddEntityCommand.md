# server/core/command/commands/debug/component/hitboxcollision/HitboxCollisionAddCommand$HitboxCollisionAddEntityCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/command/commands/debug/component/hitboxcollision/HitboxCollisionAddCommand$HitboxCollisionAddEntityCommand.java`

## Types

### class `HitboxCollisionAddEntityCommand`

```java
public class HitboxCollisionAddEntityCommand extends AbstractWorldCommand /* */
```

#### Fields

- `EntityWrappedArg entityArg`  
  _final_
- `Ref<EntityStore> entityRef`
- `HitboxCollisionConfig hitboxCollisionConfig`
- `RequiredArg<HitboxCollisionConfig> hitboxCollisionConfigArg`  
  _final_
- `Message MESSAGE_COMMANDS_HIT_BOX_COLLISION_ADD_ALREADY_ADDED`  
  _final_
- `Message MESSAGE_COMMANDS_HIT_BOX_COLLISION_ADD_SUCCESS`  
  _final_

#### Methods / Constructors

- **method** `void execute(@Nonnull CommandContext context, @Nonnull World world, @Nonnull Store<EntityStore> store)`  
  _protected_
- **ctor** `get(context)`
- **method** `public HitboxCollisionAddEntityCommand()`
- **ctor** `sendMessage(HitboxCollisionAddCommand.MESSAGE_COMMANDS_ERRORS_TARGET_NOT_IN_WORLD)`
- **ctor** `sendMessage(MESSAGE_COMMANDS_HIT_BOX_COLLISION_ADD_ALREADY_ADDED)`
- **ctor** `sendMessage(MESSAGE_COMMANDS_HIT_BOX_COLLISION_ADD_SUCCESS)`
- **ctor** `super("entity", "server.commands.hitboxcollision.add.entity.desc")`
- **ctor** `translation("server.commands.hitboxcollision.add.alreadyAdded")`
- **ctor** `translation("server.commands.hitboxcollision.add.success")`
- **ctor** `withOptionalArg("entity", "server.commands.hitboxcollision.add.entity.desc", ArgTypes.ENTITY_ID)`

