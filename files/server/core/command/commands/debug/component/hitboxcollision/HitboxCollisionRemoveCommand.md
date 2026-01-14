# server/core/command/commands/debug/component/hitboxcollision/HitboxCollisionRemoveCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/command/commands/debug/component/hitboxcollision/HitboxCollisionRemoveCommand.java`

## Types

### class `HitboxCollisionRemoveCommand`

```java
public class HitboxCollisionRemoveCommand extends AbstractCommandCollection /* */
```

#### Fields

- `EntityWrappedArg entityArg`  
  _final_
- `Ref<EntityStore> entityRef`
- `Message MESSAGE_COMMANDS_ERRORS_TARGET_NOT_IN_WORLD`  
  _final_

#### Methods / Constructors

- **method** `void execute(@Nonnull CommandContext context, @Nonnull World world, @Nonnull Store<EntityStore> store)`  
  _protected_
- **method** `void execute(@Nonnull CommandContext context, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world)`  
  _protected_
- **method** `public HitboxCollisionRemoveCommand()`
- **method** `public HitboxCollisionRemoveEntityCommand()`
- **method** `public HitboxCollisionRemoveSelfCommand()`
- **ctor** `sendMessage(HitboxCollisionRemoveCommand.MESSAGE_COMMANDS_ERRORS_TARGET_NOT_IN_WORLD)`
- **ctor** `super("remove", "server.commands.hitboxcollision.remove.desc")`
- **ctor** `super("entity", "server.commands.hitboxcollision.remove.entity.desc")`
- **ctor** `super("self", "server.commands.hitboxcollision.remove.self.desc")`
- **ctor** `translation("server.commands.errors.targetNotInWorld")`
- **ctor** `withRequiredArg("entity", "server.commands.hitboxcollision.remove.entity.desc", ArgTypes.ENTITY_ID)`

### class `HitboxCollisionRemoveEntityCommand`

```java
static class HitboxCollisionRemoveEntityCommand extends AbstractWorldCommand /* */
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

### class `HitboxCollisionRemoveSelfCommand`

```java
static class HitboxCollisionRemoveSelfCommand extends AbstractPlayerCommand /* */
```

#### Methods / Constructors

- **method** `void execute(@Nonnull CommandContext context, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world)`  
  _protected_
- **method** `public HitboxCollisionRemoveSelfCommand()`
- **ctor** `super("self", "server.commands.hitboxcollision.remove.self.desc")`

