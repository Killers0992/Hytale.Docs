# server/core/command/commands/world/entity/EntityRemoveCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/command/commands/world/entity/EntityRemoveCommand.java`

## Types

### class `EntityRemoveCommand`

```java
public class EntityRemoveCommand extends AbstractWorldCommand /* */
```

#### Fields

- `EntityWrappedArg entityArg`  
  _final_
- `Ref<EntityStore> entityRef`
- `EntityTrackerSystems.EntityViewer entityViewer`
- `Message MESSAGE_GENERAL_NO_ENTITY_IN_VIEW`  
  _final_
- `FlagArg othersFlag`  
  _final_
- `PlayerRef playerRefComponent`

#### Methods / Constructors

- **method** `public EntityRemoveCommand()`
- **method** `void execute(@Nonnull CommandContext context, @Nonnull World world, @Nonnull Store<EntityStore> store)`  
  _protected_
- **method** `void removeEntity(@Nullable Ref<EntityStore> playerRef, @Nonnull Ref<EntityStore> entityReference, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _static_
- **ctor** `sendMessage(MESSAGE_GENERAL_NO_ENTITY_IN_VIEW)`
- **ctor** `super("remove", "server.commands.entity.remove.desc")`
- **ctor** `translation("server.general.noEntityInView")`
- **ctor** `withFlagArg("others", "server.commands.entity.remove.others.desc")`
- **ctor** `withOptionalArg("entity", "server.commands.entity.remove.entity.desc", ArgTypes.ENTITY_ID)`

