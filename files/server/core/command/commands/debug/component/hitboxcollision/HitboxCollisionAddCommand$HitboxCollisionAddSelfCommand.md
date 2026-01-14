# server/core/command/commands/debug/component/hitboxcollision/HitboxCollisionAddCommand$HitboxCollisionAddSelfCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/command/commands/debug/component/hitboxcollision/HitboxCollisionAddCommand$HitboxCollisionAddSelfCommand.java`

## Types

### class `HitboxCollisionAddSelfCommand`

```java
public class HitboxCollisionAddSelfCommand extends AbstractTargetPlayerCommand /* */
```

#### Fields

- `HitboxCollisionConfig hitboxCollisionConfig`
- `RequiredArg<HitboxCollisionConfig> hitboxCollisionConfigArg`  
  _final_
- `Message MESSAGE_COMMANDS_HIT_BOX_COLLISION_ADD_ALREADY_ADDED`  
  _final_
- `Message MESSAGE_COMMANDS_HIT_BOX_COLLISION_ADD_SUCCESS`  
  _final_

#### Methods / Constructors

- **method** `void execute(@Nonnull CommandContext context, @Nullable Ref<EntityStore> sourceRef, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world, @Nonnull Store<EntityStore> store)`  
  _protected_
- **ctor** `get(context)`
- **method** `public HitboxCollisionAddSelfCommand()`
- **ctor** `sendMessage(MESSAGE_COMMANDS_HIT_BOX_COLLISION_ADD_ALREADY_ADDED)`
- **ctor** `sendMessage(MESSAGE_COMMANDS_HIT_BOX_COLLISION_ADD_SUCCESS)`
- **ctor** `super("self", "server.commands.hitboxcollision.add.self.desc")`
- **ctor** `translation("server.commands.hitboxcollision.add.alreadyAdded")`
- **ctor** `translation("server.commands.hitboxcollision.add.success")`

