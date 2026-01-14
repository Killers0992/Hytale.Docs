# server/core/command/commands/world/entity/EntityMakeInteractableCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/command/commands/world/entity/EntityMakeInteractableCommand.java`

## Types

### class `EntityMakeInteractableCommand`

```java
public class EntityMakeInteractableCommand extends AbstractTargetEntityCommand /* */
```

#### Fields

- `boolean disable`
- `FlagArg disableFlag`  
  _final_
- `Ref<EntityStore> entity`
- `ObjectListIterator<Ref<EntityStore>> objectListIterator`

#### Methods / Constructors

- **method** `public EntityMakeInteractableCommand()`
- **method** `void execute(@Nonnull CommandContext context, @Nonnull ObjectList<Ref<EntityStore>> entities, @Nonnull World world, @Nonnull Store<EntityStore> store)`  
  _protected_
- **ctor** `for(ObjectListIterator<Ref<EntityStore>> objectListIterator = entities.iterator()`
- **ctor** `hasNext()`
- **ctor** `if(disable)`
- **ctor** `next()`
- **ctor** `provided(context)`
- **ctor** `super("interactable", "server.commands.entity.interactable.desc")`
- **ctor** `withFlagArg("disable", "server.commands.entity.interactable.disable.desc")`

