# server/core/command/system/arguments/types/EntityWrappedArg.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/command/system/arguments/types/EntityWrappedArg.java`

## Types

### class `EntityWrappedArg`

```java
public class EntityWrappedArg extends WrappedArg<UUID> /* */
```

#### Fields

- `Ref<EntityStore> entityRef`
- `return entityRef`
- `Message MESSAGE_COMMANDS_ERRORS_PLAYER_NOT_IN_WORLD`  
  _final_
- `return null`
- `Ref<EntityStore> playerRef`
- `Ref<EntityStore> reference`
- `return reference`
- `Ref<EntityStore> reference`
- `return reference`
- `UUID uuid`
- `World world`

#### Methods / Constructors

- **method** `public EntityWrappedArg(@Nonnull Argument<?, UUID> argument)`
- **method** `new GeneralCommandException(MESSAGE_COMMANDS_ERRORS_PLAYER_NOT_IN_WORLD)`
- **method** `Ref<EntityStore> get(@Nonnull ComponentAccessor<EntityStore> componentAccessor, @Nonnull CommandContext context)`  
  _public_
- **ctor** `get(context)`
- **ctor** `getEntityDirectly(context, world)`
- **method** `Ref<EntityStore> getEntityDirectly(@Nonnull CommandContext context, @Nonnull World world)`  
  _public_
- **ctor** `getRefFromUUID(uuid)`
- **ctor** `getTargetEntity(playerRef, componentAccessor)`
- **ctor** `getWorld()`
- **ctor** `if(playerRef == null)`
- **ctor** `if(entityRef == null)`
- **ctor** `if(reference == null)`
- **ctor** `super(argument)`
- **ctor** `translation("server.commands.errors.playerNotInWorld")`

